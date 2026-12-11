## [0.20.1] - 2026-12-11

### 🐛 Bug Fixes

- *(k8s)* Set ndots 2 on API pods
- *(docker)* Build the users-api package
- *(ci)* Require a green image build before preparing a release

### 📚 Documentation

- *(agents)* Document creating users by hand
- Add the feature work checkpoint pointer

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.20.0
- Update Go to 1.26.10
- Test on MongoDB 8.0 and require a database for DB-backed tests
## [0.20.0] - 2026-11-06

### 🚀 Features

- *(admin)* Return name and username, refresh placeholder names

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.19.0
## [0.19.0] - 2026-11-05

### 🚀 Features

- *(internal)* Let auth-api resolve subjects and list every linked login

### 🐛 Bug Fixes

- *(internal)* Remove the internal service token path from resolve-subjects

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.18.3
## [0.18.3] - 2026-11-04

### 🐛 Bug Fixes

- *(models)* Rename the legacy users email index

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.18.2
## [0.18.2] - 2026-11-03

### 🐛 Bug Fixes

- *(models)* Accept an equivalent existing index under another name

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.18.1
## [0.18.1] - 2026-11-03

### 🐛 Bug Fixes

- *(models)* Decode legacy string user ids

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.18.0
- *(debug)* Restrict workflow token permissions
## [0.18.0] - 2026-11-03

### 🚀 Features

- *(profile)* Record acceptance of the terms of service

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.17.2
## [0.17.2] - 2026-10-29

### 🐛 Bug Fixes

- *(ratelimit)* Bump api-core.go to v0.4.0 and set explicit limits

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.17.1
## [0.17.1] - 2026-10-04

### 🐛 Bug Fixes

- *(models)* Drop stale login_profiles.username unique index
- *(lint)* Check cursor.Close error in dropLegacyLoginProfileUsernameIndex

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.17.0
## [0.17.0] - 2026-09-23

### 🚀 Features

