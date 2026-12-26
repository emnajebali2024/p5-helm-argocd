\# TP5 Déploiement d'une application MERN avec Helm et Argo CD



\*\*Module :\*\* DevOps  

\*\*Année universitaire :\*\* 2026–2027  

\*\*Environnement :\*\* Kubernetes avec Docker Desktop  

\*\*Plateforme GitOps :\*\* Argo CD  

\*\*Étudiante :\*\* EMNA JBELI



\---



\## 1. Introduction



Ce TP met en pratique le déploiement et la gestion d'une application conteneurisée dans Kubernetes avec \*\*Helm\*\* et \*\*Argo CD\*\*.



L'application MERN est composée de trois éléments :



\- \*\*MongoDB\*\* : base de données NoSQL.

\- \*\*Server\*\* : backend Node.js et Express.

\- \*\*Client\*\* : frontend React.



Le déploiement est organisé en trois Helm Charts indépendants. Argo CD synchronise les configurations Kubernetes à partir d'un dépôt GitHub, selon le principe GitOps.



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

| Git et GitHub | Versionnement du code |



\## 3. Architecture du projet



```text

p5-helm-argocd/

├── README.md

└── mern-charts/

&#x20;   ├── client/

&#x20;   ├── mongodb/

&#x20;   ├── server/

&#x20;   └── screenshots/

```



Chaque chart contient ses paramètres (`values.yaml`) et ses ressources Kubernetes (dossier `templates`).



\## 4. Validation des Helm Charts



Commandes exécutées depuis le dossier `mern-charts` :



```powershell

helm lint .\\mongodb

helm lint .\\server

helm lint .\\client

helm list -n mern

```



\*\*Résultat :\*\* les trois charts MongoDB, Server et Client ont été validés.



\### Capture 01 — Validation des Helm Charts



!\[Validation des Helm Charts](mern-charts/screenshots/01-helm-charts.png)



\## 5. Déploiement sur Kubernetes



Les composants sont déployés dans le namespace `mern`.



```powershell

kubectl get nodes

kubectl get pods -n mern

kubectl get deployments -n mern

kubectl get services -n mern

```



\*\*Résultat :\*\* les composants de l'application sont déployés dans le cluster.



\### Capture 02 — Pods Kubernetes



!\[Pods Kubernetes](mern-charts/screenshots/02-kubernetes-pods.png)



\## 6. Installation et configuration d'Argo CD



Trois applications ont été créées dans Argo CD à partir du dépôt GitHub :



| Application | Chemin dans le dépôt |

|---|---|

| mongodb | `mern-charts/mongodb` |

| server | `mern-charts/server` |

| client | `mern-charts/client` |



| Paramètre | Valeur |

|---|---|

| Repository | Dépôt GitHub du TP5 |

| Branch | `main` |

| Project | `default` |

| Destination Cluster | `https://kubernetes.default.svc` |

| Namespace | `mern` |

| Sync Policy | Manual |



```powershell

kubectl get applications -n argocd

```



\*\*Résultat :\*\* les trois applications sont `Synced` et `Healthy`.



\### Capture 03 — Applications Argo CD



!\[Applications Argo CD](mern-charts/screenshots/03-argocd-applications.png)



\## 7. Test GitOps : détection d'un changement



Le nombre de replicas du backend a été modifié dans `mern-charts/server/values.yaml`, de `replicaCount: 2` à `replicaCount: 3`.



```powershell

git add .\\server\\values.yaml

git commit -m "test GitOps: scale server replicas to 3"

git push origin main

```



Après actualisation, l'état `OutOfSync` de l'application `server` indique que la configuration dans Git diffère de celle déployée dans Kubernetes.



\### Capture 04 — Détection du changement avant synchronisation



!\[Avant synchronisation](mern-charts/screenshots/04-gitops-before-sync.png)



\## 8. Synchronisation GitOps



Une synchronisation manuelle a été effectuée depuis l'interface Web Argo CD :



1\. Accéder à l'application `server`.

2\. Cliquer sur \*\*Sync\*\*.

3\. Vérifier les ressources à synchroniser.

4\. Confirmer avec \*\*Synchronize\*\*.

5\. Vérifier la réussite de l'opération.



\### Capture 05 — Synchronisation réussie dans Argo CD



!\[Après synchronisation dans Argo CD](mern-charts/screenshots/05-gitops-after-sync-argocd.png)



Vérification depuis PowerShell :



```powershell

kubectl get applications -n argocd

kubectl get deployment server -n mern

```



```text

NAME     READY   UP-TO-DATE   AVAILABLE

server   3/3     3            3

```



\### Capture 06 — Vérification finale depuis Kubernetes



!\[Après synchronisation dans Kubernetes](mern-charts/screenshots/05-gitops-after-sync.png)



\## 9. Accès à l'application MERN avec Traefik



Traefik sert d'Ingress Controller avec le domaine local `mern-app.local`.



```powershell

kubectl port-forward svc/traefik 8888:80 -n traefik

```



Frontend : <http://mern-app.local:8888>



Vérification du frontend et de l'API, dans un second terminal :



```powershell

curl.exe -H "Host: mern-app.local" http://localhost:8888

curl.exe -H "Host: mern-app.local" http://localhost:8888/record

```



\### Capture 07 — Application MERN



!\[Application MERN](mern-charts/screenshots/06-mern-application.png)



\## 10. Résultats obtenus



\- Création et validation de trois Helm Charts indépendants.

\- Déploiement des composants MERN sur Kubernetes.

\- Installation d'Argo CD et connexion au dépôt GitHub.

\- Création de trois applications Argo CD.

\- Détection d'une modification dans Git et synchronisation manuelle.

\- Vérification des replicas du backend.

\- Accès au frontend et à l'API via Traefik.



\## 11. Conclusion



Ce TP a permis de pratiquer la conteneurisation, l'orchestration avec Kubernetes, la gestion des déploiements avec Helm et l'approche GitOps avec Argo CD. Le test sur le nombre de replicas montre comment Argo CD détecte l'écart entre l'état déclaré dans Git et l'état du cluster, puis applique les changements après synchronisation.



\---



\*\*Dépôt GitHub :\*\* \[p5-helm-argocd](https://github.com/emnajebali2024/p5-helm-argocd)

