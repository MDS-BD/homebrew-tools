# homebrew-tools

Public Homebrew tap for command-line tools released from their own GitHub Actions. Release assets are anonymous downloads; GoReleaser publishes the casks, so do not edit them by hand. Follow the [company-agnostic public package publication playbook](PUBLISHING.md) before adding or releasing a tool.

## Licensing

This tap's own material is licensed under the MIT License in [LICENSE](LICENSE). Each application project must include its own complete third-party license and notice bundle in every release archive. See [PUBLISHING.md](PUBLISHING.md#rerunning-the-license-audit) for the canonical audit rerun and [PUBLISHING.md](PUBLISHING.md#license-and-release-archive-requirements) for release requirements.

## Setup
The tap and every application's release archive must be publicly readable. Homebrew consumers install without GitHub credentials; only publishers need separately scoped credentials for tag release and tap writes. Add the public tap:

```sh
brew tap MDS-BD/tools  # Homebrew tap name; the GitHub repository is homebrew-tools
```

## Installing tools

Each tool's own repository documents its cask name, installation and upgrade commands, supported platforms, and runtime requirements. This tap stores the release-generated cask definitions; it does not maintain a separate package catalog or package-specific installation guide.

Do not edit generated casks by hand. Update the tool's source GoReleaser configuration and publish a new release instead.
