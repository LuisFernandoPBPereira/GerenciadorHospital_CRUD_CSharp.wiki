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

<h3>Quando devo usar o DTO?</h3>
<p>
	Se você está retornando um objeto que contém objetos com muitas informações dentro dele, talvez você tenha sentido uma dificuldade para ler
	as informações nele contidas, neste caso, é muito benéfico usar um DTO, pois conseguimos diminuir as informações inúteis para determinada situação. Exemplo:
</p>

<br>

<h4>DTO da Response de Consulta</h4>

```C#
public record ConsultaResponseDto(
    int Id,
    DateTime DataConsulta,
    DateTime? DataRetorno,
    decimal? Valor,
    StatusConsulta? EstadoConsulta,
    List<string>? Laudos,
    string? Exame,
    PacienteResponseDto? Paciente,
    MedicoResponseDto? Medico
);
```

<p>
	Neste exemplo, temos um record (que seria uma classe, porém seus atributos são passados em parâmetros) que contém apenas os campo que queremos
	retornar em uma response, e nesse record temos mais 2 objetos, <strong>Paciente</strong> e <strong>Medico</strong>, que também temos um DTO para eles:
</p>

<br>

<h4>DTO da Response de Paciente</h4>

```C#
public class PacienteResponseDto
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public DateTime DataNasc { get; set; }
    public bool TemConvenio { get; set; }

    public PacienteResponseDto(PacienteModel paciente)
    {
        Id = paciente.Id;
        Nome = paciente.Nome;
        DataNasc = paciente.DataNasc;
        TemConvenio = paciente.TemConvenio;
    }
}
```

<br>

<h4>DTO da Response de Médico</h4>

```C#
public class MedicoResponseDto
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public string Crm { get; set; } = string.Empty;
    public string Especializacao { get; set; } = string.Empty;

    public MedicoResponseDto(MedicoModel medicoModel)
    {
        Id = medicoModel.Id;
        Nome = medicoModel.Nome;
        Crm = medicoModel.Crm;
        Especializacao = medicoModel.Especializacao;
    }
}
```

> [!NOTE]
> Sendo assim, fica simples de perceber a necessidade de usar um DTO, tornando suas requests e responses mais organizadas e limpas, sem informações
> desnecessárias de acordo com o contexto
