# evotech12 2027.01.01

Placa: evotech12 · Canal: desenvolvimento · Data: 2027-01-01 · Build: 64eaca0f

> Prévia: notas de uma build de desenvolvimento, ainda não publicadas como versão estável.

> Atenção: há itens do seu mapa para revisar depois de atualizar.

## Novidades

- **Escolha CAN1 ou CAN2 para evoNet, painel, bomba e TunerStudio**
  Nas placas com duas redes CAN, evoNet, TunerStudio por CAN, emulação de painel, bomba de direção do
  Sandero e estado da placa ganham um campo para escolher CAN1 ou CAN2. De fábrica tudo continua na
  CAN1. evoNet e TunerStudio por CAN só trocam depois de desligar e ligar a ECU. Corrige também a
  evoTech 4, que parava em erro crítico se o broadcast Evotech estivesse marcado para a CAN2, que ela não
  tem: agora ele sai pela CAN1.
  - Mapa: revisar no seu mapa
  - Campos: `evoNetOnSecondBus`, `tsCanOnSecondBus`, `dashOnSecondBus`, `sanderoPumpOnSecondBus`, `boardStateOnSecondBus`
  - O que fazer: Só para quem usa o painel AiM na CAN2: marque CAN2 no campo novo CAN do painel. Nos outros casos nada muda.
- **Opção para fios invertidos no motor da borboleta eletrônica**
  Se a borboleta fecha quando deveria abrir na calibração automática, não precisa mais trocar os fios. Em
  Motor e Faixa do ETB, mude "Fios do motor do ETB" para Invertido, grave e reinicie a ECU. Depois, faça a
  calibração automática de novo. Vale para o controle, a calibração e o autoacerto. Mapas atuais não mudam.
  - Mapa: campos novos com valor padrão
  - Campos: `etb1WiresInverted`, `etb2WiresInverted`
- **Opção de pedal do acelerador com uma pista só**
  Para pedal sem a segunda pista, ou com ela queimada: em Sensores, no pedal, mude "Pistas do sensor do
  pedal" para Uma só, grave e reinicie a ECU. Com uma pista há mais risco: se o pedal travar e não houver
  sinal de freio, a ECU não percebe. O pedal precisa aparecer solto depois de ligar a chave, e frear por
  1 segundo com o pedal parado corta a aceleração, com o carro parado ou andando. Se o pedal já aparecer
  acima de 80% ao ligar a chave, fica em zero até ligar de novo. A borboleta continua precisando das duas
  pistas. Mapas atuais não mudam.
  - Mapa: campos novos com valor padrão
  - Campos: `singleTrackPps`, `singleTrackTps1`, `singleTrackTps2`
- **WideLink e OBDLink juntas na mesma evoNet, sem uma atrapalhar a outra**
  A ECU passa a falar a evoNet 1.6: cada aparelho ligado na evoNet (WideLink, OBDLink e outros) se
  identifica e a ECU guarda o que cada um pediu para ler. Ela transmite a soma dos pedidos de quem
  está ligado, sem repetir canais em comum, e um aparelho que sai ou é desligado deixa de levar embora
  os canais que o outro usa. Antes, o último aparelho a pedir dados trocava o que o outro recebia, e
  os dois ficavam brigando. Aparelhos antigos (evoNet 1.5) continuam funcionando como antes, mas
  dois aparelhos antigos juntos ainda brigam: para usar os dois ao mesmo tempo, atualize pelo menos
  um deles para a versão com evoNet 1.6. O comando evonetstat passa a listar os aparelhos conectados.
- **Shift light da WideLink ajustado no Manager**
  Em Barramento CAN, junto da evoNet, dá para ligar o shift light da WideLink e escolher o giro. A mudança
  vale na hora. Precisa de uma WideLink com a versão que entende esse ajuste; as anteriores continuam como
  estão. Vem desligado. O alerta de velocidade é ajustado na própria WideLink.
  - Mapa: revisar no seu mapa
  - Campos: `evoNetShiftLightEnabled`, `evoNetShiftLightRpm`
  - O que fazer: Num mapa salvo antes desta versão, confira o giro antes de ligar o shift light: o campo pode mostrar qualquer número.
- **Fase do motor aprendida pela própria ECU**
  A ECU pode descobrir sozinha qual volta do virabrequim é qual, com ou sem sensor de fase. Em marcha lenta ela corta um injetor por cerca de dois segundos, observa a rotação e repete com outro cilindro. Motores de 3 e 5 cilindros com uma bobina por cilindro partem sem fase, aprendem e passam para sequencial. Roda simétrica precisa do sensor de fase. Vem desligada, em Manual.
  - Mapa: campos novos com valor padrão
  - Campos: `phaseLearnMode`, `phaseLearnMinClt`
