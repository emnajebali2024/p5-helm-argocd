\# TP5 — Déploiement d'une application MERN avec Helm et Argo CD



\*\*Module :\*\* DevOps  

\*\*Année universitaire :\*\* 2026–2027  

\*\*Environnement :\*\* Kubernetes avec Docker Desktop  

\*\*Plateforme GitOps :\*\* Argo CD  

\*\*Étudiante :\*\* EMNA JBELI



\---



\## 1. Introduction



Ce TP a pour objectif de mettre en pratique le déploiement et la gestion d'une application conteneurisée dans un environnement Kubernetes en utilisant \*\*Helm\*\* et \*\*Argo CD\*\*.



Le projet consiste à déployer une application MERN composée de trois composants principaux :



\- \*\*MongoDB\*\* : système de gestion de base de données NoSQL.

\- \*\*Server\*\* : backend développé avec Node.js et Express.

\- \*\*Client\*\* : frontend développé avec React.



Le déploiement est organisé avec trois Helm Charts indépendants. Argo CD assure la synchronisation des configurations Kubernetes à partir d'un dépôt GitHub, selon le principe GitOps.



\## 2. Technologies utilisées



| Technologie | Utilisation |

|---|---|

| Docker | Conteneurisation |

| Kubernetes | Orchestration des conteneurs |

| Helm | Gestion des déploiements Kubernetes |

| Argo CD | Déploiement GitOps |

| MongoDB | Base de données NoSQL |

| Node.js | Environnement backend |

| Express.js | API REST |

| React | Interface frontend |

| Traefik | Ingress Controller |

| Git et GitHub | Gestion du code source et versionnement |



\## 3. Architecture du projet



Le projet est organisé autour de trois Helm Charts indépendants :



```text

p5-helm-argocd/

│

├── README.md

│

└── mern-charts/

&#x20;   │

&#x20;   ├── mongodb/

&#x20;   │   ├── Chart.yaml

&#x20;   │   ├── values.yaml

&#x20;   │   └── templates/

&#x20;   │

&#x20;   ├── server/

&#x20;   │   ├── Chart.yaml

&#x20;   │   ├── values.yaml

&#x20;   │   └── templates/

&#x20;   │

&#x20;   ├── client/

&#x20;   │   ├── Chart.yaml

&#x20;   │   ├── values.yaml

&#x20;   │   └── templates/

&#x20;   │

&#x20;   └── screenshots/

```



Chaque chart contient ses propres paramètres (`values.yaml`) et ses ressources Kubernetes dans le dossier `templates`.



\## 4. Validation des Helm Charts



La commande `helm lint` permet de vérifier la structure et la validité des Helm Charts.



\*\*Commandes exécutées :\*\*



```powershell

helm lint .\\mongodb

helm lint .\\server

helm lint .\\client

```



\*\*Vérification des releases Helm :\*\*



```powershell

helm list -n mern

```



\*\*Résultat :\*\* les trois charts MongoDB, Server et Client ont été validés.



\### Capture 01 — Validation des Helm Charts



