# Guide d'Installation - BUNEC Copies Extraits V2

## 1️⃣ Prérequis

### Système
- Windows 7+ / Mac / Linux
- 500 MB espace disque
- Connexion Internet (installation initiale)

### Logiciels Requis
- [XAMPP](https://www.apachefriends.org/) 7.4+ (ou WAMP/Laragon)
- [Git](https://git-scm.com/)
- [Visual Studio Code](https://code.visualstudio.com/) (optionnel)

### Versions PHP/MySQL
- PHP: 8.0+
- MySQL/MariaDB: 5.7+
- Apache 2.4+

## 2️⃣ Installation XAMPP (Windows)

### Étape 1: Télécharger et Installer
```
1. Aller sur https://www.apachefriends.org/
2. Télécharger XAMPP (7.4 ou 8.0)
3. Exécuter le fichier .exe
4. Accepter les chemins par défaut
```

### Étape 2: Démarrer les Services
```
1. Ouvrir XAMPP Control Panel
2. Cliquer sur "Start" pour:
   - Apache
   - MySQL
```

### Étape 3: Cloner le Projet
```bash
cd C:\xampp\htdocs
git clone https://github.com/TITI-HD/bunecV2.git
cd bunecV2
```

## 3️⃣ Configuration Base de Données

### Option A: Ligne de Commande (Recommandé)

```bash
# 1. Se connecter à MySQL
mysql -u root

# 2. Créer la base de données
CREATE DATABASE bunec_copies CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

# 3. Importer le schéma
USE bunec_copies;
SOURCE C:\xampp\htdocs\bunecV2\private\new_db.sql;

# 4. Vérifier
SHOW TABLES;
EXIT;
```

### Option B: phpMyAdmin (Interface Graphique)

```
1. Ouvrir http://localhost/phpmyadmin
2. Cliquer sur "Nouvelle base de données"
3. Nom: bunec_copies
4. Jeu de caractères: utf8mb4_unicode_ci
5. Créer
6. Onglet "Importer"
7. Choisir: private/new_db.sql
8. Exécuter
```

## 4️⃣ Configuration PHP

### Modifier config.php

```php
// C:\xampp\htdocs\bunecV2\private\config\config.php

// Vérifier ces valeurs:
define('DB_HOST', 'localhost');      // ✓ Correct
define('DB_NAME', 'bunec_copies');   // ✓ Correct
define('DB_USER', 'root');           // ✓ Correct
define('DB_PASS', '');               // ✓ Correct (XAMPP par défaut)
define('DB_CHARSET', 'utf8mb4');     // ✓ Correct
```

### Vérifier PHP Configuration

```
1. Aller à http://localhost/dashboard
2. Cliquer sur "PHP Info"
3. Vérifier:
   - Version: 8.0+
   - Extensions: mysqli, pdo_mysql
```

## 5️⃣ Permissions Fichiers

### Windows
```
Les permissions sont généralement gérées automatiquement
```

### Linux/Mac
```bash
cd C:\xampp\htdocs\bunecV2
chmod 755 private/
chmod 755 uploads/
chmod 644 private/config/config.php
```

## 6️⃣ Démarrer l'Application

### Méthode 1: Navigateur
```
1. S'assurer Apache et MySQL sont lancés
2. Ouvrir: http://localhost/bunecV2
3. Vous devriez voir la page de login
```

### Méthode 2: Serveur Intégré PHP
```bash
cd C:\xampp\htdocs\bunecV2
php -S localhost:8000
# Puis ouvrir: http://localhost:8000
```

## 7️⃣ Premier Login

### Identifiants par Défaut
```
Matricule: SA-2026-001
Mot de passe: SuperAdmin@2026!
```

⚠️ **SÉCURITÉ**: Changer le mot de passe immédiatement après le premier login!

## ✅ Vérification Installation

### Checklist
- [ ] XAMPP lancé (Apache + MySQL)
- [ ] Base de données créée: bunec_copies
- [ ] 8 tables dans la base
- [ ] Fichiers dans C:\xampp\htdocs\bunecV2
- [ ] Accessible sur http://localhost/bunecV2
- [ ] Login fonctionnelle
- [ ] Dashboard affiche sans erreur

## ⚠️ Dépannage

### Erreur 1: "Connection error"
```
✓ Vérifier MySQL lancé
✓ Vérifier DB_HOST = 'localhost'
✓ Vérifier DB_NAME = 'bunec_copies'
✓ Vérifier DB_USER = 'root'
```

### Erreur 2: "Table not found"
```
✓ Vérifier SQL importé
✓ Exécuter: SOURCE private/new_db.sql
✓ Vérifier avec: SHOW TABLES;
```

### Erreur 3: "404 Not Found"
```
✓ Vérifier mod_rewrite activé
✓ Vérifier .htaccess présent
✓ Redémarrer Apache
```

### Erreur 4: "Permission Denied"
```
✓ Vérifier dossier uploads/ existe
✓ Vérifier permissions 755
✓ Vérifier utilisateur Apache peut écrire
```

## 🔄 Mise à Jour

```bash
cd C:\xampp\htdocs\bunecV2
git pull origin main
```

## 📞 Support

Problèmes? Consultez:
- [ACCESS_GUIDE.txt](ACCESS_GUIDE.txt) - Guide complet
- [QUICK_REFERENCE.txt](QUICK_REFERENCE.txt) - Lookup rapide
- Issues: https://github.com/TITI-HD/bunecV2/issues