# Webhook events for role and group changes

> **Research notes, not a spec.** This file records the options considered for the design. Remove it once the design is confirmed and written up in `docs/specs/`.

Context: [authgear/authgear-server#5867](https://github.com/authgear/authgear-server/issues/5867)

## Background

- **The concern:** adding a role to a group could send one webhook per member. For example, a 1k-member group means 1k webhooks from a single Admin API call.
- **Decisions so far:**
  - **One webhook per mutation.** Each Admin API mutation sends exactly one webhook. Affected users are listed in `affected_user_ids`, capped at 1,000. Above the cap, `affected_user_ids_truncated: true` tells the receiver to page through the Admin API (`Group.users`, `Role.users`). Delete events are the exception and may send the full list, because a deleted group or role can't be queried afterwards.
  - **Events are a prompt to re-check, not a change log.** Non-blocking webhooks have no ordering and no retry. That's true of every event today, not just these. Receivers should re-read `User.effectiveRoles` for the affected users instead of applying changes in order.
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

## Options for the event list

| Option | Events | Naming | Subscription filtering | Closest precedent |
|---|---|---|---|---|
| N0 | 16 | One per Admin API mutation | Per mutation | Our own `admin_api.mutation.*` audit events |
| N1 | 10 | One per kind of link | Per link and action | Auth0 |
| N2 | 7 | One per kind of link, action as a field | Per link | Keycloak |
| N3 | 1 | One event, cause as data | None | Microsoft Graph |

All four options share the same rules: one webhook per mutation, `affected_user_ids` capped with a `truncated` flag, and the "prompt to re-check" contract. They differ only in how the event types are named and split.

### N0: one event per Admin API mutation (16 events)

Each mutation that can change a user's roles maps to its own event. The subject of the name is the single item in the mutation.

| Admin API mutation | Event | Payload | `affected_user_ids` |
|---|---|---|---|
| `addRoleToUsers(roleKey, userIDs[])` | `role.users.added` | `role`, `users[]` | the input users |
| `removeRoleFromUsers(roleKey, userIDs[])` | `role.users.removed` | `role`, `users[]` | the input users |
| `addUserToRoles(userID, roleKeys[])` | `user.roles.added` | `user`, `roles[]` | `[user]` |
| `removeUserFromRoles(userID, roleKeys[])` | `user.roles.removed` | `user`, `roles[]` | `[user]` |
| `addGroupToUsers(groupKey, userIDs[])` | `group.users.added` | `group`, `users[]` | the input users |
| `removeGroupFromUsers(groupKey, userIDs[])` | `group.users.removed` | `group`, `users[]` | the input users |
| `addUserToGroups(userID, groupKeys[])` | `user.groups.added` | `user`, `groups[]` | `[user]` |
| `removeUserFromGroups(userID, groupKeys[])` | `user.groups.removed` | `user`, `groups[]` | `[user]` |
| `addRoleToGroups(roleKey, groupKeys[])` | `role.groups.added` | `role`, `groups[]` | members of those groups |
| `removeRoleFromGroups(roleKey, groupKeys[])` | `role.groups.removed` | `role`, `groups[]` | members of those groups |
| `addGroupToRoles(groupKey, roleKeys[])` | `group.roles.added` | `group`, `roles[]` | members of the group |
| `removeGroupFromRoles(groupKey, roleKeys[])` | `group.roles.removed` | `group`, `roles[]` | members of the group |
| `deleteRole` | `role.deleted` | `role`, `groups[]` that had it | direct holders plus members of those groups |
| `deleteGroup` | `group.deleted` | `group`, `roles[]` it granted | members |
| `updateRole` (key changed) | `role.updated` | `role`, `old_key` | direct holders plus members of groups that have it |
| `updateGroup` (key changed) | `group.updated` | `group`, `old_key` | members |

- **Pros:**
  - Each event maps one-to-one to a mutation, so it's the simplest to implement: one new payload type next to each existing `admin_api.mutation.*` dispatch.
  - The payload matches the mutation's input exactly, so it's easy to document and test.
- **Cons:**
  - The event type depends on which mutation was called, not on what changed. Adding a role to user X sends `role.users.added` from `addRoleToUsers` but `user.roles.added` from `addUserToRoles`. Receivers have to subscribe to both and handle them the same way.
  - 16 public event types to document and support, the most of any option.
  - No other provider we looked at names events after the API call (see "What the research shows").

### N1: one event per kind of link, ignoring call direction (10 events)

Like Auth0, but each event carries lists so one mutation still sends one webhook.

| Event | Sent by |
|---|---|
| `user_role.added` / `.removed` | `addRoleToUsers`, `addUserToRoles` and the matching removes |
| `user_group.added` / `.removed` | `addGroupToUsers`, `addUserToGroups` and the matching removes |
| `group_role.added` / `.removed` | `addRoleToGroups`, `addGroupToRoles` and the matching removes |
| `role.updated` / `.deleted` | `updateRole` (key changed), `deleteRole` |
| `group.updated` / `.deleted` | `updateGroup` (key changed), `deleteGroup` |

```json
{ "type": "user_role.added",
  "payload": { "users": [{"id": "..."}], "roles": [{"key": "reader"}],
               "affected_user_ids": ["..."], "affected_user_ids_truncated": false } }
```

- The payload lists both sides. `addRoleToUsers` gives 1 role and N users; `addUserToRoles` gives 1 user and N roles. The pair count is roles × users, but one side always has a single item.
- **Pros:** The names describe what changed. It's close to Auth0, so the shape will feel familiar. Customers can subscribe only to what they care about, e.g. just `group_role.*`.
- **Cons:** It's still 10 events, and each receiver handles them all the same way anyway.

### N2: three link events with the action as a field (7 events)

Keycloak's model: `user_role.changed`, `user_group.changed` and `group_role.changed`, each with `"action": "added" | "removed"`, plus `role.updated` / `.deleted` and `group.updated` / `.deleted` as in N1.

- **Pros:** Fewer event types, and the payload stays self-describing.
- **Cons:** Breaks the `noun.verb` naming the rest of our catalog uses (`identity.oauth.connected`, `user.profile.updated`). Customers can't subscribe to only "removed" changes.

### N3: one event, with the reason as data (1 event, recommended)

Graph's model:

```json
{ "type": "user.access.changed",
  "payload": {
    "cause": {
      "type": "group_role.added",
      "roles":  [{"id": "...", "key": "user:delete"}],
      "groups": [{"id": "...", "key": "admin"}]
    },
    "affected_user_ids": ["..."],
    "affected_user_ids_truncated": false
  } }
```

- `cause.type` takes the 10 values from N1 as an enum, carried as data instead of as event types.
- **Pros:**
  - It fits the "prompt to re-check" contract we already decided on. Every receiver does the same thing: re-check `User.effectiveRoles` for `affected_user_ids`. One event type matches that.
  - Customers subscribe once. A new cause later (e.g. if import starts sending events) is a new enum value, not a new event that existing customers silently miss.
  - Smallest public surface to support long term.
- **Cons:**
  - Customers can't filter by cause when subscribing; they get all of them and filter in code.
  - Each `cause` type has its own payload shape, so the docs need one schema per cause.
  - It reads less naturally than Auth0-style names.
- The name `user.access.changed` is a placeholder. `user.roles.changed` or `user.authorization.changed` would also work.

## Recommendation

**N3**, because:

- We've already said these events are a prompt to re-check, not a change log.
- The research shows the providers with fine-grained events (Auth0, WorkOS) still leave ordering and duplicates to the receiver, so their extra event types don't give receivers stronger guarantees.
- The customer re-checks all of a user's roles on any change, and N3 maps onto that exactly.

If the team prefers names that match the industry, **N1** is the fallback. It's close to Auth0's catalog and still cuts N0's 16 events to 10 without losing anything.

**N0** is the most direct to build, but it exposes the Admin API's call direction as part of the public event list. That makes receivers subscribe to two events for one kind of change, and it's the hardest list to change later.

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
