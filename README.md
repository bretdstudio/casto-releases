# Casto Server

Host your music on your own Linux server and listen from a web browser or the Casto iOS app. The server owner can create separate accounts for other listeners.

## Install on Linux

This command installs the [latest public release](https://github.com/bretdstudio/casto-releases/releases/latest).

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

## Playlists and tags

Each listener has their own playlists and custom album tags. In the web player, choose **Playlists → New playlist** to add songs and arrange their order. Choose **Tags → New tag** to group albums, or use the tag button on an album. Automatic genres appear separately below your personal tags.

Open a collection and select **Edit playlist** or **Edit tag** to rename it, change its contents or delete it. Deleting a collection leaves your music files intact.

## Remote access

Keep the server on your local network unless you have configured secure remote access.
