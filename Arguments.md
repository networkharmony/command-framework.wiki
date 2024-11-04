Muitos argumentos são suportados neste framework, mas antes de listarmos todas as possibilidades, é importante você saber os 3 tipos de argumentos:

### Nullable arguments
São argumentos nuláveis, que podem opcionalmente serem ignorados e inválidos. Retornam `null` se ambos não forem especificados ou inválidos.

#### A nomenclatura dos argumentos nuláveis é seu tipo prefixado com `nullable`

#### Exemplo:
```kt
fun Context.nullableInt(
  index: Int = currentIndex,
  permission: String? = null, // permissão necessária para acessar o argumento. null para definir sem nenhuma permissão
): Int?
```

### Optional arguments
São argumentos opcionais, que podem ser ignorados, mas jamais inválidos. Retornam `null` se não forem especificados ou finaliza a execução do comando imediatamente, enviando uma mensagem pro executor caso o argumento seja inválido.

#### A nomenclatura dos argumentos opcionais é seu tipo prefixado com `optional`

#### Exemplo:
```kt
fun Context.optionalInt(
  index: Int = currentIndex,
  found: String = "§cValor numérico Int não encontrado.", // mensagem enviada para o executor caso o argumento não será um número válido
  permission: String? = null, // permissão necessária para acessar o argumento. null para definir sem nenhuma permissão
): Int?
```

### Required arguments
São argumentos necessários, que jamais podem ser ignorados ou inválidos. Nunca retornam `null`, mas sempre finalizam a execução do comando imediatamente caso ambos os requisitos não seja atendidos.

#### A nomenclatura dos argumentos necessários é somente seu tipo.

#### Exemplo:
```kt
fun Context.int(
  index: Int = currentIndex,
  empty: String = usage, // mensagem enviada para o executor caso o argumento não seja especificado.
  found: String = "§cValor numérico Int não encontrado.", // mensagem enviada para o executor caso o argumento não será um número válido
  permission: String? = null, // permissão necessária para acessar o argumento. null para definir sem nenhuma permissão
): Int
```

### Argumentos são sequenciais e indexados
Isto significa que você não necessáriamente precisa especificar o index desejado do argumento a procurar (e recomendamos que não utilize). Após a chamada de um argumento, o cursor interno do index é incrementado e passado para o próximo.

### Lista de argumentos pré-definidos
- String
- Char
- CharArray
- Boolean
- Byte
- Short
- Int
- Long
- Float
- Double
- Player
- OfflinePlayer
- Gamemode
- Enchantment
- World
- Material
- MaterialData
- EntityType
- Sound

### Utilidades de argumentos

- Join (junta todos os argumentos em uma String única, sendo ideal para capturar mensagens)
- Slicing array
- Slicing list
- Validating a boolean (finaliza a execução do comando caso o boolean seja falso)

### Exemplos:
```kt
Command("example") {
  val requiredArg = int() // argumento no index 0
  val optionalArg = optionalShort() // argumento no index 1
  val nullablePlayer = nullablePlayer() // argumento no index 2
}
```













