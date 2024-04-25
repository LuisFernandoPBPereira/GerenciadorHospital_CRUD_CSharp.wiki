<h1>O que são entrypoints?</h1>
<p>Os entrypoints, são basicamente os dados de entrada de uma requisição, o que seu próprio nome sugere (entrypoint -> ponto de entrada)</p>

<br/>

<h3>Validações</h3>
<p>A seguir, um exemplo de validações que fazemos com a entidade <strong>paciente</strong>:</p>

```C#
public void ValidacaoPaciente()
{
    if (_pacienteModel.Nome.IsNullOrEmpty())
        throw new Exception("Informe um nome para o paciente");

    if (_pacienteModel.Cpf.IsNullOrEmpty()) 
        throw new Exception("Informe um CPF para o paciente");

    if (_pacienteModel.DataNasc == null)
        throw new Exception("Informe uma data de nascimento para o paciente");

    if (_pacienteModel.DataNasc > DateTime.Now || _pacienteModel.DataNasc.Year < 1900) 
        throw new Exception("Informe uma data de nascimento corretamente");

    if (_pacienteModel.Endereco.IsNullOrEmpty())
        throw new Exception("Informe um endereço para o paciente");

    if (_pacienteModel.Senha.IsNullOrEmpty())
        throw new Exception("Informe a senha do paciente");

    if (_pacienteModel.Doc is null)
        throw new Exception("Imagem do documento não foi carregada");

    if (_pacienteModel.TemConvenio && _pacienteModel.DocConvenio is null)
        throw new Exception("Imagem da carteira do convênio não foi carregada");

    if (_pacienteModel.TemConvenio && _pacienteModel.ConvenioId is null or < 1)
        throw new Exception("Informe o ID do convênio corretamente");
}
```

> [!IMPORTANT]
> As validações lançam exceções caso sejam verdadeiras, essas exceções são capturadas pelo try/catch que está presente na controller
