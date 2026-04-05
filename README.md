# ZENF IA - Chatbot Starter Kit

Kit de demarrage pour deployer un chatbot IA multi-canal pour votre entreprise.

> Par [ZENF IA](https://zenf-ia.com) - Agence IA sur mesure, Paris

## Fonctionnalites

- **Multi-canal** : WhatsApp Business, Messenger, Widget Web
- **IA Conversationnelle** : Propulse par GPT-4o
- **Prise de RDV** : Integration Google Calendar
- **Qualification** : Tri automatique des demandes
- **RGPD** : Message de consentement integre
- **Multilingue** : Francais, Anglais, Espagnol, Allemand

## Architecture

```
Client                    Chatbot ZENF IA                    Backend
  |                            |                               |
  |  Message WhatsApp/Web      |                               |
  |--------------------------->|                               |
  |                            |  Analyse intention (GPT-4o)   |
  |                            |------------------------------>|
  |                            |                               |
  |                            |  Classification :             |
  |                            |  - FAQ -> Reponse auto        |
  |                            |  - RDV -> Google Calendar     |
  |                            |  - Devis -> Notification      |
  |                            |  - Urgence -> Transfert human |
  |                            |<------------------------------|
  |  Reponse personnalisee     |                               |
  |<---------------------------|                               |
```

## Configuration rapide

### 1. Variables d'environnement

Creez un fichier `.env` a la racine :

```env
# OpenAI
OPENAI_API_KEY=votre_cle_openai
OPENAI_MODEL=gpt-4o

# WhatsApp Business API
WHATSAPP_TOKEN=votre_token
WHATSAPP_PHONE_ID=votre_phone_id
WHATSAPP_VERIFY_TOKEN=votre_verify_token

# Google Calendar (optionnel)
GOOGLE_CALENDAR_ID=votre_calendar_id
GOOGLE_SERVICE_ACCOUNT=votre_service_account.json

# Configuration entreprise
BUSINESS_NAME=Votre Entreprise
BUSINESS_PHONE=+33600000000
BUSINESS_EMAIL=contact@votre-entreprise.fr
BUSINESS_HOURS=Lundi-Vendredi 9h-18h
```

### 2. Personnalisation du prompt systeme

Editez `config/system-prompt.txt` pour adapter le chatbot a votre activite :

```
Vous etes l'assistant IA de [NOM_ENTREPRISE].
Votre role : repondre aux questions des clients, prendre des RDV,
et qualifier les demandes entrantes.

Regles :
- Toujours repondre en francais
- Etre poli et professionnel
- Ne jamais inventer d'informations
- Proposer un RDV si le client semble interesse
- Transferer a un humain si la demande est complexe

Informations entreprise :
- Services : [VOS_SERVICES]
- Horaires : [VOS_HORAIRES]
- Adresse : [VOTRE_ADRESSE]
- Tarifs : [VOS_TARIFS_PUBLICS]
```

### 3. Configuration RGPD

Le fichier `config/rgpd-consent.json` contient le message de consentement :

```json
{
  "message_consentement": "Bienvenue ! En continuant cette conversation, vous acceptez que vos messages soient traites par notre assistant IA. Vos donnees sont protegees conformement au RGPD.",
  "options": ["J'accepte", "En savoir plus", "Refuser"],
  "politique_url": "https://votre-site.com/politique-de-confidentialite"
}
```

## Structure du projet

```
zenf-ia-chatbot-starter/
├── README.md
├── config/
│   ├── system-prompt.txt
│   ├── rgpd-consent.json
│   ├── faq.json
│   └── business-config.json
├── templates/
│   ├── whatsapp-webhook.json
│   ├── messenger-webhook.json
│   └── web-widget.html
├── examples/
│   ├── cabinet-medical.json
│   ├── commerce-local.json
│   └── agence-interim.json
└── docs/
    ├── INSTALLATION.md
    ├── PERSONNALISATION.md
    └── RGPD.md
```

## Exemples par secteur

### Cabinet medical
- Prise de RDV automatique
- Rappels 24h avant
- Reponse aux questions frequentes (horaires, documents a apporter)
- Orientation vers les urgences si necessaire

### Commerce local
- Informations sur les produits/services
- Horaires d'ouverture
- Prise de commande
- Programme fidelite

### Agence d'interim
- Pre-qualification des candidats
- Envoi d'offres d'emploi personnalisees
- Prise de RDV pour entretien
- Suivi des missions

## Besoin d'un deploiement professionnel ?

Ce starter kit est un point de depart. Pour un chatbot entierement configure et deploye :

- [Reserver un audit IA gratuit (30 min)](https://zcal.co/zenf-ia/60min)
- Email : contact@zenf-ia.com
- Tel : 06 59 25 79 09

## Licence

MIT License

---

*Cree par [ZENF IA](https://zenf-ia.com) - Agence IA sur mesure pour TPE/PME, Paris*
