# Tutorial 8 - Publisher

## Answers

### a. How much data will the publisher program send to the message broker in one run?

The publisher program sends **5 messages** to the message broker in one execution.

This can be seen from the five calls to:

```rust
p.publish_event(...)
````

Each message contains a `UserCreatedEventMessage` object with:

* `user_id`
* `user_name`

The messages sent are:

1. Amir
2. Budi
3. Cica
4. Dira
5. Emir

Therefore, every time the publisher program runs, it publishes five user-created event messages to the `user_created` queue/topic in RabbitMQ.

---

### b. The URL `amqp://guest:guest@localhost:5672` is the same as in the subscriber program, what does it mean?

The identical URL means that both the publisher and subscriber are connected to the same RabbitMQ server using the same protocol, username, password, host, and port.

Explanation of each part:

```text
amqp://guest:guest@localhost:5672
```

* `amqp://` → protocol used for communication (AMQP)
* first `guest` → username for RabbitMQ login
* second `guest` → password for the username
* `localhost` → RabbitMQ server is running on the same computer
* `5672` → default AMQP port used by RabbitMQ

Because both applications use the same broker address, the publisher can send messages that the subscriber can receive.

