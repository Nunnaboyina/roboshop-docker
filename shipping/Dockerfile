FROM maven:3.10.2-eclipse-temurin-25 #jdk 25
WORKDIR /app
EXPOSE 8080
COPY /src ./src
COPY pom.xml .
RUN mvn clean package \
    mv target/shipping.jar shipping.jar
CMD ["java", "-jar", "shipping.jar"]