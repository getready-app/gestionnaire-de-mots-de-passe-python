# PyGuard Vault

Gestionnaire de mots de passe pédagogique en ligne de commande. Il chiffre les valeurs enregistrées localement avec Fernet, depuis la bibliothèque Python `cryptography`.

## Fonctionnalités

- Ajouter un mot de passe associé à un service
- Retrouver et déchiffrer un mot de passe enregistré
- Créer automatiquement une clé locale `secret.key`
- Enregistrer les entrées chiffrées dans `passwords.json`

## Stack

- Python 3.12 ou plus récent
- Dépendance : `cryptography`

## Installation et utilisation

Clone le dépôt, puis installe la dépendance :

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

Sous Windows PowerShell, crée l’environnement avec `py -m venv .venv`, puis exécute `.venv/Scripts/python.exe -m pip install -r requirements.txt` et `.venv/Scripts/python.exe main.py`.

Choisis **1** pour enregistrer un identifiant, **2** pour le retrouver et **3** pour quitter. La recherche du service ne distingue pas les majuscules des minuscules.

## Démo et aperçu

PyGuard est un programme local en ligne de commande ; aucune démo hébergée n’est disponible. [Voir sa présentation dans mon portfolio](https://portfolio-mohamed-aiteur.vercel.app/projets/pyguard-vault/).

## Fichiers locaux et limites

- `secret.key` contient la clé qui permet de déchiffrer le coffre.
- `passwords.json` contient les valeurs chiffrées.
- Ces fichiers sont créés dans le dossier courant et ignorés par Git.

La clé n’est pas protégée par un mot de passe principal. La perte ou le remplacement de `secret.key` rend les entrées existantes illisibles. Le programme affiche les mots de passe récupérés dans le terminal et n’inclut pas de verrouillage, de sauvegarde chiffrée ou de vérification de sécurité. Ce projet sert à apprendre la persistance locale et le chiffrement ; ne l’utilise pas comme coffre pour des identifiants réels.

## Auteur

Mohamed Aiteur · [Code source](https://github.com/getready-app/gestionnaire-de-mots-de-passe-python)
