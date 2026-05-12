## UC01 - Cadastrar-se

| Campo | Descrição |
|---|---|
| Identificação | UC01 - Cadastrar-se |
| Descrição breve | Permitir que o cliente realize cadastro no sistema para utilizar os serviços de micromobilidade. |
| Ator | Cliente |
| Fluxo principal | 1. Cliente acessa cadastro; 2. informa email; 3. sistema envia código; 4. cliente informa código; 5. sistema valida; 6. cliente preenche dados; 7. sistema valida dados; 8. sistema conclui cadastro. |
| Fluxo Secundário [FS001] | Reenvio de código: cliente solicita novo código; sistema envia novo código; cliente retoma validação. |
| Fluxo de Erro [FE001] | Email já cadastrado: sistema identifica duplicidade, informa ao cliente e solicita outro email ou encerra a operação. |
| Fluxo de Erro [FE002] | Código inválido ou expirado: sistema informa o erro e cliente solicita novo código. |

## UC02 - Consultar Veículos

| Campo | Descrição |
|---|---|
| Identificação | UC02 - Consultar Veículos |
| Descrição breve | Permitir que o cliente visualize no mapa os veículos disponíveis, com localização, categoria e bateria. |
| Ator | Cliente |
| Fluxo principal | 1. Cliente acessa a tela principal; 2. sistema identifica localização; 3. consulta veículos disponíveis; 4. exibe no mapa; 5. cliente seleciona um veículo; 6. sistema exibe detalhes. |
| Fluxo Secundário [FS001] | Aplicação de filtros: cliente aplica filtros de tipo, distância ou bateria e o sistema atualiza os resultados. |
| Fluxo de Erro [FE001] | Sem veículos disponíveis: sistema informa indisponibilidade na região consultada. |
| Fluxo de Erro [FE002] | Falha de localização: sistema solicita nova permissão ou oferece busca manual. |

## UC03 - Reservar Veículo

| Campo | Descrição |
|---|---|
| Identificação | UC03 - Reservar Veículo |
| Descrição breve | Permitir que o cliente reserve um veículo disponível por tempo limitado antes do desbloqueio. |
| Ator | Cliente |
| Fluxo principal | 1. Cliente consulta veículos; 2. seleciona um veículo; 3. solicita reserva; 4. sistema valida disponibilidade; 5. altera estado para reservado; 6. registra prazo limite; 7. confirma reserva. |
| Fluxo Secundário [FS001] | Desbloqueio dentro do prazo: cliente desbloqueia o veículo antes do término da reserva e o sistema inicia a viagem. |
| Fluxo de Erro [FE001] | Veículo indisponível: sistema informa que o veículo já foi reservado ou desbloqueado por outro usuário. |
| Fluxo de Erro [FE002] | Expiração da reserva: sistema cancela automaticamente a reserva e devolve o veículo ao estado disponível. |

## UC04 - Desbloquear Veículo

| Campo | Descrição |
|---|---|
| Identificação | UC04 - Desbloquear Veículo |
| Descrição breve | Permitir que o cliente desbloqueie um veículo por meio de QR Code para iniciar a viagem. |
| Ator | Cliente |
| Fluxo principal | 1. Cliente seleciona desbloqueio; 2. lê QR Code; 3. sistema identifica o veículo; 4. valida disponibilidade ou reserva; 5. envia comando de desbloqueio; 6. altera estado para em uso; 7. inicia registro da viagem. |
| Fluxo Secundário [FS001] | Aplicação de limite de velocidade: sistema identifica entrada em zona restrita, aciona firmware e aplica limite eletrônico. |
| Fluxo de Erro [FE001] | QR Code inválido: sistema informa erro e cliente realiza nova tentativa. |
| Fluxo de Erro [FE002] | Falha no desbloqueio: veículo não responde ao comando e sistema informa falha temporária. |

## UC05 - Encerrar Viagem

| Campo | Descrição |
|---|---|
| Identificação | UC05 - Encerrar Viagem |
| Descrição breve | Permitir que o cliente finalize a viagem, valide o estacionamento e conclua a cobrança automaticamente. |
| Ator | Cliente |
| Fluxo principal | 1. Cliente encerra viagem; 2. sistema obtém GPS; 3. valida estacionamento; 4. registra horário final; 5. calcula valor; 6. envia cobrança ao sistema de pagamento; 7. registra transação; 8. atualiza estado do veículo; 9. exibe resumo. |
| Fluxo Secundário [FS001] | Crédito sustentável: sistema identifica devolução em área de alta demanda e concede crédito promocional ao cliente. |
| Fluxo de Erro [FE001] | Estacionamento fora da área permitida: sistema impede encerramento e solicita reposicionamento do veículo. |
| Fluxo de Erro [FE002] | Falha na validação da localização: sistema informa indisponibilidade temporária e tenta nova validação. |
| Fluxo de Erro [FE003] | Transação recusada: sistema registra a falha de pagamento e a pendência financeira. |

