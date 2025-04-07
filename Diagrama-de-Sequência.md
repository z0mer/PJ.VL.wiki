### 🧾 UC01 – Cadastro do Cliente

```mermaid
sequenceDiagram
    participant Cliente
    participant Sistema

    Cliente->>Sistema: Solicita cadastro
    Sistema-->>Cliente: Exibe formulário
    Cliente->>Sistema: Envia dados e documentos
    alt Dados válidos
        Sistema-->>Cliente: Cadastro confirmado
    else Dados inválidos
        Sistema-->>Cliente: Erro no cadastro (ex: CNH inválida)
        Cliente->>Sistema: Corrige e reenviados dados (ou desiste)
    end
```

---

### 🚗 UC02 – Locação via Portal

```mermaid
sequenceDiagram
    participant Cliente
    participant Portal
    participant Sistema
    participant Pagamento
    participant Patio

    Cliente->>Portal: Acessa e realiza login
    Portal->>Sistema: Valida cliente
    Cliente->>Portal: Escolhe categoria e datas
    Portal->>Sistema: Verifica disponibilidade
    Sistema-->>Portal: Confirma veículo disponível
    Cliente->>Pagamento: Efetua pagamento (PIX/cartão)
    Pagamento-->>Sistema: Confirma pagamento
    Sistema->>Patio: Agendamento da retirada (4h antes)
    Cliente-->>Portal: Visualiza confirmação
```

---

### 💳 UC03 – Pagamento da Locação

```mermaid
sequenceDiagram
    participant Cliente
    participant Pagamento
    participant Sistema

    Cliente->>Pagamento: Escolhe método de pagamento
    Pagamento->>Sistema: Processa transação
    alt Pagamento aprovado
        Sistema-->>Cliente: Pagamento confirmado
    else Pagamento recusado
        Sistema-->>Cliente: Transação recusada
        Cliente->>Pagamento: Escolhe novo método ou cancela
    end
```

--- 

### 🧍‍♂️ UC04 – Atendimento na Loja

```mermaid
sequenceDiagram
    participant Cliente
    participant Atendente
    participant Sistema
    participant Patio

    Cliente->>Atendente: Solicita locação
    Atendente->>Sistema: Verifica cadastro e pendências
    alt Cliente com pendência
        Sistema-->>Atendente: Informa pendências
        Atendente-->>Cliente: Recusa locação
    else Sem pendência
        Atendente->>Cliente: Solicita documentos
        Cliente-->>Atendente: Apresenta documentos
        Atendente->>Sistema: Confirma locação
        Sistema->>Patio: Solicita liberação
        Patio-->>Atendente: Veículo pronto
        Atendente-->>Cliente: Finaliza atendimento
    end
```

---

### 🌐 UC05 – Locação Chega pelo Portal

```mermaid 
sequenceDiagram
    participant Sistema
    participant Atendente
    participant Patio

    Sistema->>Atendente: Envia locações pendentes
    Atendente->>Sistema: Valida dados da locação
    alt Dados inválidos
        Atendente-->>Sistema: Informa erro
        Sistema-->>Atendente: Solicita correção pelo cliente
    else Dados válidos
        Atendente->>Sistema: Confirma locação
        Sistema->>Patio: Informa para separação do veículo
    end
```

---

### 🏷️ UC06 – Liberação no Pátio

```mermaid
sequenceDiagram
    participant Atendente
    participant Sistema
    participant Patio

    Atendente->>Sistema: Solicita lista de locações
    Sistema-->>Atendente: Retorna locações por prioridade
    Atendente->>Sistema: Confirma locação
    Sistema->>Patio: Envia dados da locação
    Patio-->>Sistema: Confirma preparação do veículo
```

---

### 📄 UC07 – OCR e Documentos

```mermaid
sequenceDiagram
    participant Cliente
    participant Atendente
    participant Sistema
    participant OCR

    Cliente->>Atendente: Entrega documentos digitalizados
    Atendente->>Sistema: Envia documentos
    Sistema->>OCR: Processa reconhecimento
    alt OCR lê com sucesso
        OCR-->>Sistema: Dados extraídos com sucesso
        Sistema-->>Atendente: Liberação possível
    else OCR falha na leitura
        OCR-->>Sistema: Erro de leitura
        Sistema-->>Atendente: Falha na leitura OCR
        Atendente->>Cliente: Solicita correção ou reenviar documentos
        Atendente->>Sistema: Valida manualmente e atualiza status
    end
```

---

### 🚨 UC08 – Recebimento de Multas

```mermaid
sequenceDiagram
    participant Sistema
    participant DETRAN
    participant Cliente

    DETRAN->>Sistema: Envia multas registradas
    Sistema->>Sistema: Identifica locação associada
    alt Localizada com sucesso
        Sistema->>Cliente: Notifica e cobra multa
    else Erro na identificação
        Sistema-->>Cliente: Multa pendente de análise
        Sistema->>Suporte: Envia para verificação manual
    end
```