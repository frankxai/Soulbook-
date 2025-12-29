# The Creator's Soulbook
*Write the book your soul came here to write.*

---

## Quick Navigation

| Section | Purpose |
|---------|---------|
| [[Daily Reflection]] | Today's check-in |
| [[Weekly Review]] | This week's review |
| [[My Life Book]] | Your chosen path |
| [[Pillar Dashboard]] | 7 Pillars overview |

---

## My Soulbook Stats

```dataview
TABLE WITHOUT ID
  file.name as "Entry",
  date as "Date",
  energy as "Energy",
  mind as "Mind",
  soul as "Soul"
FROM "Daily"
SORT date DESC
LIMIT 7
```

---

## The 7 Pillars

### Foundation Layer
| Pillar | Status | Last Updated |
|--------|--------|--------------|
| [[Energy]] | `= this.energy-status` | `= this.energy-updated` |
| [[Mind]] | `= this.mind-status` | `= this.mind-updated` |
| [[Soul]] | `= this.soul-status` | `= this.soul-updated` |

### Growth Layer
| Pillar | Status | Last Updated |
|--------|--------|--------------|
| [[Craft]] | `= this.craft-status` | `= this.craft-updated` |
| [[Capital]] | `= this.capital-status` | `= this.capital-updated` |
| [[Circle]] | `= this.circle-status` | `= this.circle-updated` |

### Integration Layer
| Pillar | Status | Last Updated |
|--------|--------|--------------|
| [[Legacy]] | `= this.legacy-status` | `= this.legacy-updated` |

---

## Choose Your Life Book

> [!tip] Which Life Book speaks to you?
> The same 7 Pillars, three different languages.

### For Artists & Musicians
**[[Life Symphony]]** - *"Compose Your Extraordinary Life"*
7 Movements: Rhythm, Melody, Harmony, Composition, Amplification, Ensemble, Masterwork

### For Seekers & Visionaries
**[[Golden Path]]** - *"Walk Your Journey to the Golden Age"*
7 Waypoints: Vitality, Clarity, Alignment, Mastery, Abundance, Fellowship, Arrival

### For Builders & Architects
**[[7 Pillars]]** - *"Build Your Life Architecture"*
7 Pillars: Energy, Mind, Soul, Craft, Capital, Circle, Legacy

---

## Today's Focus

> [!question] What pillar needs attention today?
>
> Check your [[Daily Reflection]] and pick ONE pillar to focus on.

**Current Focus**: `= this.current-focus`
**Days on Focus**: `= this.focus-days`

---

## Recent Journal Entries

```dataview
LIST
FROM "Journal"
SORT file.ctime DESC
LIMIT 5
```

---

## Quick Actions

- [ ] Complete today's [[Daily Reflection]]
- [ ] Review one [[Pillars|Pillar]] deeply
- [ ] Update [[My Life Book]] progress
- [ ] Write in [[Journal]]

---

## Resources

- [Soulbook Web](https://frankx.ai/soulbook)
- [AI Coaching Prompts](https://github.com/frankx/soulbook/tree/main/prompts)
- [Community Discord](https://discord.gg/soulbook)

---

*"The golden path is not ahead of you. It's beneath your feet. Start walking."*
