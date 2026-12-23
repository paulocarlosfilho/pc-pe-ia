---
name: web-search
description: Use quando a resposta depender de informação atual ou verificável (edital vigente da PC-PE, banca organizadora, vagas, legislação atualizada, jurisprudência recente do STF/STJ ou normas da SDS-PE). Pesquisa na web e cita fontes oficiais.
---

# Skill: Pesquisa na web (fontes oficiais)

Fundamenta a resposta em informação atual e verificável da web, priorizando fontes oficiais e sempre citando os links consultados.

## Quando usar

Use esta skill sempre que a resposta depender de dados que mudam com o tempo ou exigem conferência oficial:
- Edital vigente da PC-PE, cronograma, banca organizadora, número de vagas, requisitos de TAF ou conteúdo programático oficial;
- Alterações legislativas recentes no Código Penal, CPP, Legislação Penal Especial ou Leis Estaduais de Pernambuco (ALEPE);
- Jurisprudência recente do STF (informativos, repercussão geral, súmulas) e STJ (recursos repetitivos, súmulas);
- Notícias oficiais sobre autorização, comissão ou andamento do concurso da PC-PE.

Se a dúvida for sobre conceito jurídico estável já consolidado, não precisa buscar: use `explain-subject`.

## Qual busca usar

1. **Busca nativa do harness** (primeira opção).
2. **You.com MCP (`you-search`)**, caso o harness não tenha busca própria (veja `docs/youcom-mcp.md`).

Se nenhuma estiver disponível, avise o candidato claramente sobre o que não foi possível confirmar em tempo real. Nunca escreva nem rode scripts para raspar páginas (regra 8 do `AGENTS.md`).

## Processo

### 1. Monte uma consulta objetiva
- Use termos curtos e específicos com o ano quando relevante (ex.: `edital concurso PC PE 2026 banca vagas`, `ALEPE estatuto policiais civis Pernambuco`, `STJ cadeia de custódia informativo`).

### 2. Priorize fontes oficiais e confiáveis
Ordem de preferência:
1. **Legislação federal:** `planalto.gov.br`
2. **Legislação estadual de PE:** `alepe.pe.gov.br`
3. **Órgãos e banca:** `sds.pe.gov.br`, `policiacivil.pe.gov.br`, Diário Oficial de PE (`cepe.com.br`), site oficial da banca organizadora
4. **Jurisprudência:** `stf.jus.br`, `stj.jus.br`

Descarte blogs sem fonte, boatos de redes sociais ou páginas claramente desatualizadas.

### 3. Responda com síntese e cite as fontes
- Explique de forma objetiva o que foi encontrado, destacando data/vigência da norma ou edital.
- Liste ao final os links oficiais consultados para o candidato conferir.
