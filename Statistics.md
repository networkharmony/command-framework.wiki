A partir da versão 1.2.0 todos os comandos suportam algumas estatísticas de suas execuções:

```kt
data class CommandStats(
  var executedCount: Int = 0,
  var failedCount: Int = 0,
  var successCount: Int = 0,
  var lastExecution: Long = 0,
  var lastFailure: Long = 0,
  var lastSuccess: Long = 0
)
```

### Estatísticas:
#### executedCount
Representa o número total de vezes que o comando foi executado. Esse contador é incrementado a cada execução, independentemente do resultado, permitindo que o sistema acompanhe o uso geral do comando.
#### failedCount
Contabiliza quantas vezes o comando falhou ao ser executado. Esse valor permite monitorar a frequência de falhas, auxiliando na avaliação da confiabilidade do comando.
#### successCount
Contabiliza o número de execuções bem-sucedidas do comando. Esse valor é útil para analisar a taxa de sucesso em relação ao número total de tentativas.
#### lastExecution
Guarda o timestamp (em milissegundos) da última vez que o comando foi executado. Esse valor permite calcular o tempo desde a última execução e é especialmente útil para monitoramento de uso ao longo do tempo.
#### lastFailure
Armazena o timestamp da última vez que o comando falhou ao ser executado. Essa informação permite acompanhar o intervalo entre falhas, ajudando a identificar potenciais problemas de execução.
#### lastSuccess
Armazena o timestamp da última execução bem-sucedida do comando. Esse dado permite avaliar o intervalo desde o último sucesso, o que pode ser útil em análises de estabilidade.
#### successRate
Calcula a taxa de sucesso das execuções do comando como uma porcentagem. Esse valor é derivado da divisão entre o número de sucessos e o total de execuções, multiplicado por 100. É especialmente útil para determinar a confiabilidade geral do comando em termos percentuais.
#### failureRate
Calcula a taxa de falhas das execuções do comando como uma porcentagem. É derivada pela divisão entre o número de falhas e o total de execuções, multiplicado por 100. Este valor fornece uma visão rápida da frequência de falhas.
#### failureToSuccessRatio
Retorna a proporção de falhas em relação a sucessos. Esse valor é obtido dividindo o número de falhas pelo número de sucessos, se houver algum sucesso registrado. Esse cálculo permite avaliar diretamente a relação entre falhas e sucessos, o que pode auxiliar na detecção de tendências problemáticas.
#### timeSinceLastExecution
Calcula a duração desde a última execução do comando até o momento atual. Se o comando nunca foi executado, retorna `Duration.ZERO`. Esse valor permite monitorar quanto tempo se passou desde o último uso do comando, útil para verificar inatividade.
#### timeSinceLastSuccess
Calcula a duração desde a última execução bem-sucedida do comando até o momento atual. Se o comando nunca teve sucesso, retorna `Duration.ZERO`. Essa informação ajuda a monitorar a estabilidade do comando ao longo do tempo.
#### timeSinceLastFailure
Calcula a duração desde a última falha do comando até o momento atual. Retorna `Duration.ZERO` se o comando nunca falhou. Esse valor permite avaliar quanto tempo se passou desde a última ocorrência de falha.
#### averageExecutionInterval(firstExecution: Long)
Calcula o intervalo médio entre as execuções do comando. Para ser significativo, o comando precisa ter sido executado pelo menos duas vezes. Se o número de execuções for inferior a duas, retorna `Duration.ZERO.` Esse cálculo ajuda a monitorar a regularidade do uso do comando ao longo do tempo.
#### executionFrequency(period: Long)
Calcula a frequência de execução do comando em relação a um período especificado em segundos. O valor retornado é o número de execuções por segundo, sendo 0.0 caso o período seja indefinido ou igual a zero. Esse método é útil para observar a taxa de uso do comando ao longo de um tempo específico.