## UC06 - Solicitar Desconto Acadêmico

| Campo | Descrição |
|---|---|
| Identificação | UC06 - Solicitar Desconto Acadêmico |
| Descrição breve | Permitir que estudantes e professores solicitem habilitação do desconto acadêmico no sistema. |
| Ator | Cliente |
| Fluxo principal | 1. Cliente acessa área de benefícios; 2. seleciona desconto acadêmico; 3. informa dados e envia comprovante; 4. sistema valida informações; 5. registra solicitação; 6. marca cliente como elegível se aprovado. |
| Fluxo Secundário [FS001] | Solicitação pendente de análise: sistema registra a solicitação como pendente para avaliação posterior. |
| Fluxo de Erro [FE001] | Comprovante inválido: sistema informa erro e cliente envia nova documentação. |
| Fluxo de Erro [FE002] | Benefício já ativo: sistema informa que o desconto já está habilitado. |

## UC07 - Cadastrar Veículo

| Campo | Descrição |
|---|---|
| Identificação | UC07 - Cadastrar Veículo |
| Descrição breve | Permitir que o administrador registre novos veículos no sistema. |
| Ator | Administrador |
| Fluxo principal | 1. Administrador acessa módulo administrativo; 2. seleciona cadastro de veículo; 3. sistema exibe formulário; 4. administrador informa dados; 5. sistema valida; 6. registra veículo; 7. confirma cadastro. |
| Fluxo de Erro [FE001] | Identificador duplicado: sistema informa duplicidade e solicita correção. |
| Fluxo de Erro [FE002] | Dados obrigatórios inválidos: sistema informa inconsistência nos dados do veículo. |

## UC08 - Gerenciar Frota

| Campo | Descrição |
|---|---|
| Identificação | UC08 - Gerenciar Frota |
| Descrição breve | Permitir que o administrador acompanhe a frota por GPS, localização, bateria e estado operacional dos veículos. |
| Ator | Administrador |
| Fluxo principal | 1. Administrador acessa painel de frota; 2. sistema apresenta veículos em lista e mapa; 3. executa monitoramento; 4. exibe GPS, localização, bateria e status; 5. administrador consulta ou filtra; 6. sistema atualiza visualização. |
| Fluxo Secundário [FS001] | Identificação de criticidade: sistema identifica veículo com bateria abaixo de 10% ou defeito reportado, gera ordem de serviço e disponibiliza para a equipe operacional. |
| Fluxo de Erro [FE001] | Falha de telemetria: sistema informa indisponibilidade temporária dos dados de monitoramento. |

## UC09 - Gerenciar Tarifas

| Campo | Descrição |
|---|---|
| Identificação | UC09 - Gerenciar Tarifas |
| Descrição breve | Permitir que o administrador defina e atualize tarifas por município, tipo de veículo e pacote comercial. |
| Ator | Administrador |
| Fluxo principal | 1. Administrador acessa área de tarifas; 2. sistema exibe configurações atuais; 3. administrador seleciona município e tipo; 4. informa taxa e valor por minuto; 5. configura pacotes; 6. sistema valida; 7. salva configuração. |
| Fluxo Secundário [FS001] | Aplicação da melhor regra do pacote: sistema aplica a condição mais vantajosa ao cliente conforme regra definida. |
| Fluxo de Erro [FE001] | Valores inválidos: sistema informa inconsistência e solicita correção. |

## UC10 - Gerenciar Zonas

| Campo | Descrição |
|---|---|
| Identificação | UC10 - Gerenciar Zonas |
| Descrição breve | Permitir que o administrador defina e atualize zonas de estacionamento e circulação conforme as regras municipais aplicáveis. |
| Ator | Administrador |
| Fluxo principal | 1. Administrador acessa mapa administrativo; 2. sistema exibe zonas cadastradas; 3. administrador cria, edita ou remove zonas; 4. define tipo da zona; 5. sistema consulta regulamentações vigentes; 6. valida configuração geográfica; 7. salva configuração. |
| Fluxo Secundário [FS001] | Uso de regulamentações atualizadas: sistema aplica parâmetros normativos recebidos do regulamentador municipal. |
| Fluxo de Erro [FE001] | Geometria inválida: sistema informa erro e solicita ajuste. |
| Fluxo de Erro [FE002] | Conflito entre zonas: sistema impede gravação até a correção. |

## UC11 - Emitir Relatório Consolidado

