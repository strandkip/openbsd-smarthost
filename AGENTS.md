# openbsd-smarthost: context for agents

Read the [Strandkip conventions](https://github.com/strandkip/conventions)
first. This file covers what is specific to openbsd-smarthost. README.md
says what it does and how to use it.

## What it is

One script, `openbsd-smarthost`, run as root on OpenBSD, that sends all
of a box's mail through an authenticated smart host and points root's
mail at a person. It writes `/etc/mail/smtpd.conf`, `secrets`,
`aliases` and `mailname`, and the admin user's `~/.forward`, changing
only what needs changing, and reports what the DNS lacks without
changing it. The configuration is a shell fragment that it sources.

## Rules learnt so far

- It runs under OpenBSD's `/bin/sh` alone, and checks for that. The
  password is handled only by shell builtins, so that ps(1) never shows
  it: `read`, and ksh's `print`, since OpenBSD's sh has no `printf`
  builtin. That is the one departure from POSIX sh, on purpose. No
  here-documents near the password either: they become temporary
  files.
- Values from the configuration end up in smtpd.conf, aliases(5) and
  `~/.forward`, so `check_value` refuses anything that would need
  quoting there, line breaks included.
- Root writes nothing in the admin user's home directory, and reads
  nothing there: `as_admin` does it as that user, through su(1), so that
  what root may do never depends on what the user has put there.
- Only `smtps://` and `smtp+tls://` smart hosts, since a password is
  sent to them. smtpd checks their certificates whether or not the action
  says `tls` (`mta_tls_init()` in its mta_session.c, read in December
  2026), but the configuration says it, so that nobody has to look it up.
- The script predates the conventions' shell style and is indented
  with tabs; keep to that within it.

## Testing

There is no regress suite yet: the script needs OpenBSD, root, and
smtpd. `sh -n openbsd-smarthost` checks the syntax, and `-n`, a dry
run, shows what it would change without changing it. Test on an
OpenBSD machine kept for the purpose, not one whose mail matters.

## Review

`.github/workflows/review.yml` has Lumo review each pull request once,
when it is opened or marked ready, as strandkip/conventions decision
0011 describes. Check each finding against the code and answer it by
number before changing anything; add the label `review` to ask again.
Once every finding is answered, add the label `answered`: Lumo then
checks the answers against the code, once, and labels the pull
request `consensus` or `no-consensus` (decision 0012).
