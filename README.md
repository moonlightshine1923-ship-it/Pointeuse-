### ⏱️ Présence — Application de pointage locale Windows

Application locale de pointage avec attribution de PC, code personnel par employé, gestion des jours fériés, week-end (vendredi–samedi) et rapports PDF mensuels automatiques.

Le projet fonctionne localement sur Windows avec Python (sans bibliothèque supplémentaire) et intègre une interface dédiée aux employés ainsi qu'un panneau d'administration complet.

## 🔑 Identifiants & Codes par défaut

| Rôle / Mode | Identifiant / Nom | Code PIN / Mot de passe |
| :--- | :--- | :--- |
| **Administration** | Accès direct via `/admin` | `opa2026` |

## 📋 Fonctionnalités principales

### 🖥️ Sur le PC de l'employé
* **Attribution sécurisée :** Le PC est associé une seule fois à l'employé par le responsable via le navigateur (basé sur une clé de session).
* **Interface de pointage simplifiée :** L'employé saisit son prénom, nom et code PIN personnel via le raccourci sur le Bureau.
* **Actions de pointage :** Boutons pour *Pointer l’arrivée*, *Début de pause*, *Reprendre le travail* et *Pointer le départ*.
* **Sécurité :** Empêche un autre employé de pointer depuis le même poste. Horloge en direct intégrée.

### ⚙️ Administration & Gestion
* **Tableau journalier :** Suivi en temps réel des arrivées, pauses, reprises, départs, heures travaillées, retards et heures supplémentaires (norme de 8 h/jour, pause comprise).
* **Gestion des employés :** Ajout/retrait, modification des PIN, définition d'une date de début d'activité et gestion des congés (motif, début, fin).
* **Infrastructure & Paramètres :** Attribution/dissociation des PC, gestion des jours fériés et configuration des horaires de référence (arrivées, pauses, retards).
* **Corrections & Exports :** Correction administrative (définir, modifier ou supprimer séparément une arrivée/départ) et export CSV journalier.

### 📊 Rapports Mensuels & Traçabilité
* **Génération automatique :** Aperçu provisoire le 28 du mois et rapport final le 1er du mois suivant (généré au prochain démarrage si le serveur était éteint). Les fichiers PDF sont stockés dans le dossier `rapports/`.
* **Rapports PDF détaillés :** Une page par employé avec le détail journalier (arrivée, pause, reprise, sortie, heures travaillées, heures en plus) et une ligne **TOTAL** (heures du mois, retards cumulés en heures/minutes, jours travaillés et absences).
* **Règles de calcul :** Les vendredis, samedis, jours fériés et congés enregistrés sont exclus du calcul des absences. Une absence équivaut à 8 heures.

## 🛠 Stack technique & Données

* **Langage & Serveur :** Python 3 (aucun paquet externe requis)
* **Base de données :** SQLite (`pointeuse.db`)
* **Stockage local :** Fichiers de configuration (`pointeuse.secret`) et rapports PDF (`rapports/`)
* **Déploiement :** Scripts de lancement et d'installation par lots Windows (`.bat`)

## ⚙️ Installation et lancement

### 1. Sur le PC serveur
1. Installez **Python 3** en cochant l'option **Add Python to PATH**.
2. Décompressez l'application dans un emplacement fixe (ex. `C:\Pointeuse`).
3. Double-cliquez sur `demarrer_pointeuse.bat`.
4. Ouvrez `http://localhost:8000/admin`, connectez-vous avec le code `1234` et modifiez-le.
5. Enregistrez les employés avec leur PIN individuel et leur date de début.

### 2. Sur chaque PC employé
1. Copiez uniquement le fichier `installer_raccourci_employe.bat` sur le poste.
2. Double-cliquez dessus et saisissez l'adresse du serveur (ex. `192.168.1.20:8000`).
3. Un raccourci **Pointeuse** est créé sur le Bureau.
4. Lors du premier lancement, le responsable associe l'employé au PC à l'aide du code administrateur.

## 📝 Guide d'administration et bonnes pratiques

### Règles de gestion et calculs
* **Heures travaillées :** Calculées entre l'arrivée et la sortie, **pause incluse** (sur une base standard de 8 h/jour).
* **Retards :** Calculés en minutes par rapport à l'heure d'arrivée prévue, puis cumulés et affichés en heures/minutes dans le total mensuel.
* **Heures en plus :** Minutes effectuées au-delà de la norme journalière de 8 h (ex. `+0 h 45`).
* **Absences :** Enregistrées pour tout jour ouvré passé sans pointage à compter de la date de début de l'employé (hors vendredis, samedis, jours fériés et congés).

### Fichiers du projet
* `app.py` : Script principal du serveur local.
* `pointeuse.db` : Base de données (employés, pointages, jours fériés).
* `pointeuse.secret` : Clé interne de session.
* `rapports/` : Répertoire de stockage des rapports PDF mensuels.
* `sauvegarder_donnees.bat` : Script de sauvegarde des données et des rapports.


