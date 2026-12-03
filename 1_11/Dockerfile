from amazoncorretto:8-jdk
expose 8080

workdir /usr/src/app

copy . .

run ./mvnw package
cmd ["java", "-jar" ,"./target/docker-example-1.1.3.jar"]
