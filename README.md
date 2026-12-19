# Producer

One of the services of the Kafka producer/consumer demo. To run it together with Kafka, Redis and the other services,
clone it next to [kafka-producer-consumer-integration](https://github.com/gaganichake/kafka-producer-consumer-integration) and follow that repo's README.

## Features

- **REST ingestion:** `POST /api/v1/messages` takes a JSON reservation.
- **Schema validation:** each payload is checked against `src/main/resources/reservation.json` (JSON Schema). Invalid
  payloads get a `400` response and are not published.
- **Ordered, keyed publishing:** each message uses its `eventId` as the record key, so all reservations for one event go
  to the same partition, in order.
- **Exactly-once production:** the producer uses idempotence, `acks=all`, `max.in.flight.requests.per.connection=1` and
  Kafka transactions (`KafkaTemplate.executeInTransaction`) with a unique transactional ID prefix per instance.
- **Avro model:** `reservation.avsc` is compiled into `demo.kafka.models.Reservation` at build time.
  `POST /api/v1/messages`
  accepts Avro JSON or binary single-record payloads with `application/avro`, converts them to JSON, validates them, and
  publishes them.

## Build and run

```bash
./gradlew build                # compile and run the tests
./gradlew bootRun              # run locally (needs Kafka; see the integration repo)
./build-docker-image.sh        # build the kafka-producer:latest image (linux/amd64)
```

## Tests

| Test                                            | What it covers                                                                               |
|-------------------------------------------------|----------------------------------------------------------------------------------------------|
| `.../MessageControllerTest`            | Controller unit test with a mocked `MessageProducer`                                         |
| `.../KafkaProducerConfigTest`          | Producer configuration                                                                       |
| `.../MessageControllerRestAssuredTest` | HTTP-level test of the producer on a random port; needs the Compose brokers running          |
