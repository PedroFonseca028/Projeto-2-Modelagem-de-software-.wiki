## UC01 - Cadastrar-se

```mermaid
sequenceDiagram
    actor Cliente
    participant Sistema

    Cliente->>Sistema: confirmarEmail(codigo)
    activate Sistema
    alt Codigo valido
        Sistema->>Sistema: atualizarDados(nome, email, documentoAcademico, dataNascimento)
        Sistema-->>Cliente: cadastroConcluido
    else Codigo invalido ou expirado
        Sistema-->>Cliente: erroCodigo
    end
    deactivate Sistema
```

## UC02 - Consultar Veículos

```mermaid
sequenceDiagram
    actor Cliente
    participant Sistema
    participant Veiculo

    Cliente->>Sistema: visualizarVeiculosDisponiveis()
    activate Sistema
    Sistema->>Veiculo: atualizarPosicao(lat, lon)
    activate Veiculo
    Veiculo-->>Sistema: veiculosDisponiveis
    deactivate Veiculo
    Sistema-->>Cliente: detalhesVeiculos
    deactivate Sistema
```

## UC03 - Reservar Veículo

```mermaid
sequenceDiagram
    actor Cliente
    participant Sistema
    participant Veiculo
    participant Reserva

    Cliente->>Sistema: solicitarReserva(veiculo)
    activate Sistema
    Sistema->>Veiculo: alterarEstado(reservado)
    activate Veiculo
    Veiculo-->>Sistema: estadoAtualizado
    deactivate Veiculo
    Sistema->>Reserva: confirmar()
    activate Reserva
    alt Reserva confirmada
        Reserva-->>Cliente: reservaConfirmada
    else Reserva expirada
        Reserva->>Reserva: marcarExpirada()
        Reserva->>Veiculo: alterarEstado(disponivel)
        activate Veiculo
        Veiculo-->>Reserva: estadoAtualizado
        deactivate Veiculo
        Reserva-->>Cliente: reservaExpirada
    end
    deactivate Reserva
    deactivate Sistema
```

## UC04 - Desbloquear Veículo

```mermaid
sequenceDiagram
    actor Cliente
    participant Sistema
    participant FirmwareVeiculo
    participant Veiculo
    participant Viagem

    Cliente->>Sistema: iniciarViagem(reserva)
    activate Sistema
    Sistema->>FirmwareVeiculo: reportarStatusComunicacao()
    activate FirmwareVeiculo
    alt Comunicacao disponivel
        FirmwareVeiculo-->>Sistema: statusOK
        Sistema->>Veiculo: alterarEstado(emUso)
        activate Veiculo
        Veiculo-->>Sistema: estadoAtualizado
        deactivate Veiculo
        Sistema->>Viagem: iniciar()
        activate Viagem
        Viagem-->>Cliente: viagemIniciada
        deactivate Viagem
    else Falha no desbloqueio
        FirmwareVeiculo-->>Cliente: falhaTemporaria
    end
    deactivate FirmwareVeiculo
    deactivate Sistema
```

## UC05 - Encerrar Viagem

```mermaid
sequenceDiagram
    actor Cliente
    participant Sistema
    participant Zona
    participant Viagem
    participant Tarifa
    participant PagamentoAPI
    participant Veiculo

    Cliente->>Sistema: encerrarViagem(viagem)
    activate Sistema
    Sistema->>Zona: validarPosicao(posicao)
    alt Estacionamento permitido
        Zona-->>Sistema: estacionamentoValido
        Sistema->>Viagem: encerrar()
        activate Viagem
        Viagem->>Tarifa: calcularValor(distancia, tempo)
        activate Tarifa
        Tarifa-->>Viagem: valorCalculado
        deactivate Tarifa
        Viagem-->>Sistema: valorCalculado
        deactivate Viagem
        Sistema->>PagamentoAPI: processarPagamento(valorCalculado)
        activate PagamentoAPI
        alt Transacao aprovada
            PagamentoAPI-->>Sistema: confirmarTransacao()
            Sistema->>Veiculo: alterarEstado(disponivel)
            activate Veiculo
            Veiculo-->>Sistema: estadoAtualizado
            deactivate Veiculo
            Sistema-->>Cliente: resumoViagem
        else Transacao recusada
            PagamentoAPI-->>Sistema: transacaoRecusada
            Sistema-->>Cliente: pendenciaFinanceira
        end
        deactivate PagamentoAPI
    else Estacionamento fora da area permitida
        Zona-->>Cliente: reposicionarVeiculo
    end
    deactivate Sistema
```

