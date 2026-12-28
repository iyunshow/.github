# Contributing to YunShow Interactive Open Repositories

Thank you for your interest in improving the open benchmarks, multilingual trade playbooks, and zero-dependency utilities maintained by **YunShow Interactive**.

## What We Welcome

1. **Regulatory & Certification Updates**: Verified updates to public 2027 compliance milestones (e.g., EU CBAM, EU Battery Passport Regulation 2023/1542, CE/UL/ISO/ASME/PED standards) with official regulatory citations.
2. **Executive Business Terminology Refinements**: Improvements to native business phrasing across **English**, **Simplified Chinese (简体中文)**, **German (Deutsch)**, and **Spanish (Español)**.
3. **CLI Utility & Test Improvements**: Bug fixes, edge-case unit tests, or output-format refinements for our zero-dependency Python 3 standard-library tools.
4. **Dataset Errata & Documentation Clarity**: Fixes for broken links, ambiguous field definitions, or spreadsheet formula edge cases.

## Hard Contribution Boundaries

To keep every repository compliant, portable, and vendor-neutral:

- **Zero External Dependencies for Core CLIs**: Core scripts must remain compatible with standard Python 3.9+ without third-party packages.
- **Zero Confidential or Personal Data**: Never commit real buyer names, factory contact lists, private quotes, API keys, or non-public agreements. All examples must remain synthetic.
- **No Unsolicited Promotional Content**: Pull requests adding third-party commercial ads, affiliate links, or unrelated directories will be declined.

## Pull Request Checklist

Before opening a pull request, please verify locally:

```bash
python3 -m unittest discover -s tests -v
```

- All automated unit tests and integrity checks pass cleanly.
- If a primary guide or README changes, flag or update matching multilingual counterparts (`en`, `zh-CN`, `de`, `es`) to maintain cross-language parity.
- All contributions are licensed under the repository's **MIT License**.
