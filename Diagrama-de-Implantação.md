```mermaid
graph TD
    %% Nó Cliente
    subgraph Cliente
        Browser[Browser Web]
    end

    %% Front-end e Load Balancer
    subgraph Edge
        Nginx[NGINX / Load Balancer]
    end

    %% Servidor de Aplicação
    subgraph AppServer["Cluster de Aplicações"]
        App1[App Container #1]
        App2[App Container #2]
    end

    %% Infraestrutura de Suporte
    subgraph Infra
        DB[(PostgreSQL)]
        Kafka["Kafka Cluster"]
        OCR["OCR Service (Container)"]
        Storage[(Object Storage)]
        PaymentGateway["Gateway de Pagamento Externo"]
        DETRAN["Serviço Externo DETRAN"]
    end

    Browser -->|HTTPS| Nginx
    Nginx   -->|HTTP| App1
    Nginx   -->|HTTP| App2

    App1    -->|JDBC| DB
    App2    -->|JDBC| DB

    App1    --> Kafka
    App2    --> Kafka

    App1    --> OCR
    App2    --> OCR

    App1    --> Storage
    App2    --> Storage

    App1    --> PaymentGateway
    App2    --> PaymentGateway

    App1    --> DETRAN
    App2    --> DETRAN

```

- Cliente: navegador acessa via HTTPS.

- Edge: NGINX como load-balancer/reverse-proxy.

- AppServer: múltiplos containers de aplicação escaláveis.

- Infra: PostgreSQL para dados, Kafka para mensageria, serviço OCR, armazenamento de documentos, além de integrações externas com gateway de pagamento e DETRAN.