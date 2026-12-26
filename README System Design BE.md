> #### Notes
1. For deploying the MySQL server we have the AWS RDS

<br>

> ### Authenticate and authorization in current project

- let's say we have a microservices. All are connect through the API gateway.
- We gonna have a separate `microservice` for the `login endpoint`
- user sends the login credentials. It's just gonna validate it. If it is validated, then it's gonna respond with the token
- frontend store that token and send it to the API where we need it.
- To verify the token. We can have two approaches means like we can `verify` it at `API gateway` or we can `verify` it at `each service level`, means like each service which is hitting.
- we will use the jwt.verify()


```js
router.get(
  "/orders",
  authenticate,
  getOrders
);

router.get(
  "/orders/:id",
  authenticate,
  getOrderById
);

router.post(
  "/orders",
  authenticate,
  createOrder
);
```


<br>

> ### MySQL and MongoDB in node js code

```js
const { Sequelize } = require("sequelize");

const sequelize = new Sequelize(
  process.env.DB_NAME,
  process.env.DB_USER,
  process.env.DB_PASSWORD,
  {
    host: process.env.DB_HOST,
    port: 3306,
    dialect: "mysql",
  }
);

async function connectDB() {
  try {
    await sequelize.authenticate();
    console.log("MySQL connected successfully");
  } catch (error) {
    console.error("MySQL connection failed:", error);
  }
}

connectDB();
```

2. To connect mongodb

```js
const mongoose = require("mongoose");

async function connectDB() {
  try {
    await mongoose.connect(process.env.MONGO_URI);

    console.log("MongoDB connected successfully");
  } catch (error) {
    console.error("MongoDB connection error:", error.message);
    process.exit(1);
  }
}

module.exports = connectDB;
```

<br>
<br>

> ### Backup of DB.

There can be two type of backup, manual or schedule. We take the snapshot(copy) of DB

<br>
<br>

> ### S3 service of AWS

**Amazon S3 (Simple Storage Service)** is a cloud-based object storage service provided by AWS (Amazon Web Services).

You can store almost any type of file in S3:

- Images (JPG, PNG, WebP)
- Videos
- PDFs and documents
- Audio files
- Backup files
- CSV and JSON files
- Application logs


**Why do we use S3?**

Imagine you have a Node.js + Express application running on an EC2 server.

Initially, you might store uploaded images in your project:

```
my-project/
  uploads/
    profile1.jpg
    profile2.jpg
    product1.png
```

This works initially, but creates problems as your application grows.

| Problem                      | How S3 solves it                           |
| ---------------------------- | ------------------------------------------ |
| Server storage gets full     | Stores files separately in cloud storage   |
| Server crashes               | Files remain safe in S3                    |


**The biggest advantage:** Your application server handles business logic, while S3 handles file storage.

<br>

#### Important S3 concepts

**1. Bucket**

A bucket is like a folder or container where you store files.

<details>

Example: `my-ecommerce-uploads`

