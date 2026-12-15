# Distributed Volunteer Computing Platform

A cloud-based platform that splits large computational jobs into small independent tasks. It puts them into a shared pool and lets anyone who connects a worker help solve them. A worker can be a browser tab on a phone or a program running on a laptop.

Course project for *IoT and Cloud Computing*, built on AWS.

## 1. Business context

### Problem

Many computational problems are too slow for a single machine but are embarrassingly parallel. They can be cut into many pieces that do not depend on each other. Examples are rendering an image tile by tile, searching a huge range of numbers, or running a statistical simulation. Usually you would rent a cluster for this. Meanwhile, the people around you have idle CPUs in their pockets and on their desks.

Projects such as SETI@home, Folding@home and BOINC showed that volunteer computing works. However, joining them requires installing software, and the results are invisible to participants.

### Solution

The platform makes volunteer computing lightweight and visible:

1. A Job Owner submits a job, for example "render this fractal" or "find a hash with 6 leading zeros".
2. The platform splits the job into independent tasks and places them into one shared task pool.
3. Contributors connect workers. They can open a web page (e.g. by scanning a QR code) or run a small command-line program.
4. Each idle worker takes the next available task from the pool, computes it and sends the result back. Any worker can take any task of any job.
5. The platform assembles the final result, while everyone can watch the progress and the leaderboard live.

The platform tolerates failures and untrusted participants: abandoned tasks return to the pool, and suspicious results are re-checked.

### Value

- Job Owners get computing power for free from volunteers, without managing any infrastructure.
- Contributors can join in seconds from any device and see their personal contribution.
- Observers see distributed computing happen in real time, which makes the platform useful for teaching and demos.
- For the course, the project shows message brokering (MQTT), cloud compute, storage and databases working together as one system. The clients are real programs, not simulated devices.

## 2. Glossary

- Job: a computational problem submitted by a Job Owner. It has a type, parameters, a status and a final result.
- Job type: a kind of problem the platform knows how to split, compute and combine.
- Task: an independent piece of a job. It can be computed without knowing the results of other tasks.
- Shared task pool: the single queue of all tasks of all active jobs. Workers take tasks from it.
- Worker: a client program that requests tasks, computes them and returns results. It runs in a browser or as a CLI program.
- Lease: a time-limited assignment of a task to a worker. An expired lease returns the task to the pool.
- Contribution: credit for the tasks whose results the platform accepted from a worker.
- Early termination: finishing a job before all tasks are done, because the answer is already found.

## 3. Actors

- Job Owner (person): creates jobs, watches their progress and gets the results. For example a lecturer, a researcher or a student.
- Contributor (person): a volunteer who donates computing power by running a worker.
- Observer (person): anyone who watches the public progress view and the leaderboard, e.g. the audience during a presentation.
- Administrator (person): keeps the platform healthy, moderates workers and can stop any job.
- Worker (client system): the program that does the actual computing on behalf of a Contributor.
- E-mail System (external system): delivers notifications to Job Owners.

## 4. Job types

The platform supports several job types. Each one defines three things: how to split a job into tasks, how to compute one task and how to combine the results. New types can be added without changing the platform's core.

The initial set covers three typical patterns of parallel work:

| Job type | Pattern | What a task is | Final result |
|---|---|---|---|
| Fractal rendering (Mandelbrot set) | Map: every task produces a piece of the result | One tile of the image | An image assembled from all tiles |
| Proof-of-work search ("mining") | Search: stop as soon as one task succeeds | A range of candidate numbers (nonces) | The first nonce whose hash satisfies the difficulty |
| Monte Carlo estimation (e.g. the number π) | Aggregate: combine many partial results | A batch of random samples | An estimate that becomes more accurate with every task |

The list of job types is intentionally open and may change during development.

## 5. Use cases

