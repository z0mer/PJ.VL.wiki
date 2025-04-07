# 🧾 Cadastro de Cliente

```mermaid
flowchart TD
    A[Início] --> B[Cliente solicita cadastro]
    B --> C[Exibe formulário de cadastro]
    C --> D[Cliente preenche dados e envia]
    D --> E[Valida dados]
    E -->|Válido| F[Confirma cadastro]
    E -->|Inválido| G[Exibe erros e solicita correção]
    G --> D
    F --> H[Fim]
```

---

# 🌐 Locação via Portal

```mermaid
flowchart TD
    A[Início] --> B[Cliente acessa portal]
    B --> C[Login e validação]
    C --> D[Seleciona categoria e datas]
    D --> E[Verifica disponibilidade]
    E -->|Disponível| F[Calcula valor e condições]
    F --> G[Cliente realiza pagamento]
    G --> H[Pagamento confirmado]
    H --> I[Reserva registrada e pátio notificado]
    I --> J[Fim]
    E -->|Indisponível| K[Oferta de upgrade ou reagendamento]
    K --> D
```

---

# 💳 Pagamento da Locação

```mermaid
flowchart TD
    A[Início] --> B[Cliente escolhe método de pagamento]
    B --> C[Envia dados ao sistema de pagamento]
    C --> D[Processa transação]
    D -->|Aprovado| E[Confirma pagamento e reserva]
    D -->|Recusado| F[Informa erro ao cliente]
    F --> B
    E --> G[Fim]
```

---

# 🚗 Liberação de Veículo

```mermaid
flowchart TD
    A[Início] --> B[Recebe liberação da locação]
    B --> C[Solicita documentos do cliente]
    C --> D[Verifica documentos]
    D -->|Válidos| E[Libera veículo]
    D -->|Inválidos| F[Solicita nova documentação]
    F --> C
    E --> G[Fim]
```

---

# 🚨 Análise de Multas

```mermaid
flowchart TD
    A[Início] --> B[Sistema consulta DETRAN]
    B --> C[Recebe lista de multas]
    C --> D[Verifica veículo e período da locação]
    D -->|Multa compatível| E[Associa à locação e notifica cliente]
    D -->|Multa inconsistente| F[Marca como pendente de análise]
    E --> G[Fim]
    F --> H[Análise manual]
    H -->|Válida| E
    H -->|Rejeitada| I[Descarta multa]
    I --> G
```