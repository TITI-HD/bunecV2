# E-Services BUNEC : Copies et Extraits V2

![BUNEC Logo](./static/logo_bunec.png)

Bienvenue sur le dépôt du projet **Copies Extraits V2** de la plateforme e-services du **Bureau National de l'État Civil (BUNEC)** du Cameroun.

## 🚀 Démarrage Rapide

### Prérequis
- PHP 8.0+
- MySQL/MariaDB
- Apache avec mod_rewrite
- XAMPP, WAMP, ou Laragon

### Installation XAMPP

```bash
# 1. Copier le projet dans htdocs
cp -r copies-extraits-v2 C:/xampp/htdocs/

# 2. Créer la base de données
mysql -u root -p
> CREATE DATABASE bunec_copies CHARACTER SET utf8mb4;
> USE bunec_copies;
> SOURCE private/new_db.sql;

# 3. Accéder au projet
http://localhost/copies-extraits-v2
```

### Identifiants de Connexion
```
Matricule: SA-2026-001
Mot de passe: SuperAdmin@2026!
```

## 📋 Documentation
- [Quick Reference](QUICK_REFERENCE.txt) - Démarrage rapide (5 min)
- [Access Guide](ACCESS_GUIDE.txt) - Guide complet (30 min)
- [System Updates](SYSTEM_UPDATES.md) - Changelog
- [Implementation Summary](IMPLEMENTATION_SUMMARY.md) - Résumé exécutif

## 🏗️ Architecture

```
copes-extraits-v2/
├── private/              # Backend (Protégé)
│   ├── config/          # Configuration & secrets
│   ├── controllers/     # Logique métier
│   ├── src/            # Classes & services
│   ├── views/          # Templates PHP
│   └── new_db.sql      # Schéma BD
├── static/              # Assets (CSS, JS, images)
├── uploads/             # Fichiers utilisateur
├── index.php            # Point d'entrée
└── .htaccess           # Routage Apache
```

## ✨ Fonctionnalités

✅ Gestion des dossiers (création, modification, suivi)  
✅ Registres civils (naissances, mariages, décès)  
✅ Tableau de bord et statistiques  
✅ Contrôle d'accès basé sur les rôles (RBAC)  
✅ Audit logging complet  
✅ Interface responsive et moderne  
✅ Sécurité multi-couches  

## 👥 Comptes Système

### Super Administrateurs (Tier 1)
- SA-2026-001: SuperAdmin@2026!
- SA-2026-002: ChiefSuper@2026!

### Agents Spécialisés (Tier 3)
- AG-NAISSANCE-001: Naiss@2026!Sec
- AG-MARIAGE-001: Mariage@2026!Sec
- AG-DECES-001: Deces@2026!Sec

## 🗄️ Base de Données

8 tables optimisées:
- bunec_agents (Utilisateurs)
- bunec_permissions (Rôles)
- bunec_naissances (Registre naissances)
- bunec_mariages (Registre mariages)
- bunec_deces (Registre décès)
- bunec_audit_logs (Historique)
- bunec_sessions (Gestion sessions)
- bunec_settings (Configuration)

## 🔐 Sécurité

✓ Protection CSRF  
✓ Prévention XSS  
✓ Protection SQL Injection  
✓ Hachage bcrypt  
✓ Verrouillage de compte  
✓ Logs d'audit  
✓ Isolation des fichiers sensibles  

## 📞 Support

Email: dev@bunec.cm  
GitHub Issues: [Signaler un bug](https://github.com/TITI-HD/bunecV2/issues)

## 👥 Contributeurs

- Nathe [ottouadn@gmail.com]
- Wisdom [juniorwisdomprosper@gmail.com]
- Victorine [danieltiti882@gmail.com]
- Yannick [tchetcheyannick7@gmail.com]

---
*BUNEC System v2.0 - Juin 2026*