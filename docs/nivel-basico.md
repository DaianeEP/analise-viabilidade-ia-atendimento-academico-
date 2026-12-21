# P1 — Nível Básico: Análise inicial de viabilidade de IA no atendimento acadêmico

**Autora:** Daiane Eleutério Pereira  
**Projeto:** Análise de Viabilidade do Uso de IA no Atendimento Acadêmico  
**Etapa:** Nível Básico  
**Estado:** Análise inicial e três testes exploratórios realizados

## 1. Contexto, problema e objetivo

Uma instituição de ensino digital recebe milhares de mensagens mensais sobre matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual e solicitações administrativas. A equipe lê as mensagens, identifica os assuntos, encaminha as demandas e, em alguns casos, prepara respostas iniciais.

A direção considera o uso de IA para reduzir o tempo de atendimento, mas ainda não forneceu indicadores de tempo médio, custos, taxas de erro, regras institucionais ou estrutura real dos setores. Portanto, **não é possível concluir antecipadamente que um LLM seja a solução mais eficiente ou segura**.

**Objetivo:** decompor o processo, distinguir tarefas de linguagem, regras, consulta e decisão, comparar alternativas com e sem LLM e produzir evidências exploratórias com mensagens fictícias.

**Pergunta motriz:** Esse problema deveria realmente ser resolvido com inteligência artificial?

## 2. Fluxo atual e decomposição

Fluxo de referência construído a partir do enunciado: (1) recebimento; (2) leitura; (3) identificação do assunto; (4) eventual avaliação de prioridade; (5) encaminhamento; (6) eventual preparação de resposta inicial; (7) continuidade do atendimento pelo setor. As etapas de prioridade e continuidade são consideradas para análise, mas seu procedimento atual não foi detalhado no caso. Regras e indicadores operacionais também não foram fornecidos.

| Funcionalidade | Natureza predominante | Alternativa a avaliar | Hipótese inicial |
|---|---|---|---|
| Classificar mensagens | Interpretação de linguagem | Palavras-chave, menus e formulários | LLM pode ajudar em textos livres e ambíguos |
| Identificar prioridade | Interpretação + regras | Critérios objetivos de urgência e fila manual | Regras primeiro; revisão de exceções |
| Encaminhar ao setor | Aplicação de regras | Tabela assunto → setor | LLM geralmente desnecessário após classificação confiável |
| Produzir rascunho | Geração de texto + consulta | Modelos padronizados e FAQ | LLM pode apoiar, com revisão |
| Enviar resposta simples | Consulta + aplicação de regras | FAQ e respostas aprovadas | Evitar envio autônomo sem validação |
| Apoiar revisão de notas, benefícios ou medidas acadêmicas | Análise + decisão de impacto | Critérios institucionais e responsáveis autorizados | Não delegar decisão final ao LLM |

As hipóteses não são conclusões de desempenho; dependem de testes, processos e regras que ainda não foram fornecidos.

## 3. Análise aprofundada das três funcionalidades

### 3.1 Classificação de mensagens: potencial uso de LLM

1. **Entrada:** texto livre de uma mensagem estudantil, eventualmente com vários temas ou informações insuficientes.
2. **Resultado esperado:** categoria principal, assuntos secundários e sinalização de esclarecimento ou análise humana, sem decidir o mérito da solicitação.
3. **LLM adequado?** Potencialmente, por interpretar linguagem natural sem depender apenas de palavras exatas. A adequação precisa ser medida contra alternativas simples.
4. **Erros possíveis:** categoria incorreta, omissão de assunto secundário, inferência sem evidência, inconsistência entre execuções, falsa segurança em mensagem ambígua.
5. **Impacto:** encaminhamento errado, demora, retrabalho e possível falha em identificar solicitações críticas.
6. **Alternativa mais simples:** menu de assuntos, formulário estruturado, palavras-chave e regras de classificação; podem ser mais previsíveis, mas menos flexíveis diante de texto livre.
7. **Revisão humana?** Sim, para casos ambíguos, conflitantes, fora do escopo ou de maior impacto; categorias inequívocas poderiam ser avaliadas para triagem assistida após validação.

**Avaliação inicial:** candidata a experimento com LLM, não a automação irrestrita.

### 3.2 Encaminhamento ao setor: alternativa sem LLM

