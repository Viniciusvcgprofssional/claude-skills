---
name: career-search
description: >
  Busca ativa e personalizável de vagas de estágio/emprego em portais reais (LinkedIn, Indeed, e outros escolhidos pelo
  usuário), usando o Claude in Chrome para navegar de verdade nos sites em vez de apenas fazer busca de texto. Ative
  esta skill SEMPRE que o usuário disser algo como "career search", "procurar estágio", "buscar vagas", "buscar
  emprego", "quais vagas tem pra mim", "atualiza minha busca de vagas", ou qualquer variação que indique que ele quer
  encontrar, atualizar ou revisar oportunidades de estágio/emprego. Esta skill é genérica: NÃO assume área, localização
  nem currículo de ninguém — ela sempre pergunta os critérios de busca (área de atuação, sites, quantidade de vagas) e
  pede o currículo antes de começar a buscar, adaptando-se a qualquer usuário e qualquer carreira.
---

# Skill: Career Search — busca personalizável de vagas

## Visão geral

Esta skill busca vagas de estágio/emprego reais e atuais em portais de emprego, navegando de verdade nos sites com o
Claude in Chrome (não apenas texto genérico de busca). Ela é **100% personalizável**: nunca assume a área, a
localização, os sites preferidos, a quantidade de vagas ou o perfil do usuário — todos esses critérios são
levantados no início de cada execução, e o currículo é sempre solicitado antes da busca real começar.

## Passo 0 — Coletar critérios de busca

Antes de buscar qualquer vaga, pergunte ao usuário (use a ferramenta `AskUserQuestion` se disponível nesta sessão;
caso contrário, pergunte diretamente no chat) os seguintes critérios. Se o usuário já tiver informado algum deles na
própria mensagem que ativou a skill (ex.: "busca estágio de economia no LinkedIn e Indeed, quero 10 vagas"), não
pergunte de novo o que já foi dito — só complete o que faltar.

1. **Área de atuação / cargo desejado** (ex.: economia, marketing, desenvolvimento de software, direito). Pergunta
   aberta — não ofereça opções fixas, pois a skill deve servir para qualquer carreira.
2. **Nível da vaga**: estágio, trainee, júnior, pleno, sênior, ou "qualquer nível".
3. **Localização e modalidade**: cidade(s) aceitável(is), e se aceita remoto/híbrido/só presencial.
4. **Sites onde buscar**: pergunte quais o usuário prefere, sugerindo como opções padrão (ele pode escolher
   várias, ou pedir para incluir outra que não esteja na lista): LinkedIn, Indeed, Glassdoor, InfoJobs, Vagas.com,
   Catho, Trampos.co, CIEE (bom para estágios no Brasil). Se o usuário não tiver preferência, use LinkedIn + Indeed
   como padrão mínimo e pergunte se quer adicionar mais algum.
5. **Quantidade desejada de vagas** no resultado final (ex.: 5, 10, 20). Padrão sugerido: 10, se o usuário não
   especificar.
6. **Remuneração/bolsa mínima aceitável** (opcional) — pergunte, mas deixe claro que pode pular se não tiver uma
   expectativa definida.

## Passo 0.5 — Pedir o currículo

Antes de iniciar a busca nos portais, sempre diga ao usuário algo como:

> "Antes de buscar, me envie ou aponte para o seu currículo (PDF, DOCX, texto colado, ou um link do LinkedIn) para
> que eu possa cruzar as vagas encontradas com o seu perfil real — experiência, habilidades, formação e idiomas."

Aguarde o currículo (ou o link) antes de prosseguir para o Passo 1. Só avance sem currículo se o usuário disser
explicitamente que quer buscar sem ele (nesse caso, filtre só pelos critérios do Passo 0, sem checagem fina de
aderência de experiência/skills).

Se o currículo já estiver disponível na conversa (arquivo anexado anteriormente, ou uma skill de currículo local
como referência), pode reaproveitá-lo — só confirme com o usuário que é a versão mais atual antes de usar.

## Passo 1 — Extrair o perfil do currículo

