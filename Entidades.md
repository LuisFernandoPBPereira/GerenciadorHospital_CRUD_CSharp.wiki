<h2>Campos dos atributos (também como tabelas do banco de dados)</h2>

<br/>

<h3>Paciente</h3>

```
public int Id { get; set; }
public string Nome { get; set; }
public string Cpf { get; set; }
public string Senha { get; set; }
public string Endereco { get; set; }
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

```
public int Id { get; set; }
public string Nome { get; set; }
public string Cpf { get; set; }
public string Senha { get; set; }
public string Endereco { get; set; }
public DateTime DataNasc { get; set; }
public string Crm { get; set; }
public string Especializacao { get; set; }
```

<br/>

<h3>Convênios</h3>

```
public int Id { get; set; }
public string Nome { get; set; }
public float Preco { get; set; }
```

<br/>

<h3>Tipos Exames</h3>

```
public int Id { get; set; }
public string Nome { get; set; }
public int? PacienteId { get; set; }
public int? MedicoId { get; set; }
public virtual PacienteModel? Paciente { get; set; }
public virtual MedicoModel? Medico { get; set; }
```

<br/>

<h3>Registro Consultas</h3>

```
REGISTRO CONSULTAS
 public int Id { get; set; }
 public DateTime DataConsulta {  get; set; }
 public decimal? Valor { get; set; }
 public DateTime? DataRetorno { get; set; }
 public StatusConsulta? EstadoConsulta { get; set; }
 public int PacienteId { get; set; }
 public int? MedicoId { get; set; }
 public int? LaudoId { get; set; }
 public int? ExameId { get; set; }
 public virtual PacienteModel? Paciente { get; set; }
 public virtual MedicoModel? Medico { get; set; }
 public virtual LaudoModel? Laudo { get; set; }
 public virtual TipoExameModel? Exame { get; set; }
```

<br/>

<h3>Laudos</h3>

```
public int Id { get; set; }
public string Descricao { get; set; }
public int? PacienteId { get; set; }
public int? MedicoId { get; set; }
public int? MedicamentoId { get; set; }
public virtual PacienteModel? Paciente { get; set; }
public virtual MedicoModel? Medico { get; set; }
public virtual MedicamentoPacienteModel? Medicamento { get; set; }

```

<br/>

<h3>Medicamentos do Paciente</h3>

```
public int Id { get; set; }
public string Nome { get; set; }
public string Composicao { get; set; }
public DateTime DataFabricacao { get; set; }
public DateTime DataValidade { get; set; }
```

<br/>

<h3>Usuário</h3>

```
USUÁRIO
public int Id { get; set; }
public string? Nome { get; set; }
public string? Cpf { get; set; }
public string? Senha { get; set; }
public string? Endereco { get; set; }
public DateTime? DataNasc { get; set; }
public string? Role { get; set; }
```