## UC06 - Solicitar Desconto Acadêmico

```mermaid
sequenceDiagram
    actor Cliente
    participant Sistema
    participant Administrador

    Cliente->>Sistema: atualizarDados(nome, email, documentoAcademico, dataNascimento)
    activate Sistema
    Sistema->>Administrador: validarCadastro()
    activate Administrador
    alt Comprovante aceito
        Administrador-->>Cliente: descontoHabilitado
    else Solicitacao pendente
        Administrador-->>Cliente: analisePendente
    else Comprovante invalido
        Administrador-->>Cliente: comprovanteInvalido
    end
    deactivate Administrador
    deactivate Sistema
```

## UC07 - Cadastrar Veículo

```mermaid
sequenceDiagram
    actor Administrador
    participant Sistema
    participant Veiculo

    Administrador->>Sistema: cadastrarVeiculo(veiculo)
    activate Sistema
    Sistema->>Veiculo: alterarEstado(disponivel)
    activate Veiculo
    alt Cadastro valido
        Veiculo-->>Administrador: cadastroConfirmado
    else Identificador duplicado
        Veiculo-->>Administrador: identificadorDuplicado
    else Dados invalidos
        Veiculo-->>Administrador: dadosInvalidos
    end
    deactivate Veiculo
    deactivate Sistema
```

## UC08 - Gerenciar Frota

```mermaid
sequenceDiagram
    actor Administrador
    participant Sistema
    participant Veiculo
    participant OrdemDeServico

    Administrador->>Sistema: emitirRelatorio(periodo)
    activate Sistema
    Sistema->>Veiculo: atualizarPosicao(lat, lon)
    activate Veiculo
    Veiculo->>Veiculo: atualizarNivelBateria(nivel)
    Veiculo-->>Sistema: dadosFrotaAtualizados
    alt Bateria critica ou defeito
        Sistema->>OrdemDeServico: abrir()
        activate OrdemDeServico
        OrdemDeServico-->>Administrador: ordemAberta
        deactivate OrdemDeServico
    else Falha de telemetria
        Veiculo-->>Administrador: ultimosDadosConhecidos
    end
    deactivate Veiculo
    deactivate Sistema
```

## UC09 - Gerenciar Tarifas

```mermaid
sequenceDiagram
    actor Administrador
    participant Sistema
    participant Tarifa

    Administrador->>Sistema: configurarTarifa(tarifa)
    activate Sistema
    Sistema->>Tarifa: calcularValor(distancia, tempo)
    activate Tarifa
    alt Valores validos
        Tarifa-->>Administrador: configuracaoSalva
    else Valores invalidos
        Tarifa-->>Administrador: erroConfiguracao
    end
    deactivate Tarifa
    deactivate Sistema
```

## UC10 - Gerenciar Zonas

```mermaid
sequenceDiagram
    actor Administrador
    participant Sistema
    participant Regulamentacao
    participant Zona

    Administrador->>Sistema: definirZona(zona)
    activate Sistema
    Sistema->>Regulamentacao: estaVigente(data)
    activate Regulamentacao
    alt Regulamentacao vigente
        Regulamentacao-->>Sistema: regulamentacaoAplicavel
        Sistema->>Zona: validarPosicao(posicao)
        activate Zona
        alt Configuracao valida
            Zona-->>Administrador: zonaSalva
        else Geometria invalida
            Zona-->>Administrador: erroGeometria
        else Conflito entre zonas
            Zona-->>Administrador: erroConflito
        end
        deactivate Zona
    else Sem regulamentacao vigente
        Regulamentacao-->>Administrador: semRegraVigente
    end
    deactivate Regulamentacao
    deactivate Sistema
```

## UC11 - Emitir Relatório Consolidado

