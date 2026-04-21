# Enterprise DevSecOps Security Pipeline

This project is a hands-on demonstration of how I approach security in modern DevOps environments.

Instead of treating security as a separate phase, this project shows how it can be integrated directly into the development and deployment workflow using real tools and automation.

---

## What I Built

I created a simple but complete DevSecOps pipeline that covers multiple layers of security:

- Scanning application code for vulnerabilities (SAST)
- Detecting exposed secrets in files
- Checking dependencies for known security issues (SCA)
- Scanning a running web application (DAST)
- Automating system tasks with Ansible
- Auditing system security configurations with InSpec

Everything in this repo was run locally and produces real outputs that can be reviewed and validated.

---

## Tools Used

- Brakeman (SAST)
- detect-secrets (Secrets scanning)
- Safety (Dependency scanning / SCA)
- OWASP ZAP (DAST)
- Ansible (Automation)
- InSpec / Cinc Auditor (Compliance)
- Docker (Containerization)

---

## Project Structure

---

## Example Outputs

These are real outputs generated during testing:

- scans/brakeman/brakeman-report.json
- scans/detect-secrets-report.json
- scans/sca/sca-report.json
- scans/zap/zap-report.json
- scans/inspec/inspec-report.json
- scans/ansible/ansible-output.txt

---

## How I Think About Security

One important design decision in this project is that **security scans do not automatically fail the pipeline**.

In real environments:
- Not every finding is critical
- Some results are false positives
- Teams need time to triage and prioritize

So instead of blocking everything, this approach:
- captures results
- stores them as artifacts
- allows for risk-based decision making

This reflects how modern DevSecOps teams actually operate.

---

## Why This Project Matters

This project reflects how I approach security as part of engineering, not as an afterthought.

It shows that I can:
- work with multiple security tools
- automate checks and workflows
- understand where each tool fits in the pipeline
- produce outputs that can be used for auditing and improvement

---

## Next Steps

I plan to expand this project by:
- integrating cloud security checks (AWS-focused)
- adding pipeline enforcement based on severity levels
- connecting results to dashboards or reporting tools

---

## About Me

I’m focused on building a career in DevSecOps and cloud security, with hands-on experience in securing applications, pipelines, and infrastructure.

This project is part of my effort to continuously improve and apply what I learn in real scenarios.
