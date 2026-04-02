# IntuneCleanupPro

> Automated Intune device cleanup auditing and governance for MSPs managing multiple tenants — no portal clicking required.

## Overview

IntuneCleanupPro is a PowerShell module and optional SaaS dashboard that reads, validates, and updates Intune device cleanup rules across one or many tenants via the Microsoft Graph API. It generates pre-change CSV audit reports showing exactly which devices would be affected before any rule takes effect, giving admins and MSPs a safety net and a defensible audit trail. Scheduled runs feed into a lightweight web dashboard so stakeholders can track stale device trends and compliance posture over time.

## Problem This Solves

Intune's built-in cleanup rules have no audit trail, no multi-tenant bulk configuration, and no way to preview impact before rules activate — leading to accidental device removal, license waste, and failed compliance audits.

## Target Audience

MSPs and IT consultants managing 5+ Intune tenants, or internal IT admins in organizations with 500+ enrolled devices who need governance documentation for audits or compliance reviews.

## Tech Stack

PowerShell, Microsoft Graph API, Gumroad, Markdown/HTML reporting, GitHub Actions

## Quick Start

```powershell
# Clone the repository
git clone https://github.com/intune-cleanup-pro.git
cd intune-cleanup-pro

# One-click install & run
.\Install.ps1

# Or run the script directly
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
.\scripts\{intune-cleanup-pro}.ps1
```

## Usage



## Monetization Strategy

Tiered model: (1) Core PowerShell module sold on Gumroad or Lemon Squeezy at $49 one-time for single-tenant use; (2) MSP Edition with multi-tenant orchestration and HTML/CSV report bundling at $149 one-time or $19/month via Gumroad subscription; (3) Consulting package — 'Intune Governance Audit' fixed-price engagement at $750–$1,500 using the tooling as the delivery vehicle, sold direct or via Upwork.

| Metric | Value |
|--------|-------|
| Revenue Potential | HIGH |
| Estimated Effort  | 1-2weeks |

## About the Author