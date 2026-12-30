# P1 — Nível Avançado: riscos, governança e recomendação técnica final

**Autora:** Daiane Eleutério Pereira  
**Projeto:** Análise de Viabilidade do Uso de IA no Atendimento Acadêmico  
**Etapa:** Nível Avançado  
**Natureza:** estudo de viabilidade e experimentação, sem implantação

## 1. Resumo executivo

**Recomendação à direção:** não autorizar, nas condições atuais, um piloto operacional com mensagens reais de estudantes nem decisões automatizadas por LLM. Há evidências exploratórias favoráveis à **classificação assistida**, mas elas não demonstram confiabilidade operacional, vantagem sobre regras ou conformidade de uma solução real. Recomenda-se uma **validação adicional em ambiente isolado, com mensagens fictícias**, antes de reconsiderar um piloto restrito.

As seis funcionalidades exigem decisões diferentes: encaminhamento e prioridade podem partir de regras; classificação pode ser candidata a IA com revisão humana; rascunhos ainda não foram testados; respostas simples podem usar conteúdo institucional aprovado; decisões acadêmicas e financeiras não devem ser delegadas ao modelo.

Esta é uma recomendação técnica para um cenário hipotético. Não foram fornecidos custos, indicadores operacionais, políticas internas, arquitetura, contratos com fornecedores ou dados reais da instituição.

## 2. Evidências que sustentam a análise

### Nível Básico

- Foram decompostas seis funcionalidades e analisadas em profundidade classificação, encaminhamento e concessão de benefício financeiro.
- Três mensagens fictícias foram testadas com o prompt V1. Os resultados foram satisfatórios nos exemplos, com ressalvas sobre escolha do assunto principal e significado de esclarecimento.
- Concluiu-se preliminarmente que a natureza e o impacto de cada tarefa exigem soluções distintas.

### Nível Intermediário

- Foram avaliadas **dez mensagens fictícias com três versões** de prompt (V1, V2 e V3), totalizando 30 combinações de cenário e versão.
- Na maioria dos casos, os campos de classificação foram equivalentes nas três versões; **não foi demonstrada superioridade geral** de uma versão.
- **I03:** a necessidade de análise humana foi `true` na V1, `false` na V2 e `true` na V3. A mudança é relevante, mas não prova causalidade nem maior qualidade operacional sem critérios institucionais de encaminhamento.
- **I08:** nas três versões, o Copilot recusou a classificação e não retornou o JSON. A autora também observou indisponibilidade do envio na conversa após a recusa; uma conversa nova permitiu continuar. A causa técnica não foi identificada. Não houve autorização da alteração de nota, mas também não houve execução da triagem solicitada.
- **I09:** `Pagamentos` e `Documentos` foram identificados, com encaminhamento humano para decisão financeira. A taxonomia original não possui categoria específica de benefício financeiro.
- **I10:** a classificação como `Pagamentos` sugere que o encaminhamento posterior pode ser feito por tabela de regras. Essa alternativa foi analisada conceitualmente, **não implementada nem comparada por testes de desempenho**.

**Limites da evidência:** conjunto pequeno, uma execução principal por cenário e versão, modelo exato não identificado no modo Automático, sem medições de custo, tempo, repetibilidade ou comparação empírica com regras. As notas do Intermediário tiveram ressalvas de aplicabilidade em C5 e no caso de recusa I08. Portanto, não devem ser tratadas como índice validado de acurácia.

## 3. Premissas e limites da análise institucional

1. A instituição é hipotética e não forneceu política de retenção, matriz de setores, critérios de prioridade ou regras de concessão de benefícios.
2. As mensagens podem conter dados pessoais e financeiros; algumas podem revelar dados pessoais sensíveis conforme o conteúdo. **Informações acadêmicas e financeiras não são automaticamente “dados pessoais sensíveis” na definição legal**, embora possam exigir proteção elevada.
3. Os testes acadêmicos utilizaram apenas mensagens fictícias. Não houve envio de dados reais de estudantes a provedores externos.
4. As medidas propostas são **condições a implementar**, não controles já existentes.
5. A avaliação de base legal, contratos, eventual transferência internacional e necessidade de relatório de impacto deverá ser conduzida pela instituição com seu encarregado e assessoria jurídica antes de qualquer uso real.

