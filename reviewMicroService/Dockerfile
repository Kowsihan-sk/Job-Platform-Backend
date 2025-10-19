# Dockerfile
FROM eclipse-temurin:17-jre-jammy
ARG JAR_FILE=target/*.jar
# copy the built jar produced by Maven into the image
COPY ${JAR_FILE} /app.jar
# expose typical port (optional, does not publish to host)
EXPOSE 8080
# run the jar
ENTRYPOINT ["java","-jar","/app.jar"]