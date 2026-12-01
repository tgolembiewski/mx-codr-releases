# mx-codr releases

mx-codr adds an AI coding agent to Mendix Studio Pro. It opens as a pane (Extensions > mx-codr > Open mx-codr), where you
chat with an agent that builds and changes the app open in Studio Pro.

This repository holds only the release packages. The source is not here.

## Download

Open [Releases](../../releases) and download the `.mxmodule` file of the newest release.

## Check the file

Each release lists the file's sha256. Compare it before you import:

- macOS: `shasum -a 256 MxCodr-*.mxmodule`
- Windows (PowerShell): `Get-FileHash MxCodr-*.mxmodule -Algorithm SHA256`

## Install

1. In Studio Pro, choose App > Import module package and pick the `.mxmodule` file.
2. Restart Studio Pro.
3. Open Extensions > mx-codr > Open mx-codr.

## Requirements

- Mendix Studio Pro 11.12.1 or newer, on Windows or macOS.
- An account or API key for the agent you choose (Claude Code, Codex, Pi or GitHub Copilot CLI). mx-codr does not
  provide model access.

The package's own `README.md`, `KNOWN-ISSUES.md` and `PRIVACY.md` are inside the `.mxmodule` file, which is a zip archive.

## License

Apache License 2.0, see [LICENSE](LICENSE). Third-party notices are in the package (`THIRD_PARTY_NOTICES.txt`).
