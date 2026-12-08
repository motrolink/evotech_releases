# evotech12 2026.12.08

Placa: evotech12 · Canal: desenvolvimento · Data: 2026-12-08 · Build: b0e484b6

> Prévia: notas de uma build de desenvolvimento, ainda não publicadas como versão estável.

> Atenção: há itens do seu mapa para revisar depois de atualizar.

## Novidades

- **Bomba de direção do Sandero por velocidade e menu Acessórios CAN**
  A bomba de direção eletro-hidráulica do Sandero agora segue uma curva de 5 pontos por velocidade (mais
  assistência em manobra, menos na estrada). Sem sinal de velocidade, a ECU usa o primeiro ponto da curva.
  A bomba e a emulação de painel saíram do diálogo CAN Bus para o novo grupo "Acessórios CAN" no menu CAN-bus.
  Mapas antigos continuam mandando o mesmo valor fixo de antes até a curva ser ajustada.
  - Mapa: campos novos com valor padrão
- **FORScan reconhece Ford com evoTech (Ka, Fiesta) pela identidade do PCM original**
  Em Ford com a evoTech no lugar do módulo original, o FORScan não identificava o carro e por isso não
  acessava nenhum outro módulo (painel, RKE, BCM). Agora a ECU pode se apresentar no diagnóstico com o
  part number do PCM de fábrica (ex.: AS55-12A650-AC no Ka 1.0 flex): o FORScan identifica o carro e
  passa a ler e configurar os demais módulos. Liga em CAN Bus, "Ford diagnostic identity (FORScan)",
  digitando o part number da etiqueta do módulo original. Desligado, nada muda. Só em build de desenvolvimento.
  - Mapa: campos novos com valor padrão
  - Campos: `fordDiagIdentity`, `fordPcmPartNumber`
  - Para o preparador
- **Imobilizador com senha pelos botões da WideLink**
  A ECU agora pode bloquear o carro com uma senha de 4 toques (curto ou longo nos 3 botões da WideLink).
  Bloqueado, o carro não dá partida (nem pela chave, nem pelo botão), sem injeção e sem ignição, e a bomba de
  combustível não faz o priming. O bloqueio só é feito pelo motorista, com o carro parado, e continua mesmo
  desligando a bateria. Um reset da ECU com o motor girando nunca desliga o motor. Com a senha cadastrada, desligar o
  modo manobrista também pede a senha. A senha é cadastrada pela WideLink, que mostra uma vez o PUK de 8 dígitos;
  o PUK libera o carro, remove a senha ou separa o pareamento pelo MotroLink Manager. Se os dados do imobilizador
  ficarem inválidos o carro é liberado. Quem não cadastra senha não percebe nenhuma mudança.
  - Mapa: campos novos com valor padrão
  - Campos: `immoPinHash`, `immoPukHash`, `immoPairKey`, `immoFlags`, `immoReserved`, `immoCrc`
- **Simulação de RPM na bancada para ver as bobinas trabalhando**
  Em versões de desenvolvimento, o menu Controlador ganhou "Simulação de RPM na
  bancada": a ECU gera sozinha o sinal de rotação e passa a acionar bobinas e
  injetores como se o motor girasse, com indicadores das 12 bobinas. É recusada com o
  motor funcionando. Use só na bancada, sem pressão de combustível.
  - Para o preparador

## Melhorias

- **Dados da evoNet na tela logo ao ligar a chave**
  Com a ECU em positivo permanente, a cada chave ela esperava 2,5 s escutando o barramento antes de mandar os
  dados da evoNet, e a WideLink/OBDLink ficava esse tempo sem dados. Agora a escuta completa só acontece na
  primeira chave depois de a ECU ser energizada (ou ao voltar do modo Fixo). Nas chaves seguintes a ECU usa na hora
  o bloco de IDs já validado e, durante os mesmos 2,5 s, um único quadro de outro módulo nesse bloco já faz a troca,
  como a escuta faria.
- **evoNet mais robusta quando a ECU ou o painel reiniciam (valores, conexão e alertas)**
  A ECU passa a anunciar a sessão (um identificador de boot e a geração do plano de canais) e a repetir o mapa
  dos canais continuamente, então um painel que reinicia, ou um quadro que se perde na negociação, volta a mostrar
  os valores em instantes em vez de ficar com "--". Quando a ECU já validou o bloco de endereços CAN daquele carro, ela
  o guarda e, na partida seguinte, libera os dados na hora, sem esperar a escuta de 2,5 s.
  Os alertas de falha refletem o estado real: uma falha só conta como ativa se disparou nos últimos 0,3 s (antes ficava
  10 s por um único disparo), e os avisos de dentes do sensor de rotação aparecem como "Sensor RPM" em vez de "Falha ECU".
  Respostas a pedidos do painel não travam mais a recepção da CAN, e há um comando de console novo, evonetstat, para
  diagnóstico. O painel precisa da versão correspondente da WideLink para aproveitar tudo; a antiga continua funcionando.
  - Mapa: campos novos com valor padrão
  - Campos: `evoNetStoreMagic`, `evoNetStoreVersion`, `evoNetStoreDataBase`, `evoNetStoreTsRx`, `evoNetStoreTsTx`, `evoNetStoreCrc`
- **Histórico de proteções mostra o motivo do corte**
  Cada entrada do histórico de proteções agora mostra por que a ECU estava cortando
  injeção ou ignição naquele momento (por exemplo, ignição desligada ou sem
  sincronismo). Antes aparecia só que havia corte, o que fazia parecer que a proteção
  da entrada tinha cortado. Entradas antigas aparecem sem motivo.
