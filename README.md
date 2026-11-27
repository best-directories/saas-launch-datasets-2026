# SaaS Launch, Directory Authority & Cloud TCO Open Datasets (2026)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Frictionless Data Package](https://img.shields.io/badge/Data_Package-Frictionless-blue.svg)](datapackage.json)
[![Release](https://img.shields.io/badge/Release-v1.0.0-green.svg)](https://github.com/best-directories/saas-launch-datasets-2026/releases/tag/v1.0.0)

Open, machine-readable CSV datasets published under **CC-BY-4.0** by [SaaSCity](https://saascity.io). The repository packages **20 tabular CSV files (8,140 rows)** with a [Frictionless Data](https://specs.frictionlessdata.io/data-package/) manifest ([`datapackage.json`](datapackage.json)) and citation metadata ([`CITATION.cff`](CITATION.cff)) for direct download without login or paywall.

## Primary Findings & Summary Statistics

### 1. Indie SaaS Launch Mortality (`data/indie-saas-mortality-2026.csv`, n = 1,889)

Anonymized cohort of **1,889** indie SaaS launches tracked from January through November 2026, with live HTTP/DNS status rechecked on **2026-11-25**. Companion methodology and full write-up: [Indie SaaS Launch Survival Study](https://saascity.io/blog/saas-launch-survival-study-top-1-percent-vs-dead-startups).

| Metric | Count / Value | Share / Rate |
| :--- | ---: | ---: |
| Total tracked launches (Jan–Nov 2026) | 1,889 | 100.00% |
| Active on 2026-11-25 | 1,824 | 96.56% |
| Archived / offline on 2026-11-25 | 65 | 3.44% |
| Offline on `HTTP 402 Payment Required` | 16 / 65 | 24.62% of offline apps (15 on Vercel) |
| Offline before launch week | 19 / 65 | 29.23% of offline apps |
| Offline rate — `.com` custom domains | 25 / 940 | 2.66% |
| Offline rate — cheap promo TLDs (`.online`, `.pro`, `.xyz`, `.lol`) | 14 / 94 | 14.89% |
| Offline rate — `DR 0` custom domains | 10 / 90 | 11.11% |
| Offline rate — `DR 25+` custom domains | 14 / 789 | 1.77% |

### 2. Web Directory Authority: Ahrefs DR3 vs DR4 (`data/saas-directories-dr4-2026.csv`, n = 1,667)

Snapshot checked on **2026-11-26** ahead of the December 1, 2026 Ahrefs DR4 transition, paired with filtered slices for dofollow SEO directories (`n = 760`), free dofollow directories (`n = 414`), and AI tool directories (`n = 371`). Canonical interactive index: [Best SaaS Directories](https://saascity.io/best-saas-directories) and [Free Dofollow Directories](https://saascity.io/free-dofollow-directories).

| Dataset Slice | Rows | Median DR3 | Median DR4 | Median Delta | Mean Delta |
| :--- | ---: | ---: | ---: | ---: | ---: |
| All SaaS Directories (`saas-directories-dr4-2026.csv`) | 1,667 | 34 | 23 | -5 | -8.82 |
| Dofollow SEO Directories (`seo-directories-dr4-2026.csv`) | 760 | 37 | 22 | -8 | — |
| Free Dofollow Directories (`free-dofollow-directories-dr4-2026.csv`) | 414 | 41 | 21.5 | -10 | — |
| AI Tool Directories (`ai-directories-dr4-2026.csv`) | 371 | 29 | 15 | -6 | — |

Across the 1,667-directory master DR4 table: **1,123** domains dropped under DR4, **446** gained, **69** were unchanged (29 had no DR4 score yet), **760** offer dofollow links, **668** offer a free tier, and **86** require a reciprocal badge.

### 3. Startup Directory Link-Health Audit (2,801 Audited Domains)

| Health Cohort | File | Domains | Dofollow | DR 50+ | DR 70+ |
| :--- | :--- | ---: | ---: | ---: | ---: |
| Active directories | [`data/directory-superlist-active-2026.csv`](data/directory-superlist-active-2026.csv) | 2,405 | 945 | 649 | 333 |
| Dead (HTTP 404, NXDOMAIN, parked) | [`data/directory-superlist-dead-2026.csv`](data/directory-superlist-dead-2026.csv) | 217 | 58 | 12 | 4 |
| Zombie (TLS error, HTTP 5xx) | [`data/directory-superlist-zombie-2026.csv`](data/directory-superlist-zombie-2026.csv) | 179 | 46 | 21 | 7 |

### 4. Cloud Managed vs Self-Hosting TCO (`data/vercel-supabase-self-hosting-tco-2026.csv`, n = 16)

Four traffic tiers (`1k` to `500k` MAU) modeled across four architectures (Full Managed Vercel + Supabase, Cloudflare Workers/R2 + Supabase Hybrid, Self-Hosted Coolify on Hetzner, and Lean Self-Hosted Hybrid), pricing engineering operations at `$125/hr` (checked **2026-11-25**). Companion write-up: [Migrating from Vercel and Supabase to Self-Hosting](https://saascity.io/blog/migrating-from-vercel-supabase-to-self-hosting).

| Architecture at Tier 4 (500k MAU) | Raw Infra / mo | Fully Loaded TCO / mo |
| :--- | ---: | ---: |
| Full Managed (Vercel + Supabase Cloud) | $3,970.29 | $4,345.29 |
| Hybrid (Cloudflare Workers/R2 + Supabase Cloud) | $2,371.00 | $2,871.00 |
| Self-Hosted Coolify (Hetzner + CF + R2) | $173.33 | $1,548.33 |
| Lean Self-Hosted Hybrid (Hetzner + CF + R2 + SES) | $219.24 | $1,469.24 |

## Complete Dataset Catalog

| File | Rows | Columns | Topic |
| :--- | ---: | ---: | :--- |
| [`data/ai-directories-dr4-2026.csv`](data/ai-directories-dr4-2026.csv) | 371 | 12 | AI Tool Directories Ahrefs DR3 vs DR4 Dataset (2026) |
| [`data/betalist-alternatives-2026.csv`](data/betalist-alternatives-2026.csv) | 13 | 14 | BetaList Alternatives Link & Pricing Audit (2026) |
| [`data/directory-submission-services-2026.csv`](data/directory-submission-services-2026.csv) | 18 | 17 | Directory Submission Services Pricing & Policy Benchmark (2026) |
| [`data/fazier-alternatives-2026.csv`](data/fazier-alternatives-2026.csv) | 15 | 14 | Fazier Alternatives Link & Pricing Audit (2026) |
| [`data/free-dofollow-directories-dr4-2026.csv`](data/free-dofollow-directories-dr4-2026.csv) | 414 | 12 | Free Dofollow Directories Ahrefs DR3 vs DR4 Dataset (2026) |
| [`data/futurepedia-alternatives-2026.csv`](data/futurepedia-alternatives-2026.csv) | 15 | 14 | Futurepedia Alternatives Link & Pricing Audit (2026) |
| [`data/indie-hacker-communities-2026.csv`](data/indie-hacker-communities-2026.csv) | 47 | 12 | Indie Hacker & Bootstrapped Founder Communities (2026) |
| [`data/indie-hacker-subreddits-2026.csv`](data/indie-hacker-subreddits-2026.csv) | 41 | 13 | Indie SaaS & Startup Subreddits Benchmark (2026) |
| [`data/indie-saas-mortality-2026.csv`](data/indie-saas-mortality-2026.csv) | 1,889 | 22 | Indie SaaS Launch Mortality & Survival Dataset (2026) |
| [`data/peerlist-alternatives-2026.csv`](data/peerlist-alternatives-2026.csv) | 13 | 14 | Peerlist Launchpad Alternatives Link & Pricing Audit (2026) |
| [`data/saas-directories-dr4-2026.csv`](data/saas-directories-dr4-2026.csv) | 1,667 | 12 | SaaS Directories Ahrefs DR3 vs DR4 Dataset (2026) |
| [`data/saashub-alternatives-2026.csv`](data/saashub-alternatives-2026.csv) | 14 | 14 | SaaSHub Alternatives Link & Pricing Audit (2026) |
| [`data/seo-directories-dr4-2026.csv`](data/seo-directories-dr4-2026.csv) | 760 | 12 | Dofollow SEO Directories Ahrefs DR3 vs DR4 Dataset (2026) |
| [`data/sourceforge-alternatives-2026.csv`](data/sourceforge-alternatives-2026.csv) | 17 | 13 | SourceForge Alternatives Directory & Forge Audit (2026) |
| [`data/theresanaiforthat-alternatives-2026.csv`](data/theresanaiforthat-alternatives-2026.csv) | 16 | 14 | There's An AI For That Alternatives Audit (2026) |
| [`data/uneed-alternatives-2026.csv`](data/uneed-alternatives-2026.csv) | 13 | 14 | Uneed Alternatives Link & Pricing Audit (2026) |
| [`data/vercel-supabase-self-hosting-tco-2026.csv`](data/vercel-supabase-self-hosting-tco-2026.csv) | 16 | 20 | Vercel + Supabase Managed vs Self-Hosted TCO Model (2026) |
| [`data/directory-superlist-active-2026.csv`](data/directory-superlist-active-2026.csv) | 2,405 | 8 | Active Startup & SaaS Directory Superlist (2026) |
| [`data/directory-superlist-dead-2026.csv`](data/directory-superlist-dead-2026.csv) | 217 | 10 | Dead Startup & SaaS Directories Audit (2026) |
| [`data/directory-superlist-zombie-2026.csv`](data/directory-superlist-zombie-2026.csv) | 179 | 10 | Zombie Startup & SaaS Directories Audit (2026) |

## Methodology & Collection Dates

- **Indie SaaS Mortality (`2026-01` to `2026-11`):** Anonymized records (`SC-0001` through `SC-1889`) with no domain names, founder emails, or personal identifiers. Live HTTP and DNS checks ran on **2026-11-25**.
- **Directory Authority DR3 vs DR4:** Domain Rating snapshots collected on **2026-11-26** alongside submission URLs, link rel attributes, pricing tiers, and badge requirements.
- **Directory Health Superlist:** Active, dead, and zombie splits recorded from live HTTP/TLS status checks across 2,801 directory URLs.
- **Launch Platforms, Communities, Subreddits, Services & TCO:** Checked directly against live public pricing pages, HTML `<a rel>` attributes, robots.txt policies, and community sidebars between **2026-11-24** and **2026-11-27**.

## Quick Start

```python
import pandas as pd

mortality = pd.read_csv("data/indie-saas-mortality-2026.csv")
print(mortality["death_code"].value_counts().head(10))

dirs = pd.read_csv("data/saas-directories-dr4-2026.csv")
print(dirs[["name", "domain", "dr3", "dr4", "dr4_delta", "link_type", "pricing"]].head(10))
```

All schemas, column types, row counts, and SHA-256 checksums are declared in [`datapackage.json`](datapackage.json) (Frictionless Tabular Data Package standard).

## Canonical References

- SaaSCity: https://saascity.io
- Best SaaS Directories Index: https://saascity.io/best-saas-directories
- Free Dofollow Directories Index: https://saascity.io/free-dofollow-directories
- Indie SaaS Launch Survival Study: https://saascity.io/blog/saas-launch-survival-study-top-1-percent-vs-dead-startups
- Vercel & Supabase vs Self-Hosting TCO Study: https://saascity.io/blog/migrating-from-vercel-supabase-to-self-hosting

## Citation

Machine-readable citation metadata is provided in [`CITATION.cff`](CITATION.cff).

```bibtex
@dataset{saascity_launch_datasets_2026,
  author       = {SaaSCity Research},
  title        = {SaaS Launch Survival, Directory Authority (DR3 vs DR4), and Cloud TCO Open Datasets (2026)},
  year         = {2026},
  month        = {11},
  version      = {1.0.0},
  publisher    = {SaaSCity},
  url          = {https://github.com/best-directories/saas-launch-datasets-2026}
}
```

## License

All CSV files and documentation in this repository are released under the **Creative Commons Attribution 4.0 International (CC-BY-4.0)** license. See [`LICENSE`](LICENSE) for details.
