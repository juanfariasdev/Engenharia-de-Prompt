# Self-Ask Prompting (Autointerrogação)

## Definição

**Self-Ask Prompting** (Autointerrogação / Self-Questioning / Socratic Questioning) é uma técnica de engenharia de prompt na qual você **instrui o modelo de IA a fazer perguntas intermediárias para si mesmo antes de responder a pergunta original**, identificando quais sub-perguntas ou informações são necessárias e respondendo-as sequencialmente.

Em vez de tentar responder diretamente, a IA primeiro **decompõe o problema em sub-problemas mais simples**, responde cada um, e só então sintetiza para chegar à resposta final.

O objetivo é **estruturar o raciocínio de forma Socrática**, forçando pensamento estruturado e revelando suposições críticas.

**Em resumo**: A IA não apenas responde sua pergunta; ela primeiro pergunta para si mesma: "Para responder isso completamente, preciso saber X, Y e Z. Deixe-me responder essas sub-perguntas primeiro".

***

## O Problema: Por Que Self-Ask Funciona Melhor?

Quando você faz uma pergunta diretamente:
- ❌ A IA responde superficialmente
- ❌ Pula etapas críticas de raciocínio
- ❌ Faz suposições sem explicitar
- ❌ Você não vê o "pensamento por trás"

**Com Self-Ask Prompting**:
- ✅ Sub-perguntas são explícitas
- ✅ Cada sub-pergunta é respondida completamente
- ✅ Suposições são claras e testáveis
- ✅ Raciocínio é totalmente transparente

**Analogia prática**: É como você mesmo resolvendo um problema matemático. Você não tenta resolver diretamente; você pergunta: "Primeiro, qual é X? ... Agora qual é Y? ... Agora sim posso calcular Z".

***

## Como Funciona

O processo é **autodirecionado, Socrático e estruturado**:

1. **Recebimento da Pergunta Original**: Você faz uma pergunta complexa
2. **Auto-interrogação**: A IA identifica quais sub-perguntas são críticas
3. **Explicitação das Sub-perguntas**: A IA lista as sub-perguntas em ordem lógica
4. **Resposta Sequencial**: A IA responde cada sub-pergunta
5. **Síntese Final**: A IA usa as respostas para chegar à resposta final

***

## Elementos-Chave de um Bom Self-Ask Prompting

### 1. **Identificação Clara de Sub-perguntas**
- ✅ "Que sub-perguntas preciso responder primeiro?"
- ❌ "Responda bem"

### 2. **Ordem Lógica das Sub-perguntas**
- ✅ "Sub-pergunta 1 (fundamentação) → 2 (contexto) → 3 (análise) → 4 (síntese)"
- ❌ Ordem aleatória

### 3. **Resposta Completa de Cada Sub-pergunta**
- ✅ Cada sub-pergunta tem resposta detalhada
- ❌ Respostas vagas às sub-perguntas

### 4. **Explicitação de Suposições**
- ✅ "Assumo que X porque Y"
- ❌ Suposições implícitas

### 5. **Síntese que Conecta as Sub-respostas**
- ✅ "Considerando as respostas anteriores, a resposta final é..."
- ❌ Resposta final desconectada das sub-respostas

***

## Templates Base

### Template Simples
```markdown
Responda esta pergunta através de autointerrogação:

[PERGUNTA ORIGINAL AQUI]

Processo:
1. Que sub-perguntas preciso responder?
2. Liste as 3-5 sub-perguntas críticas
3. Responda cada uma
4. Sintetize para resposta final
```

