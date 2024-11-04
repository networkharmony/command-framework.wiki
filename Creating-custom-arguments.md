Você pode criar argumentos personalizados fácilmente, basta escrever uma função de extensão da classe `Context`.

Vamos supor que você tenha um registro de usuários e deseja obter fácilmente esses usuários por comando:

```kt
class User(val name: String, var count: Int)

val registry = HashMap<String, User>()
```

Todos os argumentos pré-definidos tem uma padrão e que pode ser seguido para todos. Um exemplo de argumentos nuláveis, opcionais e necessários para um argumento que retorna um `User`:

### Nullable argument
```kt
fun Context.nullableUser(
  index: Int = currentIndex,
  permission: String? = null
): User? {
  val name = optionalString(index, permission) ?: return null
  return registry[name]
}

```
### Optional argument
```kt
fun Context.optionalUser(
  index: Int = currentIndex,
  found: String = "§cUsuário não encontrado.",
  permission: String? = null
): User? {
  val name = optionalString(index, permission) ?: return null
  return registry[name] ?: fail(found)
}
```
### Required argument
```kt
fun Context.user(
  index: Int = currentIndex,
  empty: String = usage,
  found: String = "§cUsuário não encontrado.",
  permission: String? = null
): User {
  val name = optionalString(index, permission) ?: fail(empty)
  return registry[name] ?: fail(found)
}
```

Com isso, você pode seguir os padrões e fazer seus próprios argumentos.