# Week 1 - Day 6: Processes, System Monitoring & Packages

## Commands Practiced
- `ps aux`: Listed running processes with PIDs, users, and commands.
- `sleep` + `kill` + `pgrep`: Started a background `sleep 300` job, verified its PID, and terminated it cleanly.
- `top`: Monitored live system and process resource usage (`q` to quit).
- `sudo apt update` / `install` / `remove`: Updated package lists, checked `tree` (`2.3.2-1`), and learned why removing a metapackage-included tool can pull out `kali-linux-*` metapackages.

## Lab Summary
- Practiced inspecting and killing a background process, refreshed `apt` repositories (`1419` upgradable packages noted), checked `tree`, and restored Kali metapackages (`kali-linux-default`, `kali-system-gui`, `kali-system-cli`) after `apt remove -y tree` removed metapackage wrappers.
