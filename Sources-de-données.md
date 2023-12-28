# Données Île de France Mobilités
## Fréquentation
Les données de fréquentation donnent accès aux nombres de validation des passe Navigo dans toutes les stations d'Île de France. Il y a deux types de base de données :
* Validation à la journée : pour chaque station est indiquée le nombre de validation selon le type d'abonnement ;
* Profils horaires : selon l'heure et le type de jour la proportion de validation est donnée.

Données de 2023 :  
https://data.iledefrance-mobilites.fr/explore/dataset/validations-reseau-ferre-nombre-validations-par-jour-1er-semestre/information/
https://data.iledefrance-mobilites.fr/explore/dataset/validations-reseau-ferre-profils-horaires-par-jour-type-1er-semestre/

Données antérieures à 2023 :
https://data.iledefrance-mobilites.fr/explore/dataset/histo-validations-reseau-ferre/information/

## Position des stations :
Les stations sont directement fournies avec leur coordonnées https://data.iledefrance-mobilites.fr/explore/dataset/emplacement-des-gares-idf/information/


# Données de l'INSEE
Nous utilisons les données carroyées de l'Insee tirées du dispositif _Filosofi_. Ces données sont issues de l'enquête 2019 et nous utilisons les carreaux de surface 1km.
Un traitement est fait préalablement sur QGIS afin de ne sélectionner que les carreaux situés dans notre périmètre d'étude afin de réduire la taille du fichier pour en faciliter l'importation. Les données sont stockées sur un *Google Drive* en téléchargement direct.

La documentation et l'accès aux données sont disponibles ici : https://www.insee.fr/fr/statistiques/7655464?sommaire=7655515
