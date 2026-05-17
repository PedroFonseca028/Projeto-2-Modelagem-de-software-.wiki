# Diagramas de Estados - Sistema de Micromobilidade Urbana

---
## Diagrama de estados da Classe "Cliente"

```mermaid
stateDiagram-v2
    direction TB

    [*] --> ValidandoEmail : cadastrar(email)

    state ValidandoEmail {
        [*] --> CodigoEnviado : enviarCodigoConfirmacao()
        CodigoEnviado --> EmailConfirmado : confirmarEmail(codigo)
        EmailConfirmado --> PreenchendoDados : [codigo valido]
        PreenchendoDados --> ContaAtiva : atualizarDados()
        CodigoEnviado --> [*] : [codigo invalido/cancelar]
    }

    state ContaAtiva {
        [*] --> Disponivel

        Disponivel --> ConsultandoVeiculos : visualizarVeiculosDisponiveis()
        ConsultandoVeiculos --> Disponivel

        Disponivel --> ReservandoVeiculo : solicitarReserva(veiculo)
        ReservandoVeiculo --> ReservaAtiva : [reserva confirmada]
        ReservandoVeiculo --> Disponivel : [falha]

        ReservaAtiva --> CancelandoReserva : cancelarReserva()
        CancelandoReserva --> Disponivel

        ReservaAtiva --> IniciandoViagem : iniciarViagem(reserva)
        IniciandoViagem --> EmViagem : [veiculo desbloqueado]

        EmViagem --> EncerrandoViagem : encerrarViagem()
        EncerrandoViagem --> Disponivel : [viagem concluida]

        Disponivel --> ConsultandoHistorico : consultarViagens()
        ConsultandoHistorico --> Disponivel

        Disponivel --> ProcessandoPagamento : informarPagamento(dadosCartao)
        ProcessandoPagamento --> Disponivel : [pagamento aprovado]
        ProcessandoPagamento --> Disponivel : [pagamento recusado]
    }

    ContaAtiva --> [*] : excluirConta()
```

---
## Diagrama de estados da Classe "Administrador"

```mermaid
stateDiagram-v2
    direction TB

    [*] --> SendoCriado : cadastrarAdministrador()

    SendoCriado --> Registrado : [dados validos] / salvar()
    SendoCriado --> [*] : [dados invalidos]

    state Registrado {
        [*] --> Deslogado

        Deslogado --> Autenticando : login(email, senha)

        state Autenticando {
            [*] --> Validando
            Validando --> Conectado : [sucesso]
            Validando --> Deslogado : [falha]
        }

        state Conectado {
            [*] --> AguardandoAcao

            AguardandoAcao --> GerenciandoVeiculos : cadastrarVeiculo()
            GerenciandoVeiculos --> AguardandoAcao

            AguardandoAcao --> RemovendoVeiculos : removerVeiculo()
            RemovendoVeiculos --> AguardandoAcao

            AguardandoAcao --> ConfigurandoTarifa : configurarTarifa()
            ConfigurandoTarifa --> AguardandoAcao

            AguardandoAcao --> DefinindoZona : definirZona()
            DefinindoZona --> AguardandoAcao

            AguardandoAcao --> ValidandoCadastro : validarCadastro()
            ValidandoCadastro --> AguardandoAcao

            AguardandoAcao --> EmitindoRelatorio : emitirRelatorio()
            EmitindoRelatorio --> AguardandoAcao
        }

        Conectado --> Deslogado : logout()
    }

    Registrado --> [*] : excluirConta()
```

---
## Diagrama de estados da Classe "Veiculo"

```mermaid
stateDiagram-v2
    direction TB

    [*] --> EmCadastro : cadastrarVeiculo()

    state EmCadastro {
        [*] --> ConfigurandoDados
        ConfigurandoDados --> Validando : salvarDados()
        Validando --> ConfigurandoDados : [dados invalidos]
    }

    EmCadastro --> Disponivel : [cadastro aprovado]

    state Disponivel {
        [*] --> Livre

        Livre --> Reservado : solicitarReserva()
        Reservado --> Livre : cancelarReserva()

        Reservado --> EmUso : iniciarViagem()
        EmUso --> Livre : encerrarViagem()

        Livre --> EmManutencao : abrirOrdemServico()
        EmUso --> EmManutencao : detectarFalha()

        EmManutencao --> Livre : concluirManutencao()

        Livre --> ForaDeServico : bateriaCritica()
        ForaDeServico --> Livre : recarregarBateria()
    }

    Disponivel --> [*] : removerVeiculo()
```