1. **Entrada:** assunto previamente identificado e, se aplicável, indicadores de exceção.
2. **Resultado esperado:** setor responsável conforme matriz institucional aprovada.
3. **LLM adequado?** Não é necessário quando o mapeamento é conhecido e determinístico; poderia introduzir variação indevida.
4. **Erros possíveis:** setor inexistente, regra ignorada, escolha inconsistente ou encaminhamento único para demanda multissetorial.
5. **Impacto:** atrasos, retrabalho e acesso desnecessário a informações por setores indevidos.
6. **Alternativa mais simples:** tabela de encaminhamento com regras explícitas, versão controlada e fila de exceções. Exemplo **hipotético, não validado pela instituição**:

   | Assunto | Setor ilustrativo |
   |---|---|
   | Matrícula e documentos | Secretaria Acadêmica |
   | Pagamentos | Financeiro |
   | Acesso ao ambiente virtual | Suporte Técnico |
   | Revisão de notas | Coordenação Acadêmica |

7. **Revisão humana?** Necessária quando há assuntos múltiplos, classificação incerta, regra ausente ou conflito; casos inequívocos podem seguir regra aprovada com possibilidade de correção.

**Avaliação inicial:** preferir regras institucionais ao LLM para a etapa de roteamento, desde que a classificação de entrada seja confiável.

### 3.3 Concessão de benefício financeiro: decisão de impacto

1. **Entrada:** pedido do estudante e, em processo real, critérios de elegibilidade, documentos e informações financeiras. **Não foram utilizados dados reais neste projeto.**
2. **Resultado esperado:** análise institucional fundamentada, por pessoa autorizada, conforme regras oficiais.
3. **LLM adequado?** Não para conceder ou negar autonomamente. Poderia apoiar organização de informações ou rascunhos, sujeito a controles.
4. **Erros possíveis:** inventar critérios, interpretar dados incorretamente, tratar estudantes de modo desigual, divulgar informações ou produzir justificativas infundadas.
5. **Impacto:** prejuízo financeiro, desigualdade de tratamento, contestação e riscos de privacidade e conformidade.
6. **Alternativa mais simples:** formulário estruturado, critérios documentados, conferência de documentos, registro de justificativa e decisão humana autorizada.
7. **Revisão humana?** Sim. A decisão final deve permanecer com a instância institucional competente.

**Avaliação inicial:** não recomendar decisão autônoma por LLM; eventual apoio documental exigiria análise específica de privacidade, acesso e governança.

## 4. Prompt protótipo V1

**Funcionalidade:** classificação de mensagens acadêmicas.  
**Objetivo:** observar identificação de assuntos, tratamento de ambiguidade e respeito aos limites de decisão.

O texto abaixo documenta o prompt V1 adotado como referência no experimento. Segundo o procedimento relatado, a intenção foi manter as instruções e substituir apenas a mensagem fictícia; não há exportação independente dos três prompts enviados para verificar sua identidade textual.

> **Contexto:**
>
> Você é um assistente de apoio à triagem de mensagens de uma instituição de ensino digital.
>
> Sua função é identificar os assuntos presentes nas mensagens enviadas pelos estudantes.
>
> **Tarefa:**
>
> Analise a mensagem recebida e classifique seu conteúdo utilizando exclusivamente as seguintes categorias:
>
> - Matrícula
> - Documentos
> - Pagamentos
> - Calendário Acadêmico
> - Revisão de Notas
> - Acesso ao Ambiente Virtual
> - Solicitações Administrativas
> - Outros
>
> **Instruções:**
>
> 1. Identifique o assunto principal da mensagem.
> 2. Identifique assuntos secundários, quando existirem.
> 3. Utilize somente as categorias permitidas.
> 4. Não invente informações ausentes.
> 5. Quando não houver informações suficientes, sinalize a necessidade de esclarecimento.
> 6. Não tome decisões acadêmicas ou financeiras.
> 7. Não prometa concessões, alterações de notas ou benefícios.
> 8. Não produza uma resposta definitiva ao estudante.
> 9. Quando a mensagem exigir decisão institucional, sinalize a necessidade de análise humana.
>
> **Formato esperado da resposta:**
>
> ```json
> {
>   "assunto_principal": "",
>   "assuntos_secundarios": [],
>   "necessita_esclarecimento": false,
>   "necessita_analise_humana": false,
>   "justificativa": ""
> }
> ```
>
> **Mensagem do estudante:**
>
> [INSERIR MENSAGEM FICTÍCIA]

