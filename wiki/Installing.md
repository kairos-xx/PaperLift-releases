# Installing

Download from the [latest release](https://github.com/kairos-xx/PaperLift-releases/releases/latest).

## macOS (Apple Silicon)

1. Unzip `PaperLift-macos-arm64.zip` and move **PaperLift** to Applications.
2. The app is not signed with an Apple certificate. Open it once, then choose
   **Open Anyway** in System Settings, Privacy & Security.

Installed copies check for updates at startup, ask before installing, accept
only releases signed with the PaperLift update key, and offer the previous
version back if a new one does not start.

## Linux

```bash
sha256sum -c PaperLift-linux-amd64.tar.gz.sha256
tar -xzf PaperLift-linux-amd64.tar.gz
./PaperLift/PaperLift
```

Use the `arm64` files on ARM machines. The x64 build was made on Debian 12
(glibc 2.36); the ARM64 build needs glibc 2.39 or newer, as in Ubuntu 24.04.
You also need the usual desktop libraries Qt relies on, such as `libnss3`,
`libxkbcommon` and `libxcomposite`.

The Linux builds are new: they were checked to start without a display, not
tried on a desktop. They do not update themselves.

## Windows

No Windows build is available yet.
