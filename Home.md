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
