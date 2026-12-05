# Scan and Update a Local Docker Image with Trivy

This beginner-friendly exercise shows how to build a Docker image, scan it for
known vulnerabilities with Trivy, and compare the results with an updated image.

> **Practice only:** `Dockerfile-issued` intentionally uses an older Python base
> image and installs Flask without specifying a version. Do not use it as a
> production configuration.

## What is included

- `app.py` — a small Python program that prints a greeting and asks for your name.
- `Dockerfile-issued` — the older image configuration to scan for practice.
- `Dockerfile` — an updated image configuration to build and scan for comparison.

## Prerequisites

- Docker Desktop installed and running with the Linux container engine.
- Trivy installed and available from your terminal.

Check that both tools are available:

```powershell
docker info
trivy --version
```

If `docker info` cannot connect to the Docker engine, start Docker Desktop and
wait until its engine is running before continuing.

## 1. Build the practice image

Run these commands from this directory:

```powershell
docker build -f Dockerfile-issued -t trivy-practice:issued .
```

## 2. Scan it with Trivy

```powershell
trivy image --scanners vuln trivy-practice:issued
```

To display only High and Critical findings:

```powershell
trivy image --scanners vuln --severity HIGH,CRITICAL trivy-practice:issued
```

Trivy checks the packages in the image against its vulnerability database.
The findings may change as the database and base image are updated, so your
results may differ from someone else's.

### Example results before updating

The initial scan in this example reported 11 Python package vulnerabilities:

```text
Total: 11 (UNKNOWN: 0, LOW: 2, MEDIUM: 7, HIGH: 2, CRITICAL: 0)
```

| Package | Installed version | Vulnerability | Severity | Fixed version |
|---|---:|---|---|---:|
| `jaraco.context` | 5.3.0 | CVE-2026-23949 | HIGH | 6.1.0 |
| `pip` | 23.0.1 | CVE-2023-5752 | MEDIUM | 23.3 |
| `pip` | 23.0.1 | CVE-2025-8869 | MEDIUM | 25.3 |
| `pip` | 23.0.1 | CVE-2026-13346 | MEDIUM | 26.2.0 |
| `pip` | 23.0.1 | CVE-2026-3219 | MEDIUM | 26.1 |
| `pip` | 23.0.1 | CVE-2026-6357 | MEDIUM | Not listed |
| `pip` | 23.0.1 | CVE-2026-8643 | MEDIUM | 26.1.2 |
| `pip` | 23.0.1 | CVE-2026-1703 | LOW | 26.0 |
| `setuptools` | 79.0.1 | CVE-2026-59890 | MEDIUM | 83.0.0 |
| `setuptools` | 79.0.1 | GHSA-xmj3-9gf7-h52w | LOW | 84.1.0 |
| `wheel` | 0.45.1 | CVE-2026-24049 | HIGH | 0.46.2 |

These are the results from one scan, not guaranteed results for every build.
Trivy's database and the `python:3.10-slim` base image can change over time.

## 3. Build and scan the updated image

```powershell
docker build -f Dockerfile -t trivy-practice:updated .
trivy image --scanners vuln trivy-practice:updated
```

The updated `Dockerfile` upgrades `pip`, `setuptools`, `wheel`, and
`jaraco.context` to versions that address the findings above. In the follow-up
scan for this example, no vulnerabilities were reported for the updated image.

Always scan the image you built: results can vary as base images and Trivy's
vulnerability database change. If Trivy reports findings, review them and update
the affected base image or dependency as needed.

## 4. Run the Python program

The program prompts for a name, so run the container interactively:

```powershell
docker run --rm -it trivy-practice:updated
```

## Useful commands

List the locally built images:

```powershell
docker images
```

Remove the practice images when you are finished:

```powershell
docker image rm trivy-practice:issued trivy-practice:updated
```
