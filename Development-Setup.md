# Local Development Setup

This guide provides detailed instructions for setting up and running the Scheduler System in a local development environment.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

### For Docker-Based Development (Recommended)
-   [Docker](https://www.docker.com/get-started)
-   [Docker Compose](https://docs.docker.com/compose/install/)

### For Native Local Development
-   [Node.js](https://nodejs.org/) (v20 or later)
-   [Yarn](https://yarnpkg.com/)
-   [Java Development Kit (JDK)](https://www.oracle.com/java/technologies/downloads/) (v21 or later)
-   A local installation of **PostgreSQL**
-   A local installation of **MongoDB**
-   A local installation of **Redis**

---

## Running with Docker (Recommended)

The easiest and most reliable way to run the entire system is by using Docker Compose. This method ensures that all services and databases are started with the correct configuration and are able to communicate with each other.

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/m-alhoomaidi/scheduler-system.git
    cd scheduler-system
    ```

2.  **Build and Run:**
    From the root of the project, run the following command:
    ```sh
    docker-compose up --build
    ```
    This will:
    -   Build the Docker images for both `scheduler-api` and `scheduler-engine` and the observability stack.
    -   Start containers for both services.
    -   Start containers for PostgreSQL, MongoDB, and Redis with the necessary configuration.

3.  **Accessing Services:**
    -   **Scheduler API:** `http://localhost:3001`
    -   **Swagger Docs:** `http://localhost:3001/docs` (credentials in `docker-compose.yml`)
    -   **Scheduler Engine (Ping):** `http://localhost:8081/hello`

4.  **Stopping the System:**
    To stop all running containers, press `Ctrl + C` in the terminal where `docker-compose` is running. To remove the containers, you can run:
    ```sh
    docker-compose down
    ```

---

## Running Natively (Without Docker)

Running the services directly on your local machine can be useful for more in-depth debugging. This requires you to set up the databases and environment variables manually.

### 1. Set Up Databases
-   Ensure your local instances of PostgreSQL, MongoDB, and Redis are running.
-   You may need to create the necessary databases and users. Refer to the `docker-compose.yml` file for the database names and credentials used by the applications.

### 2. Configure Environment Variables
You will need to create a `.env` file in the `apps/scheduler-api` directory. The services rely on environment variables to connect to the databases and other services.

**For `scheduler-api` (`apps/scheduler-api/.env`):**
```
MONGO_URI=mongodb://<username>:<password>@localhost:<port>/scheduler?authSource=admin
NODE_ENV=development

SWAGGER_USER=admin
SWAGGER_PASS=admin

REDIS_HOST=<host>
REDIS_PORT=<port>
REDIS_PASSWORD=<password>

JWT_SECRET=<secret>
```

**For `scheduler-engine`:**
The configuration is located in `apps/scheduler-engine/src/main/resources/application.yml`. You may need to update the datasource URL to point to your local PostgreSQL instance.

### 3. Run `scheduler-engine`
Open a terminal in the `apps/scheduler-engine` directory and run:
```sh
./gradlew bootRun
```

### 4. Run `scheduler-api`
Open another terminal in the `apps/scheduler-api` directory and run:
```sh
yarn install
yarn start:dev
```

This approach is more complex and requires careful management of environment variables and database connections to ensure the two services can communicate with each other.

---

## Running Tests

### scheduler-api

```sh
cd apps/scheduler-api
yarn test
```

### scheduler-engine

```sh
cd apps/scheduler-engine
./gradlew clean test
```