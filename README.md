# chat-p2p-FREEymer
p2p with google doc
# 📡 Chat P2P FREEymer

> Un chat peer-to-peer innovant utilisant Google Docs comme infrastructure de messagerie

[![Status](https://img.shields.io/badge/Status-En%20développement-yellow)](https://github.com/ymeremy/chat-p2p-freeymer)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Made with](https://img.shields.io/badge/Made%20with-❤️%20&%20JavaScript-red)](https://github.com/ymeremy/chat-p2p-freeymer)

## 🎯 Concept

FREEymer révolutionne la messagerie en utilisant Google Docs comme backend. Pas de serveur à maintenir, pas de base de données complexe - juste du JavaScript pur et l'API Google Docs !

### ✨ Pourquoi c'est génial ?

- 🆓 **100% Gratuit** - Utilise l'infrastructure Google
- 🔧 **Zéro maintenance** - Pas de serveur à gérer
- 🌍 **Accessible partout** - Juste un lien à partager
- 💾 **Backup automatique** - Google s'en charge
- 🚀 **Déploiement instant** - Un simple fichier HTML

## 🚀 Démo en direct

🔗 **[Essayer maintenant](https://ymeremy.github.io/chat-p2p-freeymer)**

*(Bientôt disponible - en cours de finalisation)*

## 🔧 Comment ça marche

1. **Créez un Google Doc** et partagez-le
2. **Copiez l'ID** du document depuis l'URL
3. **Partagez l'ID** avec vos amis
4. **Chattez en temps réel** via le document !

```
URL Google Docs: 
https://docs.google.com/document/d/1ABC123XYZ/edit

ID à partager: 1ABC123XYZ
```

## 📱 Fonctionnalités

### ✅ Disponibles
- [x] Chat en temps réel via Google Docs
- [x] Interface moderne et responsive
- [x] Connexion/déconnexion simple
- [x] Messages système automatiques
- [x] Mode simulation pour tests

### 🔄 En développement
- [ ] Chiffrement des messages
- [ ] Partage de fichiers
- [ ] Emojis et réactions
- [ ] Notifications push
- [ ] Salles multiples

### 💡 Idées futures
- [ ] Version mobile (React Native)
- [ ] Extensions de navigateur
- [ ] Intégration Slack/Discord
- [ ] Mode sombre/clair

## 🛠️ Installation locale

```bash
# Cloner le repo
git clone https://github.com/ymeremy/chat-p2p-freeymer.git
cd chat-p2p-freeymer

# Lancer un serveur local
python3 -m http.server 8000

# Ouvrir dans le navigateur
open http://localhost:8000
```

## ⚙️ Configuration Google API

1. **Google Cloud Console** → Nouveau projet
2. **Activer** Google Docs API
3. **Créer** identifiants OAuth 2.0
4. **Configurer** dans le code :

```javascript
const GOOGLE_CONFIG = {
    CLIENT_ID: 'votre-client-id.apps.googleusercontent.com',
    API_KEY: 'votre-api-key'
};
```

## 🎮 Guide d'utilisation

### Pour les utilisateurs
1. Rendez-vous sur le [site du chat](https://ymeremy.github.io/chat-p2p-freeymer)
2. Entrez l'ID du document partagé
3. Choisissez votre nom d'utilisateur
4. Commencez à chatter !

### Pour les développeurs
```javascript
// Commandes spéciales disponibles
/encrypt [message]  // Chiffrer un message
/file [nom]         // Partager un fichier  
/remind [texte]     // Créer un rappel
/help              // Afficher l'aide
```

## 🏗️ Architecture

```
📱 Frontend (HTML/CSS/JS)
    ↓
🔐 Google OAuth 2.0
    ↓
📄 Google Docs API
    ↓
☁️ Infrastructure Google
```

## 🤝 Contribution

Les contributions sont les bienvenues ! 

1. **Fork** le projet
2. **Créez** une branche (`git checkout -b feature/AmazingFeature`)
3. **Committez** (`git commit -m 'Add AmazingFeature'`)
4. **Push** (`git push origin feature/AmazingFeature`)
5. **Ouvrez** une Pull Request

## 📝 Changelog

### v0.1.0 (En cours)
- ✅ Interface de base
- ✅ Intégration Google Docs API
- ✅ Chat fonctionnel en simulation
- 🔄 Configuration OAuth en cours

## 🐛 Problèmes connus

- OAuth fonctionne uniquement sur serveur HTTP (pas `file://`)
- Polling toutes les 3 secondes (pas de temps réel absolu)
- Limite de 100 requêtes/minute par utilisateur

## 📧 Contact

**Rémy** - [@ymeremy](https://github.com/ymeremy) - cappatti.remy@gmail.com

**Lien du projet :** [https://github.com/ymeremy/chat-p2p-freeymer](https://github.com/ymeremy/chat-p2p-freeymer)

## 📄 License

Distribué sous licence MIT. Voir `LICENSE` pour plus d'informations.

---

<div align="center">

**Fait avec ❤️ par un développeur qui voulait juste chatter avec ses amis sans serveur !**

⭐ **N'oubliez pas de mettre une étoile si le projet vous plaît !**

</div>
