<h1>O que é Repository pattern?</h1>

<p>
	Explicando de forma simples, usamos repositório para criar um meio de comunicação entre a API e o banco de dados, de maneira que
	apenas uma parte do código fique dependente disso, melhorando manutenção de código e também melhora a legibilidade.
</p>

> [!NOTE]
> Para trabalharmos com repositório, devemos ter em mente de trabalharmos com interfaces para melhor estruturar o código.

<br/>

<h3>Exemplo de Interface:</h3>

```C#
public interface IPacienteRepositorio
{
    Task<List<PacienteModel>> BuscarTodosPacientes();
    Task<PacienteModel> BuscarPorId(int id);
    Task<PacienteModel> BuscarDocConvenioPorId(int id);
    Task<PacienteModel> BuscarDocPorId(int id);
    Task<PacienteModel> Adicionar(PacienteModel paciente);
    Task<PacienteModel> Atualizar(PacienteModel paciente, int id);
    Task<bool> Apagar(int id);
}
```

> [!IMPORTANT]
> Ao definir os métodos na interface, eles devem ser chamados com os mesmos nomes, retornos e parâmetros.

<br/>

<h3>Exemplo de Repositório:</h3>

```C#
public class PacienteRepositorio : IPacienteRepositorio
{
    //Criamos uma variável de contexto
    private readonly BancoContext _bancoContext;
    #region Construtor
    //Injetamos o contexto no construtor
    public PacienteRepositorio(BancoContext bancoContext)
    {
        _bancoContext = bancoContext;
    }
    #endregion

    #region Repositório - Adicionar Paciente
    //Método Adicionar, que aguarda o recebimento do paciente para salvar no banco
    public async Task<PacienteModel> Adicionar(PacienteModel paciente)
    {
        await _bancoContext.Pacientes.AddAsync(paciente);
        await _bancoContext.SaveChangesAsync();

        return paciente;
    }
    #endregion
//...
```

> [!TIP]
> Dependendo de quantos métodos você criou na interface, desvenvolvê-los no repositório pode ser trabalhoso. Caso você use o Visual Studio, ele te recomenda a implementação da interface, ao implementar, o Visual Studio cria a estrutura de todos os métodos.

<br/>

<h3>Execução do repositório na Service:</h3>

```C#
public async Task<PacienteModel> AdicionarPaciente(PacienteModel pacienteModel)
{
    if (pacienteModel.TemConvenio == false && pacienteModel.DocConvenio.Length > 0)
    {
        throw new Exception("Não é possível adicionar uma carteira de convênio, caso o campo TemConvenio seja falso");
    }
    //É instanciado um novo objeto para a validação das imagens carregadas na requisição
    DocumentoImagemDto imagem = new DocumentoImagemDto();
    imagem.Doc = pacienteModel.Doc;
    imagem.DocConvenio = pacienteModel.DocConvenio;
    ValidaImagem validaImagem = new ValidaImagem(imagem, pacienteModel);
    var requestDtoValidado = validaImagem.ValidacaoImagem();

    if (!requestDtoValidado)
    {
        _logger.LogWarning($"{nameof(Enums.CodigosLogErro.E_POST_Paciente)}: {mensagensLog.ExibirMensagem(CodigosLogErro.E_POST_Paciente)}");
        throw new Exception("Não foi possível cadastrar um novo paciente");
    }

    // ============================ EXECUÇÃO DO REPOSITÓRIO AQUI ===================================
    PacienteModel paciente = await _pacienteRepositorio.Adicionar(pacienteModel);
    // =============================================================================================
    CadastroRequestDto novoPaciente = new CadastroRequestDto();

    novoPaciente.Nome = pacienteModel.Nome;
    novoPaciente.UserName = pacienteModel.Cpf;
    novoPaciente.Cpf = pacienteModel.Cpf;
    novoPaciente.Senha = pacienteModel.Senha;
    novoPaciente.DataNasc = pacienteModel.DataNasc;
    novoPaciente.Endereco = pacienteModel.Endereco;
    novoPaciente.Role = Role.Paciente;

    var pacienteCadastrado = await _authenticationService.Register(novoPaciente);

    if (paciente is not null && pacienteCadastrado is not null)
        _logger.LogInformation($"{nameof(Enums.CodigosLogSucesso.S_Paciente)}: Cadastro do paciente foi realizado.");
    else
        _logger.LogInformation($"{nameof(Enums.CodigosLogErro.E_POST_Paciente)}:  {mensagensLog.ExibirMensagem(CodigosLogErro.E_POST_Paciente)}");

    return paciente;
}
    
```

> [!TIP]
> Use Services para desacoplar a regra de negócio da Controller, aumenta a organização de código.

<br/>

<h3>Execução da Service na Controller:</h3>

```C#
[HttpPost]
[Authorize(Policy = "AdminAndDoctorRights")]
public async Task<ActionResult<PacienteModel>> Adicionar(PacienteModel pacienteModel)
{
    try 
    {
        // ==================================== EXECUÇÃO DA SERVICE AQUI ============================================
        PacienteService retornoService = new PacienteService(_pacienteRepositorio, _authenticationService, _logger);
        var response = await retornoService.AdicionarPaciente(pacienteModel);
        // ==========================================================================================================

        return Ok(response);
    }
    catch (Exception erro)
    {
        _logger.LogError($"{nameof(Enums.CodigosLogErro.E_POST_Paciente)}: Não foi possível cadastrar o paciente. Erro: {erro.Message}");
        return BadRequest($"Não foi possível cadastrar o paciente. Erro: {erro.Message}");
    }
}
```

> [!NOTE]
> Perceba que o fluxo de código fica organizado:
> - Recebimento dos dados pela Controller
> - Tratamento de dados e regras de negócio na Service
> - Execução do Repositório através da Service
> - Repositório retorna os dados para a Service
> - Service retorna os dados para a Controller
> - Controller retorna para o endpoint