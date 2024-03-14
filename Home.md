# Sprint 2

## Sobre a Sprint 2
Durante a Sprint 2, deverá ser usado o Git e GitLab assim como na Sprint 1. No repositório que está sendo utilizado para manter o código/objetos de aprendizado, uma nova branch deverá ser criada para o versionamento dos materiais referentes à Sprint 2, os materiais de estudo referentes à Sprint 1 deverão ser migrados para a Wiki do projeto Gitlab.

Durante a Sprint você terá oportunidade de:

* Criar um planejamento de testes onde você poderá pensar em uma estratégia de testes, suíte de casos de teste, prioridades, testes candidatos para automação e ferramentas;

* Fazer a análise de uma User Story para imaginar cenários de teste antes de ter qualquer outra documentação em mãos;

* Documentar cenários de teste e realizar análise de uma rota da API estudada através do uso de mapas mentais, combinando a análise da User Story com a documentação do Swagger;

* Criar issues relatando problemas encontrados ou sugestão de melhorias na API estudada;

* Mapear os cenários pensados durante o processo de planejamento e análise no Postman para poder realizar testes iniciais na API estudada.


## Dia 1: Conceitos HTTP, API REST, JSON, User Stories & Issues





### Atividade Complementar 2: Significado dos Status Code de API REST
Os códigos de status HTTP indicam o resultado de uma solicitação feita a uma API REST. Aqui estão as principais famílias e alguns códigos principais:

``
100 (Continue): Essa resposta provisória indica que o cliente deve continuar a solicitação ou ignorar a resposta se a solicitação já estiver concluída.
``

``
2xx (Success): Este código indica que o servidor recebeu e está processando a requisição, mas nenhuma resposta está disponível ainda.
``

``
200 (OK): A solicitação foi bem-sucedida. O significado do resultado de "sucesso" depende do método HTTP:
``

``
201 (Created): A requisição foi bem sucedida e um novo recurso foi criado como resultado. Esta é normalmente a resposta enviada após as solicitações POST ou algumas solicitações PUT.
``

``
204 (No Content): Não há conteúdo para enviar para esta solicitação, mas os cabeçalhos podem ser úteis. O agente do usuário pode atualizar seus cabeçalhos em cache para este recurso com os novos.
``

``
301 (Moved Permanently): A URL do recurso solicitado foi alterada permanentemente. A nova URL é fornecida na resposta.
``

``
304 (Not Modified): É usado para fins de cache. Ele informa ao cliente que a resposta não foi modificada, portanto, o cliente pode continuar a usar a mesma versão em cache da resposta.
``

``
400 (Bad Request): O servidor não pode ou não irá processar a solicitação devido a algo que é percebido como um erro do cliente (por exemplo, sintaxe de solicitação malformada, enquadramento de mensagem de solicitação inválida ou roteamento de solicitação enganosa).
``

``
401 (Unauthorized): Embora o padrão HTTP especifique "unauthorized", semanticamente, essa resposta significa "unauthenticated". Ou seja, o cliente deve se autenticar para obter a resposta solicitada.
``

``
403 (Forbidden): O cliente não tem direitos de acesso ao conteúdo; ou seja, não é autorizado, portanto o servidor está se recusando a fornecer o recurso solicitado. Ao contrário do 401 Unauthorized, a identidade do cliente é conhecida pelo servidor.
``

``
404 (Not Found): O servidor não pode encontrar o recurso solicitado. No navegador, isso significa que o URL não é reconhecido. Em uma API, isso também pode significar que o endpoint é válido, mas o próprio recurso não existe. Os servidores também podem enviar esta resposta em vez de 403 Forbidden para ocultar a existência de um recurso de um cliente não autorizado. Este código de resposta é provavelmente o mais conhecido devido à sua ocorrência frequente na web.
``

``
409 (Conflict): Esta resposta será enviada quando uma requisição conflitar com o estado atual do servidor.
``

``
500 (Internal Server Error): O servidor encontrou uma situação com a qual não sabe lidar.
``

``
502 (Bad Gateway): Essa resposta de erro significa que o servidor, enquanto trabalhava como um gateway para obter uma resposta necessária para lidar com a solicitação, obteve uma resposta inválida.
``

``
503 (Service Unavailable): O servidor não está pronto para manipular a requisição Causas comuns são um servidor em manutenção ou sobrecarregado. Note que junto a esta resposta, uma página amigável explicando o problema deveria ser enviada. Esta resposta deve ser usada para condições temporárias e o cabeçalho HTTP Retry-After deverá, se possível, conter o tempo estimado para recuperação do serviço. O webmaster deve também tomar cuidado com os cabeçalhos relacionados com o cache que são enviados com esta resposta, já que estas respostas de condições temporárias normalmente não deveriam ser postas em cache.
``

