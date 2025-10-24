#Stage 1: this is to build the application (v2)(v3)
FROM maven:3.8.6-openjdk-11 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests
#Stage 2: this is to run the application
FROM openjdk:11-jre-slim
WORKDIR /app
COPY --from=build /app/target/demo-1.0.0.jar .
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]
