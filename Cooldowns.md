A partir da versão 1.2.0 foi adicionado cooldowns individuais para cada jogador e cada comando.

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