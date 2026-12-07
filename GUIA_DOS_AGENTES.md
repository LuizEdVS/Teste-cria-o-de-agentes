# Guia dos agentes de IA

Este documento explica os agentes do repositório **[Teste-cria-o-de-agentes](https://github.com/LuizEdVS/Teste-cria-o-de-agentes)**, criado por **[Luiz Eduardo](https://github.com/LuizEdVS)** para aprender a criar, orientar e utilizar agentes de inteligência artificial.

O guia é material de consulta. Os exemplos são sugestões de pedidos, e não comandos executados ao abrir este arquivo.

## 1. O que é um agente neste projeto

Neste repositório, cada agente é definido por um arquivo com nome, descrição e instruções para uma especialidade. Essas instruções orientam um modelo de IA quando um ambiente compatível carrega a configuração.

Um agente pode analisar materiais, planejar tarefas e produzir entregas com as ferramentas disponíveis. Um programador precisa acessar o código para editá-lo. Um editor de vídeo precisa receber as gravações e ter ferramentas de edição para exportar um vídeo.

Escrever uma especialidade no arquivo não treina um novo modelo nem garante conhecimento perfeito. Os resultados dependem do modelo, das instruções, dos materiais fornecidos, das ferramentas e da revisão humana.

## 2. Agentes disponíveis

As definições ficam na pasta **[.codex/agents](.codex/agents)**. A tabela descreve as responsabilidades encontradas nos arquivos consultados em **7 de dezembro de 2026**.

| Agente e arquivo | O que faz | Quando usar | Entrega esperada |
| --- | --- | --- | --- |
| [coordenador](.codex/agents/coordenador.toml) | Organiza a equipe de jogos, divide tarefas e verifica a integração | Quando o pedido envolve várias especialidades | Plano, tarefas com responsáveis, dependências e balanço das entregas |
| [roteirista](.codex/agents/roteirista.toml) | Cria histórias, personagens, missões, diálogos e consequências das escolhas | Ao definir o conteúdo narrativo | Textos de tela e eventos que cada escolha deve provocar |
| [jogabilidade](.codex/agents/jogabilidade.toml) | Define mecânicas, controles, desafios, progressão e balanceamento | Ao transformar uma ideia em regras jogáveis | Regras em ordem de execução, valores iniciais e cenários de teste |
| [arte](.codex/agents/arte.toml) | Desenvolve direção visual, personagens, cenários, animações e interface | Ao planejar ou produzir o visual | Recursos gráficos quando houver ferramentas, ou especificações identificadas como tal |
| [programador](.codex/agents/programador.toml) | Implementa regras e integra história, arte e som | Quando há funcionalidades para construir ou corrigir | Arquivos alterados, instruções para executar e verificações realizadas |
| [som](.codex/agents/som.toml) | Planeja trilha, efeitos e respostas sonoras às ações | Ao definir a identidade sonora e sua integração | Tabela de eventos sonoros e indicação dos áudios produzidos ou pendentes |
| [testes](.codex/agents/testes.toml) | Verifica regras, reproduz falhas e retesta correções | Quando existe uma versão para avaliar | Cenários com resultado esperado e observado, falhas e testes pendentes |
| [diretor-roblox](.codex/agents/diretor-roblox.toml) | Orienta pesquisa de tendências, conceitos e desenvolvimento para Roblox | Ao planejar um jogo Roblox e organizar sua produção | Comparação de ideias, direção do projeto e tarefas da equipe, após corrigir o arquivo atual |
| [editor-tiktok](.codex/agents/editor-tiktok.toml) | Trabalha vídeos verticais, ritmo, reenquadramento, legendas e áudio | Ao adaptar gravações para TikTok | Vídeo quando houver renderização, SRT, lista de cortes e alternativas de abertura |
| [editor-youtube](.codex/agents/editor-youtube.toml) | Organiza vídeos longos com narrativa, continuidade e clareza | Ao editar conteúdo para YouTube | Vídeo quando houver renderização, SRT, capítulos e sugestões de Shorts |

O coordenador atual menciona explicitamente os seis especialistas de jogos — roteirista, jogabilidade, arte, programador, som e testes. Para envolver Roblox ou os editores, identifique esses agentes no pedido e confira se o ambiente os disponibiliza.

### Pendência encontrada na revisão

Na consulta de 7 de dezembro de 2026, `diretor-roblox.toml` terminava na seção de equipe, após “Artista e animador”, sem fechar as aspas triplas de `developer_instructions`. O analisador TOML informou uma string não encerrada. A versão consultada tinha 3.363 bytes e SHA `0a4dd0017181f1e10b3476a2c793d13c9bb54fd9`.

Antes de usar esse agente, restaure a configuração completa e valide sua sintaxe. Fechar somente as aspas resolve a estrutura, mas não recupera as instruções que faltam. Os outros nove TOMLs consultados passaram na leitura de sintaxe. Isso não representa um teste de execução dos agentes no Codex.

Também há versões Markdown do diretor Roblox e dos dois editores. Mantenha claro qual arquivo é a fonte atual das instruções para evitar divergências entre cópias. Este guia não modifica nenhum desses arquivos.

## 3. Diferença entre os arquivos

| Tipo | Finalidade |
| --- | --- |
| `README.md` | Apresentar o projeto e orientar quem chega ao repositório |
| `GUIA_DOS_AGENTES.md` | Explicar os especialistas, seu uso e o aprendizado |
| `AGENTS.md` | Fornecer orientações gerais que o Codex pode carregar conforme o local do arquivo |
| `.codex/agents/nome.toml` | Definir um agente personalizado em clientes Codex compatíveis |
| Outros `.md` | Guardar documentação ou instruções para leitura explícita |

Markdown permite organizar textos com títulos, listas e tabelas. TOML organiza configurações em campos. Mudar a extensão de `.md` para `.toml` exige adaptar o conteúdo à sintaxe TOML.

O nome `AGENTS.md` possui tratamento específico no Codex. Por isso, este material explicativo se chama `GUIA_DOS_AGENTES.md`.

## 4. Como começar a usar

1. Disponibilize o repositório no ambiente em que vai trabalhar, com os arquivos em `.codex/agents`.
2. Confira se esse cliente oferece agentes personalizados e se reconhece as configurações.
3. Escolha o especialista adequado e forneça os arquivos necessários para a tarefa.
4. Escreva o objetivo, as restrições, a entrega esperada e como o resultado será avaliado.
5. Peça uma tarefa pequena primeiro e revise o resultado antes de ampliar o escopo.

Salvar arquivos no GitHub não inicia os agentes. Ler um TOML como texto também não comprova que um subagente foi criado. Em um cliente compatível, confira a atividade apresentada pelo ambiente e o que foi efetivamente entregue.

Quando agentes personalizados não estiverem disponíveis, ainda é possível pedir ao assistente que leia o arquivo e siga suas instruções na conversa. Nesse caso, a tarefa pode ser realizada pelo próprio assistente, sem uma execução separada de especialista.

### Modelo de pedido

```text
Use o agente [nome] para realizar esta tarefa.

Objetivo — [resultado que quero alcançar]
Contexto — [projeto, público e decisões já tomadas]
Materiais — [arquivos e referências disponíveis]
Restrições — [plataforma, duração, prazo ou limites]
Entrega — [arquivos ou explicações esperados]
Critério de conclusão — [como verificar que funcionou]

Informe o que foi produzido, o que foi testado e o que ficou pendente.
```

### Exemplos por especialista

| Agente | Exemplo de pedido |
| --- | --- |
| coordenador | “Use o coordenador e delegue aos especialistas necessários a criação de um jogo curto para navegador. Quero uma partida completa com início, desafio e final. Integre as entregas e informe os testes realizados.” |
| roteirista | “Use o roteirista para criar uma missão de piratas com duas escolhas. Entregue os diálogos e o evento que o programador deve executar após cada escolha.” |
| jogabilidade | “Use jogabilidade para definir um combate por turnos com ataque, defesa e cura. Inclua custos, dano e um exemplo calculado de três turnos.” |
| arte | “Use arte para definir a tela de combate do projeto. Entregue paleta, disposição dos elementos e especificação dos recursos, indicando quais imagens foram realmente produzidas.” |
| programador | “Use programador para implementar as regras aprovadas nos arquivos fornecidos. Verifique início, vitória, derrota e reinício da partida.” |
| som | “Use som para planejar os efeitos de ataque, defesa, cura e vitória. Defina quando cada som começa e como evitar sobreposição excessiva.” |
| testes | “Use testes para avaliar esta versão do jogo. Registre os passos, o esperado e o observado em cada cenário, incluindo ações sem recursos e cliques repetidos.” |
| diretor-roblox | “Após validar a configuração, use diretor-roblox para pesquisar três ideias viáveis para uma equipe pequena. Cite as fontes, diferencie evidências de hipóteses e planeje um protótipo.” |
| editor-tiktok | “Use editor-tiktok para adaptar a gravação fornecida em um vídeo vertical de aproximadamente 40 segundos, com legendas revisadas. Entregue o vídeo e o SRT se houver ferramentas disponíveis.” |
| editor-youtube | “Use editor-youtube para organizar estas gravações em um tutorial de aproximadamente oito minutos. Entregue a edição, as legendas e capítulos baseados nos tempos finais.” |

Os exemplos expressam intenção. A disponibilidade de ferramentas determina quais ações o ambiente consegue executar.

## 5. Como trabalhar em equipe

Para um jogo pequeno, uma sequência útil é definir a premissa e as regras, preparar os recursos, implementar e testar. Algumas tarefas podem avançar em paralelo quando suas entradas já estão definidas.

O coordenador deve compartilhar as decisões relevantes com cada especialista. O roteirista precisa conhecer as ações possíveis do jogador. O programador precisa receber regras e recursos identificados. O agente de testes precisa saber qual comportamento foi aprovado.

Para evitar conflitos, atribua arquivos ou áreas de responsabilidade e combine a ordem de integração. Dois agentes alterando o mesmo arquivo ao mesmo tempo podem desfazer ou conflitar com o trabalho um do outro.

Uma tarefa simples pode ser resolvida por um único especialista. Usar uma equipe acrescenta esforço de coordenação e pode aumentar o consumo de recursos do modelo.

### Exemplo de acompanhamento

| Tarefa | Responsável | Depende de | Como conferir |
| --- | --- | --- | --- |
| Definir duas escolhas da missão | roteirista | Premissa | Cada opção possui consequência explícita |
| Definir custo e recompensa | jogabilidade | Objetivo da missão | Regras cobrem recursos insuficientes |
| Implementar a missão | programador | Textos e regras | Ambas as escolhas funcionam na versão executável |
| Verificar os caminhos | testes | Implementação | Resultados observados correspondem às regras |

Essa tabela é um exemplo de organização, sem representar tarefas já executadas.

## 6. Como criar um novo agente

Comece por uma responsabilidade específica. Descreva o que o agente recebe, o que deve produzir e como seu resultado pode ser verificado. Evite atribuir todas as áreas a um único especialista.

Este é um exemplo de configuração mínima para estudo, que não está sendo instalado por este guia.

```toml
name = "revisor-documentacao"
description = "Revisa clareza e coerência da documentação de um projeto."

developer_instructions = """
Você revisa a documentação do projeto em português brasileiro.
Leia os arquivos fornecidos e confira se as explicações correspondem
ao comportamento demonstrado pelo código e pelos testes disponíveis.
Identifique instruções confusas, links incorretos e passos ausentes.
Entregue sugestões específicas e indique o que não pôde verificar.
"""
```

| Campo | O que representa |
| --- | --- |
| `name` | Nome que identifica o agente |
| `description` | Resumo da especialidade e das situações em que ele ajuda |
| `developer_instructions` | Instruções que orientam seu comportamento |

Em um cliente compatível, a definição do projeto fica em `.codex/agents/revisor-documentacao.toml`. Confira a documentação da versão utilizada antes de adicionar configurações opcionais.

Depois de escrever o arquivo, verifique a sintaxe e execute uma tarefa curta. Teste também um caso com material insuficiente para observar se o agente explica a limitação em vez de inventar uma conclusão.

Para quem tem Python 3.11 ou posterior, o comando abaixo verifica a sintaxe dos TOMLs da pasta quando executado na raiz do repositório.

```bash
python -c "import pathlib,tomllib; [tomllib.loads(p.read_text(encoding='utf-8')) for p in pathlib.Path('.codex/agents').glob('*.toml')]; print('Sintaxe TOML válida')"
```

Essa verificação não confirma a compatibilidade de todos os campos com o cliente nem a qualidade das respostas.

## 7. Como aprender com os testes

Escolha uma tarefa pequena e guarde o pedido, a versão das instruções e a entrega. Registre o que funcionou e o que precisa melhorar. Altere um aspecto das instruções e repita a mesma tarefa para comparar.

| Registro | Exemplo |
| --- | --- |
| Tarefa | Criar uma missão com duas escolhas |
| Problema observado | O texto não informa as consequências para o código |
| Ajuste nas instruções | Pedir um evento explícito após cada opção |
| Nova verificação | Conferir se as duas opções agora possuem evento |
| Limitação | A missão ainda não foi integrada ao jogo |

Use o histórico de commits para acompanhar mudanças e recuperar versões anteriores. Uma resposta longa não é suficiente para demonstrar qualidade. Observe se a entrega é correta, utilizável e verificável.

## 8. Dúvidas comuns

**O agente não aparece.** Confira a pasta, a extensão, a sintaxe e o suporte do cliente. Verifique como a versão utilizada recarrega configurações e, se necessário, abra uma nova sessão.

**O agente diz que concluiu, mas não há arquivo.** Peça o caminho da entrega e confira se o arquivo existe e abre. Uma descrição de trabalho planejado não comprova execução.

**O editor entrega apenas um roteiro de cortes.** Confira se ele recebeu o vídeo e dispõe de uma ferramenta para editar e renderizar. As instruções sozinhas não fornecem esse acesso.

**O especialista Roblox promete um sucesso garantido.** Solicite fontes, hipóteses e critérios de teste. Viralização depende de fatores que um agente não controla.

**Posso criar uma equipe Java?** Sim, como expansão futura. Ela ainda não faz parte dos dez agentes documentados aqui. Coordenador, desenvolvedor e revisor/testador seriam uma estrutura inicial possível.

## 9. Referências e manutenção

- [Repositório de Luiz Eduardo](https://github.com/LuizEdVS/Teste-cria-o-de-agentes).
- [Definições dos agentes](.codex/agents).
- [Documentação oficial de subagentes e agentes personalizados](https://learn.chatgpt.com/docs/agent-configuration/subagents).
- [Documentação oficial sobre AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md).

Este guia foi elaborado a partir dos arquivos consultados em 7 de dezembro de 2026. Atualize a tabela e os exemplos ao alterar as responsabilidades ou acrescentar agentes. A pendência do diretor Roblox deve ser removida desta documentação após a restauração e validação do arquivo.

O objetivo do projeto é aprender com experiências pequenas, compreender as limitações e melhorar gradualmente a colaboração entre pessoas e agentes de IA.