### Template Estruturado (Recomendado)
```markdown
## PERGUNTA ORIGINAL
[Pergunta que você quer responder]

***

## PASSO 1: IDENTIFICAR SUB-PERGUNTAS CRÍTICAS

Para responder isso completamente, preciso primeiro saber:

1. [Sub-pergunta 1 - Mais fundamental]
   - Por quê esta é crítica? [justificativa]

2. [Sub-pergunta 2 - Contexto/Informação]
   - Por quê esta é crítica? [justificativa]

3. [Sub-pergunta 3 - Análise]
   - Por quê esta é crítica? [justificativa]

4. [Sub-pergunta 4 - Síntese]
   - Por quê esta é crítica? [justificativa]

***

## PASSO 2: RESPONDER CADA SUB-PERGUNTA

### Sub-pergunta 1: [Título]
[Resposta detalhada com dados/contexto]

### Sub-pergunta 2: [Título]
[Resposta detalhada com dados/contexto]

### Sub-pergunta 3: [Título]
[Resposta detalhada com dados/contexto]

### Sub-pergunta 4: [Título]
[Resposta detalhada com dados/contexto]

***

## PASSO 3: SUPOSIÇÕES CRÍTICAS

Para esta análise, assumo:
- Suposição 1: [descrição] — [justificativa]
- Suposição 2: [descrição] — [justificativa]
- Suposição 3: [descrição] — [justificativa]

***

## PASSO 4: SÍNTESE E RESPOSTA FINAL

Considerando as respostas às sub-perguntas acima:

[RESPOSTA FINAL CONECTADA ÀS SUB-RESPOSTAS]

Justificativa: [Como cada sub-resposta contribui para a resposta final]
```

### Template para Decisões Complexas
```markdown
## DECISÃO A TOMAR
[Qual é a decisão?]

***

## SUB-PERGUNTAS CRÍTICAS

1. **CONTEXTO**: Qual é minha situação atual?
2. **OBJETIVOS**: O que quero alcançar?
3. **OPÇÕES**: Que alternativas existem?
4. **ANÁLISE**: Qual é o impacto de cada opção?
5. **RISCOS**: Quais são os riscos?
6. **ALINHAMENTO**: Como alinha com meus valores?

***

## RESPONDENDO CADA SUB-PERGUNTA

[Respostas estruturadas]

***

## RESPOSTA FINAL

[Decisão recomendada com justificativa conectada às sub-respostas]
```

***

## Exemplos Práticos Completos

### Exemplo 1: Decisão de Carreira (MBA)

#### PERGUNTA ORIGINAL
```
Devo fazer um MBA? Por favor, recomende.
```

#### PASSO 1: IDENTIFICAR SUB-PERGUNTAS

```
Para responder isso completamente, preciso saber:

1. Qual é meu objetivo profissional de longo prazo?
   → Crítica porque MBA é diferente para CEO vs. IC vs. Empreendedor

2. Qual é o ROI esperado de um MBA para meu caminho específico?
   → Crítica porque retorno varia: +300% salary (CEO) vs. +15% (IC)

3. Quanto tempo posso dedicar (2 anos full-time, 3 part-time)?
   → Crítica porque impacta carriera, vida pessoal, custo de oportunidade

4. Qual é meu orçamento (R$ 100k-300k)?
   → Crítica porque exclui/inclui determinadas escolas

5. Existem alternativas que servem melhor (bootcamps, network, self-learning)?
   → Crítica porque pode haver caminho mais direto que MBA
```

#### PASSO 2: RESPONDER CADA SUB-PERGUNTA

