# 🧠 Introduction au projet

## 1. Vision générale

Le projet **chatbot-fullstack** est un projet personnel visant à développer un **chatbot intelligent fullstack**.  
L’objectif est de concevoir une application complète et **scalable**, intégrant **développement, déploiement et supervision**, tout en appliquant les bonnes pratiques **DevOps et Cloud**.

Ce projet sert de **laboratoire pratique** pour approfondir les compétences suivantes :

- **Développement fullstack** : React pour le frontend, Node.js pour le backend.  
- **DevOps & Cloud** : Kubernetes (EKS), Terraform, Ansible, CI/CD.  
- **Sécurité et observabilité** : gestion des secrets, monitoring avec Prometheus et Grafana.

---

## 2. Objectifs pédagogiques et techniques

1. **Maîtriser le cycle de vie complet d’une application** :
   - Développement local → Tests → Build → Déploiement → Monitoring
2. **Approfondir les compétences DevOps & Cloud** :
   - Infrastructure as Code (Terraform)  
   - Déploiement automatisé (Ansible)  
   - Orchestration de conteneurs (Kubernetes)  
   - Monitoring et alerting (Prometheus + Grafana)
3. **Sécurité et bonnes pratiques** :
   - Gestion des variables sensibles  
   - Rôles IAM restrictifs  
   - Vérification des images Docker et pipeline sécurisé

---

## 3. Technologies utilisées

| Composant           | Technologie / Outil             |
|--------------------|--------------------------------|
| Frontend           | React + Axios                  |
| Backend            | Node.js + Express              |
| Containerisation   | Docker                         |
| Orchestration      | Kubernetes (AWS EKS)           |
| Infrastructure as Code | Terraform + Ansible          |
| CI/CD              | GitLab CI/CD                   |
| Monitoring         | Prometheus + Grafana           |
| Cloud              | AWS (EKS, IAM, VPC, LoadBalancer) |

---

## 💡 Astuce

> Ce projet est conçu pour être **reproductible de zéro** : toute l’infrastructure est définie via Terraform, et le déploiement automatisé via Ansible.  
> Cela permet de **comparer différents environnements cloud**, tester les évolutions et sécuriser le pipeline de bout en bout.
