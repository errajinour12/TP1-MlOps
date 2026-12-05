# Réponses aux questions

## Partie 1 : Dépôts et branches

**1. Quelle est la différence entre un dépôt local et un dépôt distant ?**

Le dépôt local est sur mon PC. Le dépôt distant est sur un serveur comme GitHub, et il sert à partager le travail et à en garder une copie.

**2. Pourquoi créer `develop` plutôt que développer directement sur `main` ?**

Parce que `main` doit rester stable. On travaille et on teste sur `develop`, comme ça une erreur ne casse pas directement la version stable.

**3. Quel est le rôle de `git push -u origin develop` ?**

Cette commande envoie la branche `develop` sur GitHub. Le `-u` lie ma branche locale à la branche distante, donc après je peux écrire seulement `git push`.

## Partie 2 : Variables, secrets et environnement

**1. Pourquoi `F1_GATE_THRESHOLD` est-il une variable ordinaire ?**

Parce que ce n'est pas une information secrète. C'est juste le seuil du F1, et on peut le voir et le changer facilement.

**2. Pourquoi une clé d'accès SSH ou un token réel doit-il être stocké comme secret ?**

Parce qu'il donne accès à un serveur ou à un compte. Si quelqu'un le voit, il peut l'utiliser. Le secret permet de le cacher.

**3. Quelle différence existe-t-il entre une branche Git et un environnement de déploiement ?**

Une branche sert à travailler sur une version du code. Un environnement, comme `staging`, c'est l'endroit où on livre l'application.

## Partie 3 : Pipeline CI/CD

**1. Pourquoi faut-il se positionner sur `develop` avant de commiter le workflow ?**

Parce que `develop` est la branche d'intégration. On teste le workflow là avant de le mettre sur `main`.

**2. Pourquoi le job `cd` n'est-il pas exécuté sur une branche `feature/*` ?**

Parce que sa condition demande un push sur `main`. Une branche `feature/*` contient un travail pas encore prêt à être livré.

**3. Quel est le rôle de `needs: ci` ?**

Il dit que le job `ml_validation` doit attendre le job `ci`. Si `ci` échoue, `ml_validation` ne s'exécute pas.

**4. Quelle différence existe-t-il entre le cache pip et les artefacts ML ?**

Le cache pip garde les paquets téléchargés pour aller plus vite. Les artefacts ML sont les résultats du pipeline, comme le modèle et les métriques.

**5. Que se passe-t-il si le F1-score est inférieur au seuil de validation ?**

Le Quality Gate échoue, donc le job `ml_validation` échoue et le `cd` ne s'exécute pas.

**6. Pourquoi le workflow applique-t-il davantage de contrôles sur `release/*` que sur `feature/*` ?**

Parce que `release/*` prépare une version qui va être livrée, donc il faut aussi vérifier le modèle. Sur `feature/*`, on veut juste un test rapide du code.

**7. Pourquoi faut-il réintégrer les éventuelles corrections de release dans `develop` ?**

Pour ne pas perdre les corrections. Sinon, les mêmes erreurs peuvent revenir dans la prochaine version.

**8. Comment ajouter une approbation manuelle avant une livraison en production ?**

On crée un environnement `production` dans Settings → Environments, on active `Required reviewers` et on choisit la personne qui approuve. Ensuite on ajoute `environment: production` dans le job de livraison.