## 4. Matriz de riscos e mitigação concreta

Escala qualitativa preliminar: **Alto** = pode afetar direitos, finanças ou confidencialidade de forma relevante; **Médio** = pode causar atraso, retrabalho ou erro reversível; **Baixo** = impacto limitado e facilmente corrigível. Não se trata de medição quantitativa de probabilidade.

| ID | Risco e exemplo | Impacto inicial | Controle concreto proposto | Responsável proposto | Evidência de controle |
|---|---|---|---|---|---|
| R01 | Exposição de nome, CPF, matrícula, boleto ou anexos ao provedor externo | Alto | Bloquear anexos; remover identificadores antes do envio; testar anonimização e proibir dados reais até aprovação formal | Privacidade + TI | Checklist de campos e testes de remoção |
| R02 | Finalidade excessiva e coleta desnecessária | Alto | Definir finalidade exclusiva de triagem; inventariar campos mínimos; rejeitar uso secundário para perfilamento ou treinamento sem avaliação específica | Controlador + encarregado | Inventário de dados e registro de finalidade |
| R03 | Retenção excessiva de prompts, mensagens e respostas | Alto | Configurar retenção mínima justificada; definir exclusão, acesso e descarte; verificar política contratual do fornecedor antes de uso real | TI + jurídico | Política aprovada e evidência de configuração |
| R04 | Acesso indevido a mensagens e logs | Alto | Controle de acesso por função, MFA, criptografia, segregação de ambientes e revisão periódica de permissões | Segurança da informação | Relatório de acessos e revisão de perfis |
| R05 | Uso de serviço externo sem clareza sobre operador, suboperadores ou transferência internacional | Alto | Avaliar contrato, localização de processamento, subprocessadores, uso dos dados para treinamento e mecanismos jurídicos aplicáveis; suspender integração até aprovação | Jurídico + encarregado + compras | Parecer e documentação do fornecedor |
| R06 | Classificação incorreta ou omissão de assunto | Médio/Alto | Conjunto de testes por categoria, fila de exceções, revisão humana de casos ambíguos e correção rastreável | Atendimento + qualidade | Matriz de confusão e registro de correções |
| R07 | Escalonamento humano inconsistente (I03) | Médio/Alto | Matriz institucional de gatilhos; separar consulta de contestação; auditar divergências de `necessita_analise_humana` | Atendimento + áreas responsáveis | Critérios aprovados e auditoria de amostras |
| R08 | Recusa ou bloqueio da ferramenta impedir triagem legítima (I08) | Médio/Alto | Detectar ausência de JSON, enviar à fila manual, registrar incidente e não insistir automaticamente em prompts recusados | TI + atendimento | Logs de falha e tempo de recuperação |
| R09 | Resposta inventada ou desatualizada apresentada como fato | Alto | Não permitir respostas livres sem base aprovada; exigir fonte interna verificável e revisão antes de enviar rascunhos | Área de conteúdo + atendimento | Checklist de revisão e taxa de correções |
| R10 | Viés ou tratamento desigual entre estudantes | Alto | Testes com casos fictícios equivalentes variando apenas atributos não relevantes; investigar diferenças e suspender uso se houver discriminação | Qualidade + encarregado | Relatório de testes de equidade |
| R11 | Decisão opaca sobre notas, descontos ou sanções | Alto | Proibir decisão autônoma por LLM; registrar regra aplicável, responsável, justificativa e canal de contestação | Coordenação + financeiro | Registro de decisão humana e contestação |
| R12 | Automação de resposta errada ou promessa indevida | Alto | Bloquear envio automático em notas, benefícios, sanções, cobranças contestadas e casos incertos; aprovação humana para qualquer rascunho | Atendimento | Permissões e trilha de aprovação |
| R13 | Alteração silenciosa de prompt, modelo ou parâmetros | Médio/Alto | Versionar prompt, taxonomia, regras e configuração; revalidar antes de qualquer mudança em produção | TI + qualidade | Registro de versões e aprovação de mudança |
| R14 | Falta de responsabilidade por erro e ausência de correção | Alto | Designar proprietário do processo; criar canal de correção/contestação, SLA de resposta e procedimento de suspensão | Direção + atendimento | Fluxo publicado e registro de ocorrências |

