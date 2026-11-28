# Open SubSpace — Continuum-capable downloads (freeware)

**This repository holds no source code.** It publishes ready-to-run downloads of the
Open SubSpace client, bot and zone server in their **Continuum-capable** flavour: programs
that can also connect using Continuum's encryption. They are **freeware**, under their own
licence, and **they are not open source.** The downloads are on the
[releases page](https://github.com/DangerMouseUK/oss-freeware/releases).
**The only official downloads of these programs are on this repository's
[releases page](https://github.com/DangerMouseUK/oss-freeware/releases).**

## What Open SubSpace is

Open SubSpace is an open-source rebuild of the game SubSpace, written in Rust: a client, a
zone server, a headless bot and the protocol library they share. The source is public:

| Repository | What it is | Licence |
|---|---|---|
| [oss-core](https://github.com/DangerMouseUK/oss-core) | The shared protocol library and the conformance suite | MIT |
| [oss-server](https://github.com/DangerMouseUK/oss-server) | The zone server | GPL-2.0-or-later |
| [oss-client](https://github.com/DangerMouseUK/oss-client) | The game client and the headless bot | GPL-2.0-or-later |

The project's website is [osubspace.com](https://osubspace.com).

## Two flavours of each program

The client, the bot and the server each come in two flavours:

- **Open.** Built from the public repositories above and nothing else, under their
  open-source licences. It speaks SubSpace's own encryption (VIE) and OpenSec, which reaches
  every zone except those that require Continuum's encryption. Download it from the releases
  page of the repository it comes from, or build it from source.
- **Continuum-capable — this repository.** Built from the same release of the same public
  code, with **one component added that is not published**. That component, supplied by a
  private module, lets the program speak Continuum's encryption as well, so the client and
  bot can join zones that require it and the server can accept Continuum clients.

**Building the public source gives you the open flavour, not these programs.** The component
that makes the difference is not in any public repository, so no build of the public code
produces it.

**Why that one part is not open.** That component is Continuum's encryption, and publishing
its source would publish how that encryption works. So the project keeps it private on
purpose, for as long as the reasons for doing so stand.

## The downloads

Each release has one archive per program per platform, and a `SHA256SUMS.txt`:

| Download | What it is |
|---|---|
| `oss-client-continuum-capable-<version>-<platform>` | The game client. Unpack the whole archive and keep the `assets` folder beside the program. |
| `oss-bot-continuum-capable-<version>-<platform>` | The headless bot, for checking a zone or putting load on one. |
| `oss-server-continuum-capable-<version>-<platform>` | The zone server. The archive also carries `oss-biller`, which is the open program, unchanged, under its own GPL licence. |

Platforms: `windows-x64`, `linux-x64` and `macos-arm64` (Apple Silicon).

**Every download here is a development build**, published as a pre-release: early, changing
from one version to the next, and certain to have bugs.

## Licence

**Freeware.** You may use these programs for free, for any purpose, and pass them on
unmodified with their licence and notices. **No source code is provided.** The full terms are
in [`LICENSE`](LICENSE), and a copy travels inside every archive.

Parts written by others keep their own licences, which still apply: `THIRD-PARTY-NOTICES.txt`
in each archive lists them. The graphics and sounds in the client's `assets/classic` folder are
the original game's, not this project's work, and this licence does not cover them; the README
in that folder says so in full.

## Before you run them

**Windows and macOS will warn you.** These programs are not code-signed. Windows is likely to
show "Windows protected your PC" and say the publisher is unrecognised; with Smart App Control
turned on it may refuse to run them at all. macOS will refuse to open them at first, because
they are not signed or notarised. This happens because the programs are new and unsigned, not
because of anything found in them.

### Check that a download is genuine

The licence lets anyone pass these programs on, so you may have a copy from somewhere else.
You can check that it is exactly what this project published. Each release's
`SHA256SUMS.txt` is signed with the project's key, and `SHA256SUMS.txt.sig`, beside it on
the releases page, is the signature. The public half of the key is this one line:

```
oss-freeware namespaces="file" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIL30IX9bYJ2UU9v5jhY7r+o5/k0jK1ou5zMXYv7A1mAH
```

Its fingerprint is `SHA256:1D6F/oNmUflIGE2mC4sN8waEjkLkzijo+DCbREoXleE`. The same key is shown on
[osubspace.com](https://osubspace.com).

You need `ssh-keygen`, part of OpenSSH 8.1 or newer. Windows 10 and 11, macOS and Linux
usually include it; `ssh -V` shows the version.

1. **Download `SHA256SUMS.txt` and `SHA256SUMS.txt.sig` from this repository's releases
   page**, for the same version, into the folder that holds your download. Do this even if
   your copy came from somewhere else.
2. **Save the key** as a file named `allowed_signers` in that folder:
   - Windows (PowerShell): `Set-Content allowed_signers 'oss-freeware namespaces="file" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIL30IX9bYJ2UU9v5jhY7r+o5/k0jK1ou5zMXYv7A1mAH'`
   - Linux and macOS: `echo 'oss-freeware namespaces="file" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIL30IX9bYJ2UU9v5jhY7r+o5/k0jK1ou5zMXYv7A1mAH' > allowed_signers`
3. **Check the signature:**
   - Windows (PowerShell): `cmd /c "ssh-keygen -Y verify -f allowed_signers -I oss-freeware -n file -s SHA256SUMS.txt.sig < SHA256SUMS.txt"`
   - Linux and macOS: `ssh-keygen -Y verify -f allowed_signers -I oss-freeware -n file -s SHA256SUMS.txt.sig < SHA256SUMS.txt`

   It must say `Good "file" signature for oss-freeware` and end with the fingerprint above.
   On Windows, keep the `cmd /c`: PowerShell on its own cannot pass the file to the check
   unchanged. **Anything other than a good signature means the checksums file is not this
   project's. Do not run that download.**
4. **Then check your download against `SHA256SUMS.txt`**, as below.

A good signature shows that the file is the one this project published, and nothing more.

**Check your download** against `SHA256SUMS.txt` from the same release:

- Windows (PowerShell): `Get-FileHash <file> -Algorithm SHA256`, then compare it with the line
  for that file.
- Linux: `sha256sum -c --ignore-missing SHA256SUMS.txt`
- macOS: `shasum -a 256 -c --ignore-missing SHA256SUMS.txt`

**Please do not switch off your antivirus or add an exclusion for these programs.** If a
scanner reports one of them as malware, open an issue here with the scanner's name, the name
of the detection and the file it named. The project looks for the cause, and reports a false
positive to the antivirus vendor.

**If you would rather run only what you can build yourself**, use the open flavour. It builds
from source with a Rust toolchain; each repository's README says how. It reaches every zone
except those that require Continuum's encryption.

## Reporting a problem

**Open an issue in this repository** for anything about these downloads: a program that will
not start, a Continuum zone it cannot join, an antivirus warning, a missing file. If the same
problem happens with the open flavour too, the issues of the repository that program comes
from are the better place. Reports about the Continuum part are welcome, but its source and
how it works will not be discussed.

**A security problem goes privately, not in a public issue:** use
[Report a vulnerability](https://github.com/DangerMouseUK/oss-freeware/security/advisories/new)
on this repository.

---

SubSpace and Continuum are the names of the original games. Open SubSpace is an independent,
compatible implementation and is not affiliated with their authors.
