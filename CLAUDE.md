# CLAUDE.md - AI Assistant Guide for BlackBerry Threat Research Repository

## Repository Overview

This is **BlackBerry's Cyber Threat Intelligence (CTI) Research Repository**. It disseminates threat intelligence artifacts from the BlackBerry Threat Research & Intelligence team's published research.

**Key Characteristics:**
- **Content Type**: Pure research/intelligence content (not a code/software project)
- **Purpose**: Public dissemination of IOCs, detection rules, and threat data
- **License**: Apache 2.0
- **Primary Author**: BlackBerry Threat Research & Intelligence Team

## Repository Structure

```
/
├── README.md                          # Main project documentation
├── LICENSE                            # Apache 2.0 license
├── CLAUDE.md                          # This file
├── Blogs & Reports/
│   ├── Blogs/                         # Individual threat blog posts
│   │   └── YYYY-MM-DD - <Title>/      # Date-stamped directories
│   │       ├── README.md              # Summary and references
│   │       ├── <Threat>-iocs.csv      # Indicators of Compromise
│   │       ├── <Malware>.yar          # YARA detection rules
│   │       ├── STIX_*.json            # STIX threat bundles
│   │       └── MISP_*.json            # MISP event exports
│   └── Reports/                       # Comprehensive quarterly/themed reports
│       └── YYYY-MM-DD - <Title>/
└── Talks/                             # Conference presentations
    └── YYYY-MM-DD - <Conference>/
        ├── *.pdf                      # Presentation slides
        ├── sigma rules/               # Sigma detection rules
        ├── *.ipynb                    # Jupyter analysis notebooks
        └── threat sighting/           # MITRE ATT&CK mappings
```

## Content Types and Formats

### 1. Indicators of Compromise (IOCs)
**Format**: CSV files with columns: `Indicator,Type,Description`
**Indicator Types**:
- `Domain` - Malicious domains (C2 servers)
- `IP` - Command and control IP addresses (defanged with `[.]`)
- `SHA256` / `MD5` - File hashes
- `URL` - Full URLs (defanged with `hxxp`)

**Example**:
```csv
Indicator,Type,Description
example[.]ru,Domain,C2
192.168.1[.]1,IP,C2
abc123...,SHA256,Maldoc
```

### 2. YARA Rules
**Extension**: `.yar`
**Standard metadata fields**:
- `description`, `author`, `date`, `license`, `hash`
- Always includes Apache 2.0 license attribution

**Structure**:
```yara
import "pe"
rule Malware_Name {
   meta:
      description = "Detects Malware"
      author = "BlackBerry Threat Research Team"
      date = "YYYY-MM-DD"
      license = "Apache License 2.0..."
   strings:
      $s1 = "indicator" ascii wide
   condition:
      uint16(0) == 0x5a4d and all of ($s*)
}
```

### 3. Sigma Rules
**Extension**: `.yml`
**Naming**: `proc_creation_lnx_<description>.yml`
**Focus**: Linux process creation detection

**Structure**:
```yaml
title: Detection Rule Title
id: <UUID>
status: experimental
description: What this detects
references:
    - https://blogs.blackberry.com/
author: 'Name @handle'
date: YYYY/MM/DD
tags:
    - attack.<tactic>
    - attack.t<technique_id>
logsource:
    product: linux
    category: process_creation
detection:
    selection:
        Image|endswith: '/binary'
    condition: selection
falsepositives:
    - Unknown
level: medium
```

### 4. STIX Bundles
**Extension**: `.json` with `STIX_` prefix
**Content**: Structured threat intelligence in STIX 2.x format
- Attack patterns, indicators, campaigns, threat actors

### 5. MISP Events
**Extension**: `.json` with `MISP_` prefix
**Content**: Threat events in MISP format for sharing

### 6. MITRE ATT&CK Navigator
**Extension**: `.json` with `_ATT&CK_navigator` suffix
**Content**: Layer files for MITRE ATT&CK Navigator visualization

## Naming Conventions

### Directory Naming
- Format: `YYYY-MM-DD - <Descriptive Title>`
- Spaces allowed in names
- Always date-stamped for chronological tracking

### File Naming
| Type | Pattern | Example |
|------|---------|---------|
| IOCs | `<ThreatName>-iocs.csv` | `Gamaredon-iocs.csv` |
| YARA | `<MalwareName>.yar` | `Blackbyte.yar` |
| Sigma | `proc_creation_lnx_<desc>.yml` | `proc_creation_lnx_mount_hidepid.yml` |
| STIX | `STIX_<Description>.json` | `STIX_RomCom_Threat_Actor.json` |
| MISP | `MISP_<Description>.json` | `MISP_APT41_Event.json` |
| Navigator | `<Threat>_ATT&CK_navigator.json` | `Hive_ATT&CK_navigator.json` |

## Blog README Template

Each threat directory should include a README.md following this structure:

```markdown
# <Threat Name/Title>

## Summary

<2-3 paragraph summary of the threat, campaign, or research>

## Actionable Intelligence

| File | Description | Type |
|--------|--------|--------|
| [filename](GitHub URL) | Description | File Type |

## Reference

Blog: <URL to original BlackBerry blog post>
```

## Covered Threat Categories

This repository tracks multiple threat types:

- **APT Groups**: APT41, Mustang Panda, Gamaredon
- **Ransomware**: Monti, BianLian, ARCrypter, BlackByte
- **RATs/Implants**: RomCom RAT, Linux implants
- **Malware Loaders**: ChromeLoader, Dridex/TA575
- **Regional Threats**: Latin America, Eastern Europe, Asia Pacific

## Working with This Repository

### For AI Assistants

**DO:**
- Understand this is a CTI research repository, not a software project
- Help create properly formatted IOC CSVs, YARA rules, Sigma rules
- Assist with analyzing threat data and creating summaries
- Help structure new threat directories following established patterns
- Validate detection rule syntax (YARA, Sigma)

**DON'T:**
- Modify existing malware samples or IOCs without explicit request
- Create actual malicious code or improve malware capabilities
- Remove threat intelligence data without confirmation
- Change the date-based directory naming convention

### Adding New Threat Content

1. Create directory: `Blogs & Reports/Blogs/YYYY-MM-DD - <Title>/`
2. Add IOC file: `<ThreatName>-iocs.csv` with proper headers
3. Add detection rules (YARA/Sigma) if applicable
4. Add STIX/MISP exports if available
5. Create `README.md` following the template above
6. Link to original BlackBerry blog post

### Data Defanging Standards

IOCs should be defanged to prevent accidental access:
- URLs: `http` → `hxxp`, `https` → `hxxps`
- IPs: `192.168.1.1` → `192.168.1[.]1`
- Domains: `evil.com` → `evil[.]com`

## Git Workflow

- **Branch Strategy**: Direct commits to main branch (simple workflow)
- **Commit Messages**: Brief, descriptive (e.g., "Gamaredon report", "Q4 Report")
- **No Build Process**: Pure content repository

## External References

- **Blog Source**: https://blogs.blackberry.com/en/category/research-and-intelligence
- **GitHub**: https://github.com/blackberry/threat-research-and-intelligence

## Intelligence Standards Used

| Standard | Purpose | Specification |
|----------|---------|---------------|
| YARA | Malware detection signatures | https://yara.readthedocs.io |
| Sigma | SIEM detection rules | https://github.com/SigmaHQ/sigma |
| STIX 2.x | Threat intelligence exchange | https://oasis-open.github.io/cti-documentation/ |
| MISP | Threat event sharing | https://www.misp-project.org |
| MITRE ATT&CK | Adversary tactics/techniques | https://attack.mitre.org |
