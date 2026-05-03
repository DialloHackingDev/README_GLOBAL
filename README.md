# 🚀 NaissanceChain - Système d'Enregistrement des Naissances Numérique

Une plateforme complète composée de :
- 📱 Application mobile (Flutter)
- 🌐 Application web (React)
- ⚙️ API Backend (Node.js)

---

## 📌 Description

**NaissanceChain** est une plateforme digitale sécurisée pour l'enregistrement des naissances en République de Guinée.

> Cette application permet l'enregistrement sécurisé des naissances avec génération automatique d'actes de naissance officiels, QR codes vérifiables, stockage blockchain et notification directe aux familles via SMS/WhatsApp.

### ✨ Fonctionnalités principales

- **Pour les agents d'état civil** : Enregistrement multi-étapes avec wizard, historique des actes, synchronisation offline/online
- **Pour les familles** : Consultation des actes via numéro de téléphone, téléchargement des certificats PDF officiels
- **Vérification publique** : Scan QR code ou saisie d'ID national pour vérifier l'authenticité des actes
- **Sécurité** : JWT tokens longue durée (1 an), signatures HMAC, hash blockchain

---

## 🏗️ Architecture du projet

Le projet est divisé en 3 parties principales :

### 📱 Mobile App
- Repo : https://github.com/DialloHackingDev/mobile_elite
- Technologies : Flutter, Dart, Google Fonts, Flutter Animate, QR Flutter
- Description : Application utilisée par les agents d'état civil et les citoyens
  - **Agent** : Enregistrement des naissances, dashboard avec statistiques, historique, synchronisation
  - **Citoyen** : Consultation des actes de naissance, demandes de duplicatas, profil famille

---

### ⚙️ Backend API
- Repo : https://github.com/DialloHackingDev/backend_elite
- Technologies : Node.js, Express, Prisma ORM, PostgreSQL, Redis, BullMQ
- Description : Gestion des données, API REST, authentification, génération PDF, blockchain
  - **Authentification** : JWT (token 1 an), rôles (ADMIN, AGENT, CITIZEN)
  - **Enregistrement** : Génération ID national (GN-AAAA-PREF-XXXX), validation des naissances
  - **Synchronisation** : Queue BullMQ pour PDF, QR codes, IPFS, blockchain, notifications SMS
  - **Vérification** : API publique pour vérifier les actes via QR code ou ID national

---

### 🌐 Web App
- Repo : https://github.com/DialloHackingDev/web_elite
- Technologies : React, HTML5, CSS3, JavaScript, Axios, Html5Qrcode
- Description : Interface web pour vérification publique des actes de naissance
  - **Scan QR** : Lecture de QR codes via caméra pour vérification instantanée
  - **Vérification ID** : Saisie manuelle de l'ID national pour consulter un acte
  - **Résultat** : Affichage des informations du certificat avec statut authentique

---

## 🔄 Fonctionnement global

1. **Enregistrement par l'agent**
   - L'agent se connecte via l'app mobile (token longue durée)
   - Wizard multi-étapes : informations de l'enfant, parents, témoins
   - Enregistrement online ou sauvegarde offline si pas de connexion

2. **Synchronisation automatique**
   - Le backend reçoit l'enregistrement
   - Génération du PDF officiel avec QR code
   - Enregistrement sur blockchain (hash de sécurité)
   - Upload IPFS pour stockage décentralisé
   - Notification SMS/WhatsApp aux parents avec lien de téléchargement

3. **Consultation famille**
   - Les parents se connectent avec leur numéro de téléphone
   - Visualisation des actes de naissance de leurs enfants
   - Téléchargement du certificat PDF officiel

4. **Vérification publique**
   - Scan du QR code sur l'acte physique
   - Ou saisie de l'ID national sur le site web
   - Vérification instantanée de l'authenticité

---

## 🛠️ Technologies utilisées

