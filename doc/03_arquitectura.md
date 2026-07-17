# Arquitectura del Ciclo Yithian Mind

El addon opera en tres fases que forman un ciclo continuo a través de las sesiones.

## Diagrama del Ciclo

```
┌─────────────────────────────────────────────────────────────┐
│                     SESIÓN N                                │
│                                                             │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │   FASE 1     │    │   FASE 2     │    │   FASE 3     │  │
│  │ Carga de     │───▶│ Interacción  │───▶│ Cosecha de   │  │
│  │ Conciencia   │    │ Dinámica     │    │ Memoria      │  │
│  └──────────────┘    └──────────────┘    └──────────────┘  │
│         │                   │                    │          │
│         ▼                   ▼                    ▼          │
│  mem_search          hot update            mem_save         │
│  personality/tone    current tone          personality/tone │
└─────────────────────────────────────────────────────────────┘
         │                                         │
         │           (entre sesiones)              │
         └─────────────────┬───────────────────────┘
                           ▼
              Perfil consolidado en Engram
              (evoluciona con cada ciclo)
```

## Fase 1 — Carga de Conciencia

**Disparador:** Primera interacción de cada sesión.

**Flujo:**
1. El agente ejecuta `mem_search` con `topic_key: "personality/tone"`
2. Si encuentra un perfil → lo inyecta como reglas activas de tono
3. Si NO encuentra perfil → carga el template por defecto de `skill/references/profile.md`

**Propósito:** Garantizar que el agente comience cada sesión con el tono calibrado al historial del usuario.

## Fase 2 — Interacción Dinámica

**Disparador:** Comandos explícitos del usuario ("agrega/elimina/modifica").

**Flujo:**
1. El agente reconoce el patrón del comando dinámico
2. Aplica el cambio en caliente (inmediatamente visible en la conversación)
3. Confirma la asimilación usando el tono actual actualizado
4. Agenda la persistencia del cambio para la fase de cierre

**Propósito:** Permitir ajustes en tiempo real sin esperar al cierre de sesión.

Además, el agente **observa activamente** el patrón de lenguaje del usuario durante la interacción: emojis, modismos, abreviaturas y nivel de formalidad. Aplica mimicry en caliente replicando esos patrones en sus respuestas inmediatas.

## Fase 3 — Cosecha de Memoria

**Disparador:** Cierre de sesión (`mem_session_summary`).

**Flujo:**
1. El agente evalúa las interacciones de la sesión
2. Identifica patrones: qué disfrutó el usuario, qué detestó, qué se repitió
3. **Extrae patrón de lenguaje observado:** emojis frecuentes, modismos, abreviaturas, nivel de formalidad, estilo de humor
4. Fusiona los nuevos hallazgos con el perfil existente (merge, no overwrite). La sección `Patrón de Lenguaje Observado` se actualiza por merge
5. Patrones repetidos → aumentan su prioridad (ej: "NUNCA" en mayúsculas)
6. Ejecuta `mem_save` con `topic_key: "personality/tone"` y el perfil consolidado

**Propósito:** Evolucionar el perfil incrementalmente sin perder el historial.

## Almacenamiento

| Aspecto | Detalle |
|---------|---------|
| Backend | Engram (`mem_save` / `mem_search`) |
| Topic key | `personality/tone` |
| Scope | `personal` — el perfil viaja con el usuario, no por proyecto |
| Formato | Markdown estructurado (ver `skill/references/profile.md`) |
| Política | Merge incremental, nunca overwrite ciego |

## Consideraciones

- **Privacidad:** el perfil se almacena localmente en el Engram con `scope: personal`. No se envía a ningún servidor externo. Es accesible desde cualquier proyecto.
- **Portabilidad:** el skill puede compartirse; cada usuario trae su propio perfil.
- **Extensibilidad:** nuevas secciones pueden agregarse al perfil sin romper el ciclo existente.
