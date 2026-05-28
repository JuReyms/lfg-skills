# LFG Skills

Une collection publique de skills personnalisés pour [Claude Code](https://claude.ai/code).

Les skills étendent Claude Code avec des comportements spécialisés, déclenchés via des commandes slash (ex. `/assistant-feature`). Chaque skill est dans son propre dossier avec un fichier `SKILL.md` qui définit son nom, sa description et ses instructions.

## Skills disponibles

| Skill | Description |
|-------|-------------|
| [assistant-feature](./assistant-feature/SKILL.md) | Stress-teste un plan ou un design en interrogeant sans relâche jusqu'à résoudre chaque branche de l'arbre de décision. |

## Utilisation

Pour utiliser un skill de cette collection, copiez le dossier du skill dans le répertoire `.claude/` de votre projet (ou dans `~/.claude/` pour une disponibilité globale), puis invoquez-le avec `/nom-du-skill`.

```
.claude/
└── assistant-feature/
    └── SKILL.md
```

Claude Code détecte les skills automatiquement — aucune configuration supplémentaire n'est nécessaire.

## Structure

Chaque skill suit cette convention :

```
nom-du-skill/
└── SKILL.md    # frontmatter (name, description) + instructions
```

**Frontmatter de `SKILL.md` :**

```yaml
---
name: nom-du-skill
description: Résumé en une ligne affiché dans le sélecteur de skills.
---
```

## Contribuer

Les contributions sont les bienvenues. Ouvrez une PR avec votre `nom-du-skill/SKILL.md` en suivant la structure ci-dessus.

## Licence

MIT
