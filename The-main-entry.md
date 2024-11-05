Nesta seção, explicaremos os principais pontos de toda a framework:

## Tipos de comandos
Os comandos são separados principalmente por dois tipos de classificações:
- `Simples`: Comandos que são focados diretamente na execução do código, sem nenhuma configuração ou subcomando extra.
- `Complexos`: Comandos que permitem uma maior variedade de configuração, incluindo subcomandos.

### Comandos simples
A criação dos comandos simples é feita pela função `Command`:
```kt
Command("example|examples") {
  msg("§aHello, ${player.name}!")
}
```

Como podemos ver, a execução do comando já é definida assim que criamos ela.

### Comandos complexos
A criação dos comandos complexos é feita pela função `ComplexCommand`:
```kt
ComplexCommand("example|examples") {
  // a execução do comando
  performs {
    msg("§aHello, ${player.name}!")
  }
    
  // permite uma maior customização do comando ao todo
  permissionMessage = "§cYou do not have permission to execute this command."
}
```

### Sub-comandos:
Para se ter suporte à sub-comandos é necessário usarmos os comandos complexos:
```kt
ComplexCommand("example|examples") {
  // a execução do comando
  performs {
    msg("§aHello, ${player.name}!")
  }
  
  // comando simples como sub-comando
  sub("test") {
    // executado com /example test
  }

  complex("test2") {
    performs {
      // executado com /example test2
    }
    
    sub("test3") {
      // executado com /example test2 test3
    }
  }
}
```

### Entendendo as funções de criação de comandos
Como vimos, `Command` cria comandos simples, `ComplexCommand` cria comandos complexos, portanto há outros parâmetros adicionais na criação:

```kt
fun Command(
  name: String,
  sender: Sender = Sender.ALL,
  permission: String? = null,
  usage: String? = null,
  max: Int = -1,
  completer: Completer? = null,
  helpPermission: String? = null,
  exceptionHandler: CommandExceptionHandler? = null,
  cooldown: Duration? = null,
  action: Context.() -> Unit,
): Instructor
```

- `name`: é os nomes do comando, separado por `'|'`, onde o primeiro nome separado é o nome geral do comando e o restante é os aliases do comando.
- `sender`: é o filtro básico usado para determinar quais tipos de executores serão aceitos, tendo: `Sender.PLAYER`, `Sender.CONSOLE` e `Sender.ALL`.
- `permission`: é a permissão básica para a execução do comando, se o executor do comando não tiver a permissão, ele não poderá executar.
- `usage`: é a forma legível do uso dos argumentos do comando. Só é válido para caso este comando tenha algum argumento para aumentar a legibilidade do executor. Isto `não` é uma descrição detalhada do comando.
- `max`: a quantidade máxima de argumentos que o comando aceita. Um número negativo para definir como ilimitado.
- `completer`: a implementação básica de sugestões ao o executor pressionar tab.
- `helpPermission`: é a permissão básica para o jogador ter acesso aos comandos de ajuda gerados automaticamente pelo comando.
- `exceptionHandler`: é o handler de captura de exceções lançadas na execução de algum comando.
- `cooldown`: o tempo de espera para a execução de um comando, null para desativar o cooldown
- `action`: o ponto principal para a execução do comando.

#### Os mesmos parâmetros se aplicam á comandos complexos e sub-comandos.








