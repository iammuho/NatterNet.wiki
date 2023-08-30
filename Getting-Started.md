# NatterNet: Getting Started

Welcome to the NatterNet project! This guide will walk you through the steps required to get the project up and running on your local machine.

## Table of Contents

1. [Prerequisites](#local-development)
2. [Installation](#installation)
3. [Setting Up RSA Keys for JWT](#setting-up-rsa-keys-for-jwt)
4. [Starting the Project](#starting-the-project)

---

### Prerequisites

- [Docker](https://www.docker.com/products/docker-desktop)
- [Docker Compose](https://docs.docker.com/compose/install/)
- [Go](https://golang.org/dl/)

---

### Installation

Before you start, make sure you have Docker and Docker Compose installed on your machine. If not, you can download them from [Docker's official site](https://www.docker.com/products/docker-desktop).

1. **Clone the Repository**

    ```bash
    git clone https://github.com/iammuho/NatterNet.git
    ```

2. **Navigate to the Project Folder**

    ```bash
    cd NatterNet
    ```

---

### Setting Up RSA Keys for JWT

To secure the API with JWT (JSON Web Tokens), you'll need to generate a pair of RSA keys. Below is the related code snippet:

1. **Generate RSA Private Key**

    ```bash
    openssl genpkey -algorithm RSA -out private.pem
    ```

2. **Generate RSA Public Key**

    ```bash
    openssl rsa -pubout -in private.pem -out public.pem
    ```

3. **Environment Variables**

    Place these files in `/etc/ssl/certs` or update the environment variables `JWT_PUBLIC_KEY_PATH` and `JWT_PRIVATE_KEY_PATH` to point to the appropriate file paths.

    ```env
    JWT_PUBLIC_KEY_PATH=/path/to/public.pem
    JWT_PRIVATE_KEY_PATH=/path/to/private.pem
    ```

---

### Starting the Project

1. **Run Docker Containers**

    This command will start the services defined in `docker-compose.yml` under the project name `natternet`.
    ```sh
    docker-compose -p natternet up -d
    ```

2. **Start the NatterNet Application**
    ```sh
    cd cmd/app/ && go run .
    ```

    At this point, your NatterNet application should be running, and you can access it in your browser at the specified address (e.g., http://localhost:8080).

3. **Access MongoDB via Mongo-Express**

   You can access the Mongo-Express web interface at `http://localhost:8081`.

4. **Stop the Docker Services**

   When you are done with development, you can stop the Docker services with the following command:
   ```sh
   docker-compose -p natternet down
   ```

---

Feel free to contribute and let us know if you have any questions or issues.
