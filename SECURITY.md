# Security Policy

PRISM processes files entirely in the browser. No file content, analysis
result, or telemetry is sent to a server. The security boundary is the
Content Security Policy and the WebAssembly sandbox, as documented in
[docs/TECHNICAL_DESIGN_DOCUMENT.md](docs/TECHNICAL_DESIGN_DOCUMENT.md) and
[docs/legal/COMPLIANCE_POSTURE.md](docs/legal/COMPLIANCE_POSTURE.md).

## Supported versions

Only the current `main` branch and the live deployment at
https://jesunahmadushno.github.io/PRISM/ are supported. Fixes land on
`main`; there are no maintained release branches.

## Reporting a vulnerability

Please do not open a public issue for a security problem.

Email jesunahmadushno@gmail.com with:

- A description of the issue and where it sits in the code.
- Steps to reproduce it, with a sample file if one is needed.
- The impact you believe it has, for example data leaving the browser,
  script execution outside the sandbox, or a CSP bypass.

You will get an acknowledgement within 7 days. If the report is valid,
the fix, a test that covers it, and a note in the repository history
follow before any public disclosure. Please give the maintainer a
reasonable window to ship the fix before publishing details.

## Scope

In scope: anything that breaks the core promise that data never leaves
the machine, escapes the worker or WebAssembly sandbox, bypasses input
sanitization, or weakens the pinned integrity checks on the Python
runtime.

Out of scope: issues that need a compromised browser or operating
system, social engineering, and denial of service against your own tab
with a file you supplied yourself.
