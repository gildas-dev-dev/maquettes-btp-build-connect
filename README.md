# Maquettes BTP BuildConnect — V2

Maquettes haute-fidélité **perfectionnées**, fidèles à l'identité **bleue** de la maquette d'origine,
couvrant les versions **web** (responsive, Angular) et **mobile** (Flutter iOS/Android).

## Comment ouvrir

Double-cliquez sur **`index.html`** (ouvre un menu Web / Mobile), ou directement :

| Fichier | Contenu |
|---------|---------|
| `index.html` | Page d'accueil de sélection web / mobile |
| `web.html` | Prototype **web navigable** — 9 écrans, barre de navigation en haut pour passer de l'un à l'autre |
| `mobile.html` | Vitrine **mobile** — 8 écrans présentés dans des cadres téléphone |
| `design-system.css` | Système de design partagé (couleurs, typographie, composants) |

> Astuce : dans `web.html`, utilisez la barre sombre sous le menu pour basculer entre les écrans.
> Les cartes pro, catégories et boutons sont cliquables et naviguent entre les écrans.

## Charte (identité bleue, fidèle au JPEG)

- **Primaire** `#2563EB` · **Foncé** `#0F172A / #1E293B` · Neutres gris/blanc
- Typographie : **Outfit** (titres) + **Inter** (texte)
- Composants : boutons pill, badges (Vérifié / Disponibilité), cartes pro, étoiles, chips de filtres

## Couverture des fonctionnalités du CDC

### Web (`web.html`)
| Écran | Fonctionnalités CDC / Specs |
|-------|------------------------------|
| Accueil | Recherche par spécialité + ville (F5), catégories, pros en vedette, « comment ça marche » |
| Recherche & Carte | F5 recherche avancée (filtres spécialité/dispo/note/distance), **F6 géolocalisation (carte + pins)**, tri RG06 |
| Profil pro | F2 profil public, portfolio, **F9 recommandations entre pairs**, **F10 avis vérifiés + réponse**, F4 disponibilité, F11 projets validés, favoris (F7), signalement (F15) |
| Devenir pro (KYC) | F1 inscription + **vérification KYC (RG05)**, **F3 multi-spécialités**, upload documents |
| Abonnements | F12 / Modèle économique §3 — formules Mensuel / Trimestriel / Annuel, Orange Money & MTN |
| Tableau de bord | F13 — stats (vues, contacts), demandes récentes, suivi abonnement + rappels J-7/J-1 |
| Messagerie | F8 — messagerie asynchrone, demande de devis, pièces jointes, traçabilité de la mise en relation |
| Blog | F18 — actualités & conseils |
| Admin | F14 back-office — **validation profils (RG05)**, **modération avis signalés (RG03/F15)**, stats globales |

### Mobile (`mobile.html`)
Onboarding · Accueil · Recherche (F5) · Profil pro (F2) · Messagerie (F8) · Conversation + devis ·
Tableau de bord (F13) · Abonnement Mobile Money (F12).

## Notes

- Les **photos** sont chargées depuis `picsum.photos` (placeholders) ; un dégradé bleu s'affiche
  en repli si vous êtes hors ligne. Les **avatars** utilisent les initiales.
- Maquettes statiques destinées à la **validation Phase 1** du CDC. Aucune dépendance à installer.
- Prochaine étape suggérée : intégration dans le projet Angular `btp-build-connect-frontend`
  (la charte couleur `styles.css` pourra être alignée sur cette identité bleue).
