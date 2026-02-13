# 🤱 MamaVillage

**Le réseau social géolocalisé qui connecte les jeunes parents d'un même quartier pour briser l'isolement du post-partum et créer un village d'entraide local.**

---

## 🎯 Le Projet

### Le Problème

- **65% des jeunes mamans se sentent seules** après l'accouchement
- 10-20% développent une dépression post-partum
- Perte du réseau social pendant le congé maternité
- Difficulté à demander de l'aide (tabou, culpabilité)
- Le "village pour élever un enfant" n'existe plus

### La Solution

MamaVillage est une application web qui permet de :

- 🗺️ **Trouver des parents près de chez toi** (géolocalisation précise)
- 💬 **Échanger via messagerie** et groupes de discussion
- 🤝 **S'entraider concrètement** (garde d'enfant, prêt de matériel, covoiturage)
- 📅 **Se rencontrer IRL** (événements de quartier, sorties)
- 🆘 **Trouver du soutien** en cas de coup de blues (SOS, cercle de confiance)
- 👨‍⚕️ **Trouver des professionnels** de confiance (annuaire avec charte de bienveillance)
- 📚 **S'informer** via ressources et articles validés

---

## 👥 Personas

Le projet s'adresse à trois profils principaux :

### Emma, 29 ans - Jeune maman isolée
Première grossesse, bébé de 3 semaines, se sent seule dans le 11ème arrondissement. Besoin de rencontrer d'autres mamans proches et de créer un réseau de soutien local.

### Léa, 32 ans - Maman expérimentée et bienveillante
Maman de deux enfants (3 ans et 8 mois), veut aider et créer une communauté locale. Recherche à transmettre son expérience et organiser l'entraide.

### Sarah, 26 ans - Maman solo en situation précaire
Mère célibataire d'un enfant de 5 mois, besoin urgent d'aide matérielle et de soutien sans jugement. Recherche un réseau bienveillant et accessible.

*Détails complets dans [`docs/Personas.md`](docs/Personas.md)*

---

## 🚀 Fonctionnalités Principales

### 1. Authentification & Profils
- Inscription/Connexion (email/mot de passe)
- Profil utilisateur complet (photo, adresse, géolocalisation, date d'accouchement, âge des enfants, centres d'intérêt, disponibilités)
- Paramètres de confidentialité