- **Ventoinhas com A/C pela temperatura do ar, sem precisar de PWM**
  Com o ar-condicionado ligado, cada ventoinha comum (liga/desliga) pode ter a sua temperatura do ar para entrar: por exemplo, a 1 acima de 20 °C e a 2 só acima de 32 °C. Você escolhe o sensor (temperatura ambiente ou do ar de admissão) e, se ele falhar, as ventoinhas ligam.
  Quem tem sensor de pressão do A/C também pode definir uma pressão que liga as ventoinhas habilitadas com o A/C, mesmo com ar frio ou com o compressor já cortado.
  As telas foram organizadas: a tela Controle do Ventilador mostra as duas ventoinhas e a proteção térmica, e tudo o que depende do A/C fica em Ventiladores com A/C. As opções novas vêm desligadas.
  - Mapa: campos novos com valor padrão
  - Campos: `fanAcByAirTempEnable`, `fan1AcOnAirTemp`, `fan2AcOnAirTemp`, `fanAcPressureOn`
- **Modo distribuidor para motor com o sensor dentro do distribuidor**
  Novo modo para motor cujo único sensor de posição fica dentro do distribuidor (Hall ou indutivo), sem roda no virabrequim, como o VW AP com Magneti Marelli 1AVB/1AVP. A ECU usa uma borda de cada janela, a que fica no mesmo ângulo em todas, com bobina única e injeção sempre simultânea. A tela Sincronismo mostra se o modo está em uso e por quê, e limita o avanço ao que o rotor e a tampa aguentam. Vem desligado.
  - Mapa: campos novos com valor padrão
  - Campos: `distributorMode`, `distributorSignal`, `distributorEdge`, `distributorEdgeAngle`, `distributorMaxAdvance`, `distributorMaxRetard`

## Melhorias

- **Bomba do Sandero com botão de programação**
  A bomba de direção do Sandero recebe o tempo todo as três mensagens de que precisa (0x1F6, 0x2C6 e 0x0C6). A
  versão de testes de 19/12/2026 (ea09d610) não mandava a 0x2C6; quem a instalou deve atualizar. A
  sessão de diagnóstico, que ficava o tempo todo na rede, virou o botão Programar bomba, usado com a
  ignição ligada e o motor parado, com o resultado na tela. Em mapas novos a curva da bomba vem com 55 em
  todas as velocidades; um mapa já salvo mantém a curva que tem.
  - Mapa: campos novos com valor padrão
  - Campos: `sanderoPumpSpeedValues`
- **Menus da CAN por rede, com só escuta na primeira tela**
  O menu CAN começa por Redes CAN: cada rede com o modo, a velocidade, o modo em uso agora e quem a
  usa. Só escuta deixa a ECU apenas receber naquela rede, para ligá-la à rede original do carro. A tela
  mostra o que para de funcionar; o modo novo só vale depois de reiniciar a ECU. Uma rede em só escuta
  não tenta mais enviar, e a ECU conta por rede os envios barrados. Funções e redes e Avançado da CAN
  reúnem o restante. As calibrações gravadas na ECU continuam como estavam.
- **Autoajuste do PID da borboleta termina sozinho e confere o resultado**
  O autoajuste da borboleta eletrônica foi refeito: mede a mola, ajusta, testa a resposta e termina
  sozinho em até 30 segundos. Os ganhos só vão para o mapa se passarem no teste; se falhar, os antigos
  ficam e a tela diz o motivo. Nada é gravado na ECU sem você mandar. Os ganhos valem para as duas
  borboletas, mas o teste é feito só na primeira.
- **Tela de Fase do motor e modo em uso nos menus**
  A tela de Sincronismo traz a volta do virabrequim do sensor de fase e o motivo quando a fase não está confirmada. As telas de ignição e injeção mostram o modo que a ECU está usando de verdade. As telas de roda fônica seguem a ordem de configuração, e os campos de came por MAP ficaram junto das entradas de came.
- **Tela única de Sincronismo, no lugar das telas de roda fônica**
  Em Configuração há agora as telas Sincronismo e Sincronismo avançado. Elas substituem Roda Fônica, Fase do Motor, Configurações Avançadas da Roda Fônica e Distribuidor. A tela mostra o estado da ECU, segue os passos na ordem e pede só o que o seu motor precisa. Os valores do mapa não mudam.
  - Mapa: convertido automaticamente
  - Campos: `syncLayout`, `distributorMode`

## Correções

