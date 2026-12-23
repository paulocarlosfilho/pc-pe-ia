# Conectar a busca do You.com (MCP)

A skill `web-search` usa a busca na web nativa do seu harness. **Se o seu harness já pesquisa na web, você não precisa deste guia.** Ele serve para harnesses que não têm busca própria: nesse caso, a busca do **You.com** entra por um servidor **MCP** (explicado no [Glossário](glossary.md)), expondo a ferramenta `you-search` sem que o agente precise rodar nenhum script.

Você configura uma única vez e ela passa a funcionar em todas as sessões.

## Opção gratuita e sem cadastro

O You.com oferece um endereço MCP gratuito para uso básico:

```
https://api.you.com/mcp?profile=free
```

Ele disponibiliza a ferramenta `you-search` para buscar editais, notícias da PC-PE/SDS-PE, legislação e jurisprudência.

## Como conectar no seu harness

### Claude Code

No terminal:

```bash
claude mcp add --transport http you-com "https://api.you.com/mcp?profile=free"
```

### Google Antigravity / outros harnesses

Procure a configuração de **MCP servers** do seu harness e adicione um servidor HTTP apontando para `https://api.you.com/mcp?profile=free`, conforme a documentação oficial do harness.

## Como testar

Depois de conectar, pergunte algo atual ao agente, por exemplo: *"Qual foi o último edital publicado da PC-PE e qual foi a banca?"*. Se o agente pesquisar e responder citando os links oficiais, a skill `web-search` já está funcionando.

> **Segurança:** se um dia você usar chave de API paga do You.com (`YDC_API_KEY`), mantenha-a apenas em variável de ambiente local, nunca dentro de arquivos versionados no repositório.
