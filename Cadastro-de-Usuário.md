<p>Ao cadastrar um usuário, é requisitado algumas informações:</p>
<ul>
     <li>Username</li>
     <li>Nome</li>
     <li>CPF</li>
     <li>Senha</li>
     <li>Endereço</li>
     <li>Data de Nascimento</li>
     <li>Role (papel do usuário)</li>
</ul>
<br/>


> [!IMPORTANT]
> Porém só é possível cadastrar um usuário administrador, pois os usuários paciente e médico, são cadastrados em outro endpoint.
   A controller de usuário registra os usuários no serviço de autenticação, entretanto, os usuário paciente e médico também usam do mesmo serviço,
   sendo assim, reutilizamos código.
