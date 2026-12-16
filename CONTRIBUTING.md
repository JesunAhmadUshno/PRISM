# Contributing to PRISM

PRISM is a browser-only data analytics tool. The rule that shapes every
change: no user data ever leaves the machine. A contribution that adds
a network call carrying file content, results, or telemetry will not be
merged, however useful it looks.

## Setup

Requires Node.js 22.22.2 or newer (see `engines` in `package.json`).

```bash
npm install
npm run dev
```

## Before you open a pull request

Run the same checks CI runs:

```bash
npm run typecheck
npm run lint
npm test
npm run test:a11y
npm run build
```

## Ground rules

- Keep claims checkable. If the README or docs state a property, name
  the file or test a stranger can run to verify it.
- Accessibility is part of correctness here, not polish. New controls
  need labels, keyboard paths, and a data-table fallback where a chart
  is involved. Known gaps are recorded, not hidden.
- The live analytics engine is the Python embedded in
  `src/workers/prism.worker.js`. `src/python/prism_core.py` is a
  reference draft and is not executed; do not patch it expecting a
  runtime change.
- Security problems go through [SECURITY.md](SECURITY.md), never a
  public issue.

## Issues

Bug reports: include the file type, the browser, what you expected,
and what happened. Do not attach a private dataset; a small synthetic
file that reproduces the problem is enough.

By contributing, you agree your contribution is licensed under the
MIT License in [LICENSE](LICENSE).
