# ⚙️ Installation et exécution locale

Cette page explique comment **préparer l’environnement et exécuter le projet chatbot-fullstack en local** pour le développement et les tests.

---

## 1. Prérequis

Avant de commencer, assurez-vous d’avoir installé :

1. **Node.js** v18+  
2. **Docker** et **Docker Compose**  
3. **AWS CLI** configuré (`aws configure`)  
4. **kubectl** configuré (optionnel pour tests locaux liés au cluster)  

💡 Astuce : Vérifiez les versions avec :

```bash
node -v
docker -v
docker compose version
aws --version
kubectl version --client
```
---

## 2. Cloner le projet
Ouvrez un terminal et exécutez :
git clone https://github.com/yaya237/chatbot-fullstack.git
cd chatbot-fullstack
Vérifiez que les dossiers chatbot-frontend et chatbot-backend sont présents.

---

## 3. Construire les images Docker
```bash
docker compose build
```
Cette commande construit les images du frontend et du backend pour l’environnement local.

💡 Astuce : Vous pouvez ajouter l’option --no-cache pour forcer la reconstruction complète :
docker compose build --no-cache

---

## 4. Lancer les conteneurs
```bash
docker compose up -d
```
-d lance les conteneurs en arrière-plan.

### 4.1 Vérifier les conteneurs actifs
```bash
docker ps -a
```
Les conteneurs chatbot-frontend et chatbot-backend doivent apparaître avec le statut Up.

---

## 5. Accéder aux services
Frontend : http://localhost:3000
Backend API : http://localhost:8080

💡 Astuce : Si le port 3000 ou 8080 est déjà utilisé, modifiez le docker-compose.yml pour utiliser d’autres ports.

---

## 6. Arrêter les services
Pour arrêter tous les conteneurs et libérer les ports :
```bash
docker compose down
```
---

## 7. Commandes utiles

| Commande                    | Description                                                      |
|-----------------------------|------------------------------------------------------------------|
| `docker ps -a`              | Liste tous les conteneurs et leur statut                          |
| `docker logs <container>`   | Affiche les logs d’un conteneur                                   |
| `docker compose restart`    | Redémarre les conteneurs définis dans docker-compose              |
| `docker compose down`       | Arrête et supprime les conteneurs, réseaux et volumes associés    |


💡 Astuce : Pour vérifier rapidement que le backend répond correctement :
curl http://localhost:8080/health
Vous devriez obtenir une réponse JSON confirmant que le service est opérationnel.