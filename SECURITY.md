# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability, suspect a tampered release binary, or observe unexpected security behavior in **KeyKeyWin**, please report it privately rather than opening a public issue:

- **Preferred:** Use GitHub's private vulnerability reporting via the **Security -> Advisories -> Report a vulnerability** tab on [`keithligh/KeyKeyWin`](https://github.com/keithligh/KeyKeyWin/security).
- **Maintainer contact:** [keithli.com](https://keithli.com/) or [LinkedIn](https://www.linkedin.com/in/keithlihk/).

Please include the affected version (`vX.Y.Z`), file SHA-256 hash (if applicable), and reproduction steps. Reports involving tampered or unauthorized release artifacts are treated as critical security incidents.

---

## Verifying Official Releases

Official Windows releases are built exclusively by automated GitHub Actions workflows ([`.github/workflows/ci-release.yml`](.github/workflows/ci-release.yml)) on GitHub-hosted runners and published only on [`keithligh/KeyKeyWin/releases`](https://github.com/keithligh/KeyKeyWin/releases).

1. **Checksums (`SHA256SUMS.txt`):** Compare the SHA-256 digest of your downloaded `KeyKeyWin-Setup-<version>.exe` or `KeyKeyWin-Portable-<version>-win11.zip` against the `SHA256SUMS.txt` file attached to the matching GitHub Release.
2. **GitHub Build Provenance Attestations (`v1.1.3` onward):** Starting with `v1.1.3`, tagged releases publish Sigstore-backed SLSA build provenance attestations via GitHub Artifact Attestations (`actions/attest-build-provenance`), verifiable on the repository's **Actions -> Attestations** tab or with the GitHub CLI (`gh attestation verify <file> --owner keithligh`). Releases `v1.1.2` and earlier predate build provenance attestations and are verifiable via `SHA256SUMS.txt`.
3. **Authenticode Digital Signature (once active):** On signed releases, right-click the executable -> **Properties** -> **Digital Signatures** and verify a valid signature issued to **SignPath Foundation**.

---

## Code Signing Policy

- **Program:** [SignPath Foundation](https://signpath.org/) (free code signing for open-source projects via [SignPath.io](https://signpath.io/)).
- **Current Status:** **Pending enrollment.** Releases published prior to enrollment approval remain unsigned GitHub Actions builds (`v1.1.2` and earlier are verifiable via `SHA256SUMS.txt`; `v1.1.3` onward are verifiable via both `SHA256SUMS.txt` and GitHub build provenance attestations).
- **Privacy Policy:** KeyKeyWin operates locally offline with zero background telemetry, analytics, or automatic network transmission; network access occurs only when a user explicitly selects *Check for Updates* or opens external links.

### Scope of Signed Artifacts (Upon Enrollment)

Only first-party executables and DLLs compiled directly from `keithligh/KeyKeyWin` source code in GitHub Actions will be signed:

- `KeyKeyWin-Setup-<version>.exe`
- `KeyKeyTSF64.dll` and `KeyKeyTSF32.dll`
- `KeyKeyPhraseHelper.dll`
- `KeyKeyPreferences.exe`
- `KeyKeyUIHost.exe`
- `KeyKeyUninstall.exe`

**Not signed:** Third-party components, external libraries, non-project binaries, and local developer workstation builds are never submitted for signing. Historical releases published prior to SignPath enrollment remain unsigned.

### Build Integrity & Governance

- **GitHub-Hosted CI Only:** All release artifacts eligible for signing are built exclusively on GitHub-hosted `windows-latest` runners directly from tracked commits/tags in `keithligh/KeyKeyWin`.
- **Automated Checks Before Signing:** Every release build runs Rust (`x86_64` + `i686`) unit tests, native C++ `KeyKeyCoreTests` & `KeyKeyTsfTests`, WinForms headless multi-DPI `--self-test` suites, PE IAT checks, and Microsoft Defender `MpCmdRun` scanning before artifact publication.
- **Manual Approval & Key Isolation:** Private signing keys never touch developer machines or CI runners; they remain isolated inside SignPath HSMs, and every release signing request requires explicit manual approval by an authorized project maintainer protected by Multi-Factor Authentication (MFA).

### Project Roles

- **Maintainer & Signing Approver:** Keith Li (`@keithligh`) — repository owner, reviewer, and release signing approver (GitHub and SignPath accounts protected by MFA).
- **Contributors:** External contributions are accepted via Pull Requests and undergo maintainer review before merge.
