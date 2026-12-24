# AGENTS.md

## Objetivo

ScoreFlow é uma aplicação para estudo de partituras. Permite importar PDFs, reconhecer notação musical, configurar BPM e acompanhar a execução por uma barra de progresso ou pelo destaque de compassos.

Este arquivo define as diretrizes para agentes e desenvolvedores que trabalham no repositório.

## Arquitetura

### Stack

- **Frontend:** Angular + TypeScript.
- **Backend:** NestJS + TypeScript.
- **Hospedagem de frontend e API:** Vercel.
- **Banco de dados:** PostgreSQL, inicialmente no Neon.
- **OMR:** Audiveris, executado como serviço de processamento independente.
- **Formato musical de intercâmbio:** MusicXML.
- **Renderização da partitura:** OpenSheetMusicDisplay.
- **Sincronização de andamento:** Web Audio API.
- **Experiência mobile:** interface responsiva e PWA inicialmente; avaliar Capacitor para aplicações nativas futuramente.

### Responsabilidades

- Angular cuida da interface, interação e apresentação da partitura.
- NestJS expõe a API, aplica regras de negócio e coordena operações.
- PostgreSQL armazena dados persistentes.
- Audiveris converte partituras PDF em MusicXML.
- OpenSheetMusicDisplay apresenta o MusicXML no frontend.
- A lógica de andamento e sincronização deve ser independente dos componentes visuais.
- O processamento OMR deve ser assíncrono e desacoplado da API HTTP. Não executar reconhecimento pesado dentro de uma requisição síncrona ou função HTTP da Vercel.
- O fluxo OMR deve permitir acompanhar estados como pendente, em processamento, concluído e falhou.

### Organização por domínio

Organize o código por funcionalidades e domínios, evitando estruturas genéricas que misturem responsabilidades. Domínios iniciais incluem usuários/autenticação, partituras, processamento OMR, execução/andamento e preferências.

Mantenha dependências direcionadas e evite dependências circulares. Separe domínio, aplicação e infraestrutura na medida em que isso trouxer clareza real, sem criar camadas cerimoniais.

## Clean Code

1. **Nomes significativos:** nomes de variáveis, funções, classes, interfaces e arquivos devem revelar intenção. Evite abreviações e nomes genéricos.
2. **Responsabilidade única:** cada função, método, classe e componente deve ter uma responsabilidade clara.
3. **Funções pequenas:** uma função deve fazer uma coisa, fazê-la bem e em um único nível de abstração.
4. **Baixo acoplamento:** prefira contratos explícitos e dependências injetadas.
5. **Alta coesão:** mantenha juntos os elementos que mudam pelo mesmo motivo.
6. **Evite duplicação:** reutilize regras e comportamentos comuns, sem criar abstrações artificiais.
7. **Simplicidade:** implemente a solução mais simples que atenda ao requisito; evite generalização prematura.
8. **Erros explícitos:** não esconda exceções nem retorne estados ambíguos. Forneça mensagens úteis sem expor dados sensíveis.
9. **Imutabilidade quando adequada:** evite alterações desnecessárias em estado compartilhado.
10. **Comentários úteis:** explique decisões e motivos não óbvios, não o funcionamento de código autoexplicativo.
11. **Código limpo:** remova código morto, imports não utilizados e valores mágicos.
12. **Constantes:** centralize valores configuráveis com nomes que expressem seu significado.

## Reutilização de código

- Antes de criar componente, serviço, helper ou utilitário, procure implementações existentes.
- Reaproveite componentes e serviços quando houver comportamento e contrato realmente compartilhados.
- Não copie regras de negócio entre telas, módulos ou camadas.
- Extraia código compartilhado quando existir uma abstração coerente.
- Não crie componentes excessivamente genéricos para casos apenas superficialmente semelhantes.
- Mantenha componentes de interface focados em apresentação e interação; regras de negócio ficam em serviços ou casos de uso apropriados.

## Interfaces, contratos e tipos

- Use interfaces ou tipos explícitos para contratos entre módulos e integrações.
- Prefira contratos pequenos e específicos, orientados ao consumidor.
- Evite `any`; modele dados externos como desconhecidos e valide-os na fronteira.
- Represente estados e resultados com tipos claros, incluindo sucesso, falha e processamento.
- Use `interface` ou `type` conforme a necessidade; não crie interfaces por formalidade.
- Isole integrações externas, como OMR, por contratos próprios. Não espalhe detalhes de provedores pelo domínio.

