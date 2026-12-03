# claude-skills 🇧🇷

**18 skills para o Claude, testadas no uso real, escritas em português.**
Cada pasta é uma skill pronta: você instala e o Claude passa a fazer aquela tarefa do jeito certo, sem você explicar tudo de novo.

> *18 ready-to-use Claude skills, written in Brazilian Portuguese and battle-tested in daily use. English summary at the bottom.*

---

## As 5 que mais valem a pena

| Skill | O que faz |
|---|---|
| [**didatic**](estudos/didatic) | Livro didático em PDF, videoaula "dark" ou edição de vídeo explicativo. Monta o estilo a partir de bancos de referência e se recusa a repetir a "cara de aula de IA". |
| [**texto-humano**](escrita-e-conteudo/texto-humano) | Escreve sem os vícios de IA ("além disso", "vale ressaltar"...) e mede o texto antes de entregar. |
| [**career-search**](carreira/career-search) | Abre LinkedIn, Indeed e outros portais no seu navegador, filtra as vagas pelo que você pediu e cruza com seu currículo. |
| [**git-to-git**](dados-e-dev/git-to-git) | Publica skills no GitHub pelo navegador, sem terminal, e antes faz uma varredura de dados pessoais e chaves de API. |
| [**guide-automatic**](estudos/guide-automatic) | Gera uma obra de referência completa sobre qualquer assunto, pronta para imprimir. |

## Todas, por categoria

### 📚 Estudos
| Skill | O que faz |
|---|---|
| [didatic](estudos/didatic) | PDF didático, videoaula ou edição de vídeo com estilo próprio a cada material. |
| [guide-automatic](estudos/guide-automatic) | Guia enciclopédico e denso sobre qualquer tema. |
| [resume-university](estudos/resume-university) | Resumo profundo para dominar um assunto em poucas horas, com PDF de revisão. |
| [study-sprint](estudos/study-sprint) | Transforma uma ementa em cronograma com revisão espaçada. |
| [sintese-grifos](estudos/sintese-grifos) | Recebe fotos das páginas que você grifou e costura tudo num texto só. |
| [handwritten-notes-decoder](estudos/handwritten-notes-decoder) | Transcreve e sintetiza anotações feitas à mão, ignorando o que foi riscado. |

### 🎓 Acadêmico
| Skill | O que faz |
|---|---|
| [reference-analysis](academico/reference-analysis) | Avalia as referências de um artigo junto com o texto que as cita: o que sustenta, o que falta. |
| [science-practice](academico/science-practice) | Embasa um plano, produto ou decisão com literatura científica real. |
| [word-personalize](academico/word-personalize) | Modelos .docx/.dotx em ABNT (TCC, artigo, ofício, relatório). |

### 💼 Carreira
| Skill | O que faz |
|---|---|
| [career-search](carreira/career-search) | Busca de vagas de verdade, pelo navegador, com critérios que você define. |
| [interview-story-bank](carreira/interview-story-bank) | Organiza suas experiências em histórias STAR para entrevistas. |

### ✍️ Escrita e conteúdo
| Skill | O que faz |
|---|---|
| [texto-humano](escrita-e-conteudo/texto-humano) | Texto com cara de gente, com métricas anti-IA. |
| [content-repurposer](escrita-e-conteudo/content-repurposer) | Um post vira versões para Instagram, X e thread, sem publicar sozinho. |
| [prompt-crafter](escrita-e-conteudo/prompt-crafter) | Transforma uma ideia solta num prompt pronto para usar. |

### 🛠️ Dados e dev
| Skill | O que faz |
|---|---|
| [git-to-git](dados-e-dev/git-to-git) | Publicação segura de skills no GitHub, sem linha de comando. |
| [readme-polish](dados-e-dev/readme-polish) | Reescreve um README para o projeto chamar atenção. |
| [spreadsheet-sanity-check](dados-e-dev/spreadsheet-sanity-check) | Audita uma planilha antes de você confiar nos números. |

### 🗂️ Produtividade
| Skill | O que faz |
|---|---|
| [notion-all](produtividade/notion-all) | Monta no Notion um projeto de estudo completo a partir de um edital ou ementa. |

---

## Como instalar

**No Claude (app ou claude.ai):** baixe o `.zip` da skill na [última release](../../releases/latest) e envie em *Configurações → Capacidades → Skills*. Cada zip já vem com a licença.

**No Claude Code:** copie a pasta para `~/.claude/skills/`:

```bash
git clone https://github.com/Viniciusvcgprofssional/claude-skills
cp -r claude-skills/estudos/didatic ~/.claude/skills/
```

Depois é só pedir com as palavras da descrição da skill, por exemplo *"usa a didatic e faz um PDF sobre inflação"*.

## Algumas skills usam

- **Claude in Chrome** (career-search, git-to-git, didatic, notion-all): a extensão que deixa o Claude navegar no seu Chrome.
- **Canva** e **Gemini pelo navegador** (didatic): para gerar imagens.
- Nenhuma skill guarda chave de API. Se precisar de uma, ela pede para você configurar no seu ambiente.

## Contribuir

Achou um bug ou tem uma ideia? Abra uma [issue](../../issues). Se uma skill te ajudou, deixa uma ⭐, isso me ajuda a continuar publicando.

---

## English summary

A curated collection of 18 Claude skills (in Brazilian Portuguese) for studying, academic writing, career, writing and small dev/data chores. Highlights: **didatic** (textbook-style PDFs and faceless explainer videos that refuse the generic "AI lesson" look), **texto-humano** (writing without AI tells, with metrics), **career-search** (real job search through your browser) and **git-to-git** (publish skills to GitHub from the browser, with a mandatory privacy/secret scan). Install by copying a skill folder to `~/.claude/skills/` or uploading it as a zip in Claude's settings. MIT licensed.

---

Feito por **Vinícius Costa Guimarães** · MIT License
