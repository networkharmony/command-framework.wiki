A partir da versão 1.1.0, o framework suporta definir sugestões de tab-complete por comando.
Definido na classe `Completer`:

```kt
fun interface Completer {
  fun suggest(context: Context, lastWord: String): List<String>
  fun merge(completer: Completer): Completer
}
```

- `suggest`: retorna uma lista de strings com as sugestões para o comando.
- `merge`: junta dois completers diferentes em um só.

### Definindo um Completer no comando.
Como você já deve ter visto, nos parâmetros de criação de um comando há uma opção para você definir o `Completer` do comando, por padrão há 4 tipos prédefinidos de `Completers`:

1. `EmptyCompleter`: sugere sempre uma lista vazia. Usado especialmente para não sugerir nada.
2. `PlayerCompleter`: sugere os nomes dos jogadores online no servidor `(padrão Bukkit)`.
3. `ChildrenCompleter`: sugere os nomes dos sub-comandos disponíveis daquele comando.
4. `SmartCompleter`: uma combinação entre `PlayerCompleter` e `ChildrenCompleter`. Sugere os nomes dos sub-comandos disponíveis daquele comando, se houver algum, ou os nomes dos jogadores online no servidor, caso nenhum sub-comando estiver disponível. O padrão é este `Completer` e é utilizado inicialmente em todos os comandos criados.

***

Apesar de haver vários `Completers` prédefinidos, você ainda pode criar o seu utilizando as funções específicas para a criação deles:

```kt
fun suggests(suggestions: Context.(lastWord: String) -> List<String>)
fun suggests(vararg suggestions: String, sort: Boolean = true)
fun suggests(suggestions: List<String>, sort: Boolean = true)
fun <T> suggests(entries: Collection<T>, sort: Boolean = true, suggestions: (T) -> String)
```

### Exemplos:
```kt
ComplexCommand("example") {
  suggests("first", "second", "third", "fourth")
  performs {
    msg("hello!")
  }
}
```

```kt
class Value(val name: String)
  
val registry = listOf(Value("hello"), Value("world"))
  
ComplexCommand("example") {
  suggests(registry) { it.name } // mapeia o nome da classe Value para sugerir
  performs {
    msg("hello!")
  }
}
```

***

Caso deseje uma opção mais relacionada a objetos, você pode estender a interface `Completer`:
```kt
class Value(val name: String)

val registry = listOf(Value("hello"), Value("world"))

object ValueCompleter : Completer {
  override fun suggest(context: Context, lastWord: String): List<String> {
    return tabComplete(lastWord, registry) { it.name }
  }
}

ComplexCommand("example", completer = ValueCompleter) {
  performs {
    msg("hello!")
  }
}
```

### Juntando Completers
Você pode juntar um `Completer` com outro usando:

```kt
ComplexCommand("example", completer = ValueCompleter merge PlayerCompleter) {
  performs {
    msg("hello!")
  }
}
```

Isso fará com que ambos valores do registro sejam sugeridos quanto os jogadores online atualmente.