### 2. Géolocalisation & Découverte
- Carte interactive avec visualisation des parents dans le rayon
- Filtres multiples (distance, âge des enfants, centres d'intérêt, disponibilités)
- Bascule vue carte / vue liste
- Recherche par arrondissement/quartier

### 3. Messagerie & Communication
- Chat privé 1-to-1 en temps réel
- Groupes de discussion par quartier, âge des enfants, thématiques
- Upload de photos dans le chat
- Notifications push instantanées

### 4. Événements Locaux
- Création d'événements (titre, description, date/heure, lieu)
- Liste des événements à proximité avec filtres
- Inscription aux événements
- Commentaires et discussions sur l'événement

### 5. Système d'Entraide
- **Demandes d'aide** : poster une demande (garde, prêt matériel, covoiturage, courses, écoute)
- **Offres d'aide** : proposer son aide proactivement
- **Prêt de matériel** : catalogue du matériel prêtable (puériculture, vêtements, jouets, livres)
- Système de validation et remerciements

### 6. SOS & Cercle de Confiance
- Bouton "J'ai besoin d'aide maintenant" bien visible
- Cercle de confiance (sélection de parents de confiance)
- Ligne d'écoute avec personnes formées
- Notification prioritaire en cas de SOS

### 7. Annuaire de Professionnels
- Liste géolocalisée de professionnels (psychologues périnataux, sages-femmes, consultantes en lactation, doulas, ostéopathes pédiatriques)
- Fiches détaillées (tarifs, spécialités, disponibilités)
- Système d'avis
- Badge "Charte de bienveillance signée"
- Prise de contact direct

### 8. Ressources & Informations
- Bibliothèque d'articles validés (dépression post-partum, allaitement, sommeil, pleurs, charge mentale, retour au travail)
- Forum communautaire (discussions par thématiques, questions/réponses)
- Numéros d'urgence accessibles en 1 clic

### 9. Intelligence Artificielle
- Matching intelligent (algorithme suggérant parents ultra-compatibles)
- Recommandations d'événements personnalisées
- Détection de signaux de détresse (analyse du langage)
- Modération automatique
- Chatbot d'aide

### 10. Sécurité & Modération
- Validation email obligatoire
- Vérification d'identité optionnelle (badge "profil vérifié")
- Signalement utilisateur/contenu
- Blocage utilisateur
- Modération humaine bienveillante

*Liste complète des fonctionnalités dans [`docs/Fonctionnalites.md`](docs/Fonctionnalites.md)*

---

## 🛠️ Stack Technique

### Backend
- **Ruby** 3.3.6
- **Rails** 7.2.2
- **PostgreSQL** + **PostGIS** (géolocalisation)
- **ActionCable** (messagerie en temps réel)
- **Geocoder** (géocodage)

### Frontend
- **HAML** (templating)
- **Tailwind CSS v4** (styling)
- **Hotwire/Turbo/Stimulus** (interactivité)

### Design
- **Figma** (maquettes et design system)
- **Playfair Display** (typographie serif)
- **PolySans Qonto** (typographie sans-serif)
- Palette de couleurs : Sky Reflection, Lime Cream, Deep Mocha, Blush, Crimson Carrot, Tea Green, Tan

---

## 📐 Design System

Le design system complet est disponible dans :

- **Design Tokens** : [`docs/Design_Tokens.md`](docs/Design_Tokens.md) et [`docs/design_tokens.json`](docs/design_tokens.json)
- **Inventaire des Composants** : [`docs/Inventaire_Composants.md`](docs/Inventaire_Composants.md)
- **Wireframes** : disponibles dans Figma
- **Maquettes haute fidélité** : disponibles dans Figma

*Les liens Figma et captures d'écran seront ajoutés prochainement.*

---

## 📚 Documentation Complète

Toute la documentation du projet est dans le dossier `/docs` :

- **Pitch & Fonctionnalités** : [`docs/MamaVillage_Pitch.md`](docs/MamaVillage_Pitch.md)
- **Personas** : [`docs/Personas.md`](docs/Personas.md)
- **User Journey** : [`docs/User_Journey.md`](docs/User_Journey.md)
- **Fonctionnalités** : [`docs/Fonctionnalites.md`](docs/Fonctionnalites.md)
- **Design Tokens** : [`docs/Design_Tokens.md`](docs/Design_Tokens.md) et [`docs/design_tokens.json`](docs/design_tokens.json)
- **Composants** : [`docs/Inventaire_Composants.md`](docs/Inventaire_Composants.md)

---

## 🎯 Objectifs du Projet

MamaVillage vise à :

- **Réduire l'isolement** des jeunes parents en créant des connexions locales authentiques
- **Faciliter l'entraide** concrète entre parents d'un même quartier
- **Orienter vers des professionnels** de confiance et bienveillants
- **Créer un réseau de soutien** pour les moments difficiles (SOS, cercle de confiance)
- **Briser les tabous** autour du post-partum et de la parentalité
- **Construire des communautés** locales bienveillantes et solidaires

---

## 💡 Différenciation

- **vs May** : May = contenu + messagerie sage-femme | MamaVillage = communauté locale + entraide concrète + annuaire de professionnels de santé (gynécologues, sages-femmes, médecins)
- **vs Facebook Groupes** : Géolocalisation précise + système d'entraide structuré + sécurité renforcée + focus santé mentale + annuaire de professionnels de santé (gynécologues, sages-femmes, médecins)
- **vs Meetup** : 100% dédié parentalité + profils détaillés + matching intelligent + dimension entraide quotidienne + annuaire de professionnels de santé (gynécologues, sages-femmes, médecins)

---

*MamaVillage transforme ton quartier en village bienveillant, où chaque parent peut trouver soutien, entraide et amitié à deux pas de chez soi. 💜🏘️*
