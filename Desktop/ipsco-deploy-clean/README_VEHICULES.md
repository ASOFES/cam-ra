# 🚗 Ajout des Véhicules à la Base de Données IPS-CO

Ce document explique comment ajouter les véhicules de l'image à la base de données du projet IPS-CO.

## 📋 Vue d'ensemble

Le projet contient maintenant **11 véhicules** extraits de l'image fournie, incluant :
- **TOYOTA**: PRADO, HILUX (2), FORTUNER, COASTER, HIACE
- **MITSUBISHI**: PAJERO, FUSO
- **HYUNDAI**: ELANTRA
- **TATA**: BUS (2)

## 🛠️ Fichiers créés

1. **`add_vehicles_from_image.py`** - Script Python pour ajouter les véhicules
2. **`vehicles_data_updated.json`** - Données JSON complètes des véhicules
3. **`README_VEHICULES.md`** - Ce fichier de documentation

## 🚀 Comment exécuter le script

### Prérequis
- Python 3.7+
- Django installé
- Base de données configurée
- Dépendance `python-dateutil` (installer avec `pip install python-dateutil`)

### Exécution

```bash
# Depuis le répertoire racine du projet
python add_vehicles_from_image.py
```

## 📊 Structure des données

### Champs obligatoires
- **immatriculation**: Plaque d'immatriculation (unique)
- **marque**: Fabricant du véhicule
- **modele**: Modèle spécifique
- **date_expiration_assurance**: Date d'expiration de l'assurance
- **date_expiration_controle_technique**: Date d'expiration du contrôle technique

### Champs optionnels
- **carte_rose**: Date d'immatriculation
- **vignette**: Statut de la vignette
- **stationnement**: Dates de stationnement
- **entretien**: Dates d'entretien

## 🏢 Établissements créés automatiquement

Le script crée automatiquement les établissements suivants selon le statut d'affectation :

| Statut d'affectation | Établissement créé |
|---------------------|-------------------|
| OB DG, GM DG | Direction Générale |
| CB ASSOCIE | Cabinet Associé |
| IPS-CO CREC07, IPS-CO LSHI, IPS-CO KAMOA | IPS-CO |

## ⚠️ Gestion des cas spéciaux

### Véhicules sans plaque
- Le véhicule TOYOTA FORTUNER reçoit un ID temporaire `TEMP_7`
- Ces véhicules peuvent être mis à jour plus tard avec la vraie plaque

### Dates manquantes ou invalides
- Les dates comme `??`, `NON`, `#VALEUR!` sont ignorées
- Les dates `28 juin 1900` sont considérées comme invalides
- Les dates de vignette manquantes utilisent la date d'assurance par défaut

### Numéros de châssis
- Générés automatiquement au format `CHASSIS_MARQUE_MODELE_ID`
- Peuvent être mis à jour manuellement plus tard

## 🔍 Vérification après exécution

Après l'exécution du script, vous pouvez vérifier :

1. **Dans l'admin Django** : `/admin/core/vehicule/`
2. **Via la console Django** :
   ```python
   python manage.py shell
   from core.models import Vehicule
   print(f"Total véhicules: {Vehicule.objects.count()}")
   ```

## 📝 Notes importantes

- Le script vérifie les doublons avant l'ajout
- Un utilisateur admin est créé automatiquement si nécessaire
- Les erreurs sont loggées avec des messages explicites
- Le script est idempotent (peut être exécuté plusieurs fois sans doublon)

## 🚨 Résolution des problèmes

### Erreur de module Django
```bash
# Vérifier que Django est installé
pip install django

# Vérifier la configuration
python manage.py check
```

### Erreur de base de données
```bash
# Appliquer les migrations
python manage.py migrate

# Vérifier la connexion
python manage.py dbshell
```

### Erreur de permissions
```bash
# Créer un superuser
python manage.py createsuperuser
```

## 📞 Support

Pour toute question ou problème :
1. Vérifier les logs du script
2. Consulter la documentation Django
3. Vérifier la configuration de la base de données

---

**Date de création**: 13 janvier 2025  
**Version**: 1.0  
**Auteur**: Assistant IA  
**Projet**: IPS-CO Vehicle Management System