## Factories

- Use Factory quando a criação envolver regras, validação, configuração ou escolha entre implementações.
- A Factory deve centralizar a criação e devolver objetos válidos.
- Evite factories com muitos parâmetros sem significado.
- Não crie factories para objetos simples cuja instanciação direta seja mais clara.
- Para serviços e integrações do NestJS, prefira injeção de dependência.

## Frontend: Angular, Bootstrap e CSS

- Use Bootstrap como primeira opção para grid, espaçamento, tipografia, formulários, botões, navegação e componentes visuais.
- Antes de escrever CSS, verifique se Bootstrap ou uma classe utilitária existente resolve o requisito.
- Evite ao máximo CSS personalizado, estilos inline e repetição de valores visuais.
- CSS próprio só deve existir quando não houver solução adequada no Bootstrap ou houver necessidade visual específica justificada.
- Não adicione bibliotecas visuais sem necessidade e avaliação prévia.
- Mantenha componentes Angular pequenos e com responsabilidades claras.
- Evite lógica de negócio complexa em templates.
- Não manipule o DOM diretamente quando houver solução idiomática do Angular.
- Garanta responsividade para celular e desktop desde o início.

## Backend: NestJS

- Organize módulos por domínio e responsabilidade.
- Controllers cuidam do protocolo HTTP e delegam a execução.
- Services e casos de uso concentram a lógica da aplicação.
- Repositórios e adaptadores isolam acesso ao banco e serviços externos.
- Valide entradas nas fronteiras usando DTOs e mecanismos de validação do NestJS.
- Não exponha entidades internas ou detalhes do banco diretamente nas respostas da API.
- Use injeção de dependência e contratos para facilitar testes e substituição de infraestrutura.
- Não execute processamento OMR pesado em controllers ou funções HTTP.

## Banco de dados e arquivos

- PostgreSQL é a fonte persistente dos dados da aplicação.
- Alterações de schema devem ser feitas por migrations versionadas.
- Não altere o banco manualmente sem registrar a mudança em migration.
- Defina chaves, índices e restrições conforme as regras do domínio.
- Não armazene arquivos grandes diretamente no banco. Use armazenamento de objetos e persista referências e metadados.
- Nunca registre senhas, tokens ou conteúdo sensível em logs.

## Testes e qualidade

- Crie testes para regras de negócio, factories, serviços e integrações relevantes.
- Cubra cenários de sucesso, falha e limites.
- Prefira testes unitários rápidos e testes de integração para fronteiras importantes.
- Não dependa de serviços externos reais em testes unitários.
- Execute lint, testes e build relacionados às alterações antes de concluir.
- Não remova nem enfraqueça testes para fazer uma implementação passar.

## Segurança e configuração

- Segredos devem ficar em variáveis de ambiente ou no gerenciador de segredos da hospedagem.
- Nunca versione arquivos `.env` com credenciais.
- Valide arquivos enviados: tipo, tamanho e conteúdo esperado.
- Trate PDFs e resultados do OMR como entradas não confiáveis.
- Aplique autenticação e autorização no backend; não confie apenas nos controles da interface.
- Restrinja o acesso a partituras e resultados ao usuário autorizado.

## Fluxo de trabalho dos agentes

1. Leia este arquivo e a documentação relevante antes de alterar código.
2. Inspecione a estrutura existente e procure soluções já implementadas.
3. Entenda o requisito e identifique o domínio afetado.
4. Faça a menor alteração coerente que resolva o problema.
5. Preserve padrões e contratos existentes, salvo motivo explícito para alterá-los.
6. Não adicione dependências sem justificar a necessidade.
7. Não invente funcionalidades, regras de negócio ou configurações.
8. Atualize documentação e testes quando necessário.
9. Informe arquivos alterados, decisões relevantes e validações executadas.
10. Se uma ambiguidade puder alterar arquitetura, dados ou comportamento, pergunte antes de assumir.

## Regra geral

Priorize código simples, legível, testável e reutilizável. Evite complexidade prematura. Mantenha a arquitetura preparada para evoluir sem exigir infraestrutura própria no MVP.
