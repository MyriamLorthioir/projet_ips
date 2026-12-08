
# Projet IPS	

Utilisation de la librairie pandas, lecture des 2 fichiers csv collèges et lycées du Rhône contenant les données d’IPS. Calcule sur chaque niveau le nombre d'établissements, la moyenne, le minimum et le maximum de l'indice IPS. Tous ces résultats sont affichés dans le fichier synthese.csv.


## Les données

#### Fichiers de données :
ips-colleges-rhone.csv ;  ips-lycees-rhone.csv

#### Entêtes du fichier ips-colleges-rhone.csv :
rentree_scolaire,code_region,region_insee,region_academique,code_academie,academie,code_du_departement,departement,code_insee_de_la_commune,nom_de_la_commune,uai,nom_de_l_etablissement,secteur,ips,ecart_type_de_l_ips,ips_national_prive,ips_national_public,ips_national,ips_academique_prive,ips_academique_public,ips_academique,ips_departemental_prive,ips_departemental_public,ips_departemental

#### Entêtes du fichier ips-lycees-rhone.csv :
rentree_scolaire,code_region,code_region_insee,region_academique,code_academie,academie,code_du_departement,departement,code_insee_de_la_commune,nom_de_la_commune,uai,nom_de_l_etablissement,secteur,type_de_lycee,ips_voie_gt,ips_voie_pro,ips_post_bac,ips_etab,ecart_type_voie_gt,ecart_type_voie_pro,ecart_type_etablissement,ips_national_legt,ips_national_lpo,ips_national_lp,ips_national_legt_prive,ips_national_legt_public,ips_national_lpo_prive,ips_national_lpo_public,ips_national_lp_prive,ips_national_lp_public,ips_academique_legt,ips_academique_lpo,ips_academique_lp,ips_academique_legt_prive,ips_academique_legt_public,ips_academique_lpo_prive,ips_academique_lpo_public,ips_academique_lp_prive,ips_academique_lp_public,ips_departemental_legt,ips_departemental_lpo,ips_departemental_lp,ips_departemental_legt_prive,ips_departemental_legt_public,ips_departemental_lpo_prive,ips_departemental_lpo_public,ips_departemental_lp_prive,ips_departemental_lp_public

> Source : DEPP, data.education.gouv.fr

> Licence : Licence Ouverte 2.0

## Installer
```
uv venv
uv pip install -r requirements.txt
```

## Lancer
```
uv run python main.py
Niveaux : 2
     niveau  etablissements  ips_moyen  ips_median  ips_min  ips_max
0  collèges             173      110.8       110.5     69.1    154.1
1    lycées             115      112.1       114.7     69.6    153.3
```

## Résultats :
| niveau | etablissements | ips_moyen | ips_median | ips_min | ips_max |
| :--- | :---: | :---: | :---: | :---: | :---: |
| collèges | 173 | 110.8 | 110.5 | 69.1 | 154.1 |
| lycées | 115 | 112.1 | 114.7 | 69.6 | 153.3 |
