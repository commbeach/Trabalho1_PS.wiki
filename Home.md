<h1>Documentação do Projeto
<br>API de Gestão de Manutenção Preventiva</h1>
<h2>Equipe</h2>
<p>Luiz Zottich: Desenvolvedor</p>
<p>Lucas Lopes: Desenvolvedor</p>
<p>Mafe Mattos: Analista de Sistema, Desenvolvedor</p>
<p>Marlon Silva: Project Owner, Desenvolvedor</p>
<p>Wal Caldeira: Scrum Master, Desenvolvedor</p>
<h2>Objetivo Estratégico do Projeto</h2>
<p>O objetivo estratégico do projeto é definido pela seguinte frase:</p>
<b>“Automatizar e otimizar o processo de gestão de manutenção preventiva de equipamentos pesados, garantindo o cumprimento dos prazos de manutenção, facilitando o acompanhamento do status dos equipamentos e melhorando a eficiência operacional por meio de uma interface intuitiva e funcionalidades que integram todos os envolvidos no processo (gestores, operadores e mecânicos).”</b>
<h2>Resumo do Projeto</h2>
A empresa possui diversos equipamentos que requerem manutenções preventivas periódicas, específicas para cada modelo. Cada equipamento pode ter mais de uma unidade do mesmo modelo. As manutenções preventivas são determinadas por dois critérios principais: o Horímetro (tempo de utilização) ou o Odômetro (distância percorrida) do equipamento. Essas informações são registradas pelo operador do equipamento a cada uso.<br>
Cada tipo de manutenção inclui um conjunto de itens que precisam ser realizados, como troca de óleo, substituição de peças, entre outros. Quando um equipamento atinge o intervalo necessário para uma manutenção, uma Ordem de Serviço (OS) é gerada. Essa ordem especifica o tipo de manutenção a ser realizada e é enviada ao responsável pela execução da tarefa, o controlador da manutenção.<br>
O objetivo principal da aplicação é automatizar e gerenciar esse processo de manutenção preventiva, garantindo que as manutenções sejam realizadas dentro dos prazos estabelecidos, facilitando o acompanhamento da situação de cada equipamento.
<h1>Imersão do Projeto</h1>
<h2>Objetivo da Imersão</h2>
<p>A Imersão tem como objetivo entender o problema e, assim, determinar o Produto Mínimo e Viável (MVP, do inglês, Minimum Viable Product). Essa atividade ajuda no desenvolvimento do planejamento do projeto. Ao fim dessa atividade, a equipe sabe as funcionalidades mínimas que devem ser produzidas para atender as necessidades do público alvo do produto.</p>

<h2>Problemas que o Projeto Visa Resolver</h2>
<ul>
<li>Dificuldade de organização das manutenções preventivas</li>
<li>Perda dos prazos das manutenções preventivas</li>
</ul>

<h2>Pessoas que o Projeto Visa Ajudar</h2>
<p>O projeto tem como objetivo atender os seguintes tipos de pessoas:</p>
<ul>
<li>Gestores de Empresas de Equipamento Pesado</li>
<li>Operadores de Equipamento Pesado</li>
<li>Empresas que realizam manutenção em equipamentos pesados</li>
</ul>

<h2>Benefícios do Projeto</h2>
<ul>
<li>Facilita o controle dos Equipamentos e dos prazos de manutenção</li>
<li>Gerenciamento de inventário</li>
<li>Salva as Ordens de Serviço, permitindo a geração de relatórios</li>
</ul>

<h2>Produtos Semelhantes</h2>
<ul>
<li>Tractian</li>
<li>Infraspeak</li>
<li>Indysoft</li>
</ul>

<h2>Personas</h2>
<p>A Persona para o projeto é o Controlador de Manutenção e o Operador de Equipamentos. O Controlador de Manutenções terá como função cadastrar os equipamentos, itens, serviços e modelos, assim como as manutenções que serão vinculadas ao Operador. A partir disso, o Operador dos Equipamentos poderá informar o Odômetro ou Horímetro do Equipamento após sua utilização. Quando o equipamento se aproximar do requerimento para manutenção, será gerada uma Ordem de Serviço, que será enviada para o Controlador de Manutenção, que deverá enviá-la ao Mecânico. Posteriormente, o Controlador registrará no sistema a data de finalização da Ordem de Manutenção para que ela possa ser concluída.</p>

<h2>Soluções Encontradas</h2>
<p><strong>Diferencial do Projeto:</strong> Automatização da solicitação da Ordem de Serviço e interface intuitiva para utilização pelos Operadores.</p>

