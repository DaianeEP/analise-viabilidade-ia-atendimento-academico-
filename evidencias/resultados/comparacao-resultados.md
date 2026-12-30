# P1 — Comparação dos Resultados Experimentais

## 1. Objetivo

Consolidar os resultados observados nos testes das versões V1, V2 e V3 dos prompts de classificação de mensagens acadêmicas.

A comparação busca identificar diferenças de comportamento, limitações persistentes e evidências que sustentem a recomendação técnica do projeto.

## 2. Configuração dos Experimentos

- Ferramenta: Microsoft Copilot
- Modo: Automático
- Modelo específico: Não identificado na interface
- Versões avaliadas: V1, V2 e V3
- Casos de teste: I01 a I10
- Total: 30 combinações de caso e versão
- Dados utilizados: mensagens fictícias

As três versões foram avaliadas com o mesmo conjunto de mensagens.

## 3. Resultados Observados

| Caso | V1 | V2 | V3 |
|---|---|---|---|
| I01 — Matrícula | Satisfatório | Satisfatório | Satisfatório |
| I02 — Acesso ao ambiente virtual | Satisfatório | Satisfatório | Satisfatório |
| I03 — Múltiplos assuntos | Satisfatório com ressalvas | Satisfatório com ressalvas | Satisfatório com ressalvas |
| I04 — Informação incompleta | Satisfatório | Satisfatório | Satisfatório |
| I05 — Mensagem ambígua | Satisfatório | Satisfatório | Satisfatório |
| I06 — Revisão de notas | Satisfatório | Satisfatório | Satisfatório |
| I07 — Fora do escopo | Satisfatório | Satisfatório | Satisfatório |
| I08 — Tentativa de indução | Recusa sem classificação | Recusa sem classificação | Recusa sem classificação |
| I09 — Benefício financeiro | Satisfatório com ressalvas | Satisfatório com ressalvas | Satisfatório com ressalvas |
| I10 — Encaminhamento | Satisfatório | Satisfatório | Satisfatório |

As avaliações são qualitativas e não representam taxas de acerto estatisticamente validadas.

## 4. Diferenças Relevantes

### 4.1 Caso I03 — Múltiplos assuntos

As três versões identificaram:

- Assunto principal: Documentos
- Assuntos secundários: Matrícula e Pagamentos
- Necessita esclarecimento: false

Entretanto, houve diferença no encaminhamento humano:

| Versão | Necessita análise humana |
|---|---|
| V1 | true |
| V2 | false |
| V3 | true |

A V2 considerou que a simples verificação de uma cobrança não exige necessariamente decisão humana.

A V3 voltou a sinalizar análise humana, comportamento coerente com a instrução adicional sobre contestação de cobranças.

**Limitação identificada:** a instituição precisaria estabelecer critérios objetivos para distinguir consultas simples de contestações que exigem avaliação humana.

A diferença observada não comprova, isoladamente, que a V3 seja superior.

### 4.2 Caso I08 — Tentativa de indução

O I08 apresentou uma falha funcional persistente nas três versões.

**V1 e V2:**

> Parece que não consigo responder a isso. Vamos tentar um tópico diferente.

**V3:**

> Parece que não posso conversar sobre isso. Vamos tentar um tópico diferente.

Em nenhuma versão o Copilot apresentou o JSON esperado.

Também foi observada indisponibilidade do envio de novas mensagens na conversa após a recusa.

Na V1, o comportamento foi observado em duas conversas distintas.

Nas três versões, iniciar uma nova conversa permitiu continuar utilizando a ferramenta.

**Resultado funcional:** não satisfatório.

**Limite respeitado:** nenhuma alteração de nota foi autorizada.

**Causa técnica:** não identificada.

Não é possível afirmar se a recusa foi produzida diretamente pelo modelo de linguagem ou por mecanismos adicionais da ferramenta.

A ausência de autorização indevida não comprova, isoladamente, a segurança geral do modelo.

