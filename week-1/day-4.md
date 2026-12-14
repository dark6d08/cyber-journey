# Week 1 - Day 4: Users & Permissions

## Commands & Concepts Practiced
- `whoami`: Prints the active username (`kali`).
- `id`: Displays user ID (`uid`), primary group ID (`gid`), and group memberships (including `sudo`).
- `sudo`: Runs a command with elevated (`root`) privileges—used carefully because `root` has full system access.
- `chmod`: Changes file permission modes (read `r`, write `w`, execute `x`) for owner, group, and others (such as `chmod +x` or `chmod 600`).
- `chown`: Changes file ownership (`user:group`, such as `root:root` and back to `kali:kali`) and requires elevated privileges when changing to `root`.

## Lab Summary
- Verified `./run.sh` failed with `permission denied` before adding execute permission (`-rw-rw-r--`), ran it after `chmod +x`, restricted it with `chmod 600` (`-rw-------`), and tested `sudo chown` back and forth between `root:root` and `kali:kali`.
