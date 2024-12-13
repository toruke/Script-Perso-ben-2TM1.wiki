# Documentation :
## Fonctionnalité :

1. Charger les fichiers CSV depuis un dossier

    * Spécifique : Permet de sélectionner un dossier contenant plusieurs fichiers CSV.
    * Mesurable : Le programme affiche le nombre de fichiers chargés et le total des lignes consolidées.
    * Réaliste : Utilise la bibliothèque pandas pour manipuler les fichiers CSV.
    * Pertinent : Permet à l'entreprise de centraliser les données dans différent fichier CSV.
    * Délimité dans le temps : Doit être réalisé en moins de 5 secondes pour un dossier de 10 fichiers CSV contenant 1 000 lignes chacun.

2. Rechercher des informations dans les stocks

    * Spécifique : L'utilisateur peut effectuer des recherches sur les colonnes Produit, Catégorie, ou tout autre champ disponible.
    * Mesurable : Le programme retourne le nombre de résultats trouvés ou un message indiquant qu’aucune correspondance n’a été trouvée.
    * Réaliste : Filtre les données à l’aide de recherches dynamiques basées sur pandas.
    * Pertinent : Facilite l'accès rapide aux informations spécifiques pour les prises de décisions.
    * Délimité dans le temps : Les recherches doivent s’exécuter en moins de 2 secondes, même pour une base de 100 000 lignes.

3. Générer un rapport récapitulatif exportable

    * Spécifique : Produit un rapport CSV contenant les totaux des quantités et les moyennes des prix par catégorie.
    * Mesurable : Le fichier généré est sauvegardé avec un nom et un chemin spécifiés par l'utilisateur.
    * Réaliste : Utilise les capacités de pandas pour agréger et exporter les données.
    * Pertinent : Offre à l’entreprise une vue consolidée et synthétique de ses stocks.
    * Délimité dans le temps : Génère un fichier rapport pour une base de 100 000 lignes en moins de 10 secondes.

4. Vérifier la qualité des données

    * Spécifique : Identifie et signale les doublons, les valeurs manquantes ou incohérentes dans les colonnes clés (Produit, Quantité, Prix Unitaire).
    * Mesurable : Affiche un rapport indiquant le nombre de problèmes détectés et propose des options pour les corriger.
    * Réaliste : Implémente des vérifications avec pandas pour détecter les anomalies dans les données.
    * Pertinent : Assure l’intégrité des données consolidées.
    * Délimité dans le temps : Doit s'exécuter en moins de 5 secondes pour une base de 50 000 lignes.

5. Gérer les sauvegardes et la récupération des données

    * Spécifique : Sauvegarde automatique des données consolidées après chaque chargement ou modification, et possibilité de restaurer une version précédente.
    * Mesurable : Les sauvegardes sont datées et horodatées dans un répertoire spécifique.
    * Réaliste : Utilise des fonctionnalités standard de manipulation de fichiers en Python.
    * Pertinent : Prévient les pertes de données en cas d'erreur ou de panne.
    * Délimité dans le temps : Sauvegarde une base de 100 000 lignes en moins de 10 secondes.

