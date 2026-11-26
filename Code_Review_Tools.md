<div align="center">

# Code Review Tools and Findings

### BD Tourist Guide

</div>

We used Ruff and Django’s deployment system checks to review the project’s Python code and settings. Ruff identified import-order issues in five files. Django’s production checks reported six security configuration warnings. These Django warnings are expected for a local development setup, but the settings need production values before deployment.

---

## Contents

1. [Tools and approach](#tools-and-approach)
2. [Django deployment-check output](#django-deployment-check-output)
3. [Findings and corrective actions](#findings-and-corrective-actions)
   - [1. Development secret key](#1-development-secret-key) · [2. Debug mode enabled](#2-debug-mode-enabled) · [3. HTTPS redirect not enabled](#3-https-redirect-not-enabled) · [4. Session cookie not restricted to HTTPS](#4-session-cookie-not-restricted-to-https) · [5. CSRF cookie not restricted to HTTPS](#5-csrf-cookie-not-restricted-to-https) · [6. HSTS protection not configured](#6-hsts-protection-not-configured)
4. [Ruff import-order findings](#ruff-import-order-findings)
5. [Review conclusion](#review-conclusion)

---

## Tools and approach

**Ruff 0.17.3** is the project’s configured Python linter. We ran it on `accounts`, `config`, and `manage.py`; its `I001` rule identifies import blocks that are not grouped or ordered consistently. The five locations are listed below.

**Django 5.2.19** provides the built-in `manage.py check --deploy` checks. These inspect settings for production security risks such as weak secret keys, insecure cookies, missing HTTPS protections, and `DEBUG` being enabled. The command reported six warnings and did not modify project files.

The tool-output images below preserve the key lines from the actual command runs. We reviewed the warnings in context. No source or settings changes were made during this report; suggested corrective actions are listed with each finding.

| Tool                         | Version | Scope                             | Result                           |
| :--------------------------- | :-----: | :-------------------------------- | :------------------------------- |
| **Ruff**                     | 0.17.3  | `accounts`, `config`, `manage.py` | 5 import-order findings (`I001`) |
| **Django deployment checks** | 5.2.19  | Project settings                  | 6 security warnings              |

---

## Django deployment-check output

<div align="center">

<img width="1600" height="530" alt="django-deployment-check-output" src="https://github.com/user-attachments/assets/3f4b6690-303c-42c4-b96d-d97546ebca60" />
_Figure 9.1 Selected output from Django’s production deployment checks._

</div>

---

## Findings and corrective actions

|  #  | Finding                                |  Django check   | Location                  |
| :-: | :------------------------------------- | :-------------: | :------------------------ |
|  1  | Development secret key                 | `security.W009` | `config/settings.py:8-10` |
|  2  | Debug mode enabled                     | `security.W018` | `config/settings.py:11`   |
|  3  | HTTPS redirect not enabled             | `security.W008` | `SECURE_SSL_REDIRECT`     |
|  4  | Session cookie not restricted to HTTPS | `security.W012` | `SESSION_COOKIE_SECURE`   |
|  5  | CSRF cookie not restricted to HTTPS    | `security.W016` | `CSRF_COOKIE_SECURE`      |
|  6  | HSTS protection not configured         | `security.W004` | `SECURE_HSTS_SECONDS`     |

### 1. Development secret key

**Django `security.W009`; `config/settings.py:8-10`.** The local settings fall back to `development-only-change-before-deployment`, which is not a sufficiently random production secret.

> **Recommended action:** Set `DJANGO_SECRET_KEY` to a long, randomly generated secret stored in the deployment environment or secret manager. Keep the development fallback out of production.

### 2. Debug mode enabled

**Django `security.W018`; `config/settings.py:11`.** `DJANGO_DEBUG` defaults to `1`, so `DEBUG` is enabled unless the environment overrides it.

> **Recommended action:** Set `DJANGO_DEBUG=0` in production and confirm that error pages do not expose debug details.

### 3. HTTPS redirect not enabled

**Django `security.W008`; `SECURE_SSL_REDIRECT` is not configured.** The deployment check found no HTTPS redirect setting. This is acceptable for the local HTTP development server but unsafe for a public deployment without an HTTPS-enforcing proxy.

> **Recommended action:** Enable `SECURE_SSL_REDIRECT=True` or configure and verify the trusted reverse proxy to redirect HTTP to HTTPS.

### 4. Session cookie not restricted to HTTPS

**Django `security.W012`; `SESSION_COOKIE_SECURE` is not configured.** A browser could send the session cookie over a non-HTTPS connection if the app is deployed without TLS-only cookie settings.

> **Recommended action:** Set `SESSION_COOKIE_SECURE=True` for HTTPS production traffic.

### 5. CSRF cookie not restricted to HTTPS

**Django `security.W016`; `CSRF_COOKIE_SECURE` is not configured.** The CSRF cookie is not configured as secure-only for production traffic.

> **Recommended action:** Set `CSRF_COOKIE_SECURE=True` when serving the application over HTTPS.

### 6. HSTS protection not configured

**Django `security.W004`; `SECURE_HSTS_SECONDS` is not configured.** The app does not instruct browsers to require HTTPS on future visits. HSTS should only be enabled after HTTPS works reliably for the whole site and subdomains covered by the policy.

> **Recommended action:** Introduce HSTS after HTTPS deployment is verified, beginning with a conservative max-age and increasing it only after validation.

---

## Ruff import-order findings

Ruff’s `I001` rule reported five import blocks that need standard grouping and ordering. These are maintainability findings rather than runtime defects. Ruff marks all five as safely auto-fixable; the fix was not applied during this review.

<div align="center">

<img width="1600" height="440" alt="ruff-i001-output" src="https://github.com/user-attachments/assets/22001ee0-ce50-48d9-8c0b-dfaa1168b6ad" />
_Figure 9.2 Selected Ruff CLI output showing all five I001 findings._

</div>

**Application models import block (`accounts/models.py:1`):** Ruff reports `I001`, meaning imports are not sorted or formatted according to the configured convention. **Recommended action:** apply Ruff’s safe import sorter and review the resulting diff.

**Application views import block (`accounts/views.py:1`):** Ruff reports `I001`, meaning imports are not sorted or formatted according to the configured convention. **Recommended action:** apply Ruff’s safe import sorter and review the resulting diff.

**Project URL configuration import block (`config/urls.py:1`):** Ruff reports `I001`, meaning imports are not sorted or formatted according to the configured convention. **Recommended action:** apply Ruff’s safe import sorter and review the resulting diff.

**Generated guide-decision migration import block (`accounts/migrations/0003_guideapplication_guidedecisionlog.py:3`):** Ruff reports `I001`, meaning imports are not sorted or formatted according to the configured convention. **Recommended action:** apply Ruff’s safe import sorter and review the resulting diff.

**Generated user-manager migration import block (`accounts/migrations/0009_alter_user_managers.py:3`):** Ruff reports `I001`, meaning imports are not sorted or formatted according to the configured convention. **Recommended action:** apply Ruff’s safe import sorter and review the resulting diff.

---

## Review conclusion

The checks found no single runtime failure, but they identified clear production-hardening work and import-formatting cleanup. The production warnings should be addressed when the app is deployed behind HTTPS; enabling those settings on the current local HTTP server would disrupt development. The import-order findings can be corrected independently without changing application behavior.
