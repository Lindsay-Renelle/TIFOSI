# Projet TIFOSI — Base de données MySQL

## Objectif du projet
Ce projet a été réalisé dans le cadre du devoir **« Concevoir une base de données avec MySQL »**.  
Il a pour but de concevoir et administrer une base de données locale pour le restaurant **Le Tifosi**, spécialisé en street‑food italienne.

---

## Modèle de conception
Le modèle de conception fourni par le propriétaire du restaurant définit les entités suivantes :

- **client** : informations sur les clients (nom, âge, code postal)  
- **focaccia** : focaccias proposées par le restaurant  
- **ingredient** : ingrédients utilisés dans les focaccias  
- **boisson** : boissons disponibles  
- **marque** : marques associées aux boissons
- **menu** : menus composés d’une focaccia et d’une boisson  

- **relations** :
  - un client **achète** une focaccia et **paye** un menu  
  - une focaccia **comprend** plusieurs ingrédients  
  - un menu **contient** une boisson et **est constitué** d’une focaccia  
  - une boisson **appartient** à une marque  

Ce modèle a été respecté dans la conception physique de la base de données **tifosi**.

---

## Contenu du repository
Le repository contient les fichiers suivants :

- `import_tifosi.sql` → script SQL permettant l’import de la base de données  
- `insert_data.sql` → script SQL permettant l’insertion des données de test  
- `backup_tifosi.sql` → script SQL permettant la sauvegarde (backup) de la base de données  
- `README.md` → documentation du projet

---

## Installation et utilisation
Ouvrir **phpMyAdmin** ou un terminal MySQL.  

1. Importer la base avec :

```sql
SOURCE import_tifosi.sql;
```

2. Ajouter les données de test :

```sql
SOURCE insert_data.sql;
```

3. Pour restaurer la sauvegarde :

```sql
SOURCE backup_tifosi.sql;
```

## Sauvegarde et restauration
Le fichier backup_tifosi.sql est généré via phpMyAdmin → Exporter → Format SQL.
Il permet de restaurer la base complète avec toutes les données et relations.

## Auteur
Projet réalisé par Céline DUBOIS  
Date : Juin 2026