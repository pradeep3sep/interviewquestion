```
https://nodejs.org/learn/asynchronous-work/event-loop-timers-and-nexttick?utm_source=chatgpt.com
```

Visit above url for details of Event loop

**Note:**
- We have the pre and post method in model schema of mongodb
- Node.js Code Conversion: High-Level code to Machine Code
- We can use the zod validation of the payload. first we define the schema through zod and then validate it
- Instaed of making functions in the utils, We can also make function in the model or schema file. So the function related to that schema to be available in the file.
- Avoid complex `Regular Expression`, it blocks main thread

<br>
<br>

> ### What is the Difference Between NoSQL & RDBMS?

**SQL (MySQL, PostgreSQL)** - Data is stored in tables. We define schemas, columns, data types, primary keys, foreign keys, and relationships.

**NoSQL (MongoDB, DynamoDB)** - Data is stored in documents, key-value pairs, or other non-relational structures. Schema flexibility depends on the database.

<br>

| Feature          | RDBMS                                                    | NoSQL                                  |
| ---------------- | -------------------------------------------------------- | -------------------------------------- |
| Data structure   | Tables                                                   | Documents, key-value, etc.             |
| Schema           | Generally predefined                                     | Often flexible                         |
| Relationships    | Foreign keys, JOINs                                      | Embedding, references, etc.            |
| Transactions     | Strong ACID support                                      | Depends on database; many support ACID |
| Scaling          | Traditionally vertical; also supports horizontal scaling | Often designed for horizontal scaling  |
| Examples         | MySQL, PostgreSQL                                        | MongoDB, DynamoDB, Cassandra           |
| Data consistency | Strong consistency commonly used                         | Depends on database and configuration  |
| Query language   | SQL                                                      | Database-specific query mechanisms     |


<br>

#### Practical example: E-commerce application

Let's say we are building an e-commerce application.

We have two entities:

- Users
- Orders

**Using MySQL (RDBMS)**

Users table:

| id | name  | email            |
| -- | ----- | ---------------- |
| 1  | Rahul | rahul\@gmail.com |
| 2  | Amit  | amit\@gmail.com  |

Orders table:

| id  | user_id | amount |
| --- | ------- | ------ |
| 101 | 1       | 2000   |
| 102 | 1       | 3000   |
| 103 | 2       | 1500   |

Here, `user_id` is a foreign key referencing the Users table.

To get a user's orders, we can use JOIN:

```sql
SELECT
    users.name,
    orders.amount
FROM users
JOIN orders
    ON users.id = orders.user_id;
```

<br>

**Using MongoDB (NoSQL)**

We can store user information and their orders as embedded documents.

```js
{
  _id: 1,
  name: "Rahul",
  email: "rahul@gmail.com",
  orders: [
    {
      orderId: 101,
      amount: 2000
    },
    {
      orderId: 102,
      amount: 3000
    }
  ]
}
```

**Important:** MongoDB also supports relationships through references and `$lookup`. It is not limited to embedded documents.

<br>

> ### When will you choose SQL?

**1. Strong data consistency is required**

<details>

Suppose a user transfers ₹10,000 from Account A to Account B.

Two operations must happen:

1. Deduct ₹10,000 from Account A.
2. Add ₹10,000 to Account B.

Both operations should succeed or fail together.

We can achieve this using SQL transactions (ACID properties).

```sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 10000
WHERE id = 1;

UPDATE accounts
SET balance = balance + 10000
WHERE id = 2;

COMMIT;
```

If something fails, we perform `ROLLBACK`.

</details>

<br>

**2. When data has relationships**

<details>

Consider these entities:

- Users
- Orders
- Products
- Order Items
- Payments

An order belongs to a user, and an order can contain multiple products.

We can establish relationships using foreign keys.

```sql
CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    total_amount DECIMAL(10,2),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

**Why SQL?** Because relational databases provide foreign keys, joins, constraints, and referential integrity.
</details>

<br>

**3. When complex queries are required**

When an application requires complex reporting, aggregations, filtering, and joining multiple tables, SQL is generally a good choice.

<details>

**Example: E-commerce analytics**

Suppose the business wants:

- Total revenue per month.
- Top 10 selling products.
- Total orders per customer.
- Monthly sales growth.
- Customers who haven't purchased in the last 3 months.

SQL provides powerful querying capabilities using:

- JOIN
- GROUP BY
- HAVING
- Subqueries
- CTEs
- Window functions

</details>

<br>

**4. When schema and data integrity are important**

<details>

When your application has a well-defined data structure and strict validation requirements at the database level, SQL is useful.

For example:

- Email should be unique.
- Order amount cannot be negative.
- User ID must reference an existing user.
- Required fields should not be NULL.

SQL supports constraints such as:

- PRIMARY KEY
- FOREIGN KEY
- UNIQUE
- NOT NULL
- CHECK

These constraints protect data integrity even if application-level validation is bypassed.
</details>

<br>

> ### When will you choose NoSQL?

I would choose NoSQL when:

**1. Data structure changes frequently**

<details>

For example, consider a product catalog.

A mobile phone might have:

```js
{
  name: "iPhone",
  brand: "Apple",
  specifications: {
    ram: "8GB",
    storage: "256GB"
  }
}
```

A clothing product might have:

```js
{
  name: "T-Shirt",
  brand: "Nike",
  specifications: {
    size: "L",
    color: "Black",
    material: "Cotton"
  }
}
```

Both products have different attributes. MongoDB can handle this naturally.
</details>

**2. When you need high read/write throughput**

When your application performs a huge number of read and write operations, certain NoSQL databases can provide high throughput.

<details>

For example:

Examples:
- Gaming applications.
- Real-time analytics.
- IoT applications.
- User activity tracking.
- Clickstream data.

</details>

**3. When you need horizontal scalability**

<details>

Suppose your application is growing rapidly.

Initially:
- 10,000 users
- 1 lakh records
After some time:
- 10 million users
- Billions of records

</details>

#### Real-world scenario: What would you choose?

| Application            | My choice                              | Reason                                                       |
| ---------------------- | -------------------------------------- | ------------------------------------------------------------ |
| Banking system         | MySQL                                  | Strong transactional consistency                             |
| Employee management    | MySQL                                  | Structured and relational data                               |
| E-commerce orders      | MySQL                                  | Relationships and transactions                               |
| Product catalog        | MongoDB                                | Flexible product attributes                                  |
| Logging system         | Elasticsearch / NoSQL-oriented storage | Search and large-scale ingestion                             |
| User activity tracking | MongoDB / Cassandra                    | High-volume event data                                       |
| Social media feed      | Depends on architecture                | Different storage systems optimize different access patterns |


<br>
<br>

> ### What is the difference between concurrency and parallelism?

**Concurrency and Parallelism are two ways of executing multiple tasks, but the key difference is how those tasks are executed.**

- **Concurrency:** Multiple tasks make progress during `overlapping periods`, but they don't necessarily execute at the exact same time.
- **Parallelism:** Multiple tasks `execute at the exact same time`, typically using multiple CPU cores.

Let's understand this with examples, especially from a Node.js perspective.

#### 1. Concurrency

Imagine you are a chef preparing three dishes:

1. You put rice on the stove.
2. While rice is cooking, you start chopping vegetables.
3. While vegetables are cooking, you prepare the next dish.

You are handling multiple tasks by switching between them rather than completing one task entirely before starting another.

This is concurrency.

<br>

**Technical example:**

Suppose your Node.js server receives three API requests:

- Request A: Fetch user details from MySQL.
- Request B: Fetch products from MongoDB.
- Request C: Call an external payment API.

Node.js can initiate all three I/O operations without waiting for one to finish before starting the next.

While one operation is waiting for a database response, Node.js can handle other work.

This is concurrency.

<br>

#### 2. Parallelism

Now imagine you have three chefs working in the same kitchen.

- Chef 1 prepares rice.
- Chef 2 chops vegetables.
- Chef 3 prepares dessert.

All three chefs work at exactly the same time.

This is parallelism.


**Technical example:**

Suppose you have a CPU-intensive operation, such as processing a large image.

You divide the image into three chunks:

- Worker 1 processes chunk 1.
- Worker 2 processes chunk 2.
- Worker 3 processes chunk 3.

If these workers execute on separate CPU cores, the processing happens in parallel.

In Node.js, you can achieve this using:

- Worker Threads
- Child Processes
- Cluster (multiple Node.js processes)

<br>

#### 3. Concurrency vs Parallelism

| Feature         | Concurrency                                           | Parallelism                           |
| --------------- | ----------------------------------------------------- | ------------------------------------- |
| Meaning         | Multiple tasks make progress over overlapping periods | Multiple tasks execute simultaneously |
| Execution       | Interleaved execution is possible                     | Simultaneous execution                |
| CPU cores       | Can work on a single core                             | Typically multiple cores              |
| Main goal       | Efficient task management                             | Faster execution                      |
| Best suited for | I/O-intensive operations                              | CPU-intensive operations              |
| Node.js example | Async/await, Promises, Event Loop                     | Worker Threads, Child Processes       |

<br>

#### 4. How does this work in Node.js?

```js
console.log("Task 1");

setTimeout(() => {
    console.log("Task 2");
}, 1000);

console.log("Task 3");
```

Output:

```
Task 1
Task 3
Task 2
```

**Why?**

1. Node.js executes Task 1.
2. It schedules the timer and continues without blocking.
3. It executes Task 3.
4. Once the timer expires, its callback is executed through the event loop.

This `demonstrates concurrency`, not parallel execution of JavaScript callbacks.

<br>

**However, Node.js can achieve parallelism using Worker Threads.**

For example:

```js
const { Worker } = require("worker_threads");

const worker = new Worker("./worker.js");

worker.on("message", (result) => {
    console.log("Result:", result);
});
```

The worker executes JavaScript on a separate thread, allowing CPU-intensive work to run independently of the main JavaScript thread.

<br>
<br>

> ### SOLID Principle

**SOLID principles** are five object-oriented design principles that help developers write clean, maintainable, reusable, scalable, and loosely coupled code.

<br>

#### 1. Single Responsibility Principle (SRP)

**Definition:** A class or module should have only one responsibility.

Imagine you have a UserController that handles:

- Creating users.
- Validating user data.
- Saving users in MySQL.
- Sending welcome emails.

This is not a good design because the controller has multiple responsibilities.

<details>

**Bad approach:**

```js
class UserController {
  async createUser(data) {
    // Validate user
    // Save user in database
    // Send welcome email
  }
}
```

**Better approach:**

```js
class UserValidator {
  validate(data) {
    // Validate user data
  }
}

class UserRepository {
  async save(data) {
    // Save user in MySQL
  }
}

class EmailService {
  async sendWelcomeEmail(user) {
    // Send welcome email
  }
}

class UserController {
  async createUser(data) {
    // Coordinate the operation
  }
}
```

Now each class has a specific responsibility.

</details>

<br>

#### 2. Open/Closed Principle (OCP)

**Definition:** A class should be open for extension but closed for modification.

Suppose you have a payment system supporting different payment methods.

<details>

**Bad approach:**

```js
function processPayment(type, amount) {
  if (type === "UPI") {
    // UPI payment
  } else if (type === "CARD") {
    // Card payment
  } else if (type === "PAYPAL") {
    // PayPal payment
  }
}
```

Whenever you introduce a new payment method, you have to modify the existing function.

**Better approach:**

```js
class UPIPayment {
  pay(amount) {
    console.log("UPI payment:", amount);
  }
}

class CardPayment {
  pay(amount) {
    console.log("Card payment:", amount);
  }
}

class PayPalPayment {
  pay(amount) {
    console.log("PayPal payment:", amount);
  }
}

function processPayment(paymentMethod, amount) {
  paymentMethod.pay(amount);
}
```

Now you can introduce a new payment class without modifying `processPayment()`.

</details>

<br>

#### 3. Liskov Substitution Principle (LSP)

**Definition:** A child class should be replaceable by its parent class without changing the correctness of the application.

<details>

Consider a basic example:

```js
class Bird {
  fly() {
    console.log("Bird is flying");
  }
}

class Sparrow extends Bird {
  fly() {
    console.log("Sparrow is flying");
  }
}

class Penguin extends Bird {
  fly() {
    throw new Error("Penguins cannot fly");
  }
}
```

Here, Penguin extends Bird, but it cannot satisfy the behavior expected from Bird.

If some code expects every Bird to fly, Penguin breaks that expectation.

**Better approach:**

```js
class Bird {
  eat() {
    console.log("Bird is eating");
  }
}

class FlyingBird extends Bird {
  fly() {
    console.log("Bird is flying");
  }
}

class Sparrow extends FlyingBird {}

class Penguin extends Bird {}
```

Now only birds that can fly inherit from `FlyingBird`.

</details>

<br>

#### 4. Interface Segregation Principle (ISP)

**Definition:** Don't force a class to implement methods that it doesn't need.

<details>

JavaScript doesn't have traditional interfaces like TypeScript, Java, or C#, but we can understand this principle through an example.

Imagine:

```js
class Worker {
  work() {}
  eat() {}
  sleep() {}
}
```

Now imagine a Robot class implementing Worker.

```js
class Robot extends Worker {
  work() {}

  eat() {
    throw new Error("Robot cannot eat");
  }

  sleep() {
    throw new Error("Robot cannot sleep");
  }
}
```

This is a poor design.

**Better approach:**

Separate responsibilities into smaller interfaces (or contracts):

```js
class HumanWorker {
  work() {}
  eat() {}
  sleep() {}
}

class RobotWorker {
  work() {}
}
```

In TypeScript, we can express this more accurately using interfaces:

```js
interface Workable {
  work(): void;
}

interface Eatable {
  eat(): void;
}

interface Sleepable {
  sleep(): void;
}

class Robot implements Workable {
  work() {}
}

class Human implements Workable, Eatable, Sleepable {
  work() {}
  eat() {}
  sleep() {}
}
```

</details>

<br>

#### 5. Dependency Inversion Principle (DIP)

**Definition:** High-level modules should not depend directly on low-level modules. Both should depend on abstractions.

<details>

Consider an application where OrderService directly depends on MySQL.

**Bad approach:**

```js
class MySQLDatabase {
  save(data) {
    console.log("Saving to MySQL");
  }
}

class OrderService {
  constructor() {
    this.database = new MySQLDatabase();
  }

  createOrder(order) {
    this.database.save(order);
  }
}
```

Problem: If tomorrow you want to switch from MySQL to MongoDB, you need to modify OrderService.

**Better approach:**

```js
class OrderService {
  constructor(database) {
    this.database = database;
  }

  createOrder(order) {
    this.database.save(order);
  }
}

class MySQLDatabase {
  save(data) {
    console.log("Saving to MySQL");
  }
}

class MongoDatabase {
  save(data) {
    console.log("Saving to MongoDB");
  }
}

// Dependency injection
const orderService = new OrderService(
  new MySQLDatabase()
);
```

Now OrderService doesn't know whether the implementation is MySQL or MongoDB.

You can inject either implementation.

**Interview explanation:** DIP reduces tight coupling and makes applications easier to test, extend, and maintain.

</details>

<br>
<br>

> ### Starting a server using Node.js

```js
const http = require('http');

const server = http.createServer((req, res) => {
    res.writeHead(200, {
        'Content-Type': 'text/plain'
    });

    res.end('Hello from Node.js server');
});

server.listen(3000, () => {
    console.log('Server running on port 3000');
});
```


<br>
<br>

> ### Starting a server using Express.js

```js
const express = require('express');

const app = express();

app.get('/', (req, res) => {
    res.send('Hello from Express server');
});

app.listen(3000, () => {
    console.log('Express server running on port 3000');
});
```

<br>
<br>


> ### How does express handles the request coming to the server

When a client (browser, frontend application, Postman, etc.) sends an HTTP request to a Node.js server running Express, Express processes the request through a series of steps.

#### Execution order

If frontend calls `GET /api/users/10`, the execution is:

```
Incoming request
      ↓
Node.js HTTP server receives request
      ↓
express.json()
      ↓
Logger middleware
      ↓
Authentication middleware
      ↓
Route matching: GET /api/users/:id
      ↓
Route handler / Controller
      ↓
Database or service call
      ↓
res.status(200).json(user)
      ↓
Response sent back to frontend
```

<br>
<br>

> ### What is node js
- Node is neither a language nor a framework
- It is a runtime environment for executing JS code on the server side
- JS is high level language while express is its framework
- Node.js is a JavaScript runtime environment built on Chrome's **V8 engine**.
- It allows JavaScript to run outside the browser, making it a powerful tool for various applications beyond web development.


#### Architecture Diagram
```
┌──────────────────────────────────────────────────────────────┐
│                         NODE.JS                              │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │               JavaScript Application                    │  │
│  │                  (Express / Node.js)                    │  │
│  └───────────────────────────┬────────────────────────────┘  │
│                              │                               │
│  ┌───────────────────────────▼────────────────────────────┐  │
│  │                    Node.js Runtime                     │  │
│  │                                                        │  │
│  │  ┌──────────────────────┐  ┌────────────────────────┐  │  │
│  │  │      Main V8         │  │     Worker Threads     │  │  │
│  │  │                      │  │                        │  │  │
│  │  │  Main Thread         │  │  Worker Thread 1       │  │  │
│  │  │  Call Stack           │  │  Worker Thread 2       │  │  │
│  │  │  Event Loop           │  │  Own V8 Isolates       │  │  │
│  │  │  Executes JS          │  │  Executes JS           │  │  │
│  │  └──────────┬───────────┘  └────────────────────────┘  │  │
│  │             │                                          │  │
│  │  ┌──────────▼───────────────────────────────────────┐  │  │
│  │  │              Node.js Core APIs                   │  │  │
│  │  └──────────────────────────┬───────────────────────┘  │  │
│  │                             │                          │  │
│  │  ┌──────────────────────────▼───────────────────────┐  │  │
│  │  │                    LIBUV                        │  │  │
│  │  │                                                  │  │  │
│  │  │  ┌──────────────────┐  ┌──────────────────────┐  │  │
│  │  │  │   Event Loop     │  │   Thread Pool        │  │  │
│  │  │  │                  │  │                      │  │  │
│  │  │  │  Timers          │  │  File System I/O     │  │  │
│  │  │  │  Poll            │  │  Crypto Operations   │  │  │
│  │  │  │  Check           │  │  DNS Lookup          │  │  │
│  │  │  └──────────────────┘  └──────────────────────┘  │  │
│  │  └──────────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
└──────────────────────────────────────────────────────────────┘
                              │
                   ┌──────────▼───────────┐
                   │  Operating System    │
                   └──────────────────────┘
```
<br>

### Below is more detailed structiure of node
![alt text](nodeWithLib.jpeg)

<br>

### How Node.js is a runtime environment on the server side, what is V8

- Browsers execute the JS on the clinet and similarly node js executes on the server side
- V8 is the JS engine

- **Runtime Environment:** Primarily focuses on providing the necessary infrastructure for **code execution**, including services like memory management and I/O operations. eg Node js

- **Framework:** Primarily focuses on **simplifying the development process** by offering a structured set of tools, libraries, and best practices. eg express js

<br>

> ### What are the 7 Main Features of Node.js?

1. **Single Threaded**
2. **Asynchronous**
3. **Event-Driven**
4. **V8 JavaScript Engine**
5. **Cross-Platform**
6. **NPM (Node Package Manager)**
7. **Real-Time Capabilities**

<br>

> ### Core Modules in node .js

- **stream**: Facilitates event-based data stream processing.
- **path**: Aids in file path string manipulation.
- **os**: Provides system-related utility functions. Example: os.freemem(), os.totalmem().
- **fs**: Offers extensive file system capabilities. Commonly used methods include fs.readFile() and fs.writeFile().
- **http/https**: Implements web server and client. Example: http.createServer().
- **url**: Parses and formats URL strings, especially beneficial in web applications and server operations.
- **crypto**: Encompasses cryptographic operations. Common methods include crypto.createHash() and crypto.createHmac().

- **util**: General utility functions primarily used for debugging. Example: util.inspect().
- **net**: Facilitates low-level networking tasks. Example: net.createServer().
- **dgram**: Delivers UDP Datagram Socket support for messaging.
- **zlib**: Offers data compression capabilities integrated with various modules like http.


<br>

> ### What is the purpose of the os module?

<details>

The os module provides operating system-related utility methods and properties.

```javascript
const os = require('os');

// Platform information
console.log(os.platform()); // 'win32', 'linux', 'darwin'
console.log(os.type()); // 'Windows_NT', 'Linux', 'Darwin'
console.log(os.arch()); // 'x64', 'arm', 'ia32'
console.log(os.release()); // OS release version

// CPU information
console.log(os.cpus()); // Array of CPU cores
console.log(os.cpus().length); // Number of cores

// Memory information
console.log(os.totalmem()); // Total memory in bytes
console.log(os.freemem()); // Free memory in bytes

// Convert to GB
const totalMemGB = (os.totalmem() / 1024 / 1024 / 1024).toFixed(2);
console.log(`Total Memory: ${totalMemGB} GB`);

// User information
console.log(os.userInfo());
// {
//   username: 'user',
//   homedir: '/home/user',
//   shell: '/bin/bash'
// }