```mermaid
sequenceDiagram
    actor Administrador
    participant Sistema
    participant Relatorio

    Administrador->>Sistema: emitirRelatorio(periodo)
    activate Sistema
    Sistema->>Relatorio: gerarConsolidado(periodoInicio, periodoFim)
    activate Relatorio
    Relatorio->>Relatorio: gerarPorCliente(cliente)
    Relatorio->>Relatorio: gerarPorVeiculo(veiculo)
    Relatorio->>Relatorio: gerarPorZona(zona)
    alt Dados suficientes
        Relatorio-->>Administrador: exportar()
    else Dados insuficientes
        Relatorio-->>Administrador: erroGeracao
    end
    deactivate Relatorio
    deactivate Sistema
```

## UC12 - Atualizar Regulamentações

```mermaid
sequenceDiagram
    actor RegulamentadorMunicipal
    participant Regulamentacao
    participant Zona

    RegulamentadorMunicipal->>Regulamentacao: estaVigente(data)
    activate Regulamentacao
    alt Dados validos
        Regulamentacao-->>Zona: regrasVigentes
        activate Zona
        Zona-->>RegulamentadorMunicipal: parametrosAtualizados
        deactivate Zona
    else Dados invalidos
        Regulamentacao-->>RegulamentadorMunicipal: atualizacaoRejeitada
    end
    deactivate Regulamentacao
```

## UC13 - Gerenciar Transação

```mermaid
sequenceDiagram
    participant Cliente
    participant PagamentoAPI

    Cliente->>PagamentoAPI: validarCartao(dadosCartao)
    activate PagamentoAPI
    alt Cartao valido
        PagamentoAPI-->>Cliente: cartaoValido
        Cliente->>PagamentoAPI: processarPagamento(valor)
        alt Transacao aprovada
            PagamentoAPI-->>Cliente: confirmarTransacao()
        else Transacao recusada
            PagamentoAPI-->>Cliente: transacaoRecusada
        else Indisponibilidade do servico
            PagamentoAPI-->>Cliente: falhaTemporaria
        end
    else Cartao invalido
        PagamentoAPI-->>Cliente: erroCartao
    end
    deactivate PagamentoAPI
```

## UC14 - Aplicar Limite de Velocidade

```mermaid
sequenceDiagram
    participant Zona
    participant FirmwareVeiculo

    Zona->>FirmwareVeiculo: receberParametroZona(zona)
    activate FirmwareVeiculo
    FirmwareVeiculo->>FirmwareVeiculo: aplicarLimiteVelocidade(limite)
    alt Permanecer na zona restrita
        FirmwareVeiculo-->>Zona: reportarStatusComunicacao()
    else Saida da zona restrita
        FirmwareVeiculo->>FirmwareVeiculo: removerLimiteVelocidade()
    else Falha de comunicacao
        FirmwareVeiculo-->>Zona: reportarStatusComunicacao()
    end
    deactivate FirmwareVeiculo
```

## UC15 - Realizar Manutenção

```mermaid
sequenceDiagram
    actor EquipeOperacional
    participant OrdemDeServico
    participant Veiculo

    EquipeOperacional->>OrdemDeServico: atualizarStatus(em_execucao)
    activate OrdemDeServico
    OrdemDeServico-->>EquipeOperacional: statusAtualizado
    deactivate OrdemDeServico

    EquipeOperacional->>Veiculo: alterarEstado(em_manutencao)
    activate Veiculo

    alt Manutencao concluida
        Veiculo-->>EquipeOperacional: manutencaoRealizada

        EquipeOperacional->>OrdemDeServico: atualizarStatus(concluida)
        activate OrdemDeServico
        OrdemDeServico-->>EquipeOperacional: ordemConcluida
        deactivate OrdemDeServico

        EquipeOperacional->>Veiculo: alterarEstado(disponivel)
        Veiculo-->>EquipeOperacional: veiculoDisponivel

    else Manutencao nao concluida
        Veiculo-->>EquipeOperacional: manutencaoPendente

        EquipeOperacional->>OrdemDeServico: atualizarStatus(pendente)
        activate OrdemDeServico
        OrdemDeServico-->>EquipeOperacional: ordemPendente
        deactivate OrdemDeServico
    end

    deactivate Veiculo
```