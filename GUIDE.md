# Atelier Docker & Livraison Continue — Guide pas à pas

Toutes les commandes se lancent **dans la VM** (`vagrant up` puis `vagrant ssh`).
Remplace partout `tonpseudo` par ton pseudo Docker Hub.

Arborescence attendue dans ton dépôt :

```
DevOps-AppGestionDesProjets/
├── backend/
│   ├── Dockerfile          <- fourni
│   ├── .dockerignore       <- fourni
│   ├── pom.xml
│   └── src/...
├── frontend/
├── docker-compose.yml      <- fourni
└── Jenkinsfile             <- fourni
```

---

## 1. Prise en main de Docker (commandes de l'atelier)

```bash
docker --version                       # Docker est installé ?
sudo systemctl status docker           # le service tourne ? (q pour quitter)
docker images                          # images locales (SonarQube, Nexus...)
sudo usermod -aG docker vagrant        # utiliser docker sans sudo
newgrp docker

docker run hello-world                 # premier conteneur
docker run -it ubuntu bash             # conteneur interactif (exit pour sortir)
docker run -d --name mon-nginx -p 8081:80 nginx   # arrière-plan + port mapping
docker ps                              # conteneurs en cours
docker ps -a                           # tous les conteneurs
docker stop mon-nginx
docker rm mon-nginx
docker images
docker rmi nginx
```

Dockerfile de test (Alpine) :

```bash
mkdir ~/mon-image && cd ~/mon-image
cat > script.sh <<'EOF'
#!/bin/sh
echo "=========================================="
echo "Bonjour depuis mon conteneur Docker !"
echo "Date : $(date)"
echo "Hostname : $(hostname)"
echo "=========================================="
EOF
cat > Dockerfile <<'EOF'
FROM alpine:3.18
WORKDIR /app
COPY script.sh /app/script.sh
RUN chmod +x /app/script.sh
CMD ["/bin/sh", "/app/script.sh"]
EOF
docker build -t mon-image:1.0 .
docker run mon-image:1.0
```

---

## 2. Construire l'image du backend (Dockerfile)

```bash
cd ~/DevOps-AppGestionDesProjets/backend
mvn clean package -DskipTests          # produit target/backend-1.0.0.jar
ls target/*.jar
docker build -t tonpseudo/gestion-projets-backend:1.0 .
docker images | grep gestion-projets
```

L'image est basée sur `eclipse-temurin:17-jre-alpine` (Java 17 comme le pom). On y ajoute
`curl` (pour le HEALTHCHECK) et `tzdata`, et l'appli tourne avec un utilisateur non-root.

> Si ton jar porte un autre nom, adapte la ligne `COPY target/backend-1.0.0.jar app.jar`.

---

## 3. Télécharger une image MySQL compatible

Le pom utilise `mysql-connector-j` (driver MySQL 8), donc on prend MySQL 8.0 :

```bash
docker pull mysql:8.0
docker images | grep mysql
```

---

## 4. Lancer les deux conteneurs et tester le CRUD

### Option A — à la main (bien pour comprendre)

```bash
docker network create devops-net
docker volume create mysql-data

docker run -d --name mysql-db --network devops-net \
  -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=devops_db \
  -e MYSQL_USER=devops -e MYSQL_PASSWORD=devops123 \
  -v mysql-data:/var/lib/mysql -p 3306:3306 mysql:8.0

# attendre ~20 s que MySQL soit prêt
docker logs mysql-db 2>&1 | grep "ready for connections"

docker run -d --name backend-app --network devops-net -p 8089:8080 \
  -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql-db:3306/devops_db?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true" \
  -e SPRING_DATASOURCE_USERNAME=devops -e SPRING_DATASOURCE_PASSWORD=devops123 \
  tonpseudo/gestion-projets-backend:1.0
```

### Option B — Docker Compose (recommandé, c'est le travail demandé à la fin de l'atelier)

```bash
cd ~/DevOps-AppGestionDesProjets
export DOCKERHUB_USER=tonpseudo
docker compose up -d --build
```

