<h1>O que é um arquivo HTTP?</h1>
<p>É um arquivo especificamente para fazer requisições http, esse arquivo é gerado ao criar um projeto Web Api.</p>

<br>

<h2>Qual a sua utilidade?</h2>
<p>Podemos deixar salvo um modelo de requisição para que não precisemos fazê-la novamente sempre que precisarmos, como por exemplo, o login:</p>

<h3>Arquivo HTTP</h3>

```HTTP
@GerenciadorHospital_HostAddress = https://localhost:7021


POST {{GerenciadorHospital_HostAddress}}/api/Usuario/login
Content-Type: application/json

{
    "username": "string",
    "senha": "string"
}


###
```

<h3>Requisição com Autenticação</h3>

```HTTP
GET {{GerenciadorHospital_HostAddress}}/api/RegistroConsulta
Authorization: Bearer SEU_TOKEN_JWT
Content-Type: application/json

###
```

> [!IMPORTANT]
> Para executar a requisição, você precisa de uma IDE ou editor de texto que suporte essa operação