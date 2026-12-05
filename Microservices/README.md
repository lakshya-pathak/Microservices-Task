# Microservices Docker & Docker Compose Setup

A containerized Node.js/Express microservices application orchestrated with Docker Compose, featuring an API Gateway routing requests to User, Product, and Order services over a shared internal bridge network.

## Project Structure

```text
Microservices/
├── docker-compose.yml
├── README.md
├── gateway-service/
│   ├── Dockerfile
│   ├── app.js
│   └── package.json
├── order-service/
│   ├── Dockerfile
│   ├── app.js
│   └── package.json
├── product-service/
│   ├── Dockerfile
│   ├── app.js
│   └── package.json
└── user-service/
    ├── Dockerfile
    ├── app.js
    └── package.json
```

## Architecture & Ports

| Service | Internal Hostname | Host Port | Description |
| :--- | :--- | :--- | :--- |
| **gateway-service** | `http://gateway-service:3003` | `3003` | Unified API entry point routing `/api/*` requests |
| **user-service** | `http://user-service:3000` | `3000` | Manages user records (`/users`) |
| **product-service** | `http://product-service:3001` | `3001` | Manages product catalog (`/products`) |
| **order-service** | `http://order-service:3002` | `3002` | Handles orders (`/orders`) |

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running
- [Docker Compose](https://docs.docker.com/compose/) (v2+) installed

---

## Step 1: Create Dockerfiles for Each Service

Each microservice runs a lightweight Node.js/Express server (`node app.js`) on its own dedicated port. Create a file named `Dockerfile` inside each of the four service directories (`user-service/`, `product-service/`, `order-service/`, and `gateway-service/`).

### `user-service/Dockerfile` (Port 3000)
```dockerfile
FROM node:18-alpine
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install --omit=dev
COPY . .
EXPOSE 3000
CMD ["node", "app.js"]
```

### `product-service/Dockerfile` (Port 3001)
```dockerfile
FROM node:18-alpine
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install --omit=dev
COPY . .
EXPOSE 3001
CMD ["node", "app.js"]
```

### `order-service/Dockerfile` (Port 3002)
```dockerfile
FROM node:18-alpine
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install --omit=dev
COPY . .
EXPOSE 3002
CMD ["node", "app.js"]
```

### `gateway-service/Dockerfile` (Port 3003)
```dockerfile
FROM node:18-alpine
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install --omit=dev
COPY . .
EXPOSE 3003
CMD ["node", "app.js"]
```

---

## Step 2: Create `docker-compose.yml`

Create a `docker-compose.yml` file inside the `Microservices/` directory to build all four images and connect the containers on a shared bridge network (`microservices-net`) so `gateway-service` can resolve `user-service`, `product-service`, and `order-service` by service name:

```yaml
services:
  user-service:
    build: ./user-service
    container_name: user-service
    ports:
      - "3000:3000"
    networks:
      - microservices-net

  product-service:
    build: ./product-service
    container_name: product-service
    ports:
      - "3001:3001"
    networks:
      - microservices-net

  order-service:
    build: ./order-service
    container_name: order-service
    ports:
      - "3002:3002"
    networks:
      - microservices-net

  gateway-service:
    build: ./gateway-service
    container_name: gateway-service
    ports:
      - "3003:3003"
    depends_on:
      - user-service
      - product-service
      - order-service
    networks:
      - microservices-net

networks:
  microservices-net:
    driver: bridge
```

---

## Step 3: Build, Run & Manage with Docker Compose

Navigate into the `Microservices/` directory where `docker-compose.yml` is located:

```bash
cd Microservices
```

1. **Build all images and start containers in detached mode:**
   ```bash
   docker compose up --build -d
   ```
   ![Build all images and start containers start](./outputs/image.png)
   ![Build all images and start containers complete](./outputs/image-1.png)

2. **Verify all containers are running:**
   ```bash
   docker compose ps
   ```
    ![containers running status](./outputs/image-2.png)

3. **View container logs (all services or a specific service):**
   ```bash
   docker compose logs -f
   docker compose logs -f gateway-service
   ```
    ![container log all services](./outputs/image-3.png)
    ![container log gateway-service](./outputs/image-4.png)
4. **Rebuild a single service after editing `app.js`:**
   ```bash
   docker compose up -d --build user-service
   ```

5. **Stop and remove all containers and the network:**
   ```bash
   docker compose down
   ```
    ![compose down status](./outputs/image-5.png)
---

## Step 4: Test the Endpoints

### Direct Health Checks on web
```bash
http://localhost:3000/health   # User Service
http://localhost:3001/health   # Product Service
http://localhost:3002/health   # Order Service
http://localhost:3003/health   # Gateway Service
```
![User service helathcheck](./outputs/user_service_helathcheck.png)

![Product service helathcheck](./outputs/product_service_helathcheck.png)

![Order service helathcheck](./outputs/order_service_helathcheck.png)

![Gateway service helathcheck](./outputs/gateway_service_helathcheck.png)


Use `curl` to fetch status locally
example
```bash
curl http://localhost:3000/health
```


### API Gateway Routes (`http://localhost:3003`)
```bash
# Fetch all users
http://localhost:3003/api/users

# Fetch all products
http://localhost:3003/api/products

# Fetch all orders
http://localhost:3003/api/orders
```
![users api output](./outputs/users_api_output.png)

![products api output](./outputs/products_api_output.png)

![orders api output](./outputs/orders_api_output.png)


Use `curl` to fetch status locally
example
```bash
curl http://localhost:3003/api/users
```

# Create a new order
curl -X POST http://localhost:3003/api/orders \
  -H "Content-Type: application/json" \
  -d '{"userId": 1, "productId": 2, "quantity": 1}'
```