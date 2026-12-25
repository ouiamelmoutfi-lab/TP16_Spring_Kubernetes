# Lab 16 — Déploiement d’une application Spring Boot sur Kubernetes

Copie de consultation du [projet publié](https://github.com/KOSYSH/spring-kubernetes). Les captures proviennent de la démonstration de ce projet.

## Vérifier et publier l’image

**Figure 01 — Test local de l’image Spring Boot dans VS Code.** L’image 1.0 construite avec Podman démarre et répond sur `/hello`.

![Test local de l’image Spring Boot dans VS Code](captures/l16-01-image.png)

**Figure 02 — Publication sur GitHub Container Registry.** GitHub Actions publie les versions 1.0 et 2.0 sur GHCR. Les images construites localement à partir des mêmes sources sont chargées dans kind pour le déploiement.

![Publication sur GitHub Container Registry](captures/l16-registry.png)

## Déployer et tester l’API

**Figure 03 — Déploiement initial et Service NodePort.** Les manifestes créent un Deployment avec deux Pods prêts et un Service de type NodePort.

![Déploiement initial et Service NodePort](captures/l16-03-deploy.png)

**Figure 04 — Journaux de l’application Spring Boot.** Les journaux des deux Pods permettent de suivre l’initialisation de l’application.

![Journaux de l’application Spring Boot](captures/l16-04-logs.png)

**Figure 05 — Réponse de l’API dans Chrome.** Le Service répond sur `/owners` avec la version 1.0. La redirection locale de port permet d’y accéder depuis Chrome.

![Réponse de l’API dans Chrome](captures/l16-05-api.png)

## Mettre à l’échelle et mettre à jour

**Figure 06 — Changement du nombre de répliques.** Le Deployment passe de deux à cinq répliques, puis revient à deux.

![Changement du nombre de répliques](captures/l16-06-scale.png)

**Figure 07 — Mise à jour progressive vers la version 2.0.** Le rollout Kubernetes remplace progressivement les Pods par ceux de la version 2.0.

![Mise à jour progressive vers la version 2.0](captures/l16-07-update.png)

## Diagnostiquer un échec et revenir à la version précédente

**Figure 08 — Pod bloqué lors du téléchargement de l’image.** L’image inexistante provoque une erreur de téléchargement. L’état du Pod et les événements Kubernetes permettent de repérer l’échec.

![Pod bloqué lors du téléchargement de l’image](captures/l16-08-failure.png)

**Figure 09 — Retour à la dernière version fonctionnelle.** L’état du Deployment revient à deux répliques prêtes sur l’image 2.0. L’historique du rollout conserve les révisions.

![Retour à la dernière version fonctionnelle](captures/l16-09-rollback.png)
