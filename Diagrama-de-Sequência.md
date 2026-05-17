## UC01 - Cadastrar-se
```mermaid
sequenceDiagram
    actor ClienteAtor as Cliente
    participant Cliente

    ClienteAtor->>Cliente: confirmarEmail(codigo)
    activate Cliente
    alt Codigo valido
        Cliente->>Cliente: atualizarDados(nome, email, documentoAcademico, dataNascimento)
        Cliente-->>ClienteAtor: cadastroConcluido
    else Codigo invalido ou expirado
        Cliente-->>ClienteAtor: erroCodigo
    end
    deactivate Cliente
```

## UC02 - Consultar Veículos
```mermaid
sequenceDiagram
    actor ClienteAtor as Cliente
    participant Cliente
    participant Veiculo

    ClienteAtor->>Cliente: visualizarVeiculosDisponiveis()
    activate Cliente
    Cliente->>Veiculo: atualizarPosicao(lat, lon)
    activate Veiculo
    Veiculo-->>Cliente: veiculosDisponiveis
    deactivate Veiculo
    Cliente-->>ClienteAtor: detalhesVeiculos
    deactivate Cliente
```

## UC03 - Reservar Veículo
```mermaid
sequenceDiagram
    actor ClienteAtor as Cliente
    participant Cliente
    participant Veiculo
    participant Reserva

    ClienteAtor->>Cliente: solicitarReserva(veiculo)
    activate Cliente
    Cliente->>Veiculo: alterarEstado(reservado)
    activate Veiculo
    Veiculo-->>Cliente: estadoAtualizado
    deactivate Veiculo
    Cliente->>Reserva: confirmar()
    activate Reserva
    alt Reserva confirmada
        Reserva-->>ClienteAtor: reservaConfirmada
    else Reserva expirada
        Reserva->>Reserva: marcarExpirada()
        Reserva->>Veiculo: alterarEstado(disponivel)
        activate Veiculo
        Veiculo-->>Reserva: estadoAtualizado
        deactivate Veiculo
        Reserva-->>ClienteAtor: reservaExpirada
    end
    deactivate Reserva
    deactivate Cliente
```

## UC04 - Desbloquear Veículo
```mermaid
sequenceDiagram
    actor ClienteAtor as Cliente
    participant Cliente
    participant FirmwareVeiculo
    participant Veiculo
    participant Viagem

    ClienteAtor->>Cliente: iniciarViagem(reserva)
    activate Cliente
    Cliente->>FirmwareVeiculo: reportarStatusComunicacao()
    activate FirmwareVeiculo
    alt Comunicacao disponivel
        FirmwareVeiculo-->>Cliente: statusOK
        Cliente->>Veiculo: alterarEstado(emUso)
        activate Veiculo
        Veiculo-->>Cliente: estadoAtualizado
        deactivate Veiculo
        Cliente->>Viagem: iniciar()
        activate Viagem
        Viagem-->>ClienteAtor: viagemIniciada
        deactivate Viagem
    else Falha no desbloqueio
        FirmwareVeiculo-->>ClienteAtor: falhaTemporaria
    end
    deactivate FirmwareVeiculo
    deactivate Cliente
```

## UC05 - Encerrar Viagem
```mermaid
sequenceDiagram
    actor ClienteAtor as Cliente
    participant Cliente
    participant Zona
    participant Viagem
    participant PagamentoAPI
    participant Veiculo

    ClienteAtor->>Cliente: encerrarViagem(viagem)
    activate Cliente

    Cliente->>Zona: validarPosicao(posicao)
    activate Zona

    alt Estacionamento permitido
        Zona-->>Cliente: estacionamentoValido
        Cliente->>Viagem: encerrar()
        activate Viagem
        Viagem->>Viagem: calcularValor(tarifa)
        Viagem-->>Cliente: valorCalculado
        deactivate Viagem

        Cliente->>PagamentoAPI: processarPagamento(valorCalculado)
        activate PagamentoAPI
        alt Transacao aprovada
            PagamentoAPI-->>Cliente: confirmarTransacao()
            Cliente->>Veiculo: alterarEstado(disponivel)
            activate Veiculo
            Veiculo-->>Cliente: estadoAtualizado
            deactivate Veiculo
            Cliente-->>ClienteAtor: resumoViagem
        else Transacao recusada
            PagamentoAPI-->>Cliente: transacaoRecusada
            Cliente-->>ClienteAtor: pendenciaFinanceira
        end
        deactivate PagamentoAPI
    else Estacionamento fora da area permitida
        Zona-->>ClienteAtor: reposicionarVeiculo
    end

    deactivate Zona
    deactivate Cliente
```

