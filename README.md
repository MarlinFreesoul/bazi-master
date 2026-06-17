# 八字命理师 (Bazi Master)

> AI-powered Bazi (Four Pillars of Destiny) systematic interpretation engine

## Overview

This project provides a comprehensive, rigorously-defined methodology for Bazi (八字) chart calculation and interpretation, combining classical Chinese metaphysical texts with modern AI assistance.

The core innovation is the **5-Layer 20-Step Systematic Interpretation Workflow** that enforces strict Stem-Branch (干支) interaction rules derived from classical principles.

## Key Features

- **Correct Interaction Routes**: Only horizontal (same row) and vertical (same pillar) interactions are valid — diagonal interactions are strictly prohibited
- **4 Self-Combination Exceptions**: 丁亥, 己亥, 辛巳, 癸巳 as the only cases where branches overcome stems
- **Greed-for-Generation Priority**: Sequential stem generation chains override restraint relationships
- **Same-Pillar Priority**: Vertical interactions within a pillar take precedence over cross-pillar ones
- **Systematic 5-Layer Analysis**: From chart calculation through dynamic timing to synthesized guidance

## Methodology

See [METHODOLOGY.md](./METHODOLOGY.md) for the complete interpretation framework.

### Quick Reference: Interaction Rules

| Interaction | Allowed? | Notes |
|-------------|----------|-------|
| Stem → Stem (horizontal) | ✅ | Adjacent only, 贪生忘克 |
| Branch → Branch (horizontal) | ✅ | 合冲刑害 |
| Stem ↔ Branch (vertical/same pillar) | ✅ | 同柱优先 |
| Diagonal | ❌ | Absolutely forbidden |
| Branch → generates Stem | ✅ | Energy rises |
| Branch → overcomes Stem | ❌ | Except 丁亥/己亥/辛巳/癸巳 (自合) |
| Stem → overcomes Branch | ✅ | 甲戊 incomplete (甲辰/甲戌 控偶弱) |
| Stem → generates Branch | ✅ | Energy descends, branch carries stem's nature |

## Tools Integration

This methodology is designed to work with:

| Tool | Role | Installation |
|------|------|-------------|
| `@mingai/mcp` | Chart calculation MCP server | `npx -y @mingai/mcp` |
| `@openfate/bazi-engine` | Accurate pillar calculation | `npm i @openfate/bazi-engine` |
| `jiwenxu025-boop/bazi-engine` | Event scanning + physical corrections | `pip install` from repo |

## Classical Sources

The interpretation methodology is grounded in:

- 《穷通宝鉴》 — Climate adjustment priority
- 《滴天髓》 — Stem-Branch substance and function
- 《渊海子平》 — Ten Gods and Patterns
- 《子平真诠》 — Pattern favorable/unfavorable flow
- 《三命通会》 — Spirit stars and luck cycles

## License

MIT

## Disclaimer

This project is for cultural learning and academic research only. Bazi is a traditional cultural practice. Analysis results do not constitute life decision advice.
