# Statut des services EasyAd

La page **[status.easyyad.com](https://status.easyyad.com)** indique en temps réel si les services
[EasyAd](https://easyyad.com) fonctionnent : sites et plateformes, API, diffusion des annonces (web,
smartlinks, Telegram, WhatsApp), paiements et emails. Elle donne aussi la disponibilité des 90 derniers jours et
le suivi des incidents.

> **English** — [status.easyyad.com](https://status.easyyad.com) shows in real time whether
> [EasyAd](https://easyyad.com) services are up, with 90-day uptime and incident updates.

## Comment c'est mesuré

- **Chaque minute, par nos serveurs** : chaque service est appelé par sa vraie adresse, comme un visiteur
  (sites, plateformes, script des annonces, smartlinks, documentation), et les contrôles internes sont faits
  en même temps (base de données, tâches automatiques, bot Telegram, passerelle WhatsApp, emails, paiements).
  La page lit ce résultat toutes les 30 secondes, avec 90 jours d'historique.
- **Toutes les 5 minutes, depuis l'extérieur** : une tâche GitHub Actions vérifie les mêmes services. Si nos
  serveurs ne répondent plus du tout, la page s'appuie sur cette vérification et le signale.
- Un échec est revérifié quelques secondes plus tard avant d'être compté : un hoquet du réseau n'est pas une
  panne. Un service qui répond en plus de 5 secondes est indiqué comme perturbé.
- Les incidents et les maintenances sont annoncés par l'équipe depuis l'espace d'administration.

Les mesures externes brutes sont publiques, dans la branche [`data`](../../tree/data) de ce dépôt.

## Un problème ?

Si un service ne fonctionne pas alors que cette page dit le contraire, écrivez-nous à
**support@easyyad.com**.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `config.json` | Les services surveillés et leurs adresses |
| `check.mjs`, `lib.mjs` | Un passage de vérification (Node.js 20, sans dépendance) |
| `site/index.html` | La page publique |
| `incidents.json` | Les incidents annoncés par l'équipe |

Fonctionnement détaillé, annonce des incidents et réutilisation de ce modèle : [MAINTENANCE.md](MAINTENANCE.md). Licence MIT.