// Network interfaces
console.log(os.networkInterfaces());

// System uptime
console.log(os.uptime()); // Seconds since system boot

// Temporary directory
console.log(os.tmpdir()); // /tmp or C:\Users\...\AppData\Local\Temp

// Hostname
console.log(os.hostname());

// End of line marker
console.log(os.EOL); // '\n' on POSIX, '\r\n' on Windows

// Constants
console.log(os.constants.signals); // Signal constants
console.log(os.constants.errno); // Error constants
```
</details>

<br>


> ### What is the purpose of the fs module?

<details>

The fs (File System) module provides an API for interacting with the file system, including reading, writing, and manipulating files and directories.

```javascript
const fs = require('fs');
const fsPromises = require('fs').promises;

// Read file (synchronous)
const data = fs.readFileSync('file.txt', 'utf8');
console.log(data);

// Read file (asynchronous - callback)
fs.readFile('file.txt', 'utf8', (err, data) => {
  if (err) throw err;
  console.log(data);
});

// Read file (Promise)
fsPromises.readFile('file.txt', 'utf8')
  .then(data => console.log(data))
  .catch(err => console.error(err));

// Write file
fs.writeFileSync('output.txt', 'Hello World');
fs.writeFile('output.txt', 'Hello World', (err) => {
  if (err) throw err;
});

// Append to file
fs.appendFileSync('log.txt', 'New log entry\n');

// Delete file
fs.unlinkSync('file.txt');
fs.unlink('file.txt', (err) => {
  if (err) throw err;
});

// Check if file exists
if (fs.existsSync('file.txt')) {
  console.log('File exists');
}

// Get file stats
const stats = fs.statSync('file.txt');
console.log(stats.isFile());
console.log(stats.isDirectory());
console.log(stats.size);

// Directory operations
fs.mkdirSync('newDir');
fs.rmdirSync('oldDir');
const files = fs.readdirSync('directory');

// Watch file changes
fs.watch('file.txt', (eventType, filename) => {
  console.log(`${filename} changed: ${eventType}`);
});

// Copy file
fs.copyFileSync('source.txt', 'destination.txt');

// Rename/Move file
fs.renameSync('old.txt', 'new.txt');
```
</details>

<br>


### What is the purpose of the crypto module?

<details>

The crypto module provides cryptographic functionality including hashing, encryption, decryption, and generating random values.

```javascript
const crypto = require('crypto');

// Hash (MD5, SHA256, etc.)
const hash = crypto.createHash('sha256');
hash.update('password123');
console.log(hash.digest('hex'));

// HMAC (Hash-based Message Authentication Code)
const hmac = crypto.createHmac('sha256', 'secret-key');
hmac.update('data to authenticate');
console.log(hmac.digest('hex'));

// Encryption and Decryption
const algorithm = 'aes-256-cbc';
const key = crypto.randomBytes(32);
const iv = crypto.randomBytes(16);

function encrypt(text) {
  const cipher = crypto.createCipheriv(algorithm, key, iv);
  let encrypted = cipher.update(text, 'utf8', 'hex');
  encrypted += cipher.final('hex');
  return encrypted;
}

function decrypt(encrypted) {
  const decipher = crypto.createDecipheriv(algorithm, key, iv);
  let decrypted = decipher.update(encrypted, 'hex', 'utf8');
  decrypted += decipher.final('utf8');
  return decrypted;
}

// Random bytes
const randomBytes = crypto.randomBytes(16).toString('hex');
console.log(randomBytes);
```
</details>

<br>

> ### Explain the Role of the `path` Module. Name Some of Its Functions.

The `path` module provides utilities for **joining, resolving, parsing, formatting, normalizing, and manipulating paths**.

```javascript
// path-example.js

const path = require('path');

// Joining Path Segments
const fullPath = path.join('/docs', 'file.txt');
console.log(fullPath);
// Output: /docs/file.txt

// Parsing Path
const parsedPath = path.parse('/docs/file.txt');
console.log(parsedPath);
/*
Output: {
  root: '/',
  dir: '/docs',
  base: 'file.txt',
  ext: '.txt',
  name: 'file'
}
*/
```

#### 5 Main Functions of the `path` Module

```javascript
const path = require('path');

// Joining path segments together
const fullPath = path.join(__dirname, 'folder', 'file.txt');

// Resolving the absolute path
const absolutePath = path.resolve('folder', 'file.txt');

// Getting the directory name of a path
const directoryName = path.dirname('/folder/file.txt');

// Getting the file extension of a path
const fileExtension = path.extname('/folder/file.txt');

// Parsing a path into an object with its components
const pathObject = path.parse('/folder/file.txt');
```

<br>

> ### What is the difference between process and child_process modules?

video - https://www.youtube.com/watch?v=C1v4MXGhpcM

**`process` represents the current Node.js process; `child_process` lets it start and communicate with other processes.**

| Aspect | `process` | `child_process` |
|---|---|---|
| Purpose | Inspect and control the current process | Create and manage child processes |
| Access | Globally available as `process` | Import from `node:child_process` |
| Typical uses | Read environment variables, arguments, memory usage; handle signals | Run commands, scripts, or separate Node.js applications |
| Examples | `process.pid`, `process.env`, `process.argv` | `spawn()`, `exec()`, `execFile()`, `fork()` |

```js
const { spawn } = require('node:child_process');

console.log('Parent PID:', process.pid);

const child = spawn(process.execPath, ['worker.js'], {
  stdio: 'inherit'
});

child.on('error', console.error);
child.on('exit', (code) => {
  console.log('Child exited:', code);
});
```

Here, `process.execPath` is the current Node.js executable. `worker.js` runs in a **separate process with its own memory and event loop**.

The important interview follow-up is choosing the child-process API:

- **`spawn()`** streams output; useful for long-running commands or large output.
- **`exec()`** runs through a shell and buffers output. Avoid interpolating untrusted input into its command string.
- **`execFile()`** runs an executable directly without a shell by default.
- **`fork()`** starts another Node.js process with an IPC channel; it doesn’t copy the parent’s JavaScript heap.

The asynchronous APIs let the parent continue working. Their synchronous counterparts, such as `execSync()`, block the parent’s event loop until completion.

<br>

> ### How do you read and write files in Node.js?

```js
import { readFile, writeFile, appendFile } from 'node:fs/promises';

try {
  // Write a file (creates it or overwrites existing contents).
  await writeFile('example.txt', 'Hello, Node.js!\n', 'utf8');

  // Read the file as text.
  const contents = await readFile('example.txt', 'utf8');
  console.log(contents);

  // Add text without overwriting.
  await appendFile('example.txt', 'Another line.\n', 'utf8');
} catch (error) {
  console.error('File operation failed:', error.message);
}
```

<br>

> ### How do you use the EventEmitter in Node.js?

Node.js’s built-in `EventEmitter` lets you register listeners for named events and trigger them with data.

```js
import { EventEmitter } from 'node:events';

const emitter = new EventEmitter();

// Listen for an event.
function greet(name) {
  console.log(`Hello, ${name}!`);
}

emitter.on('greet', greet);

// Trigger the event and pass data to listeners.
emitter.emit('greet', 'Alice'); // Hello, Alice!

// Listen only once.
emitter.once('connected', () => {
  console.log('Connected!');
});

emitter.emit('connected'); // Connected!
emitter.emit('connected'); // No output.

// Remove a specific listener.
emitter.off('greet', greet);
```

Key points:

- **`.on(event, listener)`** registers a listener.
- **`.emit(event, ...args)`** calls listeners synchronously, in registration order.
- **`.once(event, listener)`** automatically removes the listener after its first call.
- **`.off(event, listener)`** removes a listener using the same function reference.

Handle the special `'error'` event: emitting it without a registered listener throws an error.

```js
emitter.on('error', (error) => {
  console.error('Something failed:', error.message);
});

emitter.emit('error', new Error('Connection lost'));
```

For CommonJS, use:

```js
const { EventEmitter } = require('node:events');
```

<br>

> ### How do you manage path operations in Node.js?

Use Node.js’s built-in **`path` module** to construct and inspect file paths.

```js
const path = require('node:path');

// Join path segments using the operating system’s separator.
const filePath = path.join('users', 'alice', 'notes.txt');

// Resolve a path into an absolute path.
console.log(path.resolve('notes.txt'));

// Extract parts of a path.
console.log(path.basename(filePath)); // 'notes.txt'
console.log(path.dirname(filePath));  // 'users/alice' on macOS/Linux
console.log(path.extname(filePath));  // '.txt'

// Simplify redundant separators and "." or ".." segments.
console.log(path.normalize('users/alice/../bob/notes.txt'));

// Check whether a path is absolute.
console.log(path.isAbsolute(filePath)); // false
```

Common methods:

| Method | Purpose |
|---|---|
| `join()` | Combine path segments and normalize the result |
| `resolve()` | Produce an absolute path, using the current working directory when needed |
| `basename()` | Get the final filename or directory name |
| `dirname()` | Get the parent directory |
| `extname()` | Get the file extension |
| `parse()` | Split a path into `root`, `dir`, `base`, `name`, and `ext` |
| `relative()` | Calculate a relative path between two locations |

Path operations manipulate strings; they don’t check whether files exist. Use `path.win32` or `path.posix` when you need a specific platform’s path rules.

<br>
<br>

> ### What is the difference between Node.js Cluster and Worker Threads?

The most important difference is:

- **Cluster:** Creates multiple Node.js processes, each having its own memory and event loop.
- **Worker Threads:** Creates multiple threads within a single Node.js process, allowing CPU-intensive tasks to execute in parallel.


#### 1. Node.js Cluster

By default, Node.js runs JavaScript on a single main thread. If your application runs on an 8-core machine, a single Node.js process won't automatically utilize all 8 cores for JavaScript execution.

This is where the Cluster module comes in.

Cluster allows you to create multiple child processes (workers), and each process runs its own instance of the Node.js event loop.

![Utilizing Node.js Cluster for Maximum CPU Efficiency | Hupp Technologies Pvt. Ltd. | Top Mobile and Web Development Company](https://images.openai.com/static-rsc-4/8YMnbwHQC95JtpmvvOId00SeQ3zkOHOMKiEHKQs1OILzz1m3EGv9dGy1IbGiDZLknaXpKXvRXO3EDrbDNnmIGMpq6cy-1j2JiWFp6rvT1FXk7IGCEm3N3KagUeX4HFmcG153aUaOwx6UiK1U4lnB6cHrWbHh0AYYH03m4HoDoto?purpose=inline)


**Example:**

Suppose you have an 8-core machine. You can create 8 worker processes, where each worker runs an independent instance of your Express application.

```js
const cluster = require("cluster");
const os = require("os");
const express = require("express");

if (cluster.isPrimary) {
    const numCPUs = os.cpus().length;

    console.log(`Primary process: ${process.pid}`);

    for (let i = 0; i < numCPUs; i++) {
        cluster.fork();
    }

    cluster.on("exit", (worker) => {
        console.log(`Worker ${worker.process.pid} died`);

        // Restart worker
        cluster.fork();
    });

} else {
    const app = express();

    app.get("/", (req, res) => {
        res.send(`Handled by process ${process.pid}`);
    });

    app.listen(3000);
}
```

**What happens here?**

1. The primary process creates multiple worker processes.
2. Each worker starts its own Express application.
3. Incoming HTTP requests are distributed among the workers.
4. If one worker crashes, the primary process can create a replacement.
5. Each worker has its own memory, event loop, and V8 instance.

**One important thing**: Since each process has separate memory, a variable modified in one worker won't automatically be available in another worker.

For example, if you maintain an in-memory session in one worker, another worker won't automatically have access to it. You would typically use Redis or another shared data store.

<br>

#### 2. Worker Threads

Worker Threads are different because they create multiple threads inside the same Node.js process.

They are particularly useful when you have CPU-intensive operations that would otherwise block the main event loop.

![How Worker Threads Bring Multithreading to Node.js](https://images.openai.com/static-rsc-4/8vRrlp-iiIdouEh5rJ8giKFFC2zWccQTDlJhyPnAtO88O5g5BSg58_QbnOCDpY8UedRq7goQ25tU7iO3deuN6Yw0QNONOEuZ2AP42OeQ-2sxHwb4DCqpK9iD2ALJawBQTrcT0sUsAJEPXAQqj3YXWStHAsdybUBIA-I_mcWOeAA?purpose=inline)


**Example:**

Imagine your Express application needs to generate a large PDF, process an image, or perform complex mathematical calculations.

If you execute these operations directly on the main thread, they can block the event loop and prevent other requests from being processed efficiently.

Instead, you can delegate that work to a Worker Thread.

**Main file: index.js**

```js
const { Worker } = require("worker_threads");
const express = require("express");

const app = express();

app.get("/calculate", (req, res) => {

    const worker = new Worker("./worker.js");

    worker.on("message", (result) => {
        res.json({ result });
    });

    worker.on("error", (error) => {
        res.status(500).json({ error: error.message });
    });

});

app.listen(3000);
```

**Worker file: worker.js**

```js
const { parentPort } = require("worker_threads");

let result = 0;

// CPU-intensive calculation
for (let i = 0; i < 1000000000; i++) {
    result += i;
}

parentPort.postMessage(result);
```

**What happens here?**

1. The main thread receives an HTTP request.
2. It creates a Worker Thread.
3. The CPU-intensive calculation runs inside the worker thread.
4. The main event loop remains free to handle other requests.
5. Once the calculation finishes, the worker sends the result back using `parentPort.postMessage()`.

Unlike Cluster, Worker Threads can also share memory using `SharedArrayBuffer` and coordinate access using `Atomics`.

In production, you would generally use a worker pool instead of creating a new thread for every request.

#### 3. Cluster vs Worker Threads: Key Differences

This is the comparison you should remember for interviews.

| Feature             | Cluster                           | Worker Threads                                   |
| ------------------- | --------------------------------- | ------------------------------------------------ |
| Architecture        | Multiple processes                | Multiple threads                                 |
| Memory              | Separate memory per process       | Separate JS execution contexts; can share memory |
| Event loop          | Each process has its own          | Each worker has its own                          |
| V8 instance         | Separate per process              | Separate per worker                              |
| Communication       | IPC (inter-process communication) | Message passing                                  |
| Shared memory       | Not directly shared               | Supported via SharedArrayBuffer                  |
| Resource overhead   | Generally higher                  | Generally lower                                  |
| Primary use case    | Scaling HTTP servers              | CPU-intensive tasks                              |
| Failure isolation   | Stronger process isolation        | Threads share the same process                   |
| Express application | Multiple instances                | Usually one main server with background workers  |

<br>

#### 4. When Should You Use Which?

Consider these real-world scenarios.

**Scenario 1: Scaling an Express application** - Use Cluster

Suppose your Express application receives 10,000 requests per second, and you want to distribute requests across multiple CPU cores.

Cluster allows you to run multiple Express processes and distribute incoming connections among them.

<br>

**Scenario 2: Generating a large PDF** - Use Worker Threads

Suppose a user requests a report containing millions of records, and generating the PDF involves heavy CPU computation.

Instead of blocking the main event loop, delegate the PDF generation to a worker thread.

<br>

**Scenario 3: Image processing** - Use Worker Threads

If your application performs image resizing, compression, or complex transformations using CPU-intensive JavaScript, worker threads can help.

<br>

**Scenario 4: High-traffic API with CPU-heavy operations** - Use Both

You can use Cluster to run multiple Express processes and Worker Threads inside each process to handle CPU-intensive tasks.

#### 5. My Recommendation for Your Node.js Projects**

For your Node.js + Express applications, think about it this way:

- If your goal is to **utilize multiple CPU cores for handling HTTP traffic**, consider Cluster or a process manager such as PM2 in cluster mode.
- If your goal is to **execute CPU-intensive JavaScript without blocking the event loop**, use Worker Threads.
- If your goal is to **handle asynchronous I/O operations** such as MySQL queries, MongoDB queries, or API calls, you generally don't need either. Node.js already handles these efficiently through its event loop and underlying asynchronous I/O mechanisms.

Remember: Worker Threads are not a replacement for asynchronous I/O. Their biggest benefit is parallel CPU execution.

<br>

**One particularly important interview question:**

*If Node.js already uses libuv's thread pool for certain operations, why do we need Worker Threads?*

Answer: The libuv thread pool handles certain native asynchronous operations, such as filesystem operations, DNS lookups, and some cryptographic operations. However, CPU-intensive JavaScript code still executes on the JavaScript thread. Worker Threads allow us to execute JavaScript code in parallel on separate threads.

```

                  NODE.JS APPLICATION
                          |
                    CLUSTER MODULE
                          |
                   Primary Process
                          |
                Fork multiple processes
              /           |           \
             /            |            \
       Worker 1        Worker 2       Worker 3
       Process         Process        Process
          |               |              |
     +----+----+     +----+----+    +----+----+
     |         |     |         |    |         |
    V8       libuv  V8       libuv  V8       libuv
  Engine   Event Loop Engine Event Loop ...
     |         |     |         |
     |      Thread   |      Thread
     |       Pool    |       Pool
     |
  Worker Threads
  (inside each process)
     |
  +--+----------------+
  |                   |
Worker Thread 1   Worker Thread 2
  |                   |
V8 Isolate        V8 Isolate
Event Loop        Event Loop
```

<br>
<br>


> ### Module Export & Requirements in nodejs.
We all know that keeping all the Node.js code in a single file is not good practice, right? We need multiple files to create a large project , so in this chapter, we will explore how we can create those file and import concepts like modules and export requirements.

These two files, **app.js and xyz.js**, have different code that is not related to each other, so in NodeJS we call them separate modules.

**Q: How do you make two modules work together?**
- using a require function

**Q: What is the require function?**

In Node.js, the require() function is a built-in function that allows you to include or require other modules into your main modules.

Since in node js we can only provide the single entry file, so we need to use second file in first file then we use the require function, 

```js
// in xyz.js
console.log("Reached at the sum module")

function calculateSum(a, b) {
    const sum = a + b;
    console.log(sum);
}

```

```js
// in app.js
require('./xyz');
console.log('Hello World');
var a = 10;
var b = 20;
calculateSum(a, b);
```

**In console we see**
```
Reached at the sum module
Hello World

and error which calculateSum is not defined
```

<br>

> ### Big question is how we console "Reached at the sum module" but the function error why ?

- Modules `protects` their `variables and function to leak`.
- so when we used the require then it runs the file but prevent the variable and function from leak, to use it then we need to export it

```js
// in xyz.js
console.log("Reached at the sum module")

function calculateSum(a, b) {
    const sum = a + b;
    console.log(sum);
}