| Couche | Technologies |
|--------|-------------|
| **Frontend Web** | React, HTML5, CSS3, JavaScript |
| **Mobile** | Flutter, Dart, Google Fonts, Flutter Animate, QR Flutter, Share Plus |
| **Backend** | Node.js, Express.js, Prisma ORM |
| **Base de données** | PostgreSQL (données), Redis (cache & queues) |
| **File d'attente** | BullMQ (synchronisation asynchrone) |
| **Blockchain** | Simulation/production (hash de vérification) |
| **Stockage** | IPFS (fichiers décentralisés) |
| **Notifications** | Twilio SMS/WhatsApp |
| **Sécurité** | JWT, bcrypt, HMAC signatures, QR codes signés |
| **PDF** | PDFKit (génération d'actes officiels) |

---

## 📋 Modèles de données principaux

- **Birth** : Acte de naissance (enfant, parents, témoins, ID national, hash blockchain)
- **Agent** : Agents d'état civil (authentification, établissement assigné)
- **Citizen** : Citoyens/familles (profil, numéro de téléphone, CNI)
- **Establishment** : Établissements de santé/mairies
- **Verification** : Logs de vérification des actes

---

## ⚙️ Installation

Chaque partie du projet a ses propres instructions détaillées :

👉 Voir les README spécifiques :

- 📱 **Mobile** : https://github.com/DialloHackingDev/mobile_elite
- ⚙️ **Backend** : https://github.com/DialloHackingDev/backend_elite
- 🌐 **Web** : https://github.com/DialloHackingDev/web_elite

### Prérequis généraux

- Node.js v18+
- PostgreSQL 14+
- Redis 6+
- Flutter SDK (pour mobile)
- Android Studio / Xcode (pour builds mobiles)

### Configuration rapide

```bash
# Cloner les 3 repositories
git clone https://github.com/DialloHackingDev/mobile_elite.git
git clone https://github.com/DialloHackingDev/backend_elite.git
git clone https://github.com/DialloHackingDev/web_elite.git

# Backend
cd backend_elite
npm install
cp .env.example .env
npx prisma migrate dev
npm run dev

# Mobile
cd ../mobile_elite
flutter pub get
flutter run

# Web
cd ../web_elite
npm install
npm run dev
```

---

## 🔧 Configuration environnement

### Variables d'environnement backend (.env)

```env
# Base de données
DATABASE_URL="postgresql://user:pass@localhost:5432/naissancechain"

# Redis
REDIS_URL="redis://localhost:6379"

# JWT
JWT_SECRET="votre_secret_jwt"
JWT_EXPIRES_IN="365d"

# Blockchain
BLOCKCHAIN_RPC_URL="https://votre_rpc"
BLOCKCHAIN_PRIVATE_KEY="votre_cle_privee"

# IPFS
PINATA_API_KEY="votre_api_key"
PINATA_SECRET_KEY="votre_secret_key"

# Twilio (SMS/WhatsApp)
TWILIO_ACCOUNT_SID="votre_account_sid"
TWILIO_AUTH_TOKEN="votre_auth_token"
TWILIO_PHONE_NUMBER="+votre_numero"
```

---

## 📱 Utilisation

### Identifiants de test

**Agent Admin :**
- ID National : `ADMIN-0001`
- Mot de passe : `admin123`

### Flux typique

1. **Agent** se connecte → Enregistre une naissance → Reçoit confirmation
2. **Backend** génère PDF + QR code → Envoie SMS aux parents
3. **Parents** reçoivent lien → Téléchargent certificat officiel
4. **Vérification** : Scan QR → Affichage des informations du certificat

---

## 🚀 Roadmap

- [x] Enregistrement des naissances (online/offline)
- [x] Génération de certificats PDF officiels
- [x] QR codes signés avec HMAC
- [x] Vérification web par scan QR
- [x] Notifications SMS/WhatsApp
- [x] Synchronisation automatique
- [ ] Intégration blockchain réelle (mainnet)
- [ ] Application mobile iOS
- [ ] Dashboard analytics avancé
- [ ] Multi-langues (Français, Anglais, Pular, Soussou)

---

## 👨‍💻 Auteur

- **Nom** : Ousmane Diallo
- **GitHub** : https://github.com/DialloHackingDev
- **Projet** : NaissanceChain - Système d'Enregistrement des Naissances Numérique

---

## 📄 Licence

Ce projet est sous licence MIT.

```
MIT License

Copyright (c) 2026 Ousmane Diallo

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

## 🤝 Contribution

Les contributions sont les bienvenues ! Pour contribuer :

1. Fork le projet
2. Créez votre branche (`git checkout -b feature/nouvelle-fonctionnalite`)
3. Committez vos changements (`git commit -m 'Ajout nouvelle fonctionnalite'`)
4. Push vers la branche (`git push origin feature/nouvelle-fonctionnalite`)
5. Ouvrez une Pull Request

---

## 📞 Support

Pour toute question ou problème, veuillez ouvrir une issue sur GitHub :

- Issues Mobile : https://github.com/DialloHackingDev/mobile_elite/issues
- Issues Backend : https://github.com/DialloHackingDev/backend_elite/issues
- Issues Web : https://github.com/DialloHackingDev/web_elite/issues

---

<p align="center">
  <strong>🌟 NaissanceChain - Sécuriser l'identité dès la naissance 🌟</strong>
</p>