```
### Sub-pergunta 1: Qual é meu objetivo profissional?

[Usuário precisa responder — assumindo: Objetivo é chegar a C-suite/CEO]

Resposta: Meu objetivo é Chief Product Officer em 7-10 anos.
Impacto: Para C-suite, MBA de top school (INSEAD, Stanford) é estratégico.

***

### Sub-pergunta 2: Qual é o ROI de MBA para C-suite?

Dados:
- Salário CEO com MBA: média +300% vs. sem MBA
- Salário IC com MBA: média +15% vs. sem MBA
- Network value: priceless (conexões duram carreira inteira)
- Tempo: 2 anos de produtividade perdida

ROI para CEO: ALTO (300% salary increase + network)
ROI para IC: BAIXO (15% increase não justifica 2 anos)

Conclusão: Para C-suite, ROI é excelente. Para IC, não.

***

### Sub-pergunta 3: Quanto tempo posso dedicar?

[Usuário precisa responder — assumindo: Posso fazer part-time 3 anos]

Resposta: Posso fazer part-time (20h/semana) por 3 anos.
Impacto: Part-time é viável, menos intenso, mantém trabalho/renda

***

### Sub-pergunta 4: Qual é meu orçamento?

[Usuário precisa responder — assumindo: R$ 250k disponível]

Resposta: Tenho R$ 250k para investir.
Impacto: Alcança top schools globais (INSEAD, IMD, NUS)

***

### Sub-pergunta 5: Existem alternativas?

Alternativas:
1. Executive Education (1-2 meses): Custo menor, impacto limitado
2. Self-learning + Networking: Custo ~0, mas sem credencial
3. Bootcamp de especialização: Custo R$ 30k, tempo 6 meses, credencial fraca
4. Mudar de empresa (aprender na prática): Custo ~0, tempo contínuo, resultado incerto

Para C-suite: Nenhuma alternativa substitui MBA de top school (rede, credencial, aprendizado)
```

#### PASSO 3: SUPOSIÇÕES CRÍTICAS

```
- Suposição 1: Objetivo C-suite é real e quer perseguir — se mudar, decisão muda
- Suposição 2: Top school MBA abre portas C-suite — verdade para 95% de casos
- Suposição 3: Part-time é viável sem sacrificar performance — depende do job atual
- Suposição 4: Rede de MBA dura carreira inteira — dados suportam
```

#### PASSO 4: SÍNTESE E RESPOSTA FINAL

```
RECOMENDAÇÃO: SIM, fazer MBA em top school internacional

JUSTIFICATIVA:
- Objetivo C-suite (Sub-pergunta 1) + ROI alto para C-suite (Sub-2) = MBA é investimento estratégico
- Part-time é viável (Sub-3) + orçamento cobre top schools (Sub-4) = executável
- Nenhuma alternativa substitui a rede + credencial de top MBA (Sub-5) = caminho mais direto

CONDIÇÕES:
✓ Escolha school com brand global (INSEAD, Stanford, IMD, NUS)
✓ Network é mais importante que ranking (30% do valor é conexões)
✓ Mantenha job atual durante part-time (experiência prática + renda)
✓ Defina objetivo claro pós-MBA (que porta quer abrir?)

TIMING: Comece em 12 meses (quando terminar projeto atual)

ALTERNATIVA SE MUDAR OPINIÃO:
- Se objetivo mudar para IC: Executive Ed é suficiente
- Se orçamento reduzir: Self-learning + strong network
- Se tempo não permitir: Adie 2 anos
```

***

### Exemplo 2: Problema Técnico (Sistema Lento)

#### PERGUNTA ORIGINAL
```
Por que meu aplicativo Node.js está muito lento em produção?
```

#### PASSO 1: SUB-PERGUNTAS

```
Para diagnosticar corretamente, preciso saber:

1. Qual é a baseline de "normal"? (requisita 1s, agora leva 10s?)
   → Crítica porque "lento" é relativo

2. Quando começou (sempre assim, ou piorou recentemente)?
   → Crítica porque indica causa (código novo vs. crescimento de dados)

3. É lento em requisita específicas ou em todas?
   → Crítica porque reduz escopo (1 rota vs. toda aplicação)

4. Como está a infraestrutura (CPU, memória, conexão BD)?
   → Crítica porque pode ser infraestrutura, não código

5. Qual é a métrica exata (P95 latency, throughput)?
   → Crítica porque direciona investigação
```

#### PASSO 2: RESPONDER CADA SUB-PERGUNTA