module.export = calculateSum
```

```js
// in app.js
const calculateSum = require('./xyz');
console.log('Hello World');
var a = 10;
var b = 20;
calculateSum(a, b);
```

- module is the built-in
- The importing module is of two type `CommonJS modules (CJS) and ES modules (ESM)`.

<br>

> ###  CommonJS Modules (CJS) vs ES Modules (ESM)

| CommonJS Modules (CJS) | ES Modules (ESM) |
|------------------------|------------------|
| `module.exports`, `require()` | `import`, `export` |
| By default used in Node.js (traditionally) | Commonly used in frameworks like React and Angular |
| Older module system | Modern module system |
| Synchronous loading | Supports asynchronous module loading |
| Non-strict mode by default | Strict mode by default |
| File extension: `.cjs` | File extension: `.mjs` |


**Note:** 
- Modern Node.js supports both CommonJS and ES Modules.
- ESM is not always asynchronous—static imports are resolved and evaluated through the module loading process, while `import()` supports dynamic asynchronous loading.
- In node, `CJS is default`, if we want to use the `ESM` then we need to pas `type: module` in package.json

<br>

> ### `require` Mechanism in Node.js

<details>

Here's a detailed five-step mechanism of how `require()` works:

#### 1. Resolve
Node.js determines the full path of the module.

- First, it checks whether the module is a built-in module (like `fs` or `path`).
- If not, it checks relative or absolute file paths when specified.
- For package imports, it searches `node_modules` directories.

#### 2. Load
Node.js loads the module based on its resolved filename and format.

- JavaScript files are loaded as CommonJS modules when applicable.
- JSON files are parsed into JavaScript objects.
- Native addons (`.node`) are loaded through the native module loader.

#### 3. Wrap
Node.js wraps CommonJS module code inside a function to provide **module-level scope**.

The wrapper function looks like this:

```js
(function (exports, require, module, __filename, __dirname) {
    // Module code
});
```

This prevents variables declared inside a module from becoming global variables.

#### 4. Compile
Node.js uses the **V8 engine** to compile JavaScript code for execution.

- V8 parses and compiles JavaScript.
- V8 uses Just-In-Time (JIT) compilation to optimize execution.

#### 5. Execute
The module code is executed inside the wrapper function.

- The module's code runs.
- `module.exports` contains the exported values.
- Node.js caches the module after loading, so subsequent `require()` calls normally reuse the cached exports.

</details>

<br>

> ### What happens when we require the same module multiple times? - cache point dekho

~~~javascript
// counter.js
console.log("Module loaded");

module.exports = {
    count: 10
};
~~~

~~~javascript
// index.js
const first = require('./counter');
const second = require('./counter');

console.log(first === second);

// Output:
// Module loaded
// true
~~~

**Explanation:**

- Node.js executes `counter.js` only once because the module is `cached` after the first successful `require()`.
- The second `require()` returns the `cached exported object rather than executing the module again`.

<br>

> ### LIBUV

Wikipedia page - Node.js has an event-driven architecture capable of asynchronous I/O.

JavaScript itself is synchronous, but with the power of Node.js, it can handle asynchronous operations, allowing JavaScript to perform multiple tasks concurrently.

Since JS is sync in nature, if any long or blocking task comes which can cause the performance issue. So the longer time consuming task is operated in async mode. Below is the diagram, basically all the async task were handled by the LIBUV library which is written in c, then we can say node is async in nature.


![alt text](libuv.jpeg)


**Node is async I/O due to libuv**

<br>


> ### How does Node.js handle multiple concurrent requests despite being single-threaded?

Node.js handles multiple concurrent requests using **Event Loop, non-blocking I/O, and the libuv thread pool**, even though JavaScript execution happens on a single main thread.

The important thing to understand is that **Node.js does not process every request one by one until completion. Instead, it delegates time-consuming operations and continues handling other requests.**

Let's understand this with a real-world example.

<br>

#### 1. How Node.js handles multiple requests

Suppose three requests arrive at your Node.js Express server:

- Request A: Fetch user data from MySQL.
- Request B: Read a file from the filesystem.
- Request C: Perform some JavaScript calculations.

<br>

#### 2. Event Loop

The Event Loop is responsible for coordinating asynchronous operations and executing their callbacks on the main JavaScript thread.

For example:

```js
app.get('/users', async (req, res) => {
    console.log('Request started');

    const users = await db.query('SELECT * FROM users');

    console.log('Query completed');

    res.json(users);
});
```

When the database query starts:

1. Node.js initiates the database operation.
2. The database driver handles the network communication asynchronously.
3. Node.js does not block the main JavaScript thread while waiting for the database.
4. The Event Loop can execute other callbacks and process other requests.
5. Once the database operation completes, its Promise is settled.
6. The continuation after `await` executes on the main JavaScript thread.

**Important:** `await` does not block the entire Node.js application. It suspends the current async function until the Promise settles.

<br>

#### 3. What is libuv?

libuv is a C library used internally by Node.js to provide asynchronous I/O capabilities.

It provides:

- Event Loop implementation.
- Thread pool for certain blocking operations.
- Asynchronous networking support.
- File system operations.
- Timers and other event handling mechanisms.

One important distinction:

| Operation                 | How it's handled                      |
| ------------------------- | ------------------------------------- |
| HTTP networking           | OS-level non-blocking I/O             |
| MySQL query               | Network I/O through database driver   |
| MongoDB query             | Network I/O through MongoDB driver    |
| File system operations    | Generally libuv thread pool           |
| DNS lookup (`dns.lookup`) | libuv thread pool                     |
| Crypto operations         | Some operations use libuv thread pool |
| JavaScript execution      | Main thread                           |

By default, the libuv thread pool has **4 threads**. You can configure it using `UV_THREADPOOL_SIZE`.

<br>

#### 4. What happens if one request performs a CPU-intensive operation?

This is where Node.js's single-threaded nature becomes important.

Consider:

```js
app.get('/heavy', (req, res) => {
    let count = 0;

    for (let i = 0; i < 10_000_000_000; i++) {
        count++;
    }

    res.json({ count });
});
```

This loop executes on the main JavaScript thread.

Until this loop completes:

- Other incoming request callbacks cannot execute.
- Other JavaScript callbacks are delayed.
- The Event Loop becomes blocked.
- Overall application responsiveness decreases.

**How can we solve this?**

1. Use Worker Threads for CPU-intensive JavaScript operations.
2. Use child processes for process-level isolation.
3. Offload heavy processing to background workers using queues like BullMQ and Redis.
4. Optimize expensive algorithms.

<br>
<br>

> ### Configuration for uniform error and response, also async handler in node js

<details>

```js
// src/utils/ApiError.js

class ApiError extends Error {
    constructor(
        statusCode,
        message= "Something went wrong",
        errors = [],
        stack = ""
    ){
        super(message)
        this.statusCode = statusCode
        this.data = null
        this.message = message
        this.success = false;
        this.errors = errors

        if (stack) {
            this.stack = stack
        } else{
            Error.captureStackTrace(this, this.constructor)
        }

    }
}

export {ApiError}
```

```js
// src/utils/ApiResponse.js
class ApiResponse {
    constructor(statusCode, data, message = "Success"){
        this.statusCode = statusCode
        this.data = data
        this.message = message
        this.success = statusCode < 400
    }
}

export { ApiResponse }
```

```js
// src/utils/asyncHandler.js
const asyncHandler = (requestHandler) => {
    return (req, res, next) => {
        Promise.resolve(requestHandler(req, res, next)).catch((err) => next(err))
    }
}


export { asyncHandler }


// const asyncHandler = () => {}
// const asyncHandler = (func) => () => {}
// const asyncHandler = (func) => async () => {}


// const asyncHandler = (fn) => async (req, res, next) => {
//     try {
//         await fn(req, res, next)
//     } catch (error) {
//         res.status(err.code || 500).json({
//             success: false,
//             message: err.message
//         })
//     }
// }
```

usage

```js
// src/controllers/user.controller.js
import { asyncHandler } from "../utils/asyncHandler.js";
import {ApiError} from "../utils/ApiError.js"
import { User} from "../models/user.model.js"
import {uploadOnCloudinary} from "../utils/cloudinary.js"
import { ApiResponse } from "../utils/ApiResponse.js";
import jwt from "jsonwebtoken"
import mongoose from "mongoose";


const registerUser = asyncHandler( async (req, res) => {

    const {fullName, email, username, password } = req.body
    //console.log("email: ", email);

    if (
        [fullName, email, username, password].some((field) => field?.trim() === "")
    ) {
        throw new ApiError(400, "All fields are required")
    }

    const existedUser = await User.findOne({
        $or: [{ username }, { email }]
    })

    if (existedUser) {
        throw new ApiError(409, "User with email or username already exists")
    }
    //console.log(req.files);

    const avatarLocalPath = req.files?.avatar[0]?.path;
    //const coverImageLocalPath = req.files?.coverImage[0]?.path;

    let coverImageLocalPath;
    if (req.files && Array.isArray(req.files.coverImage) && req.files.coverImage.length > 0) {
        coverImageLocalPath = req.files.coverImage[0].path
    }
    

    if (!avatarLocalPath) {
        throw new ApiError(400, "Avatar file is required")
    }

    const avatar = await uploadOnCloudinary(avatarLocalPath)
    const coverImage = await uploadOnCloudinary(coverImageLocalPath)

    if (!avatar) {
        throw new ApiError(400, "Avatar file is required")
    }
   

    const user = await User.create({
        fullName,
        avatar: avatar.url,
        coverImage: coverImage?.url || "",
        email, 
        password,
        username: username.toLowerCase()
    })

    const createdUser = await User.findById(user._id).select(
        "-password -refreshToken"
    )

    if (!createdUser) {
        throw new ApiError(500, "Something went wrong while registering the user")
    }

    return res.status(201).json(
        new ApiResponse(200, createdUser, "User registered Successfully")
    )

} )

const loginUser = asyncHandler(async (req, res) =>{
    // req body -> data
    // username or email
    //find the user
    //password check
    //access and referesh token
    //send cookie

    const {email, username, password} = req.body
    console.log(email);

    if (!username && !email) {
        throw new ApiError(400, "username or email is required")
    }
    
    // Here is an alternative of above code based on logic discussed in video:
    // if (!(username || email)) {
    //     throw new ApiError(400, "username or email is required")
        
    // }

    const user = await User.findOne({
        $or: [{username}, {email}]
    })

    if (!user) {
        throw new ApiError(404, "User does not exist")
    }

   const isPasswordValid = await user.isPasswordCorrect(password)

   if (!isPasswordValid) {
    throw new ApiError(401, "Invalid user credentials")
    }

   const {accessToken, refreshToken} = await generateAccessAndRefereshTokens(user._id)

    const loggedInUser = await User.findById(user._id).select("-password -refreshToken")

    const options = {
        httpOnly: true,
        secure: true
    }

    return res
    .status(200)
    .cookie("accessToken", accessToken, options)
    .cookie("refreshToken", refreshToken, options)
    .json(
        new ApiResponse(
            200, 
            {
                user: loggedInUser, accessToken, refreshToken
            },
            "User logged In Successfully"
        )
    )

})

const logoutUser = asyncHandler(async(req, res) => {
    await User.findByIdAndUpdate(
        req.user._id,
        {
            $unset: {
                refreshToken: 1 // this removes the field from document
            }
        },
        {
            new: true
        }
    )

    const options = {
        httpOnly: true,
        secure: true
    }

    return res
    .status(200)
    .clearCookie("accessToken", options)
    .clearCookie("refreshToken", options)
    .json(new ApiResponse(200, {}, "User logged Out"))
})

const updateUserAvatar = asyncHandler(async(req, res) => {
    const avatarLocalPath = req.file?.path

    if (!avatarLocalPath) {
        throw new ApiError(400, "Avatar file is missing")
    }

    //TODO: delete old image - assignment

    const avatar = await uploadOnCloudinary(avatarLocalPath)

    if (!avatar.url) {
        throw new ApiError(400, "Error while uploading on avatar")
        
    }

    const user = await User.findByIdAndUpdate(
        req.user?._id,
        {
            $set:{
                avatar: avatar.url
            }
        },
        {new: true}
    ).select("-password")

    return res
    .status(200)
    .json(
        new ApiResponse(200, user, "Avatar image updated successfully")
    )
})

export {
    registerUser,
    loginUser,
    logoutUser,
    refreshAccessToken,
    changeCurrentPassword,
    getCurrentUser,
    updateAccountDetails,
    updateUserAvatar,
    updateUserCoverImage,
    getUserChannelProfile,
    getWatchHistory
}
```
</details>

<br>

### Using middleware

Middleware functions are functions that have access to:

- The request object (req)
- The response object (res)
- The next middleware function in the application’s request-response cycle, commonly named next


Middleware functions can perform the following tasks:

- Execute any code.
- Modify the request and response objects.
- End the request-response cycle.
- Pass control to the next middleware function.


If a middleware function does not end the request-response cycle, it must call next() to pass control to the next middleware function. Otherwise, the request will be left hanging.

<br>

<br>

> ### V8 JavaScript Engine: Code Execution Phases

![V8 Engine Phases](./v8_phases.png)

<details>

#### 1. Parsing Stage
- **Lexical Analysis:** V8 reads the JavaScript code and breaks it down into tokens, which are small chunks like keywords, operators, and identifiers.
- **Syntax Analysis:** The tokens are then arranged into a structure called an Abstract Syntax Tree (AST), which represents the code's structure and logic.

#### 2. Ignition (Interpreter)
- **Bytecode Generation:** V8 converts the AST into bytecode, a simpler, intermediate form of the code that’s easier to run.
- **Execution:** The Ignition interpreter runs this bytecode directly, allowing the code to start executing quickly, but not yet fully optimized.

#### 3. Profiling
- **Hotspot Detection:** As the code runs, V8 watches for parts of the code that are used a lot, called "hot" functions. It gathers data on these parts to decide if they should be optimized.

#### 4. TurboFan (Optimizing Compiler)
- **Optimization:** For the frequently used "hot" code, V8 uses the TurboFan compiler to turn the bytecode into highly optimized machine code, making it run much faster.
- **Deoptimization:** If the assumptions used to optimize the code turn out to be wrong (like a variable type changing), V8 can revert the code back to a slower, but safer, execution mode.

#### 5. Garbage Collection
- **Memory Management:** V8 regularly cleans up memory by removing data that the program no longer needs, making sure that memory usage stays efficient.

#### 6. Final Execution
- **Execution:** The optimized code continues to run efficiently until the program finishes or until changes in the code require adjustments.

</details>

<br>

This step-by-step process ensures that JavaScript code is executed as quickly and efficiently as possible.

![V8 Engine](./v8_arc.png)

<br>

> ### Event loop diagram in node js

![alt text](eventloop0.jpeg)

![alt text](eventloop1.jpeg)

![alt text](eventloop2.jpeg)

**Note:** 
- when there is nothing in callstack and event queue, then event loop wait at polls
- nextTick and promises cycles runs before each time ie timers,poll,check,close
- Event loop lies inside the libuv libraray

<br>

### Explanation of each phase

**1. Timers Phase:** In this phase, all `callbacks` that were set using  `setTimeout` or `setInterval` are executed. These timers are checked, and if their time has expired, their corresponding callbacks are added to the callback queue for execution.

**2. Poll Phase:** After timers, the event loop enters the Poll phase, which is crucial because it handles `I/O callbacks`. For instance, when you perform a file read operation using `fs.readFile` , the callback associated with this I/O operation will be executed in this phase. The Poll phase is responsible for handling all I/Orelated tasks, making it one of the most important phases in the event loop.

**3. Check Phase:** Next is the Check phase, where `callbacks` scheduled by the `setImmediate` function are executed. This utility API allows you to execute callbacks immediately after the Poll phase, giving you more control over the order of operations.

**4. Close Callbacks Phase:** Finally, in the Close Callbacks phase, any `callbacks` `associated with closing operations`, such as `socket closures`, are handled. This phase is typically used for cleanup tasks, ensuring that resources are properly released.

- *Event Loop Cycle with `process.nextTick()` and `Promises`*

<br>

> ### Explain process.nextTick().

In Node.js, `process.nextTick()` is a method that schedules a callback to execute **immediately after the current operation completes, but before the Event Loop moves to the next phase.**

It does not execute immediately. Instead, Node.js adds the callback to the **nextTick queue**.

```js
process.nextTick(() => {
    console.log("Next Tick callback");
});
```

#### 3. nextTick() vs setTimeout() vs setImmediate()

This is particularly important for Node.js interviews.

| Method               | Execution                                            |
| -------------------- | ---------------------------------------------------- |
| `process.nextTick()` | After current operation, before Event Loop continues |
| `setTimeout()`       | Executes after the specified timer threshold         |
| `setImmediate()`     | Executes in the check phase of the Event Loop        |

Example:

```js
console.log("Start");

setTimeout(() => {
    console.log("setTimeout");
}, 0);

setImmediate(() => {
    console.log("setImmediate");
});

process.nextTick(() => {
    console.log("nextTick");
});

console.log("End");
```

Output:

```
Start
End
nextTick
setTimeout / setImmediate
```

**Important:** The relative order of `setTimeout(fn, 0)` and `setImmediate()` is not guaranteed when scheduled from the main module. It can depend on timing and runtime conditions.

The important ordering is:

1. Synchronous code.
2. `process.nextTick()` callbacks.
3. Event Loop phases, including timers and check (`setImmediate`).


#### 4. What is the practical use of nextTick()?

One common use case is ensuring that an operation is asynchronous, even when some work can be completed immediately.

Example:

```js
function fetchUser(callback) {
    const user = { id: 1, name: "John" };

    process.nextTick(() => {
        callback(user);
    });
}

console.log("Before");

fetchUser((user) => {
    console.log(user);
});

console.log("After");
```

Output:

```
Before
After
{ id: 1, name: 'John' }
```

Here, `process.nextTick()` ensures that the callback doesn't execute synchronously.

<br>

> ### Thread pool in libuv

Whenever there's an asynchronous task, V8 offloads it to libuv. For example, when reading a file, libuv uses one of the threads in its thread pool. The file system (fs) call is assigned to a thread in the pool, and that thread makes a request to the OS. While the file is being read, the thread in the pool is fully occupied and cannot perform any other tasks. Once the file reading is complete, the engaged thread is freed up and becomes available for other operations. For instance, if you're performing a cryptographic operation like hashing, it will be assigned to another thread. There are certain functions for which libuv uses the thread pool.

In Node.js, the default size of the `thread pool is 4 threads:`

![alt text](threadPool.jpeg)

<br>

> ### Is node js single thread or multi thread

So answer is if the `operation` is `sync` in nature then it is `single thread`, 

if it is `async` in nature then it is `multi thread` beacuse async task is `handled by libuv`, and in `libuv has thread pool` ie 4 in count, so each task gets occupied by single thread in libuv which performs the task like fs. and keeps separate the main thread from blocking.

Below is the example that thread pool size is 4 in libuv

<details>

```js
const fs = require("fs");
const crypto = require("crypto")

process.env.UV_THREADPOOL_SIZE = 5;

// fs.readFile("./file.txt", "utf-8", (err, data) => {
//     console.log(data);
// })
// The 4 keys will generate first and after that remaining one will be generated after some time because 
// nodejs has only 4 threads at a time 

crypto.pbkdf2("Akshad", "salt", 500000, 10, "sha512", (err, key) => {
    console.log("1st key generated below:")
    console.log(key);
})
crypto.pbkdf2("Akshad", "salt", 500000, 10, "sha512", (err, key) => {
    console.log("2 nd key generated below:")
    console.log(key);
})
crypto.pbkdf2("Akshad", "salt", 500000, 10, "sha512", (err, key) => {
    console.log("3 nd key generated below:")
    console.log(key);
})
crypto.pbkdf2("Akshad", "salt", 500000, 10, "sha512", (err, key) => {
    console.log("4 nd key generated below:")
    console.log(key);
})
crypto.pbkdf2("Akshad", "salt", 500000, 10, "sha512", (err, key) => {
    console.log("5 nd key generated below:")
    console.log(key);
})
```

If you run above code then you see that 4 logs at a single time and 5th logs after some time. This is because 4 thread block by 4 task. then anyone task which completes then it unblocks the thraed and 5th task handed to that thread.

</details>

<br>

> ### Suppose you have a server with many incoming requests, and users are hitting APIs. Do these APIs use the thread pool?

1. Node.js does **not create a separate thread for every incoming API request**.
2. It uses a single main JavaScript thread with an **Event Loop** to execute JavaScript callbacks.
3. When multiple requests arrive, Node.js can handle their asynchronous operations without blocking the main thread.
4. Network I/O operations, such as MongoDB, Redis and HTTP requests, generally use OS-level asynchronous I/O, not the libuv thread pool.
5. Node.js uses the **libuv Thread Pool** for specific operations like filesystem operations, crypto and `dns.lookup()`.
6. The libuv thread pool has **4 threads by default**, configurable using `UV_THREADPOOL_SIZE`.
7. While I/O operations are waiting, the Event Loop can process other requests and callbacks.
8. CPU-intensive JavaScript operations can block the Event Loop and slow down other requests.
9. To handle CPU-intensive tasks, Node.js provides **Worker Threads**, which execute JavaScript on separate threads.
10. **In short:** Event Loop handles JavaScript execution, OS handles many asynchronous I/O operations, and libuv Thread Pool handles specific background operations.

If 1000 request comes, and api has sync operation then it operates one by one 1000 request. If api has async request then api hands over the OS, and executes rest part and other api, when it gets completed then send this response

<br>

> ### Route exception case

```js
app.get("/ab?c", ()=>{})
```

Here means route will work for /abc, /ac also ie b is optional

```js
app.get("/ab+c", ()=>{})
```

Here means route will work for /abc,/abbbc also. b can be of any count

```js
app.get("/ab*cd", ()=>{})
```

Here means it will work for abcd, also what ever you will write between ab and cd.

<br>

> ### How does Node.js handle child threads? or simply worker threads

visit video - https://www.youtube.com/watch?v=JTl6tQ4bqYA

site link - https://nodejs.org/api/worker_threads.html?utm_source=chatgpt.com

A **Worker Thread in Node.js is a separate thread that allows us to execute JavaScript code in parallel without blocking the main thread (Event Loop).**

Node.js is traditionally single-threaded when it comes to executing JavaScript on the main thread. This means if we execute a CPU-intensive operation, it can block the event loop and prevent Node.js from processing other incoming requests.

Worker Threads solve this problem by allowing us to offload CPU-intensive tasks to separate threads.

#### 1. Why do we need Worker Threads?

Imagine you have a Node.js Express application handling 1,000 concurrent API requests.

Suppose one API performs a CPU-intensive operation:

```js
app.get('/calculate', (req, res) => {
    let result = 0;

    for (let i = 0; i < 10000000000; i++) {
        result += i;
    }

    res.json({ result });
});
```

**What's the problem here?**

- Node.js main thread starts executing this API.
- The `for` loop consumes CPU and takes a lot of time.
- During this time, the event loop cannot process other JavaScript callbacks.
- Other API requests get delayed.

This is called **blocking the event loop**.

Instead, we can move this CPU-intensive calculation to a Worker Thread.

<br>

#### 2. How Worker Threads work

![Node.js Worker Threads: Unlocking Server-Side Parallel Processing | by Artem Khrienov | Medium](https://images.openai.com/static-rsc-4/xyuHCuL1JOF3WttNajFUsd8ySKJjbdToJm6gBOfxkt0GO8eUzk8pe29sjheaxi25U1WhNj1bKHlM2vyVkFKkxB279i5RiCZm4TMKaONVXPcnJ0Wk5I8SXED-_LDA0ZDvVowq-PvjNC7Ujmex_SkrQc9yDm2c_jWmmRI-cZdZzfQ?purpose=inline)

Think of it like this:

1. Main thread receives an API request.
2. Main thread creates or assigns work to a Worker Thread.
3. Worker Thread performs the CPU-intensive calculation independently.
4. Once completed, the worker sends the result back to the main thread.
5. Main thread sends the response to the client.

Meanwhile, the main thread can continue handling other API requests.

<br>

#### 3. Practical implementation

Let's implement a simple example using Node.js.

**Step 1: Create&#x20;**`worker.js`

This file will execute the CPU-intensive task.

```js
const { parentPort } = require('worker_threads');