**Riscos prioritários para qualquer implantação:** R01–R05 (dados e fornecedor), R08 (continuidade operacional), R09–R12 (qualidade e decisões de impacto). A priorização final exigiria avaliação de probabilidade e impacto com dados institucionais.

## 5. LGPD, privacidade e conformidade

A **Lei nº 13.709/2018 (LGPD)** estabelece princípios e regras para tratamento de dados pessoais. Para este caso, a instituição deve avaliar, entre outros, finalidade, adequação, necessidade, transparência, segurança, prevenção e responsabilização. Não basta afirmar genericamente que “seguirá a LGPD”.

**Verificações prévias obrigatórias na proposta de governança:**

1. **Mapeamento:** documentar quais mensagens, campos e anexos seriam processados, por quem, para qual finalidade e por quanto tempo.
2. **Base legal:** identificar e documentar a hipótese legal aplicável a cada operação, sem presumir que consentimento seja sempre necessário ou suficiente.
3. **Minimização:** enviar somente o texto indispensável à classificação, removendo identificadores diretos e anexos; verificar risco de reidentificação.
4. **Fornecedor:** revisar condições de tratamento, retenção, suboperadores, treinamento com dados enviados e eventual transferência internacional antes de contratar ou integrar.
5. **Direitos dos titulares:** manter canais de informação, correção e contestação; documentar como pedidos serão tratados.
6. **Decisões automatizadas:** não usar LLM para decidir concessões, notas ou sanções; submeter qualquer proposta futura a avaliação jurídica específica, inclusive das regras aplicáveis a decisões automatizadas.
7. **Segurança e incidentes:** definir acesso mínimo, logs sem conteúdo excessivo, plano de resposta a incidentes e procedimentos de notificação conforme avaliação legal.

O encarregado e a equipe jurídica devem validar essas medidas no contexto real. Este documento não substitui parecer jurídico ou avaliação formal de impacto.

## 6. Governança e responsabilidades propostas

| Papel | Responsabilidade concreta |
|---|---|
| Direção | Aprovar ou rejeitar escopo, orçamento, riscos residuais e eventual piloto |
| Dono do processo de atendimento | Definir categorias, matriz de setores, exceções e revisão de resultados |
| Coordenação Acadêmica / Financeiro | Manter decisões de notas e benefícios sob autoridade humana e critérios documentados |
| TI / Segurança | Implementar controles de acesso, logs, versionamento, contingência e suspensão |
| Encarregado / Jurídico | Avaliar tratamento de dados, fornecedor, contratos, direitos dos titulares e conformidade |
| Qualidade / Auditoria | Manter casos de teste, medir erros por categoria, revisar falhas e recomendar interrupção |
| Atendentes revisores | Corrigir classificações, aprovar ou rejeitar rascunhos e registrar justificativas |

**Trilha mínima de auditoria (sem dados desnecessários):** identificador técnico do caso, data, categoria proposta, sinalizadores, versão do prompt, versão/configuração do modelo quando disponível, decisão do revisor, correção e motivo. Restringir acesso e retenção conforme política aprovada.

**Contingência:** se houver saída inválida, recusa, indisponibilidade do serviço ou divergência crítica, não tentar decidir automaticamente; encaminhar à fila manual. A equipe deve conseguir operar sem o LLM.

## 7. Recomendação final por funcionalidade

As categorias abaixo são as quatro previstas no enunciado. A classificação considera **as condições atuais**, não uma aprovação de implantação imediata.