!\[Validation des Helm Charts](https://raw.githubusercontent.com/emnajebali2024/p5-helm-argocd/main/mern-charts/screenshots/01-helm-charts.png)



\## 5. Déploiement sur Kubernetes



Les composants de l'application MERN sont déployés dans le cluster Kubernetes, dans le namespace `mern`.



\*\*Commandes de vérification :\*\*



```powershell

kubectl get nodes

kubectl get pods -n mern

kubectl get deployments -n mern

kubectl get services -n mern

```



Ces commandes permettent de vérifier l'état des nœuds, des Pods, des Deployments et des Services Kubernetes.



\*\*Résultat :\*\* les composants de l'application sont déployés dans le cluster.



\### Capture 02 — Pods Kubernetes



!\[Vérification des Pods Kubernetes](https://raw.githubusercontent.com/emnajebali2024/p5-helm-argocd/main/mern-charts/screenshots/02-kubernetes-pods.png)



\## 6. Installation et configuration d'Argo CD



Argo CD est utilisé pour gérer les applications Kubernetes selon le principe GitOps.



Trois applications ont été créées dans Argo CD à partir du dépôt GitHub :



| Application | Chemin dans le dépôt |

|---|---|

| mongodb | `mern-charts/mongodb` |

| server | `mern-charts/server` |

| client | `mern-charts/client` |



\*\*Configuration principale :\*\*



| Paramètre | Valeur |

|---|---|

| Repository | Dépôt GitHub du TP5 |

| Branch | `main` |

| Project | `default` |

| Destination Cluster | `https://kubernetes.default.svc` |

| Namespace | `mern` |

| Sync Policy | Manual |



\*\*Vérification des applications :\*\*



```powershell

kubectl get applications -n argocd

```



\*\*Résultat :\*\* les trois applications sont synchronisées et leur état de santé est `Healthy`.



\### Capture 03 — Applications Argo CD



!\[Applications Argo CD](https://raw.githubusercontent.com/emnajebali2024/p5-helm-argocd/main/mern-charts/screenshots/03-argocd-applications.png)



\## 7. Test GitOps : détection d'un changement



Un test GitOps a été réalisé afin de vérifier la détection automatique des changements effectués dans le dépôt GitHub.



Le nombre de replicas du backend a été modifié dans :



`mern-charts/server/values.yaml`



\*\*Configuration initiale :\*\*



```yaml

replicaCount: 2

```



\*\*Nouvelle configuration :\*\*



```yaml

replicaCount: 3

```



La modification a ensuite été enregistrée et envoyée sur GitHub :



```powershell

git add .\\server\\values.yaml

git commit -m "test GitOps: scale server replicas to 3"

git push origin main

```



Après actualisation de l'application `server` dans Argo CD, l'état `OutOfSync` indique que la configuration présente dans Git est différente de celle déployée dans Kubernetes.



\### Capture 04 — Détection du changement avant synchronisation



!\[GitOps Before Sync](https://raw.githubusercontent.com/emnajebali2024/p5-helm-argocd/main/mern-charts/screenshots/04-gitops-before-sync.png)



\## 8. Synchronisation GitOps



Après la détection du changement, une synchronisation manuelle a été effectuée depuis l'interface Web Argo CD.



\*\*Étapes réalisées :\*\*



1\. Accéder à l'application `server`.

2\. Cliquer sur \*\*Sync\*\*.

3\. Vérifier les ressources à synchroniser.

4\. Confirmer avec \*\*Synchronize\*\*.

5\. Vérifier la réussite de l'opération.



Après synchronisation, les trois applications atteignent l'état `Synced` et `Healthy`.



\### Capture 05 — Synchronisation réussie dans Argo CD



!\[GitOps After Sync - Argo CD](https://raw.githubusercontent.com/emnajebali2024/p5-helm-argocd/main/mern-charts/screenshots/05-gitops-after-sync-argocd.png)



\*\*Vérification depuis PowerShell :\*\*



```powershell

kubectl get applications -n argocd

kubectl get deployment server -n mern

```



\*\*Résultat obtenu pour le backend :\*\*



```text

NAME     READY   UP-TO-DATE   AVAILABLE

server   3/3     3            3

```



Les trois replicas du backend sont disponibles.



\### Capture 06 — Vérification finale depuis Kubernetes



!\[GitOps After Sync - Kubernetes](https://raw.githubusercontent.com/emnajebali2024/p5-helm-argocd/main/mern-charts/screenshots/05-gitops-after-sync.png)



\## 9. Accès à l'application MERN avec Traefik



Traefik est utilisé comme Ingress Controller afin de permettre l'accès à l'application depuis le navigateur.



Le domaine local configuré est :



`mern-app.local`



Un port-forward permet d'exposer le service Traefik localement :



```powershell

kubectl port-forward svc/traefik 8888:80 -n traefik

```



L'application frontend est accessible à l'adresse suivante :



\*\*http://mern-app.local:8888\*\*



\*\*Vérification du frontend :\*\*



```powershell

curl.exe -H "Host: mern-app.local" http://localhost:8888

```



\*\*Vérification de l'API REST :\*\*



```powershell

curl.exe -H "Host: mern-app.local" http://localhost:8888/record

```



Les tests HTTP ont confirmé que le frontend React et la route API `/record` sont accessibles.



\### Capture 07 — Application MERN



!\[Application MERN](https://raw.githubusercontent.com/emnajebali2024/p5-helm-argocd/main/mern-charts/screenshots/06-mern-application.png)



\## 10. Résultats obtenus



Les objectifs principaux du TP ont été réalisés :



\- Création de trois Helm Charts indépendants.

\- Validation des charts avec `helm lint`.

\- Déploiement des composants MERN sur Kubernetes.

\- Installation et configuration d'Argo CD.

\- Connexion du dépôt GitHub à Argo CD.

\- Création de trois applications Argo CD.

\- Détection d'une modification de configuration dans Git.

\- Synchronisation manuelle des changements avec Kubernetes.

\- Vérification des replicas du backend.

\- Accès au frontend et à l'API à travers Traefik.



\## 11. Conclusion



Ce TP a permis de mettre en pratique plusieurs concepts fondamentaux du DevOps : la conteneurisation, l'orchestration avec Kubernetes, la gestion des déploiements avec Helm et l'approche GitOps avec Argo CD.



Le test de modification du nombre de replicas a notamment permis de comprendre comment Argo CD détecte les différences entre l'état déclaré dans Git et l'état réel du cluster, puis applique les changements après synchronisation.



Ce travail a ainsi permis de comprendre l'intérêt de GitOps pour assurer une gestion cohérente, traçable et reproductible des déploiements Kubernetes.



\---



\## Dépôt GitHub



\*\*Repository :\*\* \[p5-helm-argocd](https://github.com/emnajebali2024/p5-helm-argocd)



