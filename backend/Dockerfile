# ---------------------------------------------------------------
# Image du backend Spring Boot (projet Gestion des Projets)
# Le livrable (jar) est produit par Maven AVANT le build Docker :
#     mvn clean package -DskipTests
# ---------------------------------------------------------------

# Image de base légère (bonne pratique Alpine vue dans l'atelier)
# Java 17 = version définie dans le pom.xml
FROM eclipse-temurin:17-jre-alpine

LABEL maintainer="<ton-pseudo-dockerhub>" \
      description="Backend Spring Boot - Gestion des projets"

# Services nécessaires dans l'image :
#  - tzdata : fuseau horaire correct pour les logs
#  - curl   : utilisé par le HEALTHCHECK
RUN apk add --no-cache tzdata curl \
    && addgroup -S spring && adduser -S spring -G spring

ENV TZ=Africa/Tunis \
    JAVA_OPTS="-Xms256m -Xmx512m"

WORKDIR /app

# Copie du livrable généré par Maven
COPY target/backend-1.0.0.jar app.jar

# On n'exécute pas l'appli en root
USER spring

EXPOSE 8080

# Le conteneur est "healthy" quand l'API répond
HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=5 \
  CMD curl -fs http://localhost:8080/entreprise/all > /dev/null || exit 1

ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar /app/app.jar"]
