# evotech12 2026.12.08

Placa: evotech12 · Canal: desenvolvimento · Data: 2026-12-08 · Build: e170f6fd

> Prévia: notas de uma build de desenvolvimento, ainda não publicadas como versão estável.

## Novidades

- **WideLink e OBDLink juntas na mesma evoNet, sem uma atrapalhar a outra**
  A ECU passa a falar a evoNet 1.6: cada aparelho ligado na evoNet (WideLink, OBDLink e outros) se
  identifica e a ECU guarda o que cada um pediu para ler. Ela transmite a soma dos pedidos de quem
  está ligado, sem repetir canais em comum, e um aparelho que sai ou é desligado deixa de levar embora
  os canais que o outro usa. Antes, o último aparelho a pedir dados trocava o que o outro recebia, e
  os dois ficavam brigando. Aparelhos antigos (evoNet 1.5) continuam funcionando como antes, mas
  dois aparelhos antigos juntos ainda brigam: para usar os dois ao mesmo tempo, atualize pelo menos
  um deles para a versão com evoNet 1.6. O comando evonetstat passa a listar os aparelhos conectados.

Versão do layout da configuração: 261111
