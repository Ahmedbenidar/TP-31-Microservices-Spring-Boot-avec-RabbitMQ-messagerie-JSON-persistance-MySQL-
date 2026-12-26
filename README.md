# TP 31 — Microservices Spring Boot avec RabbitMQ (messagerie JSON + persistance MySQL)


## Mini-projet 1 — messagerie JSON (exchange topic)

![Mini-projet 1](screenshots/01-mini-projet1-json.png)

## Mini-projet 2 — messagerie + persistance MySQL (exchange direct)

`user.exchange` (direct, `user.routingkey`) → `user.queue` → `ConsumerService` qui enregistre chaque
`User` en base (`ddl-auto: update`) et trace `persisted ...` / `User recieved: ...`.

![Mini-projet 2](screenshots/02-mini-projet2-mysql.png)

## Architecture

```mermaid
flowchart LR
    P1["producer-json :8123<br/>POST /publish"] --> X1["2ite_micro_message_exchange<br/>topic"]
    X1 -->|message_routingKey| Q1["2ite_micro_message_queue"]
    Q1 --> C1["consumer-json :8223<br/>@RabbitListener"]
    P2["messaging-producer :8081<br/>POST /api/produce"] --> X2["user.exchange<br/>direct"]
    X2 -->|user.routingkey| Q2["user.queue"]
    Q2 --> C2["messaging-consumer<br/>@RabbitListener"] --> DB[("MySQL testdb<br/>table user")]
```

## Projets

| Projet | Port | Contenu |
|---|---|---|
| `producer-json` | 8123 | `MQConfig` (Queue/TopicExchange/Binding + `Jackson2JsonMessageConverter`), `CustomMessage`, `MessagePublisher` (`/publish`) |
| `consumer-json` | 8223 | mêmes `MQConfig`/`CustomMessage`, `MessageListener`, `/received` (liste des messages reçus) |
| `messaging-producer` | 8081 | `application.yml` (exchange `user.exchange`, routingkey `user.routingkey`), `RabbitMQConfig`, `ProducerService`, `ProducerController` (`/api/produce`) |
| `messaging-consumer` | 8080 | `RabbitMQConfig` (direct exchange + queue durable), entité `User` JPA, `UserRepository`, `ConsumerService`, `/users` |

## Configuration clé

```yaml
# messaging-producer / messaging-consumer (application.yml)
spring:
  rabbitmq:
    host: localhost
    username: guest
    password: guest
    port: 5672
    exchange: user.exchange
    queue: user.queue            # consumer
    routingkey: user.routingkey
```

```java
@RabbitListener(queues = "${spring.rabbitmq.queue}")
public void receivedMessage(User user) {
    User saved = userRepository.save(user);
    logger.info("persisted {}", saved);
    logger.info("User recieved: {}", user);
}
```

Le TP rappelle que **15672** est le port de l'interface web (management) : le port AMQP des applications est **5672**.

## Exécution

```bash
# Infrastructure (RabbitMQ management + MySQL)
docker run -d --name rabbit-server -p 5672:5672 -p 15672:15672 rabbitmq:3-management
docker run -d --name mysql -p 3306:3306 -e MYSQL_DATABASE=testdb \
  -e MYSQL_USER=bookuser -e MYSQL_PASSWORD=bookpass mysql:8.0

# Build
for d in producer-json consumer-json messaging-producer messaging-consumer; do (cd $d && mvn -q clean package -DskipTests); done

# Lancement (4 terminaux)
java -jar producer-json/target/producer-json.jar            # 8123
java -jar consumer-json/target/consumer-json.jar            # 8223
java -jar messaging-producer/target/messaging-producer.jar  # 8081
java -jar messaging-consumer/target/messaging-consumer.jar  # 8080
```

Les captures ont été prises avec ces applications lancées contre `tp31-rabbit` (AMQP **5673**, management **15673**)
et `tp31-mysql` (MySQL **3312**, base `testdb`) — voir `run-local.md` pour les overrides en ligne de commande.


