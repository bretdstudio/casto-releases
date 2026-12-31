# Casto Server

Host your music on your own Linux server and listen from a web browser or the Casto iOS app. The server owner can create separate accounts for other listeners.

## Install on Linux

Check [Releases](https://github.com/bretdstudio/casto-releases/releases) for a published version before running the command below. The installer link becomes active with the first stable release.

You'll need a Linux server with an Intel or AMD 64-bit processor or an ARM64 processor, Docker Engine, Docker Compose v2, and curl. Run the command as a user who can access Docker.

```bash
curl -fsSL https://github.com/bretdstudio/casto-releases/releases/latest/download/install.sh | bash
```

The command downloads the [latest installer](https://github.com/bretdstudio/casto-releases/releases/latest/download/install.sh), which checks the server architecture and verifies the matching server image before loading it into Docker. You can also download and inspect the script before running it.

## Set up your library

1. Open the address printed in the terminal on your trusted home network. The default port is 48484.
2. Enter the one-time setup code, name your server and create the owner account. Keep the code private.
3. Once signed in, browse the available folders and select **Scan this folder**. You can choose later in **Preferences → Administration → Library**.

The installer makes `~/casto/music` and common music directories available read-only. For music stored elsewhere, add a read-only Docker mount under `/music` and recreate the container. Casto waits for your selection before scanning.

Keep the server on your local network unless you have configured secure remote access.
