# 🏗️ Architecture et conception

L’architecture suit un modèle **microservices** :  

- **Frontend (React)** : interface utilisateur et gestion des requêtes API.  
- **Backend (Node.js / Express)** : logique métier et connexion avec les services d’IA.  
- **Infrastructure (AWS EKS)** : orchestration et scalabilité via Kubernetes.  
- **Monitoring (Prometheus & Grafana)** : supervision centralisée.

## 🔹 Diagramme simplifié

Utilisateur → React (Frontend) → Node.js (Backend API) → EKS (Pods & Services)
↓
Grafana / Prometheus


## 🔹 Choix techniques
- *React* pour sa flexibilité et sa rapidité de prototypage.  
- *Node.js* pour la légèreté et l’intégration rapide d’API externes.  
- *Docker + Kubernetes* pour la portabilité et l’élasticité.  
- *AWS EKS* pour bénéficier d’un cluster managé et hautement disponible.  
- *Grafana/Prometheus* pour la visibilité et la réactivité face aux incidents.
