# 🏗️ Architecture et conception

## 1. Vue globale
Le projet repose sur un **chatbot fullstack** :

Utilisateur → React (Frontend) → Node.js (Backend API) → Kubernetes (EKS)
↓
Prometheus / Grafana

### Composants
| Couche | Technologie | Description |
|--------|------------|-------------|
| Frontend | React + Axios | Interface utilisateur et appels API |
| Backend | Node.js + Express | API REST pour logique métier et IA |
| Container | Docker | Conteneurisation du frontend et backend |
| Orchestration | Kubernetes (EKS) | Gestion des pods, services et LoadBalancers |
| Infrastructure as Code | Terraform / Ansible | Déploiement automatisé et reproductible |
| CI/CD | GitLab CI/CD | Build, test et déploiement automatisés |
| Monitoring | Prometheus + Grafana | Supervision et alerting |

### Choix techniques
- **React** : flexibilité et rapidité de développement
- **Node.js** : légèreté et intégration facile d’API externes
- **Docker + Kubernetes** : portabilité et scalabilité
- **AWS EKS** : cluster managé, haute disponibilité
- **Prometheus/Grafana** : observabilité et détection proactive des anomalies

### Communication entre composants
- Le frontend appelle le backend via `REACT_APP_BACKEND_URL`.
- Le backend communique avec les services IA (OpenAI API ou autres) pour traiter les messages.
- Prometheus scrappe les métriques Kubernetes, Grafana les affiche.