### Conceitos HTTP, API REST & JSON:

* HTTP é a sigla para Hypertext Transfer Protocol, ou Protocolo de Transferência de Hipertexto. Esse é o principal protocolo responsável pela transferência de dados na Internet, criando as bases necessárias para a conexão entre um cliente e um servidor.

* A API REST é uma interface que dois sistemas de computador usam para trocar informações de forma segura pela internet. A maioria das aplicações de negócios precisa se comunicar com outras aplicações internas e de terceiros para executar várias tarefas.

* É um formato de dados leve e de fácil leitura utilizado para troca de informações entre sistemas computacionais. Ele é frequentemente usado para transmitir dados entre um servidor e um cliente em aplicações web e móveis, embora também seja utilizado em diversos outros contextos.

### Definição de Pronto e Definição de feito (DoR e DoD)

DOR - Definition of Ready

O DOR, trata-se de uma listagem de requisitos que determinada história ou tarefa necessita para que possa estar apta a entrar no backlog da Sprint. Normalmente essa lista fica vinculada a tarefa e cada item é marcado com check se está atendido ou não.

DOD - Definition of Done

Ajuda o time a elencar os pontos necessários para que uma determinada tarefa seja classificada como concluída. Não existe uma definição de pronto oficial que deve ser seguida por todas as organizações e equipes de desenvolvimento, até porque, cada produto tem sua complexidade.

## Dia 2: Testes Estáticos (Swagger)

Swagger, o que é?

O Swagger é, basicamente, um conjunto de ferramentas que nos ajuda a fazer o design, ou seja, fazer a modelagem, a documentar e até gerar código para desenvolvimento de APIs.

