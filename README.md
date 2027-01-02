# airback

Back up folders from an Android device over Wi-Fi using `sshfs`, `rsync`, and `nmap`.

Originally created by Jens Heine (`<binbash@gmx.net>`), Dennis Brossat (`<dennis.brossat@email.de>`), and Benjamin Heine (`<benjaminheine@gmx.net>`). Script version: `20270102`.

## Features

- Polls your local network for an Android device exposing SSH (default port `8022` via Termux)
- Mounts the device's shared storage (`storage`) over `sshfs` with `StrictHostKeyChecking=accept-new`
- Syncs selected folders incrementally using low-priority `rsync` (`nice -n 20`) while skipping `.thumbnails`, `.trash`, and `.trashed-*`
- Unmounts cleanly via `fusermount -z -u` after each run and on `SIGINT` (`Ctrl+C`)
- Validates configuration values before starting and cleans up the mount on `SIGTERM`
- Supports multiple mobile devices via separate config (`-u`) and log (`-l`) files
- Includes a cleanup flag (`-k`) to terminate hanging `sshfs` processes for the configured mountpoint and lazy-unmount it

## Requirements

### Client (Linux PC)

Install the required CLI tools checked by `airback.sh`:

- `rsync`
- `nice` (GNU coreutils)
- `nmap`
- `fusermount` (FUSE)
- `sshfs`
- `mountpoint` (`util-linux`)

On Debian/Ubuntu:

```bash
sudo apt-get install rsync coreutils nmap fuse sshfs mount
```

### Android Device (Termux)

1. Install Termux on your Android device and open a session.
2. Update packages:
   ```bash
   pkg upgrade
   ```
3. Install OpenSSH:
   ```bash
   pkg install openssh
   ```
4. Set a password:
   ```bash
   passwd
   ```
5. Grant access to Android shared storage (creates `~/storage`):
   ```bash
   termux-setup-storage
   ```
6. Start the SSH server (`sshd`, listens on port `8022` by default) and copy your SSH public key from the PC so unattended backups do not prompt for a password:
   ```bash
   ssh-copy-id -p 8022 <MOBILE_IP>
   ```

## Installation

Place `airback.sh` in a directory on your `PATH` (or run it directly) and make sure it is executable:

```bash
mkdir -p ~/airback
chmod +x airback.sh
cp airback.conf ~/airback/airback.conf
```

If `~/airback/airback.conf` does not exist when you run `airback.sh`, the script creates it with default values and launches the interactive setup prompt.

## Configuration (`airback.conf`)

| Variable | Default | Description |
| --- | --- | --- |
| `LOCAL_MOBILE_MOUNTPOINT_BASE` | `"${AIRBACK_ROOT_DIR}/mnt"` | Local directory where the device's `storage` folder is mounted |
| `LOCAL_BACKUP_TARGET_BASE_DIR` | `"${AIRBACK_ROOT_DIR}/backup"` | Local destination directory for synced files |
| `MOBILE_HOST` | `"192.168.1.21"` | IP address or hostname of the Android device |
| `MOBILE_PORT` | `"8022"` | SSH port on the Android device |
| `MOBILE_FOLDERS_TO_BACKUP` | `"dcim/Camera dcim/Screenshots pictures movies music"` | Space-separated folders relative to `storage` to sync |
| `RUN_AS_DAEMON` | `"1"` | `1` to keep polling and backing up periodically; `0` to run once and exit |
| `SEARCH_MOBILE_INTERVAL_SEC` | `"5"` | Seconds between `nmap` reachability checks while offline |
| `BACKUP_INTERVAL_SEC` | `"600"` | Seconds to wait after a backup cycle before the next run |
| `SLEEP_TIME_TO_WAIT_FOR_MOBILE_FLUSH` | `"1"` | Seconds to pause before unmounting after `rsync` completes |

`AIRBACK_ROOT_DIR` defaults to `$HOME/airback`, and the default logfile is `$HOME/airback/airback.log`.

## CLI Options

| Option | Description |
| --- | --- |
| `-c` | Show the active configuration file |
| `-C` | Create/update the configuration file interactively |
| `-d` | Enable debug logging and verbose output (`-v`) |
| `-D` | Run in daemon mode even if `RUN_AS_DAEMON="0"` in the config file |
| `-h` | Show usage information |
| `-k` | Kill hanging `sshfs` process(es) matching `LOCAL_MOBILE_MOUNTPOINT_BASE` and lazy-unmount |
| `-l LOGFILE` | Write logs to a custom logfile |
| `-n` | Disable logfile output (stdout only) |
| `-o` | Run one backup when the mobile is found, then exit; overrides daemon mode |
| `-S VARIABLE` | Config variable name to update (use together with `-V`) |
| `-T` | Print the current logfile and exit |
| `-t` | Follow the active logfile (`tail -f`) |
| `-u CONFIGFILE` | Use a custom configuration file |
| `-V VALUE` | New value for the variable specified with `-S` |
| `-v` | Show script version |

## Common Usage Examples

```bash
# Show help
./airback.sh -h

# Print the active config file
./airback.sh -c

# Configure interactively
./airback.sh -C

# Run in verbose debug mode
./airback.sh -d

# Run one backup when the mobile is found, then exit
./airback.sh -o

# Change the backup interval to 30 seconds
./airback.sh -S BACKUP_INTERVAL_SEC -V 30

# Clean up a hanging sshfs mount
./airback.sh -k

# Follow the logfile
./airback.sh -t

# Show the current logfile and exit
./airback.sh -T

# Configure and run separate instances for multiple devices
./airback.sh -u ~/airback/airback2.conf -l ~/airback/airback2.log -C
./airback.sh -u ~/airback/airback2.conf -l ~/airback/airback2.log
```
