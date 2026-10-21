# Portfólio Banco de Dados

<div align="center">
<img src="assets/portfolio_banner.png" alt="Tela Home do Sistema de Avaliação PACER" width="100%">
</div>
<br>

<details>
<summary><h4 style="display: inline">Índice</h3></summary>

- [Introdução](#introdução)
- [Visão Geral dos Projetos](#visão-geral-dos-projetos)
- [1º Semestre 2024-1](#1º-semestre-2024-1)
  - [Descrição](#descrição)
  - [Contribuições Individuais](#contribuições-individuais)
  - [Hard Skills](#hard-skills)
  - [Soft Skills](#soft-skills)
- [2º Semestre 2024-2](#2º-semestre-2024-2)
  - [Descrição](#descrição-1)
  - [Contribuições Individuais](#contribuições-individuais-1)
  - [Hard Skills](#hard-skills-1)
  - [Soft Skills](#soft-skills-1)
- [3º Semestre 2025-1](#3º-semestre-2025-1)
  - [Descrição](#descrição-2)
  - [Contribuições Individuais](#contribuições-individuais-2)
  - [Hard Skills](#hard-skills-2)
  - [Soft Skills](#soft-skills-2)
- [4º Semestre 2025-2](#4º-semestre-2025-2)
  - [Descrição](#descrição-3)
  - [Contribuições Individuais](#contribuições-individuais-3)
  - [Hard Skills](#hard-skills-3)
  - [Soft Skills](#soft-skills-3)
- [5º Semestre 2026-1](#5º-semestre-2026-1)
  - [Descrição](#descrição-4)
  - [Contribuições Individuais](#contribuições-individuais-4)
  - [Hard Skills](#hard-skills-4)
  - [Soft Skills](#soft-skills-4)
- [6º Semestre 2026-2](#6º-semestre-2026-2)

</details>

## Introdução 

Atualmente, estou no último semestre de Tecnologia em Banco de Dados pela FATEC São José dos Campos Prof. Jessen Vidal. Escolhi o curso de Banco de Dados pela grade de disciplinas que mesclam administração de Banco de Dados e desenvolvimento de Software, além da abordagem prática durante o curso.

Durante a graduação, desenvolvi conhecimentos em bancos de dados, engenharia de software e desenvolvimento de aplicações, além de experiência prática com projetos reais utilizando Scrum. 

Atuo como Analista de Dados na Quero Educação, trabalhando com Python, SQL, PySpark e Pandas em projetos de modelagem, processamento e análise de dados, incluindo KPIs, modelos preditivos, análises estatísticas e experimentos de precificação. Atualmente, busco me especializar em Engenharia de Dados, Analytics Engineering e Data Science, com foco em Estatística, testes de hipóteses e análise experimental.

## Visão Geral dos Projetos

| Semestre | Equipe | Projeto | Parceiro | Meu papel | Stack principal | Repositório |
|:---:|:---|:---|:---|:---|:---|:---:|
| 1º · 2024-1 | AlphaCode | Calculadora Científica | CADI · Fatec SJC | Scrum Master e Dev | TypeScript, JavaScript, HTML/CSS | [🔗](https://github.com/GustavoNMendes01/fatec-API-01) |
| 2º · 2024-2 | AlphaCode | Sistema de Avaliação PACER | CADI · Fatec SJC | Scrum Master e Dev | Java, JavaFX, PostgreSQL, JDBC | [🔗](https://github.com/felpzreiz/API-Sistema-de-Avaliacao-PACER) |
| 3º · 2025-1 | Steam Ducks | Pontual | Altave | Dev Front-end e Integração | Vue.js, Java/Spring Boot, Supabase | [🔗](https://github.com/Steam-Ducks/point-system) |
| 4º · 2025-2 | Steam Ducks | Trafegou | Prefeitura de SJC | Dev Full-Stack | Java/Spring Boot, Vue.js, TypeScript, Docker | [🔗](https://github.com/Steam-Ducks/traffic-monitoring-system) |
| 5º · 2026-1 | Steam Ducks | SCAR | SIATT | Dev Full-Stack (foco em Dados) | Python/Django, FastAPI, PostgreSQL, AWS S3, Vue.js, Docker | [🔗](https://github.com/Steam-Ducks/strategic-cost-analytics) [🔗](https://github.com/Steam-Ducks/sca-api) |
| 6º · 2026-2 | Steam Ducks | Akpedia | Akaer | — | — | — |

## 1º - Semestre 2024 - 1

**Equipe:** AlphaCode &nbsp;·&nbsp; **Projeto:** Calculadora Científica &nbsp;·&nbsp; **Parceiro:** CADI — Fatec São José dos Campos <br>
**Meu papel:** Scrum Master e Desenvolvedor &nbsp;·&nbsp; **Repositório:** [fatec-API-01](https://github.com/GustavoNMendes01/fatec-API-01)

### Descrição

**Parceiro:** O CADI (Centro de Aprendizagem em Desenvolvimento e Integração) é o núcleo da Fatec São José dos Campos responsável por conduzir a Aprendizagem por Projetos Integrados. Ele atua como cliente dos projetos que ainda não têm empresa externa vinculada, definindo o escopo, acompanhando as sprints e avaliando as entregas com o mesmo rigor de um parceiro de mercado.

**Problema:** No primeiro semestre, nenhum integrante da equipe tinha experiência anterior com programação nem com trabalho em equipe orientado a processo. A demanda do CADI era formar essa base: exercitar a construção de algoritmos do zero e, ao mesmo tempo, colocar oito pessoas para entregar um mesmo produto sob Scrum, com backlog, sprints e cerimônias.

**Solução:** Uma calculadora científica capaz de executar, além das quatro operações básicas, cálculo fatorial, resolução de equações de 2º grau, conversão entre bases numéricas, concatenação de strings e juros simples e compostos. O desenvolvimento aconteceu em quatro sprints: começamos escrevendo os algoritmos em pseudocódigo no VisualG, para amadurecer a lógica sem a barreira da sintaxe, e depois reescrevemos todo o produto em TypeScript, com uma interface web em HTML e CSS.

### Contribuições Individuais

<details>
    <summary><b>Liderança da equipe como Scrum Master</b></summary><br>
        <p>
            Este foi meu primeiro contato com a metodologia ágil e, como Scrum Master, fui responsável por conduzir as cerimônias, dividir as tarefas entre oito integrantes e manter o backlog do produto e o backlog por sprint documentados no README. Boa parte dos meus commits do semestre é justamente de documentação: registrar prioridade, sprint de entrega e status de cada tarefa foi o que deu visibilidade do andamento para a equipe toda.
        </p>
</details>
<br>

<details>
    <summary><b>Menu e operações básicas</b></summary><br>
        <p>
            Desenvolvi o código do menu de navegação da calculadora, que é a porta de entrada do sistema e direciona o usuário para cada operação, e implementei as operações matemáticas básicas. Foi o alicerce sobre o qual o restante do time construiu as funções mais complexas.
        </p>
</details>
<br>

<details>
    <summary><b>Juros simples e compostos</b></summary><br>
        <p>
            Implementei a funcionalidade de cálculo de juros simples e compostos, traduzindo as fórmulas de matemática financeira em código e tratando os diferentes cenários de entrada (capital, taxa e período).
        </p>
</details>
<br>

<details>
    <summary><b>Conversão de base numérica</b></summary><br>
        <p>
            Fui responsável pelo algoritmo de conversão entre bases numéricas, incluindo a conversão de base 8 para base 2. Também escrevi casos de teste específicos para validar números binários, garantindo que a conversão se comportasse corretamente antes da entrega da sprint.
        </p>
</details>
<br>

<details>
    <summary><b>Migração para TypeScript e organização do repositório</b></summary><br>
        <p>
            Participei da reescrita dos algoritmos de pseudocódigo para TypeScript, criando a estrutura da pasta <code>typescript</code> e os arquivos de operações e de integração com a interface. Também reorganizei o repositório em pastas por operação, substituindo o arquivo único inicial por uma estrutura navegável.
        </p>
</details>

### Aprendizados

#### <b>Hard Skills</b>

> Escala de proficiência: `Básico` uso pontual, com apoio · `Intermediário` uso autônomo no dia a dia · `Avançado` uso profissional recorrente, com decisões de design.

- **Lógica de Programação** — `Avançado` · construção de algoritmos do zero, com condicionais, laços e tratamento de entrada.

- **TypeScript e JavaScript** — `Básico` · reescrita do produto final em linguagem tipada, com organização em módulos.

- **HTML e CSS** — `Básico` · construção da interface web da calculadora.

- **Matemática Aplicada** — `Intermediário` · conversão entre bases numéricas e fórmulas de juros simples e compostos.

- **Git e GitHub** — `Avançado` · versionamento, organização de repositório e histórico de commits.

- **Documentação Ágil** — `Avançado` · escrita e manutenção de backlog do produto e backlog por sprint.

#### <b>Soft Skills</b>

<details>
    <summary><b>Liderança</b></summary><br>
        <p>
            Fui Scrum Master de uma equipe de oito integrantes, nenhum com experiência anterior em programação. Concentrar o desenvolvimento em mim seria mais rápido, mas dividi a calculadora em operações independentes e acompanhei cada dupla para destravar o que aparecia pelo caminho. As quatro sprints fecharam com todas as operações entregues e com todos tendo escrito código.
        </p>
</details>
<br>

<details>
    <summary><b>Planejamento</b></summary><br>
        <p>
            Na primeira sprint ninguém tinha clareza da divisão de tarefas e dois integrantes acabaram fazendo o mesmo trabalho. Passei a manter o backlog do produto e o de cada sprint no README, com prioridade, sprint de entrega e status. A equipe ganhou um ponto único de consulta do andamento e o retrabalho não voltou a acontecer.
        </p>
</details>
<br>

## 2º - Semestre 2024 - 2

<div align="center">
<img src="https://raw.githubusercontent.com/felpzreiz/API-Sistema-de-Avaliacao-PACER/main/documentacao/ImagesReadME/img.png" alt="Tela Home do Sistema de Avaliação PACER" width="600">
</div>
<br>

**Equipe:** AlphaCode &nbsp;·&nbsp; **Projeto:** Sistema de Avaliação PACER &nbsp;·&nbsp; **Parceiro:** CADI — Fatec São José dos Campos <br>
**Meu papel:** Scrum Master e Desenvolvedor &nbsp;·&nbsp; **Repositório:** [API-Sistema-de-Avaliacao-PACER](https://github.com/felpzreiz/API-Sistema-de-Avaliacao-PACER)

### Descrição

**Parceiro:** CADI — Centro de Aprendizagem em Desenvolvimento e Integração da Fatec São José dos Campos, núcleo que coordena a Aprendizagem por Projetos Integrados e atua como cliente do projeto. A demanda partiu da própria operação do CADI: o processo de avaliação por pares (PACER) que ele aplica a todas as equipes a cada sprint.

**Problema:** A avaliação por pares era conduzida manualmente. O professor precisava distribuir os formulários, recolher as notas de cada aluno sobre si mesmo e sobre os colegas de equipe e digitar tudo em planilha para calcular as médias por aluno e por critério. Além do tempo consumido, a digitação manual abria espaço para erro em uma nota que compõe a avaliação formal do estudante.

**Solução:** Uma aplicação desktop que dá autonomia ao processo. O professor cadastra os alunos, monta os grupos, define o calendário de sprints e os critérios de avaliação; os alunos se autoavaliam e avaliam os colegas ao final de cada sprint. O sistema calcula a média por aluno e por critério, eliminando a digitação manual e o retrabalho que ela gera. O produto foi desenvolvido em Java, com interface gráfica em JavaFX (Scene Builder) e banco de dados PostgreSQL acessado via JDBC. A gestão do projeto foi feita no Jira e no Miro.

### Contribuições Individuais

<details> 
    <summary><b>Liderança da equipe como Scrum Master</b></summary><br> <p> 
        Atuei como Scrum Master da equipe, organizando as cerimônias ágeis (daily, sprint planning e retrospectivas), auxiliando na remoção de impedimentos e garantindo que o time seguisse os princípios do Scrum. Também promovi a comunicação entre os membros e o foco no cumprimento dos prazos definidos para cada sprint, além de manter a documentação do projeto (README, backlog, Definition of Ready, Definition of Done e identidade visual) sempre atualizada.
    </p> 
</details>
<br> 

<details> 
    <summary><b>Conexão com o Driver do PostgreSQL para JDBC</b></summary><br><p> 
        Fui responsável por trabalhar na classe que criava a conexão entre o nosso banco de dados e o código do produto em Java, garantindo que a aplicação conseguisse se comunicar de forma estável com o PostgreSQL por meio do driver JDBC. Também escrevi o script de criação do banco utilizado pela equipe.
    </p> 
</details> 
<br> 

<details> 
    <summary><b>Classe DAO e camada de acesso a dados</b></summary><br> <p>
        Desenvolvi a classe DAO (Data Access Object), responsável por implementar as operações de CRUD (Create, Read, Update e Delete) no banco de dados, e uma classe dedicada a centralizar as operações SQL. Essa camada foi essencial para separar a lógica de acesso a dados da lógica de negócio, seguindo boas práticas de arquitetura, e passou por uma reorganização ao longo do projeto para agrupar as queries por responsabilidade.
    </p> 
</details>
<br>

<details> 
    <summary><b>Importação de turmas via CSV</b></summary><br> <p>
        Implementei a funcionalidade que permite ao professor carregar alunos e grupos a partir de um arquivo CSV, em vez de cadastrá-los um a um. O trabalho envolveu a leitura e o parse do arquivo, a persistência dos registros no banco e o retorno de mensagens claras de sucesso ou erro, incluindo cenários de arquivo com dados incompletos ou inválidos.
    </p> 
</details>
<br>

<details> 
    <summary><b>Gerenciamento de alunos e grupos</b></summary><br> <p>
        Desenvolvi as telas FXML e a lógica de gerenciamento de alunos e de grupos: cadastro, edição, exibição e remoção. Um ponto que exigiu atenção foi a regra que impede a exclusão de um grupo que ainda possui vínculos, evitando a perda de dados de avaliação já registrados. Também implementei o fluxo de login e a criação de senha dos usuários.
    </p> 
</details>
<br>

<details> 
    <summary><b>Queries analíticas e cálculo das médias</b></summary><br> <p>
        Escrevi as consultas SQL que sustentam a parte analítica do sistema: contagem de alunos por grupo, atribuição de pontuação por grupo, visualização das notas por sprint e o cálculo da média final. Também precisei corrigir uma query para contornar uma restrição de chave estrangeira que bloqueava a operação, e adicionei a coluna de Status na tabela de Sprint para viabilizar a regra que bloqueia a edição de critérios após o encerramento do período.
    </p> 
</details>
<br>

<details> 
    <summary><b>Fluxo de trabalho com Git</b></summary><br> <p>
        Mantive o fluxo de versionamento da equipe com uma branch por sprint (<code>sprint1</code> a <code>sprint4</code>) e integração à <code>main</code> por Pull Request. Isso manteve o histórico do repositório organizado por ciclo de entrega e deu à equipe um ponto de revisão antes de cada merge.
    </p> 
</details>

### Aprendizados

#### <b>Hard Skills</b>

- **Java** — `Intermediário` · implementação de classes e lógica de negócio.

- **JavaFX e FXML** — `Básico` · criação de interface gráfica com Scene Builder para interação do usuário.

- **PostgreSQL** — `Avançado` · manipulação e administração de banco de dados relacional.

- **JDBC** — `Intermediário` · conexão entre aplicação Java e banco de dados.

- **SQL** — `Avançado` · consultas com JOIN, agregações e cálculo de médias.

- **DAO** — `Intermediário` · implementação de CRUD com separação de responsabilidades.

- **Modelagem de Dados** — `Avançado` · construção do modelo DER e das restrições de integridade.

- **Jira e Miro** — `Avançado` · gestão de backlog e de tarefas da equipe.

#### <b>Soft Skills</b>

<details>
    <summary><b>Organização</b></summary><br>
        <p>
            No começo do projeto os commits iam direto para a <code>main</code>, e um merge malfeito custou à equipe o retrabalho de recuperar o código de dois integrantes. Criei um fluxo com uma branch por sprint (<code>sprint1</code> a <code>sprint4</code>) e integração à <code>main</code> apenas por Pull Request, documentando o passo a passo para quem nunca tinha usado versionamento. O histórico ficou legível por ciclo de entrega, o que ajudou a mostrar a evolução do produto na apresentação final.
        </p>
</details>

## 3º - Semestre 2025 - 1


<div align="center">
<img src="assets/pontual-tela-login.png" alt="Modelo relacional do banco de dados do Pontual" width="600">
</div>
<br>

<div align="center">
<img src="assets/pontual-registros-de-ponto.png" alt="Modelo relacional do banco de dados do Pontual" width="600">
</div>
<br>

<div align="center">
<img src="https://raw.githubusercontent.com/Steam-Ducks/point-system/main/documentation/assets/ModeloRelacionalBD.jpg" alt="Modelo relacional do banco de dados do Pontual" width="600">
</div>
<br>

**Equipe:** Steam Ducks &nbsp;·&nbsp; **Projeto:** Pontual &nbsp;·&nbsp; **Parceiro:** Altave <br>
**Meu papel:** Desenvolvedor Front-end, com forte atuação na integração com a API &nbsp;·&nbsp; **Repositório:** [point-system](https://github.com/Steam-Ducks/point-system)

> **Foco da minha atuação como Dev:** sem o chapéu de Scrum Master, este foi o semestre em que concentrei o tempo em código. Entreguei o espelho de ponto e o histórico de alterações em linha do tempo, os componentes de tabela e paginação reaproveitados em várias telas, a regra de jornada que atravessa a meia-noite e a integração do front-end com a API REST em Spring Boot.

### Descrição

**Parceiro:** Altave — empresa brasileira de tecnologia especializada em monitoramento inteligente por análise de vídeo com inteligência artificial. Atua em agronegócio, energia, óleo e gás, portos, mineração e defesa, setores em que boa parte da operação de campo é executada por equipes de empresas terceiras.

**Problema:** A Altave precisava controlar a jornada de colaboradores de empresas terceiras dentro de uma área de manutenção. Sem um sistema próprio, o acompanhamento das horas dessas equipes dependia de controle manual, o que dificultava auditar quem esteve em campo, por quanto tempo, e conferir o que era efetivamente cobrado ao final de cada manutenção.

**Solução:** A Pontual é uma aplicação web que centraliza o cadastro de empresas e profissionais, registra as marcações de ponto, permite filtrar as consultas por data, empresa e profissional, apresenta um dashboard com gráficos e possibilita a extração de relatórios para análise detalhada de cada manutenção. O front-end foi desenvolvido em Vue.js, o back-end em Java com Spring Boot expondo uma API REST, e o banco no Supabase, baseado em PostgreSQL. O repositório principal organiza o cliente e o servidor como submódulos Git (`ps-client` e `ps-server`), e a gestão do backlog foi feita no Jira.

### Contribuições Individuais

<details>
    <summary><b>Identidade Visual</b></summary><br>
        <p>
            A identidade visual do sistema foi criada no Figma, definindo cores, tipografia e componentes reutilizáveis. Esses componentes foram implementados no Vue.js, garantindo alinhamento entre design e código e uma linguagem visual consistente entre as telas.
        </p>
</details>
<br>

<details>
    <summary><b>Espelho de ponto e histórico de alterações</b></summary><br>
        <p>
            Minha entrega mais relevante do semestre. Desenvolvi as telas dinâmicas do espelho de ponto, permitindo que os gestores visualizassem os registros de cada colaborador com filtros por funcionário e intervalo de datas. Junto a isso, construí o histórico de alterações em formato de linha do tempo: cada edição em um registro — horário alterado, responsável pela modificação e data — fica registrada de forma clara e rastreável. Foi um trabalho iterativo, que passou pela criação do modal de registros, pelo redesenho da tabela de histórico e pela conexão com o endpoint que serve esses dados, trazendo transparência e auditabilidade ao sistema.
        </p>
</details>
<br>

<details>
    <summary><b>Componentes de tabela e paginação</b></summary><br>
        <p>
            Implementei a paginação e customizei os componentes de DataTables usados nas listagens do sistema, adequando o comportamento padrão da biblioteca à identidade visual e às necessidades de navegação do produto. Esses componentes se tornaram base para várias telas da aplicação.
        </p>
</details>
<br>

<details>
    <summary><b>Regras de negócio e máscaras de entrada</b></summary><br>
        <p>
            Tratei a regra de jornada que atravessa a meia-noite, um caso que quebrava o cálculo de horas trabalhadas por assumir que entrada e saída ocorriam no mesmo dia. Também implementei a máscara monetária nos formulários de funcionário, incluindo o formulário de edição, garantindo que o valor-hora fosse digitado e persistido em formato consistente.
        </p>
</details>
<br>

### Aprendizados

#### <b>Hard Skills</b>

- **Vue.js** — `Intermediário` · desenvolvimento de aplicações web interativas e componentizadas.

- **JavaScript** — `Intermediário` · criação de interfaces dinâmicas e responsivas.

- **Integração Front-end/Back-end** — `Avançado` · consumo de endpoints REST expostos por uma API em Java com Spring Boot.

- **UI/UX Design** — `Básico` · aplicação de identidade visual (cores, tipografia e componentes).

- **Figma to Code** — `Básico` · tradução de protótipos do Figma para componentes Vue.js.

- **Rastreabilidade** — `Avançado` · implementação de histórico de alterações em linha do tempo.

- **Supabase e PostgreSQL** — `Intermediário` · consumo de dados de um banco relacional gerenciado.

- **Git com Submódulos** — `Intermediário` · trabalho em repositório com cliente e servidor versionados separadamente.

#### <b>Soft Skills</b>

<details>
    <summary><b>Resolução de Problemas</b></summary><br>
        <p>
            Conferindo o cálculo de horas trabalhadas em uma amostra de registros, encontrei jornadas com total negativo. O código assumia que entrada e saída aconteciam no mesmo dia, o que falha no turno noturno, comum na operação de manutenção do cliente e pouco presente nos dados de teste. Tratei a jornada que atravessa a meia-noite e revisei os demais pontos de data e hora do sistema, já que o erro atingia uma das principais funcionalidades do produto.
        </p>
</details>
<br>

<details>
    <summary><b>Adaptabilidade</b></summary><br>
        <p>
            O espelho de ponto e o histórico de alterações passaram por três formatos em sprints seguidas: o modal de registros, o redesenho da tabela após o feedback de pouca legibilidade com muitos dados e uma nova integração quando o endpoint mudou de contrato. Preferi tratar cada retorno como informação nova sobre o problema a defender a versão que já estava pronta.
        </p>
</details>

## 4º - Semestre 2025 - 2

<div align="center">
<img src="https://raw.githubusercontent.com/Steam-Ducks/traffic-monitoring-system/main/assets/sprint1.gif" alt="Demonstração do Trafegou" width="600">
</div>
<br>

**Equipe:** Steam Ducks &nbsp;·&nbsp; **Projeto:** Trafegou &nbsp;·&nbsp; **Parceiro:** Prefeitura de São José dos Campos <br>
**Meu papel:** Desenvolvedor Full-Stack &nbsp;·&nbsp; **Repositório:** [traffic-monitoring-system](https://github.com/Steam-Ducks/traffic-monitoring-system)

> **Foco da minha atuação como Dev:** atuei nas duas pontas do produto. No back-end, modelei e implementei os indicadores de tráfego, o nível geral ponderado e as regras de disparo dos alertas, aplicando Strategy Pattern para manter o cálculo extensível; no front-end, desenvolvi a lógica dos gráficos do dashboard e os indicadores de tendência.

### Descrição

**Parceiro:** Prefeitura de São José dos Campos — administração pública municipal de uma das maiores cidades do interior paulista. A demanda partiu da área de mobilidade urbana, responsável por planejar e operar o trânsito do município.

**Problema:** A área de mobilidade recebia dados de tráfego em planilhas, mas não tinha como transformá-los em uma leitura contínua da situação da cidade. Faltava um critério objetivo para dizer qual região está crítica, uma forma de perceber a degradação no momento em que ela acontece — e não dias depois — e um registro do que foi feito em resposta a cada ocorrência.

**Solução:** O Trafegou é um portal de monitoramento inteligente de tráfego. O sistema processa os dados recebidos em planilhas CSV, calcula indicadores de mobilidade e atribui a cada região da cidade um nível de 1 (tráfego fluindo) a 5 (tráfego crítico), além de um índice consolidado geral. Tudo é apresentado em um dashboard georreferenciado, com mapa interativo e cards por região, e cada nota é auditável: o gestor consegue abrir o detalhamento dos indicadores que compõem a avaliação. Quando um nível crítico é atingido, o sistema dispara automaticamente um alerta vinculado a um protocolo de ação, que o gestor responde, registra as providências e encerra.

O back-end foi construído em Java com Spring Boot e o front-end em Vue.js com TypeScript, ambos containerizados com Docker e versionados como submódulos (`tms-server` e `tms-client`).

### Contribuições Individuais

<details>
    <summary><b>Modelagem e cálculo dos indicadores de tráfego</b></summary><br>
        <p>
            Trabalhei diretamente na parte analítica do produto. Implementei o cálculo da densidade de tráfego e da taxa de conformidade, criando as métricas agregadas na camada de consulta ao banco. Em seguida, expandi o modelo com novas métricas e implementei o nível geral ponderado, que combina os indicadores com pesos diferentes para produzir a nota consolidada de cada região. Também identifiquei e corrigi um erro no cálculo de um dos indicadores que distorcia a classificação.
        </p>
</details>
<br>

<details>
    <summary><b>Implementação de Strategy Pattern para os indicadores</b></summary><br>
        <p>
            Em vez de acumular condicionais para cada tipo de indicador, estruturei os indicadores atrás de uma interface comum aplicando o Strategy Pattern. Cada métrica passou a ser uma implementação independente, o que permitiu adicionar novos indicadores ao cálculo do nível sem alterar o código já existente — importante em um projeto em que o modelo de cálculo evoluiu a cada sprint.
        </p>
</details>
<br>

<details>
    <summary><b>Endpoints e camadas do back-end</b></summary><br>
        <p>
            Desenvolvi funcionalidades atravessando toda a arquitetura em camadas do Spring Boot: nova query no repository, novo método no service e criação do controller com o DTO correspondente para expor os dados ao front-end de forma desacoplada da entidade de banco.
        </p>
</details>
<br>

<details>
    <summary><b>Sistema de alertas</b></summary><br>
        <p>
            Implementei as verificações de nível que determinam o disparo dos alertas automáticos, garantindo que uma região só gere notificação quando efetivamente atinge um patamar crítico — evitando tanto alertas perdidos quanto ruído por disparos indevidos.
        </p>
</details>
<br>

<details>
    <summary><b>Dashboard e visualização de dados</b></summary><br>
        <p>
            No front-end, fiz a conexão entre back-end e interface e desenvolvi a lógica dos gráficos do dashboard: velocidade média semanal, velocidade por hora e taxa de conformidade. Na sprint final, construí os utilitários de tendência e o indicador que mostra se cada métrica está melhorando ou piorando em relação ao período anterior: funcionalidade que responde diretamente à necessidade do gestor de saber se as ações tomadas surtiram efeito.
        </p>
</details>

### Aprendizados

#### <b>Hard Skills</b>

- **Java e Spring Boot** — `Intermediário` · desenvolvimento em arquitetura de camadas (Controller, Service, Repository e DTO).

- **Strategy Pattern** — `Intermediário` · design orientado a interfaces para tornar o cálculo de indicadores extensível.

- **SQL** — `Avançado` · queries com métricas agregadas e séries temporais sobre dados de tráfego.

- **Modelagem de Indicadores** — `Avançado` · definição de fórmulas, pesos e thresholds de categorização.

- **Regras de Alerta** — `Intermediário` · disparo automático por threshold vinculado a protocolos de ação.

- **Vue.js e TypeScript** — `Intermediário` · desenvolvimento de front-end tipado.

- **Visualização de Dados** — `Avançado` · gráficos de velocidade, conformidade e tendência período a período.

- **Docker** — `Intermediário` · containerização do cliente e do servidor.

- **Git com Submódulos** — `Intermediário` · trabalho simultâneo em dois repositórios versionados no projeto principal.

- **Jira** — `Avançado` · gestão de tarefas e rastreabilidade das entregas por card.

#### <b>Soft Skills</b>

<details>
    <summary><b>Pensamento analítico</b></summary><br>
        <p>
            Depois de rodar o cálculo dos indicadores sobre a base completa, conferi a classificação região por região e uma delas aparecia como crítica mesmo com os dados de velocidade indicando trânsito fluindo. Como nada acusava erro, refiz o cálculo à mão e encontrei a distorção na fórmula de um dos indicadores, que corrigi antes de revalidar as demais regiões.
        </p>
</details>
<br>

<details>
    <summary><b>Tradução de negócio para métrica</b></summary><br>
        <p>
            A demanda da Prefeitura era saber onde o trânsito estava ruim, o que não se implementa da forma como chegou. Junto com a equipe, decompus o pedido em indicadores mensuráveis a partir dos dados disponíveis e implementei o nível geral ponderado, que consolida esses indicadores em uma nota de 1 a 5 por região. Mantive a nota auditável, com o detalhamento do que a compõe, porque um número sem explicação não sustenta decisão em gestão pública.
        </p>
</details>
<br>

## 5º - Semestre 2026 - 1

<div align="center">
<img src="https://raw.githubusercontent.com/Steam-Ducks/strategic-cost-analytics/main/assets/sprint-1/dashboard-1.png" alt="Dashboard do SCAR" width="600">
</div>
<br>

**Equipe:** Steam Ducks &nbsp;·&nbsp; **Projeto:** SCAR &nbsp;·&nbsp; **Parceiro:** SIATT <br>
**Meu papel:** Desenvolvedor Full-Stack, com foco em Engenharia de Dados &nbsp;·&nbsp; **Repositórios:** [strategic-cost-analytics](https://github.com/Steam-Ducks/strategic-cost-analytics) e [sca-api](https://github.com/Steam-Ducks/sca-api)

> **Foco da minha atuação como Dev:** construí sozinho a fonte de dados do projeto (`sca-api`, com FastAPI e AWS S3) e, do outro lado do contrato, a extração para a camada bronze do Data Warehouse, a auditoria do ETL, a tabela gold de evolução de custos com o endpoint que a expõe e a exportação de relatórios no front-end. A atuação em qualidade e CI veio somada a essas entregas de código, não no lugar delas.

### Descrição

**Parceiro:** SIATT — Sistemas Integrados de Alto Teor Tecnológico, empresa brasileira de defesa especializada em sistemas embarcados críticos e mísseis inteligentes, responsável por iniciativas como o MANSUP, míssil antinavio de superfície desenvolvido para a Marinha do Brasil. É um setor regulado, de contratos longos e orçamentos plurianuais.

**Problema:** Os dados de custo dos programas estratégicos da SIATT estavam espalhados entre materiais, horas técnicas, projetos e orçamento, em fontes separadas. Sem uma base consolidada, responder a perguntas básicas de gestão — quanto este projeto já consumiu em materiais, qual o desvio em relação ao orçado, quais projetos estão em risco de estouro — exigia trabalho manual de consolidação, e a resposta chegava tarde demais para mudar a decisão.

**Solução.** O SCAR (Sistema de Controle e Acompanhamento de Recursos) é um Data Warehouse com uma plataforma analítica sobre ele. A solução consolida dados de materiais, horas técnicas, projetos, programas e indicadores orçamentários, permitindo análise multidimensional por tempo, programa, projeto, material, colaborador e status financeiro. O sistema responde a perguntas como: quanto cada projeto gastou em materiais, qual o custo real consolidado por programa, como os custos evoluem ao longo do tempo, qual o desvio percentual em relação ao orçamento e quais projetos estão em risco de estouro.

A stack foi Python com Django no back-end, PostgreSQL como Data Warehouse, Vue.js com TypeScript no front-end, Docker para containerização e GitHub Actions para integração contínua. Todo o código entrou na `main` por Pull Request, com revisão da equipe.

### Contribuições Individuais

<details>
    <summary><b>API de simulação da fonte de dados (FastAPI + AWS S3)</b></summary><br>
        <div align="center">
        <img src="assets/s3.png" alt="Dashboard do SCAR" width="600">
        </div>
        <br>
        <p>
            Os dados da SIATT chegavam até nós como um pacote de arquivos CSV, mas o cenário que queríamos exercitar no Data Warehouse era o de ingestão a partir de uma API. Para isso construí, sozinho, o repositório <code>sca-api</code>, que passou a ser a fonte HTTP consumida pelo nosso pipeline.
        </p>
        <p>
            O trabalho teve duas partes. Primeiro, um notebook de migração que descompacta os CSVs originais, lê cada arquivo com <code>pandas</code>, converte para <b>Parquet</b> com compressão Snappy e envia para um bucket <b>Amazon S3</b> usando <code>boto3</code>, com tratamento de erro por arquivo e limpeza dos temporários locais. Optei por Parquet no lugar de servir o CSV cru justamente por ser um formato colunar e comprimido, mais próximo do que se encontra em um cenário analítico real.
        </p>
        <p>
            Depois, a API em <b>FastAPI</b> servida por Uvicorn, com três rotas: um <i>health check</i>, uma que lista os objetos disponíveis no bucket e uma que lê um Parquet específico do S3 e devolve os registros em JSON, com tratamento de exceção na resposta. As credenciais da AWS ficaram fora do código, carregadas por variáveis de ambiente.
        </p>
</details>
<br>

<details>
    <summary><b>Extração de dados e camada bronze do Data Warehouse</b></summary><br>
        <p>
            Com a fonte no ar, implementei a extração de dados dessa mesma API para as tabelas de <i>staging</i> no schema <b>bronze</b> do Data Warehouse — a primeira etapa do pipeline e a fundação sobre a qual todas as camadas seguintes foram construídas. O trabalho envolveu o consumo da API, a modelagem das tabelas de staging e a carga dos dados brutos preservando a fonte original. Ter construído os dois lados me deu uma visão rara para um projeto acadêmico: a de quem produz e a de quem consome o mesmo contrato de dados.
        </p>
</details>
<br>

<details>
    <summary><b>Auditoria e observabilidade do ETL</b></summary><br>
        <p>
            Minha contribuição mais densa do semestre. Criei a tabela <code>audit.execution_logs</code>, que armazena os dados de cada execução do processo de ETL — objetivo, horário de início, duração e resultado — e implementei as funções de auditoria não apenas na camada bronze, mas também na silver. Também criei o model <code>AuditLogExec</code> para que esses registros pudessem ser consumidos por um dashboard. Sem isso, uma falha silenciosa no pipeline só apareceria quando um número saísse errado no relatório final; com a auditoria, ela aparece na origem.
        </p>
</details>
<br>

<details>
    <summary><b>Análise da evolução de custos ao longo do tempo</b></summary><br>
        <p>
            Construí a tabela <b>gold</b> que sustenta a análise da evolução de custos ao longo do tempo, incluindo os testes da camada gold, e em seguida implementei o endpoint que expõe esses dados para o front-end, com a configuração necessária e testes de qualidade. Essa entrega cobriu o caminho completo de uma pergunta de negócio: da modelagem dimensional ao dado disponível na tela.
        </p>
</details>
<br>

<details>
    <summary><b>Endpoints e correções na API</b></summary><br>
        <p>
            Implementei o endpoint de auditoria com filtro por período, que alimenta o dashboard de acompanhamento do ETL. Também fui responsável por correções em endpoints já existentes: o filtro de data no endpoint de custos e a coluna de timestamp que impedia o endpoint consolidado de expor os dados corretamente.
        </p>
</details>
<br>

<details>
    <summary><b>Exportação de relatórios em Excel e CSV</b></summary><br>
        <p>
            No front-end, implementei a exportação para Excel em todas as páginas analíticas do sistema — Dashboard, Consolidado, Horas Técnicas, Materiais e Orçamento — integrando a biblioteca <code>xlsx</code> ao projeto. Também corrigi o exportador CSV existente, que apresentava inconsistências na geração dos arquivos. É uma funcionalidade que parece simples, mas que é o que permite ao gestor levar o dado do sistema para dentro do processo decisório dele.
        </p>
</details>
<br>

<details>
    <summary><b>Fluxo de Qualidade do projeto (DevOps)</b></summary><br>
        <p>
            Além das entregas de código, fui responsável pelo fluxo de <b>Qualidade de Software</b> do projeto: definir os critérios que um trabalho precisava cumprir para ser considerado pronto e garantir que eles fossem aplicados de forma consistente ao longo de todas as sprints. Desenhei o fluxo completo, do refinamento da User Story pelo P.O. até o fechamento da sprint, mapeando onde cada verificação entra.
        </p>
        <p>
            Do lado técnico, os pontos de controle foram: <b>Pull Request com Code Review</b> obrigatório, para garantir qualidade e consistência do código; formatação padronizada com <b>Black</b>; e <b>testes unitários</b>, tudo validado automaticamente no fluxo de CI. O objetivo era assegurar que o sistema funcionasse corretamente tanto em nível de unidade isolada quanto em fluxos completos de usuário. Na prática, cada Pull Request aberto no projeto dispara um pipeline no GitHub Actions que encadeia lint e formatação (Ruff e Black), testes unitários com relatório de cobertura, testes de integração contra um PostgreSQL real, smoke test da aplicação e teste de carga com k6 antes de liberar o merge.
        </p>
        <p>
            Como camada de acompanhamento, usamos o <b>SonarQube</b> para centralizar as métricas de qualidade — cobertura, duplicidade e vulnerabilidades — sinalizando os pontos críticos que exigiam maior atenção em vez de deixá-los diluídos entre os Pull Requests.
        </p>
        <p>
            Também participei do ramo de <b>Qualidade de Processo</b>, conduzido junto ao Scrum Master: dailies com registro em ata, weeklies às quintas-feiras para alinhamento com S.M. e P.O., e acompanhamento de burndown, board e métricas de tempo no Jira (consultadas também via API) para identificar bloqueios antes que virassem gargalos. Toda a documentação, incluindo as atas, ficou centralizada no Confluence.
        </p>
        <br>
        <div align="center">
        <img src="assets/fluxo-qualidade.png" alt="Fluxo de qualidade do projeto SCAR" width="800">
        </div>
</details>

### Aprendizados

#### <b>Hard Skills</b>

- **Engenharia de Dados e ETL** — `Avançado` · construção de pipeline de extração, transformação e carga.

- **Arquitetura Medalhão** — `Avançado` · organização do Data Warehouse em camadas bronze, silver e gold.

- **Data Warehouse e Modelagem Dimensional** — `Avançado` · modelagem para análise multidimensional de custos.

- **Python** — `Avançado` · linguagem principal do back-end e do pipeline de dados.

- **Django** — `Básico` · criação de models e de endpoints REST.

- **PostgreSQL e SQL** — `Avançado` · consultas de consolidação de custos e séries temporais.

- **Observabilidade de Pipeline** — `Avançado` · auditoria de execuções com registro de objetivo, início e duração.

- **Testes de Qualidade de Dados** — `Intermediário` · validação das camadas do Data Warehouse.

- **FastAPI** — `Intermediário` · construção de API REST em Python para servir os dados de origem.

- **AWS S3** — `Básico` · armazenamento de objetos em nuvem e acesso programático via boto3.

- **Pandas** — `Intermediário` · conversão e manipulação dos datasets na migração para o S3.

- **Integração via API** — `Avançado` · construção da fonte de dados e consumo dela no pipeline de ingestão.

- **Gestão de Credenciais** — `Intermediário` · segredos em variáveis de ambiente, fora do versionamento.

- **Vue.js e TypeScript** — `Intermediário` · desenvolvimento das telas analíticas.

- **Exportação de Relatórios** — `Intermediário` · geração de arquivos XLSX e CSV a partir dos dados do sistema.

- **Docker e GitHub Actions** — `Intermediário` · containerização e pipeline de CI com lint, testes, smoke test e teste de carga.

- **Testes Automatizados** — `Intermediário` · testes unitários e de integração com relatório de cobertura validados no fluxo de CI.

- **SonarQube** — `Básico` · acompanhamento centralizado de cobertura, duplicidade e vulnerabilidades.

- **Padronização de Código** — `Avançado` · formatação e lint com Black e Ruff.

- **Jira e Confluence** — `Avançado` · acompanhamento de burndown e métricas de tempo, inclusive via API, e documentação das cerimônias.

#### <b>Soft Skills</b>

<details>
    <summary><b>Iniciativa</b></summary><br>
        <p>
            Os dados da SIATT chegaram como um pacote de CSVs e o caminho previsto era lê-los direto do disco, o que deixaria de fora a ingestão a partir de uma fonte externa, com rede, autenticação e falha de resposta. Propus construir essa fonte e assumi o trabalho em paralelo às minhas outras tarefas: criei o repositório <code>sca-api</code>, migrei os CSVs para Parquet em um bucket S3 e disponibilizei uma API em FastAPI. O pipeline da equipe passou a ser desenvolvido e testado contra uma ingestão HTTP real.
        </p>
</details>
<br>

<details>
    <summary><b>Rigor e rastreabilidade</b></summary><br>
        <p>
            Em uma execução do ETL um número saiu diferente do esperado e a equipe levou um bom tempo para descobrir em que etapa a divergência tinha surgido, porque não havia registro nenhum das execuções. Criei a tabela <code>audit.execution_logs</code>, com objetivo, início, duração e resultado de cada execução, implementei a auditoria nas camadas bronze e silver e criei o model <code>AuditLogExec</code> para levar esses dados a um dashboard. Falhas que antes só apareciam no relatório final passaram a ser vistas na origem.
        </p>
</details>
<br>

<details>
    <summary><b>Zelo pela qualidade</b></summary><br>
        <p>
            Assumi o fluxo de Qualidade de Software do projeto e precisei sustentar uma decisão que a equipe recebeu com resistência: Code Review e CI aprovada antes de qualquer merge, pelo receio de que isso atrasasse as entregas. Em vez de cobrar o critério a cada sprint, desenhei o fluxo do refinamento da User Story até o fechamento da sprint e automatizei as verificações no GitHub Actions, com lint, testes unitários e de integração, smoke test, teste de carga e SonarQube acompanhando as métricas. Automatizado, o padrão virou parte do processo e se sustentou até o fim do semestre.
        </p>
</details>
<br>

## 6º - Semestre 2026 - 2

> Em andamento.
