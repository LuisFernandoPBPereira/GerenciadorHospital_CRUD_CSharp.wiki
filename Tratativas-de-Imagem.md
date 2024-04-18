<h2>Retorno da Imagem do paciente:</h2>
<ul>
	<li>Criamos um endpoint separadamente, apenas para retornar a imagem do paciente, sendo mais eficiente;</li>
	<li>O exemplo abaixo mostra o retorno da imagem do documento:</li>
</ul>
<br/>

```C#
[HttpGet("MostrarDoc/{id}")]
public async Task<ActionResult<List<PacienteModel>>> BuscarDocPorId(int id)
{
    PacienteModel paciente = await _pacienteRepositorio.BuscarDocPorId(id);
    
    var caminho = paciente.ImgDocumento;
    Byte[] b = System.IO.File.ReadAllBytes($"{caminho}");

    if (paciente.ImgDocumento.Contains(".png"))
        return File(b, "image/png");
    if (paciente.ImgDocumento.Contains(".jpg"))
        return File(b, "image/jpg");
    if (paciente.ImgDocumento.Contains(".jpeg"))
        return File(b, "image/jpeg");

    return BadRequest("Não foi possível buscar a imagem");
}
```
<ul>
	<li>O exemplo abaixo mostra outro endpoint para retornar a imagem da carteira do convênio:</li>
</ul>

```C#
[HttpGet("MostrarDocConvenio/{id}")]
public async Task<ActionResult<List<PacienteModel>>> BuscarDocConvenioPorId(int id)
{
    //Capturamos o paciente pelo ID
    PacienteModel paciente = await _pacienteRepositorio.BuscarDocConvenioPorId(id);

    //Se o paciente não tiver uma imagem salva, retorna uma BadRequest
    if (paciente.ImgCarteiraDoConvenio == null)
    {
        return BadRequest("Este paciente não possui foto da carteira do convênio");
    }
    //Caso o paciente não tenha convênio, retorna outra BadRequest
    else if (paciente.TemConvenio == false)
    {
        return BadRequest("Este paciente não possui convênio");

    }

    var caminho = paciente.ImgCarteiraDoConvenio;

    if(caminho is null)
    {
        return BadRequest("Este paciente não possui carteira do convênio");
    }

    Byte[] b = System.IO.File.ReadAllBytes($"{caminho}");

    if (paciente.ImgDocumento.Contains(".png"))
        return File(b, "image/png");
    if (paciente.ImgDocumento.Contains(".jpg"))
        return File(b, "image/jpg");
    if (paciente.ImgDocumento.Contains(".jpeg"))
        return File(b, "image/jpeg");

    return BadRequest("Não foi possível buscar a imagem");
}
```
<br/>

<h2>Verificações e Tratativas de Imagem</h2>
<ul>
	<li>Verificamos tanto a inserção quanto o retorno:</li>
	<li>A seguir, a inserção:</li>
</ul>

```C#
 //Lemos os arquivos que supostamente devem ser imagens
 var arquivoDocConvenio = requestDto.DocConvenio.OpenReadStream();
 var arquivoDoc = requestDto.Doc.OpenReadStream();
 var isValidDocConvenio = FileTypeValidator.IsImage(arquivoDocConvenio);
 var isValidDoc = FileTypeValidator.IsImage(arquivoDoc);
 
 //Verificamos se os documentos são válidos, verificando se são imagens ou não
 if(isValidDoc == false || isValidDocConvenio == false)
     return BadRequest("O arquivo carregado não é uma imagem");
```
<ul>
	<li>Agora o retorno:</li>
</ul>

```C#
PacienteModel paciente = await _pacienteRepositorio.BuscarDocPorId(id);

var caminho = paciente.ImgDocumento;
Byte[] b = System.IO.File.ReadAllBytes($"{caminho}");

if (paciente.ImgDocumento.Contains(".png"))
    return File(b, "image/png");
if (paciente.ImgDocumento.Contains(".jpg"))
    return File(b, "image/jpg");
if (paciente.ImgDocumento.Contains(".jpeg"))
    return File(b, "image/jpeg");

return BadRequest("Não foi possível buscar a imagem");
```