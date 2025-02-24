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

---

## UC02 – Locação Veicular
**Atores Envolvidos:** Cliente, Atendente, Pátio (indiretamente)  
**Descrição:**  
- O cliente realiza a solicitação de locação de um veículo.  
- O atendente verifica se o cliente está apto a alugar (cadastro válido, sem pendências).  
- O pátio recebe a solicitação de liberação do veículo.  

**Fluxo Principal:**
1. Cliente solicita a locação informando categoria e datas.  
2. Atendente verifica disponibilidade e valida o cadastro do cliente.  
3. Caso aprovado, a solicitação segue para o pátio liberar o veículo.  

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

---

## UC04 – Atendimento
**Atores Envolvidos:** Atendente  
**Descrição:**  
- O atendente é responsável por interagir diretamente com o cliente durante o processo de locação, tirando dúvidas, verificando documentos e finalizando o contrato.  
- Também é o atendente que verifica possíveis pendências (multas, atrasos, etc.) e define se a locação pode seguir.  

**Fluxo Principal:**
1. Atendente recebe o cliente e verifica se há pendências.  
2. Atendente registra a solicitação de locação ou direciona o cliente para cadastro, se necessário.  
3. Finaliza o atendimento, liberando a locação ou recusando, conforme o caso.  

---

## UC05 – Locação via Portal
**Atores Envolvidos:** Cliente  
**Descrição:**  
- Permite ao cliente realizar todo o processo de locação de forma online (selecionar veículo, datas, inserir documentos, efetuar pagamento).  
- A loja é notificada para separar o veículo e deixar tudo pronto para a retirada.  

**Fluxo Principal:**
1. Cliente acessa o portal e seleciona o veículo e as datas desejadas.  
2. Cliente envia documentos (se necessário) e realiza o pagamento.  
3. Sistema confirma a locação e notifica a loja.  

---

## UC06 – Puxar fila de locações dos atendentes
**Atores Envolvidos:** Atendente  
**Descrição:**  
- O atendente consulta a fila de locações pendentes atribuídas a ele, baseada em critérios de priorização (por exemplo, menor desempenho mensal recebe novas locações primeiro).  
- Garante que cada atendente saiba quais solicitações deve atender em ordem de prioridade.  

**Fluxo Principal:**
1. Atendente solicita a lista de locações pendentes.  
2. Sistema retorna as locações associadas ao atendente, na ordem de prioridade definida.  
3. Atendente inicia o atendimento da próxima locação na fila.  

---

## UC07 – Recebe os contratos, documentos e OCR
**Atores Envolvidos:** Pátio, Sistema OCR  
**Descrição:**  
- Durante a locação, o sistema recebe e processa contratos e documentos digitalizados.  
- O OCR (Optical Character Recognition) extrai automaticamente informações relevantes (dados do cliente, veículo, etc.) para agilizar o processo.  
- O pátio também recebe esses documentos para verificar as informações antes de liberar o veículo.  

**Fluxo Principal:**
1. Documentos são digitalizados e enviados para o sistema.  
2. OCR extrai dados e alimenta o sistema com informações relevantes.  
3. Pátio verifica os documentos e autoriza (ou não) a liberação do veículo.  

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
