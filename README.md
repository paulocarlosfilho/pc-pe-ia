# 🚓 PC-PE Agent

> Seu mentor com Inteligência Artificial para estudar e conquistar a aprovação na **Polícia Civil de Pernambuco (PC-PE)**.

O **PC-PE Agent** é um agente de IA estruturado no padrão aberto `AGENTS.md` para acompanhar a sua preparação para os cargos da Polícia Civil de Pernambuco (**Agente de Polícia**, **Escrivão de Polícia**, **Delegado de Polícia** e carreiras correlatas).

Ele ajuda você a montar ciclo de estudos, entender matérias jurídicas e básicas, treinar questões comentadas, analisar casos concretos, revisar peças policiais e consultar fontes oficiais.

---

## ✨ Três conceitos para começar

- 🧠 **Agente de IA:** vai além de um chatbot comum — ele segue instruções estruturadas, consulta sua base de conhecimento e aplica guias passo a passo para o seu objetivo.
- 🖥️ **Harness:** é o aplicativo onde o agente roda (como Google Antigravity, Claude Code, Codex, OpenCode ou Hermes). Você abre esta pasta no harness e começa a conversar.
- 🧩 **Skill:** é uma habilidade especializada do agente (`SKILL.md`). Você não precisa decorar comandos: basta conversar normalmente e o agente escolhe a skill certa.

Veja mais termos no [Glossário](docs/glossary.md).

---

## 🚀 Comece em 3 passos

### 1️⃣ Escolha e instale um harness

Recomendamos o **Google Antigravity**, mas qualquer harness compatível com `AGENTS.md` funciona:

| Harness | Documentação oficial |
|---------|----------------------|
| Google Antigravity (recomendado) | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

### 2️⃣ Abra a pasta do PC-PE Agent no harness

Abra no seu harness a pasta raiz do projeto (onde está o arquivo `AGENTS.md`). O harness lê o arquivo automaticamente e o agente já assume o papel de mentor para a PC-PE.

### 3️⃣ Comece a estudar

Converse normalmente ou use um dos [modelos de prompt](#-modelos-de-prompt) abaixo. Quanto mais contexto você informar (cargo, tempo disponível, nível atual), mais preciso o mentor será.

---

## 🧩 As skills do agente

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Monta ciclos de estudo realistas por cargo, edital e tempo disponível | "Quero montar um ciclo de estudos para Agente da PC-PE com 3h por dia." |
| [Explicar matéria](skills/explain-subject/SKILL.md) | Explica institutos jurídicos e matérias básicas com quadros comparativos e pegadinhas | "Me explica a diferença entre flagrante preparado e flagrante esperado." |
| [Simulados e questões](skills/practice-questions/SKILL.md) | Gera treinos estilo banca e corrige questão por questão explicando os erros | "Me dá 5 questões estilo Cebraspe sobre Inquérito Policial." |
| [Análise jurídica e tipificação](skills/legal-analysis/SKILL.md) | Analisa casos concretos, tipificação penal, CPP e legislação especial | "Analisa esse caso prático de furto qualificado e prisão em flagrante." |
| [Redação de peças policiais](skills/draft-police-piece/SKILL.md) | Ensina a estruturar e corrige portarias, representações, despachos, relatórios e ofícios | "Quero treinar uma representação por prisão preventiva; quais tópicos não podem faltar?" |
| [Procedimentos da PC-PE](skills/pcpe-procedures/SKILL.md) | Explica fluxos internos de delegacia, IP, TCO, APF e atribuições dos cargos | "Como funciona na prática o fluxo do APF entre Delegado, Escrivão e Agente?" |
| [Pesquisa na web](skills/web-search/SKILL.md) | Busca editais, legislação atualizada e jurisprudência do STF/STJ com fontes oficiais | "Pesquise em fontes oficiais o último edital da PC-PE e as principais mudanças recentes no CPP." |

A pesquisa na web usa a ferramenta de busca do seu harness. Se ele não tiver busca própria, veja [como conectar o You.com](docs/youcom-mcp.md).

---

## 📝 Modelos de prompt

Copie, preencha os colchetes e envie ao agente:

**🗺️ Plano de estudos**

```text
Quero montar um plano de estudos para a PC-PE.
- Cargo-alvo: [Agente / Escrivão / Delegado]
- Momento: [pré-edital / pós-edital]
- Meu nível atual: [iniciante / intermediário / avançado]
- Tempo disponível: [ex: 3 horas por dia, de segunda a sábado]
- Treino para o TAF: [já treino / preciso encaixar na rotina]
```

**🎯 Treino de questões**

```text
Quero treinar questões comentadas para a PC-PE.
- Cargo: [Agente / Escrivão / Delegado]
- Matéria e assunto: [ex: Processo Penal — Prisões e Liberdade Provisória]
- Formato: [Certo ou Errado (Cebraspe) / Múltipla escolha (A-E)]
- Quantidade: [ex: 5 questões]
Mande as questões sem o gabarito primeiro para eu responder.
```

**⚖️ Análise de caso ou peça policial**

```text
Quero treinar [análise de caso concreto / redação de peça policial] para a PC-PE.
- Cargo: [Delegado / Agente / Escrivão]
- Tema ou peça: [ex: Representação por busca e apreensão / Tipificação de roubo x extorsão]
- Cenário: [cole o enunciado ou peça um caso inédito para eu resolver]
```

**💡 Explicar matéria**

```text
Me explica [ex: cadeia de custódia / atos administrativos / crimes contra a administração pública].
- Meu cargo-alvo: [Agente / Escrivão / Delegado]
- O que já sei: [nunca estudei / já li a lei seca, mas erro questões]
Quero um quadro comparativo e as pegadinhas mais comuns de prova.
```

---

## 🗂️ Estrutura do repositório

```text
pc-ia/
├── README.md                         Este guia
├── AGENTS.md                         Definição do agente (lida pelo harness)
├── CLAUDE.md                         Atalho para o Claude Code
├── .gitignore                        Arquivos ignorados pelo Git
├── agent/
│   ├── persona.md                    Personalidade, valores e tom do mentor
│   └── knowledge/
│       ├── pcpe-overview.md          Estrutura da PC-PE, SDS-PE e cargos
│       └── concurso-estrutura.md     Etapas do certame e núcleos de disciplinas
├── skills/
│   ├── README.md                     Como funcionam e como criar novas skills
│   ├── study-plan/SKILL.md           Plano e ciclo de estudos
│   ├── explain-subject/SKILL.md      Explicação de matérias e pegadinhas
│   ├── practice-questions/SKILL.md   Simulados e questões comentadas
│   ├── legal-analysis/SKILL.md       Tipificação penal e análise de casos
│   ├── draft-police-piece/SKILL.md   Redação e revisão de peças policiais
│   ├── pcpe-procedures/SKILL.md      Fluxos de delegacia e atribuições
│   └── web-search/SKILL.md           Pesquisa em fontes oficiais
└── docs/
    ├── glossary.md                   Glossário de IA e concurso policial
    └── youcom-mcp.md                 Como conectar a busca do You.com
```

---

## 🤝 Evolua o seu agente

Você pode adicionar novas skills (por exemplo, `oral-exam` para prova oral de Delegado ou `taf-tracker` para acompanhar evolução no TAF) seguindo o guia em [skills/README.md](skills/README.md).

Bons estudos e rumo à aprovação na PC-PE! 🚓📚