- **CAN sem resposta não repete mais pacotes velhos**
  Quando ninguém confirmava os pacotes numa rede CAN (fio invertido, aberto ou aparelho desligado), a ECU
  repetia sem parar os primeiros que tentou mandar, até ser reiniciada. A bomba do Sandero, por exemplo,
  podia seguir com "motor desligado". Agora ela descarta os antigos e tenta os atuais. A ligação ruim ainda
  precisa ser corrigida: olhe o contador de erros da CAN.
- **Recepção do CAN não perde mais mensagens durante o cálculo do motor**
  A ECU podia perder mensagens do CAN enquanto calculava injeção e ignição. No ajuste pela OBDLink, isso causava pausas de cerca de 1 segundo e falhas ao enviar tabelas. Agora a recepção funciona mesmo durante o cálculo.
- **Limite de dwell não deixa mais cilindro sem centelha após disparar**
  Quando o limite de dwell disparava, a ECU liberava o combustível de volta com o motor parado, mas a
  bobina continuava desligada até reiniciar a ECU, e o motor voltava falhando. Agora a bobina é
  liberada junto. A variação normal do tempo de carga, até 20% acima do limite, não dispara mais a
  proteção, e um excesso isolado encerra só aquela carga. Excessos repetidos seguem desligando a
  bobina e cortando o combustível. A tela mostra qual bobina passou do limite. Como a carga pode
  chegar a 20% acima do valor configurado, confira se a bobina e o driver aceitam essa folga.
- **Calibração da borboleta recusa motor com fios invertidos**
  Com os fios do motor trocados, a calibração automática aceitava e passava a tratar a borboleta aberta como
  fechada. Agora ela confere onde a borboleta repousa, recusa e mantém a calibração antiga. Também: gravar na
  ECU não gera mais falso travamento da borboleta.
- **Faísca perdida não aparece mais como falha da ECU na WideLink**
  Uma faísca perdida ou uma bobina com carga a mais ou a menos fazia a WideLink mostrar alerta de falha
  da ECU. Esses eventos não vão mais para o mostrador. A ECU continua registrando, e as proteções do
  motor continuam alertando.
- **Ventoinha PWM com A/C: sensor de ar com falha não reduz mais a ventilação**
  Com o A/C ligado e o sensor de temperatura do ar com falha ou não instalado, a ventoinha 1 em modo PWM assumia 25 °C e podia girar devagar num dia quente. Agora usa o ponto mais quente da curva de duty mínimo do A/C. Se ela passar a girar mais forte com o A/C ligado, confira se o sensor escolhido na tela Ventiladores com A/C existe no carro.
- **Correções na configuração de roda fônica e came**
  Mudar os intervalos do came agora vale sem reiniciar a ECU. O aviso de came sem sinal passa a aparecer também em rodas simétricas e em motores com sensor só no comando de escape, que agora podem ser configurados na tela. Roda de 6 dentes simétrica só dispara depois de ler o came. Trocar o número de cilindros ou a ordem de ignição vale ao gravar com o motor parado, sem religar a ECU. Motor de cilindros ímpares em centelha perdida não aparece mais como sequencial.
  - Mapa: revisar no seu mapa
  - O que fazer: Se usa roda de 6 dentes simétrica no virabrequim, confira se o sensor de fase está configurado, pois sem ele o motor não dispara mais.
- **Troca da leitura do motor só vale com o motor parado**
  Trocar a leitura do motor, o modo distribuidor ou a volta do sensor de fase com o motor girando não muda mais o ponto e a injeção na hora: a ECU guarda a escolha e só a aplica depois de gravada (Burn) e com o motor parado. A escolha feita na tela não se perde mais na gravação seguinte, e a leitura acompanha o sensor de fase ligado pelo assistente. Roda personalizada sem dente faltando passa a gerar um aviso, porque não há como saber a posição do motor. Quem passa de uma versão de desenvolvimento para a de cliente mantém o modo distribuidor e a fase aprendida.
- **Segunda ventoinha do A/C não liga mais abaixo da temperatura escolhida**
  Com as ventoinhas do A/C pela temperatura do ar, a segunda podia ligar junto com a primeira com o ar
  até 3 °C abaixo do valor dela. Acontecia ao ligar a ECU, depois de uma leitura inválida do sensor ou
  quando o ar tinha esquentado com o A/C desligado. Agora ela só liga acima do valor escolhido, e a folga
  de 3 °C vale apenas para desligar.

## Segurança

- **Borboleta eletrônica desliga se a segunda pista for retirada com a ECU ligada**
  Antes, um mapa gravado sem a segunda pista da borboleta com a ECU ligada continuava acionando a borboleta
  até reiniciar. Agora ela é desligada na hora. A mensagem de erro também passou a dizer que falta a
  segunda pista.

Versão do layout da configuração: 261111
