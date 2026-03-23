# Projet de Sécurité - CI/CD & Offensive Web Security

**Membres du groupe :** [Votre Nom ici]

## Partie 1 : Pipeline CI/CD

### 1. URL du dépôt GitHub Public
[Insérez l'URL de votre dépôt ici après avoir poussé le code]

### 2. Capture d'écran du succès de la CI
![CI Pipeline Success]([Chemin vers votre capture d'écran])

### 3. Capture d'écran du succès de la CD
![CD Pipeline Success]([Chemin vers votre capture d'écran])

### 4. Capture d'écran du dépôt Docker Hub
![Docker Hub Repository]([Chemin vers votre capture d'écran])

### 5. Fichiers créés

#### app.py (Flask Web App)
```python
# Contenu de app.py (déjà présent dans le dossier du projet)
```

#### Dockerfile
```dockerfile
# Contenu du Dockerfile (déjà présent dans le dossier du projet)
```

#### .github/workflows/ci.yml
```yaml
# Contenu de ci.yml
```

#### .github/workflows/cd.yml
```yaml
# Contenu de cd.yml
```

---

## Partie 2 : Challenges de Sécurité Web

Le détail des challenges (découverte, payloads, recommandations) se trouve dans le fichier séparé : [CHALLENGES.md](./CHALLENGES.md).

### Résumé des challenges réalisés :
1. **File path traversal** - Null byte bypass
2. **PHP - Filters** - Wrapper LFI
3. **CSRF** - Contournement via changement de méthode
4. **CSRF** - Jeton non lié à la session
5. **CSRF** - Referer bypass via suppression du header
6. **JWT** - Jeton révoqué / Signature compromise
7. **SQL injection** - Error-based extraction
8. **Injection de commande** - Filtre bypass
9. **XSS Stockée** - Vol de cookie
10. **SSTI** - Exploitation de moteur de template
11. **API** - Mass Assignment

---

## Instructions pour l'étudiant
1. **Initialisez Git** dans ce dossier : `git init`
2. **Ajoutez les fichiers** : `git add .`
3. **Committez** : `git commit -m "Initial commit - Security Project"`
4. **Créez un dépôt sur GitHub** et liez-le : `git remote add origin [URL]`
5. **Poussez** : `git push -u origin main`
6. **Vérifiez les Actions** : Allez dans l'onglet "Actions" de votre dépôt GitHub.
7. **Configurez les Secrets** : Dans GitHub Settings > Secrets > Actions, ajoutez `DOCKER_USERNAME` et `DOCKER_PASSWORD`.
8. **Prenez vos captures d'écran** une fois que tout est vert !