| Campo | Descrição |
|---|---|
| Identificação | UC11 - Emitir Relatório Consolidado |
| Descrição breve | Permitir que o administrador gere relatórios gerenciais e operacionais sobre utilização, faturamento e comportamento da frota. |
| Ator | Administrador |
| Fluxo principal | 1. Administrador acessa módulo de relatórios; 2. seleciona tipo desejado; 3. sistema reúne dados; 4. processa informações; 5. gera relatório; 6. exibe resultado. |
| Fluxo Secundário [FS001] | Relatório por região: sistema consolida os dados por região e apresenta o resultado. |
| Fluxo Secundário [FS002] | Relatório de veículos parados: sistema gera listagem de veículos sem movimentação por período definido. |
| Fluxo de Erro [FE001] | Dados insuficientes: sistema informa impossibilidade de gerar o relatório. |

## UC12 - Atualizar Regulamentações

| Campo | Descrição |
|---|---|
| Identificação | UC12 - Atualizar Regulamentações |
| Descrição breve | Permitir que o sistema receba e registre regulamentações municipais aplicáveis à operação da micromobilidade urbana. |
| Ator | Regulamentador Municipal |
| Fluxo principal | 1. Regulamentador envia regulamentações; 2. sistema recebe dados normativos; 3. valida consistência; 4. registra regras vigentes; 5. disponibiliza parâmetros atualizados ao uso administrativo. |
| Fluxo Secundário [FS001] | Atualização parcial: sistema atualiza apenas o conjunto específico de regras alteradas. |
| Fluxo de Erro [FE001] | Dados normativos inválidos: sistema rejeita a atualização e informa a falha ao regulamentador. |

## UC13 - Monitorar Veículos

| Campo | Descrição |
|---|---|
| Identificação | UC13 - Monitorar Veículos |
| Descrição breve | Permitir que o sistema monitore os veículos para apoiar o gerenciamento da frota. |
| Ator | Administrador |
| Fluxo principal | 1. Sistema coleta dados de GPS, bateria e estado operacional; 2. consolida informações; 3. identifica posição e condição de cada veículo; 4. disponibiliza os dados monitorados para o gerenciamento da frota. |
| Fluxo Secundário [FS001] | Detecção de condição crítica: sistema identifica veículo com bateria abaixo de 10% ou defeito reportado e sinaliza criticidade. |
| Fluxo de Erro [FE001] | Falha de monitoramento: sistema registra indisponibilidade de GPS, bateria ou telemetria. |

## UC14 - Gerenciar Transação

| Campo | Descrição |
|---|---|
| Identificação | UC14 - Gerenciar Transação |
| Descrição breve | Permitir que o sistema processe a cobrança da viagem junto ao sistema de pagamento externo. |
| Ator | Sistema de Pagamento |
| Fluxo principal | 1. Sistema recebe solicitação de cobrança; 2. encaminha dados ao sistema de pagamento; 3. sistema externo valida a transação; 4. sistema recebe retorno; 5. registra resultado. |
| Fluxo de Erro [FE001] | Transação recusada: sistema registra recusa e sinaliza pendência financeira. |
| Fluxo de Erro [FE002] | Indisponibilidade do serviço externo: sistema registra falha temporária e permite nova tentativa posterior. |

## UC15 - Aplicar Limite de Velocidade

| Campo | Descrição |
|---|---|
| Identificação | UC15 - Aplicar Limite de Velocidade |
| Descrição breve | Permitir que o sistema reduza a velocidade do veículo em zonas com restrição de circulação. |
| Ator | Firmware do Veículo |
| Fluxo principal | 1. Sistema identifica entrada em zona com limitação; 2. envia parâmetro ao firmware; 3. firmware aplica limite; 4. sistema mantém restrição enquanto o veículo permanecer na área controlada. |
| Fluxo Secundário [FS001] | Retorno à velocidade normal: sistema identifica saída da zona restrita e remove a limitação. |
| Fluxo de Erro [FE001] | Falha de comunicação com firmware: sistema registra falha e mantém alerta operacional. |

## UC16 - Realizar Manutenção

| Campo | Descrição |
|---|---|
| Identificação | UC16 - Realizar Manutenção |
| Descrição breve | Permitir que a equipe operacional execute a ordem de serviço para recolher, corrigir e devolver veículos ao sistema. |
| Ator | Equipe Operacional |
| Fluxo principal | 1. Equipe operacional recebe a ordem de serviço; 2. localiza o veículo; 3. recolhe o veículo; 4. realiza manutenção ou correção; 5. devolve o veículo à operação quando aplicável; 6. sistema registra a conclusão e atualiza o estado do veículo. |
| Fluxo Secundário [FS001] | Recarga por bateria crítica: veículo é recolhido para recarga ou troca operacional. |
| Fluxo Secundário [FS002] | Correção de defeito reportado: equipe executa a correção ou encaminha o veículo para suporte técnico. |
| Fluxo de Erro [FE001] | Veículo não localizado: sistema registra inconsistência e mantém a ordem pendente. |
| Fluxo de Erro [FE002] | Manutenção não concluída: sistema registra a pendência e encaminha o veículo para tratamento posterior. |