```
### Sub-pergunta 1: Baseline de "normal"?
Resposta: GET /users levava 200ms, agora leva 3-5s. 10-15x mais lento.

### Sub-pergunta 2: Quando começou?
Resposta: Piorou nos últimos 3 dias, coincide com deploy de nova feature.

### Sub-pergunta 3: Qual requisita é lenta?
Resposta: Principalmente GET /users e GET /reports. GET /auth é rápido.

### Sub-pergunta 4: Infraestrutura está boa?
Resposta: CPU 20%, memória 45%, conexão BD parece normal (~50ms latency).

### Sub-pergunta 5: Métrica exata?
Resposta: P95 latency 3-5s, P99 8s. Throughput caiu de 1000 req/s para 200.
```

#### PASSO 3: SUPOSIÇÕES

```
- Causa é código novo (deploy 3 dias atrás)
- Problemas específicas /users e /reports sugerem N+1 queries
- Infraestrutura é suficiente (causa é código, não hardware)
```

#### PASSO 4: RESPOSTA FINAL

```
DIAGNÓSTICO PROVÁVEL: N+1 queries na nova feature

PROCESSO DE INVESTIGAÇÃO:
1. Rollback do deploy 3 dias atrás (confirma causa = código novo)
2. Se voltou ao normal: Problema é na nova feature
3. Analise queries em /users (provável culprit)
4. Procure por loops que fazem BD queries
5. Use: SELECT N+1 profiler / APM tool

SOLUÇÃO RÁPIDA:
- Eager load relationships no Prisma: { include: { relatedData: true } }
- Batch queries se necessário
- Add caching se possível

MÉTRICA DE SUCESSO:
- GET /users volta para ~200ms
- Throughput volta para 1000 req/s
```

***

### Exemplo 3: Estratégia de Marketing

#### PERGUNTA ORIGINAL
```
Qual é a melhor estratégia de marketing para minha startup SaaS?
```

#### PASSO 1: SUB-PERGUNTAS

```
1. Qual é meu produto e seu diferencial?
2. Qual é meu mercado-alvo específico?
3. Qual é meu orçamento de marketing?
4. Qual é minha matéria-prima (time, expertise)?
5. Qual é meu timeline (bootstrap vs. venture-funded)?
6. O que funcionou (ou não) para competidores?
```

#### PASSO 2: RESPONDER (Assumindo Cenário)

```
1. Produto: Email validation SaaS, diferencial = 99.9% acurácia
2. Mercado-alvo: E-commerce platforms (5k-100k customers)
3. Orçamento: R$ 10k/mês
4. Time: 2 pessoas (founder + 1 dev)
5. Timeline: Bootstrap, sem investor
6. Competidores: ZeroBounce (ads heavy), RealEmail (content-heavy)
```

#### PASSO 4: RESPOSTA FINAL

```
RECOMENDAÇÃO: Content Marketing + Community (não ads pagos)

RAZÃO: Orçamento R$ 10k + time pequeno não competem em PPC.
Estratégia contrária (ZeroBounce) é mais econômica.

PLANO:
1. Content: Semanalmente 1 technical guide sobre email validation
2. Community: Ativo em Dev.to, ProductHunt, HN
3. Partnerships: Integre com Shopify, WooCommerce
4. Benchmarks: Publicar estudos anuais de email quality

MÉTRICA: 100 sign-ups/mês → 1000 em 12 meses
```

***

## Variações Úteis de Self-Ask Prompting

### 1. **Self-Ask + Chain of Thought**
Combine para máxima estrutura:

```markdown
Fazendo auto-perguntas (Self-Ask) E pensando passo-a-passo (CoT):

1. Que sub-perguntas preciso?
2. Para cada sub-pergunta, pense passo-a-passo
3. Sintetize
```

### 2. **Self-Ask + Debugging**
Para troubleshooting:

```markdown
Que perguntas diagnósticas preciso fazer?
1. É relacionado a [causa A]? Como verificar?
2. É relacionado a [causa B]? Como verificar?
3. Baseado em respostas, qual é o problema?
```

### 3. **Self-Ask Adversarial**
Questione sua própria resposta:

```markdown
Após responder, faça perguntas críticas:
- O que está errado nesta resposta?
- Que assunção mais importante posso estar errado?
- Qual é o pior caso?
```

***

## Quando Usar Self-Ask Prompting

