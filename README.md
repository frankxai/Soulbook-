<div align="center">

# ✨ The Creator's Soulbook

### *Write the Book Your Soul Came Here to Write*

<img src="assets/images/soulbook-hero.png" alt="The Creator's Soulbook - 7 Pillars of Transformation" width="600"/>

[![MIT License](https://img.shields.io/badge/License-MIT-gold.svg)](LICENSE)
[![Obsidian](https://img.shields.io/badge/Obsidian-Ready-7c3aed.svg)](https://obsidian.md)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Compatible-orange.svg)](https://claude.ai)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg)](CONTRIBUTING.md)

**A transformational life operating system built on 7 pillars.**
**Open-source. AI-powered. For creators who refuse to live ordinary lives.**

[📥 Download Vault](#-quick-start) • [🎯 Take Assessment](https://frankx.ai/soulbook/assessment) • [📖 Documentation](docs/GETTING_STARTED.md) • [🤖 AI Prompts](prompts/README.md)

---

</div>

## 🌟 What is the Soulbook?

The Soulbook is a **personal transformation framework** that helps you design, track, and optimize all dimensions of your extraordinary life.

Unlike generic journals or productivity systems, the Soulbook recognizes that **life is multidimensional**—and gives you the tools to master all 7 pillars simultaneously.

> *"Your life is a book only you can write. The Soulbook gives you the framework. You bring the soul."*

---

## 🏛️ The 7 Pillars

```mermaid
graph TB
    subgraph INTEGRATION["🏆 INTEGRATION LAYER"]
        L[🔮 LEGACY<br/>What You Leave Behind]
    end

    subgraph GROWTH["📈 GROWTH LAYER"]
        CR[🎨 CRAFT<br/>Your Mastery]
        CA[💰 CAPITAL<br/>Your Resources]
        CI[👥 CIRCLE<br/>Your People]
    end

    subgraph FOUNDATION["🏗️ FOUNDATION LAYER"]
        E[⚡ ENERGY<br/>Your Vitality]
        M[🧠 MIND<br/>Your Clarity]
        S[💫 SOUL<br/>Your Alignment]
    end

    L --> CR
    L --> CA
    L --> CI
    CR --> E
    CR --> M
    CA --> M
    CA --> S
    CI --> S
    CI --> E

    style L fill:#9333ea,stroke:#7c3aed,color:#fff
    style CR fill:#22c55e,stroke:#16a34a,color:#fff
    style CA fill:#3b82f6,stroke:#2563eb,color:#fff
    style CI fill:#6366f1,stroke:#4f46e5,color:#fff
    style E fill:#ef4444,stroke:#dc2626,color:#fff
    style M fill:#f97316,stroke:#ea580c,color:#fff
    style S fill:#eab308,stroke:#ca8a04,color:#fff
```

| Pillar | Focus | Key Question |
|:------:|:------|:-------------|
| ⚡ **Energy** | Physical vitality, sleep, nutrition, movement | *Do I have the fuel for my vision?* |
| 🧠 **Mind** | Mental clarity, focus, learning, emotional regulation | *Is my thinking serving me?* |
| 💫 **Soul** | Values, purpose, authenticity, spiritual connection | *Am I living my truth?* |
| 🎨 **Craft** | Skills, expertise, creative output, mastery | *Am I building real capability?* |
| 💰 **Capital** | Financial freedom, resources, time, investments | *Do I have resources for my dreams?* |
| 👥 **Circle** | Relationships, community, mentors, support system | *Who walks with me?* |
| 🔮 **Legacy** | Long-term vision, impact, contribution, what remains | *What will I leave behind?* |

---

## 📚 Three Life Books, One Framework

The 7 Pillars can be experienced through three different "lenses"—choose the metaphor that speaks to your soul:

<table>
<tr>
<td align="center" width="33%">
<img src="assets/images/life-symphony.png" alt="Life Symphony" width="250"/>
<h3>🎵 Life Symphony</h3>
<em>For Artists & Creators</em>
<br/><br/>
Your life is a symphony.<br/>
Each pillar is a Movement.<br/>
You are the composer.
<br/><br/>
<strong>Movements:</strong> Rhythm, Melody, Harmony, Composition, Amplification, Ensemble, Masterwork
</td>
<td align="center" width="33%">
<img src="assets/images/golden-path.png" alt="Golden Path" width="250"/>
<h3>🌅 Golden Path</h3>
<em>For Seekers & Visionaries</em>
<br/><br/>
Your life is a pilgrimage.<br/>
Each pillar is a Waypoint.<br/>
You are the pilgrim.
<br/><br/>
<strong>Waypoints:</strong> Vitality, Clarity, Alignment, Mastery, Abundance, Fellowship, Arrival
</td>
<td align="center" width="33%">
<img src="assets/images/7-pillars.png" alt="The 7 Pillars" width="250"/>
<h3>🏛️ The 7 Pillars</h3>
<em>For Builders & Architects</em>
<br/><br/>
Your life is a building.<br/>
Each pillar is structural.<br/>
You are the architect.
<br/><br/>
<strong>Pillars:</strong> Energy, Mind, Soul, Craft, Capital, Circle, Legacy
</td>
</tr>
</table>

---

## 📥 Quick Start

### Option 1: Obsidian Vault (Recommended)

```bash
# Clone the repository
git clone https://github.com/frankxai/Soulbook-.git

# Open in Obsidian
# File → Open folder as vault → Select: Soulbook-/templates/obsidian/
```

### Option 2: Direct Download

[📥 Download ZIP](https://github.com/frankxai/Soulbook-/archive/refs/heads/main.zip)

### Option 3: Claude Code Integration

```bash
# Use the Soulbook skill in Claude Code
/skill soulbook
```

---

## 🗂️ Repository Structure

```
Soulbook-/
├── 📖 README.md                    # You are here
├── 📜 LICENSE                      # MIT License
├── 🤝 CONTRIBUTING.md              # How to contribute
│
├── 📚 docs/                        # Documentation
│   ├── GETTING_STARTED.md          # Onboarding guide
│   ├── LIFE_SYMPHONY.md            # Life Symphony complete guide
│   ├── GOLDEN_PATH.md              # Golden Path complete guide
│   └── 7_PILLARS.md                # The 7 Pillars complete guide
│
├── 🤖 prompts/                     # AI Prompts Library
│   ├── README.md                   # Prompts overview
│   ├── daily-reflection.txt        # Daily practice prompt
│   ├── weekly-review.txt           # Weekly review prompt
│   ├── life-symphony-session.txt   # Life Symphony coaching
│   ├── golden-path-session.txt     # Golden Path coaching
│   ├── 7-pillars-session.txt       # 7 Pillars coaching
│   └── crisis-support.txt          # Gentle crisis support
│
├── 🎨 assets/                      # Visual assets
│   └── images/                     # Generated visuals
│       ├── soulbook-hero.png       # Main hero image
│       ├── life-symphony.png       # Life Symphony visual
│       ├── golden-path.png         # Golden Path visual
│       └── 7-pillars.png           # 7 Pillars visual
│
└── 📝 templates/                   # Ready-to-use templates
    └── obsidian/                   # Obsidian vault
        ├── Soulbook Home.md        # Dashboard
        ├── .obsidian/              # Pre-configured settings
        ├── Pillars/                # 7 pillar pages
        ├── Life Books/             # 3 Life Book frameworks
        └── Templates/              # Daily & Weekly templates
```

---

## 🔄 The Transformation Flow

```mermaid
flowchart LR
    A[📊 Assess] --> B[📖 Choose Life Book]
    B --> C[📝 Daily Practice]
    C --> D[🔄 Weekly Review]
    D --> E[📈 Track Progress]
    E --> F[🎯 Adjust Focus]
    F --> C

    style A fill:#fbbf24,stroke:#f59e0b,color:#000
    style B fill:#a855f7,stroke:#9333ea,color:#fff
    style C fill:#22c55e,stroke:#16a34a,color:#fff
    style D fill:#3b82f6,stroke:#2563eb,color:#fff
    style E fill:#ec4899,stroke:#db2777,color:#fff
    style F fill:#f97316,stroke:#ea580c,color:#fff
```

### Daily Practice (5-10 min)
- **Morning**: Rate your foundation (Energy, Mind, Soul)
- **Evening**: Gratitude + one insight

### Weekly Review (30 min)
- Rate all 7 pillars
- Identify your focus pillar
- Set intentions for the week

### Monthly Deep Dive (2 hours)
- Full assessment
- Pattern analysis
- Goal adjustment

---

## 🤖 AI-Powered Reflection

The Soulbook includes a library of AI prompts designed for deep self-reflection with Claude or your preferred AI assistant.

### The Lifesmith Agent

```
You are the Lifesmith, an AI guide for the Creator's Soulbook.
Help me with my daily reflection.

Start by asking me to rate my three foundation pillars (1-10):
1. Energy - How is my physical vitality?
2. Mind - How is my mental clarity?
3. Soul - How is my alignment?

Then ask what I want to focus on today...
```

### Available Prompts

| Prompt | Purpose | When to Use |
|--------|---------|-------------|
| `daily-reflection.txt` | Morning/evening check-in | Daily |
| `weekly-review.txt` | Full pillar assessment | Sundays |
| `life-symphony-session.txt` | Musical metaphor coaching | Artists |
| `golden-path-session.txt` | Journey metaphor coaching | Seekers |
| `7-pillars-session.txt` | Builder metaphor coaching | Architects |
| `crisis-support.txt` | Gentle support when struggling | As needed |

[📖 See all prompts →](prompts/README.md)

---

## 🎯 Assessment

Not sure which Life Book is right for you?

**[🎯 Take the Free Soulbook Assessment →](https://frankx.ai/soulbook/assessment)**

You'll discover:
- ✅ Your 7 pillar scores
- ✅ Your strongest and weakest pillars
- ✅ Which Life Book matches your personality
- ✅ Personalized next steps

---

## 🌐 Ecosystem Integration

The Soulbook is part of the **Golden Age Creator Ecosystem**:

```mermaid
graph TB
    subgraph ECOSYSTEM["🌟 Golden Age Ecosystem"]
        GAC[📕 Golden Age of Creators<br/>The WHY]
        GA[📗 The Great Awakening<br/>The CONTEXT]
        GM[📘 The Goldmanack<br/>Daily Wisdom]
        SB[📙 The Soulbook<br/>Life System]
    end

    GAC --> SB
    GA --> SB
    GM --> SB

    style SB fill:#fbbf24,stroke:#f59e0b,color:#000
    style GAC fill:#ef4444,stroke:#dc2626,color:#fff
    style GA fill:#22c55e,stroke:#16a34a,color:#fff
    style GM fill:#3b82f6,stroke:#2563eb,color:#fff
```

| Book | Role | Description |
|------|------|-------------|
| **Golden Age of Creators** | The WHY | Creator economy transformation manifesto |
| **The Great Awakening** | The CONTEXT | Consciousness evolution narrative |
| **The Goldmanack** | The DAILY | 365 wisdom transmissions |
| **The Soulbook** | The SYSTEM | Life operating framework (you are here) |

---

## 🛠️ For Developers & AI Builders

### Claude Code Skill

The Soulbook includes a Claude Code skill for AI-assisted reflection:

```bash
# Reference in your claude config
.claude-skills/soulbook/
├── SKILL.md           # Skill definition
├── lifesmith.md       # Lifesmith agent (daily reflection)
└── soul-composer.md   # Soul Composer agent (Life Symphony)
```

### Integration Points

| Platform | Status | Description |
|----------|--------|-------------|
| **Obsidian** | ✅ Ready | Full vault with Dataview |
| **Claude Code** | ✅ Ready | AI agents for reflection |
| **Web App** | ✅ Ready | Assessment + download at frankx.ai |
| **Notion** | 🔜 Coming | Template import |
| **VS Code** | 🔜 Coming | Extension for daily reflection |

---

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Ways to contribute:**
- 📝 New reflection questions for pillars
- 🎨 Visual improvements and themes
- 🌍 Translations to other languages
- 📖 Documentation improvements
- 🔧 New integrations (Notion, Logseq, etc.)
- 🐛 Bug fixes and improvements

---

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

You are free to use, modify, and distribute the Soulbook for personal and commercial use.

---

## 🙏 Philosophy

> *"Most people journal. Few people transform."*

The Soulbook isn't another journal. It's not a productivity hack. It's a **life operating system** designed for creators who:

- Refuse to leave dimensions of their life unexamined
- Believe transformation is possible at any age
- Want a framework that honors both logic AND soul
- Are ready to write the book only they can write

---

<div align="center">

### ⭐ Star this repo if the Soulbook speaks to your soul

**[📥 Download](https://github.com/frankxai/Soulbook-/archive/refs/heads/main.zip)** • **[🎯 Assess](https://frankx.ai/soulbook/assessment)** • **[🌐 Website](https://frankx.ai/soulbook)** • **[𝕏 Twitter](https://twitter.com/FrankXio)**

---

*"Your life is a book only you can write. Start writing."*

**Made with ✨ by [FrankX](https://frankx.ai)**

</div>
