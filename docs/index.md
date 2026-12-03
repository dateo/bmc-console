---
okf_version: "0.2"
---

# bmc-console documentation

Documentation of bmc-console, a Go module and two commands that open the
graphical console of a server's management controller (HPE iLO, Dell iDRAC,
legacy Supermicro ATEN) in a VNC viewer or in Apache Guacamole. Start with the
[README](../README.md) for the quick start, hardware support and the Go
packages.

* [Using bmc-console with Apache Guacamole](guacamole.md) - How to run bmc-vnc next to guacd, try it with Docker Compose or Kubernetes, set up the Guacamole connection and TLS, and fix common errors.
* [bmc-broker: many BMCs behind one guacd](broker.md) - How bmc-broker opens BMC consoles on demand for Guacamole with one-time VNC tickets: flags, the ticket API, the Guacamole connection and the audit log.
* [Change log](log.md) - What changed in this documentation, newest first.
