Initialisation : 
1. Front sauvegarde le fichier xlsx sur le serveur 
1. Front lance le script principal de génération de configuration en précisant : (1) chemin du fichier xlsx (2) chemin du fichier de config à charger (3) chemin du fichier d'erreur produit par le script (4) chemin du fichier csv exporté (5) chemin du json contenant les erreurs produit par le script
 Script : check_and_export_to_csv.py
1. BE :
- charge le fichier xlsx
- vérifie si le fichier excel est correct SINON retour du script indique les erreurs
- extrait les colonnes et output les intitulés de colonne au front 
- export le fichier au format csv


Execution 
1. Front lance le script principal de génération de configuration en précisant toutes les informations de mapping, espèces et le flag `--run`  
1. BE génère le mapping 
1. BE lance l'analyse de QC 
1. BE fait les QC protéines / échantillons  en utilisant les groupes pour déterminer si une protéine doit être exclue 
1. BE sauvegarde dans un fichier la liste des échantillons exclus 
1. BE lance l'analyse stat
1. BE sauvegarde le dataframe resultant
1. BE output le chemin vers le dataframe sauvegardé au format CSV ET le chemin vers le fichier descriptif des échantillons exclus


Principes d'interface : 
* les sorties sont au format json
* les données sont au format CSV

![](https://image.noelshack.com/fichiers/2020/16/5/1587132938-backtofront.png)