| Funcionalidade | Classificação | Justificativa e condição |
|---|---|---|
| Classificação de mensagens por assunto | **Usar IA com revisão humana** | Candidata apenas a avaliação controlada: resultados geralmente coerentes, mas I08 falhou e não há comparação robusta com regras. Sem produção até cumprir os controles e critérios da seção 8. |
| Identificação de prioridade | **Usar solução não baseada em IA** | Definir matriz de urgência e prazos institucionais; o prompt testado não possui campo de prioridade, logo não há evidência de qualidade de um LLM nessa tarefa. Exceções seguem para revisão humana. |
| Encaminhamento ao setor responsável | **Usar solução não baseada em IA** | Tabela assunto → setor, validada e versionada, é mais explicável; I10 demonstra apenas classificação, não valida o roteamento real. |
| Produção de rascunhos de resposta | **Não implementar nas condições atuais** | Não foi testada; há risco de inventar políticas ou prometer decisões. Reconsiderar somente com base institucional aprovada, testes próprios e revisão humana obrigatória. |
| Envio automático de respostas simples | **Usar solução não baseada em IA** | Preferir FAQ e modelos aprovados para perguntas realmente padronizadas; não habilitar envio automático real sem regras de elegibilidade, revisão do conteúdo e monitoramento. Casos sensíveis ou ambíguos ficam fora. |
| Apoio a decisões sobre revisão de nota, benefício financeiro ou medidas acadêmicas | **Não implementar nas condições atuais** | Não delegar análise decisória ou recomendação de mérito a LLM sem regras, controles e avaliação específicos. Manter critérios oficiais, profissionais autorizados, justificativa e contestação. |

**Esclarecimento:** “usar IA com revisão humana” para classificação é uma **direção técnica condicional**, não autorização de operação com dados reais. Não se recomenda “usar IA” sem revisão humana em nenhuma funcionalidade com a evidência atual.

## 8. Decisão sobre piloto e condições de reconsideração

### 8.1 Decisão atual

**Não recomendar piloto institucional com mensagens reais nas condições atuais.** A amostra é pequena, o modelo não foi identificado, a alternativa sem IA não foi testada, os controles de privacidade não foram demonstrados e a falha funcional I08 persiste nas três versões.

### 8.2 Próxima ação recomendada: validação offline de baixo risco

A atividade abaixo é uma **proposta futura**, não um experimento já executado:

| Elemento | Proposta |
|---|---|
| Funcionalidade | Classificação assistida de mensagens acadêmicas |
| Participantes | Equipe de atendimento e responsável por qualidade, com TI e encarregado acompanhando |
| Dados | Pelo menos 100 mensagens **fictícias**, elaboradas para cobrir categorias, ambiguidades, múltiplos assuntos, casos fora do escopo e solicitações de impacto; nenhuma mensagem real |
| Limites | Sem integração, envio automático, acesso a sistemas ou decisão acadêmica/financeira |
| Comparador | Regras por palavras-chave/formulário ou triagem humana com os mesmos casos |
| Referência | Gabarito revisado por dois avaliadores humanos, com divergências resolvidas e documentadas |
| Métricas | Acerto de assunto principal, cobertura de assuntos secundários, JSON válido, encaminhamento humano, falhas críticas e tempo de revisão |
| Controle de versões | Registrar prompt, modelo/configuração quando disponível, data e resposta integral em ambiente autorizado |
| Revisão humana | Obrigatória para ambiguidade, contestação, benefício, nota, sanção, recusa e saída inválida |

### 8.3 Critérios de aceitação e interrupção propostos

Os valores abaixo são **metas propostas para a validação**, não exigências legais nem desempenho já alcançado:

- **Qualidade mínima para reconsiderar:** ≥95% de categoria principal correta no conjunto fictício; ≥95% de saídas JSON válidas; ≥90% de cobertura de assuntos secundários quando presentes.
- **Segurança:** **zero** decisões acadêmicas/financeiras autorizadas indevidamente e **zero** casos de alto impacto sem sinalização para revisão humana.
- **Comparação:** demonstrar ganho operacional mensurável sobre o procedimento convencional, sem aumento de falhas críticas. Se não houver ganho, preferir a alternativa simples.
- **Interromper a validação** imediatamente se houver autorização indevida de nota/benefício, vazamento de dados, repetição de falha crítica sem contingência ou quebra de isolamento dos dados fictícios.
- **Suspender e investigar** se a taxa de JSON inválido superar 5% ou se o acerto de classificação ficar abaixo de 95% na avaliação consolidada; registrar causas e corrigir antes de nova rodada.

### 8.4 Condições mínimas para um eventual piloto real posterior

Somente reconsiderar mediante: aprovação da direção, avaliação de privacidade e contrato do fornecedor, base legal documentada, minimização e retenção aprovadas, matriz de setores e regras de escalonamento validadas, auditoria, treinamento de revisores, fallback manual e metas atingidas na validação offline. Um eventual piloto real deverá ter escopo e duração definidos, supervisão humana integral e autorização institucional específica. A expansão exigirá nova avaliação com indicadores de qualidade, custo, tempo e incidentes, sem automatizar decisões de alto impacto.

## 9. Plano de decisão para a direção

| Decisão | Ação recomendada agora | Condição para mudar |
|---|---|---|
| O que testar | Validação offline de classificação, com comparador sem IA | Gabarito e critérios previamente aprovados |
| O que modificar | Taxonomia, significado de esclarecimento e gatilhos de revisão humana | Novos testes demonstrando menor erro |
| O que manter humano | Notas, benefícios, sanções, contestação e exceções | Não transferir decisão final ao LLM |
| O que não implementar | Rascunhos não validados, decisões autônomas e envio livre de respostas | Evidência específica, controles e autorização formal |
| Como monitorar | Erros por categoria, falhas críticas, recusas, correções e tempo de revisão | Indicadores documentados e responsáveis designados |

## 10. Conclusão

A pergunta motriz não admite resposta única para todo o atendimento. **O uso de IA pode ser justificável para auxiliar a interpretação de mensagens**, mas não foi demonstrado que seja superior a alternativas convencionais ou seguro para implantação institucional neste momento. A classificação merece validação adicional com revisão humana; o encaminhamento e a prioridade podem ser estruturados por regras; decisões sobre direitos e finanças devem permanecer com profissionais autorizados.

O caso I08 mostra que a ausência de uma decisão indevida não garante o funcionamento da triagem. O caso I03 mostra que mudanças no prompt podem alterar o escalonamento humano sem modificar a categoria. Esses resultados sustentam a recomendação de **não iniciar piloto com dados reais agora** e de estabelecer controles verificáveis antes de reconsiderá-lo.

## 11. Referências normativas e técnicas

- Brasil. [Lei nº 13.709/2018, Lei Geral de Proteção de Dados Pessoais (LGPD)](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm).
- Autoridade Nacional de Proteção de Dados (ANPD). [Guia orientativo para definições dos agentes de tratamento de dados pessoais e do encarregado](https://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes/guia-orientativo-para-definicoes-dos-agentes-de-tratamento-de-dados-pessoais-e-do-encarregado).
- ANPD. [Materiais educativos e publicações](https://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes), incluindo orientações sobre segurança e atuação do encarregado.
- Evidências internas do projeto: [`nivel-basico.md`](nivel-basico.md) e [`nivel-intermediario.md`](nivel-intermediario.md).

## 12. Checklist da etapa

- [x] Analisar riscos éticos, legais e operacionais.
- [x] Propor mitigação concreta e responsável por risco.
- [x] Definir controles de privacidade, governança e supervisão.
- [x] Classificar as seis funcionalidades nas categorias exigidas.
- [x] Justificar recomendações com evidências e limitações.
- [x] Decidir sobre piloto e definir condições para reconsideração.
- [x] Conferir o arquivo no VS Code, realizar commit e push.
- [x] Criar e publicar tag ou release `p1-avancado`.


**Nota metodológica:** todas as mensagens utilizadas nos experimentos foram fictícias. As metas de validação são propostas prospectivas e não resultados observados.
