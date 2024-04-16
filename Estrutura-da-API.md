<h2>Explicando o Conceito e a Estrutura da API:</h2>
<ul>
	<h3><li>Models:</li></h3><br/>
	<p>
		A partir das Models, modelamos nossas entidades para criarmos relacionamentos entre elas, e isso é possível através do EntityFrameworkCore.
	</p>
	<h3><li>Maps:</li></h3><br/>
	<p>
		Ao criar uma Map, podemos mapear nossas entidades, dizendo o que cada campo é, se é uma chave primária, uma propriedade, ou até mesmo uma FK
		(Foreign Key).
	</p>
	<h3><li>Contexto do Banco de Dados:</li></h3><br/>
	<p>
		Podemos criar um arquivo de contexto do banco de dados ao finalizar nossas models e maps, sendo assim, podemos executar migrations e atualizar
		o nosso banco de dados quando necessário.
	</p>
	<h3><li>Interfaces:</li></h3><br/>
	<p>
		Explicando de uma maneira simples, as interfaces são classes que são feitas para serem herdadas, como se fosse uma classe abstrata, porém,
		apenas aplicamos métodos a elas.
	</p>
	<h3><li>Implementação da interface:</li></h3><br/>
	<p>
		Podemos criar uma pasta repositório que guardam classes que implementam interfaces, desta maneira, a implementação de uma interface é feita
		de uma forma mais organizada e limpa. <br/>
		OBS.: Não é possívem fazer uma injeção de dependência de uma interface dentro de outra.
	</p>
	<h3><li>Controller:</li></h3><br/>
	<p>
		Onde controlamos as ações da API, com os métodos HTTP GET, POST, PUT e DELETE, onde também é aplicada a regra de negócio da aplicação.
	</p>
	<h3><li>DTO (Data Transfer Object):</li></h3><br/>
	<p>
		Classe onde podemos fazer uma transferência de ojetos, é útil para criar campos que não foram necessariamente mapeados e modelados.
	</p>
	<h3><li>Utils</li></h3><br/>
	<p>
		Aqui podemos inserir classes e métodos que podem ser úteis em validações, por exemplo.
	</p>
	<h3><li>Program.cs:</li></h3><br/>
	<p>
		Não podemos nos esquecer de adicionar o escopo das injeções de dependência das nossas interfaces, além de configurarmos o EntityFramework.
	</p>
</ul>
