FROM maven:3.9.9-eclipse-temurin-21

WORKDIR /app
COPY . .

RUN mvn -B -e -DskipTests clean package \
    && cp target/*.jar /app/app.jar

EXPOSE 8080
ENTRYPOINT ["java","-jar","/app/app.jar"]