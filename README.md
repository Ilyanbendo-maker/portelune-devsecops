# Coffre Portelune, une chaîne DevSecOps sur AWS

[![Portelune CI](https://github.com/Ilyanbendo-maker/pipeline-devsecops-aws/actions/workflows/ci.yml/badge.svg)](https://github.com/Ilyanbendo-maker/pipeline-devsecops-aws/actions/workflows/ci.yml)

Portelune est une agence de gestion locative fictive. Dans le scénario, la boîte mail d'un agent a été piratée et les pièces justificatives de centaines de candidats ont fuité. Le projet remplace les pièce jointes par un coffre en ligne et construit la chaîne qui le livre sur AWS, du commit à la surveillance en production.

L'application est volontairement petite. Le travail porte sur la chaîne : ce qui est vérifié à chaque étape, ce qui bloque, et comment on prouve qu'un contrôle refuse vraiment ce qu'il doit refuser.

Projet de groupe du module ST2DSO DevSecOps de l'EFREI, décembre 2026 ([équipe et origine du code](#équipe-et-origine)).

**Stack** : Python 3.13, FastAPI, Docker, Terraform, GitHub Actions avec OIDC, Trivy, Checkov, Conftest (Rego). Côté AWS : ECS Fargate, ECR, S3, DynamoDB, Cognito, KMS, Secrets Manager, CloudTrail, Config, Security Hub, Inspector, CloudWatch, EventBridge et SNS.

![Architecture de production : accès des utilisateurs, ECS Fargate, stockage, supervision et alertes](docs/projet/project-architecture.png)

## Les 6 exigences du client

| | Exigence | Réponse | Ce qu'on a observé |
|---|---|---|---|
| E1 | Personne ne met du code en production seul | CI obligatoire et approbation par une autre personne pour fusionner, puis 2e approbation pour déployer | Les 14 PR fusionnées ont toutes été approuvées par quelqu'un d'autre que leur auteur |
| E2 | Aucun secret de production dans le dépôt ni chez un développeur | Aucune clé AWS dans GitHub. 3 rôles pris par OIDC, chacun lié à 1 environnement. Clé de session créée hors de Terraform et lisible par le seul rôle d'exécution ECS | STS répond `AccessDenied` quand un autre environnement demande le rôle de production |
| E3 | Savoir d'où vient la version en production | Image publiée par digest avec son SBOM. Commit, digest, SBOM et run inscrits en étiquettes sur chaque tâche ECS | Étiquettes, dossier de livraison et digest exécuté concordent. Une livraison qui n'a pas pu poser ses étiquettes a échoué |
| E4 | Une CVE critique est corrigée en moins de 72 h | Trivy bloque sur les dépendances et sur l'image, Inspector rescanne l'image publiée, Dependabot propose les mises à jour | L'image Debian 12 a été refusée pour 2 CVE critiques, puis remplacée par Debian 13 |
| E5 | Pas de configuration dangereuse, et une modification manuelle se voit | Checkov, règles Rego et contrôle du plan Terraform exact avant `apply`. Ensuite AWS Config, CloudTrail et un plan quotidien | TLS retiré à la main sur un bucket de test : écart signalé en 2 min 13 s, auteur retrouvé dans CloudTrail |
| E6 | Une attaque est détectée et quelqu'un est prévenu | Un agent qui ouvre le dossier d'un autre reçoit un 404. L'événement est journalisé et déclenche une alarme | Mail d'alerte envoyé moins de 2 minutes après les lectures refusées |

Les traces et les commandes pour rejouer chaque test sont dans [preuves.md](docs/projet/preuves.md).

## Du commit à la production

![Parcours d'un changement : PR, vérifications, approbation, déploiement par rôle OIDC](docs/projet/project-CICD.png)

À chaque PR, la CI lance les tests, `terraform validate`, Checkov, Trivy sur les dépendances verrouillées et 51 règles Rego sur le Dockerfile, les workflows et le Terraform. Ces règles ont leurs propres tests, 44 au total.

Après la fusion, l'image est construite 1 seule fois, scannée, puis poussée dans ECR sous un tag immuable. Une personne approuve la mise en production. Le job de déploiement revérifie le manifeste et le SBOM, calcule le plan Terraform, le passe dans [check-plan.py](scripts/check-plan.py) et applique ce même fichier de plan. Il ne réussit que si tous les conteneurs ECS tournent sur le digest attendu.

Un contrôle qui ne peut pas conclure bloque : un scanner en panne ou un rapport vide fait échouer l'étape. Le workflow [proofs.yml](.github/workflows/proofs.yml) rejoue 3 cas qui doivent être refusés (dépendance vulnérable, bucket mal protégé, rôle de production demandé depuis un autre environnement) et échoue si l'un d'eux passe.

## Limites connues

- L'audit de dérive signale un écart alors que personne n'a modifié la production. L'écart apparaît avec le rôle d'audit et disparaît avec des droits d'administrateur. La cause n'était pas trouvée au moment du relevé, le 9 décembre 2026.
- Le délai de 72 h n'a pas été chronométré sur une vraie CVE.
- L'alarme ne couvre que les lectures. Un agent qui tente de décider sur le dossier d'un autre est refusé et journalisé, sans alerte.
- Une tâche ECS remplacée entre 2 livraisons redémarre sans ses étiquettes.

## Lancer les tests

Il faut [uv](https://docs.astral.sh/uv/) et Terraform 1.17.

```bash
uv sync --locked
uv run --locked pytest -q
uv run --locked ruff check portelune scripts tests
terraform fmt -check -recursive infra
```

Les 10 tests tournent sans compte AWS, avec 2 agents simulés et un stockage en mémoire. Pour déployer, il faut un compte AWS et suivre [exploitation.md](docs/projet/exploitation.md).

## Se repérer dans le dépôt

| Dossier | Contenu |
|---|---|
| [portelune/](portelune) | Application FastAPI : accès par agent, connexion Cognito, dépôt et purge des pièces |
| [infra/platform/](infra/platform) | Socle AWS géré par un administrateur : réseau, ECR, IAM, audit, alertes |
| [infra/production/](infra/production) | Pile déployée par la CI : ECS, S3, DynamoDB, Cognito |
| [.github/](.github) | 4 workflows et les scripts qu'ils appellent |
| [policy/](policy) | Règles Rego et leurs tests |
| [fixtures/](fixtures) | Entrées dangereuses que les contrôles doivent refuser |
| [scripts/](scripts) | Amorçage AWS, réglages GitHub, contrôle du plan Terraform |

La documentation détaille les [menaces](docs/projet/menaces.md), le [catalogue des contrôles](docs/projet/chaine.md), les [5 décisions et leurs compromis](docs/projet/decisions.md) et la [réponse à chaque exigence](docs/projet/objectifs.md). Le [support de soutenance](docs/projet/support-soutenance.pdf) résume le tout en 5 pages.

## Équipe et origine

Ce projet a été fait en groupe (groupe 1). Les commits et les revues d'origine, signés [thmspi](https://github.com/thmspi) et [lefabslab](https://github.com/lefabslab), sont dans le dépôt public [efrei-st2dso/st2dso-2026-projet-groupe-1](https://github.com/efrei-st2dso/st2dso-2026-projet-groupe-1). Le dépôt que vous lisez est une copie de présentation, prise au commit [fd45c3e](https://github.com/efrei-st2dso/st2dso-2026-projet-groupe-1/commit/fd45c3e626d1d31a926cb674cff2b521ac24449a).

Quelques différences avec l'original. Le numéro de compte AWS, une adresse mail et les avatars sont masqués, y compris dans les captures. L'énoncé du cours n'est pas repris. Les jobs qui ont besoin d'AWS ne partent que si la variable `PORTELUNE_AWS_ACCOUNT` est définie, et Dependabot est en pause.
