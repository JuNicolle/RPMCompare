# RPMCompare : ordre de lancement des tickets

État au 18/12/2026, d'après le projet Jira `RPM` et la branche `main` (après la PR #3).

## Pré-requis

### Priorité
- **RPM-46** : traiter sans attendre la partie « secrets », y compris le renouvellement des clés auprès des fournisseurs. Ne pas attendre RPM-45.

### Décision à prendre avant de coder
- **« Démarrer un duel » depuis l'accueil (RPM-56 et RPM-55)** : le duel actuel part d'une fiche et renvoie à l'accueil sans premier véhicule. Aucun ticket ne décrit le parcours « choisir 1, puis 2 ».
  - Option recommandée : faire choisir les deux véhicules à la suite (RPM-56 à réestimer).
  - Autre option : retirer le bouton et ne garder que le duel lancé depuis une fiche.

### Tickets décalés par rapport à `main`

| Ticket | Constat | Proposition |
| --- | --- | --- |
| RPM-20 | Bouton déjà actif | Clore |
| RPM-26 | Les jauges ont disparu avec la refonte du front | Les remettre (dans RPM-60) ou abandonner |
| RPM-27 à 30 | Le duel couvre une bonne partie de 28 et 29, sans l'API prévue en 27 | Recadrer avant de lancer |
| RPM-5, RPM-50 | Ancienne charte rouge | Mettre à jour |
| RPM-47 | Dépend de RPM-18, qui n'existe pas | Retirer ou recréer |

Certaines dépendances ne sont écrites que dans le texte, sans lien Jira (ex. RPM-36 après RPM-35).

### Environnement
- PostgreSQL et clés d'API pour le backend.
- Docker pour RPM-41 et RPM-45.
- Un téléphone Android pour RPM-17 et RPM-58.
- Accès à la maquette Figma pour RPM-53 à 61.

## Ordre conseillé et parallélisme

Les colonnes avancent en parallèle. Dans une case, `+` veut dire parallélisable et `→` à la suite.

| Vague | Front | Backend | Outillage et infra |
| --- | --- | --- | --- |
| 0 | finir RPM-16 | finir RPM-12, puis RPM-39 | RPM-43 → RPM-42 (installation) |
| 1 | RPM-53, **seul** | RPM-40 → RPM-14 ; RPM-48 + 49 | RPM-44, RPM-45 |
| 2 | RPM-54 + 55 | RPM-13 → 32 ; RPM-41 | RPM-46 (reste) |
| 3 | RPM-57 + 60 + 61 + 56 | RPM-35 | |
| 4 | RPM-58 + 59 | RPM-31 → 33 → 34 | |
| 5 | RPM-25 → 17 ; RPM-22 → 21 ; RPM-24 | comparateur recadré | |
| 6 | RPM-36 → 37 + 38 | API de 37 et 38 | |
| 7 | RPM-51 + 52 → 50 | | RPM-47 |

Déjà livrés : RPM-10, 11, 15, 19, 23.

## À ne pas mener en même temps

| Zone partagée | Tickets concernés |
| --- | --- |
| Tous les CSS | RPM-53 avec tout autre travail visuel |
| `ScanView.jsx` | RPM-16, 57, 58, 17 |
| `FicheView.jsx` | RPM-60, 25, 24, 37 |
| `VehicleService` et contrôleur | RPM-12, 40, 14, 13, 32 |
| Numéros de migration Flyway | RPM-35, 37, 38, 24 |

## Pourquoi cet ordre
- **Lint et tests d'abord** : un reformatage en pleine refonte créerait des conflits partout.
- **Tests des écrans avec la refonte** : ceux écrits avant seraient à refaire.
- **Accessibilité à la fin** : inutile d'auditer des écrans qui vont changer.

## Coordination
- RPM-16 (en cours) et RPM-32 sont assignés à Livio.
- RPM-16 doit être fusionné avant RPM-57, et doit aussi gérer le mode duel, absent de son texte.