| ID | Use case | Primary actor |
|---|---|---|
| UC-01 | Submit a job | Job Owner |
| UC-02 | Monitor job progress | Job Owner, Observer |
| UC-03 | Retrieve the job result | Job Owner |
| UC-04 | Cancel a job | Job Owner, Administrator |
| UC-05 | Join as a browser worker | Contributor |
| UC-06 | Run a CLI worker | Contributor |
| UC-07 | Process a task from the shared pool | Worker |
| UC-08 | Recover an abandoned task | System |
| UC-09 | Terminate a job early | System |
| UC-10 | Verify results | System |
| UC-11 | View the leaderboard | Contributor, Observer |
| UC-12 | Moderate workers | Administrator |
| UC-13 | Receive a completion notification | Job Owner |

### UC-01: Submit a job

Actor: Job Owner. Precondition: the Job Owner has access to the dashboard.

1. The Job Owner selects a job type.
2. The Job Owner sets its parameters (e.g. image size and zoom area, or difficulty).
3. The system validates the parameters and creates the job.
4. The system splits the job into tasks and adds them to the shared task pool.
5. The job appears in the dashboard with the status "Running".

Alternative flow: if the parameters are invalid or the job is too large, the system rejects it and explains why.

### UC-05: Join as a browser worker

Actor: Contributor.

1. The Contributor opens the worker page by link or QR code.
2. The Contributor enters a nickname (optional) and presses "Start".
3. The worker connects to the platform and starts requesting tasks, using the available CPU cores.
4. The page shows the tasks completed, the current speed and the Contributor's rank.
5. The Contributor can stop at any time by pressing "Stop" or closing the page.

### UC-07: Process a task from the shared pool

Actor: Worker.

1. An idle worker requests a task.
2. The system takes the next task from the shared pool and leases it to the worker. The task may belong to any active job.
3. The worker computes the task and sends the result back.
4. The system accepts the result, marks the task as done and updates the job progress and the worker's contribution.
5. The worker requests the next task.

Alternative flow: if the pool is empty, the worker waits until new tasks appear.

### UC-08: Recover an abandoned task

Actor: System. Trigger: a worker disconnects, or a lease expires without a result.

The system returns the task to the shared pool, and another worker can take it. No result is lost, and none is counted twice.

### UC-09: Terminate a job early

Actor: System. Trigger: a task of a search-type job returns a valid answer.

The system marks the job as completed, removes its remaining tasks from the pool and tells the workers that are still busy with them to stop.

### UC-10: Verify results

Actor: System.

The system gives a share of tasks to more than one worker and compares the results. Where possible, it also checks results directly (e.g. by recomputing one hash). If the results do not match, the task is recomputed and the suspicious worker is flagged for the Administrator.

## 6. User stories

### Job Owner

- US-01. As a Job Owner, I want to create a job by choosing a type and its parameters, so that I can run a heavy computation without my own infrastructure. Acceptance: the job is created, split into tasks and visible in the dashboard with progress at 0%.
- US-02. As a Job Owner, I want to see the progress of my job live, so that I know how soon it will finish. Acceptance: progress, the number of active workers and the estimated time are updated without reloading the page.
- US-03. As a Job Owner, I want to download the result of a finished job, so that I can use it outside the platform.
- US-04. As a Job Owner, I want to cancel a running job, so that I stop wasting volunteers' resources. Acceptance: the remaining tasks are removed from the pool, and busy workers are told to stop.
- US-05. As a Job Owner, I want to receive an e-mail when my job is finished, so that I do not have to watch the dashboard.

### Contributor

- US-06. As a Contributor, I want to join from my phone by scanning a QR code, without installing anything, so that I can help in seconds.
- US-07. As a Contributor, I want to run a worker on my computer from the command line, so that I can contribute more power for a longer time.
- US-08. As a Contributor, I want to see how many tasks I have completed and my place in the leaderboard, so that I feel my contribution matters.
- US-09. As a Contributor, I want to stop contributing at any moment without breaking anything, so that I stay in control of my device. Acceptance: the platform returns my unfinished task to the pool automatically.

### Observer

