# Code signing policy

This policy covers the Windows releases of [Pi Bot](https://github.com/pibotspace/PiBot).

**Status:** Pi Bot is preparing its application to SignPath Foundation. Windows releases are not
signed yet; once they are, the release notes will say so and this line will change. macOS releases
are signed with an Apple Developer ID and notarized by Apple, which is separate from this policy.

For signed Windows releases: free code signing provided by
[SignPath.io](https://about.signpath.io), certificate by
[SignPath Foundation](https://signpath.org).

## Team roles

- **Committers and reviewers:** [members of the pibotspace organization](https://github.com/orgs/pibotspace/people)
  with write access to this repository. A change from anyone else is reviewed by one of them before
  it is merged.
- **Approvers:** [@w01fb0ss](https://github.com/w01fb0ss), the project owner. Every release needs
  this person's manual approval before it is signed.

Everyone in these roles must use multi-factor authentication for GitHub and for SignPath.

## What is signed

- Only Pi Bot's own Windows programs and installers, built from a version tag of this repository by
  [GitHub Actions](.github/workflows/release.yml). Nothing built on a personal computer is signed.
- Pi Bot is licensed under the [Apache License 2.0](LICENSE). Its native input engine,
  [pibot-skydive](https://github.com/pibotspace/pibot-skydive), is open source under the same
  licence; the exact commit and the SHA-256 of each file are pinned in
  [input-guard.json](apps/desktop/scripts/package/input-guard.json).
- Other open-source components in the installer keep their own licences and, where they have one,
  their own signatures. They are not signed in Pi Bot's name.
- Each release comes with `SHA256SUMS` to check the downloads.

## Privacy policy

Pi Bot has no telemetry and sends no automatic crash reports. Some features connect to the internet,
for example update checks, which are on by default, and the model provider you set up. Every
connection, who receives it, what is sent and how to turn it off is listed in
[Outbound connections](docs/privacy/en/outbound-connections.md)
([中文](docs/privacy/zh/outbound-connections.md)).

## System changes and uninstalling

Pi Bot asks before it changes system settings, for example to set up the Windows sandbox, and says
what will change. To uninstall it, open Windows **Settings › Apps › Installed apps**, find Pi Bot and
choose **Uninstall**. Your chats and settings stay in the data folder until you delete it; see
[Updates and data](docs/guide/en/12-updates-and-data.md).

## Reporting a problem

If a file signed for Pi Bot looks wrong or behaves unexpectedly, report it privately as described in
[SECURITY.md](SECURITY.md). We investigate every report, and will ask SignPath Foundation to revoke a
signature that was misused.
