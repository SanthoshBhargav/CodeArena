# ⚔️ CodeArena

> **A full-stack competitive programming and coding practice platform** built to help developers practice DSA, participate in contests, collaborate with others, and learn through AI-powered assistance.

CodeArena combines an interactive coding workspace, a multi-language code execution system, a large problem collection, contests, discussions, and real-time collaborative coding into a single platform.

---

## ✨ Features

### 💻 Coding Practice

- Browse and solve **3,000+ programming problems**.
- Filter problems dynamically based on difficulty, topics, and other criteria.
- Write and execute code in multiple programming languages.
- Track submissions and revisit previous solutions.
- Share solutions and bookmark problems for later practice.

### ⚖️ Code Execution Judge

- Multi-language code execution support.
- Isolated execution environments using Docker.
- Asynchronous submission processing.
- Queue-based job handling using Redis and BullMQ.
- Resource restrictions to prevent uncontrolled execution.
- Execution status and result retrieval using submission IDs.

### 🏆 Contests

- Unified contest calendar.
- Contest discovery and participation.
- Contest-related coding workflows and rankings.

### 💬 Community & Discussions

- Discussions around programming problems.
- Solution sharing.
- Bookmarking useful problems and solutions.

### 🤖 AI-Powered Learning

- AI chatbot for programming-related queries.
- AI-powered doubt resolution to assist users while learning.

### 👥 Real-Time Collaboration

- Collaborative coding rooms.
- Isolated multi-user rooms.
- Real-time communication and live chat using WebSockets.

### 🔐 Authentication & Security

- JWT-based authentication.
- Password hashing using bcrypt.
- Protected routes and authenticated platform features.

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Real-time communication | Socket.IO |
| Authentication | JWT, bcrypt |
| Job Queue | BullMQ |
| Queue Storage | Redis |
| Code Execution | Docker, Dockerode |
| Version Control | Git, GitHub |

---

## 🏗️ Architecture

CodeArena follows a full-stack architecture where the frontend communicates with the backend through APIs, while real-time features use WebSocket communication.

```text
                     ┌────────────────────┐
                     │      Client        │
                     │    React App       │
                     └─────────┬──────────┘
                               │
                    HTTP / REST APIs
                               │
                     ┌─────────▼──────────┐
                     │    Express API     │
                     │   Authentication   │
                     │   Business Logic   │
                     └───────┬─────┬──────┘
                             │     │
                    ┌────────▼─┐  ┌▼─────────────┐
                    │ MongoDB  │  │ Socket.IO    │
                    │ Database │  │ Real-time    │
                    └─────────┘  │ Communication│
                                 └──────────────┘

                       Code Execution Flow

                     ┌────────────────────┐
                     │ Submission Request │
                     └─────────┬──────────┘
                               │
                     ┌─────────▼──────────┐
                     │   Judge API        │
                     └─────────┬──────────┘
                               │
                     ┌─────────▼──────────┐
                     │ Redis + BullMQ     │
                     │   Job Queue        │
                     └─────────┬──────────┘
                               │
                     ┌─────────▼──────────┐
                     │ Execution Worker   │
                     └─────────┬──────────┘
                               │
                     ┌─────────▼──────────┐
                     │ Docker Container  │
                     │ Isolated Execution│
                     └─────────┬──────────┘
                               │
                     ┌─────────▼──────────┐
                     │ Redis Result Store│
                     └───────────────────┘
```

---

## ⚖️ The Code Execution Judge

Executing user-submitted code directly on the backend server is dangerous. A submission may contain an infinite loop, consume excessive memory, create too many processes, or attempt unauthorized operations.

To address this, CodeArena uses a separate asynchronous execution pipeline.

### Execution Workflow

1. The client submits source code and execution details.
2. The Judge API validates the submission.
3. A unique submission ID is generated.
4. The initial submission status is stored.
5. The execution job is added to a Redis-backed BullMQ queue.
6. A worker picks up the queued job.
7. The worker creates a Docker container for execution.
8. The code is compiled or executed inside the container.
9. Execution output and status are captured.
10. The result is stored in Redis.
11. The client retrieves the result using the submission ID.

### Judge Architecture