## UC06 - Solicitar Desconto Acadêmico
```mermaid
sequenceDiagram
    actor ClienteAtor as Cliente
    participant Cliente
    participant Administrador

    ClienteAtor->>Cliente: atualizarDados(nome, email, documentoAcademico, dataNascimento)
    activate Cliente
    Cliente->>Administrador: validarCadastro()
    activate Administrador
    alt Comprovante aceito
        Administrador-->>ClienteAtor: descontoHabilitado
    else Solicitacao pendente
        Administrador-->>ClienteAtor: analisePendente
    else Comprovante invalido
        Administrador-->>ClienteAtor: comprovanteInvalido
    end
    deactivate Administrador
    deactivate Cliente
```

## UC07 - Cadastrar Veículo
```mermaid
sequenceDiagram
    actor AdministradorAtor as Administrador
    participant Administrador
    participant Veiculo

    AdministradorAtor->>Administrador: cadastrarVeiculo(veiculo)
    activate Administrador
    Administrador->>Veiculo: alterarEstado(disponivel)
    activate Veiculo
    alt Cadastro valido
        Veiculo-->>AdministradorAtor: cadastroConfirmado
    else Identificador duplicado
        Veiculo-->>AdministradorAtor: identificadorDuplicado
    else Dados invalidos
        Veiculo-->>AdministradorAtor: dadosInvalidos
    end
    deactivate Veiculo
    deactivate Administrador
```

## UC08 - Gerenciar Frota
```mermaid
sequenceDiagram
    actor AdministradorAtor as Administrador
    participant Administrador
    participant Veiculo
    participant OrdemDeServico

    AdministradorAtor->>Administrador: emitirRelatorio(periodo)
    activate Administrador
    Administrador->>Veiculo: atualizarPosicao(lat, lon)
    activate Veiculo
    Veiculo->>Veiculo: atualizarNivelBateria(nivel)
    Veiculo-->>Administrador: dadosFrotaAtualizados
    alt Bateria critica ou defeito
        Administrador->>OrdemDeServico: abrir()
        activate OrdemDeServico
        OrdemDeServico-->>AdministradorAtor: ordemAberta
        deactivate OrdemDeServico
    else Falha de telemetria
        Veiculo-->>AdministradorAtor: ultimosDadosConhecidos
    end
    deactivate Veiculo
    deactivate Administrador
```

## UC09 - Gerenciar Tarifas
```mermaid
sequenceDiagram
    actor AdministradorAtor as Administrador
    participant Administrador
    participant Tarifa

    AdministradorAtor->>Administrador: configurarTarifa(tarifa)
    activate Administrador
    Administrador->>Tarifa: calcularValor(distancia, tempo)
    activate Tarifa
    alt Valores validos
        Tarifa-->>AdministradorAtor: configuracaoSalva
    else Valores invalidos
        Tarifa-->>AdministradorAtor: erroConfiguracao
    end
    deactivate Tarifa
    deactivate Administrador
```

