# Data product « Trajets quotidiens »

Ce data product met à disposition l'activité journalière de la flotte de
véhicules : trajets effectués, kilomètres parcourus et carburant consommé.
Il s'appuie sur un lakehouse organisé en couches Bronze, Silver et Gold.
Airflow en assure l'orchestration, dbt réalise les transformations sur
Trino/Iceberg, et la restitution se fait dans Superset et Grafana.

## À qui s'adresse ce produit ?

| Qui | Pour quoi faire | Comment |
|---|---|---|
| Direction des opérations | Suivre l'ensemble des trajets et de la consommation, par jour, ville, région et type de route | Superset, avec accès à toute la couche Gold (`trajets_jour`, `conso_modeles`) |
| Responsable de la région Fès-Meknès (`resp_fes`) | Effectuer le même suivi, limité à sa région | Vue soumise à une règle de Row-Level Security : `region = 'Fès-Meknès'` |
| Équipe données (data-eng) | Surveiller la chaîne et traiter les incidents | Tableau de bord Grafana « Chaîne trajets : exploitation » (fraîcheur, rejets, erreurs) |

## Dictionnaire des indicateurs

### Table `trajets_jour`

Une ligne par combinaison (jour, ville, type_route).

| Colonne | Signification | Unité |
|---|---|---|
| `nb_trajets` | Nombre de trajets enregistrés | – |
| `nb_voitures` | Nombre de véhicules différents ayant roulé | – |
| `km` | Distance cumulée, soit la somme de `distance_km` | km |
| `litres` | Carburant consommé au total, soit la somme de `carburant_l` | L |
| `conso_l100` | Consommation réelle agrégée, calculée ainsi : litres × 100 / km | L/100 km |
| `region` | Région administrative de rattachement de la ville, d'après le référentiel `villes` | – |

### Table `conso_modeles`

Une ligne par combinaison (modele, origine, annee).

| Colonne | Signification | Unité |
|---|---|---|
| `nb_trajets` | Total des trajets effectués par le modèle | – |
| `conso_annoncee_l100` | Consommation déclarée par le constructeur | L/100 km |
| `conso_reelle_l100` | Consommation moyenne réellement observée | L/100 km |
| `ecart_pct` | Différence entre la consommation réelle et la consommation annoncée, rapportée à cette dernière | % |

## Engagement de fraîcheur

- **Mise à jour :** le DAG Airflow `trajets_quotidien` actualise les tables Gold
  (`trajets_jour` et `conso_modeles`) **toutes les nuits à minuit**
  (schedule `@daily`, merge incrémental).
- **Suivi :** Grafana indique la fraîcheur en heures et l'affiche en rouge
  au-delà de **26 h**.
- **Protection en cas de panne :** lorsque plus de 5 % des données sont rejetées
  en Silver, un contrôle qualité empêche l'actualisation de Gold, qui reste
  alors dans son dernier état valide.
- **Alertes :** si une tâche du DAG échoue, quelle qu'elle soit, le callback
  `alerter` ajoute une entrée au journal des alertes, qu'Alloy collecte et
  transmet à Loki.

## Responsabilités

- **Propriétaire :** Direction des opérations (`operations@agence.ma`)
- **Exploitation technique :** équipe data-eng
