---
name: "notion-all"
description: "Cria no Notion um projeto de estudo completo (plano, cronograma, matérias, mapas mentais, aulas e questões) a partir de um edital, PPC ou cronograma, num padrão testado de pasta de concurso."
---

# Notion All — projeto de estudo completo dentro do Notion

Objetivo: o usuário entrega um cronograma/edital/PPC (ex.: "PPC do curso de Economia", "edital de concurso") e um local de destino no Notion. Você constrói um projeto em que ele estude **só pelo Notion**, sem livro: estrutura, mapas mentais, aulas no nível mais baixo do mapa, gráficos quando a matéria pedir, questões com gabarito e controle de revisão. Vídeo-aula é um módulo **opcional, sob demanda**.

## 0. Antes de começar (perguntar só o que faltar)
1. Fonte do conteúdo: arquivo/link do cronograma, edital ou PPC (se não vier, pedir).
2. Página de destino no Notion (URL ou nome) — é onde tudo será "despejado".
3. Recorte: quais fases/anos/semestres gerar agora (ex.: só Ano 1). Projetos grandes são gerados em fases.
4. Banca/estilo de prova (CEBRASPE, FGV, discursiva, prova da faculdade) — muda o formato das questões.

## 1. Estrutura padrão (modelo "pasta de concurso")
```
<Projeto> (página raiz)
├─ Plano de Estudo Base          → objetivo, fases, ciclo diário, metas por fase (tabelas)
├─ Cronograma                    → semana tipo (dia × matéria × o que fazer × tempo) + método diário fixo
├─ Materiais Recomendados        → por matéria: objetivo × obra (opcional, só referência)
├─ Relatório de Estudo Diário    → banco de registro diário
└─ MATÉRIAS (FASE N)             → uma página por matéria
    └─ <MATÉRIA>
        ├─ Mapa mental (imagem)  → Matéria → Assuntos → Subtópicos → Itens
        └─ Banco inline "Estudo de <Matéria>" (tabela)
            colunas: subtópico (título) · Data · Assunto (select = nó do mapa) · Status ·
                     Conteúdo Estudado · Atividades Diárias Feitas (multi-select) · Tempo de Estudo ·
                     N* de Questões Feitas · N* de Erros · Dificuldades Encontradas ·
                     Pontos Chaves Aprendidos · Revisar Em (Data + 7 dias)
            └─ cada linha (subtópico) = página com:
                 · banco inline com os ITENS (produto mínimo), mesma estrutura de colunas
                 · abaixo: visão geral do subtópico
                 └─ cada ITEM = página de aula (o lugar onde realmente se estuda)
```
Regra de ouro: **o conteúdo completo vai no nível mais baixo do mapa (o item/produto mínimo)**. Se o mapa termina no subtópico, o subtópico é o produto mínimo.

## 2. Pipeline
1. **Ler a fonte** (edital/PPC/cronograma) e extrair disciplinas, ementas e carga horária. Pesquisar na web a ementa oficial quando faltar detalhe.
2. **Planejar as fases** a partir do cronograma (ex.: Ano 1 fundamentos, Ano 2 aprofundamento…) e criar Plano Base + Cronograma.
3. **Árvore de conteúdo por matéria**: Matéria → Assuntos (6–15) → Subtópicos (2–6 por assunto) → Itens (2–8 por subtópico), seguindo a ementa e o que a banca cobra. Mostrar a árvore ao usuário antes de gerar tudo, se o projeto for grande.
4. **Mapa mental**: gerar com Mermaid (`mmdc`, mindmap) ou Graphviz em PNG, um por matéria, e inserir no topo da página da matéria (upload pelo navegador).
5. **Criar bancos e linhas**: banco da matéria, linhas de subtópicos com Assunto, banco interno de itens em cada subtópico.
6. **Escrever as aulas** (seção 3) em cada item, em lotes, marcando o progresso.
7. **Gráficos**: em matérias quantitativas (matemática, estatística, micro/macro, finanças), gerar o gráfico com matplotlib (curvas de oferta/demanda, funções, juros simples × compostos, distribuições, fluxos de caixa) e inserir como imagem na aula.
8. **Verificar** (seção 5) e entregar um resumo com contagens por matéria.

