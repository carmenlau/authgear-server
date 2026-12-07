# Webhook events for role and group changes

> **Research notes, not a spec.** This file records the options considered for the design. Remove it once the design is confirmed and written up in `docs/specs/`.

Context: [authgear/authgear-server#5867](https://github.com/authgear/authgear-server/issues/5867)

## Background

- **The concern:** adding a role to a group could send one webhook per member. For example, a 1k-member group means 1k webhooks from a single Admin API call.
- **Decisions so far:**
  - **One webhook per mutation.** Each Admin API mutation sends exactly one webhook. Affected users are listed in `affected_user_ids`, capped at 1,000. Above the cap, `affected_user_ids_truncated: true` tells the receiver to page through the Admin API (`Group.users`, `Role.users`). Delete events are the exception and may send the full list, because a deleted group or role can't be queried afterwards.
  - **Events are a prompt to re-check, not a change log.** Non-blocking webhooks have no ordering and no retry. That's true of every event today, not just these. Every event does carry a `seq` number, which receivers can use to drop stale events (see "Conventions in the existing event catalog"). Receivers should re-read `User.effectiveRoles` for the affected users instead of applying changes in order.
- **No events for:**
  - user import, which uses `RawCommands` and sends no webhooks today
  - blocking hook mutations, which are covered by `user.created`
  - `createRole` / `createGroup`
  - deleting or anonymizing a user, which are covered by `user.deleted` / `user.anonymized`

## Where a user's roles appear today

There are two queries, both in `pkg/lib/rolesgroups/store_role_user.go`:

- **`ListRolesByUserID`** returns **direct roles** only, from the `_auth_user_role` table.
- **`ListEffectiveRolesByUserID`** returns **direct roles plus roles from the user's groups** (`_auth_user_group` → `_auth_group_role`), with duplicates removed by role key.

For example, Alice has `reader` assigned directly and is in the `admin` group, which has `user:create` and `user:delete`. Her direct roles are `[reader]`; her effective roles are `[reader, user:create, user:delete]`.

### Effective roles

| Surface | Where |
|---|---|
| Admin API `User.effectiveRoles` | `pkg/admin/graphql/user.go` |
| Admin API `users(roleKeys: [...])` filter (the search index stores effective role keys) | `pkg/lib/search/reindex/source_provider.go` |
| ID token claim `https://authgear.com/claims/user/roles` | `pkg/lib/oauth/oidc/id_token.go` |
| `/oauth2/userinfo` (same claim) | `pkg/lib/oauth/oidc/id_token.go` |
| Backend integration header `X-Authgear-User-Roles` | `pkg/resolver/handler/resolve.go` |
| Portal: users list page, role column | `portal/src/graphql/adminapi/query/usersListQuery.graphql` |

The token, userinfo and header rows go through `UserInfoService` (`pkg/lib/userinfo`), which caches in Redis. Role and group mutations clear the cache for affected users.

### Direct roles only

| Surface | Where |
|---|---|
| Admin API `User.roles` | `pkg/admin/graphql/user.go` |
| The `roles` field on the user object in **every hook payload** (non-blocking webhooks, blocking hooks, Deno hooks) | `pkg/lib/event/resolve.go` → `user.Queries.GetMany` |
| User export (`roles` in CSV and NDJSON) | `user.Queries.GetPageForExport` |
| User import (sets direct roles with `ResetUserRole`) | `pkg/lib/userimport` |
| Portal: user details page, roles tab (where roles are assigned) | `portal/src/graphql/adminapi/query/userQuery.graphql` |

### What this means for the design

- Everything that **controls access** uses effective roles: tokens, userinfo and the resolver header.
- Everything that **describes the data as stored** uses direct roles: `User.roles`, export and import, and the portal's assignment UI. That split is consistent.
- **Hook payloads are the exception.** They're the only place a receiver sees roles without asking for them, and they show direct roles only. A receiver who trusts `payload.user.roles` misses every role granted through a group. This pitfall exists today, separately from #5867, but the new events make it more likely to bite.

**Open question:** how should receivers of the new events get effective roles?

1. **Docs only.** State that receivers must call `User.effectiveRoles` and must not rely on `payload.user.roles`. No code change.
2. **Add `effective_roles` to the hook user object.** Additive and non-breaking, so it also fixes the pitfall for existing events. Costs one more query for every hook delivery that includes a user.

## How other providers design these events

| Provider | Role and group events | Granularity | Fan-out when a role is added to a group | Delivery promise |
|---|---|---|---|---|
| **Auth0** (Event Streams) | `user.role.assigned` / `.deleted`, `group.member.added` / `.deleted`, `group.role.assigned` / `.deleted`, `role.created` / `.updated` / `.deleted`, `group.created` / `.updated` / `.deleted`, plus `organization.*` versions of each | One event per link: exactly one user and one role, or one group and one member | **None.** The `group.role.assigned` payload holds only `group`, `role` and `created_at`, with no member list. The receiver works out who's affected. | The best-practices page tells receivers to remove duplicates and handle ordering themselves |
| **WorkOS** | `role.*`, `organization_role.*`, `permission.*`, `organization_membership.created` / `.updated` / `.deleted`, `group.member_added` / `_removed`, `dsync.group.user_added` / `_removed` | A role change on a member arrives as `organization_membership.updated`, a snapshot of the membership rather than a "role assigned" event | n/a: no group-to-role model found | Webhooks: "no guarantee of order on receipt." They recommend their pull-based Events API for syncing state |
| **Clerk** | `organizationMembership.created` / `.updated` / `.deleted` | Snapshot of the membership, including `role` and `permissions` | n/a | n/a |
| **Okta** | `group.user_membership.add` / `.remove` | One event per user per group | Didn't find per-member events for group-level assignments | n/a |
| **Keycloak** | Admin events grouped by **resource type and operation**: `GROUP_MEMBERSHIP`, `REALM_ROLE_MAPPING` and `CLIENT_ROLE_MAPPING`, each with `CREATE` / `DELETE`. The resource path tells apart a role mapped to a user from one mapped to a group | A few resource types, with the action as a field | None; it's one admin event | No webhooks built in; they come from an extension (p2-inc/keycloak-events) |
| **Microsoft Graph** | Change notifications on `/groups/{id}/members` and `/users/{id}`. "Basic" notifications carry **only the ID**, and you fetch the rest (`members@delta`) | One kind of notification per resource | Notifies on the group; no per-member fan-out | Designed as "something changed, go fetch it" |

**Auth0 bulk calls send one event per user, capped at 100 per call.** Their docs don't say so in words, but it follows from two things they do document:

- The `user.role.assigned` payload holds exactly one `data.object.user` and one `data.object.role`, not lists. A call that assigns a role to several users can only be reported as one event per user.
- The bulk endpoints are capped: `POST /roles/{id}/users` accepts at most 100 users per call, and `POST /users/{id}/roles` at most 100 roles. One call can therefore send at most 100 events.

So Auth0 keeps per-pair events and bounds the fan-out by limiting the input size. For us, the equivalent would be keeping per-user events and adding a maximum length to `userIDs` in `addRoleToUsers` and similar mutations. Those have no limit today, so adding one would be a breaking change to the Admin API. We haven't confirmed this by testing against a real tenant.

### What the research shows

1. **Nobody fans out a role-on-group change to every member.** Auth0, Keycloak and Graph all send one event about the group. That backs the original worry and the group-level approach.
2. **Nobody names events after the API call.** Auth0 and Okta name the link that changed (user–role, group–member, group–role), not the direction of the call. Auth0 has `group.member.added` but no separate `user.group.added`. Option N0 below has 16 events because it copies the mutations' direction, and that's the part the other options cut.
3. **Nobody promises ordering on webhooks.** Auth0 and WorkOS both push ordering and duplicate removal onto the receiver. Graph goes further and treats notifications as a prompt to fetch the current state. That supports our "prompt to re-check" contract.

## Conventions in the existing event catalog

Taken from `docs/specs/event.md` and the event types in `pkg/api/event`. Any new events should follow these unless there's a reason not to.

| # | Convention | Examples |
|---|---|---|
| E1 | Names are `<namespace>.<thing>.<verb>`, dot-separated, lowercase snake_case | `identity.email.added`, `project.domain.verified`, `rate_limit.blocked` |
| E2 | The middle segment is **singular**, even when the payload holds a list | `user.session.terminated` carries `sessions[]` |
| E3 | Verbs are past tense: `created` / `deleted` / `updated` for entities, `added` / `removed` for things attached to a user. **No event uses `changed`.** | `user.created`, `identity.phone.removed`, `user.profile.updated` |
| E4 | `user.*` events are about **exactly one user**: the payload has a `user` object and `context.user_id` is set | `user.created`, `user.session.terminated` |
| E5 | The catalog prefers **many specific events** over one event with a type field | `identity.email.added`, `identity.phone.added` and `identity.username.added` are separate events, not one `identity.added` with a type |
| E6 | Payloads carry **full objects**, not references | `user`, `identity`, `sessions[]` |
| E7 | One operation sends one event, even when it touches many things; a flat enum field says which kind | `user.session.terminated` with `sessions[]` and `termination_type` |
| E8 | Events not about one user have no `context.user_id` | `project.app.created`, `usage.alert.triggered` |

Every event also has a `seq` field, taken from a database sequence (`_auth_event_sequence`) just before the transaction commits. Receivers can use it to drop stale events. It isn't a strict guarantee, because two requests can commit in a different order from the one their numbers were taken in.

## Options for the event list

All options share the same rules: one webhook per mutation, `affected_user_ids` capped with a `truncated` flag, and the "prompt to re-check" contract. They differ only in how the event types are named and split.

### Consistency with the existing catalog

This compares the options **after** the adjustments described in each section below.

| Convention | N0 (16 events) | N1 (10 events) | N2 (7 events) | N3 (1 event) |
|---|---|---|---|---|
| E1 `<namespace>.<thing>.<verb>` | ✅ | ✅ | ✅ | ⚠️ two segments, like `rate_limit.blocked` |
| E2 singular middle segment | ✅ | ✅ | ✅ | n/a |
| E3 existing verbs, no `changed` | ✅ | ✅ | ❌ needs a new verb such as `changed` | ✅ |
| E4 `user.*` means exactly one user | ✅ only the single-user mutations use `user.*` | ✅ no `user.*` events | ✅ no `user.*` events | ✅ not under `user.*` |
| E5 many specific events | ✅ | ✅ | ⚠️ action moves into a field | ❌ everything in one event |
| E6 full objects | ✅ roles and groups; users as IDs | same as N0 | same as N0 | same as N0 |
| E7 one event per operation, flat enum for the kind | ✅ | ✅ | ✅ `action` field | ✅ `change_type` field |
| E8 no `context.user_id` | ✅ | ✅ | ✅ | ✅ |
| **Overall** | Fits the naming, but splits one kind of change across two events | **Most consistent** | Least consistent | Fits the rules, but goes against the catalog's preference for specific events |

**One deliberate exception in every option:** users appear as `affected_user_ids`, not full `user` objects (E6). Up to 1,000 full user objects would make the payload very large and add a query per user. The receiver re-reads users anyway under the "prompt to re-check" contract.

### N0: one event per Admin API mutation (16 events)

Each mutation that can change a user's roles maps to its own event. The namespace is the single item in the mutation, and the middle segment is what it was linked to.

| Admin API mutation | Event | Payload | `affected_user_ids` |
|---|---|---|---|
| `addRoleToUsers(roleKey, userIDs[])` | `role.user.added` | `role` | the input users |
| `removeRoleFromUsers(roleKey, userIDs[])` | `role.user.removed` | `role` | the input users |
| `addUserToRoles(userID, roleKeys[])` | `user.role.added` | `roles[]` | `[user]` |
| `removeUserFromRoles(userID, roleKeys[])` | `user.role.removed` | `roles[]` | `[user]` |
| `addGroupToUsers(groupKey, userIDs[])` | `group.user.added` | `group` | the input users |
| `removeGroupFromUsers(groupKey, userIDs[])` | `group.user.removed` | `group` | the input users |
| `addUserToGroups(userID, groupKeys[])` | `user.group.added` | `groups[]` | `[user]` |
| `removeUserFromGroups(userID, groupKeys[])` | `user.group.removed` | `groups[]` | `[user]` |
| `addRoleToGroups(roleKey, groupKeys[])` | `role.group.added` | `role`, `groups[]` | members of those groups |
| `removeRoleFromGroups(roleKey, groupKeys[])` | `role.group.removed` | `role`, `groups[]` | members of those groups |
| `addGroupToRoles(groupKey, roleKeys[])` | `group.role.added` | `group`, `roles[]` | members of the group |
| `removeGroupFromRoles(groupKey, roleKeys[])` | `group.role.removed` | `group`, `roles[]` | members of the group |
| `deleteRole` | `role.deleted` | `role`, `groups[]` that had it | direct holders plus members of those groups |
| `deleteGroup` | `group.deleted` | `group`, `roles[]` it granted | members |
| `updateRole` (key changed) | `role.updated` | `role`, `old_key` | direct holders plus members of groups that have it |
| `updateGroup` (key changed) | `group.updated` | `group`, `old_key` | members |

`role`, `group`, `roles[]` and `groups[]` are full objects (`id`, `key`, `name`, `description`).

**Adjusted for consistency:**
- The middle segment is now singular (`role.user.added`, not `role.users.added`) (E2).
- The `user.*` events (`user.role.added`, `user.group.added`) come from mutations on a single user, so they don't break E4. Their payload could also include the full `user` object, which would make them match other `user.*` events exactly.

- **Pros:**
  - Each event maps one-to-one to a mutation, so it's the simplest to implement: one new payload type next to each existing `admin_api.mutation.*` dispatch.
  - The payload matches the mutation's input exactly, so it's easy to document and test.
- **Cons:**
  - The event type depends on which mutation was called, not on what changed. Adding a role to user X sends `role.user.added` from `addRoleToUsers` but `user.role.added` from `addUserToRoles`. Receivers have to subscribe to both and handle them the same way.
  - 16 public event types to document and support, the most of any option.
  - No other provider we looked at names events after the API call (see "What the research shows").

### N1: one event per kind of link, ignoring call direction (10 events)

Like Auth0, but each event carries lists so one mutation still sends one webhook.

| Event | Sent by | Payload |
|---|---|---|
| `role.user.added` / `.removed` | `addRoleToUsers`, `addUserToRoles` and the matching removes | `roles[]` |
| `group.user.added` / `.removed` | `addGroupToUsers`, `addUserToGroups` and the matching removes | `groups[]` |
| `group.role.added` / `.removed` | `addRoleToGroups`, `addGroupToRoles` and the matching removes | `groups[]`, `roles[]` |
| `role.updated` / `.deleted` | `updateRole` (key changed), `deleteRole` | as in N0 |
| `group.updated` / `.deleted` | `updateGroup` (key changed), `deleteGroup` | as in N0 |

Every event also carries `affected_user_ids` and `affected_user_ids_truncated`.

```json
{ "type": "role.user.added",
  "payload": { "roles": [{"id": "...", "key": "reader", "name": "Reader"}],
               "affected_user_ids": ["..."], "affected_user_ids_truncated": false } }
```

**Adjusted for consistency:**
- `user_role.added` is now `role.user.added`, and the others follow. Joining two nouns into one namespace (`user_role`) has no precedent in the catalog. The `<namespace>.<thing>.<verb>` form matches `identity.email.added` (E1).
- No event is under `user.*`, because one event can cover many users (E4). `group.user.added` also matches Auth0's `group.member.added`.
- Roles and groups are full objects (E6).

- The payload lists both sides. `addRoleToUsers` gives 1 role and N users; `addUserToRoles` gives 1 user and N roles. The pair count is roles × users, but one side always has a single item.
- **Pros:** The names describe what changed. It's the most consistent with our catalog and close to Auth0, so the shape will feel familiar. Customers can subscribe only to what they care about, e.g. just `group.role.added` and `group.role.removed`.
- **Cons:** It's still 10 events, and each receiver handles them all the same way anyway. Hook config only accepts exact event names or `*`, so a customer who wants all of them lists 10 names.

### N2: three link events with the action as a field (7 events)

Keycloak's model: `role.user.changed`, `group.user.changed` and `group.role.changed`, each with `"action": "added" | "removed"`, plus `role.updated` / `.deleted` and `group.updated` / `.deleted` as in N1.

**Not adjusted:** no existing verb fits. `updated` would read as "the link was edited", and every other event names its action in the event type (E3, E5). This option needs a new verb whichever way it's named.

- **Pros:** Fewer event types, and the payload stays self-describing.
- **Cons:** The least consistent with our catalog. Customers can't subscribe to only "removed" changes.

### N3: one event, with the kind of change as a field (1 event)

Graph's model:

```json
{ "type": "role_assignment.updated",
  "payload": {
    "change_type": "group.role.added",
    "roles":  [{"id": "...", "key": "user:delete", "name": "Delete users"}],
    "groups": [{"id": "...", "key": "admin", "name": "Admin"}],
    "affected_user_ids": ["..."],
    "affected_user_ids_truncated": false
  } }
```

- `change_type` takes the 10 event names from N1 as an enum, carried as data instead of as event types.

**Adjusted for consistency:**
- `user.access.changed` is now `role_assignment.updated`. The old name broke E4, since one event covers many users, and used `changed`, which no event uses (E3).
- The nested `cause` object is now a flat `change_type` field, following `termination_type` on `user.session.terminated` (E7).
- `roles` and `groups` are full objects (E6).

- **Pros:**
  - It fits the "prompt to re-check" contract we already decided on. Every receiver does the same thing: re-check `User.effectiveRoles` for `affected_user_ids`. One event type matches that.
  - Customers subscribe once. A new kind of change later (e.g. if import starts sending events) is a new enum value, not a new event that existing customers silently miss.
  - Smallest public surface to support long term.
- **Cons:**
  - Goes against the catalog's habit of one event per kind of change (E5).
  - Customers can't filter by kind when subscribing; they get all of them and filter in code.
  - Which of `roles` and `groups` is present depends on `change_type`, so the docs need one schema per value.

## Use cases

How a customer would use the webhook under each option. Subscriptions are shown as the `events` list of a non-blocking handler in `authgear.yaml`:

```yaml
hook:
  non_blocking_handlers:
    - events: [ ... ]
      url: "https://myapp.example.com/hooks/authgear"
```

The handler sketches use two helpers the customer would write:

- `affectedUsers(event)` returns `payload.affected_user_ids`. If `affected_user_ids_truncated` is true, it pages through `Group.users` or `Role.users` in the Admin API instead.
- `recheck(userIDs)` reads `User.effectiveRoles` from the Admin API for each user and updates the customer's own database. It skips an event whose `seq` is older than the last one already applied for that user.

### UC1: keep the app's permissions in sync

**Who:** the customer in #5867. Their app stores each user's permissions and must update them whenever a user's effective roles might have changed, whether the change is direct or through a group.

**Example action:** an admin adds the `user:delete` role to the `admin` group, which has 40 members.

| | Subscribe to | Events received for the example | Handler |
|---|---|---|---|
| N0 | All 16 events | `group.role.added` (or `role.group.added` if the admin used `addRoleToGroups`) | `recheck(affectedUsers(event))` for every event type |
| N1 | All 10 events | `group.role.added` | Same |
| N2 | All 7 events | `group.role.changed` with `action: "added"` | Same |
| N3 | `role_assignment.updated` | `role_assignment.updated` with `change_type: "group.role.added"` | Same |

The handler is the same one line in every option; only the subscription list differs. Subscribing with `"*"` would also work, but then the handler receives every other event type in the catalog too.

```ts
app.post("/hooks/authgear", async (req, res) => {
  res.sendStatus(200); // acknowledge first; delivery is not retried
  await recheck(await affectedUsers(req.body));
});
```

### UC2: cut off access as soon as a privileged role is lost

**Who:** a customer who signs users out of an internal tool, or clears a cache, when a user loses the `admin` role. They only care about changes that can **take a role away**.

**Example action:** an admin removes Bob from the `ops` group, which grants `admin`. Bob might still have `admin` directly or through another group.

| | Subscribe to | Events received for the example | Filter in code |
|---|---|---|---|
| N0 | 10 events: the 6 `*.removed` link events, `role.deleted`, `group.deleted`, `role.updated`, `group.updated` | `group.user.removed` (or `user.group.removed`, depending on the mutation used) | None |
| N1 | 7 events: `role.user.removed`, `group.user.removed`, `group.role.removed`, `role.deleted`, `group.deleted`, `role.updated`, `group.updated` | `group.user.removed` | None |
| N2 | All 7 events; receives "added" changes too | `group.user.changed` with `action: "removed"` | Drop events where `action` is `"added"` |
| N3 | `role_assignment.updated`; receives every kind of change | `role_assignment.updated` with `change_type: "group.user.removed"` | Keep only `change_type` values ending in `.removed`, `.deleted` or `.updated` |

In every option the handler then calls `recheck` and only signs Bob out if `admin` is no longer in his effective roles. The event can't decide this on its own: the payload names the `ops` group, not the `admin` role, and Bob may still have `admin` some other way.

`role.updated` and `group.updated` are included because renaming a role's key changes the key that appears in tokens.

### UC3: post group changes to a chat channel

**Who:** a security team that wants a message like "Alice was added to the `admin` group by the Admin API" whenever the `admin` group's members change.

**Example action:** an admin adds Alice to the `admin` group.

| | Subscribe to | Events received for the example | Filter in code |
|---|---|---|---|
| N0 | `group.user.added`, `group.user.removed`, `user.group.added`, `user.group.removed` | `group.user.added` from `addGroupToUsers`, or `user.group.added` from `addUserToGroups` | Keep events where `group` is `admin`, or `groups[]` contains `admin`; the field differs by event |
| N1 | `group.user.added`, `group.user.removed` | `group.user.added` | Keep events where `groups[]` contains `admin` |
| N2 | `group.user.changed` | `group.user.changed` with `action: "added"` | Keep events where `groups[]` contains `admin`; take the verb from `action` |
| N3 | `role_assignment.updated` | `role_assignment.updated` with `change_type: "group.user.added"` | Keep `group.user.*` change types where `groups[]` contains `admin` |

```ts
// N1
const verb = event.type === "group.user.added" ? "added to" : "removed from";
for (const id of await affectedUsers(event)) {
  const user = await adminAPI.getUser(id); // payload has IDs only
  await chat.post(`${user.email} was ${verb} admin (by ${event.context.triggered_by})`);
}
```

In every option the handler calls the Admin API for each user's name or email, because payloads carry user IDs only. Under N0, `user.group.added` covers exactly one user, so it could carry the full `user` object and skip that call. That only helps half of the events, though, because the same change can also arrive as `group.user.added`.

### UC4: mirror group membership to another system

**Who:** a customer who keeps a matching team in another tool for each Authgear group, e.g. a chat channel per group. Only membership matters; roles don't.

**Example action:** an admin removes Carol from the `support` group.

| | Subscribe to | Filter in code |
|---|---|---|
| N0 | `group.user.added`, `group.user.removed`, `user.group.added`, `user.group.removed`, `group.deleted`, `group.updated` | None |
| N1 | `group.user.added`, `group.user.removed`, `group.deleted`, `group.updated` | None |
| N2 | `group.user.changed`, `group.deleted`, `group.updated` | None; branch on `action` |
| N3 | `role_assignment.updated` | Keep `change_type` values `group.user.added`, `group.user.removed`, `group.deleted` and `group.updated` |

The handler adds or removes each user in `affectedUsers(event)` from the matching team. `group.deleted` removes the whole team, and `group.updated` renames it when the group's key changes. This use case doesn't need `effectiveRoles`, because the payload says exactly which group changed.

### UC5: a change that affects a very large group

**Who:** any of the customers above.

**Example action:** an admin adds the `reader` role to the `all-staff` group, which has 5,000 members.

This works the same way in every option. One webhook arrives, with the first 1,000 user IDs in `affected_user_ids` and `affected_user_ids_truncated: true`. `affectedUsers(event)` sees the flag and pages through `Group.users` in the Admin API to get all 5,000 members.

If the change is a delete (`group.deleted` in N0, N1 and N2, or `change_type: "group.deleted"` in N3), the group can no longer be queried. So the payload carries the full member list and is never cut off (see "Background").

### What the use cases show

| | UC1 sync everything | UC2 removals only | UC3 one group, readable | UC4 membership only |
|---|---|---|---|---|
| N0 | 16 names to list | 10 names; same change under two names | Two event types for one change, different field names | 6 names |
| N1 | 10 names to list | 7 names; no filtering | 2 names; one field to check | 4 names; no filtering |
| N2 | 7 names | Must filter out additions in code | 1 name; read `action` | 3 names |
| N3 | **1 name** | Must filter in code | Must filter in code | Must filter in code |

- **N3** is easiest when the customer wants everything (UC1). Every narrower use case has to filter in code, because the subscription can't say which kinds of change to send.
- **N1** costs a longer list for UC1, but every narrower use case (UC2–UC4) is a short subscription with little or no filtering.
- **N0** makes every narrower use case handle the same change under two event names.
- **N2** sits between N1 and N3, and still needs filtering for UC2.

## Recommendation

**N1.** After checking consistency, this changes from the earlier recommendation of N3:

- N1 is the only option that follows every convention in the existing catalog. It's also the closest to Auth0, so it matches both our own style and the industry.
- The catalog already chose specific events over one event with a type field, e.g. separate `identity.email.*`, `identity.phone.*` and `identity.username.*` events. N3 would be the first event to go the other way.
- N3's main advantage, subscribing once, is small in practice: it means listing 10 names in the hook config instead of 1.

**N3** is still a reasonable choice if the team cares more about the smallest public API surface than about matching the catalog.

**N0** is the most direct to build, but it exposes the Admin API's call direction as part of the public event list. That makes receivers subscribe to two events for one kind of change, and it's the hardest list to change later.

**N2** is the least consistent and isn't recommended.

## Sources

- [Auth0 event types](https://auth0.com/docs/customize/events/event-types)
- [Auth0 group.role.assigned](https://auth0.com/docs/events/group/group.role.assigned)
- [Auth0 user.role.assigned](https://auth0.com/docs/events/user/user.role.assigned)
- [Auth0 group.member.added](https://auth0.com/docs/events/group/group.member.added)
- [Auth0 events best practices](https://auth0.com/docs/customize/events/events-best-practices)
- [Auth0 Management API: Assign users to a role](https://auth0.com/docs/api/management/v2/roles/post-role-users)
- [Auth0 Management API: Assign roles to a user](https://auth0.com/docs/api/management/v2/users/post-user-roles)
- [WorkOS events](https://workos.com/docs/events)
- [WorkOS data syncing (webhooks vs Events API)](https://workos.com/docs/events/data-syncing)
- [WorkOS roles and permissions](https://workos.com/docs/authkit/roles-and-permissions.md)
- [Clerk organization memberships](https://clerk.com/docs/reference/backend-api/tag/Organization-Memberships)
- [Okta: User Added to Group event](https://help.okta.com/wf/en-us/Content/Topics/workflows/connector-reference/okta/events/useraddedtogroupmembership.htm)
- [Keycloak admin event ResourceType](https://www.keycloak.org/docs-api/26.2.1/javadocs/org/keycloak/events/admin/ResourceType.html)
- [Keycloak event-driven ingestion (Red Hat)](https://developers.redhat.com/articles/2025/08/27/event-driven-ingestion-keycloak-entities)
- [Microsoft Graph change notifications](https://learn.microsoft.com/en-us/graph/change-notifications-overview)
- [Microsoft Graph group delta](https://learn.microsoft.com/en-us/graph/api/group-delta)
