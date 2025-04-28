```mermaid
graph LR
    %% Componentes de Interface
    subgraph UI [Interface do Usuário]
        PortalUI[Portal Web UI]
        AtendimentoUI[UI do Atendente]
    end

    %% Camada de Serviços
    subgraph Business [Serviços de Negócio]
        CadastroService[CadastroService]
        LocacaoService[LocacaoService]
        PagamentoService[PagamentoService]
        DocumentoService[DocumentoService / OCR]
        MultaService[MultaService]
        NotificationService[NotificationService]
        DETRANAdapter[DETRANAdapter]
    end

    %% Repositórios / Persistência
    subgraph Data [Repositórios]
        ClienteRepo[(ClienteRepo)]
        LocacaoRepo[(LocacaoRepo)]
        PagamentoRepo[(PagamentoRepo)]
        DocumentoRepo[(DocumentoRepo)]
        MultaRepo[(MultaRepo)]
    end

    %% Dependências
    PortalUI       -->|chama| CadastroService
    PortalUI       -->|chama| LocacaoService
    PortalUI       -->|chama| PagamentoService
    PortalUI       -->|chama| DocumentoService

    AtendimentoUI  -->|chama| LocacaoService
    AtendimentoUI  -->|chama| DocumentoService

    CadastroService -->|CRUD| ClienteRepo
    LocacaoService  -->|CRUD| LocacaoRepo
    PagamentoService-->|CRUD| PagamentoRepo
    DocumentoService-->|CRUD| DocumentoRepo
    MultaService    -->|CRUD| MultaRepo

    LocacaoService  -->|orquestra| DocumentoService
    DocumentoService-->|integra| DETRANAdapter
    DETRANAdapter   -->|retorna multas| MultaService

    PagamentoService-->|envia notificações| NotificationService
    LocacaoService  -->|envia notificações| NotificationService
    MultaService    -->|envia notificações| NotificationService

```

- UI: componentes para Cliente (portal web) e para Atendente (intranet ou app de atendimento).

- Business: cada serviço encapsula a lógica de negócio (cadastro, locação, pagamento etc.).

- Data: repositórios que abstraem o acesso ao banco de dados.

- NotificationService pode publicar eventos num barramento (Kafka) ou enviar e-mails/Push.