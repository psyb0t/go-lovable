# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.6.1, 2026-12-29

- Added `Project.PublishedCommitSha`, a nullable string with the SHA of the commit the published app serves. When it equals `LatestCommitSha`, the latest commit is live. It is null when the app is not published or no published commit is on record.
- The contract test fixture `testProject` in `client_test.go` now includes `published_commit_sha`, to match the regenerated `Project` type.
- No existing exported identifier was removed or renamed. The OpenAPI spec version is still `2026-09-11`.

## v0.6.0, 2026-12-24

- Removed the app level calls `ListAppLevels`, `GetProjectLevel`, `GetLevelConfiguration`, `SaveLevelConfiguration` and `DryRunLevelConfiguration`, which v0.5.0 added. The upstream spec no longer has them. Their `...WithBody` and `...WithResponse` variants, params, response and per-status header types, `New...Request` and `Parse...Response` functions are removed too.
- Removed the app level types `AppLevel`, `AppLevelPage`, `ProjectLevel`, `ProjectLevelReason`, `ProjectLevelReasonStatus`, `ProjectLevelSummary`, `LevelConfiguration`, `LevelConfigurationDryRun`, `LevelConfigurationDryRunLevel` and `DryRunLevelConfigurationRequest`, with the request body aliases `SaveLevelConfigurationJSONRequestBody` and `DryRunLevelConfigurationJSONRequestBody`.
- Removed the admin label calls `ListWorkspaceAdminLabels`, `ApplyProjectAdminLabel` and `RemoveProjectAdminLabel`, with the same variants and helper types, and the types `WorkspaceAdminLabel`, `WorkspaceAdminLabelPage`, `ProjectAdminLabel`, `ProjectSystemLabel` and `ProjectSystemLabelType` with its constants.
- `ClientInterface` and `ClientWithResponsesInterface` lost these methods. A type that implements them, such as a test mock, can drop them, and code that calls them must change.
- The spec download URL is unchanged, and no other exported identifier changed. The rest of the `client.gen.go` diff is reordering of generated code.

## v0.5.0, 2026-12-21

- Added credit limit calls: `ListCreditLimits`, `SetCreditLimit`, `UpdateCreditLimit`, `DeleteCreditLimit`, `ListCreditLimitCatalog`, `GetCreditAvailability` and `GetCreditSpendReport`.
- Added per-owner credit limit calls for users, projects, API keys and group members, such as `ListUserCreditLimits`, `SetUserCreditLimit`, `SetProjectCreditLimit`, `SetAPIKeyCreditLimit` and `SetGroupMemberCreditLimit`, plus the matching `List...DefaultCreditLimits` and `Set...DefaultCreditLimit` calls.
- Added credit usage calls `ListUserCreditUsage` and `ListProjectCreditUsage`.
- Added credit balance alert calls `ListCreditBalanceAlerts`, `SetCreditBalanceAlert`, `UpdateCreditBalanceAlert` and `DeleteCreditBalanceAlert`, with the types `BalanceAlert`, `BalanceAlertFilters` and `BalanceAlertFiltersInput`.
- Added app level calls `ListAppLevels`, `GetProjectLevel`, `GetLevelConfiguration`, `SaveLevelConfiguration` and `DryRunLevelConfiguration`, with the types `AppLevel` and `AppLevelPage`.
- Added admin label calls `ListWorkspaceAdminLabels`, `ApplyProjectAdminLabel` and `RemoveProjectAdminLabel`.
- Each new call comes with a `...WithBody` variant where it takes a request body, a `...WithResponse` variant on `ClientWithResponses`, and its params, response and per-status header types.
- `ClientInterface` and `ClientWithResponsesInterface` gained all of these methods, so any type that implements them, such as a test mock, must add them.
- No existing exported identifier was removed or renamed.

## v0.4.2, 2026-12-16

- Documentation only. The comments on `Project.LatestScreenshotUrl` and `ProjectSummary.LatestScreenshotUrl` now say the URL stops working within two days, so callers should fetch the project again for a current one.
- No change to the exported API.

## v0.4.1, 2026-12-11

- Raised the minimum Go version in `go.mod` from 1.26.11 to 1.26.12, to pick up the standard library fixes for three vulnerabilities that `govulncheck` reported, including GO-2026-7049 in `net/http`.
- Updated the development image `Dockerfile.dev` to `golang:1.26.12-trixie` and the setup notes to Go 1.26.12.
- No change to the exported API. The OpenAPI spec version is still `2026-09-11`.

## v0.4.0, 2026-12-03

- Added `GetToken` and `GetTokenWithResponse`, with `GetTokenParams`, `GetTokenResponse`, `NewGetTokenRequest` and `ParseGetTokenResponse`. They return how the current request authenticated.
- Added the types `Token`, `TokenOwner`, `TokenType` and `TokenOwnerType`, with the constants `TokenTypeApiKey` and `TokenOwnerTypeUser`, and the per-status header types `GetTokenResponse200Headers` and its 400, 401, 402, 403, 406, 429, 503 and Default counterparts.
- `ClientInterface` and `ClientWithResponsesInterface` gained `GetToken` and `GetTokenWithResponse`, so any type that implements them, such as a test mock, must add them.
- Renamed the parameter types `LovableBeta` and `LovableVersion` to `LovableBetaParameter` and `LovableVersionParameter`. Code that names the old types must change.
- Added the response aliases `BadRequest`, `Unauthorized`, `PaymentRequired`, `Forbidden`, `NotAcceptable`, `TooManyRequests`, `ServiceUnavailable` and `DefaultError`, all equal to `ErrorResponse`.