- **Chave para desligar sobrepressão, óleo e duty dos injetores**
  As proteções de sobrepressão no coletor, pressão de óleo alta, pressão de óleo após
  a partida e duty dos injetores ganharam o campo "Proteção" (Habilitado/Desabilitado),
  que antes não aparecia. Mapas existentes continuam como estavam. Em mapa novo a
  proteção de sobrepressão vem desligada: em motor turbo, habilite e confira o limite.
  - Mapa: campos novos com valor padrão
  - Campos: `epBoostOff`, `epOilHighOff`, `epOilStartupOff`, `epDutyOff`

## Correções

- **Bomba de direção do Sandero não entra mais em emergência na partida rápida**
  A ECU passou a conversar com a bomba eletro-hidráulica do Sandero exatamente como o controlador de bomba
  da MotroLink: fala com a bomba assim que ela acorda, mesmo antes de a ignição ser detectada, faz a
  sequência de partida no lugar do corte em 450 rpm e mantém a sessão de diagnóstico com a bomba.
  O valor da curva de assistência agora segue a escala do controlador (0 a 255, como o potenciômetro dele):
  confira a assistência no volante depois de atualizar.
  - Mapa: revisar no seu mapa
  - Campos: `sanderoPumpSpeedValues`, `sanderoPumpSpeed`
  - O que fazer: Conferir a assistência da direção; se mudou, reajustar a curva da bomba (0 = mínimo, 255 = máximo, como o potenciômetro do controlador).
- **Painel evoNet conecta na hora ao ligar a chave**
  Ao ligar a chave com a ECU já alimentada, a ECU perdia o primeiro pedido de assinatura do painel (o
  FIFO de recepção do CAN tem só 3 quadros e estourava enquanto a ECU iniciava tudo ao mesmo tempo), e
  o painel só conectava depois de alguns segundos de tentativas. Agora uma thread curta de alta
  prioridade guarda os quadros numa fila maior antes do processamento, sem mexer no tempo do controle do
  motor. Os comandos `caninfo` e `evonetstat` passam a mostrar as perdas de recepção do CAN.
- **evoNet conecta rápido e sem piscar ao ligar a chave**
  Com a ECU sempre alimentada e o display ligando junto com a chave, a conexão levava alguns segundos e os
  valores piscavam. Agora, em "Manter" nas transmissões com a ignição desligada, a ECU escolhe o endereço no
  boot (não na primeira chave) e a chave não interrompe mais os dados; um quadro isolado de outro módulo
  acordando com a chave não troca mais o endereço; um barramento CAN sem nenhum outro nó confirmando não
  trava mais a transmissão por 100 ms por quadro; e a queda de tensão da partida não corta a evoNet no
  modo "Parar".
- **evoNet sem rajada na CAN quando um display assina os canais**
  Ao receber a assinatura de um display (WideLink), a ECU mandava a descrição de todos os canais de uma vez
  (até ~50 quadros seguidos), ocupando o barramento por alguns milissegundos e fazendo outros módulos do carro
  perderem mensagens. Agora esses quadros saem espaçados, no máximo 2 a cada 5 ms.
- **evoNet fecha o layout do painel mais rápido ao ligar a chave**
  Ao ligar a chave, o painel evoNet às vezes demorava vários segundos para mostrar todos os valores e
  repetia o pedido de assinatura. A ECU agora responde ao pedido antes de enviar o layout dos canais,
  nunca descarta um pedido de assinatura porque a fila de respostas está cheia e não deixa um envio
  atrasado de outro quadro descartar as respostas na partida.
- **Painel evoNet completa a conexão mais rápido ao ligar a chave**
  Ao ligar a chave, os outros módulos do carro que ligam junto causavam erros curtos no CAN e a ECU
  descartava na primeira tentativa as respostas que o driver recusava, inclusive o layout dos canais.
  O painel então esperava alguns segundos para completar a tela. Agora a ECU tenta de novo por até
  ~300 ms sem segurar o resto da comunicação, e o `evonetstat` mostra as tentativas e as perdas.
- **Entradas digitais do Lua respeitam pull-up e modo invertido**
  As entradas digitais auxiliares do Lua (getAuxDigital) ignoravam o modo escolhido no TunerStudio: o pino
  não recebia o pull-up/pull-down (com os modos invertidos chegava a ficar configurado como saída) e a leitura
  não era invertida. Agora o pino é configurado com o pull escolhido e os modos INVERTED invertem a leitura.
  Scripts que já compensavam a inversão à mão precisam ser revistos.
  - Para o preparador
- **Manobrista aceita com o carro parado e sensor de velocidade por pulsos**
  Com sensor de velocidade por pulsos, o carro parado não gera pulsos e o sensor ficava "sem leitura". O modo
  manobrista exigia leitura válida e recusava sempre com "pare o carro". Agora "parado" usa o mesmo critério da
  trava de launch: sem pulsos depois de velocidade baixa é parado; sem pulsos depois de velocidade alta (fio
  rompido andando) continua recusando.
- **Teste de atuadores volta a pulsar as bobinas**
  No teste de atuadores, as saídas de ignição não pulsavam em nenhuma bobina, enquanto
  injetores e demais saídas funcionavam. O pulso agora chega à saída e continua
  limitado pelo tempo máximo de carga da bobina.

Versão do layout da configuração: 261111
