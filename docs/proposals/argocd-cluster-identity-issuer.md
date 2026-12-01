---
title: Argo CD as an OIDC issuer for destination clusters
authors:
  - "@oscrx"
sponsors:
  - TBD
reviewers:
  - TBD
approvers:
  - TBD

creation-date: 2026-12-01
last-updated: 2026-12-01
---

# Argo CD as an OIDC issuer for destination clusters

Argo CD mints short-lived JWTs for its own components and presents them to destination clusters. Destination
clusters trust Argo CD as a JWT issuer through structured authentication configuration
(`AuthenticationConfiguration`). Argo CD no longer has to store a long-lived credential per cluster. In a second
phase, Argo CD mints tokens that identify the Application it acts for, so the destination cluster's own RBAC
decides what each Application may change.

Related issues:

* [#25053](https://github.com/argoproj/argo-cd/issues/25053): Argo CD as an identity provider
* [#9610](https://github.com/argoproj/argo-cd/issues/9610): Use the TokenRequest API to support >=1.24 clusters
* [#16035](https://github.com/argoproj/argo-cd/issues/16035): Automatic authentication rotation
* [#5721](https://github.com/argoproj/argo-cd/issues/5721): Strongly-typed API for Argo CD configuration, implemented
  by the `ArgoCDConfiguration` CRD in [#29370](https://github.com/argoproj/argo-cd/pull/29370)
* [#5139](https://github.com/argoproj/argo-cd/issues/5139): CRD-configured clusters
* [#15027](https://github.com/argoproj/argo-cd/issues/15027): Allow multiple clusters pointing to the same URL
  (affects the audience, see [Token claims](#token-claims))
* [#30364](https://github.com/argoproj/argo-cd/issues/30364): Enable impersonation for the web terminal, with open
  PR [#30451](https://github.com/argoproj/argo-cd/pull/30451)
* [#28695](https://github.com/argoproj/argo-cd/issues/28695): Server-side diff ignored `destinationServiceAccounts`,
  fixed in the controller by [#28821](https://github.com/argoproj/argo-cd/pull/28821)
* [#26271](https://github.com/argoproj/argo-cd/issues/26271): Server-side diff fails with missing permissions
* [#9095](https://github.com/argoproj/argo-cd/issues/9095): Support Kubernetes RBAC for user and group permissions
* [#26729](https://github.com/argoproj/argo-cd/issues/26729): KubeConfigExecProvider for dynamic cluster credentials
* [#18486](https://github.com/argoproj/argo-cd/issues/18486): GCP Workload Identity Federation from other clouds

## Open Questions

1. Should per-Application identity replace sync impersonation (`destinationServiceAccounts`), or exist next to it?
2. The global settings are designed for the `ArgoCDConfiguration` CRD, with `argocd-cm` keys as fallback. Should
   this feature wait until the CRD has landed, or ship with the `argocd-cm` keys first?
3. Does EKS accept ES256-signed tokens? Until this is confirmed, RS256 is the default.

## Summary

Today, `argocd cluster add` creates an `argocd-manager` ServiceAccount in the destination cluster and stores a
non-expiring ServiceAccount token in the Argo CD cluster Secret. This proposal adds a new cluster authentication
type: the destination cluster trusts Argo CD as an OIDC issuer, and Argo CD signs short-lived tokens with a key
that never leaves the Argo CD installation. The destination cluster only needs the public keys, which Argo CD
serves at a standard OIDC discovery endpoint.

## Motivation

The long-lived bearer token in the cluster Secret has several problems:

* It does not expire. A leaked token stays valid until someone deletes the ServiceAccount token Secret in the
  destination cluster.
* Legacy ServiceAccount token Secrets are no longer created automatically since Kubernetes 1.24, and Kubernetes
  recommends against them.
* `argocd cluster rotate-auth` only works for legacy token Secrets, and only when a user runs it.
* Switching to TokenRequest tokens alone does not remove the stored secret. Something still needs a credential to
  request new tokens.

Kubernetes supports multiple JWT issuers per API server through structured authentication configuration (beta in
1.30, stable in 1.34). Managed platforms expose external OIDC issuers as well: EKS supports up to 10 per cluster
from Kubernetes 1.32, and AKS supports JWT authenticators through structured authentication (in preview). Argo CD
can therefore be a trusted issuer without operators replacing the cluster's primary identity provider.

The same mechanism can give each Application its own identity in the destination cluster. Tenants can then
grant permissions to their Applications with plain Kubernetes RBAC, instead of administrators maintaining
`destinations` and `destinationServiceAccounts` in every AppProject.

### Goals

* No long-lived credential per destination cluster stored in Argo CD.
* Tokens presented to destination clusters expire within minutes.
* A token minted for one cluster is rejected by every other cluster.
* Signing keys rotate automatically without downtime.
* Works on self-managed clusters (Kubernetes 1.30 and later), EKS (1.32 and later) and AKS.
* Phase 2: destination clusters can authorize individual Applications and AppProjects with Kubernetes RBAC.

### Non-Goals

* Authenticating human users to destination clusters. This issuer only issues tokens to Argo CD components.
  It is separate from Dex and from Argo CD session tokens.
* GKE. GKE does not support external OIDC issuers for headless workloads. GKE clusters keep using
  `argocd-k8s-auth gcp`; access from other clouds is tracked in
  [#18486](https://github.com/argoproj/argo-cd/issues/18486).
* Replacing the existing authentication types. Bearer token, AWS, GCP, Azure and exec configurations keep working.
* External token sources (KMS or Vault Transit signing, or tokens minted by SPIRE, Vault or Keycloak). The minter
  sits behind a small internal token-source interface (`Token(cluster, subject) (token, expiry)`), and clients
  only read token files, so such sources can be added later without changing the token delivery or the
  configuration.
* Core installs (`core-install.yaml`). They have no `argocd-server` to serve the discovery endpoints and rotate keys.
* The in-cluster destination (`https://kubernetes.default.svc`). Argo CD already reaches it with its own
  ServiceAccount, and `Cluster.rawRestConfig()` handles it before any other authentication type.

## Proposal

### Use cases

#### Use case 1

As an Argo CD administrator, I want to add a destination cluster without storing a long-lived credential for it
in Argo CD.

#### Use case 2

As a security officer, I want a leaked Argo CD cluster token to be useless within minutes, and only usable
against the cluster it was issued for.

#### Use case 3

As a tenant in a multi-tenant cluster, I want to allow only my own Applications to deploy to my namespace,
using Kubernetes RBAC in my namespace and without asking the Argo CD administrator to change an AppProject.

### Overview

```mermaid
sequenceDiagram
    participant M as controller / server
    participant S as argocd-server (issuer)
    participant A as destination API server
    Note over M: sign JWT with active key<br/>aud = server URL, TTL 10m
    M->>A: request with Bearer token
    opt kid not cached
        A->>S: GET discovery document and JWKS
        S-->>A: public keys
    end
    Note over A: verify signature, iss, aud, exp<br/>map sub and groups, check RBAC
    A-->>M: response
```

### Implementation Details/Notes/Constraints

#### Signing keys

* Keys are stored in a Secret `argocd-cluster-identity-keys` in the Argo CD namespace. Each entry holds a `kid`,
  a PEM-encoded private key, a creation timestamp and a state: `next`, `active` or `retired`.
* The controller and the server read the Secret to sign tokens. Only `argocd-server` rotates keys; its Role can
  already write Secrets, so no RBAC changes are needed. The controller only reloads the Secret.
* With the default manifests, `argocd-dex-server`, `argocd-applicationset-controller` and
  `argocd-notifications-controller` can also read this Secret, because their Roles allow reading all Secrets in
  the namespace. Kubernetes RBAC has no deny rules and cannot filter `list` or `watch` by label, so narrowing
  this means changing those Roles to `get` with `resourceNames` for the Secrets each component actually needs,
  and changing the components that list Secrets today. That is a separate hardening step; until then the
  documentation states which components can read the keys.
* The default algorithm is RS256, which every platform in scope accepts. ES256 can be selected for clusters that
  are known to accept it.
* Rotation, run by `argocd-server` on a timer. Server replicas write the Secret with optimistic concurrency
  (`resourceVersion`); the first write wins and the others reload it.
  1. A new key is created in state `next` and published in the JWKS, but not used for signing yet.
  2. After a grace period (default 24h), `next` becomes `active` and the previous active key becomes `retired`.
  3. A `retired` key stays in the JWKS for at least the maximum token lifetime, then it is removed.
* How the kube-apiserver caches keys: its JWT authenticator uses go-oidc's `RemoteKeySet`
  (`staging/src/k8s.io/apiserver/plugin/pkg/authenticator/token/oidc/oidc.go`). It verifies against cached keys
  first, and only fetches the JWKS again when no cached key verifies the token, for example because the `kid` is
  unknown. A fetch replaces the whole cache. Fetches are rate limited to 6 per minute with a burst of 3. As a
  result:
  * a new key works as soon as it is published, because the first token signed with it triggers a fetch;
  * removing a key from the JWKS does not revoke it on its own.
* Emergency revocation (`argocd admin cluster-identity revoke-key <kid>`): the server creates a new key, makes it
  `active` immediately and removes the compromised key. The next token Argo CD sends to each destination cluster
  carries the new `kid`, which makes that API server fetch the JWKS and drop the old key from its cache. API
  servers that Argo CD cannot reach keep the old key until they receive a new token, restart, or reload their
  authentication configuration.

#### Discovery endpoints

* `argocd-server` serves, without authentication:
  * `<issuer>/.well-known/openid-configuration`
  * `<issuer>/jwks`
* The issuer URL must be set explicitly when the feature is enabled, for example
  `https://argocd.example.com/api/cluster-identity`. It is not derived from `url` or `--rootpath`, because changing
  the issuer breaks every destination cluster that trusts it. The `iss` claim must equal the issuer URL exactly.
* The routes are served under the path of `issuerURL`, which must include `--rootpath` when one is set. They are
  registered before the gRPC-gateway `/api/` handler and are not behind the auth middleware.
  Ingresses or SSO proxies in front of Argo CD must allow unauthenticated access to these two paths.
* The direction of trust is reversed compared to today: destination API servers must be able to reach the issuer.
  For self-managed clusters and AKS, `issuer.discoveryURL` and `issuer.certificateAuthority` can point to an
  internal address with a private CA. EKS requires a publicly reachable issuer with a publicly trusted certificate.
* These endpoints only return public keys and metadata. They are unrelated to the Dex proxy at `/api/dex`.

#### Token minting

Components that connect to destination clusters:

| Component | Purpose | Identity |
|---|---|---|
| application-controller | cluster cache (list/watch), diff, sync | `controller`; per Application in phase 2 |
| argocd-server | resource view and delete, logs, terminal, resource actions | `server`; per Application in phase 2 |
| repo-server, applicationset-controller, commit-server | no destination cluster connections | n/a |

Tokens are minted in-process by a minter that runs in the controller and the server. Tokens are handed to clients
through files, because a `WrapTransport` is not enough: sync operations go through `KubectlCmd.ManageResources()`
in gitops-engine, which writes the `rest.Config` to a temporary kubeconfig and builds the kubectl factory from
that file (`gitops-engine/pkg/utils/kube/ctl.go`). A static `BearerToken` does not work either, because a sync can
take longer than the token lifetime.

1. The minter writes each token to a file (mode `0600`) in a memory-backed `emptyDir`, for example
   `/var/run/argocd/cluster-identity/<cluster>/<subject>`. Both pods run with a read-only root filesystem, so the
   manifests add this volume. The minter rewrites the file when half of the lifetime has passed, by writing a
   temporary file and renaming it, so a reader never sees a partial token.
2. `Cluster.rawRestConfig()` sets `rest.Config.BearerTokenFile` to that path. It makes sure the file exists before
   it returns, because client-go reads the file as soon as the client is built. Processes without a minter (CLI,
   repo-server) return a clear error when they build a REST config for such a cluster.
3. client-go re-reads `BearerTokenFile` every minute (`transport.NewCachedFileTokenSource`), so clients pick up new
   tokens without restarts.
4. gitops-engine's `newAuthInfo()` must map `BearerTokenFile` to the kubeconfig `tokenFile` field. Today it does
   not, and a config without other credentials falls back to the pod's own ServiceAccount token path
   (`/var/run/secrets/kubernetes.io/serviceaccount/token`). Without this change kubectl would send the Argo CD
   pod's token to the destination cluster.

Per-Application token files (phase 2) are kept alive by use. The duration of an operation is not known in
advance (there is no sync timeout by default, and a sync spans several reconciliations), but every operation
already builds a new REST config on each step. Building a config for an identity marks it as used. The minter
keeps refreshing the file of every identity used within an idle timeout (for example 30 minutes), and removes it
afterwards. A file that is removed while an operation still runs is recreated the next time a config is built.

`argocd admin cluster kubeconfig` returns an error for these clusters, because the token file only exists inside
the Argo CD pods.

#### Token claims

```json
{
  "iss": "https://argocd.example.com/api/cluster-identity",
  "aud": "https://prod-eu.k8s.example.com",
  "sub": "argocd:app:team-a/frontend",
  "groups": ["argocd:project:team-a"],
  "iat": 1764590000,
  "nbf": 1764590000,
  "exp": 1764590600
}
```

* `aud` is the cluster server URL. It cannot be overridden: if users could choose the audience, anyone allowed to
  register a cluster could register an endpoint they control with the audience of another cluster, and receive
  valid tokens for it. Cluster server URLs are unique in Argo CD today, so each cluster has its own audience. If
  [#15027](https://github.com/argoproj/argo-cd/issues/15027) allows several cluster entries for the same URL, those
  entries share an audience. They point to the same API server, so this does not widen access across clusters;
  separating them is then the job of the identity (phase 2), not the audience. A change of
  the server URL already requires updating the cluster Secret and usually the destination cluster, so a generated
  ID would not make this simpler. Each token carries exactly one audience, as the SPIFFE JWT-SVID specification
  recommends to limit replay.
* `sub` is `argocd:controller` or `argocd:server` for component identities, and `argocd:app:<namespace>/<name>`
  for Application identities (phase 2).
* `groups` is `["argocd:system"]` for component identities and `["argocd:project:<project>"]` for Application
  identities. A plain `groups` claim works with the claim mapping that every platform supports, so no CEL is
  needed.
* The `argocd:` prefix is part of the claim values, so the mapped names are recognisable without configuring a
  prefix on the destination cluster, and the same names appear in audit logs on every platform. Argo CD never
  issues names starting with `system:`. When one cluster trusts several Argo CD installations, each authenticator
  can add its own prefix (for example `prod-`) to keep the names apart.
* The default lifetime is 10 minutes, configurable between 5 minutes and 1 hour. For comparison, SPIRE issues
  JWT-SVIDs with a 5 minute default, and Kubernetes projected ServiceAccount tokens default to 1 hour with a
  10 minute minimum. 10 minutes keeps a leaked token short-lived and leaves room for refresh.

#### Identities

**Phase 1: one identity per component.** The controller and the server each use their own subject. On the
destination cluster, a ClusterRoleBinding grants both mapped users the same permissions `argocd-manager` has
today. This removes the stored credential without changing the effective permissions.

**Phase 2: identity per Application.** An administrator enables it per cluster (`identityMode: application` in
the cluster Secret). It is not an AppProject setting: while the controller identity has broad permissions, a
project that could opt out would bypass the destination cluster's RBAC.

* Every write uses a token for the Application. This hooks in where impersonation sets
  `rest.ImpersonationConfig` today.
* The controller and server identities become read-only. They need `get`, `list` and `watch` on all resource
  types Argo CD manages, including Secrets, so they remain sensitive.
* The destination cluster grants permissions with plain RBAC, for example a RoleBinding in namespace `team-a`
  for the group `argocd:project:team-a` (`aks:jwt:argocd:project:team-a` on AKS). Namespace creation
  (`CreateNamespace=true`) and
  cluster-scoped resources need a ClusterRoleBinding from a cluster administrator.
* A missing permission fails the operation. There is no fallback to the controller identity, unlike sync
  impersonation when it is not enforced.

Every write to a destination cluster already happens in the context of an Application, so read-only component
identities are possible. These are the write paths in the current code:

| Component | Operation | Location | Impersonation today |
|---|---|---|---|
| controller | sync (apply, prune, hooks, namespace creation) | `controller/sync.go` (`SyncAppState`) | yes |
| controller | server-side diff (dry-run apply, needs `patch`) | `controller/sync.go` (`applyDiffImpersonationConfig`) | yes |
| controller | cascading deletion, PreDelete and PostDelete hooks | `controller/appcontroller.go`, `controller/hook.go` | yes |
| server | patch and delete resource, resource actions | `server/application/application.go` | yes |
| server | server-side diff (dry-run) | `server/application/application.go` (`ServerSideDiff`) | no |
| server | web terminal (`pods/exec`) | `server/application/terminal.go` | no; open PR [#30451](https://github.com/argoproj/argo-cd/pull/30451) |

`finalizeApplicationDeletion` requires the AppProject to exist, so deletion always has an Application context.
The cluster cache only lists and watches; its only `create` is a `SelfSubjectAccessReview` with
`resource.respectRBAC: strict`, which every authenticated user may do. `argocd cluster rotate-auth` writes to the
destination without an Application, but does not apply to this authentication type.

#### API changes

Configuration is split in two parts:

* **Global settings** belong in the `ArgoCDConfiguration` CRD, which replaces `argocd-cm`,
  `argocd-cmd-params-cm` and environment variables with one validated resource.
* **Per-cluster settings** stay in the cluster Secret. `ArgoCDConfiguration` does not model clusters. Clusters
  were kept as Secrets because they hold credentials ([#5139](https://github.com/argoproj/argo-cd/issues/5139)); a
  cluster using this authentication type holds none, which removes that reason. A Cluster CRD is out of scope.

##### Global settings

A new `identity` group under `spec.cluster` (`ClusterRegistrationConfig`), following the `ArgoCDConfiguration`
naming conventions. Fragment of the existing struct plus the new type:

```go
type ClusterRegistrationConfig struct {
	// existing fields ...

	// Identity configures Argo CD as a JWT issuer for destination clusters (argocd-cm: cluster.identity.*).
	// +optional
	Identity *ClusterIdentityConfig `json:"identity,omitempty" protobuf:"bytes,2,opt,name=identity"`
}

// ClusterIdentityConfig holds settings for Argo CD issued cluster credentials.
type ClusterIdentityConfig struct {
	// IssuerURL is the issuer of minted tokens. Setting it enables the feature
	// (argocd-cm: cluster.identity.issuerURL).
	// +optional
	IssuerURL string `json:"issuerURL,omitempty" protobuf:"bytes,1,opt,name=issuerURL"`
	// TokenTTL is the lifetime of minted tokens, between 5m and 1h. Defaults to 10m
	// (argocd-cm: cluster.identity.tokenTTL).
	// +optional
	TokenTTL *metav1.Duration `json:"tokenTTL,omitempty" protobuf:"bytes,2,opt,name=tokenTTL"`
	// SigningAlgorithm is the JWS algorithm of new signing keys. Defaults to RS256
	// (argocd-cm: cluster.identity.signingAlgorithm).
	// +optional
	// +kubebuilder:validation:Enum=RS256;ES256
	SigningAlgorithm string `json:"signingAlgorithm,omitempty" protobuf:"bytes,3,opt,name=signingAlgorithm"`
}
```

The key rotation period is fixed at 30 days and not configurable.

Example:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ArgoCDConfiguration
metadata:
  name: argocd
  namespace: argocd
spec:
  cluster:
    identity:
      issuerURL: https://argocd.example.com/api/cluster-identity
```

Until `ArgoCDConfiguration` is available, or for installations that do not use it, the same settings are read from
`argocd-cm`:

| Key | Default | Description |
|---|---|---|
| `cluster.identity.issuerURL` | unset (feature disabled) | Issuer URL; setting it enables the feature |
| `cluster.identity.tokenTTL` | `10m` | Lifetime of minted tokens |
| `cluster.identity.signingAlgorithm` | `RS256` | Algorithm of new signing keys |

##### Per-cluster settings

A new field in `ClusterConfig` (fragment):

```go
type ClusterConfig struct {
	// existing fields ...

	// ArgoCDIdentityConfig configures authentication with tokens minted and signed by Argo CD.
	ArgoCDIdentityConfig *ArgoCDIdentityConfig `json:"argocdIdentityConfig,omitempty" protobuf:"bytes,11,opt,name=argocdIdentityConfig"`
}

// ArgoCDIdentityConfig contains the settings for Argo CD issued cluster credentials.
type ArgoCDIdentityConfig struct {
	// IdentityMode is "component" (phase 1, default) or "application" (phase 2).
	// +optional
	IdentityMode string `json:"identityMode,omitempty" protobuf:"bytes,1,opt,name=identityMode"`
}
```

#### CLI changes

* `argocd cluster add CONTEXT --auth=argocd-identity --platform=<kubernetes|eks|aks>`:
  * does not create a ServiceAccount or token in the destination cluster;
  * creates the ClusterRoleBinding for the controller and server users, using the platform's names (`aks:jwt:` on AKS);
  * prints the matching `AuthenticationConfiguration` snippet, or the matching `aws eks` or `az aks` command.
* `argocd cluster set-auth NAME --auth=argocd-identity` migrates an existing cluster.
* `argocd admin cluster-identity print-auth-config`, `export-jwks`, `rotate-keys` and `revoke-key`.

### Detailed examples

Self-managed destination cluster, started with `--authentication-config`. `apiserver.config.k8s.io/v1` requires
Kubernetes 1.34; use `apiserver.config.k8s.io/v1beta1` on 1.30 to 1.33.

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AuthenticationConfiguration
jwt:
  - issuer:
      url: https://argocd.example.com/api/cluster-identity
      audiences:
        - https://prod-eu.k8s.example.com
      # Only needed when the issuer is reached through an internal address or a private CA:
      # discoveryURL: https://argocd-server.argocd.svc/api/cluster-identity/.well-known/openid-configuration
      # certificateAuthority: |
      #   -----BEGIN CERTIFICATE-----
      #   ...
    claimMappings:
      # The claim values already start with "argocd:", so no extra prefix is added.
      username:
        claim: sub
        prefix: ""
      groups:
        claim: groups
        prefix: ""
```

Mapped names per platform:

| Platform | Configuration | Controller user | Project group |
|---|---|---|---|
| Self-managed | `AuthenticationConfiguration` above | `argocd:controller` | `argocd:project:team-a` |
| EKS | `aws eks associate-identity-provider-config` with `usernameClaim: sub`, `usernamePrefix: "-"` (without it EKS prepends `<issuer>#`) and `groupsClaim: groups` | `argocd:controller` | `argocd:project:team-a` |
| AKS | `az aks jwtauthenticator add`; names must start with `aks:jwt:` | `aks:jwt:argocd:controller` | `aks:jwt:argocd:project:team-a` |

Phase 1 RBAC on a self-managed destination cluster:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: argocd
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
  - apiGroup: rbac.authorization.k8s.io
    kind: User
    name: argocd:controller
  - apiGroup: rbac.authorization.k8s.io
    kind: User
    name: argocd:server
```

Phase 2 RBAC, managed by a tenant in their own namespace:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: argocd-team-a
  namespace: team-a
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: edit
subjects:
  - apiGroup: rbac.authorization.k8s.io
    kind: Group
    name: argocd:project:team-a
```

Cluster Secret in Argo CD. It contains no credential; `bearerToken` is a placeholder that makes older Argo CD
versions fail closed (see [Upgrade / Downgrade Strategy](#upgrade--downgrade-strategy)):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: prod-eu
  labels:
    argocd.argoproj.io/secret-type: cluster
type: Opaque
stringData:
  name: prod-eu
  server: https://prod-eu.k8s.example.com
  config: |
    {
      "argocdIdentityConfig": {},
      "bearerToken": "argocd-identity-not-supported",
      "tlsClientConfig": {
        "caData": "<base64 encoded CA certificate>"
      }
    }
```

### Platform support

| Platform | Support | Limitations |
|---|---|---|
| Self-managed | Beta in 1.30 (`v1beta1`), stable in 1.34 (`v1`) | None |
| EKS | Up to 10 OIDC providers per cluster from 1.32 | No CEL, no `discoveryURL`, no custom CA: the issuer must be public with a publicly trusted certificate. ES256 support unverified. |
| AKS | Structured authentication (preview) | Names must use the `aks:jwt:` prefix. Preview, not for production. |
| GKE | Not supported | Use `argocd-k8s-auth gcp` |

### Security Considerations

| Threat | Mitigation |
|---|---|
| Theft of the signing key | Worse than a leaked cluster token today: one key grants access to every destination cluster, and the API server does not limit `exp`, so a stolen key can mint long-lived tokens. Mitigated by `revoke-key`, which removes the key from every API server cache that Argo CD can reach. The last resort is removing the authenticator on each destination cluster. |
| Other Argo CD components read the key Secret | Dex, the ApplicationSet controller and notifications can read all Secrets in the namespace with the default Roles. Documented; their Roles can be narrowed to named Secrets in a later hardening step, or an external token source can remove the key from the namespace. |
| A minted token leaks | It expires after the configured lifetime and is only valid for one cluster and one identity. The API server does not check `jti`, so it can be replayed against the same cluster until it expires. |
| A token is replayed against another cluster | Each cluster accepts only its own server URL as audience. |
| A user registers a cluster to obtain tokens | The audience is always the registered server URL and cannot be overridden, so the tokens are only valid for that endpoint. |
| Long-lived watches | The API server authenticates a watch when it starts; an open watch continues after the token expires. Revoking RBAC or the key does not end existing watches. |
| Humans obtain tokens from this issuer | The issuer has no login, token or token-exchange endpoint. |
| Public discovery endpoints | They only expose public keys and metadata. |
| Several Argo CD installations | Each installation has its own issuer URL. A cluster that trusts several installations adds a different prefix per authenticator, so their identities do not collide. |

### Risks and Mitigations

* **Argo CD becomes a security-critical issuer.** Mitigated by short token lifetimes, per-cluster audiences and
  key revocation.
* **Availability.** If destination clusters cannot reach the issuer, new keys cannot be verified. Self-managed
  clusters and AKS can use an internal `discoveryURL`. When the JWKS is hosted statically, `export-jwks` must run
  after each rotation, within the 24h grace period.
* **AKS support is in preview.** Documentation must state this until it reaches general availability.

### Upgrade / Downgrade Strategy

* The feature is opt-in per cluster. Existing clusters keep their current authentication type and need no changes.
* To migrate a cluster: configure the destination cluster to trust the issuer, run
  `argocd cluster set-auth NAME --auth=argocd-identity`, verify the connection, then remove the `argocd-manager`
  ServiceAccount and its token Secret from the destination cluster.
* Downgrading to a version without this feature requires switching the affected clusters back to another
  authentication type first. An older version ignores the unknown `argocdIdentityConfig` field and builds a config
  without credentials. gitops-engine then falls back to the pod's own ServiceAccount token, so a sync would send
  that token to the destination cluster. To make older versions fail closed, Argo CD also writes a fixed,
  non-secret placeholder (`argocd-identity-not-supported`) to `bearerToken` for these clusters. New versions
  ignore it; older versions send it and get `401 Unauthorized`.

### Test Plan

* Unit tests:
  * key rotation state transitions;
  * discovery and JWKS handlers, served without authentication;
  * token claims, including the audience derived from the server URL;
  * token file creation, atomic refresh and idle cleanup;
  * the `bearerToken` placeholder is written for these clusters and ignored by `Cluster.rawRestConfig()`;
  * `BearerTokenFile` in `Cluster.rawRestConfig()`;
  * `newAuthInfo()` in gitops-engine maps `BearerTokenFile` to `tokenFile` and never falls back to the pod's own
    ServiceAccount token when a token file is set.
* End-to-end tests with a kind or k3d cluster started with `--authentication-config` pointing at the test Argo CD:
  1. add the cluster with `--auth=argocd-identity`;
  2. sync an Application;
  3. rotate the keys and sync again;
  4. revoke the active key and sync again;
  5. phase 2: an Application without a RoleBinding in its destination namespace fails to sync.

### Delivery

1. This proposal.
2. `BearerTokenFile` support in gitops-engine's `newAuthInfo()`.
3. Signing key management and discovery endpoints, enabled by setting the issuer URL.
4. The minter with token files, the `emptyDir` volume in the controller and server manifests, the `ClusterConfig`
   field and generated code.
5. CLI commands and documentation, with examples for self-managed clusters, EKS and AKS.
6. Phase 2: per-Application identity, for all write paths including server-side diff and the
   terminal in `argocd-server`.

## Drawbacks

* Destination clusters must be configured to trust Argo CD. This is a change on every destination cluster, and
  on managed platforms it depends on provider features.
* A stolen signing key affects every destination cluster at once.
* It adds key management and a public endpoint to Argo CD.
* GKE users do not benefit.

## Alternatives

* **A kubeconfig exec provider** ([#26729](https://github.com/argoproj/argo-cd/issues/26729)). An external command
  produces the whole kubeconfig, so any credential source can be plugged in. It leaves credential management to
  the operator and does not provide per-Application identity.
* **TokenRequest tokens renewed by Argo CD** ([#9610](https://github.com/argoproj/argo-cd/issues/9610),
  [#16035](https://github.com/argoproj/argo-cd/issues/16035)). Tokens expire, but Argo CD still stores a token per
  cluster and needs it to request the next one. This remains the best option for clusters that cannot trust an
  external issuer.
* **Direct federation with the ServiceAccount issuer of the Argo CD cluster**, using the existing
  `argocd-k8s-auth oidc` command and projected ServiceAccount tokens. This needs no changes in Argo CD, but the
  cluster's ServiceAccount issuer must be published, and it cannot express per-Application identity.
* **An external identity provider such as Keycloak**, using federated client authentication with the ServiceAccount
  token. This removes the stored secret, but adds an external dependency and a token exchange step.
* **Dex bundled with Argo CD as issuer**, using token exchange. Dex also issues tokens for human users, so the
  security of all destination clusters depends on correct `allowedConnectors` configuration, and Dex becomes a
  critical component.
