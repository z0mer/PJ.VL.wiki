```mermaid
classDiagram
    %% Definição das Classes
    
    class CLIENTE {
        +int id_cliente PK
        +string nome
        +string email
        +date data_cadastro
    }
    
    class ATENDENTE {
        +int id_atendente PK
        +string nome
        +float desempenho
    }
    
    class VEICULO {
        +int id_veiculo PK
        +string modelo
        +string placa UNIQUE
        +string categoria
        +boolean disponivel
    }
    
    class LOCACAO {
        +int id_locacao PK
        +date data_inicio
        +date data_fim
        +int id_cliente FK
        +int id_atendente FK
        +int id_veiculo FK
        +boolean concluida
    }
    
    class PAGAMENTO {
        +int id_pagamento PK
        +int id_locacao FK
        +string tipo_pagamento
        +decimal valor
        +boolean confirmado
    }
    
    class DOCUMENTO {
        +int id_documento PK
        +int id_locacao FK
        +string tipo
        +string caminho_arquivo
    }
    
    class MULTA {
        +int id_multa PK
        +int id_locacao FK
        +decimal valor
        +string descricao
        +date data_infracao
    }
    
    %% Definição dos Relacionamentos
    
    CLIENTE "1" -- "0..*" LOCACAO : "realiza"
    ATENDENTE "1" -- "0..*" LOCACAO : "processa"
    VEICULO "1" -- "0..*" LOCACAO : "é alugado em"
    LOCACAO "1" -- "0..*" PAGAMENTO : "gera"
    LOCACAO "1" -- "0..*" DOCUMENTO : "possui"
    LOCACAO "1" -- "0..*" MULTA : "pode gerar"
```