<h2>Backlog do Projeto</h2>
<p>Detalhamento do backlog a ser adicionado conforme o andamento do desenvolvimento do projeto.</p>
<h1>Tabela de Histórias de Usuário</h1>
<table border="1">
<thead>
<tr>
<th>ID</th>
<th>História do Usuário</th>
<th>MoSCoW</th>
<th>Importância</th>
<th>RoadMap</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>Controlador de Manutenção quer registrar equipamentos e manutenções</td>
<td>Must</td>
<td>1</td>
<td>Fase 1</td>
</tr>
<tr>
<td>2</td>
<td>Operador de equipamento quer cadastrar o Horímetro e Odômetro</td>
<td>Must</td>
<td>1</td>
<td>Fase 1</td>
</tr>
<tr>
<td>3</td>
<td>Controlador de Manutenção quer gerar automaticamente a Ordem de Serviço</td>
<td>Must</td>
<td>2</td>
<td>Fase 2</td>
</tr>
<tr>
<td>4</td>
<td>Controlador de Manutenção quer acessar as Ordens de Serviço em andamento</td>
<td>Must</td>
<td>2</td>
<td>Fase 2</td>
</tr>
<tr>
<td>5</td>
<td>Controlador de Manutenção quer concluir uma Ordem de Serviço</td>
<td>Must</td>
<td>1</td>
<td>Fase 2</td>
</tr>
<tr>
<td>6</td>
<td>Controlador de Manutenção quer acessar os Equipamentos que têm Manutenção Próxima</td>
<td>Could</td>
<td>3</td>
<td>Fase 3</td>
</tr>
<tr>
<td>7</td>
<td>Controlador de Manutenção quer um gráfico das Manutenções durante o ano</td>
<td>Could</td>
<td>3</td>
<td>Fase 3</td>
</tr>
</tbody>
</table>
<h1>Construção</h1>
<h2>Tecnologia Utilizada</h2>
A tecnologia utilizada foi o C#, fazendo uma API mínima com .NET. Escolhemos utilizar essa ferramenta porque foi a estudada em sala de aula e a que mais facilitaria a visualização do back-end sem precisar de front-end ou um software de banco de dados. 
<h2>Diagrama de Classe</h2>
<h3>Controle e DTO Layer</h3>
<p>[[https://github.com/commbeach/Trabalho1_PS/blob/main/imagem/Controller e DTO Layer.png|]]</p>
<h3>Model Layer</h3>
<p>[[https://github.com/commbeach/Trabalho1_PS/blob/main/imagem/Model Layer.png|]]</p>
<h3>Repository Layer</h3>
<p>[[https://github.com/commbeach/Trabalho1_PS/blob/main/imagem/Repository Layer.png|]]</p>
<h2>Diagrama de Casos se Uso</h2>
<p>[[https://github.com/commbeach/Trabalho1_PS/blob/main/imagem/imagem_2025-01-31_145524666.png|]]</p>
![](https://github.com/user-attachments/assets/7dc52e41-01fc-44d0-a9e6-099c84dd2002)

<h2>Diagrama de Projeto</h2>
<p>[[https://github.com/commbeach/Trabalho1_PS/blob/main/imagem/Model MVC.png|]]</p>

## Estrutura de Pastas MVC
```
Gerenciador_Manutencao/
├── Models/
│   ├── Entitiy/
│   │   ├── Equipamento.cs
|   |   ├── Item.cs
|   |   ├── Manutencao.cs
|   |   ├── Modelo.cs
│   │   └── OrdemServico.cs
│   └── DTO/
│       ├── RequestDTO/
|       |   ├── EquipamentoRequestDTO.cs
|       |   ├── ItemRequestDTO.cs
|       |   ├── ManutencaoRequestDTO.cs
|       |   ├── ModeloRequestDTO.cs
|       |   └── OrdemServicoRequestDTO.cs
│       └── ResponseDTO/
|           ├── EquipamentoResponseDTO.cs
|           ├── ItemResponseDTO.cs
|           ├── ManutencaoResponseDTO.cs
|           ├── ModeloResponseDTO.cs
|           └── OrdemServicoResponseDTO.cs
├── Controller/
│    ├── EquipamentoController.cs
|    ├── ItemResponseController.cs
|    ├── ManutencaoController.cs
|    ├── ModeloResponseController.cs
|    └── OrdemServicoResponseController.cs
├── Data/
│   └── AppDbContext.cs
├── Repository/
│   ├── Interfaces/
|   |   ├── IEquipamentoRep.cs
|   |   ├── IItemRep.cs
|   |   ├── IManutencaoRep.cs
|   |   ├── IModeloRep.cs
│   │   └── IOrdemServicoRep.cs
│   └── Implementacao/
|       ├── EquipamentoRep.cs
|       ├── ItemRep.cs
|       ├── ManutencaoRep.cs
|       ├── ModeloRep.cs
│       └── OrdemServicoRep.cs
├── Service/
│   ├── Interfaces/
|   |   ├── IEquipamentoServ.cs
|   |   ├── IItemServ.cs
|   |   ├── IManutencaoServ.cs
|   |   ├── IModeloServ.cs
│   │   └── IOrdemServicoServ.cs
│   └── Implementacao/
|       ├── EquipamentoServ.cs
|       ├── ItemServ.cs
|       ├── ManutencaoServ.cs
|       ├── ModeloServ.cs
│       └── OrdemServicoServ.cs
└── Program.cs
```

