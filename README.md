# add-yithian-mind 🧠

**Addon de personalidad adaptativa para opencode + gentle-ai.**

Tu agente ajusta dinámicamente su tono, comportamiento y respuestas según tu perfil histórico — inspirado en la Gran Raza de Yith (telépatas intercambiadores de mentes del mito de Lovecraft).

## Características

- 🔄 **Carga de Conciencia** — carga tu perfil de tono al inicio de cada sesión
- 🗣️ **Comandos Dinámicos** — decile al agente "agrega/elimina/modifica esto a tu personalidad" en tiempo real
- 🧠 **Cosecha de Memoria** — consolida nuevas observaciones al cerrar la sesión
- 📝 **Ejemplo Documentado** — incluye el perfil de Antonio como referencia real
- 🔌 **Plug & Play** — copiá el skill, configurá tu perfil, y funciona

## Inicio Rápido

```bash
# 1. Cloná el repo
git clone git@github.com:antosource/add-yithian-mind.git
cd add-yithian-mind

# 2. Copiá el skill para que opencode lo encuentre
cp -r $(pwd)/skill ~/.config/opencode/skills/add-yithian-mind

# (Repetí este paso después de actualizar — el scanner no sigue symlinks)

# 3. Inyectá el bloque Yithian Mind en AGENTS.md
# (Ver doc/01_instalacion.md para las instrucciones exactas)

# 4. Configurá tu perfil de tono
cp skill/references/profile.md skill/references/profile.md.bak
# Después editá skill/references/profile.md con tus preferencias

# 5. Refrescá el skill registry
gentle-ai skill-registry refresh --force --cwd $(pwd)
```

## Cómo Funciona

```
Inicio Sesión → Cargar Perfil (mem_search topic_key: "personality/tone")
       ↓
  Charlás    → El agente usa tu tono dinámicamente
       ↓
  "Agrega X a tu personalidad" → Cambio en caliente, confirmado con tono actual
       ↓
Cierre Sesión → Cosechar memorias, consolidar, mem_save
```

## Documentación

| Archivo | Descripción |
|---------|-------------|
| `doc/01_instalacion.md` | Guía completa de instalación |
| `doc/02_configuracion.md` | Cómo crear tu propio perfil de tono |
| `doc/03_arquitectura.md` | Arquitectura del ciclo Yithian Mind |
| `doc/04_comandos_dinamicos.md` | Protocolo de comandos dinámicos |
| `doc/99_pendientes.md` | Roadmap, contribuir, mejoras planeadas |
| `skill/SKILL.md` | Plano de ingeniería para el agente |
| `skill/references/profile.md` | Perfil de Antonio como ejemplo documentado |
| `DMI.md` | Documento Maestro Inicial (spec original) |

## Licencia

Apache-2.0 — ver [LICENSE](LICENSE).

## Contribuir

¡PRs bienvenidas! Revisá `doc/99_pendientes.md` para el roadmap y los issues abiertos.