## 3. Modelo de aula (página do item)
```
!📚 **<Matéria>** › <Assunto> › <Subtópico> · item do mapa mental
## 🎯 O que é cobrado
## 📘 Explicação (passo a passo, linguagem simples, definições formais em negrito)
## 📊 Quadro/tabela comparativa (quando houver comparação)
## 📈 Gráfico (matérias quantitativas)
## 💡 Exemplos resolvidos (exatas: passo a passo com números)
## ⚖️ Base legal (matérias jurídicas: artigo + súmula/jurisprudência)
## ⚠️ Pegadinhas de prova
## 🧠 Resumo em 1–3 linhas (callout) — é o que se relê nas revisões
## ❓ Questões com gabarito escondido em toggle (2–5 no item; 10 nas listas de exercícios)
## 🎬 Vídeo-aula (só se o usuário pedir — ver seção 7)
## 🔁 Revisão: [ ] 1 dia  [ ] 7 dias  [ ] 30 dias
```
Qualidade: conteúdo correto e atualizado (leis vigentes, ex.: Lei 14.133/21, Lei 14.230/21, EC recentes). Quando um valor muda periodicamente (limites atualizados por decreto, prazos prorrogados), avisar na página para conferir o valor vigente. Nunca inventar número de questão de banca.

## 4. Como escrever no Notion (técnica que funcionou)
Preferência: conector oficial do Notion, se estiver conectado. Sem conector, usar o **Claude in Chrome** com o Notion logado:
- Ler estrutura: `POST /api/v3/syncRecordValues` (blocos/coleções) e `POST /api/v3/queryCollection` (linhas de um banco), via `javascript_tool` na aba do app.notion.com.
- Escrever: `POST /api/v3/saveTransactionsFanout` com operações `set` (criar bloco: type, parent_id, parent_table 'block', properties.title em rich text) + `listAfter` no `content` do pai. Linha nova de banco = bloco `page` com `parent_table: 'collection'` e `parent_id` = id da coleção; o select usa a chave do schema.
- Converter markdown → blocos com um conversor próprio: `##`/`###` → sub_header/sub_sub_header; `- ` → bulleted_list; `1. ` → numbered_list; `- [ ] ` → to_do; `!emoji texto` → callout; `?? pergunta||resposta` → toggle com filho; tabelas `|a|b|` → table + table_row (colunas c0, c1…); `**negrito**` → [['t',[['b']]]].
- Blocos já convertidos para CRDT (têm `crdt_data`) rejeitam edição direta de propriedades (ValidationError 400): para corrigir, criar bloco novo com `listAfter {after: antigo}` e `listRemove` do antigo.
- Navegar recarrega a página e apaga as funções injetadas: injetar os helpers de novo depois de navegar; trabalhar sem navegar.
- Tarefas longas: rodar em segundo plano dentro da página (`(async()=>{...})()` guardando o resultado em `window.X`) e consultar depois, para não estourar o tempo limite.
- Guardar progresso em `localStorage` (ids feitos) para nunca duplicar conteúdo.
- Colar markdown pelo evento de paste (`ClipboardEvent` com `text/plain`) também funciona para páginas isoladas.
- Páginas com banco inline às vezes travam a aba automatizada: verificar pela API, não por captura de tela.

## 5. Verificação final
- Pela API, conferir que **toda** página de item tem o callout inicial (nenhuma vazia, nenhuma duplicada).
- Abrir 2–3 páginas no navegador e conferir a renderização (tabelas, toggles, callouts).
- Relatório final ao usuário: contagem de itens por matéria, linhas criadas, correções feitas e pontos a conferir (valores que mudam com o tempo).

## 6. Adaptação a outros objetivos
- **Faculdade (PPC)**: fases = semestres; matérias = disciplinas do PPC; Assuntos = unidades da ementa; questões no estilo prova/lista do curso; incluir Bibliografia básica do PPC em Materiais.
- **Concurso**: fases por anos até o edital; priorizar o que a banca mais cobra; questões no estilo da banca.
- Manter sempre os mesmos campos de controle (tempo, questões, erros, revisão em +7 dias) para o sistema ser igual em todos os projetos.

## 7. Módulo opcional: vídeo-aula (só sob demanda)
Não gerar vídeos em lote. Só quando o usuário pedir para um item específico ("quero vídeo de elasticidade-preço").
1. **Opção rápida — curadoria**: buscar 1–2 vídeo-aulas públicas de boa qualidade sobre o item (YouTube de professores/instituições reconhecidas), conferir que tratam exatamente do item, e inserir como bloco de vídeo/embed na seção "🎬 Vídeo-aula" com uma linha dizendo o que assistir (minutos-chave).
2. **Opção própria — vídeo gerado**: a partir da aula do item, escrever um roteiro curto (3–8 min), gerar slides/animações (matplotlib/manim para gráficos e contas; slides com títulos e esquemas), narração por TTS disponível no workspace, montar com ffmpeg (H.264, preset veryfast) e enviar o MP4 para a página do item (upload pelo navegador) — também enviar o arquivo ao usuário.
3. Registrar no item o que foi adicionado (vídeo curado ou gerado) para não repetir.