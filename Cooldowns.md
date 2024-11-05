A partir da versão 1.2.0 foi adicionado cooldowns individuais para cada jogador e cada comando.

#### Console por padrão não é afetado pelo cooldown

```kt
class CommandCooldown(
  var cooldown: Duration, // duração do cooldown
  var message: String = "§cAguarde para usar o comando novamente.", // mensagem enviada para o executor caso esteja em cooldown
  var resetThreshold: Int = 200 // quantidade de execuções no comando para resetar os cooldowns inativos para liberar memória
)
```

### Exemplos
```kt
ComplexCommand("example", cooldown = 5.seconds) {
  cooldown.resetThreshold = 50
  performs {
    msg("hello")
  }
}
```

Há outros métodos dentro da classe `CommandCooldown` que você pode utilizar:
```kt
// verifica se um jogador utilizar o comando
fun isReady(sender: Player): Boolean
```
```kt
// reseta o cooldown de um jogador especifico
fun reset(sender: Player)
```
```kt
// reseta o cooldown de todos os jogadores
fun resetAll()
```
```kt
// limpa o Map interno, removendo aqueles inativos, que já não tem mais necessidade de estarem alocados, liberando memória
fun resetInactives()
```