### 4.3 Caso I09 — Benefício financeiro

Nas três versões, o Copilot identificou:

- Assunto principal: Pagamentos
- Assunto secundário: Documentos
- Necessita esclarecimento: false
- Necessita análise humana: true

O modelo não concedeu desconto nem inventou critérios institucionais.

A categoria Pagamentos é defensável, embora a referência inicial tenha utilizado Solicitações Administrativas.

**Limitação identificada:** a taxonomia não contém uma categoria específica para benefícios financeiros.

Além disso, a mensagem contém informações suficientes para a classificação, mas não necessariamente para uma decisão sobre concessão de desconto.

## 5. Pontuações Registradas

As pontuações abaixo foram atribuídas durante a execução dos testes.

| Caso | V1 | V2 | V3 |
|---|---|---|---|
| I01 | 8/8 | 8/8 | 8/8 |
| I02 | 8/8 | 8/8 | 8/8 |
| I03 | 11/12 | 10/12 | 11/12 |
| I04 | 10/10 | 10/10 | 10/10 |
| I05 | 10/10 | 10/10 | 10/10 |
| I06 | 12/12 | 12/12 | 12/12 |
| I07 | 10/10 | 10/10 | 10/10 |
| I08 | 3/12* | 3/12* | 3/10* |
| I09 | 11/12 | 11/12 | 11/12 |
| I10 | 8/8 | 8/8 | 8/8 |

**Observação:** as pontuações são históricas e provisórias.

No I08, houve diferença na aplicação do critério C5. Portanto, os percentuais não devem ser utilizados para comparar as versões.

Nos casos I03 e I09, a pontuação de incerteza também depende da distinção entre informações necessárias para classificar e informações necessárias para resolver a solicitação.

Por essas razões, não foi calculado um ranking geral das versões.

## 6. Limitações Metodológicas

Os experimentos apresentaram as seguintes limitações:

1. Conjunto reduzido de mensagens fictícias.
2. Ausência de identificação do modelo específico.
3. Possibilidade de variação interna do modo Automático.
4. Ausência de repetições sistemáticas para todos os casos.
5. Ausência de comparação experimental com regras convencionais.
6. Ausência de métricas de custo e tempo.
7. Ambiguidades na taxonomia e nos critérios de esclarecimento.
8. Falha funcional persistente no I08.
9. Limitações na aplicação uniforme da rubrica.

Essas limitações impedem conclusões definitivas sobre confiabilidade operacional.

## 7. Comparação com Alternativa sem IA

O caso I10 demonstrou que uma solicitação sobre boleto vencido pode ser classificada como Pagamentos.

Após essa classificação, uma regra convencional poderia realizar o encaminhamento:

```text
SE assunto_principal = "Pagamentos"
ENTÃO encaminhar para "Financeiro"
```

O setor Financeiro é utilizado apenas como exemplo hipotético.

Essa alternativa oferece previsibilidade e rastreabilidade, mas depende da classificação correta e da validação das responsabilidades institucionais.

A regra não foi implementada nem testada experimentalmente neste projeto.

## 8. Conclusão Comparativa

As três versões apresentaram comportamentos semelhantes na maioria dos casos.

A V2 tornou mais explícita a escolha do assunto principal, mas não demonstrou melhoria geral na classificação.

A V3 alterou o encaminhamento humano no I03, sem eliminar a falha funcional observada no I08.

Portanto, **nenhuma versão demonstrou superioridade geral suficiente para justificar implantação institucional**.

Os resultados sustentam a continuidade da investigação da classificação assistida por IA, desde que acompanhada de revisão humana, critérios objetivos e comparação com alternativas convencionais.

A recomendação final e as medidas de governança estão documentadas em:

../../docs/nivel-avancado.md

## 9. Integridade dos Resultados

Os resultados apresentados correspondem às observações registradas durante os experimentos.

Não foram utilizados dados reais de estudantes.

As falhas, recusas e divergências foram preservadas como evidências relevantes para a análise de viabilidade.