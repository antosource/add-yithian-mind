# add-yithian-mind 🧠

**Adaptive personality addon for opencode + gentle-ai.**

Your AI agent dynamically adjusts its tone, behavior, and responses based on your historical profile — inspired by the Great Race of Yith (mind-swapping telepaths from the Lovecraft mythos).

## Features

- 🔄 **Consciousness Load** — loads your tone profile on every session start
- 🗣️ **Dynamic Commands** — tell the agent "add/remove/change this to your personality" in real time
- 🧠 **Memory Harvest** — consolidates new observations on session close
- 📝 **Documented Example** — comes with Antonio's profile as a real-world reference
- 🔌 **Plug & Play** — link the skill, configure your profile, it just works

## Quick Start

```bash
# 1. Clone the repo
git clone git@github.com:antosource/add-yithian-mind.git
cd add-yithian-mind

# 2. Copy the skill so opencode can find it
cp -r $(pwd)/skill ~/.config/opencode/skills/add-yithian-mind

# (Re-run this after pulling updates — the scanner doesn't follow symlinks)

# 3. Inject the Yithian Mind block into AGENTS.md
# (See doc/01_instalacion.md for the exact instructions)

# 4. Configure your tone profile
cp skill/references/profile.md skill/references/profile.md.bak
# Then edit skill/references/profile.md with your preferences

# 5. Refresh the skill registry
gentle-ai skill-registry refresh --force --cwd $(pwd)
```

## How It Works

```
Session Start  →  Load Profile (mem_search topic_key: "personality/tone")
       ↓
  You Chat     →  Agent uses your tone dynamically
       ↓
  "Add X to your personality"  →  Hot update, confirmed with current tone
       ↓
Session End    →  Harvest memories, consolidate, mem_save
```

## Documentation

| File | Description |
|------|-------------|
| `doc/01_instalacion.md` | Full installation and setup guide |
| `doc/02_configuracion.md` | How to create your own tone profile |
| `doc/03_arquitectura.md` | Yithian Mind cycle architecture |
| `doc/04_comandos_dinamicos.md` | Dynamic command protocol |
| `doc/99_pendientes.md` | Roadmap, contributing, planned features |
| `skill/SKILL.md` | Engineering blueprint for the agent |
| `skill/references/profile.md` | Antonio's profile as documented example |
| `DMI.md` | Initial Master Document (original spec) |

## License

Apache-2.0 — see [LICENSE](LICENSE).

## Contributing

PRs welcome! Check `doc/99_pendientes.md` for the roadmap and open issues.