```text
Client
  │
  │ POST /submissions
  ▼
Judge API
  │
  ├── Generate Submission ID
  ├── Store Initial Status
  │
  ▼
Redis + BullMQ
  │
  ▼
Execution Worker
  │
  ▼
Docker Container
  │
  ├── Compile
  ├── Execute
  ├── Capture Output
  └── Enforce Restrictions
  │
  ▼
Redis Result Store
  │
  ▼
Client Polls Submission Status
```

### Why asynchronous execution?

Code execution can take significantly longer than a normal API request.

Instead of keeping the API request open until the program finishes:

- The API immediately accepts the submission.
- A submission ID is returned.
- Execution happens in a background worker.
- The client can retrieve the result later.

This keeps the API responsive and separates request handling from resource-intensive execution.

### API Workflow

#### Submit Code

```http
POST /submissions
```

The submission endpoint accepts the code and execution details, queues the job, and returns a submission ID.

Example response:

```json
{
  "submissionId": "uuid",
  "status": "queued"
}
```

#### Retrieve Submission Result

```http
GET /submissions/:id
```

The client retrieves the current execution status or the completed result using the submission ID.

---

## 🐳 Docker Sandbox

Each code execution runs inside a Docker container instead of directly on the host server.

The execution environment is configured with restrictions to reduce the risks associated with running untrusted code.

| Restriction | Configuration |
|---|---|
| Network | Disabled |
| Memory | 128 MB |
| CPU | 0.5 CPU |
| Process limit | 64 processes |
| Execution timeout | 10 seconds |
| Root filesystem | Read-only |
| Temporary storage | `/tmp`, limited to 64 MB |
| Execution user | Non-root `judge` user |
| Output limit | 64 KB |
| Container cleanup | Automatic removal |

### Security Benefits

- **Network isolation:** prevents arbitrary network access from submitted programs.
- **Memory limits:** restrict excessive memory consumption.
- **CPU limits:** prevent a single execution from monopolizing CPU resources.
- **Execution timeout:** terminates programs that fail to complete within the allowed time.
- **Process limits:** restrict excessive process creation.
- **Read-only filesystem:** reduces filesystem modification capabilities.
- **Non-root execution:** follows the principle of least privilege.
- **Output limits:** prevents excessive output generation.
- **Automatic cleanup:** removes temporary execution containers.

> Docker provides useful isolation, but it should not be considered a complete security boundary for highly hostile workloads. Production-grade execution systems may require additional sandboxing technologies and host-level security controls.

---

## 📂 Project Components

CodeArena is composed of independently managed application components.

| Component | Responsibility |
|---|---|
| Frontend | User interface, problem-solving workspace, contests, discussions and collaboration |
| Backend API | Authentication, platform business logic and API handling |
| Database | Persistent platform data |
| Socket.IO | Real-time communication and collaboration |
| Judge API | Accepts and manages code-execution submissions |
| Redis | Queue infrastructure and temporary execution state |
| BullMQ | Background execution job processing |
| Worker | Processes execution jobs |
| Docker | Isolated code execution environments |

---

## 🚀 Getting Started

### Prerequisites

Make sure the following tools are installed:

- [Node.js](https://nodejs.org/)
- npm
- [Git](https://git-scm.com/)
- [Docker](https://www.docker.com/)
- Docker Compose
- MongoDB
- Redis

Docker must be running if you want to use the Docker-based Judge.

---

### 1. Clone the Repository

```bash
git clone <REPOSITORY_URL>
cd CodeArena
```

---

### 2. Configure Environment Variables

Create the required `.env` files for the backend, frontend, and Judge components according to their respective configurations.

Typical configuration categories include:

#### Backend

```env
PORT=<backend-port>
MONGODB_URI=<mongodb-connection-string>
JWT_SECRET=<your-secret>
```

#### Frontend

```env
VITE_API_URL=<backend-api-url>
```

#### Judge

```env
REDIS_URL=<redis-connection-url>
```

> The exact environment variable names may differ based on the current implementation. Check the configuration files and `.env.example` files in the respective components before running the application.

**Never commit real credentials, API keys, database passwords, or secrets to GitHub.**

---

### 3. Start Required Services

Start MongoDB and Redis.

If Docker Compose configuration is available for these services:

```bash
docker compose up -d
```

Verify that the required services are running before starting the application components.

---

### 4. Start the Backend

Navigate to the backend directory:

```bash
cd backend
npm install
```

Start the backend using the development script configured in `package.json`:

```bash
npm run dev
```

If the project uses a different startup script, use the corresponding script listed in `package.json`.

---

### 5. Start the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend development server will provide a local URL, usually displayed in the terminal.

---

### 6. Start the Judge

The Judge requires:

- Redis
- Docker
- The execution images used by the supported languages
- The Judge API
- The background worker

Navigate to the Judge directory:

```bash
cd judge
npm install
```

Start the Judge API and worker using the scripts configured in the Judge's `package.json`.

Depending on the implementation, the API and worker may need to run in separate terminals.

> Verify the actual startup scripts in `judge/package.json` before running the Judge. The API and worker are separate responsibilities and should be running for asynchronous execution to work correctly.

---

## 🔄 How the Judge Queue Works

BullMQ uses Redis to manage execution jobs.

```text
Submission 1 ──┐
Submission 2 ──┼──► Redis Queue ───► Worker
Submission 3 ──┘                         │
                                         ▼
                                  Docker Execution
                                         │
                                         ▼
                                   Result Stored
```

### Benefits

- API requests don't block while code executes.
- Execution jobs are processed asynchronously.
- Multiple workers can process jobs.
- Execution concurrency can be controlled.
- Queueing helps manage execution load.
- The API and execution worker are decoupled.

---

## 🧪 Supported Execution Languages

The Judge is designed to support multiple programming languages through language-specific execution environments.

The current execution images include:

- C++
- Python
- Java
- JavaScript

The exact language versions and compiler/runtime configurations depend on the corresponding Docker execution images.

---

## 🔮 Future Improvements

CodeArena can be extended in several directions:

### Judge Improvements

- Implement comprehensive verdict handling:
  - Accepted
  - Wrong Answer
  - Compilation Error
  - Runtime Error
  - Time Limit Exceeded
  - Memory Limit Exceeded
- Add hidden test-case evaluation.
- Implement test-case-based judging and scoring.
- Add stronger sandbox isolation using technologies such as gVisor or other sandboxed runtimes.
- Improve execution monitoring and resource measurement.
- Add execution-result caching where appropriate.

### Scalability

- Deploy backend and execution workers independently.
- Scale workers horizontally based on queue size.
- Introduce worker autoscaling.
- Move application services into Kubernetes.
- Add centralized monitoring and logging.

### Platform Features

- Improve contest analytics.
- Add richer user progress tracking.
- Add streaks, badges and achievements.
- Expand problem recommendations.
- Improve discussion moderation.
- Add more collaborative coding features.
- Add richer solution/editorial support.

### DevOps

- Introduce a complete CI/CD pipeline.
- Automate testing and linting.
- Build Docker images automatically.
- Push versioned images to a container registry.
- Automate deployment.
- Add deployment health checks.
- Introduce rollback support.

---

## 🔐 Security Considerations

CodeArena executes user-submitted code, which must always be treated as untrusted input.

The execution environment should:

- Never execute user code directly on the application host.
- Restrict CPU and memory.
- Enforce execution timeouts.
- Disable unnecessary networking.
- Restrict process creation.
- Limit writable storage.
- Run as a non-root user.
- Restrict output size.
- Automatically clean up execution environments.
- Avoid exposing sensitive environment variables or credentials to execution containers.

---

## 📈 Engineering Highlights

- Full-stack MERN architecture.
- Multi-language code execution system.
- Asynchronous job processing with Redis and BullMQ.
- Docker-based isolated execution.
- Resource-restricted execution environments.
- JWT-based authentication.
- Password hashing using bcrypt.
- Real-time communication using Socket.IO.
- Collaborative coding rooms and live chat.
- Dynamic problem filtering across a large problem collection.
- AI-powered learning assistance.

---

## 🤝 Contributing

Contributions, feature suggestions, bug reports, and improvements are welcome.

A typical contribution workflow:

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test your changes.
5. Commit your work.
6. Open a pull request.

---

## 📌 Project Status

CodeArena is an evolving coding and learning platform. The platform combines competitive programming features, code execution, collaboration, contests, and AI-assisted learning.

Future development focuses on improving the Judge, strengthening execution security, enhancing scalability, and introducing more advanced DevOps workflows.

---

## 👨‍💻 Authors

Developed as a collaborative full-stack project.

---

**CodeArena — Practice. Compete. Collaborate. Learn.**