# Windows-PC — temporary Windows 10 VM

This repository tests a Windows 10 Enterprise LTSC 2019 x86 virtual machine using QEMU inside Docker on a GitHub-hosted Ubuntu runner.

## Current workflow

Run **Actions → Tiny10 Windows 10 VM (standalone)**. The workflow downloads the pinned Tiny10 ISO, checks its SHA-256, creates unattended setup media, starts QEMU inside Docker, and checks the resulting virtual disk for Windows boot files.

The current installation media is an unofficial Tiny10 build. It is not an official Microsoft ISO. The embedded Windows setup key is an installation client key only; it does not activate Windows or grant a license.

## Important limitations

- GitHub-hosted runners are temporary. The VM and its virtual disk are deleted when the workflow ends.
- The repository is public. The workflow intentionally does not publish the VM disk or store it in a public Actions artifact.
- Remote noVNC access is temporary and protected by HTTP Basic Authentication. Its URL and credentials are valid only while the workflow job is running.
- Persistent remote Windows requires a private storage destination or a persistent computer. Neither is configured by this workflow.
- Do not commit VM disks, passwords, encryption keys, or private credentials.
- The separate Windows 11 Compose profile is experimental and is not part of the Tiny10 workflow.
