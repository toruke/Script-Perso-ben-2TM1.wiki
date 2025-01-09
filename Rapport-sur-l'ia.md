
# Rapport sur l’utilisation des outils d’IA :

* J’ai commencer directement avec chatgpt en lui demandant de me générer un code avec tout les explications donnée et lui précisant que c’était pour un cours de programmation il ma donc générer tout le code du premier commits que j’ai passer en revue pour voir et comprend se qu’il a générer.

* je lui est demander de faire un rapport sur les fonctionaliter SMART (pour le moment je n'ai pas encore trop regarder voir pour la suite+revoir la class+crée les specs etc...)

* je lui est demander de générer un fichier csv pour pouvoir tester le programme :

* pour bien montrer que j'ai compris le code j'ai demander a chatgpt d'expliquer methode par methode en fesant l'exercice d'interpréter moi-même se qu'il me dit 

* j'ai demander a claud une autre ia de générer les test unitaire mais je vois que je perd le controle du code donc je vais tout refaire ici car c'était trop brouillon

* pour commencer j'ai dessider de me passer de l'ia pour mes test unitaire et de les faires moi même pour plus de fiabilité et de précision se la va me permettre de comprend en profondeur le code générer par l'ia

* j'ai demander a l'ia de me générer un script avec argparse je lui est donnée un exemple de se que je voulais 
```python
def main():
    parser = arg.ArgumentParser(description="Gestionnaire de stock à partir de fichiers CSV.")
    parser.add_argument('-l','--load', type=str, nargs='+')
    parser.add_argument('-s','--search', type=str)
    parser.add_argument('-r','--report', type=str)
    parser.add_argument('-s','--shell', type=str)
    args = parser.parse_args()
```
il ma donc donner l'équivalent de mon shell mais en script et j'ai remarquer qu'il avait fait quelque petit erreur sur l'importation de ma classe StockManager que j'ai corrige moi meme et j'ai modifier mon shell pour qu'il ne soit plus le main mais une fonction shell qui peut etre appeler par le script .