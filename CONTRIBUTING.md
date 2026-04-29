# Contributing to CENTAURUS

Thanks for your interest in contributing to CENTAURUS, a Vela Tool for the NGSI-LD ecosystem.

This document explains how to propose changes, report issues, and submit code.

---

## Quick start

- Found a bug? [Open an issue](../../issues/new?template=bug_report.md).
- Have a feature idea? [Open a feature request](../../issues/new?template=feature_request.md).
- Want to contribute code? Fork, branch, sign-off, and open a Pull Request (see below).

---

## Ways to contribute

There are many useful ways to contribute, not all of them code:

- **Report bugs** with clear reproduction steps.
- **Suggest features** that align with the tool's scope.
- **Improve documentation** — typos, examples, clarifications.
- **Share use cases** — tell us how you use CENTAURUS so we can prioritize features that matter.
- **Submit code** — bug fixes, performance improvements, or new features.

For larger features, please open a discussion or feature request issue **before** starting work, so we can confirm the direction.

---

## Reporting a bug

A good bug report contains:

1. **What you did** — exact commands, configuration, or steps.
2. **What you expected to happen.**
3. **What actually happened** — error messages, logs, screenshots if relevant.
4. **Your environment** — OS, version of CENTAURUS, version of any related software (NGSI-LD broker, etc.).

Use the [bug report template](../../issues/new?template=bug_report.md) — it includes all of the above.

---

## Proposing a feature

Open a [feature request issue](../../issues/new?template=feature_request.md) describing:

- The problem you're trying to solve.
- Your proposed solution (or alternatives you considered).
- The use case and who would benefit.

We try to keep CENTAURUS focused on its scope. Features that fall outside the scope may be redirected to another Vela Tool that handles them better — see the [Vela Tools overview](https://velacontext.com/vela-tools).

---

## Submitting a Pull Request

### 1. Fork and branch

Fork the repo, then create a branch with a descriptive name:

```bash
git checkout -b fix/issue-123-broken-validation
git checkout -b feature/csv-streaming-mode
```

### 2. Make your changes

- Follow the existing code style.
- Keep commits focused — one logical change per commit.
- Add tests where appropriate.
- Update documentation if you change public-facing behavior.

### 3. Sign-off your commits (DCO)

Every commit must be signed-off under the [Developer Certificate of Origin](https://developercertificate.org/). This is a lightweight statement that you have the right to submit your contribution under the project's license.

Sign off with:

```bash
git commit -s -m "Your commit message"
```

This adds a `Signed-off-by: Your Name <your.email@example.com>` line to the commit. Use the same name and email you have configured in Git.

If you forget to sign off, amend the last commit:

```bash
git commit --amend --signoff
```

The full text of the DCO is reproduced below.

### 4. Open the PR

- Reference the issue your PR addresses (e.g. "Fixes #123").
- Describe what changes and why.
- Confirm tests pass and you signed-off all commits.

A maintainer will review and either merge, request changes, or explain why the PR isn't a fit.

---

## Developer Certificate of Origin (DCO)

```
Developer Certificate of Origin
Version 1.1

Copyright (C) 2004, 2006 The Linux Foundation and its contributors.
1 Letterman Drive
Suite D4700
San Francisco, CA, 94129

Everyone is permitted to copy and distribute verbatim copies of this
license document, but changing it is not allowed.


Developer's Certificate of Origin 1.1

By making a contribution to this project, I certify that:

(a) The contribution was created in whole or in part by me and I
    have the right to submit it under the open source license
    indicated in the file; or

(b) The contribution is based upon previous work that, to the best
    of my knowledge, is covered under an appropriate open source
    license and I have the right under that license to submit that
    work with modifications, whether created in whole or in part
    by me, under the same open source license (unless I am
    permitted to submit under a different license), as indicated
    in the file; or

(c) The contribution was provided directly to me by some other
    person who certified (a), (b) or (c) and I have not modified
    it.

(d) I understand and agree that this project and the contribution
    are public and that a record of the contribution (including all
    personal information I submit with it, including my sign-off) is
    maintained indefinitely and may be redistributed consistent with
    this project or the open source license(s) involved.
```

---

## Code of Conduct

By participating in this project — through issues, pull requests, discussions, or any other community space — you agree to abide by the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md).

Report unacceptable behavior to **info@velacontext.com**.

---

## License

By contributing, you agree that your contributions will be licensed under the [European Union Public Licence v1.2 (EUPL-1.2)](LICENSE), the same license as CENTAURUS.

---

## Questions

For general questions: **info@velacontext.com**
For security issues: see [SECURITY.md](SECURITY.md)
For commercial inquiries: [velacontext.com](https://velacontext.com)
