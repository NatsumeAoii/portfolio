# Security Policy

## Supported version
This is a personal static portfolio site. The supported version is the latest code on the `main` branch and the currently deployed GitHub Pages build.

## Reporting a vulnerability
Please do **not** open a public issue for a suspected security vulnerability.

Use one of these private/contact channels:
- Email: `wardana.dwi.mulia@gmail.com` (public contact email listed in repository source/content)
- Portfolio contact page: <https://natsumeaoii.github.io/portfolio/#contact>

Include:
- A clear description of the issue
- Affected file/path/URL
- Reproduction steps or proof of concept
- Impact assessment (what an attacker can do)

## Response expectations
No formal SLA is defined in this repository. Best-effort response only. [ASSUMED]

## Disclosure
Please allow reasonable time for investigation and remediation before public disclosure.

## Security notes (observed)
- The site is static (no server-side form handler in repo).
- Contact flow uses `mailto:` and does not transmit data to a project backend.
- Dependency/security posture depends on npm dependencies and GitHub Actions workflow dependencies.
