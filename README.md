# IOT system — BLE Minew

Função AWS Lambda em Python que recebe leituras de um gateway BLE da Minew, filtra os crachás com acelerômetro (identificados pelo código `A103` no `rawData`) e grava os dados no Amazon DynamoDB, com um alerta simples de possível queda.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/fall-dark.svg">
  <img src="docs/images/fall-light.svg" width="560" alt="Curva de aceleração que cai abaixo do limiar e depois sobe com o impacto">
</picture>

O desenho ilustra a regra do alerta: a aceleração cai abaixo do limiar e o impacto vem logo depois. Não são dados medidos.

**Status:** protótipo, mantido como arquivo. Não há desenvolvimento ativo.

#vitrinedev

## Como funciona

`lambda_function.py` expõe `lambda_handler(event, context)`. O `event` é a lista de dispositivos enviada pelo gateway (campos `mac`, `timestamp`, `rssi`, `rawData`). Para cada crachá:

- decodifica bateria e aceleração nos eixos X, Y e Z a partir do `rawData` hexadecimal;
- grava a leitura na tabela DynamoDB `device_log`;
- se o vetor resultante da aceleração ficar abaixo de 0,5, grava um registro na tabela `fall_log` (possível queda).

A função `out_of_range` (atualizar `device_status` para online/offline) existe, mas está desativada no handler para não exceder os limites de leitura/escrita do DynamoDB.

## Como implantar

1. Crie as tabelas DynamoDB `device_log`, `fall_log` e `device_status` (a última com chave de partição `mac`).
2. Crie uma função Lambda em Python com o conteúdo de `lambda_function.py` (o `boto3` já vem no runtime da AWS) e dê ao seu papel de execução permissão de `PutItem`/`Query` nessas tabelas.
3. Configure o gateway Minew para enviar as leituras à função (por exemplo, via API Gateway).

## Limitações conhecidas

- `sqrt` é usado sem `from math import sqrt`, e `x^2` em Python é XOR, não potência; o cálculo do vetor resultante precisa ser corrigido (`math.sqrt(x**2 + y**2 + z**2)`) antes de uso real.
- O fuso horário é ajustado com um deslocamento fixo de −3 h (`time.time() - 10800`).