---
## Diagrama de estados da Classe "FirmwareVeiculo"

```mermaid
stateDiagram-v2
    direction TB

    [*] --> Inicializando

    Inicializando --> Desconectado : carregarFirmware()

    Desconectado --> Conectando : iniciarComunicacao()

    state Conectando {
        [*] --> ValidandoConexao
        ValidandoConexao --> Conectado : [sucesso]
        ValidandoConexao --> Desconectado : [falha]
    }

    state Conectado {
        [*] --> Operando

        Operando --> AplicandoLimite : aplicarLimiteVelocidade()
        AplicandoLimite --> Operando

        Operando --> RemovendoLimite : removerLimiteVelocidade()
        RemovendoLimite --> Operando

        Operando --> RecebendoZona : receberParametroZona()
        RecebendoZona --> Operando

        Operando --> ReportandoStatus : reportarStatusComunicacao()
        ReportandoStatus --> Operando
    }

    Conectado --> Desconectado : perdaConexao()
```

---
## Diagrama de estados da Classe "Reserva"

```mermaid
stateDiagram-v2
    direction TB

    [*] --> Criada : solicitarReserva()

    state Criada {
        [*] --> ValidandoDisponibilidade
        ValidandoDisponibilidade --> AguardandoConfirmacao : [veiculo disponivel]
        ValidandoDisponibilidade --> Cancelada : [veiculo indisponivel]
    }

    AguardandoConfirmacao --> Confirmada : confirmar()

    Confirmada --> Expirada : marcarExpirada()

    Confirmada --> ConvertidaEmViagem : iniciarViagem()

    Confirmada --> Cancelada : cancelar()

    Expirada --> [*]
    Cancelada --> [*]
    ConvertidaEmViagem --> [*]
```

---
## Diagrama de estados da Classe "Viagem"

```mermaid
stateDiagram-v2
    direction TB

    [*] --> Criada : iniciarViagem()

    Criada --> EmAndamento : desbloquearVeiculo()

    state EmAndamento {
        [*] --> Monitorando

        Monitorando --> AtualizandoLocalizacao : atualizarPosicao()
        AtualizandoLocalizacao --> Monitorando

        Monitorando --> CalculandoValor : calcularValor(tarifa)
        CalculandoValor --> Monitorando
    }

    EmAndamento --> Encerrando : encerrarViagem()

    state Encerrando {
        [*] --> ValidandoZona
        ValidandoZona --> Finalizada : [zona permitida]
        ValidandoZona --> Penalizada : [zona invalida]
    }

    Penalizada --> Finalizada : aplicarTaxa()

    Finalizada --> [*]
```

---
## Diagrama de estados da Classe "Tarifa"

```mermaid
stateDiagram-v2
    direction TB

    [*] --> EmConfiguracao : configurarTarifa()

    state EmConfiguracao {
        [*] --> DefinindoValores
        DefinindoValores --> ValidandoParametros : salvarConfiguracao()
        ValidandoParametros --> DefinindoValores : [dados invalidos]
    }

    EmConfiguracao --> Ativa : [configuracao valida]

    state Ativa {
        [*] --> Disponivel

        Disponivel --> Calculando : calcularValor()
        Calculando --> Disponivel
    }

    Ativa --> Expirada : [fim validade]

    Expirada --> Ativa : renovarTarifa()

    Expirada --> [*]
```

---
## Diagrama de estados da Classe "Zona"

```mermaid
stateDiagram-v2
    direction TB

    [*] --> SendoCriada : definirZona()

    state SendoCriada {
        [*] --> ConfigurandoLimites
        ConfigurandoLimites --> ValidandoArea : salvarZona()
        ValidandoArea --> ConfigurandoLimites : [dados invalidos]
    }

    SendoCriada --> Ativa : [zona aprovada]

    state Ativa {
        [*] --> Monitorando

        Monitorando --> ValidandoPosicao : validarPosicao()
        ValidandoPosicao --> Monitorando

        Monitorando --> PermitindoEstacionamento : permiteEstacionar()
        PermitindoEstacionamento --> Monitorando
    }

    Ativa --> Inativa : desativarZona()

    Inativa --> Ativa : reativarZona()
```

