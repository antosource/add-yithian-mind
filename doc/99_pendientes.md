# Pendientes y Roadmap

## Implementado ✅

- [x] SKILL.md — plano de ingeniería del skill
- [x] references/profile.md — perfil de Antonio como ejemplo documentado
- [x] references/profile.md — sección `Patrón de Lenguaje Observado` (auto-poblado)
- [x] AGENTS.md — bloque Yithian Mind inyectable
- [x] README.md — portada del addon
- [x] doc/01_instalacion.md — guía de instalación
- [x] doc/02_configuracion.md — cómo crear tu perfil
- [x] doc/03_arquitectura.md — ciclo Yithian
- [x] doc/04_comandos_dinamicos.md — protocolo de comandos
- [x] LICENSE — Apache-2.0

## Próximos (Roadmap)

### v1.1 — Multi-profile support
- [ ] Permitir múltiples perfiles (trabajo / personal / humor)
- [ ] Comando para switchear entre perfiles: "cambia a perfil trabajo"

### v1.2 — Profile import/export
- [ ] Exportar perfil a JSON para compartir
- [ ] Importar perfil desde archivo externo
- [ ] Validación de estructura al importar

### v1.3 — Dry-run mode
- [ ] "muéstrame qué cambiarías sin aplicarlo"
- [ ] Preview de consolidación antes de `mem_save`

### v2.0 — Community features
- [ ] CI para validar estructura del skill
- [ ] GitHub Actions: lint de SKILL.md contra skill-style-guide
- [ ] Template generator: `gentle-ai add-yithian-mind init`
- [ ] Publicar en registry de addons de opencode (cuando exista)

## Cómo Contribuir

1. Fork el repo
2. Crear branch (`feat/nueva-feature` o `fix/arreglo-x`)
3. Commit con conventional commits
4. PR con descripción clara del cambio

Estilo de commit:
```
feat(scope): descripción corta
fix(scope): descripción corta
docs(scope): descripción corta
```

Sin "Co-Authored-By" ni atribuciones de IA.
