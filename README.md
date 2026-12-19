# TP 31 - Spring Boot + RabbitMQ (+ MySQL)

## 1. Lancer l'infra (RabbitMQ + MySQL + phpMyAdmin)
    docker compose up -d
- RabbitMQ UI : http://localhost:15672  (guest / guest)
- phpMyAdmin  : http://localhost:8090
(Si t'as deja RabbitMQ / MySQL en local, saute cette etape.)

## 2. Mini-projet 1 (2 terminaux)
    cd spring-rabbitmq-consumer && mvn spring-boot:run     # port 8223
    cd spring-rabbitmq-producer && mvn spring-boot:run     # port 8123
Test :
    curl -X POST http://localhost:8123/publish -H "Content-Type: application/json" -d '{"message":"je suis oussama de 2ite"}'
Le consumer affiche CustomMessage(...) dans sa console.

## 3. Mini-projet 2 (2 terminaux)
    cd microservices-messaging-consumer && mvn spring-boot:run   # port 8082
    cd microservices-messaging-producer && mvn spring-boot:run   # port 8081
Test :
    curl -X POST http://localhost:8081/api/produce -H "Content-Type: application/json" -d '{"userId":"1","userName":"oussama"}'
Verifier la table `user` dans testdb (phpMyAdmin).

Pre-requis : JDK 17+, Maven. (Boot 3.3.5, donc jakarta.persistence.)