Leia o currículo fornecido e monte um resumo de trabalho com: formação/nível de experiência, principais
habilidades técnicas, idiomas, certificações relevantes, e qualquer objetivo de carreira mencionado. Esse resumo é
o filtro de aderência usado no Passo 3 — não precisa mostrá-lo ao usuário, é uso interno.

## Passo 2 — Buscar vagas com o Claude in Chrome

Esta skill depende do Claude in Chrome para trazer vagas **reais e atualizadas** — evite depender só de busca de
texto (WebSearch), que tende a devolver páginas institucionais genéricas em vez de vagas específicas.

1. Se as ferramentas `mcp__claude-in-chrome__*` estiverem "deferred" (aparecem só como nome, sem schema), carregue-as
   em UMA única chamada de ToolSearch antes de usar qualquer uma:
   `ToolSearch` com query `"select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__read_page,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp,mcp__claude-in-chrome__get_page_text,mcp__claude-in-chrome__find"`
2. Chame `tabs_context_mcp` primeiro para ver o que já está aberto no navegador do usuário.
3. Para cada site escolhido no Passo 0, abra uma nova aba (`tabs_create_mcp`) e navegue (`navigate`) até a URL de
   busca já filtrada pela área, nível e localização informados. Use `get_page_text` ou `read_page` para extrair as
   vagas listadas (título, empresa, local, modalidade, link e, quando disponível, salário/bolsa e requisitos).
   Feche cada aba (`tabs_close_mcp`) assim que terminar de extrair o conteúdo dela.
4. Monte as queries combinando os termos que o usuário deu (área + nível + localização/remoto) — por exemplo, para
   alguém buscando estágio em economia na cidade do usuário: "estágio economia <cidade>" no LinkedIn e Indeed.
5. Se o Claude in Chrome não estiver disponível nesta sessão (extensão não conectada, ferramentas ausentes), avise o
   usuário claramente disso e caia para o WebSearch como alternativa (deixando claro que os resultados podem ser
   menos atuais/específicos), em vez de travar a tarefa.
6. Continue buscando até reunir vagas suficientes para atender a quantidade desejada (Passo 0, item 5) depois do
   filtro do Passo 3 — se um site não render vagas suficientes, complemente com os outros sites escolhidos.

## Passo 3 — Filtrar contra o perfil e os critérios

Para cada vaga encontrada, aplique o filtro combinando o Passo 0 (critérios explícitos) e o Passo 1 (perfil do
currículo):
- A área/cargo bate com o que foi pedido?
- O nível da vaga (estágio/júnior/etc.) é compatível com a experiência real do currículo? Não sugerir vagas que
  exigam claramente mais experiência do que o usuário tem.
- Localização/modalidade dentro do aceitável?
- Remuneração informada ≥ mínimo pedido (quando o usuário informou um mínimo)? Se a vaga não informar o valor,
  incluir mesmo assim, mas sinalizar "remuneração não informada — confirmar antes de candidatar-se".
- Requisitos técnicos batem com o currículo, ou são "diferencial" e não bloqueantes?

Descarte silenciosamente o que não bate. Não é preciso listar cada vaga descartada.

## Passo 4 — Apresentar o resultado

Entregue exatamente a quantidade pedida no Passo 0 (ou o máximo que conseguir encontrar, avisando se ficou abaixo
do pedido), como lista priorizada (melhores aderências primeiro), em prosa corrida ou lista simples — não crie um
documento formal a menos que o usuário peça. Para cada vaga, inclua:
- Empresa / instituição
- Cargo/título da vaga
- Localização e modalidade
- Remuneração (ou "não informada — confirmar")
- Por que ela é uma boa aderência para o perfil (1 frase, com base no currículo)
- Link direto de candidatura

Feche com uma ou duas frases de estratégia relevantes ao que foi encontrado (ex.: programas estruturados com
inscrições periódicas, portais que valem cadastro permanente, etc.).

## Cadência

Se o usuário pedir para "acompanhar" ou "monitorar" novas vagas periodicamente, sugira configurar uma tarefa
agendada (scheduled task) que rode esta skill com os mesmos critérios já definidos e reporte só as vagas novas
desde a última busca — nesse caso, não repita as perguntas do Passo 0 a cada execução, reaproveite os critérios
combinados anteriormente.
