# Releases and signing

*For developers.* How a version is numbered, how a release is cut, what the release workflow checks, and what is signed. The authorities are [CONTRIBUTING.md](https://github.com/RandyNorthrup/WinAppMigrator/blob/main/CONTRIBUTING.md#cutting-a-release), [`.github/workflows/release.yml`](https://github.com/RandyNorthrup/WinAppMigrator/blob/main/.github/workflows/release.yml), and [docs/signing.md](https://github.com/RandyNorthrup/WinAppMigrator/blob/main/docs/signing.md).

## Versions

Versions and tags have **three parts**, as in `v0.5.0`: `vX.Y.Z`. The two four-part tags from before that, `v0.4.2.0` and `v0.4.2.1`, stay as they are.

The version is written in `Cargo.toml` as the workspace `version`, and again in each path dependency under `[workspace.dependencies]`: two in 0.5.0, and four from the next release, which adds `winappmigrator-link` and `winappmigrator-client`. Every crate takes its version from the first.

## Cutting a release

1. In `Cargo.toml`, set the workspace `version` and each path dependency under `[workspace.dependencies]`. Let `Cargo.lock` follow with a `cargo build`.
2. In `CHANGELOG.md`, turn `## Unreleased` into `## X.Y.Z — YYYY-MM-DD`.
3. From the repository's root, run `cargo about generate about.hbs -o THIRD-PARTY-LICENSES.md`. A release makes its own for the zip, and this keeps the one in the repository the same.
4. Run the [checks](Building-and-Testing#the-checks), push `main`, and wait for CI to pass on that commit.
5. Tag that commit and push the tag: `git tag vX.Y.Z`, then `git push origin vX.Y.Z`.

Pushing a `v*` tag starts the release workflow.

To retry a run that failed before publishing, start the workflow by hand from that tag. If the release already exists, delete it first.

## What the release workflow does

`release.yml` has one job, **Build, sign, and publish Windows x64 release**, on `windows-latest`. Only one release run per tag goes at a time. In order:

| Step | What it checks or does |
| --- | --- |
| Check the tag matches the version | Stops unless the tag is `v` followed by the version in `Cargo.toml`. |
| Lint | `cargo clippy --locked --workspace --all-targets --all-features -- -D warnings` |
| Test | `cargo test --locked --workspace --all-features` |
| Generate third-party license attribution | Installs `cargo-about` and regenerates `THIRD-PARTY-LICENSES.md` from the dependencies really compiled in. This installs a tool from crates.io, so it runs before anything can sign in to Azure. |
| Build installer stub (release) | `cargo build --locked --release -p winappmigrator-installer` |
| Check the stub is unsigned | Stops if `Get-AuthenticodeSignature` says the stub is anything but `NotSigned`. |
| Build the client for Windows 7 and later | *Next release.* Runs `scripts/build-client.ps1`, which builds WinAppMigrator Client for Windows 7 and later. See [Building and testing](Building-and-Testing#building-it). |
| Build app with embedded stub (release) | Builds the app with `WINAPPMIGRATOR_INSTALLER_STUB` pointing at that stub. From the next release, the app also embeds the client, from where the script left it, and this step fails without it. |
| Check the app embeds the stub | Stops unless the app holds that stub byte for byte. |
| Sign in to Azure, and sign the app | Signs `winappmigrator.exe` only, with Azure Artifact Signing. |
| Check the signature | Stops unless the signature is `Valid`, the signer is `CN=Randy Northrup`, and it has a timestamp. |
| Stage release artifacts | Makes the zip, with the app, README, changelog, license, and third-party licenses, and a copy of the app named for the version. Checksums are made last, so they describe the signed files. |
| Record where the downloads were built | Makes a build-provenance [attestation](Glossary#attestation) for the zip and the exe. |
| Publish GitHub Release | Publishes the zip, the exe, and `SHA256SUMS.txt`. |

The release has three files: `WinAppMigrator-vX.Y.Z.exe`, `WinAppMigrator-vX.Y.Z-windows-x64.zip`, and `SHA256SUMS.txt`. The stub is never published on its own.

## Signing

### What is signed

| File | Signed? | Why |
| --- | --- | --- |
| `winappmigrator.exe`, the app | Yes, by the release workflow | It is what people download. The UAC prompt shows the publisher. |
| `winappmigrator-installer.exe`, the stub | **Never** | See below. It is inside the app and never published alone. |
| An installer someone builds | Only if they sign it | They are its publisher, not this project. |
| The loader of a two-file installer | Only if its builder signs it | It is the `.exe` of that installer. Its footer holds the data file's hash, so its signature covers the data file too. |
| The data file of a two-file installer | No | It is not a program. |
| The uninstaller an install leaves | Never | It is a bare copy of the stub. |
| `WinAppMigrator Client.exe`, the client (next release) | No | It is built into the app, so it travels inside the signed app, but the release workflow signs only the app, and the copy the app saves for the old PC is not signed. It is never published on its own. |

### How release signing works

Signing uses Azure Artifact Signing, with **no stored password or certificate**:

- An Azure app registration with no secrets and no certificates of its own trusts GitHub's sign-in token (OIDC) **only** for this repository's `release` environment. It is tied to the repository's and owner's fixed IDs, so a renamed or re-created repository does not inherit it.
- That identity may do one thing: sign with one certificate profile.
- The GitHub environment `release` can be used only from `v*` tags. It holds two values that identify the Azure app and tenant, which do not authenticate anything by themselves.

So only a `v*` tag can reach the signing step. A fork does not have this set up. The exact setup is in [docs/signing.md](https://github.com/RandyNorthrup/WinAppMigrator/blob/main/docs/signing.md#how-release-signing-is-set-up).

Releases before `v0.5.0` were not signed. `v0.5.0` is the first release this path ran for.

### Checking a release

```powershell
gh attestation verify .\WinAppMigrator-v0.5.0.exe --repo RandyNorthrup/WinAppMigrator
(Get-AuthenticodeSignature .\WinAppMigrator-v0.5.0.exe).SignerCertificate.Subject
```

The same `gh attestation verify` works for the zip. See [Getting started](Getting-Started#check-the-download).

### The stub is never signed

The stub installs whatever package comes after it, with administrator rights, and nothing checks who made that package. Windows leaves a file's own certificate table out of what its signature covers. So anyone holding a signed stub could hide a package inside that table, and the signature would still read as valid. This is [CVE-2013-3900](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2013-3900), and Microsoft's fix for it is opt-in and off by default. It was confirmed on Windows 11: 4 KB added this way still reported `Valid`. The result would be malware with this project's name as its verified publisher at the UAC prompt.

Three independent layers stop that:

1. **The release workflow** fails if the stub carries a signature, signs only the app, and fails unless the app holds that unsigned stub byte for byte.
2. **Building refuses a signed stub** (`refuse_signed_stub` in `archive.rs`).
3. **The stub only trusts what a signature would cover.** It reads its package, or the footer that vouches for a data file, from directly before the certificate table, never from inside it, and refuses anything after it. So even a stub signed by mistake could not be abused this way.

The uninstaller an install leaves is cut from the installer, with the package or footer and any certificate table removed, and the certificate table's location and the checksum field in the program's headers cleared. It comes out byte for byte the stub the installer was built from, and Windows reports it as `NotSigned`. The elevated tests check that, for an installer and for a loader given a valid signature from a throwaway certificate. So the uninstaller's UAC prompt says "Unknown publisher". That is the price of the rule. What makes it safe is where the uninstaller is: a folder only administrators can write to.

### Signing an installer you built

```powershell
az login
.\scripts\sign.ps1 'D:\Out\Example_installer.exe'
```

The script's defaults are this project's own account, and only work for someone with the signer role on it. Anyone else passes their own `-Endpoint`, `-Account`, and `-CertificateProfile`. It needs the .NET 8 runtime, and installs the `ArtifactSigning` PowerShell module for the current user if it is missing.

Sign only installers you built from software you are entitled to pass on, because your name goes on them. Do not offer signing as a service to others. For a two-file installer, sign the `.exe` only.

## Other protections in both executables

A signed program that runs elevated is a target for loading someone else's code under its name. Between them, the two executables:

- load the DLLs they import only from System32 (`/DEPENDENTLOADFLAG:0x800`), and DLLs loaded later likewise (`SetDefaultDllDirectories`, first thing in `main`);
- link the C runtime statically, so `VCRUNTIME140.dll` is never searched for;
- run Windows' tools by full path, with Windows' folder read from the registry, not from a variable the user controls;
- find winget by asking Windows where its package is, and check that file's signature;
- take nothing about how a window is drawn from the environment, except `WGPU_BACKEND`, which can only turn Direct3D 12 off, so `WGPU_DX12_AGILITY_SDK_PATH` cannot make Direct3D load a `D3D12Core.dll` from elsewhere;
- start every tool with a fixed environment, and a runtime's setup, DISM, or winget with a `TEMP` only administrators can write to;
- ask `whoami` whether they are elevated, and treat not knowing as a failure;
- check a runtime installer is signed by Microsoft when it is downloaded and again just before it runs;
- write the embedded stub straight into an installer, never through `%TEMP%`.

See [docs/signing.md](https://github.com/RandyNorthrup/WinAppMigrator/blob/main/docs/signing.md#other-protections-for-signed-elevated-executables).

From the next release, WinAppMigrator Client also runs elevated, from a USB drive or a shared folder. It too loads the DLLs it imports only from System32 (`/DEPENDENTLOADFLAG:0x800`, which Windows 7 ignores), links the C runtime statically, and runs Windows' tools by full path, with Windows' folder read from the registry.
