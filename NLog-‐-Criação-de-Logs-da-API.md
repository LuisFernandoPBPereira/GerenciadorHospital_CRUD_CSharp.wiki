<h1>O que é o NLog?</h1>
<p>
    NLog é uma plataforma de logging, que nos permite obter maior controle de entradas, saídas e processamento de dados.
</p>
<br/>

<h2>Como funciona?</h2>
<p>Devemos seguir um passo a passo para entender seu funcionamento:</p>
<br/>

<ul>
     <li>Primeiramente devemos instalar a biblioteca com o NuGet Package Manager ("NLog.Web.AspNetCore" e "NLog")</li>
     <li>Criar um arquivo "nlog.config" e inserir o seguinte código:</li>

```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      autoReload="true"
      internalLogLevel="Info"
      internalLogFile="c:\temp\internal-nlog-AspNetCore.txt">

	<!-- enable asp.net core layout renderers -->
	<extensions>
		<add assembly="NLog.Web.AspNetCore"/>
	</extensions>

	<!-- the targets to write to -->
	<targets>
		<!-- File Target for all log messages with basic details -->
		
		<!-- LOG ALL -->
		<target xsi:type="File" name="allfile" fileName="${currentdir:dir=Logs:file=nlog-AspNetCore-all-}${shortdate}.log"
				layout="${longdate}&#09;&#09;| ${pad:padding=-5:inner=${level:uppercase=true}} |&#09;&#09;${message}" />
		
		<!-- LOG API -->
		<target xsi:type="File" name="apifile" fileName="${currentdir:dir=Logs:file=nlog-Gerenciador-Hospital-}${shortdate}.log"
				layout="${longdate}&#09;&#09;| ${pad:padding=-5:inner=${level:uppercase=true}} |&#09;&#09;${message}" />

		<!-- LOG ENTITY FRAMEWORK -->
		<target xsi:type="File" name="effile" fileName="${currentdir:dir=Logs:file=nlog-MicrosoftEntityFrameworkCoreDatabaseCommand-}${shortdate}.log"
				layout="${longdate}&#09;&#09;| ${pad:padding=-5:inner=${level:uppercase=true}} |&#09;&#09;${message}" />

		<!-- File Target for own log messages with extra web details using some ASP.NET core renderers -->
		<target xsi:type="File" name="ownFile-web" fileName="${currentdir:dir=Logs:file=nlog-AspNetCore-own-}${shortdate}.log"
				layout="${longdate}|${event-properties:item=EventId:whenEmpty=0}|${level:uppercase=true}|${logger}|${message} ${exception:format=tostring}|url: ${aspnet-request-url}|action: ${aspnet-mvc-action}" />

		<!--Console Target for hosting lifetime messages to improve Docker / Visual Studio startup detection -->
		<target xsi:type="Console" name="lifetimeConsole" layout="${MicrosoftConsoleLayout}" />
	</targets>

	<!-- rules to map from logger name to target -->
	<rules>
		<!--All logs, including from Microsoft-->
		<logger name="Microsoft.AspNetCore*" minlevel="Trace" writeTo="allfile" />
		<logger name="Microsoft.EntityFrameworkCore.Database.Command" minlevel="Warn" writeTo="allfile" />
		
		<logger name="Microsoft.EntityFrameworkCore.Database.Command" minlevel="Trace" writeTo="effile" />
		
		<logger name="GerenciadorHospital.*" minlevel="Info" writeTo="apifile" />
		
		<logger name="Microsoft.EntityFrameworkCore.Database.Command" minlevel="Info" writeTo="lifetimeConsole, ownFile-web" final="true" />

		<!--Output hosting lifetime messages to console target for faster startup detection -->
		<logger name="Microsoft.Hosting.Lifetime" minlevel="Info" writeTo="lifetimeConsole, ownFile-web" final="true" />


		<!--Skip non-critical Microsoft logs and so log only own logs (BlackHole) -->
		<logger name="Microsoft.*" maxlevel="Info" final="true" />
		<logger name="System.Net.Http.*" maxlevel="Info" final="true" />

		<logger name="*" minlevel="Trace" writeTo="ownFile-web" />
	</rules>
</nlog>
```

> [!NOTE]
> Este arquivo contém minhas configurações, fique à vontade para mudar.

<p></p>

<li>Adicionar o seguinte código na Program.cs:</li>
<br/>

```C#
using NLog;
using NLog.Web;

var logger = NLog.LogManager.Setup().LoadConfigurationFromAppSettings().GetCurrentClassLogger();
logger.Debug("init main");

builder.Logging.ClearProviders();
builder.Host.UseNLog();
```

<li>Agora, para usá-lo, devemos apenas injetarmos o ILogger<NomeDaController> nos construtores desejados.</li>
</ul>

<br>

<h2>Resultado dos Logs no Arquivo Gerado:</h2>

```
2024-04-30 15:00:56.7665		| INFO  |		S_Consulta: Busca de consulta com ID: 26 realizada.
2024-04-30 15:01:05.3296		| INFO  |		S_Convenio: Os valores foram atribuídos no construtor da Service
2024-04-30 15:01:05.3296		| INFO  |		S_Convenio: Os valores foram atribuídos no construtor da Controller
2024-04-30 15:01:05.3618		| INFO  |		S_Convenio: Busca de todos os convênios realizada.
2024-04-30 15:01:19.5482		| INFO  |		S_Laudo: Os valores foram atribuídos no construtor da Service
2024-04-30 15:01:19.5782		| INFO  |		S_Laudo: Busca do documento do convênio com ID: 20, foi realizada.
2024-04-30 15:04:31.1869		| INFO  |		S_Consulta: Os valores foram atribuídos no construtor da Service.
2024-04-30 15:04:31.1869		| INFO  |		S_Consulta: Os valores foram atribuídos no construtor da Controller.
2024-04-30 15:04:31.4993		| INFO  |		S_Consulta: Busca de todas as consultas realizada.
```

> [!IMPORTANT]
> O resultado dos logs são personalizáveis, os resultados citados acima foram personalizados com tabulação e mensagens de erro personalizadas

> [!TIP]
> Você pode personalizar suas mensagens no arquivo criado anteriormente "nlog.config"