![開始使用 Amazon S3 Intelligent-Tiering](https://images.openai.com/static-rsc-4/v2LEvcSJTPxnGSeIVFaDyqQMZANexqwmAOKFZdtPeLA8i2cdnsNDKt692LKFsMmXE1fAJknXyO7AlAPzLbRp9eJkKbdMAaLrchsjOkKg-wMNNxWccUoNe8pBdhL1nUunY-YN1Trk3FBgT2Ffqv5w852EC394Z1Np4CCHQ1W4gu0?purpose=inline)

</details>

<br>

**2. Object**

An object is an individual file stored inside a bucket.

<details>

Example:

```js
profile.jpg
product.png
invoice.pdf
```

![Analyzing Java applications performance with async-profiler in Amazon EKS | Containers](https://images.openai.com/static-rsc-4/VezxXaJcVNm6UzQuOGTVQhbP6HMfq_QP02Bck9RkaBhcpthpYXjaCX9E75Ah8IwBaRqyX4rKwfV7u4rXzaL9x4sS1W40qWBDVLpIM72eQwRuyybeji0NwPsgSmXbyoA5pRapPbj8CDWEGLMrdawAEe336fJgsOMTzIVrTdv0l7g?purpose=inline)

</details>

<br>

**3. Key**

A key is the unique identifier (object name/path) of a file inside a bucket.

<details>

Example:

```
users/101/profile.jpg
products/500/image.png
invoices/2026/invoice.pdf
```
</details>

<br>

> ### How do users access files stored in S3

There are three common approaches:

| Method         | Purpose                                      |
| -------------- | -------------------------------------------- |
| Public URL     | Direct access to publicly accessible objects |
| Pre-signed URL | Temporary access to private files            |
| CloudFront CDN | Faster delivery of files globally            |

For example, if you store **private user documents**, you can generate a **pre-signed GET URL** that expires after 5 minutes.

```js
const {
  GetObjectCommand
} = require("@aws-sdk/client-s3");

const {
  getSignedUrl
} = require("@aws-sdk/s3-request-presigner");

const url = await getSignedUrl(
  s3,
  new GetObjectCommand({
    Bucket: process.env.AWS_BUCKET_NAME,
    Key: "users/101/profile.jpg"
  }),
  { expiresIn: 300 }
);
```

This allows the user to access the file temporarily without making the entire bucket public.

<br>

> ### How to upload file on S3

There are two common ways to upload files to S3:

1. **Backend-mediated upload:** Frontend sends the file to Express, and Express uploads it to S3.
2. **Pre-signed URL upload:** Backend generates a temporary upload URL, and frontend uploads the file directly to S3.

<br>

#### Backend-mediated upload

<details>

AWS provides an SDK for Node.js.

Install dependencies:

```
npm install @aws-sdk/client-s3 multer
```

Create an S3 client:

```js
// config/s3.js

const { S3Client } = require("@aws-sdk/client-s3");

const s3 = new S3Client({
  region: process.env.AWS_REGION,
  credentials: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY
  }
});

module.exports = s3;
```

Upload an image:

```js
const {
  PutObjectCommand
} = require("@aws-sdk/client-s3");

const s3 = require("./config/s3");

const uploadFile = async (file) => {
  const key = `uploads/${Date.now()}-${file.originalname}`;

  await s3.send(
    new PutObjectCommand({
      Bucket: process.env.AWS_BUCKET_NAME,
      Key: key,
      Body: file.buffer,
      ContentType: file.mimetype
    })
  );

  return key;
};

module.exports = uploadFile;
```

Here:

- `Bucket`: Your S3 bucket name.
- `Key`: File path/name inside the bucket.
- `Body`: Actual file data.
- `ContentType`: File MIME type.

For this example, configure Multer with memory storage so `file.buffer` is available.

**Important:** In production, validate file types and sizes, generate unique object keys, use IAM roles instead of hardcoded AWS credentials, and keep your bucket private by default.

</details>

<br>

#### Pre-signed URL upload

I recommend the second approach for most production applications because your backend doesn't need to handle the actual file data.

#### 1. Overall architecture

```
Frontend (React)
User selects an image
        |
        |
Backend (Node.js / Express)
Authenticates user, validates request, generates pre-signed URL and key, share both to FE
        |
        |
      AWS S3
Receives and stores actual file directly from frontend
        |
        |
MySQL / MongoDB
FE hits the complete api, share the key or ule, Stores S3 object key and file metadata
```

Notice one important thing:

**The file does not travel through your Node.js server.** It travels directly from the frontend to S3.

Your backend only generates permission for that upload.

<details>

Complete flow step by step

**Step 1: User selects an image in React**
```js
const handleFileChange = (event) => {
  const file = event.target.files[0];

  if (!file) return;

  uploadFile(file);
};

return (
  <input
    type="file"
    accept="image/*"
    onChange={handleFileChange}
  />
);
```

The browser now has the actual file object.

For example:

```js
{
  name: "profile.jpg",
  type: "image/jpeg",
  size: 204800
}
```
<br>

**Step 2: Frontend requests a pre-signed URL from backend**

Frontend sends file metadata, not the actual file.

```js
const response = await axios.post(
  "/api/upload/presigned-url",
  {
    fileName: file.name,
    fileType: file.type,
    fileSize: file.size
  }
);
```

Backend receives:

```js
{
  "fileName": "profile.jpg",
  "fileType": "image/jpeg",
  "fileSize": 204800
}
```

Why do we send metadata?

Because the backend needs to decide:

- Is this file type allowed?
- Is the file size within the limit?
- Which S3 bucket should be used?
- What should be the S3 object key?

<br>

**Step 3: Backend generates a pre-signed URL**

Install packages:

```
npm install @aws-sdk/client-s3 @aws-sdk/s3-request-presigner
```

Configure S3:

```js
// config/s3.js

const { S3Client } = require("@aws-sdk/client-s3");

const s3 = new S3Client({
  region: process.env.AWS_REGION
});

module.exports = s3;
```

In production, use an IAM role attached to your backend's AWS environment rather than manually managing access keys.

Now create an API:

```js
const { PutObjectCommand } =
  require("@aws-sdk/client-s3");

const { getSignedUrl } =
  require("@aws-sdk/s3-request-presigner");

const crypto = require("crypto");
const path = require("path");

const s3 = require("../config/s3");

const generatePresignedUrl = async (req, res) => {
  try {
    const { fileName, fileType, fileSize } = req.body;

    // Validate file
    const allowedTypes = [
      "image/jpeg",
      "image/png",
      "image/webp"
    ];

    if (!allowedTypes.includes(fileType)) {
      return res.status(400).json({
        message: "Invalid file type"
      });
    }

    if (fileSize > 5 * 1024 * 1024) {
      return res.status(400).json({
        message: "File too large"
      });
    }

    // Generate unique file key
    const extension = path.extname(fileName);
    const key = `users/${req.user.id}/profile/${crypto.randomUUID()}${extension}`;

    // Create S3 command
    const command = new PutObjectCommand({
      Bucket: process.env.AWS_BUCKET_NAME,
      Key: key,
      ContentType: fileType
    });

    // Generate temporary URL
    const uploadUrl = await getSignedUrl(
      s3,
      command,
      { expiresIn: 300 }
    );

    return res.json({
      uploadUrl,
      key
    });

  } catch (error) {
    return res.status(500).json({
      message: "Unable to generate upload URL"
    });
  }
};

module.exports = { generatePresignedUrl };
```

Example backend response:

```
{
  "uploadUrl": "https://my-bucket.s3.amazonaws.com/...?X-Amz-Signature=...",
  "key": "users/101/profile/abc123.jpg"
}
```

The URL is temporary and expires after 5 minutes.

**What actually happened internally?**

- Backend used its AWS credentials/IAM permissions.
- AWS SDK generated a cryptographically signed URL.
- The URL authorizes a specific operation (`PutObject`).
- It is restricted to a particular bucket and object key.
- It expires after the configured duration.

The frontend does not receive your AWS secret access key.

<br>

**Step 4: Frontend uploads the actual file directly to S3**

Now frontend receives:

```js
{
  uploadUrl: "https://my-bucket.s3.amazonaws.com/...",
  key: "users/101/profile/abc123.jpg"
}
```

The frontend uses this URL to upload the actual file.

```js
const uploadFile = async (file) => {

  // 1. Request pre-signed URL
  const { data } = await axios.post(
    "/api/upload/presigned-url",
    {
      fileName: file.name,
      fileType: file.type,
      fileSize: file.size
    }
  );

  // 2. Upload directly to S3
  await axios.put(
    data.uploadUrl,
    file,
    {
      headers: {
        "Content-Type": file.type
      }
    }
  );

  // 3. Save file reference in backend
  await axios.post("/api/upload/complete", {
    key: data.key
  });

  console.log("File uploaded successfully");
};
```

<br>

**Step 6: Save the file reference in MySQL/MongoDB**

After successful upload, frontend calls your backend again:

```js
await axios.post("/api/upload/complete", {
  key: "users/101/profile/abc123.jpg"
});
```

Backend saves the reference.

Example MongoDB document:

```js
{
  userId: "101",
  profileImage: {
    key: "users/101/profile/abc123.jpg",
    bucket: "my-bucket"
  }
}
```

Or MySQL:

```
UPDATE users
SET profile_image_key = 'users/101/profile/abc123.jpg'
WHERE id = 101;
```

<br>

**Why save the key instead of the complete pre-signed URL?**

Because a pre-signed URL expires. The S3 object key remains the same.

Whenever you need to display the image, you can generate a fresh pre-signed GET URL.

<br>

**Step 7: Display the image**

When the user opens their profile:

1. Frontend calls `GET /api/profile`.
2. Backend retrieves the user's S3 object key from the database.
3. Backend generates a pre-signed GET URL.
4. Frontend uses that URL in the image source.

Backend example:

```js
const {
  GetObjectCommand
} = require("@aws-sdk/client-s3");

const { getSignedUrl } =
  require("@aws-sdk/s3-request-presigner");

const getProfileImageUrl = async (key) => {

  const command = new GetObjectCommand({
    Bucket: process.env.AWS_BUCKET_NAME,
    Key: key
  });

  return await getSignedUrl(
    s3,
    command,
    { expiresIn: 300 }
  );
};
```

Frontend:

```html
<img
  src={profileImageUrl}
  alt="Profile"
/>
```

Now the browser loads the image directly from S3.

</details>

<br>

> ### Why do we need two backend APIs?

You might wonder why we need:

```
POST /upload/presigned-url
POST /upload/complete
```

They serve different purposes.

| API                     | Responsibility                         |
| ----------------------- | -------------------------------------- |
| `/upload/presigned-url` | Authorizes a specific upload           |
| Direct S3 PUT           | Transfers actual file                  |
| `/upload/complete`      | Verifies upload and saves DB reference |

The second API is not technically mandatory. You can design an asynchronous workflow using S3 events and a queue instead. But an explicit completion API is straightforward for many applications.


**Note**
1. We can have the public url of image when generating the key and store the whole url in the DB or can have the key in the DB. But if we have the key in DB then we have to generate the pre-signed GET url from the key
2. By default all the image or other thing which we upload is secure in nature, we can make it public by changing its policy in aws bucket.
3. To have the fix size of file upload, we can pass the `content-length-range` policy on pre-signed POST url which FE use for uploading the file

<br>
<br>

> ### Lets say we have 1GB of data, how we manage with s3.

**Multipart upload** is implemented on both React and Node.js, but each has a different responsibility:
- Node.js: Initiates the multipart upload with S3, generates pre-signed URLs, and completes or aborts the upload.
- React: Splits the file into chunks, uploads chunks to S3, tracks progress, and sends the ETags back to Node.js.

<br>

The backend needs three main endpoints:
- Initiate multipart upload.
- Generate pre-signed URLs for chunks.
- Complete multipart upload.



Backend implementation
```js
// routes/upload.js

const express = require("express");
const router = express.Router();

const {
  S3Client,
  CreateMultipartUploadCommand,
  UploadPartCommand,
  CompleteMultipartUploadCommand,
  AbortMultipartUploadCommand
} = require("@aws-sdk/client-s3");

const { getSignedUrl } =
  require("@aws-sdk/s3-request-presigner");

const s3 = new S3Client({
  region: process.env.AWS_REGION
});

const BUCKET = process.env.S3_BUCKET;

// 1. Initiate multipart upload
router.post("/initiate", async (req, res) => {
  const { fileName, fileType } = req.body;

  const key = `uploads/${Date.now()}-${fileName}`;

  const result = await s3.send(
    new CreateMultipartUploadCommand({
      Bucket: BUCKET,
      Key: key,
      ContentType: fileType
    })
  );

  // Production: save key, uploadId and userId in DB

  res.json({
    uploadId: result.UploadId,
    key
  });
});


// 2. Generate presigned URL for each chunk
router.post("/sign-part", async (req, res) => {
  const { uploadId, key, partNumber } = req.body;

  // Production: verify ownership using DB

  const command = new UploadPartCommand({
    Bucket: BUCKET,
    Key: key,
    UploadId: uploadId,
    PartNumber: partNumber
  });

  const url = await getSignedUrl(s3, command, {
    expiresIn: 3600
  });

  res.json({ url });
});


// 3. Complete multipart upload
router.post("/complete", async (req, res) => {
  const { uploadId, key, parts } = req.body;

  const result = await s3.send(
    new CompleteMultipartUploadCommand({
      Bucket: BUCKET,
      Key: key,
      UploadId: uploadId,
      MultipartUpload: {
        Parts: parts.map(part => ({
          ETag: part.ETag,
          PartNumber: part.PartNumber
        }))
      }
    })
  );

  // Production: verify ownership and update DB status

  res.json({
    message: "Upload completed",
    location: result.Location
  });
});


// 4. Abort multipart upload
router.post("/abort", async (req, res) => {
  const { uploadId, key } = req.body;

  await s3.send(
    new AbortMultipartUploadCommand({
      Bucket: BUCKET,
      Key: key,
      UploadId: uploadId
    })
  );

  res.json({ message: "Upload aborted" });
});

module.exports = router;
```

**Notice something important: Node.js never receives the actual file chunks. It only communicates with AWS to manage the multipart session and generate upload URLs.**

<br>

React — Multipart upload implementation

This is where the actual chunking happens.

Suppose the user uploads a 100 MB file.

```js
const CHUNK_SIZE = 20 * 1024 * 1024; // 20 MB

async function uploadFile(file) {

  // STEP 1: Initiate upload
  const init = await axios.post(
    "/api/upload/initiate",
    {
      fileName: file.name,
      fileType: file.type
    }
  );

  const { uploadId, key } = init.data;

  const totalParts = Math.ceil(
    file.size / CHUNK_SIZE
  );

  const uploadedParts = [];

  // STEP 2: Upload individual chunks
  for (let partNumber = 1;
       partNumber <= totalParts;
       partNumber++) {

    const start = (partNumber - 1) * CHUNK_SIZE;
    const end = Math.min(
      start + CHUNK_SIZE,
      file.size
    );

    // Split original file
    const chunk = file.slice(start, end);

    // Get presigned URL from backend
    const signed = await axios.post(
      "/api/upload/sign-part",
      {
        uploadId,
        key,
        partNumber
      }
    );

    // Upload chunk directly to S3
    const response = await axios.put(
      signed.data.url,
      chunk
    );

    // Store ETag returned by S3
    uploadedParts.push({
      ETag: response.headers.etag,
      PartNumber: partNumber
    });
  }

  // STEP 3: Complete upload
  const result = await axios.post(
    "/api/upload/complete",
    {
      uploadId,
      key,
      parts: uploadedParts
    }
  );

  return result.data;
}
```

The important JavaScript statement is:
```js
const chunk = file.slice(start, end);
```

It creates a Blob containing only the selected portion of the original file. It doesn't require you to load the entire file into memory manually.

**Can we upload chunks in parallel?**

Yes. The previous React example uploads sequentially. In production, I'd generally use controlled concurrency.

For example, upload 3 chunks simultaneously:

```js
const concurrency = 3;

for (let i = 0; i < totalParts; i += concurrency) {

  const batch = [];

  for (
    let j = i;
    j < Math.min(i + concurrency, totalParts);
    j++
  ) {
    batch.push(uploadSinglePart(j + 1));
  }

  await Promise.all(batch);
}
```

Here uploadSinglePart() contains the signing and S3 PUT logic for one chunk.

This improves upload speed without sending all chunks simultaneously.

<br>
<br>

> ### Auto scaling your app - EC2 Auto Scaling Group (ASG)

video - https://youtu.be/O8tVez5n6uA?si=V-Q0Z-Odr1EuHdXf&t=372

Auto Scaling is a mechanism in AWS that automatically **increases or decreases the number of server instances based on application traffic or resource utilization.**

- Suppose you have deployed your Node.js application on an AWS EC2 instance.
- Initially, your application handles **1,000 concurrent users** without any problem.
- Suddenly, traffic increases and **10,000 users** start accessing your application.

Now:

- CPU utilization increases.
- Memory utilization increases.
- API response time increases.
- Requests may start timing out.

If you have only one EC2 instance, it might not be able to handle this traffic.

One solution is to manually launch more EC2 instances, but this takes time.

**Auto Scaling solves this problem by automatically launching additional EC2 instances when required.**

<br>

> ### How does AWS Auto Scaling work?

AWS provides a service called **EC2 Auto Scaling Group (ASG)**.

The architecture looks like this:

1. Users send requests to the application.
2. Requests reach the Application Load Balancer (ALB).
3. ALB distributes traffic across available EC2 instances.
4. CloudWatch monitors metrics such as CPU utilization.
5. When CPU utilization crosses a configured threshold, Auto Scaling launches additional EC2 instances.
6. New instances automatically get registered with the Load Balancer.
7. When traffic decreases, Auto Scaling terminates unnecessary instances.

<br>

> ### How do we configure Auto Scaling?

There are three important configurations.

**A. Launch Template**

A Launch Template defines how a new EC2 instance should be created.

It contains:

- AMI (Amazon Machine Image).
- Instance type (t3.medium, t3.large, etc.).
- Security groups.
- SSH key configuration.
- IAM role.
- User data script to start your Node.js application.

For example, whenever AWS needs another server, it uses this template to create an identical EC2 instance.

<br>

**B. Auto Scaling Group**

Here, we define the scaling boundaries.

For example:

| Configuration     | Value |
| ----------------- | ----- |
| Minimum instances | 2     |
| Desired instances | 2     |
| Maximum instances | 10    |

<br>

**C. Scaling Policy**

This defines when AWS should increase or decrease instances.

For example, configure a target tracking policy:

| Metric                 | Configuration |
| ---------------------- | ------------- |
| CPU utilization target | 60%           |
| Minimum instances      | 2             |
| Maximum instances      | 10            |
| Scaling policy name    | Tagret Tracking Policy   |

If average CPU utilization increases above the target, AWS attempts to add instances.

If CPU utilization decreases, AWS can remove unnecessary instances.

<br>

**Types of Auto Scaling**

| Type               | Explanation                                                                            |
| ------------------ | -------------------------------------------------------------------------------------- |
| Target Tracking    | Maintain CPU utilization around 60%.                                                   |
| Step Scaling       | Add different numbers of instances depending on how much a metric exceeds a threshold. |
| Simple Scaling     | Add or remove instances based on a single alarm.                                       |
| Scheduled Scaling  | Increase capacity at a predetermined time.                                             |
| Predictive Scaling | Predict future traffic using historical patterns. 

<br>

**Real-world example with Node.js**

Suppose you have deployed your Express application on EC2.

![YouTube](https://images.openai.com/static-rsc-4/w6p7dt_Y88EmeWy1Osfs0plvfqHn3_4c4gEF98OqaNLf2BGB1Kk6kmQYVGbQcu0iC3VMQ3zvuU6mNJn39-y2HuzyLPJaVf6NgpJuATxle4J9N3lIVWKE-L2TDFANzTQMIYaLkbdQFJPgjz1b6mAGIxCmabth906aFqoCbg7rFaw?purpose=inline)


<br>
<br>

> ### What is the difference between Target Tracking and Step Scaling

Both **Target Tracking Scaling** and **Step Scaling** are scaling policies in AWS EC2 Auto Scaling. The main difference is how they decide the number of EC2 instances to add or remove.

- **Target Tracking:** Automatically maintains a metric around a target value.
- **Step Scaling:** Adds or removes instances based on predefined metric thresholds and corresponding scaling adjustments.

<br>

#### 1. Target Tracking Scaling

Suppose you have deployed your Node.js application on EC2 instances.

You configure a Target Tracking policy:

- Target CPU utilization: 60%
- Minimum instances: 2
- Maximum instances: 10

AWS continuously monitors the average `CPU utilization using CloudWatch`.

| Situation | AWS action        |
| --------- | ----------------- |
| CPU = 85% | Add instances     |
| CPU = 60% | Maintain capacity |
| CPU = 25% | Reduce instances  |

The important thing is that **you don't specify how many instances AWS should add for each CPU percentage.**

<br>

#### 2. Step Scaling

In Step Scaling, you define different scaling actions for different CloudWatch alarm thresholds.

For example, suppose you configure the following:

| CPU utilization | Scaling action    |
| --------------- | ----------------- |
| Below 30%       | Remove 1 instance |
| 60–70%          | Add 1 instance    |
| 70–85%          | Add 2 instances   |
| Above 85%       | Add 3 instances   |

<br>

> ### Suppose your Node.js application experiences sudden traffic spikes. Which scaling policy would you choose?

**Your answer:**

"I would generally prefer Target Tracking Scaling because it automatically maintains the desired resource utilization without requiring me to define scaling adjustments for every threshold.

For example, I can configure a target CPU utilization of 60%, with a minimum of 2 and maximum of 10 EC2 instances.

AWS monitors CPU utilization through CloudWatch and automatically adjusts the number of EC2 instances based on demand.

However, if my application has specific scaling requirements, such as adding three instances when CPU utilization exceeds 85%, I would consider Step Scaling."

<br>
<br>

> ### How we know the load is coming is big and now we need to make the new instance

We monitor a few important metrics for every running Node.js instance.

| Metric             | What it tells us                                   |
| ------------------ | -------------------------------------------------- |
| CPU utilization    | How much CPU the application is consuming          |
| Memory usage       | How much RAM the application is consuming          |
| Request rate (RPS) | How many requests are coming per second            |
| Response time      | How long APIs take to respond                      |
| Error rate         | Percentage of failed requests                      |
| Event loop lag     | Whether Node.js is struggling to process callbacks |
| Active connections | Number of concurrent connections                   |


<br>

#### Who monitors these metrics?

Depending on the infrastructure, we use tools such as:

- AWS CloudWatch: Monitors EC2, ECS, CPU, memory, etc.
- Prometheus + Grafana: Collects and visualizes application metrics.
- Datadog / New Relic: Application performance monitoring.
- Kubernetes Metrics Server: Provides resource metrics for pods.

For Node.js specifically, we can expose custom metrics such as event loop lag, active requests, and request duration.

<br>

> ### How many instances should we create?

We can configure minimum, maximum, and desired capacity.

For example:

| Configuration     | Value |
| ----------------- | ----- |
| Minimum instances | 2     |
| Desired instances | 2     |
| Maximum instances | 10    |

Suppose traffic increases:

**Normal traffic** - 2 instances

**Traffic increases** - 3 instances

**Peak traffic** - 6 instances

**Traffic decreases** - 2 instances

When traffic decreases, the scaling policy can terminate unnecessary instances, but it must respect the minimum capacity.

<br>

> ### What about sudden traffic spikes?

Suppose your application normally receives 1,000 requests per second, but suddenly receives 20,000 requests per second.

If we wait for CPU utilization to reach 80%, it might already be too late.

We use three strategies:

1. **Reactive scaling:** Create instances when metrics cross thresholds.
2. **Predictive scaling:** Use historical traffic patterns to anticipate demand.
3. **Scheduled scaling:** Increase capacity before known peak periods, such as a sale starting at 12 PM.

We can also maintain extra ready capacity to handle sudden spikes.

<br>

> ### What if creating a new instance takes time?

This is another important consideration.

Launching an EC2 instance might take 1–3 minutes or more, depending on configuration.

To handle this, we use:

- **Minimum instances:** Always keep a baseline capacity available.
- **Warm-up period:** Give new instances time to initialize before evaluating their metrics for scaling.
- **Cooldown:** Prevent repeatedly launching instances due to short-lived spikes.
- **Health checks:** Send traffic only to healthy instances.
- **Load testing:** Determine capacity before production traffic arrives.

<br>
<br>

> ### AWS Application Load Balancer (ALB)

An **Application Load Balancer (ALB)** is an AWS service that distributes incoming HTTP/HTTPS traffic across multiple backend servers (EC2 instances, containers, or IP addresses).

In simple words, imagine you have a Node.js application running on three different EC2 instances. Instead of users directly accessing individual EC2 instances, they access a single Application Load Balancer. ALB receives incoming requests and forwards them to the appropriate healthy server.

The main purpose is to:

- Distribute traffic across multiple servers.
- Prevent a single server from receiving all the traffic.
- Improve application availability.
- Perform health checks on backend servers.
- Route requests based on URL paths, hostnames, and HTTP headers.

<br>

**How Application Load Balancer works**

![Load Balancing and Auto-scaling | AWS](https://images.openai.com/static-rsc-4/43BArhCobiWPaUTREUOZxH3vMSTPEI-1hGX1hfVOIKDj_yfFCHc7C2OtKWeycfT_MdAMyIdxbJTDAtCINPjBHVj3IdhsAIX4arb0ToeZ8XEl8hEYe0Oh-16ru-VWU4eLSlxKb246e8SKtjQXikJ6bkxFM2UHtDvgOd4wxFzwiWE?purpose=inline)



The request flow looks like this:

1. User sends a request to `https://api.example.com`.
2. DNS resolves the domain to the Application Load Balancer.
3. ALB receives the incoming HTTP/HTTPS request.
4. ALB checks its configured listener rules.
5. ALB forwards the request to a healthy EC2 instance from its target group.
6. The Node.js application processes the request and returns the response through ALB to the user.

<br>

> ### Important components of ALB

There are four important concepts you should understand.

**1. Load Balancer**

The entry point that receives incoming traffic from users and distributes it to backend servers.

**2. Listener**

Listens for incoming connections on a specific port, such as 80 (HTTP) or 443 (HTTPS).

It decides what action to perform based on listener rules.

**3. Target Group**

A collection of backend targets where ALB forwards requests.

Targets can be EC2 instances, IP addresses, or ECS tasks.

**4. Health Checks**

ALB periodically checks whether backend servers are healthy.

For example, it can call `/health` on your Express application. If a server fails health checks, ALB stops routing new requests to it.

<br>

> ### How do we use ALB in a Node.js application?

Suppose you have two microservices:

- User service running on EC2 instances.
- Order service running on EC2 instances.

You can configure ALB to route requests based on URL paths.

For example:

| Incoming request  | Target group         | Backend         |
| ----------------- | -------------------- | --------------- |
| `/api/users/*`    | User Target Group    | User service    |
| `/api/orders/*`   | Order Target Group   | Order service   |
| `/api/products/*` | Product Target Group | Product service |

You configure these rules in the ALB listener.

```
Listener: HTTPS (443)

Rule 1:
Path = /api/users/*
Forward to = User Target Group

Rule 2:
Path = /api/orders/*
Forward to = Order Target Group

Rule 3:
Path = /api/products/*
Forward to = Product Target Group

Default:
Forward to = Default Target Group
```

This is called **path-based routing**.

You can also use host-based routing:

```
api.example.com     -> Backend API
admin.example.com   -> Admin service
shop.example.com    -> Shopping service
```

This is particularly useful when working with microservices.

<br>

> ### How to configure ALB in AWS practically

**Step 1: Launch EC2 instances**

- Create two or more EC2 instances.
- Deploy your Node.js application.
- Run the application on port 3000.
- Create a health-check endpoint.

```js
app.get('/health', (req, res) => {
  res.status(200).json({
    status: 'healthy'
  });
});
```

<br>

**Step 2: Create a Target Group**

Go to AWS Console → EC2 → Target Groups.

- Choose target type: Instances.
- Protocol: HTTP.
- Port: 3000.
- Configure health check path: `/health`.
- Register your EC2 instances.

<br>

**Step 3: Create Application Load Balancer**

Go to EC2 → Load Balancers → Create Load Balancer.

Select Application Load Balancer.

Configure:

- Scheme: Internet-facing.
- IP address type: IPv4.
- Select at least two Availability Zones and their subnets.
- Configure security groups.
- Add an HTTP (80) or HTTPS (443) listener.

<br>

**Step 4: Attach Target Group**

Configure the listener's default action to forward requests to your target group.

<br>

**Step 5: Test it**

Once ALB becomes active and targets become healthy, access its DNS name:

```
http://my-alb-123456.ap-south-1.elb.amazonaws.com
```

Your request should reach your Node.js application.

<br>

> ### ALB vs NLB

**Application Load Balancer (ALB)** operates at Layer 7 (the Application Layer) of the OSI model, making it ideal for routing HTTP and HTTPS traffic. Because it inspects the actual content of each request, it can make intelligent routing decisions based on URL paths, hostnames, HTTP headers, or query parameters—such as directing `/api traffic` to one microservice and `/images` to another.

**Network Load Balancer (NLB)** operates at Layer 4 (the Transport Layer) of the OSI model, routing traffic purely based on IP protocol data (TCP, UDP, and TLS) without inspecting the application payload.

For a typical Node.js/Express REST API, ALB is generally a good choice.

<br>

> ### Important things to remember in production

As a six-year experienced backend developer, these are worth understanding:

1. **SSL termination:** ALB can handle HTTPS certificates using AWS Certificate Manager, forwarding HTTP traffic to your backend.
2. **Security groups:** Allow inbound traffic to ALB on 80/443 and allow backend traffic from the ALB security group to EC2 on port 3000.
3. **Health checks:** Configure meaningful health-check endpoints.
4. **Sticky sessions:** If your application maintains in-memory sessions, you may need sticky sessions or, preferably, centralized session storage such as Redis.
5. **Auto Scaling:** Combine ALB with EC2 Auto Scaling Groups to handle increasing traffic.
6. **CloudWatch:** Monitor request count, response time, healthy/unhealthy hosts, and HTTP errors.

<br>

> ### Real-world architecture

For your Node.js + Express + MySQL/MongoDB stack, a typical AWS production architecture could look like this:

Request flow:

```
User
  |
Route 53 (DNS)
  |
Application Load Balancer
  |
Auto Scaling Group
  |
  |---- EC2 Instance 1 (Node.js)
  |
  |---- EC2 Instance 2 (Node.js)
  |
  |---- EC2 Instance 3 (Node.js)
             |
       ----------------
       |              |
     MySQL          Redis
```

Here:

- Route 53 resolves your domain.
- ALB distributes incoming requests.
- Auto Scaling maintains the required number of EC2 instances.
- Node.js handles business logic.
- MySQL stores relational data.
- Redis can manage caching and shared sessions.
- CloudWatch monitors the infrastructure.

<br>
<br>

> ### What are the different types of load balancing algorithms/strategies?

1. Dynamic load balancing algorithms
- **Least connection**: Checks which servers have the fewest connections open at the time and sends traffic to those servers. This assumes all connections require roughly equal processing power.
- **Weighted least connection**: Gives administrators the ability to assign different weights to each server, assuming that some servers can handle more connections than others.
- **Weighted response time**: Averages the response time of each server, and combines that with the number of connections each server has open to determine where to send traffic. By sending traffic to the servers with the quickest response time, the algorithm ensures faster service for users.
- **Resource-based**: Distributes load based on what resources each server has available at the time. Specialized software (called an "agent") running on each server measures that server's available CPU and memory, and the load balancer queries the agent before distributing traffic to that server.


2. Static load balancing algorithms
- **Round robin**: Round robin load balancing distributes traffic to a list of servers in rotation using the Domain Name System (DNS). An authoritative nameserver will have a list of different A records for a domain and provides a different one in response to each DNS query.
- **Weighted round robin**: Allows an administrator to assign different weights to each server. Servers deemed able to handle more traffic will receive slightly more. Weighting can be configured within DNS records.
- **IP hash**: Combines incoming traffic's source and destination IP addresses and uses a mathematical function to convert it into a hash. Based on the hash, the connection is assigned to a specific server.

<br>
<br>

> ### Public subnet and private subnet

Basically if it private subnet then user can not access the EC2 instance directly while other it can

To define this rule we create this rule in **Security group** service having the inbound(logic for receiving) and outbound(logic for sending).

<br>
<br>

> ### What is AWS SQS, and why do we use it?

**AWS SQS (Simple Queue Service)** is a fully managed message queuing service provided by AWS. It is used to communicate between different services or applications **asynchronously**.

<br>

#### Without SQS — Synchronous processing

**Frontend** - POST /orders

**Node.js Backend**

1. Save order in MySQL
2. Send confirmation email
3. Generate invoice
4. Notify warehouse
5. Update analytics

User waits for all operations

The problem is that if sending an email takes 5 seconds, the user may have to wait for those 5 seconds even though the order is already saved.

What if the email service is down? Your API might fail or take even longer.

<br>

#### With SQS — Asynchronous processing

Instead, we can introduce SQS.

**Frontend** - POST /orders

**Node.js / Express Backend** - Save order in MySQL and publish message

**AWS SQS Queue** - Stores messages until consumers process them

**Email Worker** - Send email

**Invoice Worker** - Generate invoice

**Warehouse Worker** - Notify warehouse

**Analytics Worker** - Update analytics


Frontend receives response without waiting for workers

Now the flow is:

1. User places an order.
2. Backend saves the order in MySQL.
3. Backend sends a message to SQS.
4. Backend immediately responds to the frontend with `201 Created`.
5. Background workers consume messages from SQS.
6. Workers perform email, invoice, warehouse and analytics operations.

**Important:** SQS `stores messages`. It `does not` execute your `business logic`. Your `consumer/worker` is `responsible` for `processing messages`.

<br>

> ### How do we use SQS in Node.js?

**Step 1: Create an SQS queue**

Go to AWS Console:

1. Open Amazon SQS.
2. Click Create queue.
3. Select Standard queue.
4. Give it a name, such as `order-email-queue`.
5. Create the queue.

AWS provides a Queue URL that you will use from your Node.js application.

<br>

**Step 2: Install AWS SDK**

```
npm install @aws-sdk/client-sqs
```

<br>

**Step 3: Producer — Send message to SQS**

The producer is the application that sends messages to the queue.

For example, your Express backend:

```js
const {
  SQSClient,
  SendMessageCommand
} = require("@aws-sdk/client-sqs");

const sqs = new SQSClient({
  region: "ap-south-1"
});

const QUEUE_URL = process.env.SQS_QUEUE_URL;

async function sendOrderMessage(order) {
  const command = new SendMessageCommand({
    QueueUrl: QUEUE_URL,
    MessageBody: JSON.stringify({
      orderId: order.id,
      email: order.email,
      event: "ORDER_CREATED"
    })
  });

  await sqs.send(command);
}
```

Call this function after saving the order:

```js
app.post("/orders", async (req, res) => {
  const order = await createOrder(req.body);

  await sendOrderMessage(order);

  res.status(201).json({
    message: "Order created successfully",
    orderId: order.id
  });
});
```

<br>

**Step 4: Consumer — Receive and process messages**

The `consumer` is a separate background worker that `continuously polls SQS`.

```js
const {
  ReceiveMessageCommand,
  DeleteMessageCommand
} = require("@aws-sdk/client-sqs");

async function processMessages() {
  const response = await sqs.send(
    new ReceiveMessageCommand({
      QueueUrl: QUEUE_URL,
      MaxNumberOfMessages: 10,
      WaitTimeSeconds: 20
    })
  );

  for (const message of response.Messages || []) {
    try {
      const order = JSON.parse(message.Body);

      await sendOrderConfirmationEmail(order);

      await sqs.send(
        new DeleteMessageCommand({
          QueueUrl: QUEUE_URL,
          ReceiptHandle: message.ReceiptHandle
        })
      );
    } catch (error) {
      console.error("Message processing failed:", error);
    }
  }
}

async function startWorker() {
  while (true) {
    await processMessages();
  }
}

startWorker();
```

This is a simplified example. In production, add error handling, controlled concurrency, graceful shutdown and retry policies.

<br>

> ### Important SQS concepts you must understand


**A. Producer and Consumer**

- **Producer:** Application that sends messages to SQS.
- **Consumer:** Application or worker that receives and processes messages.

You can have multiple producers and multiple consumers.

For example, multiple Node.js backend instances can push messages into the same queue, and multiple worker instances can consume them.

<br>

**B. Visibility Timeout**

This is one of the most important SQS concepts.

Suppose:

1. A message is available in SQS.
2. Worker 1 receives the message.
3. SQS temporarily hides that message from other workers.
4. Worker 1 processes the message.
5. Worker 1 successfully deletes the message.

What if Worker 1 crashes before processing the message?

Once the visibility timeout expires, the message becomes available again, and another worker can receive it.

![AWS Application Integration Services | AWS Cheat Sheet](https://images.openai.com/static-rsc-4/ZKkeL9B-PmBSheJTQ0TzbUNybJreHS6366yrVvpwsz42SwK6SzMgcfYrKnoyLtwos3E_Bh6a6a_jXfBy6j_osYa4YdS2pTbqQg5B80kUyYDmWrEDvaOGZ0DyJ1H8WZLG_pUxUteiJZUAt0CU88QtPt8SJtwk1UYuXrsKF9JAncQ?purpose=inline)

This prevents messages from getting lost just because a worker crashes.&#x20;

<br>

**C. Standard Queue vs FIFO Queue**

AWS provides two major queue types.

| Feature            | Standard              | FIFO                                    |
| ------------------ | --------------------- | --------------------------------------- |
| Ordering           | Best effort           | Guaranteed within message group         |
| Throughput         | Very high             | Controlled by FIFO throughput limits    |
| Duplicate delivery | Possible              | Deduplication support                   |
| Use case           | Emails, notifications | Financial transactions, ordered updates |

**Example:**

Suppose a user makes three wallet transactions:

1. Add ₹1,000.
2. Deduct ₹200.
3. Deduct ₹300.

You may want these transactions processed in exactly this order. FIFO is appropriate.

For independent email notifications, Standard is generally sufficient.&#x20;

<br>

**D. Dead Letter Queue (DLQ)**

Suppose a worker continuously fails to process a message because of invalid data.

Instead of retrying it indefinitely, we configure a Dead Letter Queue.

For example:

- First attempt: Failed.
- Second attempt: Failed.
- Third attempt: Failed.
- Message moves to DLQ based on the configured retry threshold.

You can later inspect the failed message, debug the issue and retry it.

![How to Use Amazon SQS Dead-Letter Queues to Capture and Replay Failed Messages | by Vishnu Prasad J | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/nn6-Qu4PV7Hb7LtDViCbeUR4ghxqX73B8CoNHNBQhNO6H1nyiemyzhz66ZJXxFyHISlsB9gFwxUj9OAevXYPoDjosMnIpmLVpOwikuvEFWbrS-ZfARU0JwWxcH4XR0Q-BUkErR9iUR_KfFlOnsziMb_aYLKUqtiFK7t1y_zv8ik?purpose=inline)

<br>

**E. Long Polling**

Instead of continuously asking SQS whether messages are available, we can configure long polling.

For example:

```
WaitTimeSeconds: 20
```

SQS waits up to 20 seconds for messages instead of immediately returning an empty response.

This reduces unnecessary API calls and cost.&#x20;

<br>

#### Important things to remember in production

As an experienced Node.js developer, don't just understand how to send and receive messages. Understand these production considerations too.

1. **Idempotency:** Standard SQS can deliver the same message more than once. Your consumer should avoid performing duplicate operations.
2. **Retries:** Retry transient failures with an appropriate strategy.
3. **DLQ:** Move repeatedly failing messages into a separate queue.
4. **Visibility timeout:** Configure it according to your processing duration.
5. **Long polling:** Use it to reduce empty receive requests.
6. **Monitoring:** Monitor queue depth, message age and DLQ messages using CloudWatch.
7. **Auto Scaling:** Scale workers based on queue backlog.
8. **Security:** Use IAM roles and least-privilege permissions rather than hardcoding AWS credentials.

![Hi  ](https://funnelgarden.com/wp-content/uploads/2020/01/AWS-SQS-Simple-Queue-Service-696x257.png)

<br>
<br>

> ### What is SNS service in aws (Simple Notification Service )

In simple words, **SNS is used to send a message from one publisher to multiple subscribers.**

For example, imagine you have an e-commerce application built using Node.js and Express.

When a customer places an order, you might want to:

- Send an order confirmation email.
- Send an SMS notification to the customer.
- Notify the admin.
- Trigger another service to process the order.

Instead of your Node.js application handling all these tasks directly, you can publish one message to SNS, and SNS distributes it to the subscribed endpoints.

#### 1. How does SNS work?

SNS mainly has three important components:

1. **Publisher:** The application or service that sends a message.
2. **Topic:** A communication channel where messages are published.
3. **Subscriber:** The application or endpoint that receives messages.

![Creating an SNS (Simple Notification Service) using the AWS Command Line Interface (CLI) | by Kunalmathur | Medium](https://images.openai.com/static-rsc-4/ExWD-VrZMxQ0bqeURGoRdPbq50E_BvA8xcnvDkE6xH3ciEqEvU_jue2CSBvBjWSt0CzIUXZq6S8nHt_zey3_vtMCsBrNA8vho8Klxv0ryEP3dMkTlWSmzCCFz4bY_-qIRm1wfFXsSqVJdHdQlyYa1m9wAOdqdx0KxnNOsCTAiM4?purpose=inline)


Example flow:

1. User places an order.
2. Node.js backend publishes an `OrderPlaced` message to an SNS topic.
3. SNS receives the message.
4. SNS distributes the message to all subscribed endpoints.
5. Subscribers receive and process the message.

SNS supports subscribers such as:

- AWS Lambda
- Amazon SQS
- HTTP/HTTPS endpoints
- Email
- SMS
- Mobile push notifications

<br>

#### 2. Real-world example with Node.js

Suppose you have an e-commerce application.

Your backend publishes this message:

```js
const message = {
  orderId: 101,
  userId: 501,
  amount: 2500,
  event: "ORDER_PLACED"
};
```

You publish it to an SNS topic.

```js
import {
  SNSClient,
  PublishCommand
} from "@aws-sdk/client-sns";

const sns = new SNSClient({
  region: "ap-south-1"
});

await sns.send(
  new PublishCommand({
    TopicArn: process.env.SNS_TOPIC_ARN,
    Message: JSON.stringify(message)
  })
);
```

Now imagine three subscribers:

| Subscriber  | Responsibility              |
| ----------- | --------------------------- |
| SQS         | Process order-related tasks |
| Lambda      | Send confirmation email     |
| Another SQS | Update analytics            |

SNS distributes the published message to all these subscribers.

Your Node.js backend doesn't need to know how each subscriber processes the message.

<br>

#### 3. Difference between SNS and SQS

This is a very important AWS interview question.

**SNS – Publish/Subscribe**

![Creating Cloudwatch Alarm and pushing the Notifications to Email](https://images.openai.com/static-rsc-4/IZ-pGCuipYaQYPe1OOPEmZz4hmYaB0Q5LrpewtOqcfTfEz5BFvqIfq42GqHKCoOcZNyWhA4wZmkcuQydfZirdIIG7lTLs_uAoQ3Snc9eLd_JXsvjBqBiTrIx9pdNmkcxImKbSuqzOnZM6daFTX72dgcY2altrEXNd-QZ2yqYwkM?purpose=inline)


One message is distributed to multiple subscribers.

<br>

**SQS – Message Queue**

![SQS vs SNS: Understanding AWS Messaging Services | DataCamp](https://images.openai.com/static-rsc-4/f727EByKiuNe72JLyFffeunvXULpsRHKyp9JlrTNb85cve_y4tjozoKZuJhHypffgBObxcqzQ8cA1Q1G9LKaf15bd_rcnpW5VHpEhOrU7wZAft_mTUGm0kH1igQCoguaPOKc_ukjhJCJr0z-xICiOXMejBBuaoZNyI4wMbvgXp4?purpose=inline)


Messages are stored in a queue until consumers retrieve and process them.

<br>

| Feature          | SNS                            | SQS                                        |
| ---------------- | ------------------------------ | ------------------------------------------ |
| Communication    | Pub/Sub                        | Queue-based                                |
| Message delivery | Push                           | Polling                                    |
| Consumers        | Multiple subscribers           | Multiple consumers, competing for messages |
| Message storage  | Not a durable message queue    | Stores messages                            |
| Main purpose     | Notifications and broadcasting | Asynchronous processing                    |

**Important:** SNS and SQS are often used together.

For example:

`Node.js → SNS → SQS → Worker/Lambda`

Here:

- SNS broadcasts the event.
- SQS stores the message.
- Worker processes it asynchronously.

This architecture helps decouple different services.

<br>

#### 4. When should you use SNS?

Use SNS when:

- You want to notify multiple services about an event.
- You want to send email or SMS notifications.
- You want event-driven communication between microservices.
- You want to integrate SNS with SQS for reliable asynchronous processing.
- You want to trigger Lambda functions based on application events.

<br>
<br>


```
                    ┌──────────────────────┐
                    │     Order Service    │
                    │   (Node.js Backend)  │
                    └──────────┬───────────┘
                               │
                               │ Publish ORDER_PLACED
                               ▼
                    ┌──────────────────────┐
                    │       AWS SNS        │
                    │   Order Events Topic │
                    └──────────┬───────────┘
                               │
                  ┌────────────┼────────────┐
                  │            │            │
                  ▼            ▼            ▼
          ┌────────────┐ ┌────────────┐ ┌────────────┐
          │  Email SQS │ │ Invoice SQS│ │Warehouse SQS│
          │   Queue    │ │   Queue    │ │    Queue    │
          └─────┬──────┘ └─────┬──────┘ └─────┬──────┘
                │              │              │
                │              │              │
                ▼              ▼              ▼
          ┌────────────┐ ┌────────────┐ ┌────────────┐
          │   Email    │ │  Invoice   │ │  Warehouse │
          │  Service   │ │  Service   │ │  Service   │
          └─────┬──────┘ └─────┬──────┘ └─────┬──────┘
                │              │              │
                ▼              ▼              ▼
  (multiple instance)  (multiple instance) (multiple instance)
          Send Email     Generate Invoice  Update Inventory
```



<br>
<br>

> ### Suppose your application suddenly receives 10,000 requests at the same time. How would you handle that

<br>

Also add the . Asynchronous, non-blocking operations, Database connection pooling


**Step 1: Load Balancer**

I would put an AWS Application Load Balancer (ALB) in front of my Node.js servers.

For example:

- Server 1 receives 3,300 requests.
- Server 2 receives 3,300 requests.
- Server 3 receives 3,400 requests.

This distributes traffic across multiple instances instead of putting all the load on one server.

The actual distribution depends on the load balancer configuration and request patterns.

<br>

**Step 2: Horizontal scaling**

I would run multiple Node.js instances instead of relying on a single instance.

For example:

- Initially, 3 EC2 instances.
- When traffic increases, automatically scale to 5 or 10 instances.
- When traffic decreases, scale down.

We can achieve this using AWS Auto Scaling Groups or ECS services with auto scaling.

**Important:** Node.js runs JavaScript on a single main thread by default. We can utilize multiple CPU cores using multiple processes through PM2 cluster mode or Node.js cluster module.

<br>

**Step 3: Redis caching**

Suppose 5,000 users request the same product listing API.

Without caching, every request might hit MySQL.

Instead, I would introduce Redis.

Flow:

1. Request comes to Node.js.
2. Check whether data exists in Redis.
3. If data exists, return it directly.
4. Otherwise, fetch data from MySQL.
5. Store the result in Redis with an appropriate TTL.
6. Return the response.

This reduces database load significantly.

<br>

**Step 4: Database optimization**

Even if we scale Node.js servers, our database can become the bottleneck.

I would focus on:

- Proper indexing.
- Query optimization.
- Connection pooling.
- Pagination instead of fetching thousands of records.
- Read replicas for read-heavy workloads.
- Avoiding unnecessary database queries.

For MySQL, I would configure connection pooling using libraries such as `mysql2`.

For MongoDB, I would use connection pooling through the MongoDB driver.

<br>

**Step 5: Rate limiting**

Suppose one user sends 5,000 requests within a few seconds.

I would implement rate limiting to prevent abuse and protect the application.

For example:

- Maximum 100 requests per minute per user.
- If the limit is exceeded, return HTTP 429 (Too Many Requests).

We can implement this using Redis-backed rate limiting so that limits are shared across multiple Node.js instances.

<br>

**Step 6: Queue-based processing**

Some operations don't need to happen immediately.

For example:

- Sending emails.
- Generating reports.
- Processing uploaded files.
- Sending notifications.

Instead of processing everything inside the API request, I would use a message queue such as AWS SQS or RabbitMQ.

Flow:

1. API receives the request.
2. Save the required job in a queue.
3. Return an immediate response (usually HTTP 202).
4. Background workers process jobs asynchronously.

This prevents expensive operations from blocking API response handling.

**Then I would load-test the application using tools like `k6 or Apache JMeter`.**

<br>
<br>

> ### Handling 1,000 simultaneous file-upload POST requests is different from handling 10,000 GET requests.

In GET requests, we mostly worry about database load and response time. But in file uploads, we also need to consider:

- Network bandwidth.
- Server memory.
- File size.
- Disk I/O.
- Concurrent upload connections.
- S3 upload limits and costs.
- Security and file validation.
 application.

<br>

#### 1. First, don't upload all files through Node.js

Suppose 1,000 users upload files simultaneously, and each file is 10 MB.

**Total incoming data**

**10 GB** - 1,000 users × 10 MB per file

**If Node.js handles uploads** - High server load.
All file data passes through your Node.js servers, consuming network bandwidth and potentially memory and disk resources.


<br>

Recommended : **If clients upload directly to S3**

`Node.js handles authorization` and `URL generation`. File data travels directly from frontend to S3.

My preferred architecture would be direct browser-to-S3 uploads using pre-signed URLs.

<br>

#### 2. Architecture I would implement

**1,000 frontend clients** - Simultaneous file uploads

**AWS ALB** - Distributes API requests

**Node.js + Express servers** - Authentication, validation, pre-signed URL generation

**AWS S3** - Files uploaded directly from frontend

**S3 Event / Background Worker** - File verification, metadata processing, thumbnails, etc.

The file data bypasses Node.js. The backend only handles small API requests and upload metadata.

<br>

> ### What if Node.js itself receives all 1,000 file uploads?

Sometimes the business requirement might force files to pass through your backend.

In that case, I would:

1. Use streaming instead of loading entire files into memory.
2. Avoid Multer's memoryStorage for large files.
3. Stream files to S3 using AWS SDK.
4. Implement upload concurrency limits.
5. Configure request size limits and timeouts.
6. Horizontally scale Node.js instances.
7. Monitor CPU, memory, network bandwidth and event-loop lag.

For example, with Multer:

```js
const upload = multer({
  storage: multer.memoryStorage()
});
```

I would avoid this approach for large concurrent uploads because files are buffered in application memory.

Instead, I would use streaming or direct S3 uploads.

<br>
<br>

> ### What is the structure of JWT

A **JWT (JSON Web Token)** consists of **3 parts**, separated by a dot (`.`).

```
xxxxx.yyyyy.zzzzz
 Header.Payload.Signature
```

#### 1. Header

The header contains information about the `token type` and the `signing algorithm` used to generate the token.

Example:

```
{
  "alg": "HS256",
  "typ": "JWT"
}
```

#### 2. Payload

The payload contains the actual data (claims) that you want to store inside the token.

Example:

```js
{
  "userId": 101,
  "email": "user@gmail.com",
  "role": "admin",
  "iat": 1796040000,
  "exp": 1796040900
}
```
**Important:** Payload is encoded, not encrypted. Anyone who has the token can decode and read its contents. Never store passwords, secrets, or sensitive personal information in it.


#### 3. Signature

The signature ensures that the token hasn't been modified after it was generated.

For example, with HS256:

```js
HMACSHA256(
  Base64URL(Header) + "." + Base64URL(Payload),
  SECRET_KEY
)
```

The backend uses the secret key to verify the signature.

If someone modifies the payload, the signature verification will fail.

<br>

#### User registration

```js
const bcrypt = require("bcrypt");

const hashedPassword = await bcrypt.hash(password, 10);

await User.create({
  email,
  password: hashedPassword
});
```

#### Login API

```js
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");

const login = async (req, res) => {
  try {
    const { email, password } = req.body;

    // 1. Find user by email
    const user = await User.findOne({ email });

    if (!user) {
      return res.status(401).json({
        message: "Invalid email or password"
      });
    }

    // 2. Compare password with stored hash
    const isPasswordValid = await bcrypt.compare(
      password,
      user.password
    );

    if (!isPasswordValid) {
      return res.status(401).json({
        message: "Invalid email or password"
      });
    }

    // 3. Generate JWT after successful authentication
    const token = jwt.sign(
      {
        userId: user._id,
        role: user.role
      },
      process.env.JWT_SECRET,
      {
        expiresIn: "15m"
      }
    );

    // 4. Return token
    return res.status(200).json({
      message: "Login successful",
      token
    });

  } catch (error) {
    return res.status(500).json({
      message: "Internal server error"
    });
  }
};
```

#### How to generate JWT in Node.js

Using the `jsonwebtoken` package:

```js
const jwt = require("jsonwebtoken");

const token = jwt.sign(
  {
    userId: 101,
    role: "admin"
  },
  process.env.JWT_SECRET,
  {
    expiresIn: "15m"
  }
);

console.log(token);
```

To Verify token and extract payload

```js
const decoded = jwt.verify(token, process.env.JWT_SECRET);

console.log(decoded);

req.user = decoded;

next();
```

`jwt.verify()` verifies the signature and checks standard time-based claims such as expiration.

<br>
<br>

> ### I want the flow of session based login

It is quite much same, after authenticate here session generated by express-session is stored in redis

<details>

#### 1. Session-based login flow

<br>

**STEP 1 — User submits login credentials**

The user enters their email and password on the frontend.

```js
POST /login
Content-Type: application/json

{
  "email": "user@gmail.com",
  "password": "password123"
}
```

The frontend sends these credentials to the Node.js backend.

<br>

**STEP 2 — Backend validates credentials**

The backend:

1. Finds the user using their email in MySQL.
2. Retrieves the hashed password.
3. Compares the submitted password using bcrypt.

```js
const user = await db.query(
  "SELECT * FROM users WHERE email = ?",
  [email]
);

const isValid = await bcrypt.compare(
  password,
  user.password
);

if (!isValid) {
  return res.status(401).json({
    message: "Invalid credentials"
  });
}
```

<br>

**STEP 3 — Backend creates a session**

Once credentials are validated, the backend creates a session.

For example, using `express-session`:

```js
req.session.userId = user.id;

res.json({
  message: "Login successful"
});
```

What happens internally?

- Express generates a unique session ID.
- The session data is stored in the session store.
- The session ID is sent to the browser through a cookie.

Example session data stored on the backend:

```js
{
  "sessionId": "abc123xyz",
  "userId": 101
}
```

The session ID is illustrative; the actual session store may use a different internal representation.

<br>

**STEP 4 — Backend sends session ID in a cookie**

The response contains a `Set-Cookie` header.

```
HTTP/1.1 200 OK
Set-Cookie: connect.sid=s%3Aabc123xyz...
```

Usually, the cookie has security attributes:

```
HttpOnly
Secure
SameSite=Lax
```

<br>

**STEP 5 — User accesses a protected API**

Suppose the user calls:

```
GET /profile
Cookie: connect.sid=s%3Aabc123xyz...
```

The browser automatically attaches the session cookie to the request, subject to cookie rules.

<br>

**STEP 6 — Backend validates the session**

The Express session middleware:

1. Reads the session ID from the cookie.
2. Looks up that session in Redis or another session store.
3. Retrieves the associated session data.
4. Makes the session available through `req.session`.

Example:
Before it we have middleware which validate the session and then user data is added in response
```js
app.get("/profile", (req, res) => {
  if (!req.session.userId) {
    return res.status(401).json({
      message: "Unauthorized"
    });
  }

  res.json({
    userId: req.session.userId
  });
});
```

If the session exists and is valid, the user gets access.

<br>

**STEP 7 — User logs out**

When the user clicks logout:

```js
app.post("/logout", (req, res) => {
  req.session.destroy((err) => {
    if (err) {
      return res.status(500).json({
        message: "Logout failed"
      });
    }

    res.clearCookie("connect.sid");

    res.json({
      message: "Logged out successfully"
    });
  });
});
```

The backend destroys the session, and the browser's session cookie is cleared.
</details>

<br>

> ### Various status code

**1. 1xx – Informational**

Indicates that the request has been received and processing is continuing.

| Status | Meaning             |
| ------ | ------------------- |
| 100    | Continue            |
| 101    | Switching Protocols |
| 102    | Processing          |
| 103    | Early Hints         |

<br>

**2. 2xx – Success**

Indicates that the request was successfully received, understood, and processed.

| Status  | Meaning                       | When to use                                  |
| ------- | ----------------------------- | -------------------------------------------- |
| **200** | OK                            | Successful GET, PUT, PATCH                   |
| **201** | Created                       | Resource successfully created                |
| **202** | Accepted                      | Request accepted for asynchronous processing |
| **204** | No Content                    | Successful request, no response body         |

**Example:**

```js
// GET
res.status(200).json({ message: "User fetched successfully" });

// POST
res.status(201).json({ message: "User created successfully" });

// DELETE
res.status(204).send();
```

<br>

**3. 3xx – Redirection**

Indicates that additional action is required to complete the request.

| Status | Meaning            | When to use                              |
| ------ | ------------------ | ---------------------------------------- |
| 300    | Multiple Choices   | Multiple possible resources              |
| 301    | Moved Permanently  | Resource permanently moved               |
| 302    | Found              | Temporary redirect                       |
| 307    | Temporary Redirect | Temporary redirect, preserve HTTP method |
| 308    | Permanent Redirect | Permanent redirect, preserve HTTP method |

**Important interview difference:**

- 301 vs 302: Permanent vs temporary redirect.
- 307 vs 302: 307 guarantees that the HTTP method is preserved.
- 308 vs 301: 308 guarantees that the HTTP method is preserved.
- 304: Helps improve performance through browser caching.

<br>

**4. 4xx – Client Errors**

Indicates that something is wrong with the request sent by the client.

| Status  | Meaning                | When to use                                         |
| ------- | ---------------------- | --------------------------------------------------- |
| **400** | Bad Request            | Invalid request payload or parameters               |
| **401** | Unauthorized           | Authentication missing or invalid                   |
| **403** | Forbidden              | Authenticated but insufficient permissions          |
| **404** | Not Found              | Resource or endpoint not found                      |
| **405** | Method Not Allowed     | HTTP method not supported                           |
| **406** | Not Acceptable         | Unsupported response format                         |
| **408** | Request Timeout        | Client took too long                                |
| **413** | Content Too Large      | Request payload too large                           |
| **415** | Unsupported Media Type | Unsupported content type                            |
| **429** | Too Many Requests      | Rate limit exceeded                                 |

**Important differences for interviews:**

- **400 vs 422:** 400 means the request itself is invalid. 422 means the request is syntactically valid but contains semantically invalid data.
- **401 vs 403:** 401 means authentication is missing or invalid. 403 means the user is authenticated but doesn't have permission.
- **404 vs 410:** 404 means the resource wasn't found. 410 indicates it is permanently gone.
- **409 vs 422:** 409 means a conflict with the current resource state; 422 means the submitted content cannot be processed.

<br>

**5. 5xx – Server Errors**

Indicates that the server failed to fulfill a valid request.

| Status  | Meaning                    | When to use                                  |
| ------- | -------------------------- | -------------------------------------------- |
| **500** | Internal Server Error      | Unexpected server-side error                 |
| **501** | Not Implemented            | Server doesn't support functionality         |
| **502** | Bad Gateway                | Upstream server returned an invalid response |
| **503** | Service Unavailable        | Server temporarily unavailable               |
| **504** | Gateway Timeout            | Upstream server didn't respond in time       |
| **505** | HTTP Version Not Supported | Unsupported HTTP version                     |
| **507** | Insufficient Storage       | Server cannot store the required data        |
| **508** | Loop Detected              | Infinite processing loop detected            |

**Important differences:**

- **500 vs 502:** 500 is an internal server error. 502 means a gateway or proxy received an invalid response from an upstream server.
- **502 vs 504:** 502 means an invalid upstream response; 504 means the upstream server timed out.
- **503 vs 500:** 503 generally indicates temporary unavailability, while 500 indicates an unexpected server-side failure.

<br>
<br>

> ### Most important status codes to remember

Must know for interviews

| Code | Meaning                |
| ---- | ---------------------- |
| 200  | OK                     |
| 201  | Created                |
| 202  | Accepted               |
| 204  | No Content             |
| 301  | Moved Permanently      |
| 302  | Found                  |
| 304  | Not Modified           |
| 400  | Bad Request            |
| 401  | Unauthorized           |
| 403  | Forbidden              |
| 404  | Not Found              |
| 405  | Method Not Allowed     |
| 409  | Conflict               |
| 413  | Content Too Large      |
| 415  | Unsupported Media Type |
| 422  | Unprocessable Content  |
| 429  | Too Many Requests      |
| 500  | Internal Server Error  |
| 502  | Bad Gateway            |
| 503  | Service Unavailable    |
| 504  | Gateway Timeout        |

<br>
<br>

> ### Suppose api is start giving the timeout error

An API timeout occurs when the client does not receive a response from the server within the expected time.

For example:

- Frontend calls `GET /api/users`.
- Backend starts processing the request.
- Backend queries MySQL.
- The database query takes 40 seconds.
- Frontend expects a response within 30 seconds.
- Frontend throws a timeout error.

You might see errors such as:

```
ETIMEDOUT
ECONNABORTED
Request timeout
504 Gateway Timeout
```

I would follow these steps to troubleshoot:

1. **Check whether the request reaches the backend**

   Check application logs. If the request doesn't reach Node.js, investigate API Gateway, load balancer, networking, DNS, or frontend configuration.
2. **Check API execution time**

   Add logs to identify how much time the API takes to execute.
   ```js
   app.use((req, res, next) => {
     const start = Date.now();

     res.on("finish", () => {
       console.log(
         req.method,
         req.originalUrl,
         Date.now() - start,
         "ms"
       );
     });

     next();
   });
   ```
3. **Check database queries**

   Investigate slow MySQL queries, missing indexes, table scans, locks, and connection pool exhaustion.
4. **Check external API calls**

   If your backend calls third-party APIs, check whether those services are responding slowly.
5. **Check Node.js event loop**

   CPU-intensive synchronous operations can block the event loop, preventing other requests from being processed.
6. **Check infrastructure timeout settings**

   Check timeout configurations in Nginx, API Gateway, load balancers, and application servers.

<br>

> ### How would you handle it in Node.js, means you are facing the timeout in node js?

For external API calls, configure a timeout and handle the error properly.

```js
const axios = require("axios");

async function getUserData() {
  try {
    const response = await axios.get(
      "https://example.com/users",
      {
        timeout: 5000
      }
    );

    return response.data;

  } catch (error) {
    if (error.code === "ECONNABORTED") {
      console.log("External API timeout");
    }

    throw error;
  }
}
```

Here, the request will timeout after 5 seconds.

**Important:** Increasing the timeout is not always the solution. First identify why the API is taking longer than expected.

<br>
<br>

> ### What is API Gateway?

Simple term, It accepts the client API request and route them to correct backend service based on API endpoint.

<br>

**How does API Gateway work?**

Imagine you are building an e-commerce application with multiple microservices.

For example:

Suppose the frontend makes these requests:

- `GET /users/123`
- `GET /orders/456`
- `POST /payments`

The API Gateway checks the request and forwards it to the appropriate microservice.

<br>

**What are the responsibilities of an API Gateway?**

| Responsibility       | Explanation                                  |
| -------------------- | -------------------------------------------- |
| Routing              | Routes requests to the appropriate service   |
| Authentication       | Verifies JWT tokens or API keys              |
| Rate limiting        | Restricts excessive requests from clients    |
| Load balancing       | Distributes traffic across service instances |
| Request validation   | Validates incoming request parameters        |
| Logging              | Maintains request and response logs          |
| SSL termination      | Handles HTTPS/TLS connections                |
| Response aggregation | Combines responses from multiple services    |

**Real-world example using Node.js**

Suppose you have three Express applications:

- User Service: `localhost:3001`
- Order Service: `localhost:3002`
- Payment Service: `localhost:3003`

Without API Gateway, your frontend communicates with all three services directly.

With API Gateway:

```
Frontend
    |
    v
API Gateway (localhost:3000)
    |
    |---- /users    ---> User Service (3001)
    |
    |---- /orders   ---> Order Service (3002)
    |
    |---- /payments ---> Payment Service (3003)
```

**Api gateway as Authentication**

![alt text](image-34.png)

Here we can add the authentication at gateway level and we need to add it every service like invoice, order and sales

![chatgpt](https://images.openai.com/static-rsc-4/JWBwcw7MaZ7oqU1AxF4aBZaEEl3Sm25UwxuwVLhCuVa2q7PoMNzKg5L_ZDMsLGdo_D_Od3M2A9atuJrBBjjlzZdwXNxi4Bf7cXZ9dd1UGPnu7zFisSrQo9yrlUZLxBwKAScp2xdBX8sr5PEqQwFVdfagdgPeuoUFjAxnmH9-eO9vC4FFQSQItlylPoDaiIQc?purpose=fullsize)


#### API Gateway vs Load Balancer

This is an important interview question.

| API Gateway                                  | Load Balancer                                |
| -------------------------------------------- | -------------------------------------------- |
| Routes requests based on API paths and rules | Distributes traffic across backend instances |
| Handles authentication and API authorization | Primarily handles traffic distribution       |
| Supports rate limiting and API throttling    | Focuses on availability and scalability      |
| Can aggregate multiple service responses     | Usually forwards requests to backend targets |
| Common in microservices architectures        | Common in horizontally scaled applications   |

They can also work together.

For example:

```
Frontend
   |
   v
API Gateway
   |
   v
Load Balancer
   |
   |---- Node Server 1
   |---- Node Server 2
   |---- Node Server 3
```

<br>

#### Centralized authentication and authorization

Without a gateway, each service may independently perform the same token-validation work.

With a gateway, we can validate authentication centrally and reject invalid requests before they reach the backend.

```
Client
  |
  | JWT Access Token
  v
API Gateway
  |
  | Validate token
  |
  +-- Invalid → 401 Unauthorized
  |
  +-- Valid → Forward request
                  |
                  v
              User Service
```

Important: The gateway can validate authentication, but individual services must still enforce their own resource-level authorization.

For example, the gateway may verify that a user is logged in, while the Order Service checks whether that user actually owns order `101`.

#### Are there disadvantages?

Yes. As a senior developer, I would also explain the trade-offs.

- Single point of failure: An unavailable gateway can make multiple services inaccessible. Use multiple instances or managed high-availability infrastructure.
- Additional latency: Every request passes through another network component.
- Potential bottleneck: If gateway capacity is insufficient, it can limit overall system throughput.
- Operational complexity: Adds routing rules, security configurations, deployments, and monitoring responsibilities.
- Overcentralization: Too much business logic in the gateway creates tight coupling and makes independent service deployments harder.

#### Advanced interview follow-up

Interviewer: If your API Gateway is responsible for authentication, rate limiting, and routing, what happens when the API Gateway itself goes down?

Answer: I would deploy multiple gateway instances across availability zones, put them behind a highly available traffic entry point, and configure health checks, autoscaling, monitoring, and failover. I would also avoid depending on a single unreplicated configuration store or authentication dependency.

Key senior-level principle: An API Gateway simplifies distributed-system communication, but its own architecture must be resilient enough to avoid becoming the weakest part of the system.


<br>
<br>

> ### Api gateway timeout is 30 seconds

<br>
<br>

> ### You have 20 lakh (2 million) records in your database. How will you optimize the approach to fetch and process these records

#### 1. First, understand the requirement

I would not directly fetch all 20 lakh records into `Node.js memory`.

First, I would clarify:

- Do we need to display all records on the frontend?
- Do we need to process all records in the backend?
- Is this a reporting or export requirement?
- Do we need real-time data or historical data?

<br>

The optimization strategy depends on the use case.

#### 2. If we need to display records on frontend

I would implement `pagination` instead of fetching all records.

**Approach: Limit and Offset**

```sql
SELECT id, name, email
FROM users
ORDER BY id
LIMIT 100 OFFSET 0;
```

For the next page:

```sql
SELECT id, name, email
FROM users
ORDER BY id
LIMIT 100 OFFSET 100;
```

**Note**: However, with millions of records, `large OFFSET` values `become expensive` because the `database still has to scan` and `skip preceding rows`.

<br>

**Better approach: Cursor-based pagination (Keyset pagination).**

```sql
SELECT id, name, email
FROM users
WHERE id > 1000
ORDER BY id
LIMIT 100;
```

Here, we `fetch records using the last fetched ID`.

Benefits:

- Avoids scanning and skipping large offsets.
- Better performance for large datasets.
- More consistent pagination when new records are inserted.

Make sure `id` is `indexed`.

<br>

#### 3. Optimize database queries

I would focus on the following:

**A. Indexing**

Create indexes on frequently used WHERE, JOIN, and ORDER BY columns.

```sql
CREATE INDEX idx_users_email ON users(email);
```

For example, if we frequently filter by status and created date:

```sql
CREATE INDEX idx_status_created
ON users(status, created_at);
```

Use `EXPLAIN` to understand whether the query is using indexes or performing a full table scan.

**B. Avoid SELECT**

Instead of:

```sql
SELECT * FROM users;
```

Use:

```sql
SELECT id, name, email FROM users;
```

Fetch only the required columns to reduce disk I/O, network transfer, and memory consumption.


**C. Optimize JOINs**

- Ensure JOIN columns are indexed.
- Avoid unnecessary JOINs.
- Check query execution plans.
- Avoid N+1 query problems.

<br>

#### 4.Instead of converting all 1 million records into one large JSON response and sending it at once, we stream the data in chunks.

```js
app.get("/users", async (req, res) => {
  res.setHeader(
    "Content-Type",
    "application/x-ndjson"
  );

  const stream = db.queryStream(
    "SELECT * FROM users"
  );

  stream.on("data", (user) => {
    res.write(JSON.stringify(user) + "\n");
  });

  stream.on("end", () => {
    res.end();
  });

  stream.on("error", (err) => {
    res.destroy(err);
  });
});
```

<br>

#### 5. If the requirement is to export 20 lakh records

I would avoid loading all records into an array and generating an Excel file in memory.

Instead:

1. Fetch records in batches or use a database cursor/stream.
2. Process records incrementally.
3. Write output using a streaming Excel/CSV writer.
4. Store the generated file in AWS S3.
5. Provide a pre-signed download URL to the frontend.

This keeps memory consumption under control.

<br>

> ### Can you explain the CI/CD pipeline of your project?

**Typical Node.js CI/CD pipeline**

1. **Developer pushes code**

   Developer pushes changes to GitHub/GitLab.
2. **CI pipeline triggers**

   GitHub Actions / Jenkins starts the workflow.
3. **Install dependencies**

   npm ci installs dependencies from package-lock.json.
4. **Code quality and testing**

   ESLint, unit tests, integration tests.
5. **Build application**

   Create Docker image or production build.
6. **Push artifact**

   Push Docker image to Amazon ECR or another registry.
7. **Deploy application**

   Deploy to EC2, ECS, Kubernetes, etc.
8. **Post-deployment checks**

   Health checks, logs, and monitoring through CloudWatch.

Successful deployment

<br>

> ### Important concepts you should know

| Concept               | Meaning                                                     |
| --------------------- | ----------------------------------------------------------- |
| CI                    | Continuous Integration – automatically testing code changes |
| CD                    | Continuous Delivery or Continuous Deployment                |
| Build                 | Preparing application for deployment                        |
| Artifact              | Deployable output, such as a Docker image                   |
| Pipeline              | Automated sequence of steps                                 |
| Rollback              | Returning to a previous working version                     |
| Environment variables | Managing environment-specific configurations                |
| Monitoring            | Checking application health after deployment                |

<br>

**CI vs CD:**

- Continuous Integration: Every code change is automatically integrated and tested.
- Continuous Delivery: Code is automatically prepared for release, but production deployment may require manual approval.
- Continuous Deployment: Every change that passes the pipeline is automatically deployed to production.

<br>
<br>

> ### What is KMS, and what is used for ?

**AWS KMS (Key Management Service)** is an AWS-managed service used to **create, store, manage, and control cryptographic keys** that are used to encrypt and decrypt sensitive data.

In simple terms, KMS helps you protect your application's sensitive data by managing the encryption keys securely.

<br>

#### 1. Why do we need KMS?

Imagine you have a Node.js backend application that stores user information, payment details, documents, and other sensitive data.

You want to ensure that even if someone gets access to your database or S3 bucket, they cannot read the sensitive information without the required decryption key.

This is where KMS comes into the picture.

KMS manages the encryption keys so that you don't have to manually create, store, rotate, and secure encryption keys.

<br>

#### 2. Where is KMS used?

Some common AWS services that integrate with KMS:

**1. S3 Bucket Encryption**

When you upload files to S3, you can use KMS to encrypt them (SSE-KMS). When someone downloads the file, S3 uses KMS to help decrypt it.


**2. RDS Database Encryption**

You can use KMS keys to encrypt your MySQL or PostgreSQL database storage, automated backups, and snapshots.

**3. EBS Volume Encryption**

When you attach an EBS volume to an EC2 instance, KMS can be used to encrypt the disk data.


**4. Secrets Manager**

Secrets Manager uses KMS to encrypt sensitive information such as database credentials, API keys, and passwords.

<br>

#### 3. How does KMS work? (Practical example)

1. You create a KMS key in AWS.
2. You configure your S3 bucket to use that KMS key for server-side encryption (SSE-KMS).
3. Your Node.js backend generates a pre-signed URL.
4. The frontend uploads the file directly to S3 using that URL.
5. S3 encrypts the uploaded file using its server-side encryption mechanism, with KMS managing the encryption key.
6. When an authorized user downloads the file, S3 decrypts it transparently.

**Important:** Your Node.js application doesn't need to download the KMS key or manually encrypt/decrypt the file. S3 handles the encryption and decryption.

#### 4. Types of KMS keys

There are two important concepts:

| Key type              | Explanation                                                                               |
| --------------------- | ----------------------------------------------------------------------------------------- |
| AWS-owned keys        | Created and managed by AWS. You don't manage their policies or lifecycle.                 |
| AWS-managed keys      | Created and managed by AWS for a particular AWS service, such as `aws/s3`.                |
| Customer-managed keys | You create and manage them. You control permissions, rotation settings, and key policies. |

For production applications, customer-managed keys are useful when you need more control over encryption permissions and auditing.

#### 5. KMS vs Secrets Manager

These two services are often confused.

| AWS KMS                  | AWS Secrets Manager                 |
| ------------------------ | ----------------------------------- |
| Manages encryption keys  | Stores sensitive secrets            |
| Encrypts/decrypts data   | Stores DB passwords, API keys, etc. |
| Controls key permissions | Controls access to secrets          |
| Supports key rotation    | Supports secret rotation            |

For example:

- KMS: Manages the key used to encrypt your database password.
- Secrets Manager: Stores the actual database password.

<br>
<br>

> ### What is the difference between encryption at rest and encryption in transit?

The difference between **Encryption at Rest** and **Encryption in Transit** is based on *where the data is located when encryption is applied.*


#### 1. Encryption at Rest

Encryption at rest means **encrypting data when it is stored somewhere**, so that even if someone gets unauthorized access to the physical storage or underlying files, they cannot read the actual data.

For example, consider your Node.js application storing user documents in an AWS S3 bucket.

- A user uploads a document to S3.
- S3 encrypts the document before storing it.
- The actual stored data remains encrypted.
- When an authorized user downloads the document, S3 decrypts it before returning it.

<br>

#### 2. Encryption in Transit

Encryption in transit means **encrypting data while it is moving from one system to another over a network.**

For example, consider a React frontend communicating with your Node.js backend.

- User enters login credentials.
- Frontend sends an API request to the Node.js backend.
- HTTPS (TLS) encrypts the communication.
- Even if someone intercepts the network traffic, they cannot easily read the credentials.

**Where is it used?**

- HTTPS/TLS communication.
- Frontend-to-backend API requests.
- Backend-to-database connections using TLS.
- Service-to-service communication.

**Important interview point:** Encryption at rest and encryption in transit complement each other. A secure application should ideally implement both.

<br>
<br>

> ### How would you handle 10,000 concurrent database connections?

#### 1. First, understand the problem

Let's assume we have a Node.js application running on multiple instances, and 10,000 users are accessing APIs simultaneously.

If every incoming request creates a new database connection, we could quickly exhaust the database's available connections.

For example:

- 10,000 concurrent requests.
- Each request opens a new MySQL connection.
- Database connection limit is 1,000.

The application will start receiving connection errors once the database reaches its connection limit.

Also, maintaining thousands of idle connections consumes database memory and other resources.

<br>

#### 2. How would I handle it?

I would use the following strategies.

<br>

**1. Connection pooling**

This is the first and most important step.

**Connection pooling** : Database connection pooling means creating a fixed number of database connections and reusing them across multiple requests instead of creating a new connection for every request.

Instead of creating a new database connection for every request, I would maintain a pool of reusable connections.

For example, in Node.js with MySQL:

```js
const mysql = require('mysql2/promise');

const pool = mysql.createPool({
    host: 'localhost',
    user: 'root',
    password: 'password',
    database: 'mydb',

    waitForConnections: true,
    connectionLimit: 50,
    queueLimit: 500
});

async function getUsers() {
    const [rows] = await pool.query(
        'SELECT * FROM users'
    );

    return rows;
}
```

Here:

- `connectionLimit: 50` means the application instance can maintain up to 50 connections.
- `waitForConnections: true` means requests wait when all connections are busy.
- `queueLimit: 500` limits the number of queued requests.

**Important:** If we have 10 application instances, each maintaining 50 connections, the database can receive up to 500 connections.

<br>

**2. Use multiple application instances**

I would horizontally scale the Node.js application using Kubernetes, ECS, or EC2 with a load balancer.

For example:

```
            10,000 concurrent users
                        |
                Load Balancer
    |                 |                 |
Node.js 1        Node.js 2           Node.js 2
(Pool: 50)          (Pool: 50)           (Pool: 50)
      | _______________ | _________________   |
                MySQL Database
    (150 maximum application connections in this example)
```

The key point is that each application instance has its own connection pool.

<br>

**3. Use a database connection proxy**

If we have thousands of application connections, I would consider using a connection proxy.

For MySQL, we can use:

- ProxySQL
- MySQL Router (depending on the architecture)

For PostgreSQL, PgBouncer is a popular choice.

A proxy can manage and reuse database connections, reducing the number of actual connections reaching the database.

<br>

**4. Optimize database queries**

Having 10,000 concurrent requests doesn't necessarily mean the database needs 10,000 connections.

I would optimize queries to reduce the time each connection remains occupied.

For example:

- Add appropriate indexes.
- Avoid unnecessary joins.
- Use pagination.
- Avoid N+1 queries.
- Analyze slow queries.
- Fetch only the required columns.

The faster a query completes, the sooner its connection becomes available for another request.

<br>

**5. Use caching**

I would introduce Redis for frequently accessed data.

For example, if thousands of users request the same product information, instead of querying MySQL for every request, I would serve the data from Redis.

```js
async function getProduct(id) {
    const cached = await redis.get(`product:${id}`);

    if (cached) {
        return JSON.parse(cached);
    }

    const [rows] = await pool.query(
        'SELECT * FROM products WHERE id = ?',
        [id]
    );

    if (rows.length) {
        await redis.set(
            `product:${id}`,
            JSON.stringify(rows[0]),
            'EX',
            300
        );
    }

    return rows[0];
}
```

This reduces database load significantly for frequently accessed data.

<br>

**6. Read replicas**

If the application has a high number of read operations, I would introduce read replicas.

- Write operations go to the primary database.
- Read operations go to read replicas.

This distributes read traffic across multiple database instances.

<br>

**7. Implement backpressure and timeouts**

Even with pooling, requests can accumulate in the connection queue.

I would implement:

- Connection acquisition timeouts.
- Query execution timeouts.
- Request rate limiting.
- Queue limits.
- Graceful degradation when the database is overloaded.

This prevents the application from accepting unlimited work when the database cannot process it.

<br>

3. How would I calculate the connection pool size?**

Let's assume:

- 10 Node.js instances.
- Each instance has 50 connections.

Total potential connections: 10 * 50 = 500

If MySQL supports 600 connections for the application workload, this configuration leaves some connection capacity for other services and administrative operations.

However, the pool size should be determined through load testing, query latency, database CPU, memory, and workload characteristics.

**Important interview point:** Connection pool size should not be directly proportional to the number of concurrent users.

10,000 concurrent users do not mean 10,000 database connections are required.


<br>
<br>

> ### What happens if all connections in a connection pool are occupied?

If all connections are occupied, new requests wait in a queue until an existing connection becomes available.

For example:
- Pool size = 50.
- All 50 connections are busy.
- The 51st request waits.
- Once one connection finishes its query and is released, the waiting request gets that connection.
If the queue limit is reached, new requests may receive a connection acquisition error or timeout.

<br>

> ### Why you have considered the microservice instead of monolithic

| Reason                 | Benefit                                                                   |
| ---------------------- | ------------------------------------------------------------------------- |
| Independent deployment | Deploy one service without deploying everything                           |
| Independent scaling    | Scale only the heavily used services                                      |
| Fault isolation        | One service failure doesn't necessarily bring down the entire application |
| Technology flexibility | Different services can use different technologies                         |
| Team independence      | Different teams can own different services                                |

<br>

#### When would you choose monolithic?

Monolithic architecture is often better when:

- You are building a small or medium-sized application.
- Your development team is small.
- Business requirements are changing frequently.
- You don't need independent scaling.
- You want simpler development, testing, deployment, and debugging.


<br>

> ### Suppose only 1 ticket left and it is visible to 100 person and 100 person request it at same time

This is a very common **concurrency problem** in backend development. It is also known as a **Race Condition**.

Let's understand how you would handle this in a Node.js + Express + MySQL application.

### 1. The problem

Suppose:

- Only 1 ticket is available.
- 100 users see that 1 ticket is available.
- All 100 users click the Buy Ticket button at almost the same time.
- All 100 requests reach your Node.js backend.

If your backend executes the following logic:

```js
const ticket = await db.query(
  "SELECT available_tickets FROM events WHERE id = 1"
);

if (ticket.available_tickets > 0) {
  await db.query(
    "UPDATE events SET available_tickets = available_tickets - 1 WHERE id = 1"
  );

  return "Ticket booked successfully";
}
```

**Problem:** Multiple requests can read `available_tickets = 1` before any request updates it.

As a result, multiple users might get a successful booking even though only one ticket exists.

<br>

### Solution 1: Atomic UPDATE (Recommended)

MySQL allows us to perform the availability check and decrement in a single SQL statement.

```sql
UPDATE events
SET available_tickets = available_tickets - 1
WHERE id = 1
AND available_tickets > 0;
```

Now check the affected rows.

```js
const [result] = await db.execute(
  `UPDATE events
   SET available_tickets = available_tickets - 1
   WHERE id = ?
   AND available_tickets > 0`,
  [eventId]
);

if (result.affectedRows === 1) {
  return "Ticket booked successfully";
}

return "Sorry, ticket is no longer available";
```

**Why does this work?**

MySQL executes this UPDATE atomically. Concurrent updates to the same row are serialized using row-level locking (for InnoDB).

Imagine 100 requests:

- Request 1 acquires the row lock.
- It checks availability and decrements 1 to 0.
- Other requests wait for the lock.
- Once the first transaction commits, subsequent requests find availability as 0.
- They update zero rows.

Final result

Only one user successfully books the ticket.

<br>

### Solution 2: SELECT FOR UPDATE (Pessimistic Locking)

You can also use database transactions with row-level locking.

```js
const connection = await pool.getConnection();

try {
  await connection.beginTransaction();

  const [rows] = await connection.execute(
    `SELECT available_tickets
     FROM events
     WHERE id = ?
     FOR UPDATE`,
    [eventId]
  );

  if (rows[0].available_tickets <= 0) {
    await connection.rollback();
    return "Ticket sold out";
  }

  await connection.execute(
    `UPDATE events
     SET available_tickets = available_tickets - 1
     WHERE id = ?`,
    [eventId]
  );

  await connection.commit();

  return "Ticket booked successfully";

} catch (error) {
  await connection.rollback();
  throw error;
} finally {
  connection.release();
}
```

Here, `SELECT FOR UPDATE` locks the selected row until the transaction commits or rolls back.

Other transactions trying to lock the same row must wait.

<br>

### What I would recommend in a real production system

For a real ticketing platform, I would additionally implement:

1. **Temporary reservation:** Reserve the ticket for 5–10 minutes while payment is in progress.
2. **Payment integration:** Initiate payment after reservation.
3. **Reservation expiry:** Release the ticket if payment fails or the reservation expires.
4. **Idempotency:** Prevent duplicate bookings if the client retries the same request.
5. **Database transactions:** Keep ticket inventory and booking records consistent.


<br>

# System design end to end


<br>

> ### 1. Design a url shortner

1. Gather Requirements
2. API Design / Database Design
3. High Level design
4. Deep Dives


#### Functional Requirements (basically website kaise behave karegi aur uske features kya honge)

1. URL Shortning - Get UNIQUE url
  - Optionally support custom alias
  - optionally support an expiration time
2. URL Redirection
3. Link Analytics


#### Non-functional Requirements - kind of scalabity feature

1. Minimize redirect latency (~200ms)
2. 100 Million daily average user
3. 1 billion reads per day ie 10 thounds rates per second
4. 1 to 5 Billion lifetime urls
5. Unique url generated



Lets Design it

1. Use the CAP theorem, we have to choose b/w C and A, we will choose A because it matches, and below will be the schema of data
  ```
  short_url
  long_url
  user_id
  ```

2. Now we design the api. We can see that there is two core functional requirement so we will create two api.

**To short the url**
POST /urls -> shortUrl
{
  long_url,
  alisa?,
  expirationTime
}


**Redirection**
GET {short_url} -> Redirect to OriginalUrl 



3. Considering the generated url string to be base64 ie it contains a-z,A-Z,0-9 only. It is more human readable
4. Since we have the 1-5 Billion lifetime url store in the DB, we will be string length to be 6, because it choose 2 then it will be 64^2 ie 4096, 64^6 ie 68,719,476,736 ie 68 Billion which satisfy the requirement

```
1,000             -> Thousand
1,000,000         -> Million
1,000,000,000     -> Billion
```

5. Now the challenge comes that how we generate the unique url. We will manage a counter in redis lets say 500 now the new request comes then it will be 501 then we will convert the 501 in base64 ie NTAx

6. Now if the user hits the GET url, then we have two options
  - 301 permanent redirection -> in case this it will be cached in browser the targeted url, so next time hits then it do not goes to server, it gets from cache and redirect
  - 302 temporary redirection -> hits the server everytime

  Since we are taking the analytics so we prefer the 302.

7. So now when we hit the geturl, we need to get data from DB master faster
    - we can do is indexing
    - we can add the redis befor checking the DB
  