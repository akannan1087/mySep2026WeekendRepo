# Stage 1: Build MyWebApp.war with Maven and JDK 21
FROM maven:3.9-eclipse-temurin-21 AS builder
WORKDIR /app

# Copy pom.xml first to cache Maven dependencies across builds
COPY pom.xml .
RUN mvn dependency:go-offline -B

# Copy source files and package into target/MyWebApp.war
COPY src ./src
RUN mvn clean package -DskipTests -B

# Stage 2: Run on Apache Tomcat 10.1 with JDK 21
FROM tomcat:10.1-jdk21

# Remove default Tomcat root applications
RUN rm -rf /usr/local/tomcat/webapps/*

# Copy MyWebApp.war into Tomcat (ROOT.war serves it at http://localhost:8080/)
COPY --from=builder /app/target/MyWebApp.war /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8080
CMD ["catalina.sh", "run"]

