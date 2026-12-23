# mukison

mukison is a small command-line program. You run it from a terminal, hand it something to look at, and read what comes back. It is meant for the moment before a chore becomes a headache: a quick pass over your material, a plain report, and a clear signal that a script can act on. Nothing runs in a browser, and there is no account to create.

The rest of this page walks through the jobs you are likely to do with it, in the order you will probably meet them. Start by getting the program onto your machine, then run it once on a short sample, and only after that bother with saved settings. Most people find that the defaults are sensible enough for the first few weeks of use, and they adjust things once a real habit has formed.

## What it does for you

mukison is an email address validator written in Python. Give it a list and it tells you which entries are well formed and which would bounce a form or break an import: a missing at sign, a doubled dot, a stray space, an empty part before or after the separator. The main feature is that every rejected line comes back with its reason, so you can repair the source without guessing. Settings such as limits can be kept in a config file.

## Get it installed

Copy the single file named `mukison` somewhere on your path and make it executable. If you would rather compile your own, build it from source and use the binary that results.

## Run a check

Test one entry you are unsure about:

```bash
mukison ada@example.test
```

Test a whole list, one entry per line:

```bash
mukison --file signups.txt --batch-size 4096
```

## Tune the run

Put values you use every day in `.mukison.toml`, and override them per run when needed.

| Flag | Use it when | Default |
|---|---|---|
| `--file` | the entries live in a text file | none |
| `--batch-size` | you want to process lines in smaller groups | 4096, which is also the maximum |
| `--timeout` | a run should give up sooner or later | 10 seconds |
| `--port` | the local service port clashes with something | 20670 |
| `--config` | the settings file sits elsewhere | `.mukison.toml` |

## React to the result

In a shell script, branch on the status the program returns:

- `0`: ok, every entry passed.
- `1`: problems found, at least one entry was rejected.
- `2`: bad input, such as an unreadable file or a mistyped flag.

## Sample report

```
line 3   maria.lopez@@example.test    two at signs
line 8   j..doe@example.test          consecutive dots
line 11  sam@                         nothing after the at sign
checked 14, rejected 3
```

Fix the three lines, run the same command again, and you should get a clean pass.

## Know the limits

A well-formed string is not a working mailbox. mukison judges shape, so it cannot say whether anyone reads messages sent there, whether the domain accepts mail today, or whether a person typed a neighbour's name by mistake. Use a confirmation message when ownership matters.

It is also strict on purpose. Some unusual but legal forms, such as quoted local parts, are rare enough in real signup data that you should look at those rejections by eye before deleting anything. Lists longer than one group are handled in several passes, so very large files take proportionally longer.

A good habit is to run the check at the edge where data arrives. Before importing a spreadsheet of subscribers, pipe the exported column into a file, run it through, and send the rejected lines back to whoever collected them while the context is still fresh. Doing this weekly keeps the pile of bad entries small. Doing it once a year means hundreds of lines that nobody remembers typing, and most of those will simply be thrown away. Keep the original export untouched, work on a copy, and you can always explain why an entry disappeared.

Organisations accumulating registrations from several acquisition channels frequently discover inconsistencies originating in particular collection interfaces, and systematically categorising rejected entries facilitates identification of the responsible application.