(Si tu as lancé l'option A avant : `docker rm -f mysql-db backend-app` pour libérer les noms.)

### Vérifications

```bash
docker ps                                  # 📸 CAPTURE 1 : mysql-db + backend-app "Up"
docker logs -f backend-app                 # attendre "Started BackendApplication"

# --- CRUD via l'API (port 8089 car Jenkins occupe 8080) ---
curl -X POST http://localhost:8089/entreprise/add \
     -H "Content-Type: application/json" \
     -d '{"nom":"Esprit","adresse":"Ariana"}'
curl http://localhost:8089/entreprise/all
curl -X PUT http://localhost:8089/entreprise/update \
     -H "Content-Type: application/json" \
     -d '{"id":1,"nom":"Esprit UP ASI","adresse":"Ghazela"}'
curl http://localhost:8089/entreprise/get/1
```

Depuis Windows (Postman / navigateur) : `http://192.168.33.10:8089/entreprise/all`

### Inspecter les tables dans le conteneur MySQL

```bash
docker exec -it mysql-db mysql -udevops -pdevops123 devops_db
```
```sql
SHOW TABLES;              -- 📸 CAPTURE 2 : entreprises, equipes, projets, projets_detailles
DESCRIBE entreprises;
SELECT * FROM entreprises;  -- 📸 CAPTURE 3 : les lignes insérées via l'API
exit
```

Alternative graphique : Adminer sur `http://192.168.33.10:8082`
(serveur `mysql-db`, utilisateur `devops`, mot de passe `devops123`, base `devops_db`).

---

## 5. Push de l'image sur Docker Hub

1. Créer un compte sur https://hub.docker.com
2. Account Settings → Personal access tokens → *Generate new token* (Read & Write). Garde-le.

```bash
docker login -u tonpseudo              # coller le token comme mot de passe
docker tag tonpseudo/gestion-projets-backend:1.0 tonpseudo/gestion-projets-backend:latest
docker push tonpseudo/gestion-projets-backend:1.0
docker push tonpseudo/gestion-projets-backend:latest
```

📸 CAPTURE 4 : page du dépôt `tonpseudo/gestion-projets-backend` sur Docker Hub (onglet *Tags*).

---

## 6. Intégration dans le pipeline Jenkins

Préparation (une seule fois, dans la VM) :

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Dans Jenkins (`http://192.168.33.10:8080`) :

1. *Manage Jenkins → Credentials → System → Global → Add Credentials*
   - Kind : **Username with password**
   - Username : ton pseudo Docker Hub, Password : le token
   - ID : **dockerhub-credentials**
2. Dans le `Jenkinsfile`, remplacer `DOCKERHUB_USER` et l'URL Git, puis commit/push.
3. Job *Pipeline* → *Pipeline script from SCM* → ton dépôt → *Script Path* : `Jenkinsfile`.
4. *Build Now*.

Étapes du pipeline : Checkout → Build Maven → Tests → **Build image Docker** → **Push Docker Hub** → Déploiement compose.

📸 CAPTURE 5 : Stage View du pipeline au vert.
📸 CAPTURE 6 : Docker Hub montrant le nouveau tag = numéro du build Jenkins.

> Si tu as lancé compose à la main depuis un autre dossier, fais `docker compose down`
> là-bas avant le build Jenkins, sinon les noms `mysql-db` / `backend-app` sont déjà pris.

---

## Dépannage rapide

| Symptôme | Cause / solution |
|---|---|
| `permission denied ... docker.sock` dans Jenkins | `usermod -aG docker jenkins` puis redémarrer Jenkins |
| `Communications link failure` dans les logs backend | MySQL pas encore prêt ou URL encore en `localhost` → vérifier `SPRING_DATASOURCE_URL` et le réseau |
| `Public Key Retrieval is not allowed` | garder `allowPublicKeyRetrieval=true` dans l'URL |
| `COPY failed: target/backend-1.0.0.jar` | lancer `mvn package` avant `docker build`, vérifier le nom du jar |
| `port is already allocated` | un autre conteneur utilise le port → `docker ps`, puis `docker rm -f <nom>` |
| `denied: requested access to the resource` au push | le nom d'image doit commencer par **ton** pseudo Docker Hub, et `docker login` doit être fait |

## Captures à rendre

1. `docker ps` avec les conteneurs opérationnels
2. `SHOW TABLES;` dans le conteneur MySQL
3. `SELECT * FROM entreprises;` après les appels CRUD
4. Ton dépôt sur Docker Hub avec l'image
5. Pipeline Jenkins réussi (Stage View)
6. Tag poussé par Jenkins sur Docker Hub
