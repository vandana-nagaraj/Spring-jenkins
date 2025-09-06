FROM openjdk:8-jdk-alpine
EXPOSE 8080
ADD target/*.jar 	HibernateORM.jar
ENTRYPOINT ["java" , "-jar" , "/HibernateORM.jar"]