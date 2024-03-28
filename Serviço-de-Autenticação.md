<p>
    Nesta aplicação, autenticamos os usuário usando JWT, que é um token criptografado que carrega todas as informações necessárias para a 
    autenticação do usuário.
</p>

<br/>

<p>
    Com o JWT, conseguimos travar alguns acesso dependendo de nossa regra de negócio, neste sistema, os Roles Paciente e Médico possuem algumas limitações
    que o Role Admin não possui. Isso funciona pois o JWT carrega a Role em seu token.
</p>
