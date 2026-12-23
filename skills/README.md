# Skills do PC-PE Agent

## O que é uma skill

Uma **skill** é um guia passo a passo que ensina o agente a executar uma tarefa específica de preparação para o concurso da PC-PE com qualidade e rigor. Em vez de improvisar, o agente segue um processo claro.

Cada skill fica em uma pasta com um arquivo `SKILL.md`, no formato do padrão aberto de skills para agentes. O que faz o PC-PE Agent usar a skill é o registro dela no `AGENTS.md`.

## Como o agente usa as skills

O candidato não precisa "chamar" a skill pelo nome. Basta conversar normalmente. O agente identifica a necessidade e aplica a skill certa por trás dos panos.

Por exemplo, se o candidato diz "não sei como organizar meu tempo até a prova de Agente", o agente usa a skill `study-plan`. Se pedir "me dá 5 questões de Inquérito Policial estilo Cebraspe", o agente usa `practice-questions`.

A lista oficial de skills, com quando usar cada uma, fica na seção **Skills** do [`AGENTS.md`](../AGENTS.md).

## Como criar uma nova skill

1. Crie uma pasta dentro de `skills/` com um nome curto em inglês (ex.: `oral-exam`).
2. Adicione um arquivo `SKILL.md` com o cabeçalho (`name`, igual ao nome da pasta, e `description`, que diz quando usar a skill) e o processo passo a passo.
3. Registre a skill na tabela da seção **Skills** do `AGENTS.md` e na tabela de skills do `README.md`.

Mantenha cada skill curta e direta. Ela é lida pelo agente a cada uso, então objetividade economiza tokens e melhora a execução.
