# Bike data analyst – Capital Bikeshare (septembre 2025)

Rapport Power BI (format PBIP) analysant les trajets Capital Bikeshare de septembre 2025.

## Pages du rapport
1. **Vue d'ensemble** – KPI (trajets réussis, trajets par jour, durée moyenne/médiane, part d'abonnés, part de vélos électriques), évolution quotidienne, répartition par usager, jour, type de vélo et longueur de trajet.
2. **Aide à la décision** – heure de pointe, station la plus active, part week-end, taux d'échec, carte de chaleur heure × jour, Top 10 des stations, stations qui se vident / qui saturent, comparatif abonnés vs occasionnels.
3. **Analyse visuelle** – carte des stations, distribution des durées, profil horaire par usager, longueur des trajets par type de vélo.

## Ouvrir le projet
1. Télécharger les données `202509-capitalbikeshare-tripdata.csv` (https://s3.amazonaws.com/capitalbikeshare-data/index.html).
2. Ouvrir `bike data analyst.pbip` dans Power BI Desktop.
3. Si le chemin du CSV diffère, l'ajuster dans Power Query (étape `Source`), puis **Actualiser**.

Les données et le cache (`cache.abf`) ne sont pas versionnés.
