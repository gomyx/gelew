# gelew

Environment file linter: gelew checks dotenv files for mistakes that different loaders interpret differently, before a deploy finds them for you.

## The problem

There is no specification for dotenv. One library strips inline comments, another keeps them as part of the value, and a shell that sources the same file does a third thing entirely. A password containing `#` or `$` is the usual way people learn this.

## Quick start

```sh
gelew .env .env.production
gelew --against .env.example .env
```

The second form also reports keys present in the template and missing from the real file, and the reverse.

## Rules

- Duplicate keys, where loaders disagree on whether first or last wins.
- Spaces around the equals sign, which a shell reads as a command.
- Unquoted values containing a hash preceded by whitespace.
- Dollar signs in double quotes that some tools expand and others leave alone.
- A missing final newline, after which appended entries merge with the last one.
- Windows line endings, which leave a carriage return inside every value.
- Keys with hyphens or leading digits.

## Privacy

Values are never printed. A finding names the file, line number, key and rule, and describes the offending character without quoting the text around it. This makes it safe to run in a build log that many people can read.

## Fixing

`--fix` rewrites only what can be changed without altering meaning under any common loader: line endings, the final newline and spaces around the equals sign. Quoting is left to you, because choosing it requires knowing what the author meant. The original is kept beside the new file with a `.bak` suffix.

## Silencing a rule

A comment of the form `# gelew-ignore dollar` on the preceding line suppresses that rule for one entry. There is no global off switch; if a rule is wrong for your loader, pass `--loader node` or `--loader compose` and the set of checks adjusts to that parser's behaviour.

## Exit status

Returns 0 for a clean file, 1 when findings were reported and 2 when an input was not found.

## Loader profiles

Each profile encodes observed behaviour of a specific parser: how it treats quotes, whether it interpolates, and what it does with `export` prefixes. The default profile is the strictest and reports anything that any of them would read differently. Narrowing to one profile reduces noise when a single runtime reads the file.

## Multiline values

Private keys and certificates are often pasted across several lines inside double quotes. Some readers support that and some stop at the first newline, leaving a truncated key that fails much later with a confusing cryptography error. gelew reports such values under their own rule and suggests base64 encoding the material when portability matters.

## Continuous use

A pre-commit hook on the template file keeps the example honest as new settings are added. Real environment files should stay out of version control, and the tool warns when it sees one that git is tracking.

## Output for editors

`--format unix` prints findings as path, line and message separated by colons, which most editors can jump through directly. Continuous integration logs show the same lines unchanged.