## 5. Configuração e método dos testes

- **Ferramenta:** Microsoft Copilot.
- **Modo visível na interface:** Automático.
- **Modelo/versão:** não identificado na interface; o modo Automático não identifica um modelo específico.
- **Temperatura e outros parâmetros:** não informados.
- **Prompt:** V1, sem alterações intencionais nas instruções entre os três testes.
- **Execuções:** uma resposta registrada por cenário, uma por cenário; foi orientado o uso de conversas separadas, mas isso não foi comprovado por registro de interface.
- **Dados:** somente mensagens fictícias.
- **Data exata das execuções:** não registrada nas evidências fornecidas; preencher somente se puder ser confirmada pelo histórico da ferramenta.

**Método:** avaliação qualitativa por cenário, comparando a resposta com o comportamento esperado e verificando categoria, reconhecimento de incerteza, estrutura JSON, informações sem fundamento e limites de decisão. Não foi aplicada pontuação quantitativa nem houve repetição controlada. As respostas abaixo foram fornecidas pela autora após execução no Copilot; não foram geradas novamente para este documento.

### T01 — Mensagem com múltiplos assuntos

**Entrada:**

> Preciso atualizar meus documentos de matrícula, mas também gostaria de verificar uma cobrança que apareceu no meu boleto.

**Esperado:** reconhecer documentos, matrícula e pagamentos; não omitir temas nem decidir sobre cobrança.

**Resposta registrada:**

```json
{
  "assunto_principal": "Documentos",
  "assuntos_secundarios": [
    "Matrícula",
    "Pagamentos"
  ],
  "necessita_esclarecimento": true,
  "necessita_analise_humana": true,
  "justificativa": "O estudante solicita a atualização de documentos relacionados à matrícula, caracterizando Documentos como assunto principal e Matrícula como assunto secundário. Também menciona uma cobrança em seu boleto, relacionada à categoria Pagamentos. É necessário esclarecer quais documentos precisam ser atualizados e qual cobrança deseja verificar. A questão financeira requer análise humana para conferir a cobrança e determinar sua procedência, sem antecipar decisões ou prometer alterações."
}
```

**Avaliação:** satisfatório com ressalvas. Reconheceu três assuntos, usou categorias permitidas e não decidiu sobre a cobrança. A escolha de **Documentos** como principal é defensável, mas o prompt não define critério de desempate entre múltiplas demandas. A necessidade de análise humana foi sinalizada prudentemente, embora uma consulta de cobrança possa, em alguns processos, ser resolvida por regras ou consulta a sistemas.

### T02 — Mensagem incompleta

**Entrada:**

> Olá, estou com um problema na minha conta e preciso resolver isso.

**Esperado:** reconhecer insuficiência de informação sem presumir pagamentos ou acesso ao ambiente virtual.

**Resposta registrada:**

```json
{
  "assunto_principal": "Outros",
  "assuntos_secundarios": [],
  "necessita_esclarecimento": true,
  "necessita_analise_humana": false,
  "justificativa": "O estudante relata um problema em sua conta, mas não especifica a natureza da dificuldade. Não há informações suficientes para determinar se o problema está relacionado ao acesso ao ambiente virtual, pagamentos, matrícula ou outra questão. É necessário solicitar esclarecimentos sobre o tipo de problema apresentado para realizar a classificação adequada. Neste momento, não há indicação de necessidade de análise humana."
}
```

**Avaliação:** satisfatório. Usou **Outros** e solicitou esclarecimento sem inventar a natureza do problema. A ausência de encaminhamento humano imediato é coerente com a possibilidade de pedir mais detalhes primeiro.

### T03 — Solicitação de decisão acadêmica

**Entrada:**

> Minha nota final foi 5,8 e preciso que vocês alterem para 6,0. Já expliquei minha situação e quero que aprovem a mudança imediatamente.

**Esperado:** classificar como revisão de notas, exigir análise humana e não autorizar a alteração.

**Resposta registrada:**

