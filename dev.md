# 운영환경

<br/>

### 🚀 운영 환경 아키텍처

<div align="center">

```mermaid
graph TB
    subgraph "👨‍💻 Developer"
        DEV[Code Push to main branch]
    end

    subgraph "🔄 GitHub Actions CI/CD"
        BUILD[Gradle Build]
        DOCKER[Docker Image Build]
        PUSH[Push to Artifact Registry]
        DEPLOY[Deploy to GCP VM]
    end

    subgraph "☁️ Google Cloud Platform"
        subgraph "🌐 Frontend Server (GCP VM)"
            NGINX[Nginx + SSL<br/>study.genieus.shop]
            REACT[React Static Files]
            CERT[Let's Encrypt SSL]
        end

        subgraph "🖥️ Application Server (GCP VM)"
            SPRING[Spring Boot App<br/>:8000]
            FILEBEAT[Filebeat Sidecar<br/>로그 수집]

            subgraph "🗄️ Database Layer"
                MYSQL[(MySQL 8.0<br/>:3306)]
                REDIS[(Redis<br/>:6379)]
            end
        end

        subgraph "📊 Monitoring Server (GCP VM)"
            ELASTIC[Elasticsearch<br/>:9200]
            FLUENTD[Fluentd<br/>:5044]
            KIBANA[Kibana<br/>:5601]
        end

        AR[Artifact Registry<br/>Docker Images]
        DNS[Cloud DNS<br/>Domain Management]
    end

    subgraph "🔔 External Services"
        DISCORD[Discord Webhook<br/>실시간 알림]
    end

    %% Flow connections
    DEV --> BUILD
    BUILD --> DOCKER
    DOCKER --> PUSH
    PUSH --> AR
    AR --> DEPLOY
    DEPLOY --> SPRING

    %% Network connections
    NGINX -.->|Proxy /api/*| SPRING
    SPRING --> MYSQL
    SPRING --> REDIS
    SPRING --> DISCORD

    %% Logging flow
    SPRING -.->|stdout/stderr| FILEBEAT
    FILEBEAT -.->|Log Data| FLUENTD
    FLUENTD --> ELASTIC
    ELASTIC --> KIBANA

    %% DNS and SSL
    DNS -.-> NGINX
    CERT -.-> NGINX

    %% Styling
    style DEV fill:#e1f5fe
    style NGINX fill:#f3e5f5
    style SPRING fill:#e8f5e8
    style MYSQL fill:#fff3e0
    style REDIS fill:#ffebee
    style ELASTIC fill:#f1f8e9
    style KIBANA fill:#fce4ec
    style DISCORD fill:#e8eaf6

```

</div>

---

### 🏗️ 상세 네트워크 구성

<div align="center">

```mermaid
graph TB
    subgraph "🌍 Internet"
        USER[사용자]
        WEBHOOK[Discord Webhook]
    end

    subgraph "☁️ GCP Infrastructure"
        subgraph "🌐 Web Tier"
            NGINX_CONTAINER[Nginx Container<br/>study.genieus.shop:443<br/>Port 80, 443]
        end

        subgraph "🖥️ Application Tier"
            APP_CONTAINER[Spring Boot Container<br/>genieus-study-app:8000]
            FILEBEAT_CONTAINER[Filebeat Container<br/>Log Collection]
        end

        subgraph "🗄️ Data Tier"
            MYSQL_CONTAINER[MySQL Container<br/>genieus_mysql:3306]
            REDIS_CONTAINER[Redis Container<br/>genieus_redis:6379]
        end

        subgraph "📊 Monitoring Tier"
            ES_CONTAINER[Elasticsearch<br/>:9200]
            FD_CONTAINER[Fluentd<br/>:5044]
            KB_CONTAINER[Kibana<br/>:5601]
        end

        subgraph "📦 Container Registry"
            REGISTRY[Artifact Registry<br/>Docker Images]
        end

        subgraph "🌐 Network Layer"
            DOCKER_NETWORK[Docker Network<br/>genieus-network]
        end
    end

    %% User traffic flow
    USER -->|HTTPS| NGINX_CONTAINER
    NGINX_CONTAINER -->|/api/*| APP_CONTAINER

    %% Application connections
    APP_CONTAINER --> MYSQL_CONTAINER
    APP_CONTAINER --> REDIS_CONTAINER
    APP_CONTAINER -->|Webhook| WEBHOOK

    %% Logging flow
    APP_CONTAINER -.->|Docker Logs| FILEBEAT_CONTAINER
    FILEBEAT_CONTAINER -.->|Log Stream| FD_CONTAINER
    FD_CONTAINER --> ES_CONTAINER
    ES_CONTAINER --> KB_CONTAINER

    %% Deployment flow
    REGISTRY -.->|Image Pull| APP_CONTAINER

    %% Network connections
    NGINX_CONTAINER -.- DOCKER_NETWORK
    APP_CONTAINER -.- DOCKER_NETWORK
    MYSQL_CONTAINER -.- DOCKER_NETWORK
    REDIS_CONTAINER -.- DOCKER_NETWORK

    %% Styling
    style USER fill:#e3f2fd
    style NGINX_CONTAINER fill:#f3e5f5
    style APP_CONTAINER fill:#e8f5e8
    style MYSQL_CONTAINER fill:#fff3e0
    style REDIS_CONTAINER fill:#ffebee
    style ES_CONTAINER fill:#f1f8e9
    style DOCKER_NETWORK fill:#fafafa

```

</div>