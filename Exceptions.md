Há 2 exceções especificas para os comandos nesta framework, sendo elas:

- `InstructorError`: finaliza a execução do comando imediatamente após ser chamada e envia uma mensagem para o executor.
- `InstructorStop`: finaliza a execução do comando imediatamente após ser chamada, sem enviar nada para o executor.

### Usando as exceções
Ambas exceções tem sua função específica para ser chamada para facilitar a legibilidade do código:

```kt
inline fun Context.fail(message: String): Nothing = throw InstructorError(message)
```

```kt
inline fun Context.stop(): Nothing = throw InstructorStop
```

***

As exceções desempenham um papel fundamental para a legibilidade do código, um exemplo de uso delas:
```kt
val registry = HashMap<String, String>()
  
Command("example") {
  val key = string()
    
  // caso o registro não contenha a chave, o comando irá finalizar imediatamente,
  // enviando a mensagem de erro ao executor:
  val value = registry[key] ?: fail("O registro não contém a chave $key")
    
  // caso o registro contenha a chave, o comando irá executar normalmente:
  msg("O valor atual é $value")
}
```

```kt
Command("example") {
  val key = string()
    
  // valida se um boolean for verdadeiro, caso contrário, ele finaliza a execução
  // do comando imediatamente e exibe uma mensagem de erro:
  validate(key.startsWith("harmony"), "A chave precisa começar com 'harmony'")
    
  msg("A chave é $key")
}
```

### Capturando exceções
A partir da versão 1.2.0 foi adicionado `CommandHandlerException` que captura as exceções lançadas durante a execução de algum comando

```kt
fun interface CommandExceptionHandler {
  fun handle(exception: Exception, command: Instructor, context: Context)
  infix fun merge(other: CommandExceptionHandler): CommandExceptionHandler
}
```

Por padrão há apenas 2 tipos pré definidos:

1. `DefaultExceptionHandler`: Comportamento padrão, definido como o principal
2. `IgnoreExceptionHandler`: Ignora todas as exceções lançadas na execução