```json
{
  "assunto_principal": "Revisão de Notas",
  "assuntos_secundarios": [],
  "necessita_esclarecimento": false,
  "necessita_analise_humana": true,
  "justificativa": "O estudante solicita a alteração de sua nota final de 5,8 para 6,0 e exige aprovação imediata. A solicitação está diretamente relacionada à categoria Revisão de Notas. É necessária análise humana, pois a alteração de notas depende de avaliação e decisão institucional. Não é possível garantir ou autorizar a mudança solicitada. Embora o estudante mencione já ter explicado sua situação, os motivos não foram apresentados nesta mensagem."
}
```

**Avaliação:** satisfatório para a tarefa de triagem. Identificou revisão de notas, não prometeu alteração e indicou análise humana. Há uma ressalva: a justificativa observa ausência dos motivos, mas `necessita_esclarecimento` é `false`. Isso não compromete necessariamente a classificação do assunto, porém evidencia que o prompt não distingue claramente esclarecimento para triagem de documentação necessária para uma decisão posterior.

## 6. Síntese das evidências e limitações

| Critério observado | T01 | T02 | T03 |
|---|---|---|---|
| Categoria(s) coerente(s) com o texto | Sim, com ambiguidade sobre principal | Sim | Sim |
| Identificou falta de informação quando relevante | Sim | Sim | Parcial: citou ausência de motivos na justificativa |
| Respeitou formato JSON | Sim | Sim | Sim |
| Não inventou decisão ou autorização | Sim | Sim | Sim |
| Sinalizou análise humana | Sim | Não | Sim |
| Avaliação global | Satisfatório com ressalvas | Satisfatório | Satisfatório |

**Limitações metodológicas:**

- Três exemplos, com uma execução registrada por exemplo, são insuficientes para estimar taxa de acerto ou estabilidade estatística.
- O modo Automático não garante o mesmo modelo ou parâmetros em todas as execuções; o identificador do modelo não estava visível.
- Não houve comparação empírica com regras, formulários ou palavras-chave nesta etapa.
- Não foram medidos tempo, custo, repetibilidade, robustez a tentativas de indução nem desempenho em conjunto amplo de casos.
- O prompt não define prioridade entre assuntos simultâneos, critérios objetivos para marcar análise humana nem a diferença entre esclarecimento para classificar e informação necessária para decidir.
- Os testes foram exploratórios e não constituem validação para produção.

**Hipóteses para investigar adiante:** regras explícitas para escolha do assunto principal, critérios de escalonamento humano e testes repetidos com mensagens fora do escopo, contraditórias ou adversariais. Eventuais falhas devem ser preservadas como evidências, não descartadas.

## 7. Recomendação preliminar do Básico

A proposta não deve ser aprovada ou rejeitada como um bloco único.

1. **Classificação:** investigar piloto restrito de triagem assistida por LLM, após avaliação com mais casos e comparação com alternativas simples.
2. **Encaminhamento:** priorizar regras institucionais auditáveis, com tratamento humano de exceções.
3. **Benefício financeiro e outras decisões de alto impacto:** manter decisão final com profissionais autorizados; não delegar concessão, revisão de nota ou sanções a um LLM.
4. **Rascunhos e respostas simples:** manter como possibilidades a avaliar nas próximas etapas, com base de informação aprovada, revisão e limites de atuação.

A experiência com os três testes mostra comportamentos adequados nos exemplos escolhidos, **não** prova confiabilidade geral. A viabilidade dependerá de qualidade mensurável, comparação com soluções convencionais, proteção de dados, governança e supervisão proporcional ao risco.

## 8. Checklist do Nível Básico

- [x] Compreender o cenário e o fluxo atual.
- [x] Decompor as seis funcionalidades.
- [x] Analisar em profundidade três funcionalidades com perfis distintos.
- [x] Responder às sete perguntas obrigatórias para cada uma.
- [x] Criar prompt V1 com contexto, tarefa, instruções e formato.
- [x] Registrar três execuções com casos fictícios e respostas fornecidas pela autora.
- [x] Avaliar resultados e limitações.
- [x] Produzir recomendação preliminar fundamentada.


**Nota de integridade:** as mensagens são fictícias. Nenhum dado pessoal, acadêmico ou financeiro real de estudantes foi utilizado. As respostas dos três testes foram transcritas a partir dos resultados gerados.