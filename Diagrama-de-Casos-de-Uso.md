![Diagrama de Casos de Uso](https://github.com/z0mer/PJ.VL/blob/main/DiagramaDeCasosDeUso.jpg)

## UC01 – Cadastro
**Atores Envolvidos:** Cliente  
**Descrição:**  
- O cliente solicita a criação de seu cadastro para ter acesso aos serviços de locação.  
- São coletados dados pessoais e documentos necessários (CNH, RG, etc.).  
- O sistema valida as informações e confirma o cadastro ou retorna uma mensagem de erro caso algo esteja incorreto.  

**Fluxo Principal:**
1. Cliente solicita cadastro.  
2. Sistema exibe formulário para preenchimento dos dados.  
3. Cliente informa dados pessoais e documentos.  
4. Sistema valida informações e confirma cadastro.  

**Fluxo Alternativo: Cadastro Inválido**

1. Cliente solicita cadastro.
2. Sistema exibe formulário para preenchimento dos dados.
3. Cliente informa dados incompletos ou inconsistentes.
4. [Exceção] Sistema detecta erro nos dados fornecidos (ex: e-mail já cadastrado, CNH inválida, campos obrigatórios em branco etc.).
5. Sistema retorna mensagem de erro ao cliente, solicitando correção dos dados.
6. Cliente revisa os dados e tenta novamente ou desiste do cadastro.

---

## UC02 – Locação Veicular
**Atores Envolvidos:** Cliente, DETRAN

**Descrição:**  
- O cliente realiza a solicitação de locação de um veículo através do portal.   

**Fluxo Principal:**
1. Cliente solicita a locação informando categoria e datas.  
2. Portal armazena o pedido.

**Fluxo Alternativo: Cliente com Pendências**

1. Cliente solicita a locação informando categoria e datas.
2. [Exceção] Sistema do DETRAN identifica que o cliente possui pendências (ex: multas não pagas, locações anteriores em aberto).
3. Sistema notifica o cliente sobre a pendência.
4. A locação não é confirmada até que o cliente resolva a pendência (ex: pagamento de multa, devolução de veículo atrasado etc.).
5. Cliente regulariza a situação e refaz a solicitação de locação, retornando ao fluxo principal.
---

## UC03 – Pagamento
**Atores Envolvidos:** Cliente, Sistema de pagamento  
**Descrição:**  
- O cliente efetua o pagamento referente à locação.  
- O sistema de pagamento pode envolver Cartão de Crédito, PIX ou outro método suportado.  
- O sistema de locadora recebe a confirmação do pagamento para prosseguir com a liberação do veículo.  

**Fluxo Principal:**
1. Cliente escolhe o método de pagamento.  
2. Sistema de pagamento processa a transação.  
3. Sistema de locadora recebe confirmação de pagamento.  

**Fluxo Alternativo: Pagamento Recusado**

1. Cliente escolhe o método de pagamento.
2. Sistema de pagamento processa a transação.
3. [Exceção] A transação é recusada (falta de saldo, cartão inválido, PIX não autorizado etc.).
4. Sistema retorna mensagem de falha ao cliente.
5. Cliente pode escolher outro método de pagamento ou cancelar a locação.
---

## UC04 – Atendimento
**Atores Envolvidos:** Cliente, Atendente  
**Descrição:**  
- O atendente é responsável por interagir diretamente com o cliente durante o processo de locação, tirando dúvidas, verificando documentos e finalizando o contrato.  
- Também é o atendente que verifica possíveis pendências (multas, atrasos, etc.) e define se a locação pode seguir.  

**Fluxo Principal:**
1. Atendente recebe as informações pelo portal e verifica se há pendências.  
2. Atendente registra a solicitação de locação.  
3. Finaliza o atendimento, liberando a locação e subindo no portal.  

**Fluxo Alternativo: Cliente Não Consegue Comprovar Documentos**

1. Atendente recebe o cliente e solicita documentos.
2. [Exceção] Cliente não apresenta documentos válidos (CNH vencida, RG inexistente, ou documentos inconsistentes).
3. Atendente informa ao cliente que a locação não pode prosseguir sem documentação válida.
4. Atendimento é encerrado sem liberação da locação.
---

## UC05 – Locação chega pelo portal
**Atores Envolvidos:** Atendente, Cliente
**Descrição:**    
- O atendente consulta a fila de locações pendentes atribuídas a ele, baseada em critérios de priorização (por exemplo, menor desempenho mensal recebe novas locações primeiro).
- A loja é notificada através do portal para separar o veículo e deixar tudo pronto para a retirada.  


**Fluxo Principal:**
1. Atendente organiza as locações/documentações recebidas através do portal e finaliza o atendimento. 
2. Sistema confirma e armazena a locação.  

**Fluxo Alternativo: Falha no Recebimento de Dados**

1. Locação chega pelo portal, mas os dados estão incompletos ou corrompidos.
2. [Exceção] O atendente não consegue validar a locação por falta de informações (ex: datas inválidas, categoria inexistente, dados do cliente incompletos).
3. Sistema notifica o atendente/portal sobre o problema.
4. Atendente solicita ao cliente (por e-mail, telefone, chat) que reenvie ou corrija os dados.
5. Após correção, a locação volta ao fluxo principal.
---

## UC06 – Receber informações de locações dos atendentes
**Atores Envolvidos:** Atendente, Pátio 
**Descrição:**  
- Garante que cada locação deve ser atendida em ordem de prioridade.  
- Depois do atendente organizar as locações, o pátio recebe as informações.
- O pátio faz a separação do veículo.

**Fluxo Principal:**
1. Atendente solicita a lista de locações pendentes.  
2. Sistema retorna as locações associadas ao atendente, na ordem de prioridade definida.  
3. Atendente organiza/confirma a locação do veículo e envia a informação ao pátio.
4. Pátio recebe a informação e prepara o veículo para retirada.  

**Fluxo Alternativo: Falta de Veículo Disponível**

1. Atendente solicita a lista de locações pendentes.
2. Sistema retorna as locações associadas ao atendente, na ordem de prioridade.
3. [Exceção] O veículo necessário (ou da categoria solicitada) não está disponível por problemas de manutenção, atraso de devolução anterior etc.
4. Atendente verifica a possibilidade de upgrade ou troca de veículo.
5. Se não houver outro veículo compatível, a locação é adiada ou cancelada, conforme políticas internas.

---

## UC07 – Recebe os documentos, os reconhece e os automatiza.
**Atores Envolvidos:** Sistema OCR, Atendente  
**Descrição:**  
- Durante a locação, o sistema recebe e processa contratos e documentos digitalizados.  
- O OCR (Optical Character Recognition) extrai automaticamente informações relevantes (dados do cliente, veículo, etc.) para agilizar o processo.  
- O sistema OCR recebe esses documentos para verificar as informações antes de liberar o veículo.

**Fluxo Principal:**
1. Documentos são digitalizados e enviados para o sistema.  
2. OCR extrai dados e alimenta o sistema com informações relevantes.  
3. OCR após verificação dos documentos, autoriza ou não, a liberação do veículo.  

**Fluxo Alternativo: Falha na Leitura pelo OCR**

1. Documentos são digitalizados e enviados para o sistema.
2. [Exceção] OCR não consegue extrair os dados corretamente (documento ilegível, formato inválido etc.).
3. Sistema notifica a falha ao atendente.
4. Atendente realiza validação manual dos documentos.
5. Após conferência manual, o sistema atualiza o status e segue para liberação do veículo, retornando ao fluxo principal se tudo estiver correto.

---

## UC08 – Recebe as multas do cliente
**Atores Envolvidos:** DETRAN  
**Descrição:**  
- O sistema de locadora consulta ou recebe informações de multas provenientes do DETRAN durante o período de locação.  
- Caso haja multas, o cliente é notificado e o valor é adicionado à conta ou cobrado separadamente.  

**Fluxo Principal:**
1. DETRAN informa ao sistema as multas ocorridas no período de locação.  
2. Sistema identifica a locação associada e registra a multa.  
3. Cliente é notificado e cobrado conforme regras estabelecidas.  

**Fluxo Alternativo: Erro de Identificação da Multa**

1. DETRAN informa ao sistema as multas ocorridas no período de locação.
2. [Exceção] O sistema não consegue identificar a locação correta (placa incorreta, data inconsistente, etc.).
3. Multa fica em status “pendente de análise”.
4. Equipe de suporte verifica manualmente as informações (cruzamento de dados de locação, datas, veículo).
5. Se confirmado erro do DETRAN ou do sistema, a multa é rejeitada. Caso contrário, retorna ao fluxo principal e o cliente é notificado.
