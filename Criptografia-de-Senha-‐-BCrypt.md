<h1>Como funciona a criptografia de senha?</h1>

<p>
	Nesta API, usamos o BCrypt como criptografia de senha, para isso precisamos instalar sua biblioteca através do gerenciador de pacotes NuGet.
</p>

<h3>Instalar biblioteca do BCrypt</h3>
<ul><li><strong>BCrypt.Net-Next</strong></li></ul>

<br/>

<h3>Criando classe do BCrypt</h3>

```C#
public class BCryptPasswordHasher<TUser> : PasswordHasher<TUser> where TUser : class
{
    public override string HashPassword(TUser user, string password)
    {
        return BCrypt.Net.BCrypt.HashPassword(password);
    }

    public override PasswordVerificationResult VerifyHashedPassword(TUser user, string hashedPassword, string providedPassword)
    {
        if (BCrypt.Net.BCrypt.Verify(providedPassword, hashedPassword))
        {
            return PasswordVerificationResult.Success;
        }
        else
        {
            return PasswordVerificationResult.Failed;
        }
    }
}
```

<br/>

<h3>Adicionando escopo na Program.cs</h3>

```C#
builder.Services.AddScoped<IPasswordHasher<UsuarioModel>, BCryptPasswordHasher<UsuarioModel>>();
```

<br/>

<h3>Fazendo instância do objeto BCrypt</h3>

```C#
BCryptPasswordHasher<UsuarioModel> senhaComHash = new BCryptPasswordHasher<UsuarioModel>();
```

> [!NOTE]
><p>
>	Faça a instância do objeto como preferir, globalmente ou localmente. Com o objeto instanciado no arquivo desejado,
> 	podemos usar seus dois métodos.
></p>

<br/>

<h3>Exemplo de uso da criptografia</h3>

```C#
var senhaUser = senhaComHash.HashPassword(user, request.Senha);
```

> [!IMPORTANT]
><ul>
>	<li>
>		Usamos o método HashPassword() que recebe como prâmetro um objeto <strong>user</strong> e a <strong>senha</strong> de um request, 
>		ou de onde for conveniente receber a senha.
>	</li>
></ul>

<br/>

<h3>Verificação da senha</h3>

```C#
var isValidSenha = senhaComHash.VerifyHashedPassword(user, user.Senha, request.Senha);
```
> [!IMPORTANT]
><ul>
>	<li>
>		Usamos o método VerifyHashedPassword() que recebe como prâmetro um objeto <strong>user</strong>, <strong>senha com hash</strong> e 
>		a <strong>senha que irá ser verificada</strong>.
>	</li>
></ul>