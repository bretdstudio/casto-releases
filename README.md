# Casto Server

Host your music on your own Linux server and listen from a web browser or the Casto iOS app. The server owner can create separate accounts for other listeners.

## Install on Linux

This command installs the [latest public release](https://github.com/bretdstudio/casto-releases/releases/latest).

You'll need a Linux server with an Intel or AMD 64-bit processor or an ARM64 processor, Docker Engine, Docker Compose v2, and curl. Run the command as a regular user with access to Docker and read access to your music.

```bash
curl -fsSL https://github.com/bretdstudio/casto-releases/releases/latest/download/install.sh | bash
```

The command downloads the [latest installer](https://github.com/bretdstudio/casto-releases/releases/latest/download/install.sh), which checks the server architecture and verifies the matching server image before loading it into Docker. You can also download and inspect the script before running it.

## Set up your library

1. Open the address printed in the terminal on your trusted home network. The default port is 48484.
2. Enter the one-time setup code, name your server and create the owner account. Keep the code private.
3. Once signed in, browse the available folders and select **Scan this folder**. You can choose later in **Preferences → Administration → Library**.

To sign in on iOS, enter the full server address and the same username and password you use in the browser. If your app shows **Sign In Manually**, choose that option. The one-time setup code is only for creating the server owner.

### USB drives and other folders

Mount the drive on your Linux server. Choose it under **All locations**, use **Browse server**, or paste the full server path, such as `/media/alex/USB Music/Albums`, and select **Open**. Refresh if you just connected the drive. Choose a folder on the drive itself and confirm the scan. If you disconnect it, reconnect it at the same mount point and rescan. Casto checks the mount point, so keep it consistent.

The default installer runs a local helper under the installing account. Only the owner can browse the server and select a library. The helper can list readable folders and pass read-only music and cover files to Casto through a private Unix socket. It skips hidden folders, symlinks, Casto config and cache directories, and the Linux system trees `/dev`, `/sys` and `/proc`. It opens no network ports.

On systemd hosts, check the helper with `systemctl --user status 'casto-storage-*'`. If the installer prints a `loginctl enable-linger` command, run it for availability after logout and reboot. Without systemd, add the startup command printed by the installer to your server's startup tasks. To restrict music browsing to the Docker mount, replace `| bash` with `| CASTO_STORAGE=0 bash` on first install. In that mode you can browse only the music mount, which defaults to `~/casto/music`.

## Update an existing release installation

From Casto Server 0.5.0 onward, sign in as the server owner and open **Preferences → Administration → Software updates**. Choose **Check for updates**, review the release notes, then select **Update now → Install and restart**. The page reconnects after the restart.

Casto checks GitHub daily by default. Automatic installation is off. To enable it, select **Install updates automatically**, choose a time in the server’s time zone and save your preferences. A scheduled update can interrupt playback. Casto skips automatic retries of a failed version. You can retry it manually.

The Linux installer runs a separate updater as the installing account. It needs Docker access. Casto communicates over a local socket and does not mount the Docker socket into the web container. The updater checks the latest stable release from this repository, verifies the image against GitHub’s SHA-256 digest and backs up the database before switching versions. If the new server fails its startup checks, it attempts to restore the previous image and database. Check **Update history** for the result.

Backups under `~/casto/updates/backups/` contain account and session data. Keep them private, review disk usage and remove older copies when you no longer need them. Back up your music separately. On systemd hosts you can check the updater with `systemctl --user status 'casto-updater-*'`. If you installed as root, omit `--user`. Without systemd, add the printed startup commands to your server’s startup tasks.

### Upgrading from 0.4.0 or earlier

Use this terminal command once to add web updates. It also works as a manual fallback. Download a database backup from Administration first. Run this command as the same Linux user who installed Casto. If you used a custom `CASTO_HOME`, export it again first.

```bash
curl -fsSL https://github.com/bretdstudio/casto-releases/releases/latest/download/install.sh | bash -s -- --update
```

Your existing folder selection and Docker mounts stay in place. Open **Preferences → Administration → Library → All locations** to change folders, then choose **Save and rescan**. Changing the path to existing files can affect playlist entries and listener folder restrictions. Installations with a custom `CASTO_MUSIC` stay restricted to that mount unless you explicitly use `| CASTO_STORAGE=1 bash -s -- --update`.

## Track and album menus

Right-click a track or album in the web player. On a touchscreen, tap **…** or press and hold. With a keyboard, focus a track or album control and press **Shift+F10**. Use the arrow keys to choose an action and **Escape** to dismiss the menu.

Owners and administrators can choose **Edit track details**, **Edit album details** or **Change album artwork**. Album edits apply to all tracks shown on that album. Leave a mixed genre field blank to keep each track’s genre. Casto saves shared edits and uploaded covers in the database and leaves the original files unchanged.

## Follow a library scan

Casto shows scan progress below the web player’s toolbar and in **Preferences → Administration**. While Casto looks through folders, it shows how many folders it has checked and how many audio files it has found. Once it knows the total, the bar shows the percentage of files checked, including skipped files. Owners and administrators without folder restrictions can also see the current filename.

You can keep listening, navigate to another view or reload the page during a scan. The completion message lists indexed tracks and any skipped files or removed entries. Open **Administration → Overview** to see the latest result again. **Activity** contains earlier scan messages. If a scan stops, check folder access or reconnect the music drive before trying again.

## Find album artwork

As the owner or an administrator, right-click an album and choose **Find album artwork**. On a touchscreen, tap **…** or press and hold. Search by artist and album, select an edition for a larger preview, then choose **Save artwork**. You can also upload a JPEG, PNG or WebP image. From **Edit album details** or **Change album artwork**, choose **Use artwork** and save the editor to commit your changes.

To fill gaps across the library, open **Preferences → Administration → Library → Missing artwork → Review**. Choose **Search all** or open an individual album. Preview a cover and choose **Approve cover**, or skip the album. You can change the search, undo an approval or pause the queue. Choose **Apply approved** to save the selections for all listeners. Keep the review open until you apply them. Unsaved selections are local to that window.

Online searches send the artist and album title to MusicBrainz and request images from the Cover Art Archive and its Internet Archive mirrors. Library scans stay local. The server needs internet access for searches. Availability and image quality vary by release. Saved covers live in the Casto database, survive rescans and are included in database backups. Your music files stay unchanged.

## Duplicate artist names

The artist list uses **Album artist** and falls back to the song artist when that field is blank. Casto groups differences in capitalization, spacing, common invisible characters and equivalent encodings of accented letters. It displays the most common spelling across the albums you can see. Your files and individual album credits stay unchanged.

If an artist still appears twice, right-click an album from each row and choose **Edit album details**. Compare **Album artist** on both. Differences in punctuation, accents and featured artists are kept separate. To group the albums, use the same album artist on both and keep guest credits in the song’s **Artist** field.

## Fix a split album

Casto ignores capitalization and extra spaces in album titles and album artists. If a song has no year, Casto groups it with the only matching dated release. When multiple release years match, the undated songs stay separate so you can choose the right edition.

Owners and administrators can right-click a song and choose **Move to album** or right-click a duplicate album and choose **Merge with another album**. On touchscreens, use **…**. Search by title, artist or year, then check the destination and confirm. The changes apply to everyone. Music files stay in place and personal tags follow merged albums.

## Playlists and tags

Each listener has their own playlists and custom album tags. In the web player, choose **Playlists → New playlist** to add songs and arrange their order. Choose **Tags → New tag** to group albums, or use the tag button on an album. Automatic genres appear separately below your personal tags. To hide that section, turn off **Preferences → Appearance → Show genres in Tags**. Genres remain searchable. Your choice follows your account across browsers and leaves other listeners’ settings unchanged.

Open a collection and select **Edit playlist** or **Edit tag** to rename it, change its contents or delete it. Deleting a collection leaves your music files intact.

## Remote access

Keep the server on your local network unless you have configured secure remote access.
