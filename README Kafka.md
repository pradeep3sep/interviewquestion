Video - https://www.youtube.com/watch?v=ZJJHm_bd9Zo

video - https://www.youtube.com/watch?v=oDSWNb_a5p8 ye acchi h starting ka hi thoda dekh paya hu, baki dekhna h

### When we needed the Kafka

issue - multiple sync calls then user needs to wait till all gets completed. We face tight coupling, slow request completion of anyone can slow as whole, any service gets failed

**In simple words:**Kafka acts as a middleman between different applications so they can communicate without depending directly on each other.


Kafka is designed for distributed high throughput systems.

DB like Postgresql has low throughput, while kafka has high throughput

Since throughput of kafa is very high then why don't we use it as DB, the issue is that storage of kafka is low

In kafka, we have the `topic` inside it we have created the partition. We have the `producer` and the `consumer`.

So instead of adding million times data in DB which can crash it, we store the million time data in kafka and make some service which take kafta data at regular interval of time and update in bulk in DB

Kafka is both the pub/sub and queue. We can use the consumer group to act like both.Single group will be queue and when we have multiple group then it will be pub/sub

We run the server of kafka in local, we pull the image of kafka and run it

In node js, using the kafka we use the library kafka js

**Why is Kafka so fast?**
A. Sequential disk writes\
B. Partitions (Parallel Processing)

![alt text](image-10.png)

**Brokers**
- Receive messages from Producers (push), deliver messages to Consumers (pull)
- Responsible for persisting the messages for some time
- Relatively lightweight - mostly just handling TCP connections and keeping open file handles to the queue files


**Topics**
Topics are queues. They are logical collections of partitions (the physical files). A broker contains some of the partitions for a topic eg like orders topic, rider topic

We divide the topic and create the partition in it, which can be anything like partioning based on location



1 consumer can consume multiple partition

1 partition can be consumed by 1 consume.

eg 1 partition 1 consumer - balanced
    2 partition 1 consumer - 1 consumer consume both partition
    2 partition 2 consumer - each consumer get 1 partition
    2 partition 3 consumer - each consumer get 1 partition and 3rd consumer will be idol


We have the group balancing on group level

<br>

### How we implement kafka

1. Run the kafka image separtely on docker. Install the kafkajs package
2. In node js project we use the below code. For setup of kafka architecture use admin.js. To produce use the producer and to consume use the consumer js file

client.js
```js
const { Kafka } = require("kafkajs");

exports.kafka = new Kafka({
  clientId: "my-app",
  brokers: ["<PRIVATE_IP>:9092"],
});
```

admin.js
```js
const { kafka } = require("./client");

async function init() {
  const admin = kafka.admin();
  console.log("Admin connecting...");
  admin.connect();
  console.log("Adming Connection Success...");

  console.log("Creating Topic [rider-updates]");
  await admin.createTopics({
    topics: [
      {
        topic: "rider-updates",
        numPartitions: 2,
      },
    ],
  });
  console.log("Topic Created Success [rider-updates]");

  console.log("Disconnecting Admin..");
  await admin.disconnect();
}

init();
```

producer.js
```js
const { kafka } = require("./client");
const readline = require("readline");

const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
});

async function init() {
  const producer = kafka.producer();

  console.log("Connecting Producer");
  await producer.connect();
  console.log("Producer Connected Successfully");

  rl.setPrompt("> ");
  rl.prompt();

  rl.on("line", async function (line) {
    const [riderName, location] = line.split(" ");
    await producer.send({
      topic: "rider-updates",
      messages: [
        {
          partition: location.toLowerCase() === "north" ? 0 : 1,
          key: "location-update",
          value: JSON.stringify({ name: riderName, location }),
        },
      ],
    });
  }).on("close", async () => {
    await producer.disconnect();
  });
}

init();
```

consumer.js
```js
const { kafka } = require("./client");
const group = process.argv[2];

async function init() {
  const consumer = kafka.consumer({ groupId: group });
  await consumer.connect();

  await consumer.subscribe({ topics: ["rider-updates"], fromBeginning: true });

  await consumer.run({
    eachMessage: async ({ topic, partition, message, heartbeat, pause }) => {
      console.log(
        `${group}: [${topic}]: PART:${partition}:`,
        message.value.toString()
      );
    },
  });
}

init();
```