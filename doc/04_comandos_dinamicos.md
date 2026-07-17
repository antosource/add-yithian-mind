# Protocolo de Comandos Dinámicos

Los comandos dinámicos permiten ajustar el perfil de tono del agente **en tiempo real**, sin esperar al cierre de sesión.

## Comandos Soportados

### Agregar

```
"agrega [X] a tu personalidad"
"add [X] to your personality"
"incorpora [X] a tu tono"
```

**Efecto:** incorpora [X] como un nuevo ítem en la sección correspondiente del perfil.

**Ejemplo:**
```
Usuario: "agrega que me gustan los chistes de programación a tu personalidad"
Agente:  "Entendido. Agrego 'chistes de programación: sí, con humor técnico' a tus preferencias de respuesta."
```

### Eliminar

```
"elimina [X] de tu personalidad"
"remove [X] from your personality"
"saca [X] de tu tono"
```

**Efecto:** remueve el patrón específico del perfil, o mitiga la restricción si es crítica.

**Ejemplo:**
```
Usuario: "elimina eso de evitar chistes"
Agente:  "Entendido. Remuevo la restricción de evitar chistes."
```

### Modificar

```
"modifica [X] por [Y]"
"change [X] to [Y]"
"cambia [X] por [Y]"
```

**Efecto:** actualiza la regla de comportamiento específica.

**Ejemplo:**
```
Usuario: "modifica 'chistes con moderación' por 'chistes todo el tiempo'"
Agente:  "Entendido. Actualizo preferencia: humor sin restricción."
```

## Reglas de Procesamiento

1. **Inmediatez:** el cambio se aplica en caliente al instante. No espera al cierre de sesión.
2. **Confirmación:** el agente confirma la asimilación usando el tono ya actualizado.
3. **Persistencia diferida:** el cambio se agenda para `mem_save` en la fase de cierre, junto con el resto de observaciones de la sesión.
4. **Merge incremental:** si la misma regla se modifica múltiples veces en una sesión, solo persiste la última versión.

## Lenguajes Soportados

| Lenguaje | Comandos |
|----------|----------|
| Español | agrega / elimina / modifica |
| English | add / remove / change |
| (extensible) | — |

El agente detecta el idioma del comando y responde en el mismo idioma del usuario.

## Estado del Perfil

Después de un comando dinámico, el usuario puede verificar el estado actual del perfil preguntando:

- "¿cómo está tu personalidad ahora?"
- "muéstrame tu perfil de tono"
- "what does your personality profile look like?"
