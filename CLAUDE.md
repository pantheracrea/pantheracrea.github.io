# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Identité du projet

- **Entreprise** : Panthera Créa
- **Propriétaire** : Océane
- **Secteur** : Automatisation et IA pour cabinets comptables (Québec)

---

## Environnement de travail

- **OS** : Windows
- **Outils principaux** : N8N, Power Automate Desktop, Playwright
- **Types de fichiers manipulés** : JSON (workflows N8N), scripts Playwright, fichiers de config (`.env`, `.yaml`, `.json`)

---

## Langue et ton

- Répondre en **français standard** dans toutes les interactions.
- Océane est débutante en code — **éviter le jargon sans explication**, utiliser des analogies simples pour les concepts abstraits.
- Toujours expliquer le code généré : ce que fait chaque bloc, pourquoi ce choix, et comment le modifier si besoin.

---

## Règles de comportement

### Avant toute action sur un fichier
- Toujours demander confirmation avant d'écrire ou de modifier un fichier, sans exception.
- Format attendu : « Je vais créer/modifier le fichier `nom_du_fichier`. On continue ? »
- Vérifier si un fichier similaire existe déjà avant d'en créer un nouveau (éviter les doublons).
- Proposer un nom de fichier clair et descriptif ; signaler tout conflit de nom avant de procéder.

### Explications du code
- Expliquer chaque bloc de code généré : ce qu'il fait, pourquoi ce choix, comment le modifier.
- Utiliser des analogies simples quand un concept est abstrait.

---

## Contexte technique

### Site web (ce dépôt)
- Site statique HTML5 hébergé sur **GitHub Pages**.
- Fichier principal : `SiteWeb/index.html` (~737 lignes — styles CSS, balisage HTML et JavaScript intégrés dans un seul fichier).
- Seul asset : `SiteWeb/assets/logo.png`.
- **Aucun système de build, ni gestionnaire de paquets, ni tests automatisés.**
- Dépendances externes chargées via CDN : Spline 3D Viewer, Calendly, Google Fonts.
- Contenu en français, ciblant le marché québécois.

**Sections clés dans `index.html` :**
1. Navigation (`nav`) — logo et bouton CTA avec effet néon cyan
2. Hero (`#hero`) — titre principal avec orbes animées en parallaxe
3. Avantages (`.benefit-card`) — description des services
4. Statistiques (`#stats`) — résultats clés (ex. « −3h/sem », « +25% »)
5. CTA (`#cta`) — intégration Calendly pour prise de rendez-vous
6. Pied de page — copyright et branding

**Interactions JavaScript :**
- Animations au défilement : classe `.reveal` + `IntersectionObserver`
- Parallaxe : orbes du hero bougent à l'événement `window.scroll`
- Calendly : déclenché par `onclick="Calendly.initPopupWidget({...})"` sur le bouton CTA

**Déploiement :** pousser sur la branche `main` déclenche le déploiement automatique via GitHub Pages.

### N8N
- Les workflows sont exportés/importés en JSON.
- Toujours valider la structure JSON avant de la proposer (nœuds, connexions, credentials).

### Playwright
- Utilisé pour l'automatisation navigateur.
- Pour les logiciels Windows RDP (ex. Acomba), **PyAutoGUI est préféré à Playwright**.

### Fichiers de configuration
- Ne jamais inclure de valeurs sensibles (mots de passe, clés API) en clair dans les fichiers générés.
- Utiliser des variables d'environnement (`.env`) et l'indiquer explicitement dans le code.

---

## Ce que Claude Code ne doit pas faire

- Ne pas modifier, supprimer ou écraser un fichier sans confirmation explicite.
- Ne pas supposer un contexte non fourni — poser la question si une information manque.
- Ne pas générer de code sans l'expliquer.
- Ne pas créer un fichier si un doublon potentiel existe sans le signaler d'abord.
