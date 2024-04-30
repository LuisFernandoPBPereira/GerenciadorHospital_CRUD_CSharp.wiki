<h2>Explicando o Conceito e a Estrutura da API:</h2>
<ul>
	<li><h3>Models:</h3></li><br/>
	<p>
		A partir das Models, modelamos nossas entidades para criarmos relacionamentos entre elas, e isso é possível através do EntityFrameworkCore.
	</p>
	<li><h3>Maps:</h3></li><br/>
	<p>
		Ao criar uma Map, podemos mapear nossas entidades, dizendo o que cada campo é, se é uma chave primária, uma propriedade, ou até mesmo uma FK
		(Foreign Key).
	</p>
	<li><h3>Contexto do Banco de Dados:</h3></li><br/>
	<p>
		Podemos criar um arquivo de contexto do banco de dados ao finalizar nossas models e maps, sendo assim, podemos executar migrations e atualizar
		o nosso banco de dados quando necessário.
	</p>
	<li><h3>Interfaces:</h3></li><br/>
	<p>
		Explicando de uma maneira simples, as interfaces são classes que são feitas para serem herdadas, como se fosse uma classe abstrata, porém,
		apenas aplicamos métodos a elas.
	</p>
	<li><h3>Implementação da interface:</h3></li><br/>
	<p>
		Podemos criar uma pasta repositório que guardam classes que implementam interfaces, desta maneira, a implementação de uma interface é feita
		de uma forma mais organizada e limpa. <br/>
		OBS.: Não é possívem fazer uma injeção de dependência de uma interface dentro de outra.
	</p>
	<li><h3>Controller:</h3></li><br/>
	<p>
		Onde controlamos as ações da API, com os métodos HTTP GET, POST, PUT e DELETE, onde também é aplicada a regra de negócio da aplicação.
	</p>
	<li><h3>DTO (Data Transfer Object):</h3></li><br/>
	<p>
		Classe onde podemos fazer uma transferência de objetos, útil para transferir dados e filtrá-los para se adequarem às nossas necessidades.
	</p>
	<li><h3>Utils</h3></li><br/>
	<p>
		Aqui podemos inserir classes e métodos que podem ser úteis em validações, por exemplo.
	</p>
	<li><h3>Program.cs:</h3></li><br/>
	<p>
		Não podemos nos esquecer de adicionar o escopo das injeções de dependência das nossas interfaces, além de configurarmos o EntityFramework.
	</p>
</ul>
