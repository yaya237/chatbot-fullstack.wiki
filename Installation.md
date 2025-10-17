# ⚙️ Installation et exécution locale

## Prérequis
- Node.js v18+
- Docker & Docker Compose
- AWS CLI configuré
- kubectl configuré pour accéder au cluster

## Étapes pour exécuter localement

```bash
# Cloner le projet
git clone https://github.com/yaya237/chatbot-fullstack.git
cd chatbot-fullstack

# Construire les images Docker
docker compose build

# Lancer les conteneurs
docker compose up -d

# Vérifier les conteneurs actifs
docker ps -a
Vérification
Frontend : http://localhost:3000
Backend : http://localhost:8080
Arrêter les services
docker compose down

---

## **4. Deployment.md**

```markdown
# ☁️ Déploiement complet sur AWS EKS

## 1. Créer le cluster EKS
```bash
eksctl create cluster --name chatbot-cluster --region us-east-1
Vérifier le cluster
kubectl get nodes
kubectl get namespaces