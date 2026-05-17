```mermaid
stateDiagram-v2
    direction TB

    [*] --> Cadastrando : cadastrar()

    state Cadastrando {
        [*] --> PreenchendoDados
        PreenchendoDados --> ValidandoEmail : informarEmail()
    }

    ValidandoEmail --> CodigoEnviado : enviarEmail(codigo)
    CodigoEnviado --> ContaValidada : confirmarEmail(codigo)
    ContaValidada --> ContaAtiva

    state ContaAtiva {
        [*] --> Disponivel

        Disponivel --> ConsultandoVeiculos : visualizarVeiculosDisponiveis()
        ConsultandoVeiculos --> Disponivel

        Disponivel --> SolicitandoReserva : solicitarReserva(veiculo)
        SolicitandoReserva --> ReservaAtiva
        ReservaAtiva --> Disponivel

        Disponivel --> CancelandoReserva : cancelarReserva(reserva)
        CancelandoReserva --> Disponivel

        Disponivel --> IniciandoViagem : iniciarViagem(reserva)
        IniciandoViagem --> ViagemAtiva
        ViagemAtiva --> EncerrandoViagem : encerrarViagem(viagem)
        EncerrandoViagem --> Disponivel

        Disponivel --> ConsultandoViagens : consultarViagens()
        ConsultandoViagens --> Disponivel

        Disponivel --> SolicitandoPagamento : informarPagamento(dadosCartao)
        SolicitandoPagamento --> Disponivel

        Disponivel --> AtualizandoDados : atualizarDados(nome, email, documentoAcademico, dataNascimento)
        AtualizandoDados --> Disponivel
    }

    ContaAtiva --> ContaInativa : status = inativo
    ContaInativa --> [*]

    ContaAtiva --> [*] : excluirConta()

```
