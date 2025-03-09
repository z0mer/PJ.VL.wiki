```mermaid
---
title: Sistema de Locação - VL
---
classDiagram
    class Cliente{
        int id 
        String nome 
        String endereco 
        Documento documento
        String telefone
        String email 
        Boolean possuiLocacaoPendente 
        List historicoLocacoes 
        + cadastrar()
        + editarDados()
        + removerCadastro()
        + buscarCliente()
        + listarLocacoes()
        + consultarHistorico()
    }
    
    class Atendente{
         int id 
         String nome 
         float indicePerformance
         boolean estaDisponivel
         + adicionar()
         + editar()
         + remover()
         + consultar()
         + calcularIndice()
         + verificarDisponibilidade()
    }
    
    class Veiculo{
         int id 
         String tipoCategoria 
         String modelo 
         String placa
         String situacao
         + cadastrarVeiculo()
         + editarVeiculo()
         + excluirVeiculo()
         + buscarVeiculo()
         + alterarStatus()
    }
    
    class Locacao{
        int id
        Cliente cliente 
        Veiculo veiculo
        Date dataInicio
        Date dataTermino
        float totalPagar
        Pagamento formaPagamento
        float valorReserva
        List documentos
        Promocao desconto
        + registrarLocacao()
        + atualizarDadosLocacao()
        + cancelarLocacao()
        + buscarLocacao()
        + calcularTotal()
        + verificarDisponibilidade()
        + gerarComprovantes()
    }   
    
    class Pagamento{
        int id 
        String metodo 
        float valorPago
        byte[] comprovantePagamento
        + registrarPagamento()
        + editarPagamento()
        + excluirPagamento()
        + consultarPagamento()
        + validarMetodo()
        + calcularValorFinal()
    }
    
    class Promocao{
          String tipo
          float descontoAplicado
          boolean direitoUpgrade
          + adicionarPromocao()
          + modificarPromocao()
          + removerPromocao()
          + buscarPromocao()
          + aplicarDesconto()
          + validarUpgrade()
    }

    class Documento{
         String tipo 
         byte[] imagem
         String conteudoExtraido
         + armazenarDocumento()
         + processarOCR()
         + validarDados()
    }

    class Multa{
         int id
         Veiculo veiculo
         float valor
         Date dataOcorrencia
         Cliente responsavel
         + registrarMulta()
         + alterarMulta()
         + removerMulta()
         + buscarMulta()
         + calcularValorTotal()
    }

    class Portal{
        Cliente usuario
        List locacoesRealizadas
        String responsavelAtendimento
        + acessarPortal()
        + realizarLocacao()
        + visualizarHistorico()
        + cancelarReserva()
    }

    class SistemaDETRAN{
        int id
        List listaMultas
        + consultarMultas()
        + registrarOcorrencias()
        + notificarUsuario()
    }

    Cliente "*" --> "1" Portal: Acessa
    Cliente "*" --> "*" Locacao: Solicita
    Cliente "*" --> "*" Pagamento: Efetua
    Atendente "*" --> "1" Portal: Gerencia
    Atendente "*" --> "*" Locacao: Aprova
    Portal "1" --> "*" Atendente: Distribui
    Portal "1" --> "1" Documento: Processa
    Documento "1" --> "1" SistemaDETRAN: Consulta 
    Locacao "1" --> "1" Veiculo: Possui
    Locacao "*" --> "1" Promocao: Aplica
    Multa "*" --> "1" Veiculo: Relacionada
    Cliente "*" --> "*" Documento: Apresenta

```