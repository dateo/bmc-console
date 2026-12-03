# Contributing to bmc-console

Thank you for helping. Bug reports, fixes, support for more BMC models and
firmware, test reports from real hardware and documentation are all welcome.

## Reporting a bug

Open an issue with the **Bug report** template
(<https://github.com/dateo/bmc-console/issues/new?template=bug_report.yml>).
It asks for what makes a report useful:

- the version or commit (`go version -m $(which bmc-vnc)`, or the image tag);
- the command and mode you ran (`bmc-vnc -mode bmc`, `-mode aten`,
  `bmc-broker`), and the viewer (Guacamole/guacd version or VNC client);
- the BMC: vendor, model and firmware version (for example HPE iLO 5 v3.20,
  Dell iDRAC9 7.00, Supermicro X8DTL-6F with firmware 3.13);
- what happened and what you expected, with the log lines of the bridge;
- for hardware reports: what worked and what did not - POST, firmware setup,
  modifier keys, mouse buttons, resolution changes, reconnect.

Remove host names, addresses and credentials you do not want public from
anything you paste. The bridge never logs passwords, but your shell history
or compose file might hold them.

Security problems are not reported in public issues: see
[SECURITY.md](SECURITY.md) - they go to a private GitHub security advisory.

## Proposing a change

1. For anything larger than a fix, open an issue first and describe the
   problem and the approach; that saves work on both sides.
2. Fork the repository and work on a branch. `main` only changes through
   pull requests.
3. Build and test (Go 1.27 or later):

   ```sh
   gofmt -l .
   go vet ./...
   go test -race ./...
   ```

   New behaviour comes with tests. Protocol code is tested against synthetic
   controllers and recorded data (see the `*_test.go` files next to the code);
   live tests against real hardware are optional and skipped unless their
   environment variables are set.
4. Update the documentation the change affects (`README.md`, `docs/`), and
   add an entry to [docs/log.md](docs/log.md) when a docs page changes.
5. Open a pull request against `main`. CI (`go vet`, `go test -race`) must
   pass; the maintainer reviews every pull request before it is merged.

## Rules for changes

- **Commit messages**: a short subject `area: what changed` (`broker:`,
  `kvm:`, `aten:`, `docs:` …), then why and how in plain sentences.
- **No new dependencies** without discussing them in an issue first. The
  module has no external dependencies, and the container images are based on
  `distroless/static`; no cgo.
- **No binaries or secrets** in the repository: build output and local `.env`
  files are kept out by `.gitignore`; release binaries belong in GitHub
  Releases.
- **Upstream code**: parts of this project come from Firstlight and
  ipmi-connect (Apache-2.0). When you change or add code taken from another
  project, record it in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and
  keep its notices.
- **License**: bmc-console is licensed under the Apache License 2.0
  ([LICENSE](LICENSE)). By contributing you agree that your contribution is
  licensed under it.