- *(users-api)* Add account-linking ticket flow (#70)

### 🐛 Bug Fixes

- *(identities)* Return []*loginProfileDoc from loginProfilesForUser

### 🎨 Styling

- *(models)* Gofmt link_ticket.go struct alignment

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.16.0
- Start work on link-user-accounts (#70)
## [0.16.0] - 2026-09-09

### 🚀 Features

- *(ratelimit)* Replace process-wide bucket with shared api-core middleware (#106)

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.15.0
- *(deploy)* Add per-client rate-limit and redis env to dev overlay (#106)
## [0.15.0] - 2026-09-08

### 🚀 Features

- *(admin-stats)* Add GET /admin/stats/history daily user-growth series

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.14.0
## [0.14.0] - 2026-09-08

### 🚀 Features

- *(admin-stats)* Add new_users count to GET /admin/stats

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.13.0
## [0.13.0] - 2026-09-08

### 🚀 Features

- *(admin)* Add GET /admin/stats total + active user counts

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.12.0
## [0.12.0] - 2026-09-07

### 🚀 Features

- *(server)* Add POST /internal/resolve-subjects

### 🐛 Bug Fixes

- Refresh interval

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.11.0
## [0.11.0] - 2026-09-03

### 🚀 Features

- *(models)* Adopt platform audit-fields convention

### 🧪 Testing

- *(models)* Relax friendship accept audit assertion to millisecond precision

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.10.0
## [0.10.0] - 2026-09-01

### 🚀 Features

- *(profile)* Add username field; friend requests by id, email, or username

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.9.0
## [0.9.0] - 2026-09-01

### 🚀 Features

- *(profile)* Return canonical user id from profile endpoint
- *(friends)* Friend request/accept/decline/remove model and endpoints

### 🐛 Bug Fixes

- *(friends)* Drop unused partyFilter helper

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.8.7
## [0.8.7] - 2026-08-28

### 🐛 Bug Fixes

- *(profile)* Match legacy User _id case-insensitively

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.8.6
- Update to standard labels
## [0.8.6] - 2026-08-28

### 💼 Other

- *(profile)* Add step-level logging to pin down which lookup still fails

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.8.5
## [0.8.5] - 2026-08-28

### 🐛 Bug Fixes

- *(profile)* Resolve legacy string-encoded User _id in profile fetch/update

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.8.4
## [0.8.4] - 2026-08-28

### 🐛 Bug Fixes

- *(routing)* Drop the redundant /api prefix from internal route registrations

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.8.3
## [0.8.3] - 2026-08-25

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.8.2
- Tighten GOGC to 90 on users-api deployment
## [0.8.2] - 2026-08-25

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.8.1
- Set GOMEMLIMIT and GOGC on users-api deployment
## [0.8.1] - 2026-08-25

### 🐛 Bug Fixes

- *(users-api)* Tolerate legacy string-encoded UUID in users._id

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.8.0
## [0.8.0] - 2026-08-25

### 🚀 Features

- *(users-api)* Add self-service profile endpoints

### 🐛 Bug Fixes

- *(users-api)* Adopt existing User on email collision during provisioning

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.7.0
## [0.7.0] - 2026-08-25

### 🚀 Features

- *(users-api)* Add identity provisioning endpoint

### 🐛 Bug Fixes

- *(users-api)* Forward user bearer token instead of shared secret

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.6.3
- *(kubernetes)* Wire INTERNAL_SERVICE_TOKEN for provisioning endpoint
## [0.6.3] - 2026-08-22

### 🐛 Bug Fixes

- *(k8s)* Drop dangling secrets/misc.yaml reference from dev overlay

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.6.2
## [0.6.2] - 2026-08-22

### 🚜 Refactor

- *(auth)* Remove legacy X-Internal-Service-Token fallback from admin users listing

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.6.1
## [0.6.1] - 2026-08-21

### 🐛 Bug Fixes

- *(kubernetes)* Fix cpu resource limit quantity that never matched ArgoCD's applied manifest

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.6.0
## [0.6.0] - 2026-08-18

### 🚀 Features

- *(local)* Add MongoDB database configuration to configmap
- *(auth)* Authorize admin users listing on forwarded user token, not shared secret

### 📚 Documentation

- Describe the Go service instead of Vapor in README.md

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.5.0
- Remove Swift/Vapor source tree, no longer used
- Reloader, pod monitor
- *(kubernetes)* Wire AUTH_API_URL in dev overlay
## [0.5.0] - 2026-08-11

### 🚀 Features

- Gate continuous profiling behind the profiling-enabled feature flag

### 🐛 Bug Fixes

- *(ci)* Scope Docker Build's concurrency group by ref

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.4.1
- Remove flags from repo
- Annotations for feature flags
- Bump api-core.go to v0.1.0
## [0.4.1] - 2026-08-07

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.4.0
## [0.4.0] - 2026-08-07

### 🚀 Features

- Scaffold Go rewrite of users-api

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.3.4
- Clean up the files
- Remove image patch
- Switch users-api CI/build toolchain from Swift to Go
- Point users-api Kubernetes manifests at the Go build
- Remove duplicate secret
## [0.3.4] - 2026-08-07

### 🐛 Bug Fixes

- *(kubernetes)* Scope users-api Atlas role to its own database
- *(kubernetes)* Scope AtlasDatabaseUser role to sweetrpg-users
- *(kubernetes)* Authenticate AtlasDatabaseUser against admin, not app db

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.3.3
## [0.3.3] - 2026-08-07

### 🐛 Bug Fixes

- *(dependencies)* Upgrade fluent-mongo-driver to 1.1.0+

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.3.2
## [0.3.2] - 2026-08-07

### 🐛 Bug Fixes

- Secret setup for Atlas
- *(kubernetes)* Build MongoDB connection string from component parts

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.3.1
## [0.3.1] - 2026-08-07

### 🐛 Bug Fixes

- Db secret path

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.3.0
## [0.3.0] - 2026-08-06

### 🚀 Features

- Add ingress for service in local
- Move authz to auth-api; add minimal admin user listing

### 🐛 Bug Fixes

- Update ingress setup
- *(kubernetes)* Mount redis-auth secret so REDIS_PASS reaches the app
- *(ci)* Correct sweetrpg/kubernetes manifest path for update-deployment
- Database name and add missing DB vars
- Include Auth0 subject in admin user identity listing
- *(kubernetes)* Version-prefixed Ingress paths with a latest-alias Service

### ⚙️ Miscellaneous Tasks

- *(release)* Merge master into develop after v0.2.0
- *(kubernetes)* Rename namespace sweetrpg-user -> sweetrpg-users, own Redis
- Update middleware name
- Add pod monitor
- Update ingress name
- Add Atlas DB user manifest
## [0.2.0] - 2026-08-02

### 🚀 Features

- Verify Auth0 access tokens against a cached JWKS (#4)
- Add UserRole/ServiceDenyEntry migrations and user provisioning (#5)
- Implement POST /authz/check (#6)
- *(users-api)* Add admin role and access management endpoints
- Accept an internal service token on the admin role/service-access routes
- *(users-api)* Fail-closed audit logging for admin role/access mutations
- *(users-api)* Add kubernetes deployment manifests
- *(users-api)* Add guarded Sentry error reporting

### 🐛 Bug Fixes

- *(ci)* Pin release workflow's Swift toolchain to 6.2
- *(kubernetes)* Point local overlay at the shared local MongoDB
- *(docker)* Cap compiler parallelism to avoid CI OOM
- *(docker)* Copy the actual built binary, Run not App

### ⚙️ Miscellaneous Tasks

- Ignore vapor/jwt major version bumps in dependabot (#7)
- *(release)* Merge master into develop after v0.1.0 (#12)
- *(users-api)* Build amd64/arm64 natively in parallel, cache layers
# Changelog

## [Unreleased]

- Added `kubernetes/` deployment manifests (base + dev/local overlays) - this service previously
  had none. Added a `GET /status/ping` route for the liveness/readiness probes to target, since
  none existed. Fixed a latent bug where Redis configuration read `REDIS_HOSTNAME` (never set by
  the Dockerfile or anywhere else) instead of `REDIS_HOST`/`REDIS_PORT`; added `REDIS_DB` support
  and registered this service's own (mostly vestigial) session store on index 3 of the shared
  `redis.sweetrpg-support` instance - see `sweetrpg/platform`'s `docs/frontend-conventions.md`.
- Fixed the Release workflow's Swift toolchain pin (`swift-version: "6.2"`), matching ci.yaml/
  pr.yaml, so `swift-nio`/`swift-log` resolve correctly during release builds.

## [0.1.0] - 2026-08-01

### 🚀 Features

- Verify Auth0 access tokens against a cached JWKS (#4)
- Add UserRole/ServiceDenyEntry migrations and user provisioning (#5)
- Implement POST /authz/check (#6)
- *(users-api)* Add admin role and access management endpoints
- Accept an internal service token on the admin role/service-access routes
- *(users-api)* Fail-closed audit logging for admin role/access mutations

### ⚙️ Miscellaneous Tasks

- Ignore vapor/jwt major version bumps in dependabot (#7)
