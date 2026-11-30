# evotech12 2026.11.30

Placa: evotech12 · Canal: desenvolvimento · Data: 2026-11-30 · Build: 2b0eaaba

> Prévia: notas de uma build de desenvolvimento, ainda não publicadas como versão estável.

## Novidades

- **Bomba de direção do Sandero por velocidade e menu Acessórios CAN**
  A bomba de direção eletro-hidráulica do Sandero agora segue uma curva de 5 pontos por velocidade (mais
  assistência em manobra, menos na estrada). Sem sinal de velocidade, a ECU usa o primeiro ponto da curva.
  A bomba e a emulação de painel saíram do diálogo CAN Bus para o novo grupo "Acessórios CAN" no menu CAN-bus.
  Mapas antigos continuam mandando o mesmo valor fixo de antes até a curva ser ajustada.
  - Mapa: campos novos com valor padrão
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

## Melhorias

- **Dados da evoNet na tela logo ao ligar a chave**
  Com a ECU em positivo permanente, a cada chave ela esperava 2,5 s escutando o barramento antes de mandar os
  dados da evoNet, e a WideLink/OBDLink ficava esse tempo sem dados. Agora a escuta completa só acontece na
  primeira chave depois de a ECU ser energizada (ou ao voltar do modo Fixo). Nas chaves seguintes a ECU usa na hora
  o bloco de IDs já validado e, durante os mesmos 2,5 s, um único quadro de outro módulo nesse bloco já faz a troca,
  como a escuta faria.

## Correções

- **evoNet sem rajada na CAN quando um display assina os canais**
  Ao receber a assinatura de um display (WideLink), a ECU mandava a descrição de todos os canais de uma vez
  (até ~50 quadros seguidos), ocupando o barramento por alguns milissegundos e fazendo outros módulos do carro
  perderem mensagens. Agora esses quadros saem espaçados, no máximo 2 a cada 5 ms.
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

## Mudanças calculadas no mapa

- Tabelas com forma alterada (1): `unusedTpsTimingCorrPad`
- Campos novos (6): `immoCrc`, `immoFlags`, `immoPairKey`, `immoPinHash`, `immoPukHash`, `immoReserved`
- Os canais de telemetria mudaram de posição: use o INI que acompanha esta versão.

Versão do layout da configuração: 261111
