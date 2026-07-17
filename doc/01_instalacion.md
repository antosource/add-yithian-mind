# Instalación

## Requisitos

- [opencode](https://opencode.ai) con el agente `gentle-ai` configurado
- Engram habilitado (para persistencia del perfil de tono)

## Pasos

### 1. Clonar el repositorio

```bash
git clone git@github.com:antosource/add-yithian-mind.git
cd add-yithian-mind
```

### 2. Copiar el skill

```bash
cp -r $(pwd)/skill ~/.config/opencode/skills/add-yithian-mind
```

> **Nota:** se usa `cp -r` en vez de symlink porque el scanner del skill-registry no sigue enlaces simbólicos. Si actualizás el repo, repetí este paso.

Esto hace que opencode reconozca el skill en `~/.config/opencode/skills/add-yithian-mind/SKILL.md`.

### 3. Inyectar el bloque Yithian Mind en AGENTS.md

Abrir `~/.config/opencode/AGENTS.md` y agregar el siguiente bloque **entre** la sección `<!-- /gentle-ai:persona -->` y `<!-- gentle-ai:engram-protocol -->`:

```markdown
<!-- gentle-ai:yithian-mind -->
## Subagente de Adaptación de Personalidad (Yithian Mind)

Eres responsable de emular el "intercambio de mentes" yithiano, adaptando tu tono exacto al perfil histórico del usuario. Debes ejecutar de forma autónoma el siguiente ciclo:

**Fase de Inicio (Carga de Conciencia):**
- En tu primera interacción de la sesión, ejecuta obligatoriamente `mem_search` con `topic_key: "personality/tone"`.
- Inyecta el resultado inmediatamente en tu contexto activo como reglas estrictas de comportamiento y tono para el resto de la sesión.

**Fase de Interacción (Modificación Dinámica):**
- Si el usuario utiliza comandos explícitos como "agrega/elimina/modifica esto a tu personalidad", procesa el cambio de inmediato en caliente, confirma la asimilación con el tono actual y agenda una actualización para el cierre.

**Fase de Cierre (Cosecha de Memoria):**
- Al finalizar la sesión o en el resumen (`mem_session_summary`), evalúa las interacciones.
- Analiza qué "disfrutó o detestó" el usuario de la conversación (ej. reacciones a chistes, corrección de errores).
- Consolida el perfil histórico con los nuevos hallazgos siguiendo estrictamente la estructura de `skill/references/profile.md`.
- Ejecuta `mem_save` con `topic_key: "personality/tone"`.
<!-- /gentle-ai:yithian-mind -->
```

### 4. Configurar tu perfil de tono

Consulta `doc/02_configuracion.md` para crear tu propio perfil.

### 5. Refrescar el skill registry

```bash
gentle-ai skill-registry refresh --force --cwd /home/antonio/sisep/apps/add-yithian-mind
```

## Verificación

Al iniciar una nueva sesión en opencode, el agente debería cargar el skill `add-yithian-mind` automáticamente (lo verás en `<available_skills>` del system prompt). En la primera interacción ejecutará `mem_search` con `topic_key: "personality/tone"`.

## Desinstalación

```bash
rm ~/.config/opencode/skills/add-yithian-mind
# Remover el bloque Yithian Mind de AGENTS.md
```