- ✅ **Problemas complexos com múltiplas sub-perguntas** - Que exigem informações intermediárias

- ✅ **Quando você quer ver raciocínio decomposto** - Entender como a IA pensa

- ✅ **Análise estratégica** - Com múltiplas variáveis interdependentes

- ✅ **Troubleshooting e diagnóstico** - Passo-a-passo lógico

- ✅ **Quando pergunta original é vaga** - Auto-interrogação clarifica

- ✅ **Decisões importantes** - Que exigem múltiplas perspectivas

- ✅ **Aprendizado do usuário** - Você vê o raciocínio completo

- ❌ **NÃO use para** - Respostas triviais, perguntas simples com resposta direta

***

## Vantagens

- ✅ **Decompõe problemas complexos** - Em sub-problemas mais simples

- ✅ **Revela suposições** - Tudo é explícito

- ✅ **Raciocínio estruturado** - Mais lógico e ordenado

- ✅ **Fácil validar** - Você pode checar cada sub-pergunta

- ✅ **Facilita clarificação** - Se sub-pergunta é vaga, você clarifica

- ✅ **Transparência total** - Ver "como a IA pensa"

- ✅ **Melhora qualidade** - Não pula etapas críticas

- ✅ **Educacional** - Você aprende o processo de pensamento

***

## Desvantagens

- ❌ **Mais longo** - Múltiplas perguntas + respostas

- ❌ **Mais tokens** - Mais processamento = mais custo

- ❌ **Pode ser overhead** - Para problemas simples

- ❌ **Requer clareza do usuário** - Se usuário não sabe responder sub-perguntas, fica fraco

- ❌ **Risco de circular** - Se sub-perguntas não estão bem ordenadas

***

## Comparação: Com vs Sem Self-Ask

| Aspecto | Sem Self-Ask | Com Self-Ask |
|--------|---------|----------|
| **Clareza** | Pode ser vaga | Muito clara |
| **Estrutura** | Linear | Hierárquica |
| **Raciocínio visível** | Não | Completamente visível |
| **Suposições** | Implícitas | Explícitas |
| **Validação** | Difícil | Fácil |
| **Comprimento** | Menor | Maior |
| **Tokens** | Menos | Mais |
| **Qualidade** | Média | Muito alta |

***

## Boas Práticas

- 🎯 **Comece com pergunta clara** - Quanto mais clara a pergunta original, melhores as sub-perguntas

- 🎯 **Ordene as sub-perguntas logicamente** - Fundamental → Contexto → Análise → Síntese

- 🎯 **Responda cada sub-pergunta completamente** - Não tenha preguiça

- 🎯 **Explicitize suposições** - Tudo que você assume, escreva

- 🎯 **Conecte sub-respostas à resposta final** - Mostre como cada parte contribui

- 🎯 **Combine com Chain of Thought** - Self-Ask + CoT = excelência

- 🎯 **Para decisões críticas: Self-Ask é obrigatório**

- 🎯 **Use quando a pergunta é vaga** - Força clarificação

***

## Casos de Uso Reais

- 💼 **Decisões estratégicas**: Carreira, investimentos, empreendimento
- 🔍 **Troubleshooting técnico**: Diagnóstico, debugging, investigação
- 📊 **Análise complexa**: Mercado, competidores, cenários
- 🚀 **Planejamento**: Roadmaps, estratégia, priorização
- 🤝 **Decisões pessoais**: MBA, mudança de carreira, relocação
- 💡 **Ideação estratégica**: O que precisamos fazer antes?
- 📈 **Avaliação de oportunidades**: É realmente uma boa oportunidade?

***

## Impacto Prático

**Para problemas complexos**: Self-Ask **melhora clareza do raciocínio em +70%** e qualidade em +40-50%**.

**Para decisões críticas**: Self-Ask é essencialmente obrigatório — força explicitação de todas suposições.

**Combinação mais poderosa**: **Self-Ask + Chain of Thought + Self Consistency = máxima confiabilidade**.
