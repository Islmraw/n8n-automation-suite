# n8n-automation-suite

> Suite d'automatisations [n8n](https://n8n.io) pour l'acquisition B2B et la conciergerie augmentée par IA. Conçue par **[Isenji](https://isenji.fr)**, conseil en automatisation IA.

## Description du système

Ce dépôt regroupe **10 workflows n8n** répartis en deux systèmes complémentaires, prêts à importer.

### 1. Pipeline d'acquisition B2B (4 workflows)

Un tunnel complet, de la détection du prospect au reporting hebdomadaire. **Notion** est la source de vérité ; le champ `Statut` pilote tout l'entonnoir (`À contacter → Email J0 → Relance J+3/J+7 → CHAUD/TIÈDE/FROID → RDV pris → Signé`).

```text
[WF1] Scraping       → Lundi 08h   → Apify (Google Maps) + enrichissement → Notion
[WF2] Séquences      → Mardi 09h   → Génération email (OpenRouter) + envoi Brevo
[WF3] Qualification  → Toutes 2h   → Lecture Gmail + classification IA → Notion + Telegram
[WF4] Rapport        → Vendredi 17h → Métriques hebdo → Email + Telegram
```

| Fichier | Rôle | Déclencheur |
| --- | --- | --- |
| [`workflow_1_scraping.json`](workflows/workflow_1_scraping.json) | Scraping Google Maps + enrichissement → Notion | Cron lundi 08h |
| [`workflow_2_sequences.json`](workflows/workflow_2_sequences.json) | Génération + envoi des emails de séquence | Cron mardi 09h |
| [`workflow_3_qualification.json`](workflows/workflow_3_qualification.json) | Classification IA des réponses entrantes | Toutes les 2 h |
| [`workflow_4_rapport.json`](workflows/workflow_4_rapport.json) | Rapport hebdomadaire de performance | Cron vendredi 17h |

### 2. Conciergerie IA — standard téléphonique augmenté (6 workflows)

Sous-système connecté à un agent vocal : chaque appel déclenche un webhook qui identifie l'interlocuteur, sert les infos du logement, journalise, escalade si besoin, et alimente un digest hebdomadaire + des commandes Telegram.

| Fichier | Rôle |
| --- | --- |
| [`wf_c1_identify_caller.json`](workflows/wf_c1_identify_caller.json) | Identifie l'appelant à partir du numéro |
| [`wf_c2_get_property_info.json`](workflows/wf_c2_get_property_info.json) | Retourne les informations du logement |
| [`wf_c3_escalate.json`](workflows/wf_c3_escalate.json) | Escalade vers la fondatrice / l'équipe |
| [`wf_c4_log_call.json`](workflows/wf_c4_log_call.json) | Journalise l'appel dans Notion |
| [`wf_c5_digest_hebdo.json`](workflows/wf_c5_digest_hebdo.json) | Digest hebdomadaire des appels |
| [`wf_c6_telegram_commands.json`](workflows/wf_c6_telegram_commands.json) | Commandes de pilotage via Telegram |

## Technologies

- **n8n** — orchestration (auto-hébergé), Cron + Webhooks
- **Apify** — Google Maps Scraper
- **OpenRouter** — génération et classification par LLM
- **Notion API** — base « Prospects » / CRM logements (source de vérité)
- **Brevo (Sendinblue)** — envoi d'emails
- **Gmail** — lecture des réponses
- **Telegram** — notifications & commandes temps réel

## Cas d'usage

- Industrialiser la **prospection B2B** d'une agence (scraping → outreach → qualification → reporting)
- Doter une **conciergerie / gestion locative** d'un accueil téléphonique intelligent et traçable
- Réutiliser des briques d'automatisation IA prêtes à l'emploi

## Importer dans n8n

1. n8n → **Workflows** → **Import from File**.
2. Importez chaque `.json` du dossier [`workflows/`](workflows/).
3. Reconnectez vos credentials sur les nœuds concernés (Apify, OpenRouter, Notion, Brevo, Gmail, Telegram) — **non inclus** dans l'export.
4. Renseignez les secrets dans `Settings → Variables` / `Settings → Credentials` de votre instance.
5. Pour les workflows conciergerie, récupérez les **URL de production des webhooks** et branchez-les sur votre agent vocal.

> **Sécurité** — Les exports n8n ne contiennent **aucune clé d'API** : seules les *références* de credentials et les *noms de variables* sont conservés. Aucun secret n'est versionné dans ce dépôt.

## Auteur

**Isenji** — Conseil & ingénierie en automatisation IA · [isenji.fr](https://isenji.fr)