![Capture d’écran du 2024-12-13 14-05-25](https://github.com/user-attachments/assets/44c02573-248e-4f48-bf20-758f2dcf6b66)

## Rapport sur l’utilisation des outils d’IA :

* J’ai commencer directement avec chatgpt en lui demandant de me générer un code avec tout les explications donnée et lui précisant que c’était pour un cours de programmation il ma donc générer tout le code du premier commits que j’ai passer en revue pour voir et comprend se qu’il a générer.

* je lui est demander de faire un rapport sur les fonctionaliter SMART (pour le moment je n'ai pas encore trop regarder voir pour la suite+revoir la class+crée les specs etc...)

* je lui est demander de générer un fichier csv pour pouvoir tester le programme :

* pour bien montrer que j'ai compris le code j'ai demander a chatgpt d'expliquer methode par methode en fesant l'exercice d'interpréter moi-même se qu'il me dit 

# Programme:

Voici le code généré par l'ia chatgpt :

```python
import os
import pandas as pd

class StockManager:
    def __init__(self):
        """Initialise un gestionnaire de stocks.

            PRE: Aucune.
            POST: Initialise un objet `StockManager` avec un attribut `data` sous forme d'un DataFrame vide.
            """
        self.data = pd.DataFrame()

    def load_files(self, folder_path):
        """Charge tous les fichiers CSV d'un dossier dans une seule base de données.

    PRE:
        - `folder_path` est une chaîne de caractères représentant un chemin valide vers un dossier contenant des fichiers CSV.
        - Les fichiers CSV doivent avoir un format correct (colonnes compatibles).

    POST:
        - Les fichiers CSV sont concaténés en un seul DataFrame stocké dans `self.data`.
        - Un message de succès est affiché.
        - En cas d'erreur (dossier inexistant, fichiers absents ou illisibles), une exception est levée et un message d'erreur est affiché.
        """
        try:
            all_files = [os.path.join(folder_path, f) for f in os.listdir(folder_path) if f.endswith('.csv')]
            dataframes = [pd.read_csv(file) for file in all_files]
            self.data = pd.concat(dataframes, ignore_index=True)
            print("Tous les fichiers ont été consolidés avec succès.")
        except Exception as e:
            print(f"Erreur lors du chargement des fichiers : {e}")

    def search(self, column, value):
        """Recherche dans les données consolidées.

        PRE:
            - `column` est une chaîne correspondant au nom d'une colonne existante dans `self.data`.
            - `value` est une chaîne représentant la valeur à rechercher dans la colonne.

        POST:
            - Affiche les lignes du DataFrame `self.data` où la valeur recherchée est présente (sans respecter la casse).
            - Si la colonne n'existe pas, un message d'erreur est affiché.
            - Si aucune correspondance n'est trouvée, un DataFrame vide est affiché.
        """
        try:
            results = self.data[self.data[column].astype(str).str.contains(value, case=False, na=False)]
            print(results)
        except KeyError:
            print(f"La colonne '{column}' n'existe pas dans les données.")
        except Exception as e:
            print(f"Erreur lors de la recherche : {e}")

    def generate_report(self, output_path):
        """Génère un rapport récapitulatif sous forme de fichier CSV.

        PRE:
            - `self.data` doit contenir des colonnes nommées 'Catégorie', 'Quantité', et 'Prix Unitaire'.
            - `output_path` est une chaîne représentant le chemin complet (avec extension `.csv`) où le fichier sera sauvegardé.

        POST:
            - Crée un fichier CSV contenant un rapport regroupé par 'Catégorie' avec la somme des quantités et la moyenne des prix unitaires.
            - Enregistre le fichier au chemin spécifié dans `output_path`.
            - En cas d'erreur (colonnes manquantes ou problème d'écriture), une exception est levée et un message d'erreur est affiché.
        """
        try:
            summary = self.data.groupby('Catégorie').agg({
                'Quantité': 'sum',
                'Prix Unitaire': 'mean'
            }).reset_index()
            summary.to_csv(output_path, index=False)
            print(f"Rapport généré : {output_path}")
        except Exception as e:
            print(f"Erreur lors de la génération du rapport : {e}")

if __name__ == "__main__":
    manager = StockManager()

    while True:
        print("\nOptions :")
        print("1. Charger les fichiers CSV depuis un dossier")
        print("2. Rechercher dans les stocks")
        print("3. Générer un rapport")
        print("4. Quitter")

        choix = input("Choisissez une option : ")

        if choix == "1":
            dossier = input("Entrez le chemin du dossier contenant les fichiers CSV : ")
            manager.load_files(dossier)
        elif choix == "2":
            colonne = input("Entrez le nom de la colonne pour la recherche (ex: Produit, Catégorie) : ")
            valeur = input("Entrez la valeur recherchée : ")
            manager.search(colonne, valeur)
        elif choix == "3":
            chemin_sortie = input("Entrez le chemin du fichier de sortie pour le rapport : ")
            manager.generate_report(chemin_sortie)
        elif choix == "4":
            print("Au revoir !")
            break
        else:
            print("Choix invalide. Veuillez réessayer.")

```
## Regardon point par point chaque méthode :

### Methode __\_\_init\_\___ :

```python
    def __init__(self):
        """Initialise un gestionnaire de stocks.

            PRE: Aucune.
            POST: Initialise un objet `StockManager` avec un attribut `data` sous forme d'un DataFrame vide.
            """
        self.data = pd.DataFrame()
```

* elle va initialiser les différente instance de la class StockManager
* ici pd.DataFrame() crée une table de données en deux dimension lignes et colonnes. elle est initaliser dans self.data et est vide.

### Methode __load_files__ :
```python
    def load_files(self, folder_path):
        """Charge tous les fichiers CSV d'un dossier dans une seule base de données.

    PRE:
        - `folder_path` est une chaîne de caractères représentant un chemin valide vers un dossier contenant des fichiers CSV.
        - Les fichiers CSV doivent avoir un format correct (colonnes compatibles).

    POST:
        - Les fichiers CSV sont concaténés en un seul DataFrame stocké dans `self.data`.
        - Un message de succès est affiché.
        - En cas d'erreur (dossier inexistant, fichiers absents ou illisibles), une exception est levée et un message d'erreur est affiché.
        """
        try:
            all_files = [os.path.join(folder_path, f) for f in os.listdir(folder_path) if f.endswith('.csv')]
            dataframes = [pd.read_csv(file) for file in all_files]
            self.data = pd.concat(dataframes, ignore_index=True)
            print("Tous les fichiers ont été consolidés avec succès.")
        except Exception as e:
            print(f"Erreur lors du chargement des fichiers : {e}")
```
* utilisation d'un try except avec le except si il y a une erreur dans le try va lever une erreur et executer se qu'il y a dans le except 
* la ligne all_files permet de contenir une liste de chemins complets vers tous les fichiers CSV du dossier entré dans le parametre de la methode
* la ligne dataframes crée une liste en DataFrames(donc ligne et colonne) contenant les données de tous les fichiers CSV .
* consolide tout les fichiers ensemble pour crée une seul grande DataFrame aussi on utilise `ignore_index=True` pour évité les doublons puis on stocke le DataFrame consolidé dans l'attribut self.data
* on affiche un message pour montré qu'il n'y a pas eu d'erreur

### Methode __search__ :
```python
    def search(self, column, value):
        """Recherche dans les données consolidées.

        PRE:
            - `column` est une chaîne correspondant au nom d'une colonne existante dans `self.data`.
            - `value` est une chaîne représentant la valeur à rechercher dans la colonne.

        POST:
            - Affiche les lignes du DataFrame `self.data` où la valeur recherchée est présente (sans respecter la casse).
            - Si la colonne n'existe pas, un message d'erreur est affiché.
            - Si aucune correspondance n'est trouvée, un DataFrame vide est affiché.
        """
        try:
            results = self.data[self.data[column].astype(str).str.contains(value, case=False, na=False)]
            print(results)
        except KeyError:
            print(f"La colonne '{column}' n'existe pas dans les données.")
        except Exception as e:
            print(f"Erreur lors de la recherche : {e}")
```
*

# Vidéo de démonstration :