# 🚀 DÉMARRAGE RAPIDE - BUNEC V2.0

## ÉTAPE 1: Télécharger XAMPP
```
https://www.apachefriends.org/
```

## ÉTAPE 2: Installer & Configurer
```bash
# Windows
C:\xampp\apache_start.bat
C:\xampp\mysql_start.bat

# Ou utiliser XAMPP Control Panel
```

## ÉTAPE 3: Cloner le Projet
```bash
cd C:\xampp\htdocs
git clone https://github.com/TITI-HD/bunecV2.git
cd bunecV2
```

## ÉTAPE 4: Créer la Base de Données
```bash
mysql -u root
> CREATE DATABASE bunec_copies CHARACTER SET utf8mb4;
> USE bunec_copies;
> SOURCE private/new_db.sql;
> EXIT;
```

## ÉTAPE 5: Accéder au Projet
```
http://localhost/bunecV2
```

## ÉTAPE 6: Se Connecter
```
Matricule: SA-2026-001
Mot de passe: SuperAdmin@2026!
```

## ✅ C'est fait!

Pour plus de détails: [INSTALLATION.md](INSTALLATION.md)