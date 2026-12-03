# Security policy

bmc-console holds BMC credentials and opens server consoles, so a bug here can
hand someone firmware-level access to a machine.

## Reporting a vulnerability

Please don't open a public issue. Report it privately through a GitHub
security advisory instead:

**<https://github.com/dateo/bmc-console/security/advisories/new>**
(the repository's **Security** tab → **Report a vulnerability**)

If you cannot use GitHub, e-mail **<info+security@dateo.io>** instead.

Only the maintainers see the report. Tell us which version or commit is
affected, how to reproduce the problem and what you think an attacker could
do with it.

We'll confirm we got the report and tell you how the fix is going. If you want
credit in the advisory, you'll get it.

## Security contacts

| Who | Role | Contact |
|---|---|---|
| dateo security | security contact | <info+security@dateo.io>, or a GitHub security advisory (above) |

## Scope

Reports about the code in this repository are in scope. That includes the
bridge, the protocol packages and the container image.

Bugs in BMC firmware, Apache Guacamole or guacd belong with their vendor or
project. Problems that only occur when `-insecure-bmc-tls` or
`-allow-plain-aten` is used outside a trusted network are out of scope too.

## Supported versions

Fixes land on the `main` branch and ship with the next tag. The latest tag,
`v0.1.0`, gets no backports; no GitHub release has been published yet.
