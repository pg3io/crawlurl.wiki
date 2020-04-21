Fichier de configuration par défaut *list.yml*
Format du fichier : yaml

# Paramètre de base
| Paramètre | Type | Nécessaire | Détails |
| --------- | ---- | ---------- | ------- |
| delay | *string* | non | tempo entre chaque crawk en seconde. par défaut à 30s |
| thread | *string* | non | nombre d’exécution en parallèle. par défaut 2 |

# Définition des sites à controler
variable "*website*"
## Variables

| Paramètre | Type | Nécessaire | Détails |
| --------- | ---- | ---------- | ------- |
| url | *string* | oui | adresse du site |
| search | *string* | non | mot à chercher dans la sinon, uniquement check du return code |
| warning |  | non | réponse time warning. par défaut 0.2 |
| critial |  | non | réponse time critial. par défaut 0.3 |
| tags |  | non | site de tags ajouté dans la log |

## Exemple
```yaml
website:
  - url: https://www.journaldugeek.com/

  - url: https://www.theverge.com
    search: phonographEvents
    warning: 0.3
    critical: 0.4

  - url: https://www.impots.gouv.fr/portail/
    search: mention-legales
    tags:
      - gouv
```