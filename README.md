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

- The VM is QEMU running inside an ephemeral Ubuntu GitHub Actions runner. The VM exists only for the duration of a workflow run; `restore` boots the saved image again on a fresh runner.
- GitHub-hosted runners may not expose KVM. QEMU then uses software emulation (TCG), which makes Windows 7 installation substantially slower. Set `run_minutes` high enough for first installation; the default is 300 minutes.
- The workflow does not bypass Windows or Adobe licensing, activation, or sign-in. Use properly licensed media and activate Photoshop through the normal supported process. A successful file check is not proof of activation or of a successful interactive Photoshop session.
- The release stores encrypted image chunks, not plaintext Windows/Photoshop binaries. Keep the encryption secret private and restrict repository administration.
