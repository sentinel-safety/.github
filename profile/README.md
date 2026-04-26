# SENTINEL — Open-Source Child Safety Intelligence

Behavioral detection for platforms that need to protect children online.

SENTINEL is an open-source compliance platform that detects online grooming through behavioral pattern analysis across communication sessions, catching what keyword filters miss.

## What SENTINEL Does

Most platforms rely on keyword filters or post-hoc reporting. Predators have adapted: they avoid flagged words, build trust over weeks, and move off-platform before anything overtly harmful appears.

SENTINEL watches behavior over time across four signal types:

- Linguistic signals: how conversation style shifts as escalation develops
- Graph signals: coordinated targeting patterns, who is approaching whom
- Temporal signals: escalation velocity, contact frequency, cross-session trajectory
- Fairness signals: every detection model passes a demographic parity audit before deployment

Every risk score (0-100) includes a plain-language explanation. Moderators see why, not just a number.

## Compliance Infrastructure

SENTINEL implements the compliance stack required by EU DSA Article 28, UK Online Safety Act, COPPA, and NCMEC mandatory reporting (18 U.S.C. 2258A):

- Tamper-evident 7-year audit logs
- Automated CyberTipline report generation (24-hour reporting clock)
- Evidence preservation with chain-of-custody (90-day statutory retention)
- GDPR erasure handling and COPPA data minimization
- Privacy-preserving federation: share threat signatures without sharing raw messages

## Quick Start

git clone https://github.com/sentinel-safety/SENTINEL.git
cd SENTINEL && cp .env.example .env && docker-compose up -d

Under an hour to first integration. Runs entirely on your infrastructure.

## Who It's For

SENTINEL is designed for platforms that cannot afford a dedicated trust and safety team but need production-grade compliance infrastructure: indie games, small social networks, educational tools, community platforms.

Free for any platform under $100k annual revenue and all non-commercial/research use. Commercial license for larger platforms. License converts to Apache 2.0 in 2046.

Main repo: https://github.com/sentinel-safety/SENTINEL
Contact: sentinel.childsafety@gmail.com

SENTINEL is in active v1 development. Production deployments should include a human review layer.