let result = 0;

for (let i = 0; i < 1000000000; i++) {
    result += i;
}

// Send result back to main thread
parentPort.postMessage(result);
```

**Step 2: Create&#x20;**`server.js`

```js
const express = require('express');
const { Worker } = require('worker_threads');

const app = express();

app.get('/calculate', (req, res) => {

    const worker = new Worker('./worker.js');

    worker.on('message', (result) => {
        res.json({ result });
    });

    worker.on('error', (error) => {
        res.status(500).json({ error: error.message });
    });

    worker.on('exit', (code) => {
        if (code !== 0) {
            console.log(`Worker stopped with exit code ${code}`);
        }
    });

});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

Here are the important things:

| API                        | Purpose                               |
| -------------------------- | ------------------------------------- |
| `new Worker()`             | Creates a new worker thread           |
| `parentPort.postMessage()` | Sends data from worker to main thread |
| `worker.on('message')`     | Receives data from worker             |
| `worker.on('error')`       | Handles worker errors                 |
| `worker.on('exit')`        | Executes when worker terminates       |

<br>

#### 4. When should we use Worker Threads?

Use Worker Threads for **CPU-intensive operations**, such as:

- Image processing and resizing.
- Video processing.
- PDF generation with heavy computation.
- Encryption and hashing of large datasets.
- Complex mathematical calculations.
- Data transformation involving heavy CPU processing.


Avoid using Worker Threads just for normal database queries, API calls, or file I/O.

Why?

Because Node.js already handles asynchronous I/O efficiently using its event loop and underlying thread pool.

<br>

#### 5. Worker Threads vs Cluster vs Child Process

This is particularly important for interviews.

| Feature       | Worker Threads      | Cluster                               | Child Process                          |
| ------------- | ------------------- | ------------------------------------- | -------------------------------------- |
| Execution     | Separate threads    | Separate processes                    | Separate processes                     |
| Memory        | Can share memory    | Separate memory                       | Separate memory                        |
| Communication | Message passing     | IPC                                   | IPC                                    |
| Best for      | CPU-intensive tasks | Scaling HTTP servers across CPU cores | Running separate processes or commands |
| Overhead      | Relatively low      | Higher                                | Higher                                 |

**One important distinction:**

- Worker Threads help execute CPU-intensive JavaScript in parallel.
- Cluster helps scale a Node.js server across multiple processes.
- Child Process helps execute external commands or separate Node.js processes.

<br>

> ### Describe the event-driven programming in Node js or How node js is event driven

**Event-driven programming** is a programming approach where the execution of code depends on events and their corresponding handlers (callbacks).

In Node.js, instead of continuously waiting for an operation to complete, we register event listeners or callbacks. When an event occurs, Node.js executes the associated handler.

eg whenever something happens, such as an HTTP request arriving, a file being read, a database operation completing, or a timer expiring, Node.js can trigger a corresponding callback or event handler.

#### **1. How does it work?**

1. An event occurs, such as an HTTP request, file completion or user action.
2. Node.js detects the event.
3. A callback or event handler is registered to handle it.
4. When the event is ready, its handler is scheduled for execution.
5. The Event Loop executes the callback when the JavaScript thread is available.

#### **2. Example using EventEmitter**

Node.js provides a built-in module called `events`.

```js
const EventEmitter = require("events");

const emitter = new EventEmitter();

// Register event listener
emitter.on("userCreated", (user) => {
  console.log("User created:", user.name);
});

// Trigger event
emitter.emit("userCreated", {
  name: "Amit"
});
```

**Output:**

```
User created: Amit
```

Here:

- `on()` registers an event listener.
- `emit()` triggers an event.
- The callback executes when the event is emitted.

Below is real example, when it is executing the file code, fs is event and callback function is registered, when fs is completed then callback is called

```js
const fs = require('fs');

console.log('1. Start');

fs.readFile('test.txt', 'utf8', (err, data) => {
    if (err) throw err;

    console.log('3. File reading completed');
});

console.log('2. End');
```

"Node.js follows an event-driven architecture where execution is driven by events such as incoming HTTP requests, file operations, timers, and database responses. When Node.js encounters an asynchronous operation, it delegates the operation to the underlying system or libuv instead of blocking the main JavaScript thread. Once the operation completes, its callback or continuation is scheduled for execution. The event loop coordinates the execution of these callbacks when the call stack is available. This allows Node.js to handle multiple concurrent requests efficiently without creating a separate JavaScript thread for every request."

<br>

> ### What is the global object in Node.js?

<details>

The **global object** in Node.js provides values and functions accessible throughout your application without importing them.

You can access it through **`globalThis`** (standard JavaScript) or **`global`** (Node.js-specific):

```js
console.log(globalThis === global); // true

// Examples of globally available APIs:
console.log(process.version);
setTimeout(() => console.log('Hello!'), 1000);
```

Common globals include:

| Global | Purpose |
|---|---|
| `console` | Log messages and errors |
| `process` | Access process information and environment variables |
| `Buffer` | Work with binary data |
| `setTimeout()` | Schedule a callback after a delay |
| `setInterval()` | Schedule repeated callbacks |

</details>

<br>

> ### What is global object in Node.js?

<details>

The global object in Node.js provides variables and functions that are available in all modules without requiring them.

**Common Global Objects:**
- `__dirname` - Current directory
- `__filename` - Current file
- `console` - Console functions
- `process` - Process information
- `Buffer` - Binary data
- `setTimeout`, `setInterval`, `setImmediate`
- `require()` - Import modules

```javascript
// Global variables
console.log(__dirname); // Current directory path
console.log(__filename); // Current file path
console.log(process.version); // Node.js version

// Custom global variables (not recommended)
global.myVariable = 'Hello';
console.log(myVariable); // Accessible anywhere

// Process object
console.log(process.env.NODE_ENV); // Environment variables
console.log(process.argv); // Command line arguments
console.log(process.pid); // Process ID

// Console
console.log('Log message');
console.error('Error message');
console.warn('Warning message');
console.time('label');
console.timeEnd('label');
```
</details>


<br>

> ### How can you monitor the performance of a Node.js app?

`Cloudwatch k ander logs` and `logs group` use karte h - node k loges k liye

`Cloudwatch k Dashbard` me hum cpu usage, memory and other things dekhte h


In AWS CloudWatch, you can monitor your Node.js application's performance using **CloudWatch Metrics, Dashboards, Logs, and Alarms**.

This `dashboard` helps you monitor:

- CPU Utilization – How much CPU your Node.js application is consuming.
- Memory Utilization – How much RAM your application is using (requires CloudWatch Agent or custom metrics).
- Network In/Out – Incoming and outgoing network traffic.
- Disk Read/Write – Disk activity.
- Request Count – Number of API requests (requires custom metrics or an integrated service).
- Response Time – API response latency (requires custom metrics or application instrumentation).

