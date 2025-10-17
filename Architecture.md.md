# 🏗️ Architecture & Conception

## 1. Vue d’ensemble

Le projet **chatbot-fullstack** repose sur une architecture **fullstack microservices**, orchestrée sur **Kubernetes (EKS)** et supervisée avec **Prometheus et Grafana**.

Utilisateur → React (Frontend) → Node.js (Backend API) → Kubernetes (EKS)
↓
Prometheus / Grafana


---

## 2. Composants du projet

| Couche          | Technologie         | Rôle |
|-----------------|------------------|------|
| Frontend        | React + Axios    | Interface utilisateur, appels API vers le backend |
| Backend         | Node.js + Express | API REST, logique métier, intégration des services IA |
| Container       | Docker           | Conteneurisation pour portabilité et isolation |
| Orchestration   | Kubernetes (EKS) | Gestion des pods, services, load balancers et scalabilité |
| IaC             | Terraform + Ansible | Déploiement automatisé et reproductible |
| CI/CD           | GitLab CI/CD     | Build, test et déploiement automatisés |
| Monitoring      | Prometheus + Grafana | Collecte des métriques, dashboards interactifs et alerting |

---

## 3. Communication entre composants

- **Frontend → Backend** : appels via variable d’environnement `REACT_APP_BACKEND_URL`  
- **Backend → Services IA** : appels API pour générer les réponses du chatbot  
- **Monitoring** : Prometheus scrappe les métriques Kubernetes, Grafana les affiche sur les dashboards

---

## 4. Choix techniques et justification

- **React** : rapide pour prototyper des interfaces modernes et réactives  
- **Node.js** : léger, rapide et facile à connecter à des APIs externes  
- **Docker + Kubernetes** : portabilité, isolation et scalabilité des services  
- **AWS EKS** : cluster managé avec haute disponibilité et simplicité de maintenance  
- **Prometheus / Grafana** : observabilité, alerting et dashboards interactifs  

---

## 5. Diagramme simplifié

```text
+----------------+       +----------------+       +-----------------+
|                |       |                |       |                 |
|   Utilisateur  +------>+   Frontend     +------>+   Backend API   |
|  (Browser)     |       |   React        |       |  Node.js/Express|
+----------------+       +----------------+       +-----------------+
                                                |
                                                v
                                       +-----------------+
                                       | Prometheus /    |
                                       | Grafana         |
                                       +-----------------+
```text
---


💡 Astuces
Namespace Kubernetes : utilisez dev / prod pour séparer les environnements
Labels et Annotations : permettent de gérer les services, les pods et les règles de monitoring de manière fine
CI/CD + Monitoring : les métriques et logs doivent être visibles immédiatement après le déploiement

