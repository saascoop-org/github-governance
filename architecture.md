# SaaSCoop GitHub Architecture

## Purpose

This document describes the organizational architecture of SaaSCoop on GitHub.

It is not a software architecture for a single product. It is an ecosystem architecture.

## Ecosystem view

```text
SaaSCoop Community
        |
        v
GitHub Discussions
        |
        v
Governance and Roadmap
        |
        v
Open Source Projects
        |
        v
Educational Content + SaaS Solutions
        |
        v
Community Funding + Sustainability
```

## Organizational layers

### 1. Institutional layer

Repositories and files that explain what SaaSCoop is.

Examples:

- `.github`
- `github-governance`
- `saascoop-website`

### 2. Governance layer

Repositories and documents that explain how decisions are made.

Examples:

- governance docs
- ADRs
- RFCs
- public roadmap
- community discussions

### 3. Project layer

Repositories that contain specific open source initiatives.

Examples:

- FreireAI
- EmpathyAI
- SaaSCoop Education
- AI Engineering Mentor
- SSIS to Fabric Migration Assistant

### 4. Education layer

Repositories and content that help the community learn.

### 5. Funding layer

Documents and workflows that explain financial transparency.

## Repository maturity levels

### Level 1 — Experimental

- README
- license
- basic setup instructions

### Level 2 — Community-ready

- contributing guide
- code of conduct
- issue templates
- roadmap
- security notes

### Level 3 — Open source mature

- releases
- changelog
- governance notes
- maintainers
- automated checks
- discussions

### Level 4 — Institutional

- documented impact
- funding transparency
- community metrics
- formal decision records
- public roadmap alignment
