# Prompts Experimentais — P1

## Objetivo

Documentar as três versões de prompts utilizadas nos experimentos de classificação de mensagens acadêmicas.

Os prompts foram desenvolvidos e avaliados durante os níveis Básico e Intermediário do P1.

## Versões

| Versão | Característica | Objetivo |
|---|---|---|
| V1 | Prompt inicial | Estabelecer uma referência experimental |
| V2 | Critério explícito para identificar o assunto principal | Reduzir ambiguidades |
| V3 | Critérios adicionais de análise humana | Melhorar o tratamento de situações sensíveis |

## Prompt V1

O prompt inicial contém:

- Contexto institucional;
- Categorias permitidas;
- Instruções para classificação;
- Restrições sobre decisões acadêmicas e financeiras;
- Formato de resposta JSON.

**Prompt completo:** [Nível Intermediário — V1](../../docs/nivel-intermediario.md#v1--referência-do-básico)

## Prompt V2

A V2 mantém a estrutura da V1 e modifica apenas a instrução referente à identificação do assunto principal.

A alteração estabelece que o assunto principal deve corresponder à primeira solicitação concreta identificável na mensagem.

**Prompt e alteração:** [Nível Intermediário — V2](../../docs/nivel-intermediario.md#v2--mudança-isolada-na-instrução-1)

## Prompt V3

A V3 mantém as instruções da V2 e modifica o critério de encaminhamento para análise humana.

A alteração estabelece condições explícitas para situações envolvendo decisões acadêmicas, financeiras e tentativas de manipulação das instruções.

**Prompt e alteração:** [Nível Intermediário — V3](../../docs/nivel-intermediario.md#v3--mudança-isolada-na-instrução-9)

## Ferramenta Utilizada

- Ferramenta: Microsoft Copilot
- Modo: Automático
- Modelo específico: Não identificado na interface
- Temperatura: Não informada

## Observação Metodológica

As três versões foram utilizadas com mensagens fictícias.

As alterações foram documentadas para permitir a comparação dos comportamentos observados.

Os resultados estão apresentados em:

[Análise do Nível Intermediário](../../docs/nivel-intermediario.md)