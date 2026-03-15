# 🚗 CarBot — Assistant Automobile IA

> Chatbot intelligent spécialisé en mécanique automobile pour la wilaya de **Oum El Bouaghi**, Algérie.
> Propulsé par **Claude AI (Anthropic)** + **FastAPI** + **SQLite**.

---

## 👥 Auteurs

| Nom | Rôle |
|-----|------|
| **Benaboud Roqia** | Développeuse principale — Backend, IA, Base de données |
| **Abdrhmane Aref** | Développeur — Frontend, UI/UX, Intégration |
| **ABBA** | Assistant IA — Architecture, Logique métier, Outils |

---

## ⚠️ Clé API Claude requise

> **Ce projet nécessite une clé API Anthropic (Claude) pour fonctionner.**

1. Crée un compte sur [console.anthropic.com](https://console.anthropic.com)
2. Va dans **API Keys** → **Create Key**
3. Copie ta clé (commence par `sk-ant-...`)
4. Colle-la dans `backend/.env` :

```env
ANTHROPIC_API_KEY=sk-ant-api03-VOTRE_CLE_ICI
```

> Sans cette clé, Abdou ne pourra pas répondre.

---

## ✨ Fonctionnalités

- � **Abdou (Abba)** — Mécanicien IA qui comprend le français, le darija algérien et l'arabe
- � **Diagnostic de panne** — Analyse les symptômes et propose des solutions
- 🏪 **Garages & Mécaniciens** — Trouve les ateliers à Aïn Mlila, Oum El Bouaghi, Aïn Beïda, Aïn Fakroun
- 💰 **Prix & Stock** — Vérifie la disponibilité et les prix des pièces en DZD
- 📄 **Facture PDF** — Facture professionnelle avec signature électronique et TVA
- 🎙️ **Reconnaissance vocale** — Parle directement à Abdou
- 🔊 **Synthèse vocale** — Abdou lit ses réponses à voix haute
- 📷 **Analyse d'image** — Envoie une photo de ta panne, Abdou l'analyse
- 🌙 **Mode nuit** — Interface sombre confortable
- 🧠 **Intelligence émotionnelle** — Comprend les salutations, remerciements, émotions

---

## �️ Zone couverte

**Wilaya de Oum El Bouaghi (04)**
- Aïn Mlila · Oum El Bouaghi · Aïn Beïda · Aïn Fakroun

**Base de données:** 53 pièces · 15 véhicules · 13 fournisseurs · 23 garages

---

## 🚀 Installation

### 1. Cloner le projet
```bash
git clone https://github.com/benaboud-roqia/carBot.git
cd carBot/backend
```

### 2. Installer les dépendances
```bash
pip install -r requirements.txt
```

### 3. Configurer la clé API
```bash
cp .env.example .env
```
Puis édite `.env` et remplace `VOTRE_CLE_ICI` par ta vraie clé Anthropic.

### 4. Initialiser la base de données
```bash
python seed_data.py
```

### 5. Lancer le serveur
```bash
python -m uvicorn main:app --host 0.0.0.0 --port 8000
```

### 6. Ouvrir dans le navigateur
```
http://localhost:8000
```

---

## 📁 Structure

```
carBot/
├── backend/
│   ├── main.py          # API FastAPI
│   ├── agent.py         # Logique IA — Abdou
│   ├── models.py        # Modèles base de données
│   ├── seed_data.py     # Données initiales
│   ├── index.html       # Interface web
│   ├── .env.example     # Template configuration
│   └── requirements.txt
├── AutoChatbot/         # App mobile React Native
└── README.md
```

---

## � Exemples

```
"salam"                          → Abdou répond en darija
"garage a ain beida"             → Liste les garages d'Aïn Beïda
"ma Logan fait un bruit en freinant" → Diagnostic + conseils
"prix plaquettes Symbol"         → Prix en DZD + stock
"prochaine vidange à 87000 km"   → Calcul automatique
```

---

## 🛠️ Stack

| Composant | Technologie |
|-----------|-------------|
| Backend | Python 3.11+ / FastAPI |
| IA | Anthropic Claude (Haiku) |
| Base de données | SQLite + SQLAlchemy |
| Frontend | HTML5 / CSS3 / JS vanilla |
| Mobile | React Native (Expo) |

---

## 📄 Licence

Projet académique — Wilaya de Oum El Bouaghi, Algérie.
© 2025 Benaboud Roqia, Abdrhmane Aref, ABBA

---

*"Abdou est là pour toi, que tu sois à Aïn Mlila, Oum El Bouaghi, Aïn Beïda ou Aïn Fakroun."* 🔧