## v0.3.2, 2026-11-26

- Documentation only. The comments on `WorkspaceInsightsProject.ActivityGroup` and the `WorkspaceInsightsProjectActivityGroup` type now say that a project that was never edited is `older`, not null.
- Updated the `ListSecurityInsightProjectsParams` comments. `ActivityGroup` now describes the time since the last edit, and says never-edited projects are older. `SortBy` now says `last_edited_at` puts never-edited projects last when descending and first when ascending.
- Updated the documentation on `ListProjects`, `ListProjectsWithResponse` and the matching `ClientInterface` and `ClientWithResponsesInterface` methods. Projects without a last edit now sort last, instead of falling back to their update time.

## v0.3.1, 2026-11-20

- Updated the documentation on `UpdatePublishSettings`, `UpdatePublishSettingsWithBody`, `UpdatePublishSettingsWithResponse` and `UpdatePublishSettingsWithBodyWithResponse`, and on the matching `ClientInterface` and `ClientWithResponsesInterface` methods. A published app gets the same checks as publishing. Making it public can fail with 400 `security_critical_findings` or `pii_findings_unresolved`. Making it private can fail with 400 `app_mcp_unauthenticated_private`.
- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.11, to pick up the `net/http` fix for GO-2026-6859 that `govulncheck` reported.
- Updated the development image `Dockerfile.dev` and the setup notes to Go 1.26.11.

## v0.3.0, 2026-11-05

- Added `ListWorkspaceFolders` and `ListWorkspaceFoldersWithResponse`, with `ListWorkspaceFoldersParams`, `ListWorkspaceFoldersResponse`, `NewListWorkspaceFoldersRequest` and `ParseListWorkspaceFoldersResponse`. They list the folders of a workspace from `/v1/workspaces/{workspace_id}/folders`.
- Added the types `WorkspaceFolder` and `WorkspaceFolderPage`, and the per-status header types `ListWorkspaceFoldersResponse200Headers` and its 400, 401, 402, 403, 404, 406, 429, 503 and Default counterparts.
- `ClientInterface` and `ClientWithResponsesInterface` gained the new methods, so any type that implements them, such as a test mock, must add them.
- Added `Project.FolderId` and `Project.IsRemix`, `ProjectSummary.FolderId` and `WorkspaceInsightsProject.FolderId`.
- Added the `FolderId` and `IsInFolder` query filters to `ListProjectsParams` and `ListSecurityInsightProjectsParams`.
- The contract test fixture `testProject` in `client_test.go` now includes `folder_id` and `is_remix`, to match the regenerated `Project` type.

## v0.2.1, 2026-11-02

- Documentation only. The comments on `PublishProject`, `PublishProjectWithBody`, `PublishProjectWithResponse` and `PublishProjectWithBodyWithResponse`, and on the matching `ClientInterface` and `ClientWithResponsesInterface` methods, now say that when the workspace blocks publishing on critical security findings, the quick security scan runs first on the version being published. Unresolved findings fail the request with 400 `security_critical_findings`.

## v0.2.0, 2026-10-28

- Added `ListProjectCollaborators` and `ListProjectCollaboratorsWithResponse`, with `ListProjectCollaboratorsParams`, `ListProjectCollaboratorsResponse`, `NewListProjectCollaboratorsRequest` and `ParseListProjectCollaboratorsResponse`. They list the collaborators of a project.
- Added the types `ProjectCollaborator`, `ProjectCollaboratorPage` and `ProjectCollaboratorAccessLevel`, with the constants `ProjectCollaboratorAccessLevelNone`, `Read`, `Write`, `Admin` and `Owner`.
- `ClientInterface` and `ClientWithResponsesInterface` gained the new methods, so any type that implements them, such as a test mock, must add them.
- Added `WorkspaceMember.Email` and `WorkspaceMember.JoinedAt`.
- Added `WorkspaceMemberDetails.Role` and the `WorkspaceMemberDetailsRole` type, with the constants `WorkspaceMemberDetailsRoleWorkspaceOwner`, `WorkspaceAdmin`, `WorkspaceEditor`, `WorkspaceViewer` and `ExternalCollaborator`. The API may add more values.
- The spec patch tool now drops the `webhooks` section before generation. oapi-codegen produced webhook aliases without their target types, so the client did not compile. The client never calls webhooks.

## v0.1.4, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.3, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.

## v0.1.2, 2026-10-20

- Documentation only. The `WorkspaceInsightsProject.MatchedReason` comment no longer says the value can be missing from `review_priority_explanation`.
- The `ListSecurityInsightProjectsParams.FindingTypeId` comment now says finding filters use the same category rules as `project_count`, and that a project matching a more specific related type is excluded from the broader type.

## v0.1.1, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.0, 2026-10-17

- Added `lovable`, a REST client generated with oapi-codegen from Lovable's OpenAPI 3.1.0 document, spec version `2026-09-11`, at https://api.lovable.dev/v1/openapi.yaml. It covers all 24 operations across 20 paths: projects, publishing and deployment status, preview embed URLs, analytics, personal data findings, security scans, workspaces, groups and members.
- Number fields use `float64`. Required nullable fields preserve JSON null with `nullable.Nullable[T]`.
- `make generate` downloads the spec, converts nullable type lists, null enum entries and schema example arrays into OpenAPI 3.0.3 form, and regenerates the client. The spec is not committed.
- Added HTTP contract tests, the compiled README example, vendored dependencies, development tooling, CI workflows and the `go-lovable` agent skill.
