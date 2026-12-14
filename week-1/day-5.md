# Week 1 - Day 5: Searching Files, Text & Piping

## Commands & Operators Practiced
- `find`: Searches for files and directories by name or type (`find ~/Day5-search -type f`).
- `grep`: Searches inside files for matching lines (`-i` ignores case, `-n` shows line numbers, `-v` inverts matches).
- `head` / `tail`: Prints the first or last lines of a file (`-n 2` shows two lines).
- `|` (Pipe): Passes output from one command straight into another command (`cat logs/auth.log | grep "sshd" | grep -v "Accepted"`).
- `>` / `>>`: Redirects command output to a file (`>` overwrites existing content; `>>` appends new lines to the end).

## Lab Summary
- Created `~/Day5-search/logs/auth.log` and `notes.txt`, located files with `find`, filtered failed SSH logins and IP matches with `grep` and pipes, inspected line slices with `head` and `tail`, and tested `>` vs. `>>` redirection.
- Remembered to keep `EOF` clean without spaces (`cat << 'EOF'`) and avoid writing to `logs/auth.log` while already inside the `logs` folder.
