# Task Queues And Background Jobs

Any code that runs outside the request-response cycle, deferred, retryable, non-blocking, is a background job.
# Background Task

- doesnt needs to be synchronous
- ![[Pasted image 20261218151346.png]]
##### Example :
Implementing a Emnail provider 

![[Pasted image 20261218151620.png]]

### How Task Queue Works

Producer 

Your application code (any language/framework). Creates a task, serializes it (usually JSON), and pushes it into the queue. This is called **enqueuing** (ENQ).

Queue / Broker

The middleware that stores tasks until a worker is ready. Examples: Redis, RabbitMQ, Amazon SQS. Provides durability, ordering, and delivery guarantees.

Consumer / Worker 
A separate process (or thread) that constantly polls the queue, picks up tasks (this is **dequeuing**: DEQ), deserializes them, and executes the registered handler function

Handler 
The actual function/method registered for a task type. Contains the real business logic (e.g., calling the email API). Same code you’d run synchronously, but now living inside a worker


### Producer and Consumer Deep Dive

### The Producer Side

The producer’s responsibility is minimal and fast, it should never do heavy work. Its only job:

1. Gather all data the consumer will need to perform the task.
2. Serialize that data into a portable format (JSON).
3. Push the serialized payload into the queue.
4. Return, immediately. Do not wait.
### The Consumer / Worker Side

The consumer runs as a **separate process**: either in the same codebase (a different entry-point / binary) or an entirely separate service. It:

1. **Configures which queue to listen on**: different queues for different task types (email queue, notification queue, image processing queue, etc.).
2. **Registers handlers**: for each task type, a function is registered. When that task is dequeued, that function is called.
3. **Polls or is pushed tasks**: depending on the broker (Redis/RabbitMQ use long-polling; SQS uses polling intervals).
4. **Deserializes the payload**: JSON -> native struct/dict/object.
5. **Executes the handler**: the actual work: calling the email API, resizing the image, etc.
6. **Acknowledges (ACK) success**: tells the queue the task is done and can be removed.
7. **Reports failure (NACK)**: on error, the queue knows to retry.

### Brokers

 Queue -> backed by message broker
 ![[Pasted image 20261219125827.png]]


> Redis streams used mostly for message broker
 or 
 AWS SQS


##### Dead Letter Queue (DLQ)

After exhausting all retries, the task is moved to a **Dead Letter Queue**. This is a separate queue for persistently-failed tasks. Engineers can inspect DLQ messages, diagnose the root cause, and manually replay them after the issue is fixed.


![[Pasted image 20261219130407.png]]



### Types of Background Tasks

One-Off Tasks

Triggered once by a specific event. Send verification email, welcome email, password-reset link, in-app notification. Most common type.


Recurring Tasks

Scheduled at fixed intervals. Weekly reports, daily digest emails, DB cleanup jobs, orphan session purging. Implemented via cron-like schedulers.

Chain Tasks

Parent-child dependencies. Task B can only run after Task A succeeds. Tasks at the same level can run in parallel. Classic: video upload pipeline.

Batch Tasks

One trigger fans out into many parallel tasks. Delete account spawns sub-tasks per resource type. Send 10k reports at midnight.


![[Pasted image 20261219130601.png]]

### Push Notifications: How It Actually Works

Your backend **cannot** send a push notification directly to a phone. Here’s the full flow:

1. User installs the app -> the OS generates a unique device token (Apple APNs token / Google FCM token).
2. App sends that token to your backend on first launch, you store it per-user in your DB.
3. When you want to notify the user: enqueue a “send push notification” task with the user’s device token + message payload.
4. Worker dequeues -> calls Apple APNs or Google FCM API with the token and payload.
5. Apple/Google deliver the notification to the device via the OS-level push channel.

