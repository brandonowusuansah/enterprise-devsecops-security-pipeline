# Enterprise DevSecOps Security Pipeline

End-to-end DevSecOps security automation project demonstrating practical secure CI/CD workflows across source code analysis, dependency risk detection, secret scanning, dynamic web application testing, and machine-readable reporting.

## What This Project Demonstrates

- Static Application Security Testing (SAST) with Brakeman
- Secrets scanning with detect-secrets
- Software Composition Analysis (SCA) with Safety
- Dynamic Application Security Testing (DAST) with OWASP ZAP
- GitLab CI pipeline design with artifact-based reporting
- Non-blocking security checks for risk-based triage

## Project Structure

- `apps/railsgoat/` – sample application for code scanning
- `apps/demo-secrets/` – sample files for secret detection
- `apps/demo-sca/` – sample dependency file for SCA
- `scans/brakeman/` – Brakeman JSON report
- `scans/detect-secrets-report.json` – secrets scan report
- `scans/sca/sca-report.json` – dependency scan report
- `scans/zap/` – ZAP HTML, XML, and JSON reports
- `ci/gitlab/full-pipeline.yml` – example GitLab CI pipeline

## Security Tools Used

- Brakeman
- detect-secrets
- Safety
- OWASP ZAP
- Docker
- Git
- GitLab CI

## Why This Matters

This project shows how security can be integrated into the software delivery lifecycle without blocking engineering teams unnecessarily. Security findings are captured as artifacts for review, triage, and remediation, supporting a shift-left DevSecOps model.

## Example Outputs

- `scans/brakeman/brakeman-report.json`
- `scans/detect-secrets-report.json`
- `scans/sca/sca-report.json`
- `scans/zap/zap-report.json`

## Next Enhancements

- Add Ansible-based OS hardening
- Add InSpec compliance auditing
- Add screenshots and architecture diagram
- Publish example pipeline runs