## UC10 - Gerenciar Zonas
```mermaid
sequenceDiagram
    actor AdministradorAtor as Administrador
    participant Administrador
    participant Regulamentacao
    participant Zona

    AdministradorAtor->>Administrador: definirZona(zona)
    activate Administrador
    Administrador->>Regulamentacao: estaVigente(data)
    activate Regulamentacao
    alt Regulamentacao vigente
        Regulamentacao-->>Administrador: regulamentacaoAplicavel
        Administrador->>Zona: validarPosicao(posicao)
        activate Zona
        alt Configuracao valida
            Zona-->>AdministradorAtor: zonaSalva
        else Geometria invalida
            Zona-->>AdministradorAtor: erroGeometria
        else Conflito entre zonas
            Zona-->>AdministradorAtor: erroConflito
        end
        deactivate Zona
    else Sem regulamentacao vigente
        Regulamentacao-->>AdministradorAtor: semRegraVigente
    end
    deactivate Regulamentacao
    deactivate Administrador
```

## UC11 - Emitir Relatório Consolidado
```mermaid
sequenceDiagram
    actor AdministradorAtor as Administrador
    participant Administrador
    participant Relatorio

    AdministradorAtor->>Administrador: emitirRelatorio(periodo)
    activate Administrador
    Administrador->>Relatorio: gerarConsolidado(periodoInicio, periodoFim)
    activate Relatorio
    Relatorio->>Relatorio: gerarPorCliente(cliente)
    Relatorio->>Relatorio: gerarPorVeiculo(veiculo)
    Relatorio->>Relatorio: gerarPorZona(zona)
    alt Dados suficientes
        Relatorio-->>AdministradorAtor: exportar()
    else Dados insuficientes
        Relatorio-->>AdministradorAtor: erroGeracao
    end
    deactivate Relatorio
    deactivate Administrador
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
    actor ClienteAtor as Cliente
    participant PagamentoAPI

    ClienteAtor->>PagamentoAPI: validarCartao(dadosCartao)
    activate PagamentoAPI
    alt Cartao valido
        PagamentoAPI-->>ClienteAtor: cartaoValido
        ClienteAtor->>PagamentoAPI: processarPagamento(valor)
        alt Transacao aprovada
            PagamentoAPI-->>ClienteAtor: confirmarTransacao()
        else Transacao recusada
            PagamentoAPI-->>ClienteAtor: transacaoRecusada
        else Indisponibilidade do servico
            PagamentoAPI-->>ClienteAtor: falhaTemporaria
        end
    else Cartao invalido
        PagamentoAPI-->>ClienteAtor: erroCartao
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
    actor EquipeOperacionalAtor as EquipeOperacional
    participant EquipeOperacional
    participant OrdemDeServico
    participant Veiculo

    EquipeOperacionalAtor->>EquipeOperacional: executarOrdem(ordem)
    activate EquipeOperacional
    EquipeOperacional->>OrdemDeServico: atualizarStatus(em_execucao)
    activate OrdemDeServico
    OrdemDeServico-->>EquipeOperacional: statusAtualizado
    deactivate OrdemDeServico

    EquipeOperacional->>Veiculo: alterarEstado(em_manutencao)
    activate Veiculo
    alt Manutencao concluida
        Veiculo-->>EquipeOperacionalAtor: manutencaoRealizada
        EquipeOperacional->>OrdemDeServico: atualizarStatus(concluida)
        activate OrdemDeServico
        OrdemDeServico-->>EquipeOperacionalAtor: ordemConcluida
        deactivate OrdemDeServico
        EquipeOperacional->>Veiculo: alterarEstado(disponivel)
        Veiculo-->>EquipeOperacionalAtor: veiculoDisponivel
    else Manutencao nao concluida
        Veiculo-->>EquipeOperacionalAtor: manutencaoPendente
        EquipeOperacional->>OrdemDeServico: atualizarStatus(pendente)
        activate OrdemDeServico
        OrdemDeServico-->>EquipeOperacionalAtor: ordemPendente
        deactivate OrdemDeServico
    end
    deactivate Veiculo
    deactivate EquipeOperacional
```