![AWS Enhanced Observability with CloudWatch Logs Insights ML | by Nitesh | Medium](https://images.openai.com/static-rsc-4/YLLPGJTjCk7AMe35jE82NWfFYUZhcVAWE76AAquqYAgJ1C3nhoOq4zJ-iSq1jLrbKNcWqKyGTffNHdOaCy6fb0dLvwGP610vuGp7SlMyqgSG16XNP7MJzTy5rAdWfQy8TBkm2mLIJ9VwwxCeK1z-B5-HXH02jAjPhgQgrbRBpz4?purpose=inline)


#### CloudWatch Metrics – Server Health

![Using OpsWatch to Create a Single Pane of Prometheus Metrics from Multiple Non-Native Sources | AWS Partner Network (APN) Blog](https://images.openai.com/static-rsc-4/cwneachsDSuFLaRCqU99GR09WozDauCq366Vw0rwsvB0H_FglIryHMpqrXc-J-hQB5YTXUUWKDTne6O7Av9dPevM9egrZv9Vd6K1lQvmngATwIWuCHu0NrBhuuZ6eIXB20NC3qhFOkh_ZTBz4ZLZ9CCdfZ7nptPJy7re4kJUiAk?purpose=inline)

![AWS Cloudwatch Monitoring & Alerts using Bash Scripts | The Mythical Engineer](https://images.openai.com/static-rsc-4/C46x1_3IvoVevfhffaoz-587ifKHA1VzEuvvCN3C39STt-Q14NF4l2LGB6EaaQB-_Y0egymSGEU-9S8fX5kS7xhCJfgX9Ry41ZI2CHqe9z56M34knwM1Frma5_I-ePeWLwwl1G9SXeThSNEIhouaYjkV3om4EP-lblbFi0hG08Q?purpose=inline)


Important metrics:

| Metric               | What it tells you |
| -------------------- | ----------------- |
| CPUUtilization       | CPU consumption   |
| MemoryUtilization    | RAM consumption   |
| NetworkIn            | Incoming traffic  |
| NetworkOut           | Outgoing traffic  |
| StatusCheckFailed    | EC2 health issues |
| DiskSpaceUtilization | Disk usage        |

Note: EC2 does not automatically publish memory utilization to CloudWatch. You need the CloudWatch Agent.

#### CloudWatch Alarms – Performance Alerts

![7 AWSome ways to use AWS Chatbot | AWS Cloud Operations Blog](https://images.openai.com/static-rsc-4/ppY2ALQFagZ14bRjW3nNebKig-blfZ6vWpFUK24qW9hdZP30vC-gJ1iXRpxDfTJwBOuECvAafhPlqtZLOLkSggGLBdnayLZB2_KtVGzObDhiR51-bZgET0ZCY01WKBDvKF8vZTg8ndD4OeBoUdxbKsw3jVcjTsRqGQ_RYlzv-gs?purpose=inline)

Suppose your Node.js application is running on EC2.

You can configure alarms:

- CPU utilization greater than 80%.
- Memory utilization greater than 85%.
- Too many HTTP 500 errors.
- High API response time.
- Disk utilization greater than 90%.

When a threshold is crossed, CloudWatch can trigger an SNS notification.

#### Real-world Node.js monitoring architecture

![AWS CloudWatch Monitoring on EC2 — A Complete Hands-On Lab](https://images.openai.com/static-rsc-4/3mtWmxems8D0NLcu_wcVPXjHC-JlhjHf-1z7Z7dgTBV28gW--cpna-ZM6wn5Cbyfa0C1lZA0FVuWB1tSZ-Ty7Id70dEW7Yi2dud0Tw5wo4zC1dzMiC9dxH6sJa6xhXe6B4QagIlaW6J9PZive5_reB9kbFaABHG1Dvf0Esuv-GI?purpose=inline)

<br>

> ### What is clustering in Node.js and how does it work?

video - https://www.youtube.com/watch?v=JoPZ9gEvpz8

**Clustering lets a Node.js application use multiple CPU cores by running multiple worker processes that share a server port.** Each worker has its own JavaScript event loop, V8 instance, and memory.

It works like this:

1. A **primary process** creates workers using `cluster.fork()`.
2. Each worker runs the application and calls `server.listen()` on the same port.
3. Incoming **connections** are distributed among workers—round-robin by default on most platforms; Windows defaults to OS-managed distribution.
4. Workers communicate with the primary through IPC. If a worker crashes, other workers continue serving, but replacement requires application or supervisor logic. [Node.js cluster documentation](https://nodejs.org/api/cluster.html#how-it-works)

For a production system, I’d pay attention to:

- **Shared state:** Sessions and caches stored in one worker aren’t visible to others. Use an external store when consistency is required.
- **Resource limits:** Every worker creates its own database pool. Four workers with ten connections each can consume forty database connections.
- **Lifecycle:** Drain connections during shutdown and prevent uncontrolled restart loops.

Clustering increases service capacity; it **doesn’t make an individual CPU-heavy request faster**. Worker threads suit parallel computation within a process. If deployment infrastructure already manages multiple application instances, I’d assess whether adding clustering provides a benefit.

<br>

### How can you prevent memory leaks in a Node.js application?

- **Unbounded caches and collections:** Set size limits and eviction policies. Ensure expired entries are actually removed.
- **Event listeners:** Remove listeners when their owner finishes. Use `.once()` where appropriate, but clean up if the event never occurs. Investigate `MaxListenersExceededWarning` before increasing the limit. [EventEmitter documentation](https://nodejs.org/api/events.html#eventsdefaultmaxlisteners)
- **Timers and closures:** Clear timers during cleanup and avoid long-lived callbacks retaining entire request objects or large buffers.
- **Unfinished operations:** Apply timeouts and cancellation, bound concurrency, and release resources in `finally`.
- **Excessive buffering:** Stream large payloads and respect backpressure. Growing queues can exhaust memory even without a traditional leak. [Node.js backpressure guide](https://nodejs.org/learn/modules/backpressuring-in-streams)


**To verify a fix**, I’d run a sustained, repeatable workload and check whether the heap baseline stabilizes across garbage collections. I’d compare heap snapshots and inspect retaining paths to identify what keeps growing. [Heap snapshot guide](https://nodejs.org/learn/diagnostics/memory/using-heap-snapshot)



### How do you detect and prevent memory leaks?

Memory leaks occur when memory that is no longer needed is not released. Node.js provides several tools to detect and prevent them.

**Common Causes:**
- Global variables
- Forgotten timers/callbacks
- Event listeners not removed
- Closures holding references
- Large caches without limits

```javascript
// ❌ MEMORY LEAK EXAMPLES

// 1. Global variables
global.cache = {};
function addToCache(key, value) {
  global.cache[key] = value; // Never cleared
}

// 2. Forgotten timers
function startTimer() {
  setInterval(() => {
    console.log('Running...');
  }, 1000);
  // Timer never cleared
}

// 3. Event listeners
const EventEmitter = require('events');
const emitter = new EventEmitter();

function addListener() {
  emitter.on('event', () => {
    console.log('Event fired');
  });
  // Listener never removed
}

// 4. Closures
function createLeak() {
  const largeData = new Array(1000000).fill('data');
  return function() {
    console.log(largeData[0]); // Holds reference to largeData
  };
}

// ✅ PREVENTING MEMORY LEAKS

// 1. Clear timers
function startTimerSafe() {
  const timer = setInterval(() => {
    console.log('Running...');
  }, 1000);
  
  // Clear when done
  setTimeout(() => {
    clearInterval(timer);
  }, 10000);
  
  return timer;
}

// 2. Remove event listeners
function addListenerSafe() {
  const handler = () => console.log('Event fired');
  emitter.on('event', handler);
  
  // Remove when done
  return () => emitter.removeListener('event', handler);
}

// 3. Use WeakMap/WeakSet
const weakCache = new WeakMap();
function addToWeakCache(obj, value) {
  weakCache.set(obj, value);
  // Automatically garbage collected when obj is no longer referenced
}

// 4. Limit cache size
class LRUCache {
  constructor(maxSize) {
    this.maxSize = maxSize;
    this.cache = new Map();
  }
  
  set(key, value) {
    if (this.cache.size >= this.maxSize) {
      const firstKey = this.cache.keys().next().value;
      this.cache.delete(firstKey);
    }
    this.cache.set(key, value);
  }
  
  get(key) {
    return this.cache.get(key);
  }
}

// DETECTING MEMORY LEAKS

// 1. Using process.memoryUsage()
function monitorMemory() {
  const usage = process.memoryUsage();
  console.log({
    rss: `${Math.round(usage.rss / 1024 / 1024)} MB`,
    heapTotal: `${Math.round(usage.heapTotal / 1024 / 1024)} MB`,
    heapUsed: `${Math.round(usage.heapUsed / 1024 / 1024)} MB`,
    external: `${Math.round(usage.external / 1024 / 1024)} MB`
  });
}

setInterval(monitorMemory, 5000);

// 2. Using heap snapshots
const v8 = require('v8');
const fs = require('fs');

function takeHeapSnapshot() {
  const filename = `heap-${Date.now()}.heapsnapshot`;
  const snapshot = v8.writeHeapSnapshot(filename);
  console.log('Snapshot written to', snapshot);
}

// 3. Using Node.js --inspect flag
// Run: node --inspect app.js
// Open chrome://inspect in Chrome
// Take heap snapshots and compare

// 4. Using clinic.js
// npm install -g clinic
// clinic doctor -- node app.js
// clinic heapprofiler -- node app.js

// 5. Monitor with process events
process.on('warning', (warning) => {
  console.warn(warning.name);
  console.warn(warning.message);
  console.warn(warning.stack);
});

// 6. Set memory limits
// node --max-old-space-size=4096 app.js

// Best practices
// - Use 'use strict'
// - Avoid global variables
// - Clean up timers and listeners
// - Use WeakMap/WeakSet for caches
// - Implement cache size limits
// - Monitor memory in production
// - Use proper error handling
```

<br>

> ### What are some common security best practices for Node.js applications?

1. **Validate input and prevent injection.** Validate request bodies, parameters, and headers against schemas. Use parameterized SQL, escape rendered output appropriately, and avoid passing user input into shell commands.

2. **Enforce authorization on every operation.** Authentication identifies the caller; authorization determines which records and actions they can access. For `/orders/:id`, verify ownership or permissions—not just whether the user has a valid token. [OWASP Node.js guidance](https://cheatsheetseries.owasp.org/cheatsheets/Nodejs_Security_Cheat_Sheet.html)

3. **Protect credentials and sessions.** Hash passwords with Argon2id using appropriate parameters. Use `Secure`, `HttpOnly`, and suitable `SameSite` cookie settings, plus CSRF protection where required. [Password storage guidance](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), [session guidance](https://cheatsheetseries.owasp.org/cheatsheets/Nodejs_Security_Cheat_Sheet.html)

4. **Limit resource consumption.** Set request-body limits, header/request timeouts, rate limits, and concurrency bounds. Watch for expensive regexes, large JSON parsing, and synchronous work that can block the event loop. [Node.js security guidance](https://nodejs.org/learn/getting-started/security-best-practices)

5. **Manage dependencies deliberately.** Use a supported Node.js release, commit lockfiles, scan dependencies in CI, and review vulnerabilities for actual exposure before applying fixes.

6. **Protect secrets and minimize privileges.** Use a secrets manager, rotate credentials, restrict database permissions, and run the application without unnecessary OS privileges.

7. **Secure HTTP and browser interactions.** Use HTTPS, configure security headers through Helmet, and restrict CORS to required origins. CORS does not replace authorization.

8. **Log and test security failures.** Redact credentials and tokens, avoid exposing stack traces, audit sensitive actions, and test unauthorized access and abuse cases. [OWASP application security guidance](https://cheatsheetseries.owasp.org/cheatsheets/Nodejs_Security_Cheat_Sheet.html)

<br>

> ### What are WebSockets and how do they work with Node.js?

**WebSockets provide a persistent, bidirectional connection between a client and server.** Either side can send messages at any time, making them useful for chat, multiplayer games, and live dashboards.

The usual HTTP/1.1 connection flow is:

1. The client sends an HTTP request asking to upgrade to WebSocket.
2. The server accepts with **`101 Switching Protocols`**.
3. Both sides exchange text or binary messages over the established connection.
4. The connection remains open until closed or interrupted.

Node.js handles socket activity through its event loop, allowing many connections without assigning a dedicated thread to each one. For a WebSocket server, a library such as **`ws`** handles the protocol and exposes connection and message events. [Node.js WebSocket guide](https://nodejs.org/learn/getting-started/websocket), [`ws` documentation](https://github.com/websockets/ws)

In production, I’d address:

- **Security:** Use `wss://`, authenticate connections, validate browser origins, and authorize individual operations.
- **Connection health:** Use ping/pong heartbeats to detect broken connections.
- **Resource control:** Limit message sizes, rates, and outgoing buffers for slow clients.
- **Recovery:** Implement reconnect behavior and application-level replay where messages must survive disconnects.
- **Scaling:** Each connection belongs to one instance; coordinate broadcasts across instances through a shared messaging layer.

**Note:** A common interview distinction: **Socket.IO adds its own protocol and features**, including reconnection, rooms, and acknowledgments. A plain WebSocket client cannot communicate directly with a Socket.IO server. [Socket.IO documentation](https://socket.io/docs/v4/)

<br>

> ### How do you set up a WebSocket server in Node.js?

<details>

Use **`ws`** to handle the WebSocket handshake, connections, and messages. Here’s a minimal echo server.

1. **Install the package:**

   ```bash
   npm install ws
   ```

2. **Create `server.cjs`:**

   ```js
   const { WebSocketServer } = require('ws');

   const wss = new WebSocketServer({
     port: 8080,
     maxPayload: 64 * 1024 // Maximum message size: 64 KiB.
   });

   wss.on('error', console.error);

   wss.on('connection', (socket) => {
     console.log('Client connected');

     socket.on('error', console.error);

     socket.on('message', (data, isBinary) => {
       // Echo the message, preserving its text/binary type.
       socket.send(data, { binary: isBinary });
     });

     socket.on('close', () => {
       console.log('Client disconnected');
     });
   });

   wss.on('listening', () => {
     console.log('Listening on ws://localhost:8080');
   });
   ```

3. **Start it:**

   ```bash
   node server.cjs
   ```

4. **Connect from a browser frontend served over local HTTP:**

   ```js
   const socket = new WebSocket('ws://localhost:8080');

   socket.addEventListener('open', () => {
     socket.send('Hello from the client!');
   });

   socket.addEventListener('message', (event) => {
     console.log('Received:', event.data);
   });

   socket.addEventListener('error', console.error);
   ```

The server accepts the upgrade automatically, creates a socket for each client, and handles incoming messages through events. You can also attach `ws` to an existing HTTP server. [`ws` documentation](https://github.com/websockets/ws)

**For production**, I’d authenticate and validate browser origins before accepting the upgrade, authorize message operations, use `wss://`, add ping/pong heartbeats, bound outgoing buffers, and drain connections during deployment. Those controls turn the basic server into something suitable for sustained traffic.

</details>

<br>

> ### How can you create a simple TCP server in Node.js?

<details>

Use Node.js’s built-in **`net` module**. It creates TCP servers without HTTP routing or headers.

Save this as `server.cjs`:

```js
const net = require('node:net');

const server = net.createServer((socket) => {
  console.log('Client connected');

  socket.on('error', (error) => {
    console.error('Socket error:', error.message);
  });

  // Echo incoming bytes back to the client.
  // pipe() handles stream backpressure.
  socket.pipe(socket);
});

server.on('error', (error) => {
  console.error('Server error:', error.message);
});

server.listen(4000, '127.0.0.1', () => {
  console.log('TCP server listening on port 4000');
});
```

Run it:

```bash
node server.cjs
```

To test it, save this as `client.cjs` and run it in another terminal:

```js
const net = require('node:net');

const client = net.createConnection({
  host: '127.0.0.1',
  port: 4000
}, () => {
  client.end('Hello TCP!\n');
});

client.on('data', (chunk) => process.stdout.write(chunk));
client.on('error', console.error);
```

```bash
node client.cjs
```

The client prints `Hello TCP!`.

**The important interview detail:** TCP is an ordered byte stream, with **no message boundaries**. One write can arrive across multiple `data` events, and multiple writes can arrive together. For a real application protocol, define framing—for example, newline-delimited messages or length-prefixed payloads—and enforce buffer limits.

For production, also handle idle timeouts, connection limits, graceful shutdown, and TLS through `node:tls` when encryption is required.

</details>

<br>

> ### What is REPL in Node.js?

<details>

**REPL stands for Read–Eval–Print Loop.** It’s Node.js’s interactive JavaScript environment:

- **Read:** Accept an expression or statement.
- **Eval:** Execute it.
- **Print:** Display the result.
- **Loop:** Wait for the next input.

Start it by running `node` without a filename:

```bash
node
```

Then enter JavaScript:

```js
> const price = 100;
undefined

> price * 1.18
118

> await Promise.resolve('Hello')
'Hello'
```

</details>

<br>

> ### Explain the role of a reverse proxy with Node.js applications.

A **Reverse Proxy** is a server that sits between the client (browser) and the Node.js application server. It receives incoming client requests and forwards them to the appropriate backend server.

In production, we generally use reverse proxies like **Nginx, Apache, or HAProxy** in front of Node.js applications.

#### **How does it work?**

[Let’s Encrypt using CertBot. To start off, I run an NGINX web… | by Anmol Agrawal | Medium](https://images.openai.com/static-rsc-4/d_tSISpnMVwop_JXn1-WDMyKBbsG9-JUgzWf7kCa9cDIwkuFvFQH-jZD3cZpTSM-6RpbPGmiB5PEoVbyVUwnWuaZbXUi5wd0b1rOiYBg3oaXP-yk3KuHc9I3v3zn9oo20hX659ECyQzwYSBc02GWhh5eaSnTFxmzLIEbRdncFwo?purpose=inline)

[anmode.medium.com](https://anmode.medium.com/lets-encrypt-using-certbot-414708fc36a7?utm_source=chatgpt.com)

1. The client sends an HTTP request to the reverse proxy.
2. The reverse proxy receives the request.
3. It forwards the request to the appropriate Node.js server.
4. The Node.js application processes the request and sends the response back.
5. The reverse proxy forwards the response to the client.

#### **Why do we use a reverse proxy?**

1. **Load Balancing:** Distributes incoming requests across multiple Node.js instances to handle high traffic.
2. **SSL Termination:** Handles HTTPS encryption/decryption, so Node.js doesn't need to manage SSL certificates directly.
3. **Security:** Hides internal Node.js server details and can block suspicious requests.
4. **Caching:** Caches static files or frequently requested responses to reduce backend workload.
5. **Compression:** Compresses responses using Gzip or Brotli to reduce data transfer.
6. **Rate Limiting:** Limits the number of requests from a client to protect the application.
7. **Routing:** Routes requests to different services based on URL paths, domains, or other rules.
8. **High Availability:** Can distribute traffic across healthy instances if one Node.js server goes down.

#### **Example: Node.js with Nginx**

Suppose we have two Node.js instances:

- Instance 1: `localhost:3000`
- Instance 2: `localhost:3001`

Nginx can distribute incoming requests between these instances.

Example Nginx configuration:

```
upstream node_backend {
    server localhost:3000;
    server localhost:3001;
}

server {
    listen 80;

    location / {
        proxy_pass http://node_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Here, Nginx receives requests on port 80 and forwards them to one of the available Node.js instances.

<br>
<br>

> ### How do Node.js streams enhance performance?

video - https://www.youtube.com/watch?v=64LJJhT6Ybo

**Streams in Node.js enhance performance by processing data in small chunks instead of loading the entire data into memory at once.** This makes streams memory-efficient, faster for large data processing, and suitable for handling files, videos, network requests, and other large datasets.

<br>

#### How do streams work?

Suppose we need to read a 1 GB file.

- **Without streams:** Node.js loads the entire 1 GB file into memory before processing it.
- **With streams:** Node.js reads the file in small chunks, processes each chunk, and continues reading the next chunk.

![“Streams & Buffers in Node.js: Handling Data the Smart Way” | by MD. JAOADUL ISLAM | Apr, 2026 | Medium](https://images.openai.com/static-rsc-4/ISAReTFQ53CpHMiB8QnO2hCAMAziZ0zIwoiJ95WTS1pMdOBbGOKVt-sRiv_-sbTxnW7outIL4zfxxn-YkLRJRafvOvhyqCPqy-HHbZZBEqAvkBjUuRH8Slkr62ZtlSdWS1SDW9Qnx5o08bNxZppaP0rUjYEALjRx-rFXW_1dLFk?purpose=inline)

<br>

#### How do streams improve performance?

1. **Memory Efficiency:** Instead of loading the entire file into memory, streams process small chunks.
2. **Faster Processing:** Data processing can start before the entire file is loaded.
3. **Better Scalability:** Multiple requests involving large files can be handled without consuming excessive memory.
4. **Reduced Latency:** We can start sending data to the client while the remaining data is still being processed.
5. **Backpressure Handling:** Streams automatically manage the data flow when the destination is slower than the source, preventing excessive memory usage.

What is backpressure handlng : When data is being produced faster than it can be consumed, backpressure tells the producer to slow down until the consumer is ready to receive more data

<br>

#### Types of streams in Node.js

| Stream    | Purpose                                              |
| --------- | ---------------------------------------------------- |
| Readable  | Reads data (e.g., reading a file)                    |
| Writable  | Writes data (e.g., writing a file)                   |
| Duplex    | Reads and writes data (e.g., TCP socket)             |
| Transform | Reads, modifies, and writes data (e.g., compression) |

#### **Example**

**Without streams:**

```js
const fs = require('fs');

const data = fs.readFileSync('large-file.txt');

console.log(data);
```

Here, the entire file is loaded into memory.

**With streams:**

```js
const fs = require('fs');

const readStream = fs.createReadStream('large-file.txt');

readStream.on('data', (chunk) => {
    console.log('Received chunk:', chunk.length);
});

readStream.on('end', () => {
    console.log('File reading completed');
});
```

Here, the file is read in chunks, reducing memory consumption.

<br>
<br>

> ### What is backpressure in Node.js streams, and how do you handle it using pipe()

**Backpressure in Node.js streams occurs when a Writable stream cannot process data as fast as a Readable stream produces it.**

In simple words, the data producer is faster than the data consumer. If we don't handle this situation, data can accumulate in memory, increasing memory consumption and potentially causing performance issues.

#### 1. How does backpressure happen?

Suppose we are transferring a large file or downloading/uploading :

- Readable stream produces data at 10 MB/sec.
- Writable stream can process data at only 2 MB/sec.
- The remaining data starts accumulating in memory.
- If this continues, memory consumption keeps increasing.


#### 2. How do we handle backpressure using `pipe()`?

Node.js provides the `pipe()` method to automatically manage backpressure between Readable and Writable streams.

**Example:**

```js
const fs = require('fs');

const readable = fs.createReadStream('large-file.txt');

const writable = fs.createWriteStream('output.txt');

readable.pipe(writable);
```

**How does&#x20;**`pipe()`**&#x20;handle it?**

1. Readable stream starts producing data.
2. Writable stream receives and processes the chunks.
3. If the Writable stream's internal buffer becomes full, its `write()` method returns `false`.
4. The Readable stream pauses automatically.
5. Once the Writable stream processes enough buffered data and emits `drain`, the Readable stream resumes.
6. This process continues until all data is transferred.


#### 4. What if we don't use `pipe()`?

If we manually read chunks and write them without checking the return value of `write()`, data can accumulate in the Writable stream's buffer.

We need to manually handle backpressure:

```js
readable.on('data', (chunk) => {
    const canContinue = writable.write(chunk);

    if (!canContinue) {
        readable.pause();
    }
});

writable.on('drain', () => {
    readable.resume();
});
```

<br>

> ### What is piping in Node.js?

Piping is a mechanism to connect the output of one stream to the input of another stream, enabling efficient data transfer without loading all data into memory.

```javascript
const fs = require('fs');
const zlib = require('zlib');

// Basic piping
const readStream = fs.createReadStream('input.txt');
const writeStream = fs.createWriteStream('output.txt');

readStream.pipe(writeStream);

// Multiple pipes (chaining)
fs.createReadStream('input.txt')
  .pipe(zlib.createGzip())
  .pipe(fs.createWriteStream('input.txt.gz'));

// HTTP response piping
const http = require('http');
http.createServer((req, res) => {
  const stream = fs.createReadStream('large-file.pdf');
  stream.pipe(res);
}).listen(3000);

// Error handling in pipes
const pipeline = require('stream').pipeline;

pipeline(
  fs.createReadStream('input.txt'),
  zlib.createGzip(),
  fs.createWriteStream('input.txt.gz'),
  (err) => {
    if (err) {
      console.error('Pipeline failed:', err);
    } else {
      console.log('Pipeline succeeded');
    }
  }
);

// Transform stream in pipe
const { Transform } = require('stream');

const upperCase = new Transform({
  transform(chunk, encoding, callback) {
    this.push(chunk.toString().toUpperCase());
    callback();
  }
});

fs.createReadStream('input.txt')
  .pipe(upperCase)
  .pipe(fs.createWriteStream('output.txt'));
```

<br>

> ### What is Buffer in Node.js?

**Buffer in Node.js is a built-in class used to handle binary data directly in memory.** It allows us to work with data such as images, videos, files, TCP packets, and other binary content.

JavaScript traditionally works with strings and objects, but Node.js needs to handle raw binary data efficiently. Buffer provides this capability.

#### 1. Why do we need Buffer?

Suppose we are reading an image or video file.

- The file contains binary data (bytes), not normal readable text.
- Node.js uses Buffer to temporarily store and manipulate these bytes in memory.
- We can then process, modify, transfer, or write that binary data.

#### 2. How to create a Buffer?

**Using&#x20;**`Buffer.from()`

```js
const buffer = Buffer.from('Hello');

console.log(buffer);
console.log(buffer.toString());
```

Output:

```
<Buffer 48 65 6c 6c 6f>
Hello
```

Here, each hexadecimal value represents a byte.

**Using&#x20;**`Buffer.alloc()`

```js
const buffer = Buffer.alloc(5);

console.log(buffer);
```

Output:

```
<Buffer 00 00 00 00 00>
```

It creates a buffer of 5 bytes initialized with zero.

**Using&#x20;**`Buffer.allocUnsafe()`

```
const buffer = Buffer.allocUnsafe(5);
```

It allocates 5 bytes without initializing them. It is faster in some cases, but the buffer may contain old memory data. Always overwrite it before using or exposing its contents.

#### 3. Where do we use Buffer in Node.js?

1. **File Handling:** Reading and writing binary files such as images and PDFs.
2. **Streams:** Streams use Buffer chunks to transfer binary data.
3. **Network Communication:** Handling raw TCP data and network packets.
4. **File Uploads:** Processing uploaded images, videos, and documents.
5. **Encoding/Decoding:** Converting binary data into formats such as UTF-8, Base64, and hexadecimal.

#### 4. Buffer vs Stream

| Buffer                                         | Stream                                   |
| ---------------------------------------------- | ---------------------------------------- |
| Stores binary data in memory                   | Processes data in chunks                 |
| Works with a complete or partial block of data | Handles continuous data flow             |
| Useful for manipulating binary data            | Useful for large files and data transfer |
| Can consume more memory for large files        | More memory-efficient for large files    |

<br>

### What is the difference between readFile and createReadStream?

<details>

| readFile | createReadStream |
|----------|------------------|
| Reads entire file into memory | Reads file in chunks |
| Not suitable for large files | Suitable for large files |
| Simple to use | More complex |
| Returns all data at once | Returns data in streams |
| Higher memory usage | Lower memory usage |

```javascript
const fs = require('fs');

// readFile - loads entire file
fs.readFile('large-file.txt', 'utf8', (err, data) => {
  if (err) throw err;
  console.log(data); // Entire file content
});

// createReadStream - reads in chunks
const readStream = fs.createReadStream('large-file.txt', {
  encoding: 'utf8',
  highWaterMark: 16 * 1024 // 16KB chunks
});

readStream.on('data', (chunk) => {
  console.log('Chunk:', chunk.length);
});

readStream.on('end', () => {
  console.log('Finished reading');
});

// Practical example: Copy large file
const readStream = fs.createReadStream('source.txt');
const writeStream = fs.createWriteStream('destination.txt');
readStream.pipe(writeStream);
```

</details>

<br>

### How do you handle errors in Node.js?

Error handling in Node.js can be done using:

1. **Try-Catch** (for synchronous code)
2. **Callbacks** (error-first callbacks)
3. **Promises** (.catch())
4. **Async/Await** (try-catch)
5. **Event Emitters** (error events)
6. **Error Middleware** (Express.js)

<br>

### How do you optimize Node.js performance?

Performance optimization in Node.js involves multiple strategies at different levels.

1. USE CLUSTERING

<details>

```js
const cluster = require('cluster');
const os = require('os');

if (cluster.isMaster) {
  for (let i = 0; i < os.cpus().length; i++) {
    cluster.fork();
  }
} else {
  require('./app');
}
```

</details>

2. IMPLEMENT CACHING

<details>

```js
const NodeCache = require('node-cache');
const cache = new NodeCache({ stdTTL: 600 });

app.get('/api/data/:id', async (req, res) => {
  const cacheKey = `data_${req.params.id}`;
  
  // Check cache first
  const cached = cache.get(cacheKey);
  if (cached) {
    return res.json(cached);
  }
  
  // Fetch from database
  const data = await db.getData(req.params.id);
  
  // Store in cache
  cache.set(cacheKey, data);
  res.json(data);
});
```
</details>

3. USE COMPRESSION

<details>

```js
const compression = require('compression');
app.use(compression());
```
</details>

4. OPTIMIZE DATABASE QUERIES

<details>

```js
// ❌ BAD - N+1 query problem
async function getUsersWithPosts() {
  const users = await User.find();
  for (let user of users) {
    user.posts = await Post.find({ userId: user.id });
  }
  return users;
}

// ✅ GOOD - Single query with join
async function getUsersWithPostsOptimized() {
  return User.find().populate('posts');
}
```

</details>

5. USE STREAMS FOR LARGE DATA

<details>

```js
// ❌ BAD - Loads entire file into memory
app.get('/download', (req, res) => {
  const data = fs.readFileSync('large-file.zip');
  res.send(data);
});

// ✅ GOOD - Streams data
app.get('/download', (req, res) => {
  const stream = fs.createReadStream('large-file.zip');
  stream.pipe(res);
});
```
</details>


6. IMPLEMENT CONNECTION POOLING

<details>

```js
const { Pool } = require('pg');
const pool = new Pool({
  max: 20,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});
```

</details>

7. USE ASYNC/AWAIT PROPERLY

<details>

```js
// ❌ BAD - Sequential execution
async function fetchDataSlow() {
  const user = await getUser();
  const posts = await getPosts();
  const comments = await getComments();
  return { user, posts, comments };
}

// ✅ GOOD - Parallel execution
async function fetchDataFast() {
  const [user, posts, comments] = await Promise.all([
    getUser(),
    getPosts(),
    getComments()
  ]);
  return { user, posts, comments };
}
```

</details>

8. OPTIMIZE REGULAR EXPRESSIONS

<details>

```js
// ❌ BAD - Catastrophic backtracking
const badRegex = /^(a+)+$/;

// ✅ GOOD - Optimized
const goodRegex = /^a+$/;
```

</details>

9. USE WORKER THREADS FOR CPU-INTENSIVE TASKS

<details>

```js
const { Worker } = require('worker_threads');

app.post('/process-image', (req, res) => {
  const worker = new Worker('./image-processor.js', {
    workerData: req.body.image
  });
  
  worker.on('message', (result) => {
    res.json(result);
  });
});
```

</details>

10. IMPLEMENT RATE LIMITING

<details>

```js
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // limit each IP to 100 requests per windowMs
});

app.use('/api/', limiter);
```
</details>

11. OPTIMIZE JSON PARSING

<details>

```js
// Use fast-json-stringify for serialization
const fastJson = require('fast-json-stringify');
const stringify = fastJson({
  type: 'object',
  properties: {
    name: { type: 'string' },
    age: { type: 'number' }
  }
});

app.get('/user', (req, res) => {
  const user = { name: 'John', age: 30 };
  res.send(stringify(user));
});
```

</details>

12. USE PROFILING TOOLS
```js
// Run with profiling: node --prof app.js
// Process profiling data: node --prof-process isolate-*.log
```

13. MONITOR PERFORMANCE

14. LAZY LOAD MODULES

<details>

```js
// ❌ BAD - Load all modules upfront
const heavy1 = require('./heavy-module-1');
const heavy2 = require('./heavy-module-2');

// ✅ GOOD - Load only when needed
app.get('/feature1', (req, res) => {
  const heavy1 = require('./heavy-module-1');
  heavy1.process();
});
```
</details>

<br>

> ### How do you version an API

API versioning is a technique used to manage changes in an API without breaking existing clients.

For example, suppose you have a REST API:

```
GET /api/v1/users/123
```

It returns:

```js
{
  "id": 123,
  "name": "Pradeep Kumar"
}
```

Now your business requirement changes. You want to return `firstName` and `lastName` separately.

```
GET /api/v2/users/123
```

Response:

```js
{
  "id": 123,
  "firstName": "Pradeep",
  "lastName": "Kumar"
}
```

If you modify the existing API response, older frontend or mobile applications expecting `name` may break.

**Solution:** Maintain both API versions until consumers migrate to the newer version.

<br>

#### 2. Different ways to version an API

| Strategy              | Example                                 | When to use                                     |
| --------------------- | --------------------------------------- | ----------------------------------------------- |
| URL versioning        | `/api/v1/users`                         | Public REST APIs                                |
| Header versioning     | `API-Version: 2`                        | Internal or enterprise APIs                     |
| Media type versioning | `Accept: application/vnd.myapp.v2+json` | APIs using media-type negotiation               |
| Query parameter       | `/api/users?version=2`                  | Simple APIs, less preferred for major contracts |

<br>

#### Which approach would I choose?

For most REST APIs built with Node.js and Express, I prefer URL-based major versioning.

Why?

- Easy for frontend and backend developers to understand.
- Simple to test through Postman or curl.
- Easy to configure in API gateways and reverse proxies.
- Allows multiple versions to run simultaneously.
- Makes deprecation and migration easier to manage.

However, versioning strategy should be consistent across the organization.

<br>

#### 3. How I would implement API versioning in Node.js

One `mistake` developers make is `duplicating the entire backend for each API version`.

For example:

```
❌ Bad architecture

v1/
  userController.js
  userService.js
  userRepository.js

v2/
  userController.js
  userService.js
  userRepository.js
```

This can lead to duplication of business logic, bugs, and maintenance overhead.

Instead, I would separate the API contract from the business logic.

<br>

#### Recommended modular architecture

Version-specific API layer with shared business logic and persistence

Folder structure:

```js
src/
├── app.js
├── modules/
│   └── users/
│       ├── v1/
│       │   ├── user.routes.js
│       │   └── user.controller.js
│       ├── v2/
│       │   ├── user.routes.js
│       │   └── user.controller.js
│       ├── user.service.js
│       └── user.repository.js
└── middleware/
    └── errorHandler.js
```

Here:

- Controllers handle version-specific HTTP contracts.
- Services contain reusable business logic.
- Repositories handle database queries.
- Routes expose version-specific endpoints.

This structure helps prevent business logic duplication while supporting backward compatibility.

<br>

#### Step 1: Shared service

```js
// user.service.js
const getUserById = async (id) => {
  // Fetch user from repository/database
  return {
    id,
    firstName: "Pradeep",
    lastName: "Kumar",
  };
};

module.exports = { getUserById };
```

#### Step 2: V1 controller

```js
// v1/user.controller.js
const userService = require("../user.service");

const getUser = async (req, res, next) => {
  try {
    const user = await userService.getUserById(req.params.id);

    res.json({
      id: user.id,
      name: `${user.firstName} ${user.lastName}`,
    });
  } catch (error) {
    next(error);
  }
};

module.exports = { getUser };
```

#### Step 3: V2 controller

```js
// v2/user.controller.js
const userService = require("../user.service");

const getUser = async (req, res, next) => {
  try {
    const user = await userService.getUserById(req.params.id);

    res.json({
      id: user.id,
      firstName: user.firstName,
      lastName: user.lastName,
    });
  } catch (error) {
    next(error);
  }
};

module.exports = { getUser };
```

#### Step 4: Register version-specific routes

```js
// app.js
const express = require("express");
const app = express();

const v1Controller = require("./modules/users/v1/user.controller");
const v2Controller = require("./modules/users/v2/user.controller");

app.get("/api/v1/users/:id", v1Controller.getUser);
app.get("/api/v2/users/:id", v2Controller.getUser);

app.listen(3000);
```

Both versions call the same service, but each controller returns its own response contract. In a larger application, I would put route definitions in their respective `user.routes.js` files and mount the routers centrally.

<br>

#### 4. When should you create a new API version?

Not every change requires a new version. Versioning is primarily necessary when introducing breaking changes.&#x20;


| Change                                     | New major version? |
| ------------------------------------------ | ------------------ |
| Fix internal bug without changing contract | No                 |
| Improve database performance               | No                 |
| Add optional response field                | Usually no         |
| Rename or remove response field            | Yes                |
| Change response data type                  | Yes                |
| Remove an endpoint                         | Yes                |
| Make an optional request field mandatory   | Yes                |
| Change established endpoint behavior       | Potentially yes    |


#### 5. How do you manage old API versions in production?

In a large-scale application, I follow a defined API lifecycle:

V1 — Existing API

Supported

Existing clients continue functioning without changes.

V2 — New API

Preferred

Publish documentation, migration guide, and contract tests.

V1 — Deprecation

Scheduled

Notify consumers, track usage, and communicate the sunset date.

V1 — Retirement

Removed

Retire V1 after the migration window and agreed support period.

<br>

> ### Rate limting

Rate limiting is a technique used to control how many requests a client can make to an API within a specified period.


#### How does rate limiting work?

Before a request reaches the business logic, the rate limiter checks how much quota the caller has consumed.

If the limit is exceeded, it returns:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

The `Retry-After` header tells the client how long to wait before trying again.

<br>

#### Implement rate limiting in Node.js and Express

For a simple application, we can use `express-rate-limit`.

<details>

Installation:

```
npm install express express-rate-limit
```

Implementation:

```js
const express = require("express");
const { rateLimit } = require("express-rate-limit");

const app = express();

const apiLimiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 100,
  standardHeaders: "draft-8",
  legacyHeaders: false,
  message: {
    error: "Too many requests. Please try again later.",
  },
});

app.use("/api", apiLimiter);

app.get("/api/users", (req, res) => {
  res.json({ users: [] });
});

app.listen(3000);
```

This allows 100 requests per minute for each client identity tracked by the middleware, typically its IP address by default.

But this setup has an important limitation: its default in-memory store isn't shared across multiple Node.js instances.

</details>

<br>

#### How would I design it for a scalable production application?

Imagine your backend runs across three Node.js servers behind a load balancer.

#### Why Redis?

Suppose we allow 100 requests per minute per user.

Without a shared store:

- Server 1 allows 100 requests.
- Server 2 allows another 100.
- Server 3 allows another 100.

A user could potentially send 300 requests instead of 100.


#### Production implementation using Redis and rate-limit-redis

<details>

```
npm install express express-rate-limit rate-limit-redis redis
```

```js
const express = require("express");
const { rateLimit } = require("express-rate-limit");
const { RedisStore } = require("rate-limit-redis");
const { createClient } = require("redis");

async function startServer() {
  const app = express();

  const redis = createClient({
    url: process.env.REDIS_URL,
  });

  redis.on("error", (err) => {
    console.error("Redis error:", err);
  });

  await redis.connect();

  const limiter = rateLimit({
    windowMs: 60 * 1000,
    limit: 100,

    standardHeaders: "draft-8",
    legacyHeaders: false,

    store: new RedisStore({
      sendCommand: (...args) => redis.sendCommand(args),
      prefix: "rate-limit:api:",
    }),

    message: {
      error: "Rate limit exceeded",
    },
  });

  app.use("/api", limiter);

  app.get("/api/users", (req, res) => {
    res.json({ message: "Success" });
  });

  app.listen(3000);
}

startServer().catch(console.error);
```

</details>

<br>

#### Different endpoints should have different limits

I wouldn't apply one universal limit to every endpoint.

For example:

| API             | Illustrative limit  | Reason                           |
| --------------- | ------------------- | -------------------------------- |
| `POST /login`   | 5 attempts / minute | Brute-force protection           |
| `GET /products` | 100 / minute        | Normal browsing                  |
| `POST /orders`  | 10 / minute         | Prevent excessive order creation |
| `GET /reports`  | 5 / minute          | Resource-intensive operations    |

The exact values should be established using traffic metrics, business requirements, and load testing.

#### Important senior-level considerations

When designing rate limiting for production, I would also consider:

- API gateway: Enforce coarse-grained limits at the gateway or edge so abusive traffic is rejected before reaching application servers.
- Application layer: Apply additional user-specific or endpoint-specific limits.
- Redis failure: Decide whether to fail open or fail closed based on endpoint risk. For example, a public read API may prioritize availability, while an expensive sensitive operation may need stricter protection.
- Trusted client IP: Configure reverse-proxy trust carefully so clients cannot spoof rate-limit identities.
- Monitoring: Track rejected requests, Redis latency, error rates, and usage by endpoint.
- Multiple regions: A single-region Redis store does not automatically provide globally consistent limits across separate regional deployments.
- Layered protection: Rate limiting complements, but does not replace, authentication, authorization, WAF rules, and concurrency limits.

<br>

> ### API Backward Compatibility

API backward compatibility means ensuring that existing clients continue to work correctly even after the backend API is updated.

For example, suppose your React frontend or mobile application consumes this API:

```
GET /api/users/101
```

Response:

```js
{
  "id": 101,
  "name": "Rahul",
  "email": "rahul@example.com"
}
```

Now the business requires storing the first and last names separately.

If the backend suddenly changes the response to:

```js
{
  "id": 101,
  "firstName": "Rahul",
  "lastName": "Sharma"
}
```

The existing frontend may break because it expects `user.name`.

#### How would I handle this?

Instead of removing `name`, I would introduce additional fields while maintaining the existing contract.

```js
{
  "id": 101,
  "name": "Rahul Sharma",
  "firstName": "Rahul",
  "lastName": "Sharma",
  "email": "rahul@example.com"
}
```

Now:

- Older clients can continue using `name`.
- New clients can use `firstName` and `lastName`.
- We can gradually migrate existing consumers.

This is called an additive or non-breaking API change, assuming clients tolerate additional response fields.

<br>

#### Strategies to ensure backward compatibility

As a senior developer, I generally follow these strategies:

| Strategy                  | Purpose                                           |
| ------------------------- | ------------------------------------------------- |
| Additive API changes      | Add new fields without removing existing ones     |
| API versioning            | Isolate breaking changes using V1, V2, etc.       |
| Deprecation strategy      | Give consumers time to migrate                    |
| Consumer contract testing | Detect changes that break existing clients        |
| Expand-and-contract       | Safely evolve database and API contracts          |
| Default values            | Preserve behavior when optional fields are absent |
| Feature flags             | Gradually introduce new behavior                  |
| Monitoring and rollout    | Identify affected consumers before retirement     |

<br>

> ### Interviewer: What happens if a user successfully uploads a 500 MB file to S3, but the backend crashes before updating the database?

My approach would be:

1. Create a `PENDING` upload record before issuing the presigned URL.
2. Make completion processing idempotent.
3. Use S3 object events and a reconciliation worker to detect successfully uploaded files whose database status was not updated.
4. Verify ownership, size, content, and object existence before marking the file ready.
5. Clean up incomplete or abandoned uploads after a defined expiration period.

Key senior-level principle: Separate file transfer from business processing. Let object storage handle file bytes, the backend handle authorization and metadata, and background workers handle expensive processing.

<br>

> ### Supporting Multiple Data Formats in APIs

An API can be designed to accept and return different representations of the same data, depending on client requirements.

For example, an API might support:

- JSON — Web and mobile applications.
- XML — Legacy enterprise integrations.
- CSV — Reporting and data exports.
- Protocol Buffers — Compact binary communication between services.

#### Example

Suppose we have a user API:

```
GET /api/users/101
```

A React application requests JSON:

```
Accept: application/json
```

Response:

```json
{
  "id": 101,
  "name": "Rahul",
  "email": "rahul@example.com"
}
```

A legacy application requests XML:

```
Accept: application/xml
```

Response:

```js
<user>
  <id>101</id>
  <name>Rahul</name>
  <email>rahul@example.com</email>
</user>
```

Both responses represent the same user but use different serialization formats.

Important principle: The business logic remains the same. Only the representation changes.

#### What if the API doesn't support the requested format?

I would return:

```
HTTP/1.1 406 Not Acceptable
```

#### Recommended scalable architecture

I wouldn't create separate business services for JSON, XML, and CSV.

Instead, I would use a common internal representation and separate serialization logic.

This architecture follows the separation-of-concerns principle.

The service retrieves and processes data, while the serializer converts it into the format requested by the client.

#### Implementation in Node.js and Express

I would implement serialization using the Strategy Design Pattern, so adding a new format doesn't require changing business logic.

<details>

```js
// Recommended folder structure
src/
├── modules/
│   └── users/
│       ├── user.routes.js
│       ├── user.controller.js
│       ├── user.service.js
│       └── user.repository.js
├── serializers/
│   ├── json.serializer.js
│   ├── xml.serializer.js
│   └── index.js
├── middleware/
│   └── errorHandler.js
└── app.js
```

Step 1: Install dependencies
```
npm install express fast-xml-parser
```

Step 2: Create serializers
```js
// serializers/json.serializer.js

function serializeJSON(data) {
  return JSON.stringify(data);
}

module.exports = serializeJSON;
```

```js
// serializers/xml.serializer.js

const { XMLBuilder } = require("fast-xml-parser");

const builder = new XMLBuilder({
  ignoreAttributes: false,
});

function serializeXML(data) {
  return builder.build({
    user: data,
  });
}

module.exports = serializeXML;
```

Step 3: Create a serializer registry
```js
// serializers/index.js

const serializeJSON = require("./json.serializer");
const serializeXML = require("./xml.serializer");

const serializers = {
  "application/json": serializeJSON,
  "application/xml": serializeXML,
};

function serialize(data, contentType) {
  const serializer = serializers[contentType];

  if (!serializer) {
    throw new Error("Unsupported response format");
  }

  return serializer(data);
}

module.exports = { serialize };
```


Step 4: Implement the controller
```js
// modules/users/user.controller.js

const { serialize } = require("../../serializers");
const userService = require("./user.service");

async function getUser(req, res, next) {
  try {
    const contentType = req.accepts([
      "application/json",
      "application/xml",
    ]);

    if (!contentType) {
      return res.status(406).json({
        code: "NOT_ACCEPTABLE",
      });
    }

    const user = await userService.getUserById(
      req.params.id
    );

    if (!user) {
      return res.status(404).json({
        code: "USER_NOT_FOUND",
      });
    }

    // Include fields approved for API exposure.
    const response = {
      id: user.id,
      name: user.name,
      email: user.email,
    };

    res.vary("Accept");

    return res
      .status(200)
      .type(contentType)
      .send(serialize(response, contentType));
  } catch (error) {
    next(error);
  }
}
```

</details>

#### To deserialised we can use the JSON.parse(value)

Now the same endpoint can return JSON or XML depending on the `Accept` header.

<br>

> ### Should every API support multiple formats?

No. Supporting multiple formats should be driven by actual client requirements.

For example:

| Scenario                                       | My preference                                |
| ---------------------------------------------- | -------------------------------------------- |
| React + Node.js application                    | JSON                                         |
| Public API with legacy enterprise clients      | JSON + XML if required                       |
| Reporting and downloads                        | JSON for API data, CSV for exports           |
| Internal high-throughput service communication | Consider Protocol Buffers/gRPC               |
| Standard CRUD application                      | JSON only, unless another format is required |

Supporting unnecessary formats increases testing, documentation, maintenance, and security overhead.

<br>

> ### Interviewer: Suppose your API supports JSON and XML, and a client sends:

```
Accept: application/xml;q=0.9, application/json;q=1.0
```

Which response format should the API return?

Answer: The API should prefer JSON because it has a higher quality value (`q=1.0`) than XML (`q=0.9`), assuming both are supported and other negotiation factors are equal.

Quality values allow clients to express their preferred representation.

Key senior-level principle: Supporting multiple formats is not about duplicating APIs. It is about keeping the underlying business functionality independent of the data representation and using standardized HTTP content negotiation.


<br>

> ### Best practices for protecting sensitive data

| Practice                | Why it matters                                   |
| ----------------------- | ------------------------------------------------ |
| HTTPS/TLS               | Protects data transmitted over networks          |
| Authentication          | Verifies the identity of API consumers           |
| Authorization           | Restricts access to permitted resources          |
| Encryption at rest      | Protects stored sensitive information            |
| Data minimization       | Reduces unnecessary data exposure                |
| Password hashing        | Prevents plaintext password storage              |
| Secrets management      | Protects API keys and database credentials       |
| Input validation        | Reduces injection and malformed request risks    |
| Secure logging          | Prevents sensitive information appearing in logs |
| Token management        | Controls credential expiration and revocation    |
| Rate limiting           | Reduces automated abuse                          |
| Auditing and monitoring | Helps detect suspicious access                   |
| Data retention policies | Limits how long sensitive data is stored         |

<br>

> ### Transaction Management in API Endpoints

Transaction management is the process of ensuring that multiple related database operations are executed as a single logical unit, maintaining data integrity and consistency even when failures occur.

eg

1. Deduct ₹5,000 from User A.
2. Add ₹5,000 to User B.

If the first operation succeeds but the second fails, the system becomes inconsistent.

A database transaction ensures that either both operations succeed or neither operation is committed. This is called atomicity.

#### ACID properties of database transactions

Before discussing implementation, you should understand ACID.

| Property    | Meaning                                                               | Example                                       |
| ----------- | --------------------------------------------------------------------- | --------------------------------------------- |
| Atomicity   | All operations succeed or all roll back                               | Debit and credit happen together              |
| Consistency | Transactions preserve defined data rules                              | Balances obey constraints                     |
| Isolation   | Concurrent transactions interact according to the isolation level     | Simultaneous transfers don't corrupt balances |
| Durability  | Committed changes survive failures according to durability guarantees | Successful transfer remains recorded          |

<br>

### How can you manage multiple Node.js versions on the same machine?
We can use nvm

<br>

### Deployment

- Signup on AWS 
- Launch instance
- chmod 400 <secret>.pem
- ssh -i "devTinder-secret.pem" ubuntu@ec2-43-204-96-49.ap-south-1.compute.amazonaws.com
- Install Node version 16.17.0
- Git clone
- Frontend    
    - npm install  -> dependencies install
    - npm run build
    - sudo apt update
    - sudo apt install nginx
    - sudo systemctl start nginx
    - sudo systemctl enable nginx
    - Copy code from dist(build files) to /var/www/html/
    - sudo scp -r dist/* /var/www/html/
    - Enable port :80 of your instance
- Backend
    - updated DB password
    - allowed ec2 instance public IP on mongodb server
    - npm intsall pm2 -g
    - pm2 start npm --name "devTinder-backend" -- start
    - pm2 logs
    - pm2 list, pm2 flush <name> , pm2 stop <name>, pm2 delete <name>
    - config nginx - /etc/nginx/sites-available/default
    - restart nginx - sudo systemctl restart nginx
    - Modify the BASEURL in frontend project to "/api"


<br>

### Ngxinx config: 

```
Frontend = http://43.204.96.49/
Backend = http://43.204.96.49:7777/

Domain name = devtinder.com => 43.204.96.49

Frontend = devtinder.com
Backend = devtinder.com:7777 => devtinder.com/api

nginx config : 

server_name 43.204.96.49;

location /api/ {
    proxy_pass http://localhost:7777/;  # Pass the request to the Node.js app
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
}
```
<br>

### Addding a custom Domain name
- purchased domain name from godaddy
- signup on cloudflare & add a new domain name
- change the nameservers on godaddy and point it to cloudflare
- wait for sometime till your nameservers are updated ~15 minutes
- DNS record: A devtinder.in 43.204.96.49
- Enable SSL for website 

<br>

### Sending Emails via SES
- Create a IAM user
- Give Access to AmazonSESFullAccess
- Amazon SES: Create an Identity
- Verify your domain name
- Verify an email address identity
- Install AWS SDK - v3 
- Code Example https://github.com/awsdocs/aws-doc-sdk-examples/tree/main/javascriptv3/example_code/ses#code-examples
- Setup SesClient
- Access Credentials should be created in IAm under SecurityCredentials Tab
- Add the credentials to the env file
- Write code for SESClient
- Write code for Sending email address
- Make the email dynamic by passing more params to the run function

    ```js
    const sendEmail = require("../utils/sendEmail");

    requestRouter.post(
        "/request/send/:status/:toUserId",
        userAuth,
        async (req, res) => {
            try {
            const fromUserId = req.user._id;
            const toUserId = req.params.toUserId;
            const status = req.params.status;

            // below code for send email sns
            const emailRes = await sendEmail.run(
              "A new friend request from " + req.user.firstName,
              req.user.firstName + " is " + status + " in " + toUser.firstName
            );
            console.log(emailRes);

            res.json({
                message:
                req.user.firstName + " is " + status + " in " + toUser.firstName,
                data,
            });
            } catch (err) {
            res.status(400).send("ERROR: " + err.message);
            }
        }
        );
    ```
    ```js
    // sendEmail.js
    const { SendEmailCommand } = require("@aws-sdk/client-ses");
    const { sesClient } = require("./sesClient.js");

    const createSendEmailCommand = (toAddress, fromAddress, subject, body) => {
    return new SendEmailCommand({
        Destination: {
        CcAddresses: [],
        ToAddresses: [toAddress],
        },
        Message: {
        Body: {
            Html: {
            Charset: "UTF-8",
            Data: `<h1>${body}</h1>`,
            },
            Text: {
            Charset: "UTF-8",
            Data: "This is the text format email",
            },
        },
        Subject: {
            Charset: "UTF-8",
            Data: subject,
        },
        },
        Source: fromAddress,
        ReplyToAddresses: [
        /* more items */
        ],
    });
    };

    const run = async (subject, body, toEmailId) => {
    const sendEmailCommand = createSendEmailCommand(
        "akshaysaini.in@gmail.com",
        "akshay@devtinder.in",
        subject,
        body
    );

    try {
        return await sesClient.send(sendEmailCommand);
    } catch (caught) {
        if (caught instanceof Error && caught.name === "MessageRejected") {
        const messageRejectedError = caught;
        return messageRejectedError;
        }
        throw caught;
    }
    };

    // snippet-end:[ses.JavaScript.email.sendEmailV3]
    module.exports = { run };
    ```

<br>

### Scheduling cron jobs in NodeJS
- Installing node-cron package
- Learning about cron expressions syntax - crontab.guru
- Schedule a job
- date-fns
- Find all the unique  email Id who have got connection Request in previous day
- Send Email
- Explore queue mechanim to send bulk emails
- Amazon SES Bulk Emails
- Make sendEmail function dynamic
- bee-queue & bull npm packages

```js
const cron = require("node-cron");
const { subDays, startOfDay, endOfDay } = require("date-fns");
const sendEmail = require("./sendEmail");
const ConnectionRequestModel = require("../models/connectionRequest");

// This job will run at 8 AM in the morning everyday
cron.schedule("0 8 * * *", async () => {
// Send emails to all people who got requests the previous day
try {
    const yesterday = subDays(new Date(), 1);

    const yesterdayStart = startOfDay(yesterday);
    const yesterdayEnd = endOfDay(yesterday);

    const pendingRequests = await ConnectionRequestModel.find({
    status: "interested",
    createdAt: {
        $gte: yesterdayStart,
        $lt: yesterdayEnd,
    },
    }).populate("fromUserId toUserId");

    const listOfEmails = [
    ...new Set(pendingRequests.map((req) => req.toUserId.emailId)),
    ];

    console.log(listOfEmails);

    for (const email of listOfEmails) {
    // Send Emails
    try {
        const res = await sendEmail.run(
        "New Friend Requests pending for " + email,
        "Ther eare so many frined reuests pending, please login to DevTinder.in and accept or reject the reqyests."
        );
        console.log(res);
    } catch (err) {
        console.log(err);
    }
    }
} catch (err) {
    console.error(err);
}
});
```

<br>

### Razorpay Payment Gateway Inegration
- Sign up on Razorpay & complete KYC 
- Cerated a UI for premium page
- Creating an API for create order in backend
- added my key and secret in env file
- Intialized Razorpay in utils
- creating order on Razorpay
- create Schema and model
- saved the order in payments collection
- make the API dynamic
- Setup RRazorpay webhook on your live APi
- Ref - https://github.com/razorpay/razorpay-node/tree/master/documents
- Ref - https://razorpay.com/docs/payments/server-integration/nodejs/integration-steps/#integrate-with-razorpay-payment-gateway
- Ref - https://razorpay.com/docs/webhooks/validate-test/
- Ref - https://razorpay.com/docs/webhooks/payloads/payments/

<br>

### Real Time Chat using Websocket(Socket.io)
- Build the UI for a chat window on /chat/:targetUserId
- Setup socket.io in backend
- npm i socket.io
- Setup frontend socket.io-client
- Initialise the chat
- createSocketConnection
- Listen to events
- Homework:  improve the UI
- Homework: Fix Security Bug - auth in web ockets
- Homework: Fix bug - If I'm not fried, then I should not be able to send message
- Homework: feat: Show Green Symbol when online???? - [last Seen 2 hours ago]
- Homework: Limit messages when fetching from DB
- Project Ideas: Tic tac toe game
- Project Idea 2 : Chess

<br>

> ### What are the Disadvantages of Node.js? When to Use and When Not to Use Node.js?

#### When to Use Node.js
- Ideal for **real-time applications** like chat applications, online gaming, and collaborative tools due to its event-driven architecture.
- Excellent for building **lightweight and scalable RESTful APIs** that handle a large number of concurrent connections.
- Well-suited for building **microservices-based architectures**, enabling modular and scalable systems.


#### When Not to Use Node.js (Disadvantages)

- **CPU-Intensive Tasks:** Avoid for applications that involve heavy CPU processing, such as image/video processing and data encryption/decryption. Node.js may not provide optimal performance in such scenarios because it is single-threaded, and for heavy computation, multithreading is better.


<br>

> ### What are the Advantages of Using Express.js with Node.js?

| Advantage | Description |
|---|---|
| **1. Simplified Web Development** | Express.js provides a lightweight framework that simplifies the process of building web applications in Node.js. |
| **2. Middleware Support** | Easy integration of middleware functions into an application's request-response cycle. |
| **3. Flexible Routing System** | Defining routes for handling different HTTP methods (`GET`, `POST`, `PUT`, `DELETE`, etc.) and URL patterns is easy. |
| **4. Template Engine Integration** | Express.js supports various template engines, making it easy to generate dynamic HTML content on the server side. |

**Template engine:** HTML + Data.

<br>

> ### What is Middleware in Express.js and When to Use It?

A middleware in Express.js is a **function** that handles **HTTP requests**, performs **operations**, and passes control to the **next middleware**.

#### Diagram

```mermaid
flowchart LR
    A["Frontend"] -->|"HTTP Request"| B["Middleware 1<br/>Request Logging"]
    subgraph P["Request Pipeline — REST API"]
        B -->|"next()"| C["Middleware 2<br/>Authentication"]
        C -->|"next()"| D["Middleware 3<br/>CORS"]
        D --> E["Application Endpoints<br/>GET / POST / PUT / DELETE"]
    end
    E -->|"HTTP Response"| A

    style B fill:#c4dfb0,color:#000
    style C fill:#c4dfb0,color:#000
    style D fill:#c4dfb0,color:#000
    style E fill:#bdd7ee,color:#000
```

<br>

> ### How Do You Implement Middleware in Express.js?

#### 4 Steps to Use Middleware

1. Initialize an Express application.
2. Define a middleware function, `myMiddleware`.
3. Use `app.use()` to mount `myMiddleware` globally, meaning it will be executed for every incoming request to the application.
4. Start the server by listening on a specified port (defaulting to port `3000`) using `app.listen()`.

```javascript
// Create and execute middleware
const express = require("express");
const app = express();

// Define middleware function
const myMiddleware = (req, res, next) => {
  // Middleware logic goes here
  res.send("Interview Happy!");
  next(); // Call the next middleware function
};

// Use middleware globally for all routes
app.use(myMiddleware);

// Start the server
const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Server is running ${PORT}`);
});
```

<br>

> ### What is the Purpose of the `app.use()` Function in Express.js?

The `app.use()` method is used to **execute (mount) middleware functions globally**.

<br>

> ### What is the Purpose of the `next` Parameter in Express.js?

The `next` parameter is a **callback function** used to **pass control to the next middleware function** in the stack.

<br>


> ### What are the Types of Middleware in Express.js?

1. **Application-level middleware**
2. **Router-level middleware**
3. **Error-handling middleware**
4. **Built-in middleware**
5. **Third-party middleware**

<br>

> ### What is the Difference Between Application-Level & Route-Level Middleware?

| Application-Level Middleware | Route-Level Middleware |
|---|---|
| Applies globally to all incoming requests in the entire Express.js application. | Applies only to specific routes, not to all incoming requests. |

<br>

> ### What is Error-Handling Middleware and How to Implement It?

- Error-handling middleware in Express is a special kind of middleware used to **manage errors** that occur while handling incoming requests.
- To implement error handling in Express, define middleware with four parameters: **`err`, `req`, `res`, `next`**. The additional **error object parameter (`err`)** is used for error handling.

<details>

```javascript
const express = require("express");
const app = express();

// Middleware generating error
app.use((req, res, next) => {
  // Simulate an error
  next(new Error("An error occurred"));
});

// Error-handling middleware
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).send("Something went wrong!");
});

// Start the server
const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Server is running on ${PORT}`);
});
```

</details>

<br>

> ### If You Have 5 Middlewares, in Which Middleware Will You Handle Errors?

Error-handling middleware should be **defined last**, after all other middleware.

<br>

> ### What is Built-in Middleware? How to Serve Static Files from Express.js?

- **Built-in middleware** consists of functions built into the Express framework that provide common functionalities.
- **`express.static()`** middleware is used for serving static files.

```javascript
const express = require("express");
const app = express();

// Serve static files from the 'public' directory
app.use(express.static("public"));

// Other routes and middleware can be defined here

// Start the server
const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Server is running on :${PORT}`);
});
```

**Browser Output**

At `localhost:3000/1.jpg`, the browser displays the image served from `public/1.jpg`.

<br>

> ### What are Route Handlers?

- A **route handler** is the second argument passed to `app.get()` or `app.post()`.
- A route handler function is used to **process the request and generate a response**.

```javascript
const express = require("express");
const app = express();

// Define a route for handling GET requests
app.get("/", (req, res) => {
  res.send("Interview Happy!");
});

// Define a route for handling POST requests
app.post("/login", (req, res) => {
  // Handle login logic
});

// Start the server
const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Server is running on ${PORT}`);
});
```
<br>

> ### What are the Router Object & Router Methods, and How Do You Implement Them?

- The **Router object** is a mini version of an Express application used for **handling routes**.
- **Router methods** are functions provided by the Router object to define routes for different HTTP methods (`GET`, `POST`, `DELETE`, etc.).

#### Implement Router Method

```javascript
// router.js
const express = require("express");

// Create a router object
const router = express.Router();

// Define a route for the root URL ('/')
router.get("/", (req, res) => {
  res.send("Interview Happy");
});

// Export the router object
module.exports = router;
```

#### Use Router Method

```javascript
// app.js
const express = require("express");
const router = require("./router");
const app = express();

// Mount the router object on a path
app.use("/api", router);

// Start the server
app.listen(3000, () => {
  console.log("Server is running");
});
```

<br>

> ### What is the Difference Between `app.get()` and `router.get()`?

| `app.get()` | `router.get()` |
|---|---|
| Defines routes **directly on the application object**. | Defines routes on a **Router object**. |
| Routes are automatically mounted on the root path (`/`). | Routes are not automatically mounted; they must be explicitly mounted using `app.use()`. |
| Routes are not modular and cannot be reused in other applications. | Routes are modular and can be **reused in other applications** by exporting the Router object. |

<br>

> ### What are the Top 5 REST Guidelines and Their Advantages?

| Guideline | Description | Advantage |
|---|---|---|
| **1. Separation of Client & Server** | The implementation of the client and the server must be done independently. | Independence allows **easier maintenance, scalability, and evolution**. |
| **2. Stateless** | The server will not store anything about the latest HTTP request the client made. | Treats every request as a new request. It **simplifies server implementation** by avoiding the burden of state management. |
| **3. Uniform Interface** | Identify resources by URL, e.g., `www.abc.com/api/questions`. | Standardized URLs make it **easy to understand and use the API**. |
| **4. Cacheable** | The API response should be cacheable to improve performance. | Caching API responses **improves performance** by reducing repeated requests to the server. |
| **5. Layered System** | The system should follow a layered pattern. | A layered system, such as the Model-View-Controller (MVC) pattern, promotes **modular design** and separation of concerns. |

<br>

> ### Explain the Concept of Idempotence in RESTful APIs

**Idempotence** means performing an operation **multiple times** should have the same outcome as performing it once.


#### Methods

| Idempotent Methods | Non-Idempotent Methods |
|---|---|
| `GET` | `POST` |
| `PUT` | |
| `DELETE` | |

<br>


> ### What is the Typical Structure of a REST API Project in Node.js?

```text
ecommerce-project-root/
├── node_modules/
├── src/
│   ├── controllers/
│   │   ├── productController.js
│   │   └── userController.js
│   ├── models/
│   │   ├── productModel.js
│   │   └── userModel.js
│   ├── routes/
│   │   ├── productRoutes.js
│   │   └── userRoutes.js
│   ├── utils/
│   │   ├── errorHandlers.js
│   │   └── validators.js
│   └── app.js
├── .gitignore
└── package.json
```
<br>

> ### What are Authentication and Authorization?

- **Authentication** is the process of **verifying the identity** of a user by validating their credentials, such as a username and password.
- **Authorization** is the process of allowing an authenticated user **access to resources**.
- Authentication always precedes authorization.

<br>

> ### What are the Types of Authentication in Node.js?

1. **Basic (Username and Password) Authentication**
2. **API Key Authentication**
3. **Token-based Authentication (JWT)**
4. **Multi-factor Authentication (MFA)**
5. **Certificate-based Authentication**

<br>

> ### What is the Role of Hashing and Salt in Securing Passwords?

- **Hashing:** The process of converting a password into a fixed-size string of characters using a **mathematical algorithm**.
- **Salt:** A random string of data combined with a password before hashing.
  - Salting ensures security even if the hacker **knows the hashing algorithm**.
  - Even if two users **have the same password**, their hashed passwords will differ due to the unique salt.
  - Typically, each user has a unique salt.

#### Diagram

```mermaid
flowchart TD
    A["Generate Salt Using bcrypt<br/>(Random String)"] --> E["Salt + Hash<br/>Secure Password"]
    B["Plain Text Password<br/>password123"] --> C["Hashing<br/>(Using Algorithm)"]
    C --> D["Hash"]
    D --> E

    style A fill:#e2efda,color:#000
    style B fill:#e2efda,color:#000
    style D fill:#e2efda,color:#000
    style E fill:#e2efda,color:#000
```

<br>

### How Can We Create Hashed Passwords in Node.js?

1. Generate a random salt.
2. Create a hash object using SHA-256.
3. Update the hash object with the salt and password.
4. Get the hashed data as a hexadecimal string.
5. Return the salt and hashed password as a string.

<details>

```javascript
const crypto = require("crypto");

// Define a function to hash and salt a password
function hashAndSaltPassword(password) {
  // 1. Generate a random salt
  const salt = crypto.randomBytes(16).toString("hex");

  // 2. Create a hash object using SHA-256
  const hash = crypto.createHash("sha256");

  // 3. Update the hash object with the salt and password
  hash.update(salt + password);

  // 4. Get the hashed data in a hexadecimal string
  const hexHash = hash.digest("hex");

  // 5. Return the salt and hashed password as a string
  return salt + ":" + hexHash;
}
```
</details>

<br>

### What is Mongoose? What are the Advantages of Using It?

- **Mongoose** is an **Object Data Modeling (ODM)** library for MongoDB and Node.js.
- Mongoose provides a **schema-based solution** to model application data.

### Advantages of Mongoose over Directly Using MongoDB

1. **Data validation**
2. **Middleware support**
3. **Defining relationships between collections**

<br>

> ### What is SQL Injection attack?

**SQL Injection (SQLi)** is a vulnerability where an attacker manipulates a database query by supplying malicious input. It happens when an application combines untrusted data with SQL code, allowing the database to interpret that input as part of the query.

An attacker may read sensitive data, bypass authentication, or modify and delete records, depending on the database permissions.

For example, this Node.js code is vulnerable:

<details>

```js
const query = `
  SELECT id, email
  FROM users
  WHERE email = '${req.body.email}'
`;

const result = await pool.query(query);
```

If the attacker submits this email:

```text
' OR 1=1 --
```

The query becomes:

```sql
SELECT id, email
FROM users
WHERE email = '' OR 1=1 --'
```

Because `1=1` is always true, the query returns all users instead of matching one email. `--` comments out the remaining quote.

</details>

**How to prevent it**

The primary defense is **parameterized queries**, which keep SQL instructions separate from input values.

Using PostgreSQL’s `pg` package:

```js
const result = await pool.query(
  'SELECT id, email FROM users WHERE email = $1',
  [req.body.email]
);
```
<br>

### What are Query Operators in MongoDB?

**Query operators in MongoDB define conditions used to select matching documents.** They usually start with `$` and appear in filters for operations such as `find()`, `findOne()`, `updateOne()`, and `deleteMany()`.

For example:

```js
// Find users aged 18 or older.
db.users.find({ age: { $gte: 18 } });
```

The main groups are:

| Group | Common operators | Purpose |
|---|---|---|
| Comparison | `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin` | Compare field values |
| Logical | `$and`, `$or`, `$not`, `$nor` | Combine or negate conditions |
| Element / data type | `$exists`, `$type` | Check field presence or type |
| Array | `$all`, `$elemMatch`, `$size` | Match array contents or length |
| Evaluation / expressions | `$regex`, `$expr`, `$mod` | Match patterns or evaluate expressions |
| Geospatial | `$near`, `$geoWithin`, `$geoIntersects` | Query geographic data |

MongoDB also provides bitwise query operators. [Query operator reference](https://www.mongodb.com/docs/manual/reference/mql/query-predicates/)

**1. Comparison operators**

```js
// Age between 18 and 30, inclusive.
db.users.find({ age: { $gte: 18, $lte: 30 } });

// Role matches either value.
db.users.find({ role: { $in: ['admin', 'editor'] } });
```

`$gt` means greater than; `$gte` includes equality. `$in` matches any listed value, while `$nin` excludes listed values and can also match missing fields. [Comparison operators](https://www.mongodb.com/docs/manual/reference/mql/query-predicates/comparison/)

**2. Logical operators**

```js
// Active users who are either admins or editors.
db.users.find({
  active: true,
  $or: [
    { role: 'admin' },
    { role: 'editor' },
  ],
});
```

Conditions on different fields are implicitly combined with AND. `$not` negates a field condition; `$nor` matches documents satisfying none of its clauses.

**3. Field existence**

```js
db.users.find({ phone: { $exists: true } });
```

This includes documents where `phone` exists but is `null`. `$exists` checks presence, not whether the value is meaningful. [Existence operator](https://www.mongodb.com/docs/manual/reference/operator/query/exists/)

**4. Array operators**

```js
// Contains both skills.
db.users.find({
  skills: { $all: ['Node.js', 'MongoDB'] },
});

// Contains exactly three elements.
db.users.find({ skills: { $size: 3 } });

// One order must satisfy both conditions.
db.users.find({
  orders: {
    $elemMatch: {
      status: 'paid',
      total: { $gt: 1000 },
    },
  },
});
```

**`$elemMatch` ensures the same array element satisfies every condition.** Separate dotted-field conditions can be satisfied by different array elements. [Array matching documentation](https://www.mongodb.com/docs/manual/reference/operator/query/elemmatch/)

**5. Expressions**

```js
// Compare two fields in the same document.
db.products.find({
  $expr: { $gt: ['$salePrice', '$costPrice'] },
});
```

`$expr` allows aggregation expressions inside a query filter. [Expression documentation](https://www.mongodb.com/docs/manual/reference/operator/query/expr/)

In the Node.js driver, the same filter is passed to the collection:

```js
const users = await db.collection('users')
  .find({ active: true, age: { $gte: 18 } })
  .toArray();
```

Query operators determine **which documents match**. Update operators such as `$set` and `$inc` determine **how matching documents change**.

<br>

> ### Compare Query Operators in SQL & MongoDB?

**SQL uses expressions in a `WHERE` clause; MongoDB uses a filter document with operators such as `$gt`, `$in`, and `$or`.** Most common conditions have similar counterparts, but their handling of nulls, missing fields, and arrays differs.

For scalar fields, the common mappings are:

| Condition | SQL `WHERE` expression | MongoDB filter |
|---|---|---|
| Equal | `age = 25` | `{ age: { $eq: 25 } }` or `{ age: 25 }` |
| Not equal | `age <> 25` | `{ age: { $ne: 25 } }` |
| Greater than | `age > 25` | `{ age: { $gt: 25 } }` |
| Greater than or equal | `age >= 25` | `{ age: { $gte: 25 } }` |
| Less than | `age < 25` | `{ age: { $lt: 25 } }` |
| Less than or equal | `age <= 25` | `{ age: { $lte: 25 } }` |
| In a list | `age IN (20, 25, 30)` | `{ age: { $in: [20, 25, 30] } }` |
| Not in a list | `age NOT IN (20, 25)` | `{ age: { $nin: [20, 25] } }` |
| Inclusive range | `age BETWEEN 18 AND 30` | `{ age: { $gte: 18, $lte: 30 } }` |
| AND | `age >= 18 AND active = TRUE` | `{ age: { $gte: 18 }, active: true }` |
| OR | `age < 18 OR active = FALSE` | `{ $or: [{ age: { $lt: 18 } }, { active: false }] }` |
| NOT | `NOT (age >= 18)` | `{ age: { $not: { $gte: 18 } } }` |
| Starts with | `name LIKE 'A%'` | `{ name: { $regex: '^A' } }` |

<br>

**Note:** The pattern example assumes compatible case sensitivity; SQL `LIKE` and MongoDB regular expressions use different pattern syntax. [MongoDB SQL mapping](https://www.mongodb.com/docs/manual/reference/sql-comparison/), [comparison operators](https://www.mongodb.com/docs/manual/reference/mql/query-predicates/comparison/)

<br>

For example, these queries express the same condition when the fields have the expected scalar types:

```sql
SELECT *
FROM users
WHERE age >= 18
  AND role IN ('admin', 'editor');
```

```js
db.users.find({
  age: { $gte: 18 },
  role: { $in: ['admin', 'editor'] },
});
```

**The important differences are:**

- **NULL and missing fields:** SQL distinguishes null values using `IS NULL`. MongoDB distinguishes both null and absent fields:

  ```js
  { email: null }                  // Null OR missing
  { email: { $type: 'null' } }     // Explicit null, assuming a scalar field
  { email: { $exists: false } }    // Missing
  { email: { $ne: null } }         // Present and non-null
  ```

  [MongoDB null handling](https://www.mongodb.com/docs/manual/tutorial/query-for-null-fields/)

<br>

> ### What is projection in MongoDB? How to implement it?

**Projection in MongoDB controls which fields are returned by a query.** The filter selects **which documents** match; the projection selects **which fields** appear in those documents. It does not modify the stored data.

It is similar to selecting specific columns in SQL:

```sql
SELECT name, email FROM users WHERE active = TRUE;
```


<br>

### How do you perform sorting in ascending & descending order in MongoDB?

Use MongoDB’s **`.sort()`** method with:

- **`1`** for ascending order.
- **`-1`** for descending order.

**MongoDB shell:**

```js
// Sort by age: youngest first.
db.users.find().sort({ age: 1 });

// Sort by age: oldest first.
db.users.find().sort({ age: -1 });
```

**Sorting by multiple fields:**

```js
// Age ascending, then name descending for users with the same age.
db.users.find().sort({ age: 1, name: -1 });
```

Fields are prioritized in the order specified.

**Node.js MongoDB driver:**

```js
const users = await db.collection('users')
  .find({ active: true })
  .sort({ age: -1, _id: 1 })
  .limit(10)
  .toArray();
```

<br>

### Relationship in mongoose

**In Mongoose, relationships between collections are usually defined using document IDs and the `ref` option.** You retrieve the referenced documents using **`populate()`**.

The main relationship patterns are:

| Relationship | Example | Typical implementation |
|---|---|---|
| One-to-one | User → Profile | A reference with a unique index |
| One-to-many | User → Posts | Store the user reference in each post |
| Many-to-many | Students ↔ Courses | Arrays of references or a separate enrollment collection |

**1. Define a one-to-many relationship**

One user can write many posts:

```js
const mongoose = require('mongoose');
const { Schema } = mongoose;

const userSchema = new Schema({
  name: { type: String, required: true },
});

const postSchema = new Schema({
  title: { type: String, required: true },
  author: {
    type: Schema.Types.ObjectId,
    ref: 'User',
    required: true,
    index: true,
  },
});

const User = mongoose.model('User', userSchema);
const Post = mongoose.model('Post', postSchema);
```

`ref: 'User'` refers to the **registered model name**, not the collection name.

After connecting to MongoDB, save the referenced user’s ID:

```js
const user = await User.create({ name: 'Asha' });

await Post.create({
  title: 'Understanding Node.js',
  author: user._id,
});
```

Retrieve posts with author details:

```js
const posts = await Post.find({ author: user._id })
  .populate('author', 'name');
```

`populate()` replaces the returned `author` ID with the referenced user document. It generally performs additional queries; it does not rewrite the stored reference. [Mongoose population](https://mongoosejs.com/docs/populate.html)

**2. Define a one-to-one relationship**

Store a user reference in a profile, with a unique index:

```js
const profileSchema = new Schema({
  user: {
    type: Schema.Types.ObjectId,
    ref: 'User',
    required: true,
    unique: true,
  },
  bio: String,
});

const Profile = mongoose.model('Profile', profileSchema);
```

Once the unique index exists, a user can have **at most one profile**. This does not require every user to have a profile. `unique` declares an index rather than a Mongoose validator. [Validation documentation](https://mongoosejs.com/docs/validation.html)

**3. Define a many-to-many relationship**

For students and courses, a separate enrollment collection supports growing relationships and extra information:

```js
const enrollmentSchema = new Schema({
  student: { type: Schema.Types.ObjectId, ref: 'Student' },
  course: { type: Schema.Types.ObjectId, ref: 'Course' },
  enrolledAt: { type: Date, default: Date.now },
});

enrollmentSchema.index(
  { student: 1, course: 1 },
  { unique: true }
);
```

Register the `Student`, `Course`, and enrollment models before using population.

<br>

### How to define relationships between collections using Mongoose?

**In Mongoose, relationships between collections are usually defined using document IDs and the `ref` option.** You retrieve the referenced documents using **`populate()`**.

The main relationship patterns are:

| Relationship | Example | Typical implementation |
|---|---|---|
| One-to-one | User → Profile | A reference with a unique index |
| One-to-many | User → Posts | Store the user reference in each post |
| Many-to-many | Students ↔ Courses | Arrays of references or a separate enrollment collection |

**1. Define a one-to-many relationship**

One user can write many posts:

```js
const mongoose = require('mongoose');
const { Schema } = mongoose;

const userSchema = new Schema({
  name: { type: String, required: true },
});

const postSchema = new Schema({
  title: { type: String, required: true },
  author: {
    type: Schema.Types.ObjectId,
    ref: 'User',
    required: true,
    index: true,
  },
});

const User = mongoose.model('User', userSchema);
const Post = mongoose.model('Post', postSchema);
```

`ref: 'User'` refers to the **registered model name**, not the collection name.

After connecting to MongoDB, save the referenced user’s ID:

```js
const user = await User.create({ name: 'Asha' });

await Post.create({
  title: 'Understanding Node.js',
  author: user._id,
});
```

Retrieve posts with author details:

```js
const posts = await Post.find({ author: user._id })
  .populate('author', 'name');
```

`populate()` replaces the returned `author` ID with the referenced user document. It generally performs additional queries; it does not rewrite the stored reference. [Mongoose population](https://mongoosejs.com/docs/populate.html)

**2. Define a one-to-one relationship**

Store a user reference in a profile, with a unique index:

```js
const profileSchema = new Schema({
  user: {
    type: Schema.Types.ObjectId,
    ref: 'User',
    required: true,
    unique: true,
  },
  bio: String,
});

const Profile = mongoose.model('Profile', profileSchema);
```

Once the unique index exists, a user can have **at most one profile**. This does not require every user to have a profile. `unique` declares an index rather than a Mongoose validator. [Validation documentation](https://mongoosejs.com/docs/validation.html)

**3. Define a many-to-many relationship**

For students and courses, a separate enrollment collection supports growing relationships and extra information:

```js
const enrollmentSchema = new Schema({
  student: { type: Schema.Types.ObjectId, ref: 'Student' },
  course: { type: Schema.Types.ObjectId, ref: 'Course' },
  enrolledAt: { type: Date, default: Date.now },
});

enrollmentSchema.index(
  { student: 1, course: 1 },
  { unique: true }
);
```

Register the `Student`, `Course`, and enrollment models before using population.

**When should you embed instead?**

Embed small, bounded data that belongs to its parent and is commonly read together, such as a user’s address. Embedded subdocuments live inside the parent document; references point to separate documents. [Mongoose subdocuments](https://mongoosejs.com/docs/subdocs.html)

**A crucial distinction:** `ref` does not enforce foreign-key integrity or cascade deletes. Your application must handle missing references, authorization, and deletion rules.


<br>

### How Mongoose provide middleware support? What are Pre & Post Hooks?

**Mongoose provides middleware through schema-level functions called hooks.** They run before or after supported document, query, model, or aggregation operations.

| Hook | When it runs | Common uses |
|---|---|---|
| **Pre hook** | Before the operation | Transform data, perform checks, prepare values |
| **Post hook** | After successful completion | Logging, metrics, follow-up processing |

Register them using `schema.pre()` and `schema.post()`:

```js
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  name: String,
  lastSavedAt: Date,
});

// Document middleware: `this` is the document.
userSchema.pre('save', function () {
  this.lastSavedAt = new Date();
});

userSchema.post('save', function (doc) {
  console.log('User saved:', doc._id);
});

// Register hooks before compiling the model.
const User = mongoose.model('User', userSchema);

// After connecting to MongoDB:
await User.create({ name: 'Asha' });
```

The sequence is: **pre-save hook → database save → post-save hook**.

Mongoose supports four middleware types:

- **Document:** `this` is the document, such as in `save` hooks.
- **Query:** `this` is the query, such as in `findOneAndUpdate` hooks.
- **Model:** `this` is the model, such as in `insertMany` hooks.
- **Aggregate:** `this` is the aggregation object.

**Important details:**

- Use regular functions when accessing `this`.
- Hooks can be `async`; Mongoose awaits their promises.
- Throwing in a pre hook prevents the operation.
- `create()` triggers save hooks; `updateOne()` and `findOneAndUpdate()` do **not**.
- Validation normally runs before custom pre-save hooks.
- A post-hook failure does not automatically undo a completed database write.

[Mongoose middleware documentation](https://mongoosejs.com/docs/middleware.html)

<br>

> ### Sharding, Connection Pooling & Query Optimization – Database Interview Preparation


### 1. Database Sharding

Sharding is a database scaling technique in which we divide a large database into smaller databases (shards) and distribute them across multiple servers.

Each shard stores a portion of the overall data.
<br>

#### 1.2 Why do we need sharding?

Suppose your application has:

- 100 million users.
- 500 million orders.
- Millions of database queries per day.

A single database server may eventually struggle with:

1. Storage limitations.
2. High CPU utilization.
3. Memory pressure.
4. Too many concurrent queries.
5. Increased query latency.

Sharding distributes the data and workload across multiple database servers.

Important: Sharding is primarily a horizontal scaling technique.

<br>

#### 1.3 Types of sharding

There are four important approaches to understand.

#### A. Range-based sharding

<details>

Data is divided according to a range of values.

Example:

| Shard   | User ID       |
| ------- | ------------- |
| Shard 1 | 1–100000      |
| Shard 2 | 100001–200000 |
| Shard 3 | 200001–300000 |

Advantages:

- Easy to understand.
- Range queries can be efficient.

Disadvantages:

- Uneven data distribution.
- Hotspots can develop.

For example, if most new users have higher IDs, the latest shard receives most of the traffic.
</details>


#### B. Hash-based sharding

A hash function determines which shard stores the record.

<details>

Example:

```js
const shardNumber = userId % 3;
```

Suppose:

```js
userId = 101;

shardNumber = 101 % 3; // 2
```

The record goes to Shard 2 (using zero-based numbering).

Advantages:

- Generally better data distribution.
- Reduces range-based hotspots.

Disadvantages:

- Range queries become difficult.
- Changing the number of shards can require significant data redistribution.

</details>

<br>

#### C. Geographic sharding

<details>

Data is distributed based on geographical location.

Example:

| Shard   | Data   |
| ------- | ------ |
| Shard 1 | India  |
| Shard 2 | USA    |
| Shard 3 | Europe |

Advantages:

- Lower latency for regional users.
- Helps with data residency requirements.

</details>

<br>

#### D. Directory-based sharding

A separate lookup service maintains information about where each record is stored.

<details>

Example:

```js
{
  userId: 101,
  shard: "shard_2"
}
```

The application first checks the directory and then queries the appropriate database.

Advantages:

- Flexible shard assignment.
- Easy to manage custom distribution.

Disadvantages:

- Directory becomes another dependency.
- It needs high availability and caching.

</details>

<br>

> ### Avoid N+1 query problems

This is a very important backend interview question.

Suppose you have an API that fetches 100 users and then fetches orders for each user.

Bad implementation:

```js
const users = await getUsers();

for (const user of users) {
  user.orders = await getOrders(user.id);
}
```

This executes:

- 1 query to get users.
- 100 queries to get orders.

Total = 101 queries.

Better approach:

```js
const users = await getUsers();

const userIds = users.map(user => user.id);

const orders = await getOrdersByUserIds(userIds);
```

SQL:

```sql
SELECT *
FROM orders
WHERE user_id IN (1, 2, 3, 4, 5);
```

Now you have significantly reduced the number of database round trips.

For larger datasets, use batching and pagination rather than an enormous `IN` clause.

<br>

> ### CAP Theorem

Video - https://www.youtube.com/watch?v=rb2R5I9S5d8

It explains the trade-offs a distributed system faces when multiple servers communicate with each other and store data.

CAP stands for:

1. C – Consistency
2. A – Availability
3. P – Partition Tolerance

Let's understand each one with simple examples.

#### 1. Consistency (C)

Consistency means every user should get the latest updated data, regardless of which server handles the request.

<details>

Imagine you have two servers:

- Server A
- Server B

Initially, both have a bank balance of ₹10,000.

You withdraw ₹2,000 from Server A.

Now:

- Server A: ₹8,000
- Server B: ₹10,000 (old data)

If another user requests the balance from Server B, it should not return ₹10,000 if the system promises strong consistency.

It should return the latest value: ₹8,000.

![ABCs of Databases](https://images.openai.com/static-rsc-4/lZ71bVWpoO_8ZmjoAZbC2wTAcWUdh03mYDpzmDO0j--Kx52jqVKcIJrBn7dmalvyetKNhCJZQLpNFMWA6W1Ut-GYUVIRiMNnq27TZP-j68-47tsNt342x0ElSU5LgbIQzeOkfkoETx7S3M43Yng0boBydp4QeqppiIzCrCPRgbc?purpose=inline)

In simple words: All users should see the latest committed data.

</details>

<br>

#### 2. Availability (A)

Availability means every request received by the system should get a response, even if some servers are unavailable.

<details>

Imagine an e-commerce application running on two servers:

- Server A
- Server B

Server A goes down.

Server B is still working.

The application should continue responding to user requests through Server B.

The response might contain slightly outdated data, but the system remains available.

In simple words: The system should always respond to requests, even if some components fail.

Note: Availability does not mean every response must be successful. It means every request to a non-failing node receives a non-error response within a reasonable time.

</details>

<br>

#### 3. Partition Tolerance (P)

Partition tolerance means the system continues operating even when communication between servers breaks.

<details>

Imagine two servers in different locations:

- Server A (Delhi)
- Server B (Mumbai)

Both servers are working, but due to a network failure, they cannot communicate with each other.

![Outsmarting Network Partitions With GemFire](https://images.openai.com/static-rsc-4/sb6lRvGLFOj7Z3e8-HbD8gE6DETmMwHw5dXnsPFRLqb6rYZwEA09rZ5q_AFJ2VvkNr6ZRhK3rWLCalhT_-OjFRiMHPJKBv_6oQiPI1zsXSvvhWaXSalBTDjgeeNpT0IOIsog8DCAofaL91Z-1UJlERr8HTtMh_pO9mHdeJNayds?purpose=inline)

This situation is called a Network Partition.

The system must decide how to behave:

- Should it reject some requests to maintain consistency?
- Or should it continue accepting requests, potentially returning outdated data?

This is where the CAP trade-off comes in.

</details>

<br>

### Understanding the CAP trade-off

**The CAP theorem says**: When a network partition occurs, a distributed system must choose between Consistency and Availability.

It cannot guarantee both simultaneously during a partition.

![Dark Side of Distributed Systems: Latency and Partition Tolerance](https://images.openai.com/static-rsc-4/v19S-l-xUlVcugrLp67HYQ70VvWD-hZIqzwq0q2ZvPcPYGoVDcN8-_TI68DOH0wQhhEQAQqBbfEa4Itqv7XQkVXFAbH5vEZsNOREbk9N9_dChbn-syVepVPx8oWrYa3b8o9zePUN8BFwAsO93L4hZ7sbZswFP4Mx9jQgW480arI?purpose=inline)


There are three commonly discussed combinations:

#### 1. CP – Consistency + Partition Tolerance

Prioritizes consistency

The system maintains consistent data even during network failures.

If servers cannot communicate, some requests may be rejected or delayed.

Example use cases:

- Banking transactions
- Financial systems
- Inventory reservation

For example:

You have ₹10,000 in your bank account.

Two servers cannot communicate.

Instead of allowing both servers to process withdrawals independently, the system may reject one transaction until consistency can be guaranteed.

#### 2. AP – Availability + Partition Tolerance

Prioritizes availability

The system continues accepting requests even when servers cannot communicate.

However, users might temporarily receive outdated data.

When connectivity is restored, the system reconciles the data.

Example use cases:

- Social media feeds
- Distributed shopping carts
- Some NoSQL databases

For example:

You update your profile picture.

Due to network partition:

- Server A shows the new picture.
- Server B still shows the old picture.

Both servers continue responding.

Eventually, both servers synchronize.

#### 3. CA – Consistency + Availability

No partition tolerance

The system provides consistency and availability as long as there is no network partition.

However, in a genuinely distributed system, network partitions are possible.

Therefore, CA cannot be guaranteed alongside partition tolerance.

A traditional single-node relational database is sometimes used as an approximate CA example, but it is not a distributed CA system in the strict CAP sense.

#### Real-world database examples

| Database         | Common CAP behavior                                                                                    |
| ---------------- | ------------------------------------------------------------------------------------------------------ |
| MongoDB          | CP-oriented                                                                                            |
| Apache Cassandra | AP-oriented by default                                                                                 |
| HBase            | CP-oriented                                                                                            |
| DynamoDB         | Configurable consistency; availability and consistency behavior depends on operation and configuration |

Important: These classifications are simplified. Actual behavior depends on configuration, replication, consistency levels, and failure conditions.

<br>

> ### CAP Theorem in a Node.js application

Imagine you are building a food delivery application.

Your architecture:

```
          Node.js API
               |
        Load Balancer
          /       \
      Server A   Server B
          \       /
         Database
```

Suppose Server A and Server B are in different regions.

A network partition occurs between them.

Now you have two choices:

**Option 1: CP approach**

- Stop processing certain operations.
- Wait until consistency can be guaranteed.
- Avoid accepting conflicting updates.

**Option 2: AP approach**

- Continue processing requests.
- Allow temporary data differences.
- Synchronize data after connectivity is restored.

The right choice depends on business requirements.

**For example:**
- Payment processing: prioritize strong consistency.
- Likes and social media feeds: temporary inconsistency may be acceptable.

<br>

> ### Is MongoDB CP or AP?

MongoDB is generally considered **CP-oriented** because its replica sets prioritize consistency through a primary-based architecture. During certain failures, writes may become unavailable until a primary is elected.

> ### Is Cassandra CP or AP?

Cassandra is generally considered **AP-oriented** by default, but it supports configurable consistency levels, allowing different consistency/availability trade-offs.

> ### What happens when a network partition occurs in a CP system?

Some requests may be rejected or delayed to prevent inconsistent data.

> ### What happens when a network partition occurs in an AP system?

The system continues responding, but some responses may contain stale data. Conflicts may need reconciliation later.

> ### Does CAP mean we can only choose two out of three at all times?

No. This is a common misconception.

The actual trade-off between consistency and availability happens when a network partition occurs. Without a partition, a system may provide both consistency and availability.

<br>

> ### Choosing the Best Database

video - https://youtu.be/SxkdolSNZPc?si=znbRVonoIye2XK1U

![alt text](image-27.png)

![alt text](image-28.png)

![alt text](image-29.png)

![alt text](image-30.png)

<br>

> ### Database replication

video - https://www.youtube.com/watch?v=3CF4mVEhMKE

![alt text](image-11.png)

![alt text](image-12.png)

![alt text](image-13.png)

![alt text](image-14.png)

<br>

> ### What is Message Queue | RabbitMQ | Kafka

video - https://www.youtube.com/watch?v=IeLP6UhdT78

![alt text](image-15.png)

![alt text](image-16.png)

![alt text](image-17.png)

![alt text](image-18.png)

![alt text](image-19.png)

![alt text](image-20.png)

![alt text](image-21.png)

![alt text](image-22.png)

![alt text](image-23.png)

<br>


> ### How to Scale the Database | System Design Basics

video - https://youtu.be/Am9LI2Ea6Xo?si=f8_bF_a4t9ip2xV0

![alt text](image-24.png)

![alt text](image-25.png)

![alt text](image-26.png)

<br>

> ### How will you Scale from ZERO to MILLION Users

1. Single server
2. Application and DB server separation
3. Load balancer + Multi server separation
4. Database replication (master - slave)
5. Cache - redis
6. CDN
7. Messaging Queue
8. Database scaling

<br>

### Design URL Shortening Service TinyURL

Requirement
1. Ask - incoming request - 100 million/day
2. Ask - Length of url - as short as possible
3. Ask - allowed character in url - 0-9,a-z,A-Z
4. Ask - url updation - can not be updated or deleted

//--------------------Schema and Model-------------
We make schema(condition ) fist and then we make the model form it. Model is function used to connect to schema(blueprint) with a name. Layered form of schema is the model. schema => model => model instance
Generally the collection name is plural
First argument of the model of mongoose is the collection or table name
eg const data = mongoose.model('collection_name', dataSchema)

    image: {
        type: [String],   // Here how we define the type is important
        required: [true, "Please share the images"]
    },



In Schema, we have 
- unique
- default
- required
- min and max
- validate or validator
- trim (only for string)
- select - if it is false means it will not be visible in response api
- get
- set
- alias
- immutable
- transform

String
- lowercase
- uppercase
- trim
- match
- enum
- minLength
- maxLength
- populate

Number
- min
- max
- enum
- populate

Date
- min
- max
- expires


- Model Layer - It is concerned with everything about application data and business logic
- Controller Layer - It's function is to handle the application's request, interect with models, and send back responses to the client
- View Layer - used for the graphical interface, ssr website, template to generate the view. Basically presenation logic
- FAT Model/THIN Controllers - Offload as much logic as possible into the models and keep the cotrollers as simple and lean as possible.
- We have the pre and post save middleware ie Document middleware which work before and after saving the document. "This" points towards the schema
- how to decide which type of data referencing we should use like embedding or referencing. see video 148,151,152 is must
- ek hoto h child referencing and ek hoti h parent referencng
- ek hota h virtual, ek hota h populate, phir ek hota h virtual populate
- Ja child me parent ki id mark ki ho(parent referencing) and then child ko call kr k parent ki detail nikalni ho to populate use hoga. same case me agr parent ko call kr k child ki detail nikalni ho to virtual populate hoga
- virtual me as ek additional node add krna api me jo kuch calculate kr k de, without storing/adding/using the database
- populate or virtual populate me hum kabhi query nhi kr sakte like sum, avg. just we can show the data
- methods vs static in mongoose, the differece is that one is called after making the instance and other one is called directly
- Jab calculation karni ho to aggregation agar data dikhana ho to populate
