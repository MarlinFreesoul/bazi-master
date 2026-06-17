# 八字命理师 (Bazi Master)

> AI-powered Bazi (Four Pillars of Destiny) systematic interpretation engine.
> 28 cognitive assets. 2 calculation engines. 1 practice-role individual.

## Overview

A comprehensive Bazi interpretation system combining:
- **子平格局派** — pattern, strength, favorable elements
- **盲派做功派** — host/guest, body/use, work efficiency
- **Strict Stem-Branch interaction rules** — you defined them, the role enforces them

The system lives as a **practice-role individual** (`bazi-master`, IND-20260617-CCK5VY-7) with **28 cognitive assets** (10 principles + 18 procedures).

## Architecture

```
User → 八字命理师 (practice-role)
         │ "我需要排盘，请session调工具"
         ▼
       Claude Code session
         ├── mcp__taibu__bazi      → chart calculation
         ├── mcp__taibu__bazi_dayun → luck cycles
         └── bazi-engine CLI       → event scanning + physical corrections
         │
         ▼
       角色 → 28 cognitive assets → 8-part structured output
```

## Key Features

### Core Interaction Rules (your specifications)
| Interaction | Allowed? | Notes |
|-------------|----------|-------|
| Stem → Stem (horizontal) | ✅ | Adjacent only, 贪生忘克 |
| Branch → Branch (horizontal) | ✅ | 合冲刑害 |
| Stem ↔ Branch (vertical) | ✅ | 同柱优先 |
| Diagonal | ❌ | Absolutely forbidden |
| Branch → generates Stem | ✅ | Energy rises |
| Branch → overcomes Stem | ❌ | Except 丁亥/己亥/辛巳/癸巳 (自合) |
| Stem → overcomes Branch | ✅ | 甲戊 incomplete (甲辰/甲戌 控偶弱) |
| Stem → generates Branch | ✅ | Energy descends |

### Interpretation Capabilities
- **60 Jiazi Day-Pillar interpretations** — every day pillar analyzed
- **10-God position-based formulas** — full matrix (180+ entries)
- **Blind-style analysis** — host/guest, body/use, work efficiency,功神/废神
- **Follower pattern detection** — 从强/从弱/从杀/从财/从儿/化气/假从
- **Kongwang (空亡) analysis** — per-pillar void interpretation
- **Career analysis** — systematic官杀→印→食伤→财 chain
- **Wealth analysis** — source paths, carrying capacity, vault mechanics
- **Marriage compatibility** — stem/branch interaction + yongshen complement
- **Monthly precision** — narrowing annual trends to monthly windows
- **Missing birth hour** — 3-pillar fallback analysis
- **Clinical ethics** — 8 non-negotiable red lines

## Files

| File | Content |
|------|---------|
| [METHODOLOGY.md](./METHODOLOGY.md) | Complete 5-layer interpretation framework with all interaction rules |
| [day-pillars.md](./day-pillars.md) | 60 Jiazi day-pillar reference (human-readable) |
| [ROLE.md](./ROLE.md) | Complete cognitive asset inventory and architecture |

## Tools

| Tool | Type | Purpose |
|------|------|---------|
| `taibu-mcp` (`npx -y taibu-mcp`) | MCP stdio | Chart calculation, dayun, pillar resolve |
| `jiwenxu025-boop/bazi-engine` | Python CLI | 7 event scan types, physical corrections, personality |

## Classical Sources

- 《穷通宝鉴》 — Climate adjustment
- 《滴天髓》 — Stem-Branch substance/function
- 《渊海子平》 — Ten Gods and Patterns
- 《子平真诠》 — Pattern flow direction
- 《三命通会》 — Spirit stars, luck cycles
- 段建业《盲派命理》 — Host/guest, body/use, work analysis

## License

MIT

## Disclaimer

For cultural learning and academic research only. Bazi reveals patterns, not verdicts.