---
## Diagrama de estados da Classe "Regulamentacao"

```mermaid
stateDiagram-v2
    direction TB

    [*] --> EmCadastro : cadastrarRegulamentacao()

    state EmCadastro {
        [*] --> DefinindoRegras
        DefinindoRegras --> ValidandoDatas : salvar()
        ValidandoDatas --> DefinindoRegras : [datas invalidas]
    }

    EmCadastro --> Vigente : [data atual dentro da vigencia]

    Vigente --> Expirada : [data fim atingida]

    Expirada --> Atualizada : atualizarRegra()

    Atualizada --> Vigente : salvarNovaVersao()

    Expirada --> [*]
```

---
## Diagrama de estados da Classe "OrdemDeServico"

```mermaid
stateDiagram-v2
    direction TB

    [*] --> Aberta : abrir()

    state Aberta {
        [*] --> AguardandoEquipe
    }

    Aberta --> EmExecucao : atualizarStatus(em_execucao)

    state EmExecucao {
        [*] --> Diagnosticando
        Diagnosticando --> RealizandoManutencao : identificarProblema()
        RealizandoManutencao --> TestandoVeiculo : concluirReparo()
    }

    EmExecucao --> Concluida : atualizarStatus(concluida)

    Concluida --> [*]
```

---
## Diagrama de estados da Classe "EquipeOperacional"

```mermaid
stateDiagram-v2
    direction TB

    [*] --> Disponivel

    Disponivel --> RecebendoOrdem : executarOrdem(ordem)

    state RecebendoOrdem {
        [*] --> AvaliandoServico
        AvaliandoServico --> Deslocando : aceitarOrdem()
    }

    Deslocando --> ExecutandoManutencao : chegarVeiculo()

    state ExecutandoManutencao {
        [*] --> Reparando
        Reparando --> FinalizandoServico : concluirReparo()
    }

    FinalizandoServico --> Disponivel : encerrarOrdem()
```

---
## Diagrama de estados da Classe "PagamentoAPI"

```mermaid
stateDiagram-v2
    direction TB

    [*] --> ProcessandoPagamento : processarPagamento(valor)

    state ProcessandoPagamento {
        [*] --> ValidandoCartao
        ValidandoCartao --> EfetuandoCobranca : [cartao valido]
        ValidandoCartao --> Falha : [cartao invalido]

        EfetuandoCobranca --> ConfirmandoTransacao : [pagamento aprovado]
        EfetuandoCobranca --> Falha : [saldo insuficiente]
    }

    ConfirmandoTransacao --> Sucesso : confirmarTransacao()

    Sucesso --> [*]

    Falha --> Estornando : estornarPagamento()
    Estornando --> [*]
```

---
## Diagrama de estados da Classe "Relatorio"

```mermaid
stateDiagram-v2
    direction TB

    [*] --> SendoGerado : emitirRelatorio(periodo)

    state SendoGerado {
        [*] --> ColetandoDados
        ColetandoDados --> ProcessandoInformacoes : consolidarDados()
        ProcessandoInformacoes --> Formatando : estruturarRelatorio()
    }

    SendoGerado --> Pronto : concluirGeracao()

    state Pronto {
        [*] --> DisponivelVisualizacao

        DisponivelVisualizacao --> Exportando : exportar()
        Exportando --> DisponivelVisualizacao

        DisponivelVisualizacao --> GerandoPorCliente : gerarPorCliente()
        GerandoPorCliente --> DisponivelVisualizacao

        DisponivelVisualizacao --> GerandoPorVeiculo : gerarPorVeiculo()
        GerandoPorVeiculo --> DisponivelVisualizacao

        DisponivelVisualizacao --> GerandoPorZona : gerarPorZona()
        GerandoPorZona --> DisponivelVisualizacao

        DisponivelVisualizacao --> GerandoConsolidado : gerarConsolidado()
        GerandoConsolidado --> DisponivelVisualizacao
    }

    Pronto --> [*] : fecharRelatorio()
```
