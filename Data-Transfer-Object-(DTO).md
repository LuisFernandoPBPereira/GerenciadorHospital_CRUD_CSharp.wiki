<h1>Como funciona um DTO?</h1>

<p>
	O DTO é bem parecido com a model, mas sua funcionalidade não é mapear uma entidade, e sim, limitar a transferência de informações do objeto,
	o que seu nome já sugere (Data Transfer Object -> Objeto de Transferência de Dados).
</p>

<br/>

<h3>Exemplo de um DTO:</h3>

```C#
public class CadastroRequestDto
{
    public int Id { get; set; }
    [Required]
    [MinLength(Consts.TamanhoMinimoUserName, ErrorMessage = Consts.ErroDeValidacaoTamanhoUserName)]
    public string UserName { get; set; }
    [Required]
    [MinLength(Consts.TamanhoMinimoUserName, ErrorMessage = Consts.ErroDeValidacaoTamanhoUserName)]
    public string Nome { get; set; }
    [Required]
    [MinLength(Consts.TamanhoCPF, ErrorMessage = Consts.ErroDeValidacaoCPF)]
    public string Cpf { get; set; }
    [Required]
    [RegularExpression(Consts.RegexSenha, ErrorMessage = Consts.ErroDeValidacaoSenha)]
    public string Senha { get; set; }
    [Required]
    public string Endereco { get; set; }
    [Required]
    public DateTime DataNasc { get; set; }
    [Required]
    public string Role { get; set; }
}
```

<h3>Por quê usar o DTO?</h3>

> [!NOTE]
> - Como nessa API usamos Identity, ele disponibiliza uma entidade de usuário com vários atributos. Com o DTO, podemos filtrar esses campos apenas para os que nós queremos.
> - Outro exemplo seria para criar um retorno personalizado nos endpoints, mas com o mesmo funcionamento do exemplo anterior.