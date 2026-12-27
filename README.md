# Windows-PC — reusable Windows 7 + Photoshop CS6 VM

This repository builds a Windows 7 x64 virtual machine on a GitHub-hosted Ubuntu runner using QEMU. The build workflow extracts the user-supplied Photoshop CS6 Portable archive into the guest, creates a Startup shortcut, and attempts to launch Photoshop at first logon. It verifies the Windows boot files and Photoshop executable inside the resulting QCOW2 disk.

## Pipeline

Run **Actions → Windows 7 + Photoshop CS6 VM → Run workflow**:

- `build`: download the Windows ISO and Photoshop archive from temporary authenticated URLs, build the VM, verify its contents, encrypt the QCOW2 disk, and publish it as split encrypted assets in the `windows7-photoshop-base` GitHub Release.
- `restore`: download and decrypt that release image, then boot the prebuilt VM on the Ubuntu runner. This skips Windows installation and Photoshop extraction.

The VM image is encrypted before publication because this repository is public and the image contains proprietary application files. The encryption key is stored only as the `WINDOWS_VM_ENCRYPTION_KEY` GitHub Actions secret. Do not commit the plaintext QCOW2 image or the encryption key.

## Required repository secrets

- `WINDOWS7_ISO_URL` — temporary HTTPS download URL for the Windows 7 ISO (build only).
- `PHOTOSHOP_ZIP_URL` — temporary HTTPS download URL for the supplied Photoshop archive (build only).
- `WINDOWS_VM_ENCRYPTION_KEY` — generated random encryption key used for release storage and restore.

## Important limits

- The VM image pipeline runs on an ephemeral GitHub Actions runner. The VM exists only for the duration of a workflow run; `restore` boots the saved image again on a fresh runner.
- GitHub-hosted runners may not expose KVM. QEMU then uses software emulation (TCG), which makes Windows installation substantially slower.
- The workflow does not bypass Windows or Adobe licensing, activation, or sign-in. Use properly licensed media and activate Photoshop through the normal supported process.
- The release stores encrypted image chunks, not plaintext Windows/Photoshop binaries. Keep the encryption secret private and restrict repository administration.

## Windows 11 Docker VM — experimental 1 GB profile

A separate Compose profile is provided in `compose.windows11-1gb.yml`. It configures Windows 11, 1 GB guest RAM, 2 vCPUs, a 32 GB persistent disk, KVM acceleration, and localhost-only web/RDP ports.

Start it on a Linux host that has Docker Compose and a working `/dev/kvm` device:

```bash
cp .env.example .env
# Set WINDOWS_PASSWORD in .env to a strong password.
docker compose -f compose.windows11-1gb.yml pull
docker compose -f compose.windows11-1gb.yml up -d
docker compose -f compose.windows11-1gb.yml logs -f windows11
```

Open `http://127.0.0.1:8006` on the host. VM state persists in `./windows11-1gb`; RDP listens on localhost port 3389.

**Compatibility note:** this 1 GB profile is experimental and is below the upstream `dockurr/windows` published minimum of 2 GB available RAM. `RAM_CHECK=N` disables its preflight memory check; it does not make 1 GB officially supported or guarantee Windows 11 will boot or run reliably. The host must expose KVM to the container. This profile is configuration only: it does not create a remote host or deploy itself to Nevatal Cloud.

Upstream project and license: https://github.com/dockur/windows (MIT). Windows installation media is downloaded by the upstream container; the user remains responsible for valid Windows licensing.
