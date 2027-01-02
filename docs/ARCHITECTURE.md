# Personal Dictionary — arquitectura

Personal Dictionary separa conteúdo lexical, persistência, coordenação de interface, páginas, acções e apresentação.

## Princípios

- O domínio lexical não importa código de interface.
- A interface depende de contratos, não de implementações concretas.
- Cada página é uma feature registada; páginas opcionais podem ser desligadas.
- Cada acção de interface é registada por um módulo responsável.
- O shell não contém lógica de negócio.
- A persistência não é acoplada aos controllers.
- A falha de uma feature não deve impedir a renderização das restantes áreas.
- O armazenamento usa um único adaptador local e uma única estrutura versionada; não há fallback encadeado nem dados fictícios automáticos.

## Estrutura

- src/bootstrap: composição da aplicação, sequência de arranque, watchdog e verificações de integração.
- src/domain: modelos, validação e regras lexicais puras.
- src/data/ports: contratos de armazenamento.
- src/data/adapters: adaptador único de localStorage para a biblioteca local. O idioma e o tema globais são obtidos pelo bridge de preferências partilhadas da SOUTHSTABR; os dados do dicionário nunca são transferidos para cookies ou bancos de dados remotos.
- src/data: repositório, factory, formato local versionado, limpeza de caches de entrega obsoletos e cópias de segurança.
- src/app/core: estado, contratos e registos.
- src/app/controllers: operações e fluxos de utilizador.
- src/app/actions: despacho de acções declarativas.
- src/app/features: páginas e flags opcionais.
- src/app/shell: estrutura exterior, navegação e modais.
- src/app/views: apresentação das páginas.
- src/styles/foundation: tokens, normalização e base visual.
- src/styles/layout: estrutura e navegação.
- src/styles/components: componentes visuais e identidade.
- src/styles/reading: apresentação editorial e leitura.
- src/styles/responsive: pontos de quebra.
- src/styles/boot: tela de arranque, tipografia e animações.

## Composição

`bootstrap/main.ts` valida primeiro o acesso à área por meio do cliente `SouthstabrStudioAPI`, que consulta o Vanguard ingress. A resposta assinada pelo Obsidian fornece a identidade validada usada antes de instanciar `DictionaryApp`. `createDictionaryStore(userId)` exige esse identificador verificado e injecta um `DictionaryStore` cujo namespace local é exclusivo da conta. `boot-sequence.ts` coordena verificações de módulos e etapas de inicialização. A aplicação comunica o progresso por um contrato tipado e não importa o ecrã de arranque.

## Persistência

O repositório utiliza uma única chave versionada no localStorage: `personal-dictionary.library.v2`. Formatos locais anteriores são migrados apenas depois de uma leitura válida. Fragmentos antigos e um IndexedDB anterior são preservados até existir um importador confirmado. Entradas, colecções e preferências são gravadas no mesmo envelope JSON, reduzindo estados parcialmente escritos. A aplicação não cria dados de demonstração no primeiro arranque. A transferência entre navegadores é feita por exportação e importação manual de cópias JSON.

Se o navegador recusar o armazenamento local, a falha é apresentada directamente. Não existe fallback silencioso para IndexedDB ou memória temporária.

## Limpeza de legado

A limpeza remove apenas caches obsoletos do Personal Dictionary, desregista Service Workers de versões anteriores sem depender de uma rota fixa e elimina as chaves transitórias de diagnóstico. Não apaga dados lexicais antigos nem o IndexedDB anterior; esses dados ficam preservados até existir uma migração testada.

## Autorização central e limites de comunicação

- O Dicionário Pessoal não envia o conteúdo lexical, entradas, coleções, exercícios, histórico de estudo ou backups para Core, Engine, Obsidian ou D1. Esses dados permanecem no `localStorage` do navegador e nas exportações/importações manuais.
- A única verificação remota funcional do produto é `POST /access/check`, chamada pelo cliente dedicado `SouthstabrStudioAPI`. A resposta confirma sessão, estado da conta, plano e permissão familiar para a área Personal Dictionary; o Studio não usa um cliente global de identidade paralelo.
- A verificação acontece na inicialização, em alterações explícitas de sessão e ao retornar ao foco após o intervalo. A revalidação periódica é de cinco minutos, não uma consulta por edição ou por ação lexical.
- O Studio usa um cliente de acesso próprio (`SouthstabrStudioAPI`) que restringe as chamadas ao contrato de verificação do Personal Dictionary. Atualmente, o cliente usa o adaptador público Vanguard em `https://southstabr-vanguard.southstabr-api.workers.dev/access/check`, que assina a operação e a encaminha ao Obsidian. O Vanguard encaminha essa entrada ao Obsidian por meio de um Service Binding assinado, preservando o contrato de autorização e sem dar ao Studio acesso direto aos bancos.
- O Studio não mantém banco de conteúdo nem replica autenticação. O Dicionário continua local no navegador; somente a decisão de acesso é centralizada. A sessão HttpOnly é enviada com credenciais incluídas e nunca é exposta ao JavaScript. O endpoint antigo de identidade externa permanece removido; a autorização é feita exclusivamente pelo Obsidian.
- Se a verificação central falhar, o dicionário não abre; os dados locais não são apagados nem enviados como alternativa.

## Publicação

O Vite utiliza caminhos relativos para assets e manifestos, permitindo publicar o Personal Dictionary na raiz do seu próprio host sem depender de um prefixo de URL fixo. O workflow de qualidade valida o código. O workflow de publicação Vite é executado depois da rotina automática `pages build and deployment`, garantindo que o artefacto compilado seja publicado por último. O objectivo permanente é configurar GitHub Pages com origem GitHub Actions para remover a rotina Jekyll concorrente.

## Recuperação

Cada fronteira crítica é verificada antes da abertura da aplicação. O HTML mantém um watchdog independente do bundle principal. Se o JavaScript de produção não iniciar, a falha é identificada como problema de publicação ou entrega de assets, e não atribuída ao armazenamento local.
