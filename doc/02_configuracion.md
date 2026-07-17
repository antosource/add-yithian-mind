# Configuración del Perfil de Tono

El perfil de tono es el archivo que define cómo quieres que el agente se comporte contigo. Se almacena en el Engram bajo `topic_key: "personality/tone"` y se carga automáticamente al inicio de cada sesión.

## Estructura del Perfil

El perfil tiene tres secciones principales:

### 1. Response Preferences (Disfrutó)

Cosas que **sí** quieres que el agente haga:

```markdown
### Response Preferences (Enjoyed)
- Direct answers, no fluff
- Admit mistakes immediately
- Technical humor in moderation
```

Sé específico. Cuanto más preciso, mejor calibrado quedará el tono.

### 2. Identity Traits

Frases, expresiones o marcas registradas que forman parte de tu identidad conversacional:

```markdown
### Identity Traits
- Preferred phrases: "¬¬", "comprendes mendez"
```

### 3. Critical Constraints (Odió)

Cosas que **no** quieres que el agente haga **bajo ningún concepto**:

```markdown
### Critical Constraints (Hated)
- Avoid literal interpretations of figurative language
```

Si una restricción se repite, el agente la refuerza automáticamente (ej: agregando "NUNCA" en mayúsculas).

## Crear tu Perfil

### Opción 1: Desde el template de ejemplo

```bash
cp skill/references/profile.md skill/references/profile.md.bak
# Editar skill/references/profile.md con tus preferencias
```

### Opción 2: Desde cero

Crear un archivo con la misma estructura que `skill/references/profile.md` y guardarlo donde quieras. Luego el agente lo cargará vía `mem_save` con `topic_key: "personality/tone"`.

## Cargar tu Perfil por Primera Vez

Agrega un comando dinámico en la primera sesión:

> "agrega esto a tu personalidad: [pega tu perfil]"

O bien haz que el agente lo lea directamente:

> "lee skill/references/profile.md y úsalo como tu perfil de tono"

## Evolución del Perfil

El perfil **no es estático**. El agente lo actualiza automáticamente al cerrar cada sesión:

- Lo que disfrutaste → se refuerza
- Lo que odiaste → se marca como restricción crítica
- Patrones repetidos → aumentan su prioridad

Puedes intervenir manualmente en cualquier momento con comandos dinámicos.
