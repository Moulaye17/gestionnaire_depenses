# Gestionnaire de dépenses personnelles

Mini-projet Java (programmation orientée objet), Licence 2 TDSI, Université Cheikh Anta Diop de Dakar, année 2025-2026.

Application de bureau avec **interface graphique Swing** pour suivre ses dépenses et ses revenus, avec un budget mensuel et une alerte en cas de dépassement. Les données sont sauvegardées automatiquement dans des fichiers locaux.

## Fonctionnalités

- Ajouter une **dépense** (montant, date, catégorie, description)
- Ajouter un **revenu** (montant, date, source, description)
- Supprimer une opération depuis le tableau
- Afficher les totaux : dépenses, revenus et solde
- Définir un **budget mensuel** avec alerte :
  - avertissement à partir de 80 % du budget utilisé ;
  - alerte en rouge en cas de dépassement
- **Filtrer** les opérations par catégorie et par période (dates de début et de fin)
- **Sauvegarde automatique** : les données sont rechargées à chaque lancement

Catégories de dépenses : `ALIMENTATION`, `TRANSPORT`, `LOISIRS`, `LOGEMENT`, `SANTE`, `AUTRE`.

## Prérequis

- JDK 17 ou plus récent (testé avec OpenJDK 21)

Vérifier l'installation :

```
java -version
javac -version
```

## Lancer le projet

### Avec VS Code

1. Installer l'extension **Extension Pack for Java**.
2. Ouvrir le dossier du projet.
3. Ouvrir `src/App.java` et cliquer sur **Run** au-dessus de la méthode `main`.

### En ligne de commande

Depuis la racine du projet :

```
javac -d bin src/*.java
java -cp bin App
```

## Structure du projet

```
gestionnaire_depenses/
├── src/
│   ├── App.java                   Point d'entrée : assemble les pièces et ouvre la fenêtre
│   ├── FenetrePrincipale.java     Interface graphique (Swing), sans aucun calcul
│   ├── GestionnaireDepenses.java  Logique métier : ajout, suppression, totaux, filtres, budget
│   ├── Transaction.java           Classe abstraite (id, montant, date, description)
│   ├── Depense.java               Hérite de Transaction, ajoute la catégorie
│   ├── Revenu.java                Hérite de Transaction, ajoute la source
│   ├── Categorie.java             Énumération des catégories
│   ├── Stockage.java              Interface : contrat de sauvegarde et de chargement
│   └── StockageCsv.java           Implémentation de Stockage avec des fichiers texte
├── docs/                          Diagramme de classes UML
├── lib/
└── README.md
```

## Concepts de programmation orientée objet utilisés

- **Héritage** : `Depense` et `Revenu` héritent de la classe abstraite `Transaction`.
- **Interface** : `Stockage` définit le contrat de persistance, implémenté par `StockageCsv`. Le gestionnaire ne connaît que l'interface, ce qui permettrait de passer à une base de données sans modifier la logique.
- **Polymorphisme** : une `Transaction` peut être une dépense ou un revenu, et la méthode `getType()` est redéfinie dans chaque classe fille.
- **Encapsulation** : attributs privés et accès par getters.
- **Séparation des responsabilités** : l'interface graphique (`FenetrePrincipale`), la logique métier (`GestionnaireDepenses`) et le stockage (`Stockage`) sont des classes distinctes.

## Stockage des données

- `depenses.csv` : une opération par ligne, champs séparés par `;`
  Format : `TYPE;id;montant;date;categorie ou source;description`
  Exemple : `DEPENSE;1;2500.0;2026-11-16;ALIMENTATION;Courses au marché`
- `budget.txt` : le budget mensuel en FCFA

Ces fichiers sont créés automatiquement dans le dossier de lancement et contiennent des données personnelles : ils sont exclus de Git par le `.gitignore`.

## Utilisation

- Les dates se saisissent au format `AAAA-MM-JJ` (exemple : `2026-11-16`).
- Pour supprimer une opération, sélectionner sa ligne dans le tableau puis cliquer sur **Supprimer la sélection**.
- Pour filtrer, choisir une catégorie et/ou une période puis cliquer sur **Filtrer** ; **Tout afficher** réinitialise les filtres.

## Pistes d'amélioration

- Stockage dans une base de données (SQLite ou MySQL) en ajoutant une classe qui implémente `Stockage`
- Budget par catégorie
- Export des données et graphiques de statistiques

## Auteur

Moulaye Abba DIEDHIOU, Licence 2 TDSI, UCAD, 2025-2026.
