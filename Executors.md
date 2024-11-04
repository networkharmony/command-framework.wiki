Os executores de comandos `(adicionados na versão 1.1.0)` é uma simples interface com apenas 2 métodos:

```kt
fun interface Executor {
  fun execute(context: Context)
  fun merge(other: Executor): Executor
}
```

- `execute`: executa o comportamento do comando
- `merge`: junta dois executors diferentes em um só.

Os executores de comandos foram feitos para simplificar a execução do comando em si. Eles não são necessários em todos os comandos, caso algum comando seja registrado sem algum executor, o padrão é que seja enviado a mensagem de help do comando; caso o jogador tenha permissão, senão, a mensagem padrão de sem permissão.

Você provavelmente nunca terá necessidade de estender por si só essa interface, já que há outras funções mais práticas que já criam um `Executor` para o comando:

## Criação de executors:
A função mais básica para a criação de um Executor é pela função `(dentro de um comando complexo)`:
```kt
fun performs(action: Context.() -> Unit)
```

### Exemplo:
```kt
ComplexCommand("example") {
  performs {
    msg("hello world!")
  }
}
```

## Criação de executors assíncronos:
Há outra função muito similar para a criação de um Executor, porém executado de forma assíncrona usando uma coroutine única:
```kt
fun performsAsync(action: suspend Context.() -> Unit)
```

### Exemplo:
```kt
CommandAsync("example") {
  repeat(10) {
    msg("Contando... $it")
    delay(1000)
  }
}
```

```kt
ComplexCommand("example") {
  performsAsync {
    msg("hello")
    delay(1000) // aguarda 1 segundo
    msg("world!")
  }
}
```

```kt
ComplexCommand("example") {
  sub("test") {
    // synchronous sub-command
  }

  subAsync("test2") {
    // asynchronous sub-command
  }
}
```


