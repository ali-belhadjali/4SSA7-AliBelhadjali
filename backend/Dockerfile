# API Spring Boot : le .jar est produit avant par "mvn clean package" (étape Build de Jenkins)
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
