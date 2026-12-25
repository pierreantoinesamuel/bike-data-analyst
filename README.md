# 🚲 Bike data analyst – Capital Bikeshare, septembre 2025

Tableau de bord **Power BI** (format **PBIP**, versionnable sous Git) qui analyse les **625 035 trajets** du service de vélos en libre-service **Capital Bikeshare** (Washington D.C.) entre le 31 août et le 30 septembre 2025.

L'objectif est triple :
1. **Comprendre l'activité globale** du réseau ;
2. **Fournir des indicateurs pour décider** (rééquilibrage des stations, heures de pointe, offre d'abonnement) ;
3. **Explorer visuellement** les comportements des usagers.

---

## 📊 Chiffres clés

| Indicateur | Valeur |
|---|---|
| Trajets réussis (≥ 1 min) | **613 062** |
| Trajets par jour (moyenne) | **19 776** |
| Durée moyenne / médiane | **13,5 min / 9,5 min** |
| Part d'abonnés | **70,2 %** |
| Part de vélos électriques | **64,1 %** |
| Part des trajets le week-end | **27 %** |
| Heure de pointe | **17h – 18h** |
| Station la plus active | **Columbus Circle / Union Station** |
| Taux d'échec (trajets < 1 min) | **1,9 %** |
| Trajets sans station de départ | **12,9 %** |

## 💡 Enseignements pour la décision

- **Le pic du soir (17h–18h)** concentre la demande : c'est le créneau où la disponibilité des vélos est critique.
- **Déséquilibre géographique** : les stations des quartiers nord (11th & Kenyon, Park Rd…) **se vident**, tandis que les stations du front de mer de Georgetown (Wisconsin Ave & K St, Georgetown Harbor…) **saturent** → besoin de rééquilibrage régulier.
- **Les occasionnels roulent plus longtemps** (18,0 min contre 11,6 min pour les abonnés) : ce sont des cibles naturelles pour une offre d'abonnement.
- **L'électrique domine** (près de 2 trajets sur 3) : la capacité de recharge et la flotte électrique sont des leviers prioritaires.
- **13 % des trajets n'ont pas de station de départ** (vélos électriques garés hors station), ce qui limite les analyses par station.

---

## 🗂️ Pages du rapport

Chaque page dispose de filtres **Type d'usager** (Abonné / Occasionnel) et **Type de vélo** (Électrique / Classique).

### 1. Vue d'ensemble
- 6 cartes KPI : trajets réussis, trajets par jour, durée moyenne, durée médiane, part d'abonnés, part de vélos électriques
- Évolution quotidienne des trajets par type d'usager
- Répartition abonnés / occasionnels (anneau)
- Trajets par jour de la semaine et par type d'usager
- Répartition électrique / classique (anneau)
- Trajets par longueur (Court / Moyen / Long)

### 2. Aide à la décision
- 5 cartes : heure de pointe, station la plus active, part week-end, taux d'échec, trajets sans station
- **Carte de chaleur** heure de départ × jour de la semaine
- Top 10 des stations de départ
- **Stations qui se vident** (plus de départs que d'arrivées) et **stations qui saturent** (plus d'arrivées que de départs)
- Tableau comparatif abonnés vs occasionnels (trajets, durée moyenne, part)

### 3. Analyse visuelle
- **Carte géographique** des stations de départ (taille = nombre de trajets)
- Distribution des trajets par tranche de durée (< 1 min → > 60 min)
- Profil horaire des départs par type d'usager
- Longueur des trajets par type de vélo

---

## 🧱 Modèle de données

```
202509-capitalbikeshare-tripdata  (table de faits, 1 ligne = 1 trajet)
        │  Date de départ  ──►  Date[Date]   (plusieurs-à-un)
        ▼
      Date  (calendrier 2025 : année, trimestre, mois, jour)

Stations  (table calculée : départs, arrivées et solde par station)
```

### Colonnes calculées (dossier « Calculs »)
| Colonne | Rôle |
|---|---|
| `Durée (min)` | Durée exacte du trajet en minutes (corrige les trajets > 24 h) |
| `Date de départ` | Date sans l'heure, reliée à la table `Date` |
| `Heure de départ` | Heure (0–23) pour les profils horaires |
| `Jour de la semaine` / `Num jour semaine` | Libellé du jour, trié lundi → dimanche |
| `Type de jour` | Semaine / Week-end |
| `Tranche de durée` | 7 classes, de « < 1 min (échec) » à « > 60 min » |
| `Type de vélo` | Électrique / Classique |
| `Type d'usager` | Abonné / Occasionnel |
| `Latitude départ` / `Longitude départ` | Coordonnées numériques (catégorie géographique) pour la carte |

### Mesures principales
- **Volume** : `Total_trajets`, `Total_trajets_non_reussi`, `Trajets par jour (moy.)`, `Trajets (tous)`, `Trajets (Top 10 stations)`
- **Durée** : `Durée moyenne (min)`, `Durée médiane (min)`, `Durée moy. abonnés (min)`, `Durée moy. occasionnels (min)`
- **Usagers et vélos** : `Pourcentage d'abonnés (%)`, `Part_des_vélos_électriques_(%)`, `Trajets abonnés`, `Trajets occasionnels`, `Trajets électriques`, `Trajets classiques`
- **Décision** : `Heure de pointe`, `Station la plus active`, `Stations actives`, `Part week-end (%)`, `Taux d'échec (%)`, `Part du total (%)`, `Trajets station inconnue (%)`
- **Stations** : `Stations qui se vident (Top 10)`, `Stations qui saturent (Top 10)`

---

## 🧹 Préparation des données (Power Query)

- Import du CSV (séparateur `;`, encodage Windows-1252)
- Typage des colonnes et **suppression des doublons** sur `ride_id`
- Nettoyage des noms de stations ; les trajets sans station sont regroupés sous « Station inconnue »
- Conversion des coordonnées texte en nombres (gestion de la locale française : `.` → `,`)
- Un trajet de **moins d'1 minute** est considéré comme un **échec** (faux départ) et exclu des trajets réussis

## ⚠️ Limites connues

- Le graphique des stations qui se vident ou saturent repose sur une table calculée statique : il **ne réagit pas aux filtres** (choix de performance : affichage instantané au lieu d'environ 90 s).
- Les données incluent quelques trajets du **31 août 2025**.
- 392 trajets ont des coordonnées inexploitables et n'apparaissent pas sur la carte.

---

## ▶️ Ouvrir le projet

**Prérequis** : Power BI Desktop (version récente). Pour enregistrer au format PBIP : *Fichier → Options → Fonctionnalités en préversion → Format de projet Power BI*.

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/pierreantoinesamuel/bike-data-analyst.git
   ```
2. Télécharger les données `202509-capitalbikeshare-tripdata.zip` sur https://s3.amazonaws.com/capitalbikeshare-data/index.html et extraire le CSV.
3. Ouvrir `bike data analyst.pbip` dans Power BI Desktop.
4. Dans **Transformer les données**, adapter le chemin du fichier à l'étape `Source` de la table `202509-capitalbikeshare-tripdata`.
5. Cliquer sur **Actualiser**.

## 📁 Structure du dépôt

```
bike data analyst.pbip            ← fichier à ouvrir dans Power BI Desktop
bike data analyst.Dataset/        ← modèle sémantique (TMDL : tables, mesures, relations)
bike data analyst.Report/         ← rapport (pages et visuels, report.json)
```

Le cache de données (`cache.abf`), les réglages locaux, le `.pbix` et le CSV ne sont **pas versionnés** (voir `.gitignore`).

## 📜 Source des données

Données publiques [Capital Bikeshare System Data](https://capitalbikeshare.com/system-data), fournies par Lyft Bikes and Scooters, LLC sous la licence *Capital Bikeshare Data License Agreement*.
