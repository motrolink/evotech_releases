# evotech12 2026.12.13

Placa: evotech12 · Canal: desenvolvimento · Data: 2026-12-13 · Build: a6671e61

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
- **Ventoinhas com A/C pela temperatura do ar, sem precisar de PWM**
  Com o ar-condicionado ligado, cada ventoinha comum (liga/desliga) pode ter a sua temperatura do ar para entrar: por exemplo, a 1 acima de 20 °C e a 2 só acima de 32 °C. Você escolhe o sensor (temperatura ambiente ou do ar de admissão) e, se ele falhar, as ventoinhas ligam.
  Quem tem sensor de pressão do A/C também pode definir uma pressão que liga as ventoinhas habilitadas com o A/C, mesmo com ar frio ou com o compressor já cortado.
  As telas foram organizadas: a tela Controle do Ventilador mostra as duas ventoinhas e a proteção térmica, e tudo o que depende do A/C fica em Ventiladores com A/C. As opções novas vêm desligadas.
  - Mapa: campos novos com valor padrão
  - Campos: `fanAcByAirTempEnable`, `fan1AcOnAirTemp`, `fan2AcOnAirTemp`, `fanAcPressureOn`

## Correções

- **Ventoinha PWM com A/C: sensor de ar com falha não reduz mais a ventilação**
  Com o A/C ligado e o sensor de temperatura do ar com falha ou não instalado, a ventoinha 1 em modo PWM assumia 25 °C e podia girar devagar num dia quente. Agora usa o ponto mais quente da curva de duty mínimo do A/C. Se ela passar a girar mais forte com o A/C ligado, confira se o sensor escolhido na tela Ventiladores com A/C existe no carro.

## Mudanças calculadas no mapa

- Campos novos (4): `fan1AcOnAirTemp`, `fan2AcOnAirTemp`, `fanAcByAirTempEnable`, `fanAcPressureOn`

Versão do layout da configuração: 261111
