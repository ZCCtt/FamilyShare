# 构建阶段
FROM maven:3.8-eclipse-temurin-17 AS builder
WORKDIR /app
COPY . .
RUN mvn clean package -DskipTests

# 运行阶段
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/family-share-server.jar app.jar
EXPOSE 3000
ENTRYPOINT ["java", "-jar", "app.jar"]