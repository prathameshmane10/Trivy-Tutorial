# Trivy Main Flags — Full Guide with Commands and Sample Output

Trivy is easy to use, but its flags control which findings are displayed and whether a CI/CD pipeline succeeds or fails.

This guide demonstrates three useful flags:

- `--severity` — filter findings by severity
- `--vuln-type` — scan only OS or language/library packages
- `--exit-code` — return a non-zero status when vulnerabilities are found

By default, Trivy can report `UNKNOWN`, `LOW`, `MEDIUM`, `HIGH`, and `CRITICAL` vulnerabilities.

## 1. `--severity`: Filter by Importance

Use `--severity` to display only the severity levels that matter to you:

```bash
trivy image --severity HIGH,CRITICAL python:3.10
```

Trivy scans the image and then prints the results:

![Starting a HIGH and CRITICAL severity scan](./Images/Image-1.png)

In the sample scan, two package vulnerabilities are reported:

```text
Python (python-pkg)

Total: 2 (HIGH: 2, CRITICAL: 0)
```

Both findings are in Python package metadata:

| Library | Vulnerability | Severity | Status | Installed | Fixed |
|---|---|---|---|---|---|
| jaraco.context | CVE-2026-23949 | HIGH | fixed | 5.3.0 | 6.1.0 |
| wheel | CVE-2026-24049 | HIGH | fixed | 0.45.1 | 0.46.2 |

The detailed table matches the command output:

![HIGH and CRITICAL severity scan results](./Images/Image-2.png)

**Benefits**

- Reduces noise in large scan reports
- Highlights serious vulnerabilities
- Makes security reviews faster

## 2. `--vuln-type`: Choose OS or Library Vulnerabilities

### Scan OS vulnerabilities only

The `os` value restricts the scan to operating-system packages:

```bash
trivy image --vuln-type os python:3.10
```

![Deprecated vuln-type warning](./Images/Image-3.png)

> The `--vuln-type` flag is deprecated in newer Trivy versions. Trivy also reports that `--pkg-types` should be used instead. The examples still demonstrate the previous flag when working with releases that support it.

The OS package table from the sample output includes packages such as `zlib1g` and `zlib1g-dev`:

```text
Library: zlib1g
Vulnerability: CVE-2026-85091
Severity: HIGH
Status: fixed
```

![OS vulnerability scan results](./Images/Image-4.png)

### Scan library vulnerabilities only

The `library` value restricts the scan to application or language packages:

```bash
trivy image --vuln-type library python:3.10
```

The library-only report has a package summary:

```text
Report Summary

Target                                                      Vulnerabilities
usr/local/lib/python3.10/site-packages/pip-23.0.1...        7
usr/local/lib/python3.10/site-packages/setuptools...         2
usr/local/lib/python3.10/site-packages/jaraco.context...    1
```

![Library-only vulnerability report summary](./Images/Image-5.png)

The detailed Python package table is:

```text
Python (python-pkg)

Total: 11 (UNKNOWN: 0, LOW: 2, MEDIUM: 7, HIGH: 2, CRITICAL: 0)
```

![Library-only vulnerability details](./Images/Image-6.png)

Examples of findings shown in the report include:

| Package | Vulnerability | Severity | Installed | Fixed |
|---|---|---|---|---|
| jaraco.context | CVE-2026-23949 | HIGH | 5.3.0 | 6.1.0 |
| pip | CVE-2026-13346 | MEDIUM | 26.1.0 | 26.1.2 |
| wheel | CVE-2026-24049 | HIGH | 0.45.1 | 0.46.2 |

## 3. `--exit-code`: Fail a CI/CD Pipeline

By default, Trivy may exit with code `0` even when vulnerabilities are found. In CI/CD, use `--exit-code 1` to fail the job when matching vulnerabilities exist.

Fail the pipeline if a `HIGH` or `CRITICAL` vulnerability is found:

```bash
trivy image --severity HIGH,CRITICAL --exit-code 1 python:3.10
```

Run the command in the terminal:

![Running Trivy with an exit-code flag](./Images/Image-7.png)

The scan then reports matching vulnerability details:

![Detailed output for exit-code scan](./Images/Image-8.png)

In a CI/CD pipeline:

- Exit code `0` means no configured vulnerabilities were found.
- Exit code `1` means vulnerabilities matched the command and the pipeline should stop.
- The `--severity` and `--exit-code` flags can be combined to fail only for selected severity levels.

## Summary

| Flag | Purpose | Example |
|---|---|---|
| `--severity` | Filter findings by severity | `trivy image --severity HIGH,CRITICAL python:3.10` |
| `--vuln-type` | Select OS or library package findings | `trivy image --vuln-type library python:3.10` |
| `--exit-code` | Fail the command or pipeline | `trivy image --severity HIGH,CRITICAL --exit-code 1 python:3.10` |