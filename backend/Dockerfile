
# =============================================================
# Stage 1: Build
# =============================================================

FROM maven:3.9.4-eclipse-temurin-21-alpine AS builder

# Set the working directory inside the container
WORKDIR /app

# Copy the pom.xml file to the working directory
COPY pom.xml ./

# install dependencies to cache them in a layer

Run mvn dependency:go-offline

# Copy the source code to the working directory
COPY src ./src

# Build the application and package it into a JAR file, skipping tests to speed up the build process.

RUN mvn clean package -DskipTests

# =============================================================
# Stage 2: Run
# =============================================================

FROM  eclipse-temurin:21-jre-alpine

# Set the working directory inside the container
WORKDIR /app

# Copy the JAR file from the builder stage to the current stage
COPY --from=builder /app/target/*.jar app.jar

# Expose the port that the application will run on
EXPOSE 8081

# Set the command to run the application when the container starts
CMD ["java", "-jar", "app.jar"]
