# evotech12 2026.11.29

Placa: evotech12 · Canal: desenvolvimento · Data: 2026-11-29 · Build: 2bf02caf

> Prévia: notas de uma build de desenvolvimento, ainda não publicadas como versão estável.

## Novidades

- **Bomba de direção do Sandero por velocidade e menu Acessórios CAN**
  A bomba de direção eletro-hidráulica do Sandero agora segue uma curva de 5 pontos por velocidade (mais
  assistência em manobra, menos na estrada). Sem sinal de velocidade, a ECU usa o primeiro ponto da curva.
  A bomba e a emulação de painel saíram do diálogo CAN Bus para o novo grupo "Acessórios CAN" no menu CAN-bus.
  Mapas antigos continuam mandando o mesmo valor fixo de antes até a curva ser ajustada.
  - Mapa: campos novos com valor padrão

## Melhorias

- **Dados da evoNet na tela logo ao ligar a chave**
  Com a ECU em positivo permanente, a cada chave ela esperava 2,5 s escutando o barramento antes de mandar os
  dados da evoNet, e a WideLink/OBDLink ficava esse tempo sem dados. Agora a escuta completa só acontece na
  primeira chave depois de a ECU ser energizada (ou ao voltar do modo Fixo). Nas chaves seguintes a ECU usa na hora
  o bloco de IDs já validado e, durante os mesmos 2,5 s, um único quadro de outro módulo nesse bloco já faz a troca,
  como a escuta faria.

## Mudanças calculadas no mapa

- Tabelas com forma alterada (1): `unusedTpsTimingCorrPad`
- Campos novos (2): `sanderoPumpSpeedBins`, `sanderoPumpSpeedValues`

Versão do layout da configuração: 261111
