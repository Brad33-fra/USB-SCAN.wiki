Voici la version modifiée de la présentation avec la différence entre **SQL** et **SQLite**, ainsi que le lien vers le site officiel de **SQLite** :

---

# Présentation de SQL

Créé dans les années 1970 chez IBM, **SQL (Structured Query Language)** est un langage standard utilisé pour **interroger et manipuler des bases de données relationnelles**.
Il est aujourd’hui incontournable en développement, analyse de données, data science et systèmes d’information.
SQL est apprécié pour sa **syntaxe lisible**, sa **puissance** et sa **compatibilité** avec de nombreux systèmes (MySQL, PostgreSQL, SQLite, SQL Server, Oracle…).

---

# Installation d’un outil pour utiliser SQL

👉 SQL s’utilise via un **SGBD** (Système de Gestion de Base de Données). Pour débuter, **SQLite** ou **MySQL** sont idéals.

### Option simple : SQLite + VS Code

1. Installe **Visual Studio Code** si ce n’est pas déjà fait.
2. Ouvre VS Code → onglet **Extensions**.
3. Recherche **SQLite** ou **SQLTools** → installe l’extension.
4. (Optionnel) Installe aussi l’extension **SQL** pour la coloration syntaxique.
5. Tu pourras créer et interroger une base de données directement depuis VS Code.

### Option classique : MySQL

1. Télécharge MySQL : [https://dev.mysql.com/downloads/](https://dev.mysql.com/downloads/)
2. Installe **MySQL Server** et **MySQL Workbench**.
3. Lance MySQL Workbench pour créer et gérer tes bases de données.

---

# Quelle est la différence entre SQL et SQLite ?

* **SQL** (Structured Query Language) est un **langage de requêtes** utilisé pour interagir avec des bases de données relationnelles. Ce langage permet de créer, lire, mettre à jour et supprimer des données (opérations appelées CRUD) dans une base de données.

* **SQLite**, en revanche, est un **SGBD (Système de Gestion de Base de Données) relationnel léger**, qui **utilise SQL** pour manipuler les données.
  SQLite est particulièrement populaire pour les applications mobiles, les petites applications ou les projets d’apprentissage, car il ne nécessite pas de serveur dédié : il stocke la base de données dans un fichier unique sur le disque.

### En résumé :

* **SQL** est un langage, **SQLite** est un logiciel qui utilise SQL.
* SQLite est une **version allégée** et **embarquée** de SQL, souvent utilisée dans des contextes où la simplicité et la portabilité sont des priorités.

Plus d'infos sur SQLite : [https://www.sqlite.org/](https://www.sqlite.org/)

---

# Mémento SQL
Memento SQL : [Site Officiel](https://fr.scribd.com/document/7385934/Memento-SQL)