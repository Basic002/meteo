# 🌤️ Météo Direct - Weather App

Une application web moderne, fluide et élégante permettant de consulter la météo en temps réel pour n'importe quelle ville dans le monde avec support complet d'un **Dark Mode**.

Ce projet a été conçu avec une approche **Glassmorphism**, moderne et réactive, mettant en pratique la consommation d'API REST avec JavaScript moderne.

---

## 🌐 Démo en Ligne
Le projet est accessible directement en ligne ici :  
👉 **[https://basic002.github.io/meteo/](https://basic002.github.io/meteo/)**

---

## 🚀 Nouvelles Fonctionnalités & Améliorations

* **🌙 Dark Mode & Light Mode :**
  - Bascule instantanée entre le mode clair et le mode sombre via un bouton dédié.
  - Détection automatique des préférences du système (`prefers-color-scheme`).
  - Persistance du thème choisi dans le `localStorage`.
* **🎨 Design Glassmorphism Moderne :**
  - Arrière-plan avec dégradés dynamiques et orbes lumineuses animées.
  - Cartes en verre dépoli (`backdrop-filter: blur`), typographie soignée (*Plus Jakarta Sans*).
  - Micro-animations sur les icônes météo et boutons.
* **📍 Géolocalisation en 1 clic :**
  - Détection automatique de votre position pour obtenir la météo locale instantanément.
* **🏙️ Raccourcis de villes rapides :**
  - Pilules cliquables pour les grandes villes (Paris, Marseille, Lyon, Montréal, Tokyo, New York).
* **📊 Données météo complètes :**
  - Température actuelle, températures minimales et maximales de la journée.
  - Température ressentie (*feels like*).
  - Condition météo avec icônes haute résolution (@4x).
  - Grille détaillée de métriques : **Humidité (%)**, **Vitesse du vent (km/h)**, **Pression atmosphérique (hPa)** et **Visibilité (km)**.
* **⚡ Expérience utilisateur optimisée :**
  - Indicateur de chargement animé (*spinner*).
  - Gestion gracieuse des erreurs (ville introuvable, absence de connexion).
  - Mémorisation de la dernière ville recherchée.

---

## 🛠️ Stack Technique

* **Interface :** HTML5 sémantique, CSS3 moderne (Variables CSS, Flexbox, CSS Grid, Glassmorphism, Animations `@keyframes`).
* **Logique :** JavaScript moderne (ES6+, Fetch API, Async / Await, Geolocation API, LocalStorage).
* **API :** [OpenWeatherMap API](https://openweathermap.org/).

---

## 📦 Utilisation Locale

Ouvrez simplement le fichier `index.html` dans n'importe quel navigateur web moderne ou clonez le dépôt :
```bash
git clone https://github.com/Basic002/meteo.git
```