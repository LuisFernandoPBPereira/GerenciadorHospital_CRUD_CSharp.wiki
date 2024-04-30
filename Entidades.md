<h2>Campos dos atributos (também como tabelas do banco de dados)</h2>

<br/>

<h3>Paciente</h3>

```C#
public int Id { get; set; }
public string Nome { get; set; } = string.Empty;
public string Cpf { get; set; } = string.Empty;
public string Senha { get; set; } = string.Empty;
public string Endereco { get; set; } = string.Empty;
public DateTime DataNasc { get; set; }
public bool TemConvenio { get; set; }
public string? ImgCarteiraDoConvenio { get; set; }
public string? ImgDocumento { get; set; }
[NotMapped]
public IFormFile Doc { get; set; }
[NotMapped]
public IFormFile? DocConvenio { get; set; }
public int? ConvenioId { get; set; }
public virtual ConvenioModel? Convenio {  get; set; }
```
<br/>

<h3>Médico</h3>

```C#
public int Id { get; set; }
public string Nome { get; set; } = string.Empty;
public string Cpf { get; set; } = string.Empty;
[NotMapped]
public IFormFile? Doc { get; set; }
public string? CaminhoDoc { get; set; }
public string Senha { get; set; } = string.Empty;
public string Endereco { get; set; } = string.Empty;
public DateTime DataNasc { get; set; }
public string Crm { get; set; } = string.Empty;
public string Especializacao { get; set; } = string.Empty;
```

<br/>

<h3>Convênios</h3>

```C#
public int Id { get; set; }
public string Nome { get; set; } = string.Empty;
public float Preco { get; set; }
```

<br/>

<h3>Tipos Exames</h3>

```C#
public int Id { get; set; }
public string Nome { get; set; } = string.Empty;
public int? PacienteId { get; set; }
public int? MedicoId { get; set; }
public virtual PacienteModel? Paciente { get; set; }
public virtual MedicoModel? Medico { get; set; }
```

<br/>

<h3>Registro Consultas</h3>

```C#
public int Id { get; set; }
public DateTime DataConsulta {  get; set; }
public decimal? Valor { get; set; }
public DateTime? DataRetorno { get; set; }
public StatusConsulta? EstadoConsulta { get; set; }
public bool Retorno { get; set; }
public int PacienteId { get; set; }
public int? MedicoId { get; set; }
public int? ExameId { get; set; }
public virtual PacienteModel? Paciente { get; set; }
public virtual MedicoModel? Medico { get; set; }
public virtual ICollection<LaudoModel>? Laudo { get; set; }
public virtual TipoExameModel? Exame { get; set; }
```

<br/>

<h3>Laudos</h3>

```C#
public int Id { get; set; }
public string Descricao { get; set; } = string.Empty;
public DateTime? DataCriacao { get; set; }
[NotMapped]
public IFormFile? ImagemLaudo { get; set; }
public string? CaminhoImagemLaudo { get; set; }
public int? PacienteId { get; set; }
public int? MedicoId { get; set; }
public int? MedicamentoId { get; set; }
public int? RegistroConsultaModelId { get; set; }
public virtual PacienteModel? Paciente { get; set; }
public virtual MedicoModel? Medico { get; set; }
public virtual MedicamentoPacienteModel? Medicamento { get; set; }

```

<br/>

<h3>Medicamentos do Paciente</h3>

```C#
public int Id { get; set; }
public string Nome { get; set; } = string.Empty;
public string Composicao { get; set; } = string.Empty;
public DateTime DataFabricacao { get; set; }
public DateTime DataValidade { get; set; }
```

<br/>

<h3>Usuário</h3>

```C#
public int Id { get; set; }
public string? Nome { get; set; }
public string? Cpf { get; set; }
public string? Senha { get; set; }
public string? Endereco { get; set; }
public DateTime? DataNasc { get; set; }
public string? Role { get; set; }
```