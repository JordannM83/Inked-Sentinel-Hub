# Inked-Sentinel-Hub
Inked Sentinel Hub

Une plateforme SaaS pour freelance/dev qui combine gestion d’activité + audit OSINT/cybersécurité client.

Concept

Tu crées un outil qui permet à un développeur freelance ou une petite agence de gérer ses clients, ses projets, ses devis/factures, mais aussi de proposer des pré-audits cybersécurité automatisés.

En gros :

“Je gère mes clients, mes projets et je peux scanner leur présence en ligne pour produire un rapport de sécurité professionnel.”

Modules principaux
1. CRM clients
Ajouter un client
Ajouter ses contacts
Ajouter ses domaines web
Ajouter ses réseaux sociaux
Historique des échanges
Notes internes

Exemple :

Client : Phoenix Conseil
Domaine : phoenix-conseil.fr
Contact : contact@phoenix-conseil.fr
Statut : client actif
2. Gestion projets
Création de projets
Kanban : À faire / En cours / Terminé
Tâches
Deadlines
Temps passé
Fichiers liés au projet
3. Devis et factures
Génération de devis PDF
Génération de factures PDF
Numérotation automatique
Statut : brouillon, envoyé, accepté, payé
Envoi par email
4. Portail client

Le client peut se connecter pour voir :

l’avancement du projet ;
ses documents ;
ses factures ;
ses rapports de sécurité ;
les messages importants.
5. Module OSINT

Pour chaque client, tu peux lancer une analyse automatique.

Recherche sur :

domaine ;
emails exposés ;
sous-domaines ;
DNS ;
Whois ;
réseaux sociaux ;
ports ouverts ;
technologies utilisées ;
fuites potentielles ;
headers de sécurité ;
certificat SSL.

Exemple :

Audit du domaine : client.fr

Sous-domaines trouvés :
- www.client.fr
- mail.client.fr
- admin.client.fr

Problèmes détectés :
- Header Content-Security-Policy manquant
- Port 21 ouvert
- Version serveur exposée
6. Rapports de sécurité PDF

À la fin d’un scan, l’application génère un rapport propre :

résumé du client ;
score de sécurité ;
failles détectées ;
niveau de criticité ;
recommandations ;
historique des scans ;
actions à faire.
7. Dashboard global

Tu affiches :

nombre de clients ;
chiffre d’affaires ;
factures impayées ;
projets en cours ;
audits réalisés ;
alertes critiques ;
temps passé par projet.
Stack technique
Backend :
- Python
- FastAPI
- SQLAlchemy
- PostgreSQL
- Redis
- Celery
- JWT
- Pytest

Sécurité :
- Hash mots de passe avec Argon2 ou bcrypt
- 2FA optionnelle
- Rate limiting
- Logs d’audit
- Permissions par rôle
- Protection OWASP

Infrastructure :
- Docker
- Docker Compose
- Nginx
- GitHub Actions
- Déploiement VPS
Architecture du projet
inked-sentinel-hub/
│
├── app/
│   ├── main.py
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   └── permissions.py
│   │
│   ├── modules/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── clients/
│   │   ├── projects/
│   │   ├── invoices/
│   │   ├── quotes/
│   │   ├── osint/
│   │   ├── reports/
│   │   ├── documents/
│   │   └── dashboard/
│   │
│   ├── db/
│   │   ├── models.py
│   │   ├── session.py
│   │   └── migrations/
│   │
│   └── tests/
│
├── worker/
│   └── celery_worker.py
│
├── docker-compose.yml
├── Dockerfile
├── README.md
└── .github/workflows/
Fonctionnalités backend importantes
Authentification
Inscription
Connexion
JWT access token
Refresh token
Rôles : admin, freelance, client
Mot de passe oublié
OSINT asynchrone

Quand tu lances un scan, tu ne bloques pas l’API.

User lance scan
↓
FastAPI crée une tâche
↓
Celery exécute le scan
↓
Redis gère la file d’attente
↓
PostgreSQL stocke les résultats
↓
Dashboard affiche le rapport
Historique

Chaque client garde :

ses anciens audits ;
ses anciens devis ;
ses factures ;
ses projets ;
ses documents.
Exemple de modèle de base de données
User
- id
- email
- password_hash
- role

Client
- id
- name
- company_name
- email
- phone
- domain

Project
- id
- client_id
- title
- status
- deadline

Invoice
- id
- client_id
- amount
- status
- pdf_url

OsintScan
- id
- client_id
- domain
- status
- security_score
- created_at

OsintFinding
- id
- scan_id
- title
- severity
- description
- recommendation
Pourquoi ce projet est excellent

Il montre que tu sais faire :

une API professionnelle ;
une base de données complète ;
de l’authentification sécurisée ;
de la génération PDF ;
de l’envoi d’emails ;
des tâches asynchrones ;
du Docker ;
du Redis/Celery ;
de la cybersécurité ;
de l’architecture backend propre.

C’est beaucoup plus fort qu’un simple clone de Trello.

Version MVP à faire en premier

Commence simple :

Authentification JWT
Gestion clients
Gestion projets
Devis PDF
Scan OSINT simple d’un domaine
Rapport PDF
Dashboard basique

Ensuite tu ajoutes :

Factures
Portail client
Emails automatiques
Historique complet
Scan avancé
2FA
Déploiement VPS
