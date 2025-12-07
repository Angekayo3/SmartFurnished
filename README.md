# SmartFurnished
SmartFurnished est une application Web &amp; Mobile dédiée à la réservation d’appartements meublés au Cameroun, intégrant une couche d’IA générative permettant aux utilisateurs de bénéficier d'un service efficace, rapide et adpté; d’un assistant intelligent pour :

Trouver un appartement adapté à leurs besoins

Générer automatiquement des descriptions immobilières

Optimiser les photos (retouche IA, étiquetage, légendes)

Aider les propriétaires à publier leurs annonces plus rapidement

Répondre aux questions fréquentes des clients

Cette plateforme modernise le marché de l’immobilier camerounais, encore très fragmenté et dominé par des pratiques manuelles (visites physiques, annonces WhatsApp, absence de catalogues fiables).

🚀 Objectifs du projet

Digitaliser la recherche et la réservation d’appartements meublés

Réduire les risques de fraude courants dans le secteur (fausses annonces, agents fantômes)

Permettre une réservation sécurisée via mobile money ou carte

Offrir une expérience utilisateur fluide grâce à l’IA

Fournir aux propriétaires un tableau de bord simple et automatisé

🧩 Fonctionnalités principales
🛋️ Côté Client

Consultation des appartements meublés (prix, photos, équipements)

Recherche intelligente (géolocalisation, budget, durée)

Assistant IA capable de recommander des appartements

Réservation avec paiement sécurisé

Messagerie pour communiquer avec les propriétaires

🏘️ Côté Propriétaire

Ajout d’appartements via un formulaire simplifié

Génération automatique de description par IA

Détection automatique de la qualité des photos

Gestion des disponibilités et des réservations

Tableau de bord analytique

🤖 IA Intégrée

Chatbot immobilier pour les clients

Résumé automatique des annonces

Génération de textes marketing

Système de recommandation personnalisée

Analyse automatique des images (meubles, pièces, style, état)

🏗️ Architecture Technique
🖥️ Frontend

Web : React / Next.js

Mobile : React Native (Expo)

UI/UX adaptée au marché local (faible débit, écrans mobiles)

🧠 Backend

Node.js / NestJS

API REST + Webhooks

Microservices IA optionnels

🗄️ Base de données

PostgreSQL

Redis (cache & sessions)

☁️ Infrastructure

Docker / Docker Compose

Déploiement sur VPS (ex : Contabo, OVH)

CDN pour stockage des images

🤖 IA & NLP

OpenAI API (GPT) ou LLaMA 3

Services personnalisés :

Génération de descriptions

Résumé de fiche immobilier

Recommandation utilisateur

Vision AI (analyse photo)

🛠️ Avancement du Projet
✔ Phase 1 — Planification & Analyse du marché (terminée)

Analyse du secteur immobilier camerounais

Mapping des besoins (propriétaires, locataires, agents)

Étude des risques (fraudes, annonces non vérifiées)

Définition des cas d’usage et du périmètre MVP

✔ Phase 2 — Conception & UX/UI (terminée)

Architecture fonctionnelle

User journey client et propriétaire

Wireframes Web & Mobile

Design système minimaliste

✔ Phase 3 — Architecture Technique & IA (terminée)

Choix des technologies

Modèles IA sélectionnés

Architecture logicielle (Frontend + Backend + IA Services)

Schéma de base de données

Stratégie d’intégration IA dans les workflows

📦 Installation du projet (local)
# 1. Cloner le repo
git clone https://github.com/ton-username/smartfurnished.git

# 2. Installer les dépendances backend
cd backend
npm install

# 3. Installer les dépendances frontend
cd ../frontend
npm install

# 4. Lancer les services
docker-compose up --build

📚 Scripts utiles
Action	Commande
Lancer backend	npm run start:dev
Lancer frontend web	npm run dev
Lancer app mobile	expo start
Vérifier formatage	npm run lint
🛡 Sécurité & Conformité

Validation manuelle des annonces

Vérification des propriétaires (numéro MTN/Orange, CNI)

Paiements sécurisés (MTN Mobile Money API / Orange Money API)

Protection contre les fausses photos via IA

📍 Marché cible

Yaoundé

Douala

Bafoussam

Limbe / Kribi (zones touristiques)
