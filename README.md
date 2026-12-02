# Lead Magnet Machine — Skill de Claude Code

Orquestador del sistema completo de lead magnets: entrevista estratégica, research de mercado, experto de industria, outline, escritura con visuales, 5 posts de LinkedIn, secuencias de stories de Instagram y 7 emails de seguimiento.

## Instalación

Copia la carpeta `lead-magnet/` a `~/.claude/skills/`:

```bash
git clone https://github.com/juanparamos/lead-magnet-skill.git
cp -r lead-magnet-skill/lead-magnet ~/.claude/skills/
```

## Uso

En Claude Code: `/lead-magnet` o "quiero crear un lead magnet".

## Configuración

- `lead-magnet/refs/config.json`: formato por defecto, canales, herramienta de email, constructor de landing.
- El SKILL.md usa variables `{{config.*}}` (nombre de empresa, industria, CTA) que se resuelven desde el `org-config` de AI-OS; fuera de AI-OS, reemplázalas a mano.
