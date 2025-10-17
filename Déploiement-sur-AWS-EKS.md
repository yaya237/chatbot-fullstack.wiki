Backend :
kubectl apply -f backend-deployment.yaml
Frontend :
kubectl apply -f frontend-deployment.yaml
Vérifier les pods et services
kubectl get pods
kubectl get svc
3. Accès aux services
Frontend : [AWS LoadBalancer URL](http://a01010dc1bc444dd6b4c1f39877570d5-1461664018.us-east-1.elb.amazonaws.com/)
Backend : [API Backend URL](http://aa8ce2e1ead214341a15bdeca2e4a7e0-1116609328.us-east-1.elb.amazonaws.com:8080/)
Grafana : [Monitoring Dashboard](http://a6dd1ee38fca04f28a243ea93acd91fd-1926250368.us-east-1.elb.amazonaws.com/)
4. Bonnes pratiques
Déploiement par environnement (dev / prod)
Utilisation de labels et namespaces Kubernetes
Gestion IAM Roles pour restreindre l’accès
Mise à jour des images Docker via GitLab CI/CD

---

## **5. CICD_Monitoring.md**

```markdown
# 🔄 CI/CD & Monitoring

## CI/CD GitLab
- Automatisation du build et du déploiement :
```yaml
stages:
  - build
  - deploy

build:
  script:
    - docker build -t chatbot-frontend ./chatbot-frontend
    - docker build -t chatbot-backend ./chatbot-backend

deploy:
  script:
    - kubectl apply -f frontend-deployment.yaml
    - kubectl apply -f backend-deployment.yaml
Variables sensibles gérées via GitLab CI/CD Variables
Pipeline déclenché à chaque push sur main