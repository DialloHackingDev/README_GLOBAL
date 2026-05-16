<p align="center">
  <img src="assets/readme/logoGuine.png" width="150" alt="NaissanceChain Logo">
</p>

<h1 align="center">🚀 NaissanceChain</h1>

<p align="center">
  <strong>Système National d'Enregistrement des Naissances Numérique & Sécurisé</strong><br>
  <em>Garantir l'identité juridique de chaque enfant guinéen grâce à la technologie Blockchain et IPFS.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Flutter%20%7C%20Node.js%20%7C%20React-blue?style=for-the-badge" alt="Platforms">
  <img src="https://img.shields.io/badge/Security-HMAC%20%7C%20JWT%20%7C%20Blockchain-green?style=for-the-badge" alt="Security">
  <img src="https://img.shields.io/badge/Status-Production%20Ready-success?style=for-the-badge" alt="Status">
</p>

---

## 🌟 Vision du Projet

**NaissanceChain** est une solution technologique souveraine conçue pour moderniser l'état civil en République de Guinée. Elle permet une transition fluide du papier vers le numérique, garantissant l'authenticité, l'immutabilité et l'accessibilité des actes de naissance.

> [!IMPORTANT]
> **Objectif :** Atteindre 100% de couverture d'enregistrement des naissances d'ici 2030, conformément aux objectifs de développement durable.

---

## 📸 Aperçu du Système

| Dashboard Superviseur | Enregistrement Mobile | Vérification Publique |
|:---:|:---:|:---:|
| <img src="assets/readme/media__1778885014151.png" width="250"> | <img src="assets/readme/media__1778883893110.png" width="250"> | <img src="assets/readme/media__1778884531744.png" width="250"> |

---

## 🛠️ Écosystème Technologique

L'architecture est pensée pour la résilience et la scalabilité :

### 📱 Mobile (Flutter & Dart)
*   **Agent Portal** : Inscription multi-étapes avec mode hors-ligne intelligent.
*   **Citizen Portal** : Accès familial sécurisé et téléchargement d'extraits.
*   **Performance** : Animations 60fps avec `flutter_animate`, stockage local SQLite.

### ⚙️ Backend (Node.js & Prisma)
*   **Moteur de Traitement** : BullMQ pour la génération asynchrone de documents.
*   **Sécurité** : JWT (Long-term session), HMAC pour l'intégrité des QR codes.
*   **Base de données** : PostgreSQL pour le relationnel, Redis pour le cache.

### 🌐 Web (React & IPFS)
*   **Verification Portal** : Scan QR code en temps réel et vérification par ID National.
*   **Stockage Décentralisé** : Archivage des documents sur IPFS via Pinata.

---

## 🛡️ Sécurité & Blockchain

Le système repose sur un modèle hybride de confiance :
1.  **Immuabilité** : Chaque acte génère un hash unique stocké sur une blockchain (Simulation/Amoy).
2.  **Authenticité** : QR codes signés cryptographiquement pour prévenir la falsification.
3.  **Traçabilité** : Audit log complet de chaque modification et accès.

```mermaid
graph LR
  A[Agent Mobile] --> B(API Backend)
  B --> C{Validation}
  C -->|Succès| D[PostgreSQL]
  C -->|Succès| E[Blockchain Hash]
  C -->|Succès| F[IPFS Storage]
  B --> G[SMS Notification]
```

---

## ⚙️ Installation Rapide

```bash
# 1. Cloner le projet global
git clone https://github.com/DialloHackingDev/miabeHackatton.git
cd miabeHackatton

# 2. Configurer le Backend
cd backend
npm install
cp .env.example .env
npx prisma migrate dev
npm run dev

# 3. Lancer l'application Mobile
cd ../mobile
flutter pub get
flutter run
```

---

## 📋 Roadmap 2026

- [x] **Phase 1** : MVP Enregistrement & Validation
- [x] **Phase 2** : Génération PDF & QR Code HMAC
- [x] **Phase 3** : Portail Citoyen & Notifications SMS
- [ ] **Phase 4** : Intégration Blockchain Mainnet (Polygon/Ethereum)
- [ ] **Phase 5** : Intelligence Artificielle pour la détection de doublons (Biométrie)

---

## 🤝 Contribution & Support

Nous croyons en l'innovation collaborative. 
*   **Issues** : Rapportez les bugs ou proposez des features via l'onglet Issues.
*   **Pull Requests** : Les contributions sont les bienvenues après revue de code.

---

<p align="center">
  Made with ❤️ for 🇬🇳 by <strong>Ousmane Diallo</strong><br>
  <em>Sécuriser l'identité, protéger l'avenir.</em>
</p>

<p align="center">
  <a href="https://github.com/DialloHackingDev"><img src="https://img.shields.io/badge/GitHub-DialloHackingDev-black?style=flat-square&logo=github" alt="GitHub"></a>
</p>