- US-10. As an Observer, I want to watch a job being solved live (e.g. a fractal image filling in tile by tile), so that I can see how distributed computing works.
- US-11. As an Observer, I want to see the leaderboard of contributors, so that I can follow the competition.

### Administrator

- US-12. As an Administrator, I want to see all connected workers and their status, so that I can monitor the platform.
- US-13. As an Administrator, I want to disconnect or ban a worker that sends wrong results, so that it cannot spoil the jobs.

## 7. Business rules

- BR-01. A job consists only of independent tasks. No task needs the result of another task.
- BR-02. There is one shared task pool for all active jobs. Any worker may take any task of any job.
- BR-03. The platform decides which task a worker gets next, following a scheduling policy (initially first-come, first-served by job).
- BR-04. A worker gets a task only when it asks for one (pull model), so slow and fast devices each work at their own pace.
- BR-05. Each assigned task is leased for a limited time. If the worker disconnects or the lease expires, the task returns to the pool.
- BR-06. A job is completed when all its tasks are done, or when its type defines early termination and the answer is found.
- BR-07. Workers are untrusted. A share of tasks is verified, and workers with mismatching results are flagged.
- BR-08. Contribution counts only for accepted results.
- BR-09. A cancelled or completed job releases all its remaining tasks immediately.
- BR-10. Results of finished jobs stay available for download for a limited retention period.

## 8. Non-functional requirements

- Cloud-hosted: all server-side components run in AWS. Only the workers run on contributors' devices.
- Scalability: supports at least a lecture hall of contributors (about 50–100 concurrent workers).
- Fault tolerance: losing any worker at any moment never loses or corrupts a job.
- Responsiveness: live progress reaches the dashboard within about 1–2 seconds.
- Accessibility: the browser worker runs on any modern desktop or mobile browser.
- Security: each client can only read and write its own messages, and the platform validates all results.
- Cost: the system fits within the AWS Free Tier or the course budget.

## 9. Demo scenario

1. The presenter opens the dashboard on the projector and shows a QR code.
2. The audience scans it, and dozens of browser workers join. A CLI worker also runs on a laptop.
3. The presenter starts a fractal rendering job. The image fills in tile by tile, coloured by who computed each tile.
4. The presenter closes one worker in the middle of its task. Its task returns to the pool and someone else finishes it.
5. The presenter starts a proof-of-work job. The first contributor to find the answer appears on the leaderboard, and all other workers stop immediately.

## 10. Architecture (C4)

The architecture follows the [C4 model](https://c4model.com/). The diagram sources are written in [C4-PlantUML](https://github.com/plantuml-stdlib/C4-PlantUML) and kept next to the images in [`docs/diagrams`](docs/diagrams).

### System Context diagram

![System Context diagram](docs/diagrams/c4-system-context.png)

Source: [`c4-system-context.puml`](docs/diagrams/c4-system-context.puml)

### Container diagram

![Container diagram](docs/diagrams/c4-container.png)

Source: [`c4-container.puml`](docs/diagrams/c4-container.puml)

| Container | Technology | Responsibility |
|---|---|---|
| Web Dashboard | JavaScript SPA on Amazon S3 + CloudFront | Job submission, live progress, results, leaderboard, moderation |
| Browser Worker | JavaScript + Web Workers on Amazon S3 + CloudFront | Computes tasks in a contributor's browser |
| CLI Worker | Node.js | Computes tasks on a contributor's computer |
| API & Scheduler | Node.js on Amazon EC2 | REST API; splitting jobs, the shared task pool, leases, verification, aggregation |
| Message Broker | AWS IoT Core (MQTT) | Task requests and assignments, results, presence, live events |
| Connection Authorizer | AWS Lambda | Authenticates broker connections and limits each client to its own topics |
| Database | Amazon DynamoDB | Jobs, tasks, workers, statistics |
| Object Storage | Amazon S3 | Job results and artifacts |

Technology choices reflect the current plan and may be refined during implementation.
