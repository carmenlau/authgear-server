# Account linking in the login flow

Spec: [Account Linking in Login Flow](../../specs/account-linking.md#account-linking-in-login-flow), [The login page](../../specs/ui.md#the-login-page). Linear: DEV-3800.

## Problem

With `authentication.public_signup_disabled: true`, the AuthUI login page starts a `signup_login` flow for an IdP button. An unknown IdP identity switches it to the `signup` flow, which rejects the flow with `AuthenticationFlowNoPublicSignup` before account linking runs. A user whose email matches an existing user cannot sign in with the IdP, and AuthUI shows "An unknown error occurred".

## Decisions

| Topic | Decision |
|---|---|
| Where linking runs | Any login flow, not only when public signup is disabled |
| Identity types | OAuth only. Login ID and LDAP are not linked in a login flow |
| Config | Top-level `account_linking.oauth` only. No `account_linking` in login flow steps |
| Signup flows | Unchanged. With public signup disabled they are still rejected immediately |
| AuthUI, public signup disabled | IdP buttons and LDAP use the `login` flow |
| AuthUI copy, public signup disabled | "cannot be found", without "Do you want to create an account?" |

## Config plan

No config change. `account_linking.oauth` (`pkg/lib/config/account_linking.go`) is read as is.

## Runtime plan

### 1. Detect a linkable conflict when the login flow cannot find an OAuth identity

File: `pkg/lib/authenticationflow/declarative/node_oauth.go`

`(*NodeOAuth).reactTo`, the login branch (`n.NewUserID == ""`), becomes:

```
exactMatch, err := findExactOneIdentityInfo(ctx, deps, spec)
if apierrors.IsKind(err, api.UserNotFound) && authflow.FindCurrentFlowReference(flows.Root).Type == authflow.FlowTypeLogin {
    conflicts, linkErr := linkByIncomingOAuthSpec(ctx, deps, flows, "", NewCreateOAuthIdentityRequest(spec).OAuth, n.JSONPointer, n)
    if linkErr != nil { return nil, linkErr }
    if isLoginAndLinkConflicts(conflicts) {
        return authflow.NewSubFlow(&IntentAccountLinking{JSONPointer: n.JSONPointer, Conflicts: conflicts, IncomingIdentitySpec: spec}), nil
    }
}
if err != nil { return nil, err }
return NewNodeDoUseIdentityWithUpdate(ctx, deps, flows, exactMatch, spec)
```

- The root flow type check keeps the reauth flow, and the login flow nested inside signup account linking (whose root is `signup`), out of it.
- When there is no linkable conflict, the original `UserNotFound` error is returned unchanged, so its existing-identity details stay.

New helper in `pkg/lib/authenticationflow/declarative/utils_account_linking.go`:

```
func isLoginAndLinkConflicts(conflicts []*AccountLinkingConflict) bool
```

It returns true when `conflicts` is not empty and every conflict has `Action == config.AccountLinkingActionLoginAndLink`.

### 2. Rewrite the login flow into a login of the selected user

File: `pkg/lib/authenticationflow/declarative/intent_account_linking.go`

`(*IntentAccountLinking).ReactTo`, after `NodeUseAccountLinkingIdentification` is added (`len(flows.Nearest.Nodes) >= 1`), checks the root before calling `getUserID`:

```
if loginFlow, ok := flows.Root.Intent.(*IntentLoginFlow); ok {
    return i.rewriteLoginFlowIntoConflictedUser(flows, loginFlow, milestone)
}
```

New method:

```
func (i *IntentAccountLinking) rewriteLoginFlowIntoConflictedUser(
    flows authflow.Flows,
    loginFlow *IntentLoginFlow,
    milestone MilestoneUseAccountLinkingIdentification,
) (authflow.ReactToResult, error)
```

It returns `&authflow.ErrorRewriteFlow{Intent: newRoot, Nodes: flows.Root.Nodes[:1], SyntheticInput: i.createSyntheticInputOAuthConflict(milestone, i.IncomingIdentitySpec, conflictedIdentity)}` where:

- `newRoot` is `&IntentLoginFlow{FlowReference: loginFlow.FlowReference, JSONPointer: loginFlow.JSONPointer, TargetUserID: conflictedIdentity.UserID, AccountLinkingIdentitySpec: i.IncomingIdentitySpec}`.
- `flows.Root.Nodes[:1]` keeps `NodePreInitialize`, so `authentication.pre_initialize` is not dispatched twice.
- The synthetic input selects the conflicted identity in the login flow's `identify` step, as signup account linking does for its nested login flow.

### 3. Add the incoming identity before the session

File: `pkg/lib/authenticationflow/declarative/intent_login_flow.go`

New field:

```
AccountLinkingIdentitySpec *identity.Spec `json:"account_linking_identity_spec,omitempty"`
```

`(*IntentLoginFlow).ReactTo`:

| Nodes | Without `AccountLinkingIdentitySpec` | With `AccountLinkingIdentitySpec` |
|---|---|---|
| 0 | `NodePreInitialize` | (kept from before the rewrite) |
| 1 | `IntentLoginFlowSteps` | `IntentLoginFlowSteps` |
| 2 | `NodeDoCreateSession` | `NodeDoCreateIdentity` for the logged-in user |
| 3 | — | `NodeDoCreateSession` |

At 2 with the spec set: `userID, err := i.userID(flows)` (fails with `ErrDifferentUserID` when the user did not log in as `TargetUserID`), then `info, err := newIdentityInfo(ctx, deps, userID, i.AccountLinkingIdentitySpec)` and `NewNodeDoCreateIdentityReactToResult(ctx, deps, flows, NodeDoCreateIdentityOptions{Identity: info, IdentitySpec: i.AccountLinkingIdentitySpec})`.

The session node moves into a method used by both columns:

```
func (i *IntentLoginFlow) newNodeDoCreateSession(ctx context.Context, deps *authflow.Dependencies, flows authflow.Flows) (authflow.ReactToResult, error)
```

`CanReactTo` keeps detecting the end with `MilestoneDoCreateSession`. `GetEffects` runs once for the rewritten flow.

### 4. AuthUI uses the login flow when public signup is disabled

- `pkg/auth/handler/webapp/authflowv2/login.go`, `makeOauthPostAction`: pass `authflow.FlowTypeLogin` to `ReplaceScreen` when `h.AuthenticationConfig.PublicSignupDisabled`, `authflow.FlowTypeSignupLogin` otherwise.
- `pkg/auth/handler/webapp/authflowv2/ldap_login.go`: the same choice for its `ReplaceScreen`. `AuthflowV2LDAPLoginHandler` gets `AuthenticationConfig *config.AuthenticationConfig`; regenerate wire with `make generate`.

### 5. "Cannot be found" without a signup offer

- `pkg/auth/handler/webapp/authflowv2/viewmodels/oauth_error.go`, `NewOAuthErrorViewModel`: also return the error for `UserNotFound` whose `IdentityTypeIncoming` is `oauth`, so the login page shows it as the alert instead of under the login ID field. It is reachable only through the login flow, because AuthUI uses the login flow for IdP buttons only when public signup is disabled.
- `resources/authgear/templates/en/web/authflowv2/__error.html`, `__error_account`: when there is no conflict and `$.PublicSignupDisabled`, include the new key `v2.error.account-not-found-public-signup-disabled` instead of `v2.error.account-not-found`.
- `resources/authgear/templates/en/translation.json`: add `v2.error.account-not-found-public-signup-disabled`, the `v2.error.account-not-found` text without the last sentence. Generate the other locales with `cd scripts/python && make generate-translations`, then `make sort-translations`.

## Compatibility

- A login flow that previously failed with `UserNotFound` for an unknown OAuth identity now returns an `identify` action with `account_linking_identification_data` when every matched identity has `login_and_link`. A custom UI that treats that `UserNotFound` as "start the signup flow" sees a new action instead. Record this in `docs/BREAKING-CHANGES.md` under `## [Unreleased]`, in the same commit as section 1.
- Projects without `login_and_link` in `account_linking.oauth` see no change in the login flow.
- No stored data changes. `AccountLinkingIdentitySpec` is omitted when empty, so flow states created before the upgrade load unchanged.

## Tests

e2e, new file `e2e/tests/account_linking/login_flow_incoming_oauth.test.yaml`, each case with `public_signup_disabled: true` and a login flow with `oauth` and `email` + `primary_password`:

| Case | Expected |
|---|---|
| `login_and_link`, email matches a user | `account_linking_identification_data`, select index 0, password, `finished`; one user, owning the Google identity |
| `action: error`, email matches | `UserNotFound` with `IdentityTypeExisting` |
| No match | `UserNotFound`; no user created |
| `login_and_link`, but the conflicted identity is not in the login flow's `identify` step | the flow fails; no identity added |

The existing signup account linking tests and `receipe_1` must keep passing unchanged.

Go, `pkg/auth/handler/webapp/authflowv2`:

- `NewOAuthErrorViewModel` returns the error for `UserNotFound` with `IdentityTypeIncoming: oauth`.
- `login.html` with that error and `PublicSignupDisabled: true` contains the new message and not "Do you want to create an account?".

Manual, AuthUI with public signup disabled: Google with a matching email links after the password; Google with no match shows the alert; the LDAP page still logs in a known LDAP user.

## Commit plan

1. `doc: Specify account linking in the login flow` — `docs/specs/account-linking.md`, `docs/specs/ui.md`.
2. `doc: Plan account linking in the login flow` — this file.
3. `Link an unknown OAuth identity in the login flow` — sections 1–3, the e2e test, `docs/BREAKING-CHANGES.md`.
4. `Use the login flow for IdPs in AuthUI when public signup is disabled` — section 4.
5. `Do not offer signup when an account cannot be found and public signup is disabled` — section 5 with its Go tests.
