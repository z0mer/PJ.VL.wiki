# 📦 Locação

```mermaid
stateDiagram-v2
    [*] --> Solicitada

    Solicitada --> EmValidacao : Cadastro OK e Sem Pendências
    Solicitada --> Recusada : Cadastro inexistente ou pendente

    EmValidacao --> AguardandoPagamento : Cliente Apto
    EmValidacao --> Recusada : Pendências encontradas

    AguardandoPagamento --> Confirmada : Pagamento Aprovado
    AguardandoPagamento --> Cancelada : Pagamento Recusado

    Confirmada --> EmPreparacao : Informações enviadas ao pátio
    EmPreparacao --> ProntaParaRetirada : Veículo separado e documentos OK
    EmPreparacao --> Cancelada : Veículo indisponível

    ProntaParaRetirada --> EmAndamento : Cliente retirou veículo
    EmAndamento --> Finalizada : Veículo devolvido

    Recusada --> [*]
    Cancelada --> [*]
    Finalizada --> [*]
```

---

# 🚗 Veículo

```mermaid
stateDiagram-v2
    [*] --> Disponivel

    Disponivel --> Reservado : Locação confirmada
    Reservado --> EmUso : Cliente retirou o veículo
    EmUso --> EmManutencao : Devolução com avaria
    EmUso --> Disponivel : Devolução normal

    EmManutencao --> Disponivel : Conclusão da manutenção
```

---

# 📄 Documento (OCR)

```mermaid
stateDiagram-v2
    [*] --> Recebido

    Recebido --> EmAnaliseOCR : Documento digitalizado
    EmAnaliseOCR --> Validado : OCR bem-sucedido
    EmAnaliseOCR --> EmRevisaoManual : OCR falhou

    EmRevisaoManual --> Validado : Aprovado manualmente
    EmRevisaoManual --> Rejeitado : Documento inválido

    Validado --> [*]
    Rejeitado --> [*]
```

---

# 👤 Cliente

```mermaid 
stateDiagram-v2
    [*] --> Novo

    Novo --> Cadastrado : Cadastro completo
    Cadastrado --> ComPendencias : Multas ou locações em aberto
    ComPendencias --> Bloqueado : Pendências não resolvidas
    ComPendencias --> Cadastrado : Regularização feita
    Bloqueado --> Cadastrado : Reativado após análise

    Cadastrado --> Fidelizado : Histórico positivo e frequência alta
```

---

# 🚨 Multa

```mermaid
stateDiagram-v2
    [*] --> Recebida

    Recebida --> EmAnalise : Verificando dados
    EmAnalise --> Confirmada : Multa válida
    EmAnalise --> Rejeitada : Dados inconsistentes
    Confirmada --> Cobrada : Cliente notificado
    Cobrada --> Paga : Pagamento efetuado

    Rejeitada --> [*]
    Paga --> [*]
```
