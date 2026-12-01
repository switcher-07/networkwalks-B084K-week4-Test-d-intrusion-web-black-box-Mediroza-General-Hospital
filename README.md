# NETWORKWALKS-BAYILI-B084-WK4-MEDIROZA-PENTEST

# Semaine 4 — Test d'intrusion web black-box : Mediroza General Hospital

**Stage Cybersécurité Networkwalks — Batch B084 · Semaine 4 (Projet final)**
**Auteur :** Ipéné Cheick Farid BAYILI

Test d'intrusion black-box complet d'une application web hospitalière simulée, de la
reconnaissance initiale jusqu'à une fuite de données critique, documenté de bout en bout avec
preuves d'exploitation et un rapport professionnel de remédiation.

---

## ⚠️ Avertissement

Ce projet a été réalisé dans un **environnement d'entraînement contrôlé et autorisé** fourni par
Networkwalks (permission écrite accordée sur chaque jalon). La cible, ses données patients et ses
données RH/actionnaires sont **entièrement fictives**, générées pour le lab. Ces techniques ne
doivent **jamais** être utilisées contre un système sans autorisation écrite explicite du
propriétaire.

---

## 🎯 Vue d'ensemble

| | |
|---|---|
| **Cible** | `https://medirozahospital.com` (lab d'entraînement) |
| **Type** | Test d'intrusion black-box (application web) |
| **Durée** | 5 jours |
| **Objectif** | Enchaîner de petites mauvaises configurations jusqu'à une compromission totale de la confidentialité |

**Jalons**

1. **M1 — Accès initial :** attaquer l'application et récupérer 3 rapports PDF confidentiels de patients.
2. **M2 — Extraction :** casser le chiffrement des 3 fichiers récupérés.
3. **M3 — Exposition critique :** trouver les salaires du personnel et les informations des actionnaires.
4. **M4 — Rapport :** rédiger un rapport professionnel de test d'intrusion.

## 🧰 Outils utilisés

<!-- Remplace par les outils que tu as réellement utilisés -->
`curl` · outils de navigateur · injection SQL manuelle · Hash Calculator / Password Cracker (Networkwalks) · `qpdf` · `exiftool` · `wget`

---

## 🔓 M1 — Accès initial (contournement d'authentification par injection SQL)

Le login patient (`POST /patient/login.php`) construit sa requête SQL en concaténant l'entrée
utilisateur, sans requête préparée. Un simple test avec une apostrophe renvoie une erreur SQL
brute — preuve d'un champ injectable dont le délimiteur de chaîne est l'apostrophe.

<!-- [Insérer ici ta capture d'écran de l'erreur SQL] -->

Le gabarit de la requête est `SELECT * FROM users WHERE username='<entrée>' AND password='<entrée>'`.
Le payload ci-dessous ferme la chaîne et met en commentaire le contrôle du mot de passe :

```
Username : admin'--
Password : (n'importe quoi)
```

Requête résultante → `SELECT * FROM users WHERE username='admin'-- ' AND password='...'`
→ authentifié en tant qu'**admin** sans mot de passe.

<!-- [Insérer ici ta capture d'écran du contournement de connexion] -->
<!-- [Insérer ici ta capture d'écran de l'accès au portail de rapports] -->

**Fiche de reproduction (preuve méthodique, pas du hasard) :**

| Entrée | Requête résultante | Résultat | Ce que ça prouve |
|---|---|---|---|
| `'` | `username='''` | Erreur SQL | Injectable, délimiteur = apostrophe |
| `admin` | `username='admin'` | Incorrect password | Le compte `admin` existe (énumération) |
| `admin--` | `username='admin--'` | Username not found | `--` dans la chaîne = simple texte |
| `admin'--` | `username='admin'--` | **Connexion réussie** | Contournement confirmé |

**Livrable M1 :** accès obtenu + 3 PDF chiffrés téléchargés depuis le portail.

---

## 🗝️ M2 — Cassage du chiffrement des PDF

Les trois rapports sont protégés par mot de passe. Les mots de passe ont été récupérés **hors-ligne**
sur les fichiers récupérés (pas de force brute en ligne). Une seule méthode n'a pas suffi pour les trois.

| Fichier | Mot de passe | Méthode |
|---|---|---|
| patient_report_1.pdf | `123456` | Liste des 100 mots de passe les plus courants |
| patient_report_2.pdf | `password` | Liste des 100 mots de passe les plus courants |
| patient_report_3.pdf | `!@#$%^&` | Wordlist élargie (JTR) après échec de la petite liste |

![Password Cracker - mot de passe trouvé](images/Capture_d_écran_2026-12-01_135017.png)

**Contenu déchiffré des trois rapports :**

![Rapport patient 1 - Sipho Dlamini](images/Capture_d_écran_2026-12-01_134647.png)
![Rapport patient 2 - Priya Reddy](images/Capture_d_écran_2026-12-01_135106.png)
![Rapport patient 3 - Emily Thompson](images/Capture_d_écran_2026-12-01_135630.png)

**Livrable M2 :** trois fichiers déchiffrés — le mot de passe du fichier 3 a exigé une wordlist
plus large là où les deux premiers tombaient avec une liste minuscule.

---

## 🧨 M3 — Exposition de données critique (salaires & actionnaires)

Après déchiffrement des PDF, j'ai inspecté leurs **métadonnées** avec `exiftool`. L'un des rapports
contenait une note interne laissée par l'administrateur système :

```
Author   : j.malik
Comments : DB backup moved to /old before site migration, do not delete
```

![exiftool - métadonnées du rapport 3](images/Capture_d_écran_2026-12-01_135829.png)

En naviguant vers `/old/`, on découvre un **listing de répertoire ouvert** exposant une sauvegarde
complète de la base : `mediroza_db_backup_2019.sql`.

<!-- [Insérer ici ta capture d'écran du répertoire /old/] -->

Le dump SQL expose deux tables confidentielles :

- **`staff`** — nom, poste, département et salaire mensuel pour l'ensemble du personnel.
- **`shareholders`** — nom des actionnaires, pourcentage de parts et classe d'action.

> L'auteur `j.malik` identifié dans les métadonnées correspond à l'administrateur système présent
> dans la table `staff` — un champ de métadonnée oublié relié directement à la fuite.

**Livrable M3 :** preuves documentées de l'exposition + synthèse lisible des données confidentielles.

---

## 📄 M4 — Rapport professionnel

Le rapport complet (résumé exécutif, périmètre & méthodologie, findings avec preuves, évaluation
du risque et remédiation) se trouve dans `/report` :

<!-- [Ajoute ici les liens vers tes fichiers PDF / Word / PowerPoint une fois exportés] -->

### Synthèse des risques

| # | Vulnérabilité | Criticité |
|---|---|---|
| F1 | Énumération d'utilisateurs sur la page de connexion | 🟡 Moyenne |
| F2 | Contournement d'authentification par injection SQL | 🔴 Critique |
| F3 | PDF chiffrés accessibles après le contournement | 🟠 Élevée |
| F4 | Mots de passe PDF faibles, cassables par wordlist | 🟠 Élevée |
| F5 | Métadonnées sensibles laissées dans un PDF patient | 🟡 Moyenne |
| F6 | Répertoire `/old/` oublié avec listing activé | 🔴 Critique |
| F7 | Salaires et données actionnaires exposés en clair | 🔴 Critique |

### Recommandations clés
Requêtes paramétrées (requêtes préparées) · messages d'authentification génériques · stocker les
PDF hors de la racine web avec contrôle d'accès · nettoyer les métadonnées des documents · mots de
passe forts et uniques générés côté serveur · désactiver le directory listing · ne jamais stocker
de sauvegardes de base de données dans un dossier web public.

---

## 🧪 Dépannage — un problème rencontré et sa solution

<!-- Remplace par ta propre expérience de dépannage pendant le lab -->

---

## 👤 Auteur

**Ipéné Cheick Farid BAYILI** — Stage Cybersécurité Networkwalks, Batch B084
`#Networkwalks`
