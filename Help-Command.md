Todos os comandos complexos automaticamente gera um comando de ajuda para listar os sub-comandos disponíveis.
A geração é feita pelo nome principal do comando e seu `usage`, listando os argumentos aceitos para o comando.
Um exemplo da geração:

![image](https://github.com/user-attachments/assets/46a91570-8eb0-46ea-bc70-02e1eef5e4d9)

### Parâmetros adicionais em sub-comandos
Sub-comandos suportam 2 parâmetros adicionais para sua amostra no comando de ajuda:

```kt
fun Instructor.sub(
   name: String,
  sender: Sender = Sender.ALL,
  permission: String? = null,
  usage: String? = null,
  max: Int = -1,
  showHelp: Boolean = true,
  extraInfo: Boolean = true,
  completer: Completer? = null,
  helpPermission: String? = null,
  exceptionHandler: CommandExceptionHandler? = null,
  cooldown: Duration? = null,
  action: Context.() -> Unit,
): ChildrenInstructor
```

- `showHelp`: se o sub-comando vai ser mostrado na lista de comandos disponíveis do comando de ajuda.
- `extraInfo`: se o sub-comando vai gerar informações extras na lista de comandos disponíveis do comando de ajuda:

Exemplo gerado usando `extraInfo`:

![image](https://github.com/user-attachments/assets/291ff77a-dcd9-4901-bd8c-9bf8f8599099)

### Mostrando o comando de ajuda
Para mostrar o comando de ajuda basta usar um desses 3 nomes após o comando:

1. `/example help`
2. `/example ajuda`
3. `/example ?`


***

Você ainda pode enviar o comando de ajuda diretamente para o executor do comando chamando a função:
```kt
// para jogadores (apenas útil para enviar as informações extras)
sendHelpToPlayer(player: Player)

// para console, mas também para jogadores, caso não seja necessário enviar as informações extras do comando.
sendHelpToConsole(sender: CommandSender)
```
