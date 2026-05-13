
![](https://github.com/PedroFonseca028/Projeto-2-Modelagem-de-software-/blob/main/projeto2_modelagem.png)

# Casos de Uso — Sistema de Micromobilidade Urbana

## UC01 - Cadastrar-se

| Campo | Descrição |
|---|---|
| Identificação | UC01 - Cadastrar-se |
| Descrição breve | Permitir que o cliente realize cadastro no sistema para utilizar os serviços de micromobilidade. |
| Ator | Cliente |
| Fluxo principal | 1. Cliente acessa cadastro.<br>2. Informa email.<br>3. Sistema envia código.<br>4. Cliente informa código.<br>5. Sistema valida.<br>6. Cliente preenche dados.<br>7. Sistema valida dados.<br>8. Sistema conclui cadastro. |
| Fluxo Alternativo [FA001] | **Reenvio de código**<br>1. Cliente solicita novo código.<br>2. Sistema envia novo código.<br>3. Cliente retoma validação. |
| Fluxo Alternativo [FA002] | **Email já cadastrado**<br>1. Sistema identifica duplicidade de email.<br>2. Sistema informa ao cliente.<br>3. Cliente informa outro email ou encerra a operação. |
| Fluxo Alternativo [FA003] | **Código inválido ou expirado**<br>1. Sistema identifica código inválido ou expirado.<br>2. Sistema informa o erro.<br>3. Cliente solicita novo código. |

## UC02 - Consultar Veículos

| Campo | Descrição |
|---|---|
| Identificação | UC02 - Consultar Veículos |
| Descrição breve | Permitir que o cliente visualize no mapa os veículos disponíveis, com localização, categoria e bateria. |
| Ator | Cliente |
| Fluxo principal | 1. Cliente acessa a tela principal.<br>2. Sistema identifica localização.<br>3. Consulta veículos disponíveis.<br>4. Exibe no mapa.<br>5. Cliente seleciona um veículo.<br>6. Sistema exibe detalhes. |
| Fluxo Alternativo [FA001] | **Aplicação de filtros**<br>1. Cliente aplica filtros de tipo, distância ou bateria.<br>2. Sistema atualiza os resultados. |
| Fluxo Alternativo [FA002] | **Sem veículos disponíveis**<br>1. Sistema não encontra veículos disponíveis.<br>2. Sistema informa indisponibilidade na região. |
| Fluxo Alternativo [FA003] | **Falha de localização**<br>1. Sistema falha ao obter localização.<br>2. Sistema solicita nova permissão ou oferece busca manual. |

## UC03 - Reservar Veículo

| Campo | Descrição |
|---|---|
| Identificação | UC03 - Reservar Veículo |
| Descrição breve | Permitir que o cliente reserve um veículo disponível por tempo limitado antes do desbloqueio. |
| Ator | Cliente |
| Fluxo principal | 1. Cliente consulta veículos.<br>2. Seleciona um veículo.<br>3. Solicita reserva.<br>4. Sistema valida disponibilidade.<br>5. Altera estado para reservado.<br>6. Registra prazo limite.<br>7. Confirma reserva. |
| Fluxo Alternativo [FA001] | **Desbloqueio dentro do prazo**<br>1. Cliente desbloqueia o veículo antes do término da reserva.<br>2. Sistema inicia a viagem. |
| Fluxo Alternativo [FA002] | **Veículo indisponível**<br>1. Sistema identifica veículo indisponível.<br>2. Sistema informa que já foi reservado ou desbloqueado por outro usuário. |
| Fluxo Alternativo [FA003] | **Expiração da reserva**<br>1. Sistema identifica expiração da reserva.<br>2. Cancela automaticamente a reserva.<br>3. Devolve o veículo ao estado disponível. |

## UC04 - Desbloquear Veículo

| Campo | Descrição |
|---|---|
| Identificação | UC04 - Desbloquear Veículo |
| Descrição breve | Permitir que o cliente desbloqueie um veículo por meio de QR Code para iniciar a viagem. |
| Ator | Cliente |
| Fluxo principal | 1. Cliente seleciona desbloqueio.<br>2. Lê QR Code.<br>3. Sistema identifica o veículo.<br>4. Valida disponibilidade ou reserva.<br>5. Envia comando de desbloqueio.<br>6. Altera estado para em uso.<br>7. Inicia registro da viagem. |
| Fluxo Alternativo [FA001] | **QR Code inválido**<br>1. Sistema identifica QR Code inválido.<br>2. Informa erro.<br>3. Cliente realiza nova tentativa. |
| Fluxo Alternativo [FA002] | **Falha no desbloqueio**<br>1. Veículo não responde ao comando.<br>2. Sistema informa falha temporária. |

## UC05 - Encerrar Viagem

| Campo | Descrição |
|---|---|
| Identificação | UC05 - Encerrar Viagem |
| Descrição breve | Permitir que o cliente finalize a viagem, valide o estacionamento e conclua a cobrança automaticamente. |
| Ator | Cliente |
| Fluxo principal | 1. Cliente encerra viagem.<br>2. Sistema obtém GPS.<br>3. Valida estacionamento.<br>4. Registra horário final.<br>5. Calcula valor.<br>6. Envia cobrança ao sistema de pagamento.<br>7. Registra transação.<br>8. Atualiza estado do veículo.<br>9. Exibe resumo. |
| Fluxo Alternativo [FA001] | **Crédito sustentável**<br>1. Sistema identifica devolução em área de alta demanda.<br>2. Concede crédito promocional ao cliente. |
| Fluxo Alternativo [FA002] | **Estacionamento fora da área permitida**<br>1. Sistema identifica estacionamento fora da área permitida.<br>2. Impede encerramento.<br>3. Solicita reposicionamento do veículo. |
| Fluxo Alternativo [FA003] | **Falha na validação da localização**<br>1. Sistema falha na validação da localização.<br>2. Informa indisponibilidade temporária.<br>3. Tenta nova validação. |
| Fluxo Alternativo [FA004] | **Transação recusada**<br>1. Sistema registra transação recusada.<br>2. Sinaliza pendência financeira. |

## UC06 - Solicitar Desconto Acadêmico

| Campo | Descrição |
|---|---|
| Identificação | UC06 - Solicitar Desconto Acadêmico |
| Descrição breve | Permitir que estudantes e professores solicitem habilitação do desconto acadêmico no sistema. |
| Ator | Cliente |
| Fluxo principal | 1. Cliente acessa área de benefícios.<br>2. Seleciona desconto acadêmico.<br>3. Informa dados e envia comprovante.<br>4. Sistema valida informações.<br>5. Registra solicitação.<br>6. Marca cliente como elegível se aprovado. |
| Fluxo Alternativo [FA001] | **Solicitação pendente de análise**<br>1. Sistema registra solicitação como pendente para avaliação posterior. |
| Fluxo Alternativo [FA002] | **Comprovante inválido**<br>1. Sistema identifica comprovante inválido.<br>2. Informa erro.<br>3. Cliente envia nova documentação. |
| Fluxo Alternativo [FA003] | **Benefício já ativo**<br>1. Sistema informa que o desconto já está habilitado. |

## UC07 - Cadastrar Veículo

| Campo | Descrição |
|---|---|
| Identificação | UC07 - Cadastrar Veículo |
| Descrição breve | Permitir que o administrador registre novos veículos no sistema. |
| Ator | Administrador |
| Fluxo principal | 1. Administrador acessa módulo administrativo.<br>2. Seleciona cadastro de veículo.<br>3. Sistema exibe formulário.<br>4. Administrador informa dados.<br>5. Sistema valida.<br>6. Registra veículo.<br>7. Confirma cadastro. |
| Fluxo Alternativo [FA001] | **Identificador duplicado**<br>1. Sistema informa duplicidade do identificador.<br>2. Solicita correção. |
| Fluxo Alternativo [FA002] | **Dados obrigatórios inválidos**<br>1. Sistema informa inconsistência nos dados do veículo. |

## UC08 - Gerenciar Frota

| Campo | Descrição |
|---|---|
| Identificação | UC08 - Gerenciar Frota |
| Descrição breve | Permitir que o administrador acompanhe a frota por GPS, localização, bateria e estado operacional dos veículos. |
| Ator | Administrador |
| Fluxo principal | 1. Administrador acessa painel de frota.<br>2. Sistema apresenta veículos em lista e mapa.<br>3. Sistema executa monitoramento da frota.<br>4. Sistema exibe GPS, localização, bateria e status operacional dos veículos.<br>5. Administrador consulta veículos específicos ou aplica filtros.<br>6. Sistema atualiza a visualização conforme os critérios selecionados. |
| Fluxo Alternativo [FA001] | **Geração de ordem de serviço**<br>1. Sistema identifica veículo com bateria abaixo de 10% ou com defeito reportado.<br>2. Sistema gera ordem de serviço para atendimento operacional.<br>3. Sistema disponibiliza a ordem para execução pela equipe operacional. |
| Fluxo Alternativo [FA002] | **Falha de telemetria**<br>1. Sistema informa indisponibilidade temporária dos dados de monitoramento. |

## UC09 - Gerenciar Tarifas

| Campo | Descrição |
|---|---|
| Identificação | UC09 - Gerenciar Tarifas |
| Descrição breve | Permitir que o administrador defina e atualize tarifas por município, tipo de veículo e pacote comercial. |
| Ator | Administrador |
| Fluxo principal | 1. Administrador acessa área de tarifas.<br>2. Sistema exibe configurações atuais.<br>3. Seleciona município e tipo.<br>4. Informa taxa e valor por minuto.<br>5. Configura pacotes.<br>6. Sistema valida.<br>7. Salva configuração. |
| Fluxo Alternativo [FA001] | **Aplicação da melhor regra do pacote**<br>1. Sistema aplica a condição mais vantajosa ao cliente conforme regra definida. |
| Fluxo Alternativo [FA002] | **Valores inválidos**<br>1. Sistema informa inconsistência nos valores.<br>2. Solicita correção. |

## UC10 - Gerenciar Zonas

| Campo | Descrição |
|---|---|
| Identificação | UC10 - Gerenciar Zonas |
| Descrição breve | Permitir que o administrador defina e atualize zonas de estacionamento e circulação conforme as regras municipais aplicáveis. |
| Ator | Administrador |
| Fluxo principal | 1. Administrador acessa mapa administrativo.<br>2. Sistema exibe zonas cadastradas.<br>3. Administrador cria, edita ou remove zonas.<br>4. Define tipo da zona.<br>5. Sistema consulta regulamentações vigentes.<br>6. Valida configuração geográfica.<br>7. Salva configuração. |
| Fluxo Alternativo [FA001] | **Uso de regulamentações atualizadas**<br>1. Sistema aplica parâmetros normativos recebidos do regulamentador municipal. |
| Fluxo Alternativo [FA002] | **Geometria inválida**<br>1. Sistema identifica geometria inválida.<br>2. Informa erro.<br>3. Solicita ajuste. |
| Fluxo Alternativo [FA003] | **Conflito entre zonas**<br>1. Sistema detecta conflito entre zonas.<br>2. Impede gravação até correção. |

## UC11 - Emitir Relatório Consolidado

| Campo | Descrição |
|---|---|
| Identificação | UC11 - Emitir Relatório Consolidado |
| Descrição breve | Permitir que o administrador gere relatórios gerenciais e operacionais sobre utilização, faturamento e comportamento da frota. |
| Ator | Administrador |
| Fluxo principal | 1. Administrador acessa módulo de relatórios.<br>2. Seleciona tipo desejado.<br>3. Sistema reúne dados.<br>4. Processa informações.<br>5. Gera relatório.<br>6. Exibe resultado. |
| Fluxo Alternativo [FA001] | **Relatório por região**<br>1. Sistema consolida os dados por região.<br>2. Apresenta o resultado. |
| Fluxo Alternativo [FA002] | **Relatório de veículos parados**<br>1. Sistema gera listagem de veículos sem movimentação por período definido. |
| Fluxo Alternativo [FA003] | **Dados insuficientes**<br>1. Sistema informa impossibilidade de gerar o relatório por dados insuficientes. |

## UC12 - Atualizar Regulamentações

| Campo | Descrição |
|---|---|
| Identificação | UC12 - Atualizar Regulamentações |
| Descrição breve | Permitir que o sistema receba e registre regulamentações municipais aplicáveis à operação da micromobilidade urbana. |
| Ator | Regulamentador Municipal |
| Fluxo principal | 1. Regulamentador envia regulamentações.<br>2. Sistema recebe dados normativos.<br>3. Valida consistência.<br>4. Registra regras vigentes.<br>5. Disponibiliza parâmetros atualizados ao uso administrativo. |
| Fluxo Alternativo [FA001] | **Atualização parcial**<br>1. Sistema atualiza apenas o conjunto específico de regras alteradas. |
| Fluxo Alternativo [FA002] | **Dados normativos inválidos**<br>1. Sistema rejeita atualização inválida.<br>2. Informa a falha ao regulamentador. |

## UC13 - Monitorar Veículos

| Campo | Descrição |
|---|---|
| Identificação | UC13 - Monitorar Veículos |
| Descrição breve | Permitir que o sistema monitore os veículos para apoiar o gerenciamento da frota. |
| Ator | Administrador |
| Fluxo principal | 1. Sistema coleta dados de GPS, bateria e estado operacional.<br>2. Consolida informações.<br>3. Identifica posição e condição de cada veículo.<br>4. Disponibiliza os dados monitorados para o gerenciamento da frota. |
| Fluxo Alternativo [FA001] | **Detecção de condição crítica**<br>1. Sistema identifica veículo com bateria abaixo de 10% ou defeito reportado.<br>2. Sinaliza criticidade. |
| Fluxo Alternativo [FA002] | **Falha de monitoramento**<br>1. Sistema registra indisponibilidade de GPS, bateria ou telemetria. |

## UC14 - Gerenciar Transação

| Campo | Descrição |
|---|---|
| Identificação | UC14 - Gerenciar Transação |
| Descrição breve | Permitir que o sistema processe a cobrança da viagem junto ao sistema de pagamento externo. |
| Ator | Sistema de Pagamento |
| Fluxo principal | 1. Sistema recebe solicitação de cobrança.<br>2. Encaminha dados ao sistema de pagamento.<br>3. Sistema externo valida a transação.<br>4. Sistema recebe retorno.<br>5. Registra resultado. |
| Fluxo Alternativo [FA001] | **Transação recusada**<br>1. Sistema registra recusa.<br>2. Sinaliza pendência financeira. |
| Fluxo Alternativo [FA002] | **Indisponibilidade do serviço externo**<br>1. Sistema registra falha temporária.<br>2. Permite nova tentativa posterior. |

## UC15 - Aplicar Limite de Velocidade

| Campo | Descrição |
|---|---|
| Identificação | UC15 - Aplicar Limite de Velocidade |
| Descrição breve | Permitir que o sistema reduza a velocidade do veículo em zonas com restrição de circulação. |
| Ator | Firmware do Veículo |
| Fluxo principal | 1. Sistema identifica entrada em zona com limitação.<br>2. Envia parâmetro ao firmware.<br>3. Firmware aplica limite.<br>4. Sistema mantém restrição enquanto o veículo permanecer na área controlada. |
| Fluxo Alternativo [FA001] | **Retorno à velocidade normal**<br>1. Sistema identifica saída da zona restrita.<br>2. Remove a limitação. |
| Fluxo Alternativo [FA002] | **Falha de comunicação com firmware**<br>1. Sistema registra falha de comunicação com firmware.<br>2. Mantém alerta operacional. |

## UC16 - Realizar Manutenção

| Campo | Descrição |
|---|---|
| Identificação | UC16 - Realizar Manutenção |
| Descrição breve | Permitir que a equipe operacional execute a ordem de serviço para recolher, corrigir e devolver veículos ao sistema. |
| Ator | Equipe Operacional |
| Fluxo principal | 1. Equipe operacional recebe a ordem de serviço.<br>2. Localiza o veículo.<br>3. Recolhe o veículo.<br>4. Realiza manutenção ou correção.<br>5. Devolve o veículo à operação quando aplicável.<br>6. Sistema registra a conclusão e atualiza o estado do veículo. |
| Fluxo Alternativo [FA001] | **Recarga por bateria crítica**<br>1. Veículo é recolhido para recarga ou troca operacional por bateria crítica. |
| Fluxo Alternativo [FA002] | **Correção de defeito reportado**<br>1. Equipe executa a correção.<br>2. Ou encaminha o veículo para suporte técnico. |
| Fluxo Alternativo [FA003] | **Veículo não localizado**<br>1. Sistema registra inconsistência por veículo não localizado.<br>2. Mantém a ordem pendente. |
| Fluxo Alternativo [FA004] | **Manutenção não concluída**<br>1. Sistema registra a pendência de manutenção não concluída.<br>2. Encaminha o veículo para tratamento posterior. |