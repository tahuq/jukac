# nokic

Shell history deduplication tool: nokic cleans a bash or zsh history file while keeping the newest occurrence of every command.

## Why bother

Reverse search is only as good as the list behind it. After a year, half of it is `ls`, `cd ..` and the same failed build typed nine times. The built in ignore options help from today onward but do not clean what is already there.

## Usage

```sh
nokic ~/.zsh_history --dry-run
nokic ~/.bash_history --drop '^(ls|pwd|clear)$'
nokic --merge ~/laptop_history ~/.zsh_history
```

A timestamped backup is written before anything changes.

## Formats it understands

The zsh extended format stores a start time and duration before each command, and bash can store a comment line with the epoch. Both are preserved, and multi line commands stay joined. zsh also encodes some non ASCII bytes with a meta character; nokic decodes it for matching and writes it back unchanged, a detail that naive scripts get wrong and that turns accented filenames into garbage.

## What counts as a duplicate

By default, lines that differ only in trailing whitespace are the same. `--collapse` also treats runs of spaces as one, except inside quotes. Case is never folded, since `-r` and `-R` are different requests.

## Secrets

`--scrub` removes commands that appear to carry credentials, such as an `Authorization` header passed to curl or a password flag with a value. The dry run lists matches with the secret part masked. This is a convenience and not an audit; anything that was typed should be assumed to have been readable and rotated if it mattered.

## Concurrency

Running shells hold their own copy of history and may overwrite the cleaned file on exit. nokic takes the same lock that zsh uses and warns if other interactive shells are open. The safest moment is right after closing the other terminals.

## Summary and status

It prints how many entries were read, kept and dropped, grouped by reason. Exit status is 0 after a successful rewrite or dry run and 1 if the file could not be parsed, in which case nothing is modified.

## Ordering

Kept lines remain in their original relative order, positioned where their last use happened, so recent work still sits near the end.

## Frequency report

`--stats` prints the twenty most repeated commands before removal. It is a surprisingly useful list of candidates for aliases, and of habits such as checking the same service status forty times a day.

## Merging machines

When merging, entries are interleaved by their recorded time, so the combined file reads as a single timeline. Files without timestamps are appended in the order given, placed before the current file so that local habits stay most recent. Machine specific paths are not rewritten.

## Undo

`--restore` lists the backups with their entry counts and puts the chosen one back, after first saving the current file in the same way. Backups older than ninety days are mentioned but never deleted automatically.

## Installing

Copy the script anywhere on your path and, if you like, call it from your shell's logout file so that tidying happens without thought. Use `--quiet` there to keep the session exit silent. Nothing else in your shell setup changes.
