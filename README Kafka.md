Video - https://www.youtube.com/watch?v=ZJJHm_bd9Zo

video - https://www.youtube.com/watch?v=oDSWNb_a5p8 ye acchi h starting ka hi thoda dekh paya hu, baki dekhna h

### What problem does Kafka solve?

A customer places an order.

1. Save order details in MySQL.
2. Send an order confirmation email.
3. Send an SMS to the customer.
4. Update inventory.
5. Notify the seller.
6. Generate an invoice.
7. Send order information to an analytics service.

**Without Kafka – Synchronous processing**

There are several problems:

- If the email service is down, your order API might fail.
- If SMS takes 5 seconds, the customer waits.
- If thousands of customers place orders simultaneously, your API servers become busy.
- If one operation fails, you need to manage retries.

<br>

### What is Apache Kafka?

[What is Apache Kafka and Why It Matters for Streaming Systems | by Muaaz | Data Science Collective | Mar, 2026 | Medium](https://images.openai.com/static-rsc-4/xNvsyo54yrdIh4XS59jahoG4Dhiwe6ILc4mMqCI5EgovNn2pecW4GxCRkAZ82D9_hMM0qlEMpbT0v3RPq0aEXRqbLydodpgjqOvDBPkpPsEjXAELODffZxQp1E5vdZl6KRi_hZYCQmqSXu9416xC4SfY0yCu4rArthA41y24b98?purpose=inline)

Apache Kafka is a distributed event streaming platform.


Now the flow becomes:

1. Customer places an order.
2. Order Service saves the order in the database.
3. Order Service publishes an event to Kafka.
4. Kafka stores that event.
5. The API responds to the customer.
6. Other services independently consume that event and perform their tasks.

This is called **event-driven architecture**.

<br>

### Understand Kafka with a real-life example

Imagine a restaurant.

There are three people:

- Waiter
- Kitchen
- Chef

The customer places an order with the waiter.

The waiter writes the order on a ticket and puts it on a board.

The chef checks the board and prepares the food.

The waiter doesn't need to stand in the kitchen and wait for the chef to finish cooking before accepting the next customer's order.

Let's map this to Kafka:

| Restaurant     | Kafka              |
| -------------- | ------------------ |
| Waiter         | Producer           |
| Order ticket   | Message/Event      |
| Order board    | Kafka              |
| Board section  | Topic              |
| Chef           | Consumer           |
| Preparing food | Processing message |

This analogy will help you understand most Kafka concepts.

<br>

> ### Important Kafka terminology

### A. Producer

A producer is an application that sends messages to Kafka.

Example:

Your Node.js Order Service creates an order.

It publishes an event:

```json
{
  "event": "ORDER_CREATED",
  "orderId": 101,
  "userId": 501,
  "totalAmount": 2500
}
```

<br>

### B. Consumer

A consumer is an application that reads messages from Kafka and processes them.

For example:

- Email Service reads the event and sends an email.
- SMS Service reads the event and sends an SMS.
- Inventory Service reads the event and updates stock.

<br>

### C. Topic

A topic is a `logical category` where Kafka stores messages.

Think of a `topic as a separate notice board`.

For example:

| Topic             | Messages stored           |
| ----------------- | ------------------------- |
| order-created     | New order events          |
| payment-completed | Successful payment events |
| order-cancelled   | Cancelled order events    |
| user-registered   | New user events           |

Your Order Service publishes a message to the `order-created` topic.

Your Email Service subscribes to that topic.

<br>

### D. Broker

A `broker` is a `Kafka server` that `stores and serves messages`.

`Imagine` `Kafka` as a `notice board system`.

If `one notice board becomes full` or unavailable, you can `have multiple boards working together`.

Kafka brokers form a cluster.

[Apache Kafka vs. RabbitMQ: Comparing architectures, capabilities, and use cases](https://images.openai.com/static-rsc-4/aN9Cyv8z5JY2Q6w9jMTTJVS1HdGAQiqxZqTMDqhIs4rEmdfSNeD79McB0RzF86SZLRpSDV9bl6LebtZUph36aRk12q5UAO770AFg-dzGDGcB7Y1wdCIkgIkz-VpgjDEFlfIPFumxQg3GL906703fZvp7U5lBEsm2mZj0b_PdHDc?purpose=inline)


For example:

- Broker 1
- Broker 2
- Broker 3

Together, they form a Kafka cluster.

A Kafka cluster can contain multiple brokers for scalability and fault tolerance.

**Remember:** Broker = A Kafka server.

<br>

### E. Partition

Imagine you have one topic called `order-created`.

Now, suppose 10 lakh customers place orders.

If all messages are handled by one partition, processing can become a bottleneck.

Kafka solves this using partitions.

A topic can be divided into multiple partitions.

[Kafka Topics, Partitions, and Brokers: Core Architecture | Conduktor](https://images.openai.com/static-rsc-4/s1rNvxnUeLI-esV4tBQGbbomCeJBVA_yAYUHWM2E6lwgrHstxPUxjLQl1UknMbF2nSoIbldCDUIPp9j0MIGSajcXuHIY2R21wX6vCuoGsRj8BUA2plqJn2kh66jlFwldV13M5i54FsR1Flqs8OuN4O2CqwlVr4RggwOdzDz8Q5E?purpose=inline)

For example:

Topic: `order-created`

- Partition 0
- Partition 1
- Partition 2

Messages are distributed across these partitions.

Why?

Because multiple consumers can process different partitions in parallel.

For example:

- Consumer 1 processes Partition 0.
- Consumer 2 processes Partition 1.
- Consumer 3 processes Partition 2.

This increases processing capacity.

**Important:** Messages inside an individual partition are ordered. Kafka does not guarantee a single global order across all partitions.

<br>

### F. Offset

An offset is the position or index of a message inside a partition.

For example:

```
**Topic: order-created**
**Partition 0**

0 Offset -> Order 101

1 Offset -> Order 102

2 Offset -> Order 103

3 Offset -> Order 104

4 Offset -> Order 105
```

Suppose your consumer has successfully processed messages up to offset 2.

It can remember its progress by committing offset 2.

When it starts again, it can continue from the next message according to its committed offset and configuration.

**Remember:** Offset = Message position inside a partition.

<br>

### G. Consumer Group

Imagine you have an Email Service that needs to process 10 lakh orders.

Instead of running only one consumer, you run three instances.

All three consumers belong to the same consumer group.

[Scale Kafka Consumers on Demand: A Practical Guide to Autoscaling in Real-Time Systems | by Vinodbokare | Medium](https://images.openai.com/static-rsc-4/NV1fOIGtgV_Dn2mxRwJeZT9zWEKgx6ep--LchJM4Gx440kROMCjMnTwsDSjLXlCh3BxrShJ2f7dBqAqS-WFserNapmxB0Tz-yJm7JVujD3t_UVKbECLmVhjTN5aFM81Qkn0i66m_mHpNGuMSskLyOsYjziHe3SYDYrKXD4B-kf4?purpose=inline)


Example:

Topic: `order-created`

Partitions:

- Partition 0
- Partition 1
- Partition 2

Consumer group: `email-service-group`

Consumers:

- Consumer 1 → Partition 0
- Consumer 2 → Partition 1
- Consumer 3 → Partition 2

Kafka distributes partitions among consumers in the group.

**Important rules:**

1. Within one consumer group, a partition is assigned to only one consumer at a time.
2. Multiple consumer groups can independently read the same topic.
3. You cannot gain more parallelism within a consumer group than the number of partitions.

For example:

If you have 3 partitions and 5 consumers in the same group, only 3 consumers can actively receive partition assignments. The other 2 remain idle.

<br>

> ### How multiple services receive the same message?

This is a common interview question.

Suppose the `order-created` topic receives this message:

```json
{
  "orderId": 101,
  "userId": 501,
  "amount": 2500
}
```

You have three services:

- Email Service
- SMS Service
- Inventory Service

Should all three services receive the message?

**Yes!**

But they should use separate consumer groups.

Each consumer group maintains its own progress.

This means the Email Service can process an event independently of the SMS Service.

**Remember this difference:**

- Same consumer group = Consumers share the work.
- Different consumer groups = Each group receives its own copy of the event stream.

<br>

> ### What happens if a consumer is down?

Let's consider a real scenario.

Your Order Service successfully publishes an event to Kafka.

But your Email Service is down because of a server issue.

What happens?

Kafka retains the message according to the topic's retention configuration.

When your Email Service comes back online, it can consume the pending message, provided it is still within retention and its consumer offset allows it to read it.

This is one of Kafka's biggest advantages.

Your Order Service doesn't need to keep retrying the email API itself.

<br>

> ### Does Kafka delete messages after consumption?

No, not necessarily.

This is an important difference between Kafka and traditional message queues.

Kafka generally retains messages based on configured retention policies, such as:

- Time-based retention (for example, 7 days).
- Size-based retention.

Even if a consumer has read a message, Kafka doesn't automatically delete it just because it was consumed.

Different consumer groups can read the same message independently.

For example:

- Email Service reads Order 101.
- Analytics Service can also read Order 101.
- Inventory Service can also read Order 101.

All independently.

Kafka also supports log compaction, which is another retention strategy that keeps the latest value for each key.

<br>

> ### How does Kafka guarantee message delivery?

You should understand three delivery semantics.

| Type          | Meaning                                                                                             |
| ------------- | --------------------------------------------------------------------------------------------------- |
| At-most-once  | Message may be lost, but is not redelivered due to processing retry.                                |
| At-least-once | Message can be delivered more than once.                                                            |
| Exactly-once  | Processing can be coordinated to avoid duplicate effects within supported transactional boundaries. |

Let's understand `at-least-once`.

Suppose:

1. Consumer receives Order 101.
2. Consumer processes the order.
3. Consumer crashes before committing its offset.
4. Consumer restarts.
5. Kafka delivers Order 101 again.

`Now the same order may be processed twice`.

This is why **idempotency** is very important when working with Kafka.

For example, before processing a payment event, check whether that payment has already been processed.

```javascript
const payment = await Payment.findOne({
  transactionId: message.transactionId
});

if (payment?.status === "COMPLETED") {
  return;
}

// Process payment
```

In a real implementation, you should also use database constraints and atomic transactions to prevent concurrent duplicate processing.

<br>

> ### How to implement Kafka in Node.js?

First we run kafka image through docker and have its IP address. Then we create the below node js project separately

We'll use a popular Node.js Kafka library called `kafkajs`.

Install it:

```bash
npm install kafkajs
```

We'll create two applications:

1. Producer – Order Service.
2. Consumer – Email Service.

**Producer code:**

```javascript
const { Kafka } = require("kafkajs");

const kafka = new Kafka({
  clientId: "order-service",
  brokers: ["localhost:9092"]
});

const producer = kafka.producer();

async function createOrder() {
  await producer.connect();

  const order = {
    orderId: 101,
    userId: 501,
    amount: 2500
  };

  await producer.send({
    topic: "order-created",
    messages: [
      {
        key: String(order.orderId),
        value: JSON.stringify(order)
      }
    ]
  });

  console.log("Order event published");
}

createOrder();
```

Here:

- `clientId`: Identifies your application.
- `brokers`: Kafka broker addresses.
- `producer()`: Creates a producer.
- `topic`: Topic where you want to publish.
- `key`: Message key, often used for partition selection.
- `value`: Actual message data.

**Consumer code:**

```javascript
const { Kafka } = require("kafkajs");

const kafka = new Kafka({
  clientId: "email-service",
  brokers: ["localhost:9092"]
});

const consumer = kafka.consumer({
  groupId: "email-service-group"
});

async function startConsumer() {
  await consumer.connect();

  await consumer.subscribe({
    topic: "order-created",
    fromBeginning: false
  });

  await consumer.run({
    eachMessage: async ({ topic, partition, message }) => {
      const order = JSON.parse(message.value.toString());

      console.log("Received order:", order);

      // Send confirmation email here
    }
  });
}

startConsumer();
```

Now your Email Service receives the events published by the Order Service.

In production, also handle graceful shutdown, retries, failures, idempotency and proper error monitoring.

<br>

> ### What is a Kafka message key?

You might have noticed this:

```javascript
key: String(order.orderId)
```

Why do we pass a key?

Kafka uses the message key (with its partitioning strategy) to determine which partition should receive the message.

Imagine a customer places five orders:

| Order ID | User ID |
| -------- | ------- |
| 101      | 501     |
| 102      | 501     |
| 103      | 501     |
| 104      | 502     |
| 105      | 502     |

If you use `userId` as the message key, messages for the same user generally go to the same partition (assuming the same partitioning strategy and partition count).

This helps preserve ordering for events belonging to that user.

For example, you might want to ensure that a customer's order events are processed in sequence.

<br>

**Notes**

- Kafka is both the pub/sub and queue. We can use the consumer group to act like both.Single group will be queue and when we have multiple group then it will be pub/sub
- We run the server of kafka in local, we pull the image of kafka and run it
- In node js, using the kafka we use the library kafka js

![alt text](image-10.png)


1 consumer can consume multiple partition

1 partition can be consumed by 1 consume.

eg 1 partition 1 consumer - balanced
    2 partition 1 consumer - 1 consumer consume both partition
    2 partition 2 consumer - each consumer get 1 partition
    2 partition 3 consumer - each consumer get 1 partition and 3rd consumer will be idol


We have the group balancing on group level