![swagger](https://github.com/RauberDev/Sprint-1/assets/123962523/04835763-f6d6-4775-a382-3240ac8ddb24)

## Dia 3: Tipos de erros, validações e boas práticas em testes de API

### Validações e Boas práticas para testes de APIs

No primeiro vídeo fiz um teste básico para aprender a fazer o uso do Postman, pois eu nunca havia ouvido falar desse aplicativo. E no teste ocorreu tudo certo, desde os links usados corretamente onde estava com o status 200 (OK) e o link errado que aparecia o status 404 (Not Found) e o status 401 (Unauthorized) quando usei o link da Compass.

No segundo vídeo foi apresentado as Boas práticas para testar APIs

* Entender o projeto

![entenderoprojeto](https://github.com/RauberDev/Sprint-1/assets/123962523/1eb35757-ced1-47b6-a198-92fb76f4cbdf)

* Documentação

![endpoints](https://github.com/RauberDev/Sprint-1/assets/123962523/47e0fd73-5ff2-46a8-9735-8014542cd954)

* Validação

![validação](https://github.com/RauberDev/Sprint-1/assets/123962523/0f4d9883-21f9-4e72-b8ed-96ba48f04c58)

* Segurança

![segurança](https://github.com/RauberDev/Sprint-1/assets/123962523/d28ec10c-e0a2-4bbb-844d-eabc4e6753e1)

No terceiro vídeo foi ensinado a como fazer Testes Funcionais em API Rest

No quarto vídeo foi ensinado os Tipos de erros (Back-End)

* Gravidade

* Prioridade

* Risco

* Causado por documentação

* Causado por massa de dados

## Dia 4: Planejamento de testes

O planejamento de testes é uma etapa muito importante para todo processo de testes, é nele que realizamos o planejamento e deixamos claro para todo time as estratégias que serão seguidas durante a modelagem e execução dos testes

Vídeo 1, 2 e 3: Os processos de teste

1- Planejamento do teste;

2- Monitoramento e controle do teste;

3- Análise do teste;

4- Modelagem do teste;

5- Implementação do teste;

6- Execução do teste;

7- Conclusão do teste.

Sugestão de conteúdo de plano de teste:

1- Nome do projeto;

2- Resumo;

3- Pessoas envolvidas;

4- Funcionalidades ou Módulos a serem testados;

5- Local dos testes;

6- Recursos necessários;

7- Critérios usados;

8- Riscos;

9- Cronograma;

10- Como os resultados do teste serão divulgados.

Esses três vídeos apresentam o que são planejamentos de testes e no segundo vídeo são demonstrados exemplos do que deve ser feito.

### Planos de teste:

Do que se trata? Se trata de um plano de teste de software, destacando sua importância no processo de desenvolvimento de software, mostrando como elaborá-lo e exemplificando os itens que devem compor o referido documento.

Para que serve:

Orientar o gerente de projeto e/ou líder da equipe de teste na elaboração de um plano de teste para um sistema de software.

Em que situação o tema é útil:

Trata-se de uma prática regular na engenharia de software e ajuda na elaboração de um plano de teste, na definição dos itens que devem compor esse plano e justifica sua necessidade num processo de desenvolvimento de software.

* [DevMedia](https://www.devmedia.com.br/plano-de-teste-um-mapa-essencial-para-teste-de-software/13824)

## Dia 5: Cobertura de testes de APIs & Testes candidatos à automação

Um ponto importante que nós, enquanto QAs, precisamos prestar muita atenção é no levantamento de dados e métricas para avaliar e informar o time acerca da saúde do sistema baseado em fatos. Imagine o seu grau de maturidade a poder informar para o PO e demais colegas a porcentagem de cobertura dos testes, porcentagem relativa da cobertura de automação e a porcentagem sobre o que foi priorizado!

Vídeo 1, 2: Cobertura de testes API e Como cobrir a Cobertura de Testes de API Rest?

Ambos os vídeos apresentam como fazer o uso do aplicativo Postman e o aplicativo ServeRest

* [Medium](https://medium.com/revista-dtar/como-verificar-a-cobertura-de-testes-da-api-rest-9e2f745564b)

Testes candidatos à automação

Como selecionar os testes candidatos a automacao

1-comunicacao franca e honesta com o cliente;

2-elaborar uma lista de prioridades vinculadas ao segmento vinculado a aplicacao do cliente;

3-identificar os riscos ou seja, quais partes da aplicacao tem um risco maior.

No ultimo video apresenta um fluxo completo de compras.

Realizei todos os testes exatamente igual ao video e todos funcionaram perfeitamente.

![jira](https://github.com/RauberDev/Sprint-1/assets/123962523/be65f6cb-a65b-4bc4-ad8c-10f7af87899d)

## Dia 6: Introdução às atividades de análise de teste & Priorização em diferentes aplicações

### Vídeo 1: Como ser um Analista de QA de Sucesso!

"Analista QA é o responsável pelas atividades que garantem a qualidade nos processos de desenvolvimento"

Responsabilidades de um QA:

* Domínio de Arquitetura do Projeto;

* Planejar a estratégia de testes;

* Executar todos os tipos de testes;

* Análise de prós e contras dos planos de testes;

* Análise e revisão de códigos;

* Catalogar, periciar e documentar evidências;

* Configurar e criar processos;

* Conhecimentos técnicos da infra estrutura;

* Análise e documentação de questões e feedbacks.

[Vídeo 1](https://www.youtube.com/watch?v=eCmIALYTqPk)

### Vídeo 2: Priorização em diferentes aplicações. PT. 1

O vídeo apresenta testes necessários e essenciais para o funcionamento do site. Por exemplo:

* Se o produto vai para a sacola;

* Se o fluxo de acesso à página te impede de adicionar um item na sacola;

* Verificar se cadastrar o endereço, forma de entrega, forma de pagamento, realizar pagamento, etc está funcionando tudo corretamente.

Se o fluxo não funcionar corretamente ele bloqueia toda a realização do pedido.

[Vídeo 2](https://compasso.sharepoint.com/:v:/r/sites/qa/pb/java/Documentos%20Compartilhados/Sprint%202/01%20prioriza%C3%A7%C3%A3o%20de%20testes%20pt%201.mp4?csf=1&web=1&e=MqTuen&nav=eyJwbGF5YmFja09wdGlvbnMiOnt9LCJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTaGFyZVBvaW50RmlsZVZpZXdlciIsInJlZmVycmFsTW9kZSI6Im1pcyIsInJlZmVycmFsVmlldyI6InBvc3Ryb2xsLWNvcHlsaW5rIiwicmVmZXJyYWxQbGF5YmFja1Nlc3Npb25JZCI6IjRiNjJhNjIxLWFiOGQtNDBkNi05OGY4LWEwYTVlZmNjMjlkMyJ9fQ%3D%3D)

### Vídeo 3: Priorização em diferentes aplicações. PT. 2

O vídeo apresenta que em um site de pontos deve permitir que as pessoas possam comprar pontos e transferir pontos.

Além disso as pessoas devem conseguir resgatar dinheiro a partir dos pontos.

[Vídeo 3](https://compasso.sharepoint.com/:v:/r/sites/qa/pb/java/Documentos%20Compartilhados/Sprint%202/02%20prioriza%C3%A7%C3%A3o%20de%20testes%20pt%202.mp4?csf=1&web=1&e=spRNZu&nav=eyJwbGF5YmFja09wdGlvbnMiOnt9LCJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTaGFyZVBvaW50RmlsZVZpZXdlciIsInJlZmVycmFsTW9kZSI6Im1pcyIsInJlZmVycmFsVmlldyI6InBvc3Ryb2xsLWNvcHlsaW5rIiwicmVmZXJyYWxQbGF5YmFja1Nlc3Npb25JZCI6IjM3YTlmYTliLWYwYmUtNDhkZi04NmZiLWE0ZWYzOGM0MGI2NiJ9fQ%3D%3D)

### Vídeo 4: Priorização em diferentes aplicações. PT. 3

O vídeo apresenta o segmento da telefonia. Os portais online como a Vivo, tentam criar um atendimento on-line como se fosse algo físico.

Por exemplo o autoatendimento, eles disponibilizam a 2° via de conta móvel ou fixa, consulta de saldo, ativação da Conta Digital, recarga, etc.

[Vídeo 4](https://compasso.sharepoint.com/:v:/r/sites/qa/pb/java/Documentos%20Compartilhados/Sprint%202/03%20prioriza%C3%A7%C3%A3o%20de%20testes%20pt%203.mp4?csf=1&web=1&e=uXuX93&nav=eyJwbGF5YmFja09wdGlvbnMiOnt9LCJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTaGFyZVBvaW50RmlsZVZpZXdlciIsInJlZmVycmFsTW9kZSI6Im1pcyIsInJlZmVycmFsVmlldyI6InBvc3Ryb2xsLWNvcHlsaW5rIiwicmVmZXJyYWxQbGF5YmFja1Nlc3Npb25JZCI6IjZmZDg2MTNhLWJkMDctNDQ1My1iM2I2LWY5OTM5YzQ5ZWM5NSJ9fQ%3D%3D)

### Vídeo 5: Priorização em diferentes aplicações. PT. 4

O vídeo 5 apresenta a priorização dentro de demandas. Dentro de cada demanda específica já será necessário que seja determinado quais vão ser prioritários dentro de cada demanda

[Vídeo 5](https://compasso.sharepoint.com/:v:/r/sites/qa/pb/java/Documentos%20Compartilhados/Sprint%202/04%20prioriza%C3%A7%C3%A3o%20de%20testes%20pt%204.mp4?csf=1&web=1&e=Ll3gNJ&nav=eyJwbGF5YmFja09wdGlvbnMiOnt9LCJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTaGFyZVBvaW50RmlsZVZpZXdlciIsInJlZmVycmFsTW9kZSI6Im1pcyIsInJlZmVycmFsVmlldyI6InBvc3Ryb2xsLWNvcHlsaW5rIiwicmVmZXJyYWxQbGF5YmFja1Nlc3Npb25JZCI6IjExOTQ4OGViLWM5OTUtNDU3MC05YmM1LWY0MDUwZDA3ZmM3YyJ9fQ%3D%3D)

### Vídeo 6: Atividade

* Passo 1

![passo](https://github.com/RauberDev/Sprint-1/assets/123962523/69a95ac5-760f-4eec-97ec-d34a66b56557)

* Passo 2

![passo2](https://github.com/RauberDev/Sprint-1/assets/123962523/dfa2ed0b-09ca-4b38-94b0-a4ef089cc36a)

* Passo 3

![passo3](https://github.com/RauberDev/Sprint-1/assets/123962523/6c106333-d67f-47a6-9804-626560686908)

* Passo 4

![passo4](https://github.com/RauberDev/Sprint-1/assets/123962523/e3bcd04c-34b7-44e3-a885-d9e94d46a854)

* Passo 5

![passo5](https://github.com/RauberDev/Sprint-1/assets/123962523/27bb8864-6c12-4216-be34-1c2aae15c447)

* Passo 6

![passo6](https://github.com/RauberDev/Sprint-1/assets/123962523/d1fbab2c-c9b9-40b7-884f-b61c41dca8a7)

## Dia 7: Análise HTTP e API REST

### Mapa mental API

Atividade complementar:

![MindMap](https://github.com/RauberDev/Sprint-1/assets/123962523/4352f449-9938-4555-a732-bc23f9f309f6)

## Dia 8: Introdução ao Postman

### ATIVIDADE:

1) 
![questao1](https://github.com/RauberDev/Sprint-1/assets/123962523/3475e8bb-f4f4-4103-9c29-0f88ce3faf39)

2)
![questao2](https://github.com/RauberDev/Sprint-1/assets/123962523/968ff3d7-2a69-4e32-8e6a-d15bc0500b56)

3)

![questao3](https://github.com/RauberDev/Sprint-1/assets/123962523/d92a5680-09eb-41df-ab1c-071c744efb35)

As questões 4, 5 e 6 para mim não funcionaram, apenas apareciam erros que nas três primeiras questões não apareciam.






