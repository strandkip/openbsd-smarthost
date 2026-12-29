# openbsd-smarthost

One script that sets up an OpenBSD box to send all of its mail through
an authenticated smart host, with root's mail going to a real person.
Run it once after installing; run it again whenever you like, and it
changes only what needs changing.

## What it does

- Hands all outbound mail to a smart host over TLS, authenticating
  with a username and password. Only `smtps://` and `smtp+tls://` are
  accepted, and smtpd sends nothing unless the server's certificate
  is valid.
- Points root at an admin user, and writes that user's `~/.forward`.
  The stock `/etc/mail/aliases` already points the system accounts at
  root, so cron, daily(8), security(8) and friends all end up there.
- Sets `/etc/mail/mailname`, so locally generated mail comes from
  `root@box.example.org` rather than from whatever the box happens to
  be called (often a name in somebody else's domain).
- Checks the DNS and tells you what to ask for. It never changes the
  DNS itself, and needs no credentials for it.

Everyone else is left alone. Other users' mail is delivered locally,
to be read with mail(1), unless they write their own `~/.forward`.

## Why there is no DKIM on the box

A box that hands everything to a smart host never talks to the rest
of the world. Receivers see the smart host's addresses and the smart
host's DKIM signature, so SPF, DKIM and DMARC belong to the domain at
the smart host and are set up once, not once per box. Per-host DKIM
keys only matter for a host that delivers directly to MX, which is the
thing this setup avoids.

What each box does need is a password for the smart host. Use a
separate one per box if your provider offers them (app passwords,
device passwords), so one box can be cut off without touching the
others, and check what else that password can do. If it also opens
your mailbox over IMAP, then so can anyone with root on the box.

## Quick start

On the new box, as a user who can use doas(1):

    ftp -o - https://github.com/ableyjoe/openbsd-smarthost/archive/refs/heads/main.tar.gz | tar xzf -
    cd openbsd-smarthost-main
    cp openbsd-smarthost.conf.sample my.conf
    vi my.conf
    doas sh openbsd-smarthost -n my.conf
    doas sh openbsd-smarthost -t my.conf

The first run asks for the smart host password. `-n` shows what would
change without changing anything; `-t` sends two test messages to root
once it's done. Watch `/var/log/maillog` to see them go.

## Options

    openbsd-smarthost [-npt] config

- `-n`: dry run. Show the changes as diffs, check the DNS, touch nothing.
- `-p`: ask for the password again, even if there is one already.
- `-t`: send two test messages to root afterwards (see below).

## Configuration

The configuration is a shell fragment; see `openbsd-smarthost.conf.sample`.
Nothing in it is secret, so one file can serve every box that shares a
smart host.

| Variable         | Required | Meaning |
|------------------|----------|---------|
| `SMARTHOST`      | yes      | `smtps://host[:port]` or `smtp+tls://host[:port]` |
| `AUTH_USER`      | yes      | username for SMTP AUTH |
| `ENVELOPE_FROM`  | no       | MAIL FROM for everything relayed; bounces come here |
| `ADMIN_USER`     | yes      | local user that root's mail goes to |
| `ADMIN_FORWARD`  | no       | written to `ADMIN_USER`'s `~/.forward` |
| `MAIL_DOMAIN`    | no       | mailname becomes `<short hostname>.<MAIL_DOMAIN>` |
| `MAILNAME`       | no       | set the whole mailname yourself instead |
| `DKIM_SELECTORS` | no       | selectors the smart host signs with, for the DNS check |

Most smart hosts only accept a MAIL FROM address the account owns,
which is what `ENVELOPE_FROM` is for.

## What it changes

| File                      | Owner and mode   | Notes |
|---------------------------|------------------|-------|
| `/etc/mail/smtpd.conf`    | root:wheel 0644  | replaced |
| `/etc/mail/aliases`       | root:wheel 0644  | only the `root:` line is set |
| `/etc/mail/secrets`       | root:_smtpd 0640 | only the `smarthost` entry is touched |
| `/etc/mail/mailname`      | root:wheel 0644  | |
| `~ADMIN_USER/.forward`    | the user, 0644   | |

Every file is built in a temporary directory first. The new
smtpd.conf is checked with `smtpd -n` before anything is installed.
Files whose contents haven't changed are left alone; the rest are
written next to their targets and renamed into place. The first time
an existing file is replaced, the old one is kept with `.orig` on the
end. smtpd is restarted only if something changed.

The password goes from the terminal to `/etc/mail/secrets` by way of
shell builtins only, so it never appears in ps(1) output and is never
written to a temporary file.

For a box called `kakapo.hosting.example` with `MAIL_DOMAIN=example.org`,
the generated smtpd.conf is:

    table aliases file:/etc/mail/aliases
    table secrets file:/etc/mail/secrets
    table localnames { "localhost", "kakapo.hosting.example", "kakapo.example.org" }

    listen on socket
    listen on lo0

    action "local" mbox alias <aliases>
    action "relay" relay host smtps://smarthost@smtp.example.org \
    	tls auth <secrets> mail-from "admin@example.org"

    match from local for domain <localnames> action "local"
    match from local for any action "relay"

Nothing listens on anything but the loopback interface and the local
socket.

## Forwarding for other users

Anyone with an account can forward their own mail:

    echo me@example.net > ~/.forward

smtpd ignores a `.forward` that anyone but its owner can write to.
Delete it to go back to local delivery.

Bear in mind that all relayed mail, including other users' forwarded
and outgoing mail, goes through the smart host as `AUTH_USER` with
`ENVELOPE_FROM` as its envelope sender. Their bounces come to you, and
anyone with a shell on the box can send mail through your account. If
that isn't all right for a particular box, give it a different
account.

## The DNS check

At the end of every run the script looks up, with dig(1):

- the mailname, which should exist (the usual fix is a CNAME to the
  box's real name);
- SPF for the envelope sender's domain;
- DMARC for `MAIL_DOMAIN`;
- the DKIM keys named in `DKIM_SELECTORS`.

Anything missing is listed as a request for whoever runs the zone:

    Ask the DNS operator for:
        kakapo.example.org.  CNAME  kakapo.hosting.example.

## Test messages, and cron's From: header

`-t` sends one message with mail(1) and one shaped like cron(8)'s
output. OpenBSD's cron writes `From: root (Cron Daemon)`, with no
domain in it, and smtpd passes that header through unchanged. Most
smart hosts cope, but if both messages don't arrive intact, that's
the reason. The fix then is to rewrite the From: header at a smart
host you run, using `senders <table> masquerade` on its submission
listener (see smtpd.conf(5)).

## Changing smart host

Edit the configuration and run the script again with `-p`.

## Undoing it

Put back any `.orig` files in `/etc/mail`, remove the `smarthost` line
from `/etc/mail/secrets` (and `/etc/mail/mailname` and `~/.forward` if
the script created them), then `rcctl restart smtpd`.

## Requirements

OpenBSD (written for 8.0), run as root with OpenBSD's own `/bin/sh`.
Everything it uses is in the base system.

## Licence

ISC; see [LICENCE](LICENCE). The code was written mostly with an AI
model. It is not settled whether copyright applies to such code. Where
it does, these are the terms, and where it does not, nothing restricts
its use: the end of LICENCE says so.
