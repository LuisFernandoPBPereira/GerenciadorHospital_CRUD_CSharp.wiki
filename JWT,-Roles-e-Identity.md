<h2>Usamos JWT para autenticar os usuários em nosso sistema.</h2>
<div align="center">
	<img src="https://github.com/LuisFernandoPBPereira/GerenciadorHospital_CRUD_CSharp/assets/86135150/b8f8b462-bc18-4d07-a115-032ca2830bb7"/>
</div>

<h3>Com o JWT, nos permite:</h3>
<ul>
	<li>Definir políticas de acesso (as Roles ("papéis"));</li>
	<li>Aplicar autorizações usando o token, podendo criar um sistema de login seguro;</li>
	<li>Transportar dados de maneira segura, pois o token contém as informações que quisermos de maneira criptografada;</li>
</ul>

<br/>

<h3>Mas em qual caso isso é útil?</h3>
<p>
	Nesta api, por exemplo, definimos 3 tipos de acessos: "ElevatedRights", "AdminAndDoctorRights", "StandardRights". E o que isso quer dizer?
	<ul>
		<li>ElevatedRights: Apenas o usuário Admin consegue usar todas as funcionalidades do sistema;</li>
		<li>AdminAndDoctorRights: Como o próprio nome sugere, os endpoints que tiverem essa política, serão acessados apenas pelo Admin e o Médico;</li>
		<li>StandardRights: Todos usuários tem acesso, porém é um acesso mais restrito para o paciente, como visualização e alteração do próprio cadastro;</li>
	</ul>
</p>
<br/>

<h2>Roles</h2>
<p>
	Como vimos no tópico sobre JWT, ele nos permite trabalhar com Roles, mas como definimos as roles? Simples! Usamos o Identity!
</p>
<h3>O que é o Identity?</h3>
<p>Identity é uma api que gerencia os dados de um usuário, podendo até criar entidade pronta para se usar, com uma simples herança em sua entidade e ela está pronta.</p>