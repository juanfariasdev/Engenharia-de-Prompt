# RAG (Retrieval-Augmented Generation)

## Definição

**RAG (Retrieval-Augmented Generation)** é uma arquitetura de IA na qual você **aumenta as capacidades de um modelo de linguagem ao integrar uma camada de recuperação de informações externas, recuperando documentos relevantes de fontes de dados e injetando-os como contexto no prompt antes da geração**.

Em vez de contar apenas com o conhecimento estático aprendido durante o treinamento, RAG **recupera informações em tempo real de bases de dados, APIs, documentos ou bancos de conhecimento**, adicionando esses dados ao prompt antes de pedir que o LLM gere uma resposta.

O objetivo é **grounding (ancoragem em fatos)** — fazer com que o modelo gere respostas baseadas em informações reais, verificáveis e atualizadas, reduzindo alucinações e aumentando confiabilidade.

**Em resumo**: RAG = Recuperar documentos relevantes + Injetar como contexto + IA gera resposta baseada em fatos reais (não apenas no que foi treinado).

***

## O Problema: Por Que RAG Funciona Melhor?

LLMs tradicionais têm limitações críticas:

- ❌ **Conhecimento estático**: Treinamento termina em data X, informação após isso = desconhecida
- ❌ **Alucinações**: Inventa "fatos" quando não sabe com confiança
- ❌ **Sem acesso a informações privadas**: Dados da sua empresa = inacessíveis
- ❌ **Sem atualização dinâmica**: Retraining caro e lento
- ❌ **Sem fonte citável**: Não consegue dizer "vi isso em documento X"

**Com RAG**:
- ✅ **Acesso a informações em tempo real**: Recupera do seu banco de dados/web
- ✅ **Grounding em fatos verificáveis**: Responde baseado em documentos reais
- ✅ **Reduz alucinações em ~75%**: Pesquisa mostrou redução de 21% para 4.5%
- ✅ **Cita fontes**: "Baseado no documento X, página Y"
- ✅ **Dinâmico**: Atualiza conhecimento sem retraining

**Analogia prática**: É como a diferença entre um historiador que só lembra de cabeça vs. um historiador que pode consultar biblioteca antes de responder.

***

## Como Funciona

O processo é **arquitetura de múltiplas etapas**:

### Fluxo Típico de RAG

1. **Indexação** (Offline): Documentos são processados e armazenados em banco de dados vetorial
2. **Embedding de Query**: Sua pergunta é convertida em vetor numérico
3. **Recuperação**: Documentos mais similares são recuperados da base (top-k relevantes)
4. **Contexto Aumentado**: Documentos recuperados são injetados no prompt
5. **Geração**: LLM lê prompt + documentos + contexto e gera resposta
6. **Output Final**: Resposta com potencial para citar fonte

***

## Tipos de RAG

### 1. **Naive RAG (RAG Básico)**
Recuperação única e direta: recupera documentos → injeta → gera.

**Processo**:
```
Query → Embedder → Busca vetorial → Top-k docs → Injeta em prompt → LLM gera
```

✅ Simples de implementar  
❌ Uma única recuperação pode não ser suficiente  
❌ Sem iteração

***

### 2. **Advanced RAG (RAG Avançado)**
Múltiplas rodadas de recuperação, re-ranking, ajuste iterativo.

**Técnicas**:
- **Iterative Retrieval**: Recupera múltiplas vezes (primeira rodada informa segunda)
- **Active Retrieval**: Decide dinamicamente quando recuperar
- **Re-ranking**: Ordena documentos por relevância após recuperação
- **Query Refinement**: Refina query baseado em primeiros resultados

✅ Muito mais preciso  
❌ Mais complexo e lento

***

## Elementos-Chave de um Bom RAG Prompt

### 1. **Instrução Clara de Recuperação**
- ✅ "Baseado APENAS nos documentos abaixo, responda..."
- ❌ "Responda" (sem mencionar documentos)

### 2. **Contexto dos Documentos Bem-Estruturado**
- ✅ "DOCUMENTO 1: [conteúdo]\nFONTE: documento.pdf, pág. 5"
- ❌ [Documentos soltos sem identificação]

### 3. **Instrução para Citar Fonte**
- ✅ "Cite a fonte de cada informação factual (documento e página)"
- ❌ (Sem menção a fontes)

### 4. **Instrução de Confiança**
- ✅ "Se a resposta não está nos documentos, diga 'Informação não disponível nos documentos'"
- ❌ (Permite que gere fora dos documentos)

### 5. **Limite de Contexto**
- ✅ "Considere apenas documentos relevantes para responder"
- ❌ (Sem limite)

***

## Templates Base

### Template Simples (RAG Básico)
```markdown
Você é um assistente que responde APENAS baseado em documentos fornecidos.

DOCUMENTOS RECUPERADOS:
[DOCUMENTO 1]
[DOCUMENTO 2]
[DOCUMENTO 3]

PERGUNTA DO USUÁRIO:
[PERGUNTA]

Instruções:
1. Responda APENAS com informações dos documentos acima
2. Cite a fonte de cada informação (documento, página)
3. Se não souber, diga "Essa informação não está disponível nos documentos"
4. Não invente ou infira além do que está escrito
```

### Template Estruturado (RAG Avançado) — Recomendado
```markdown
## SISTEMA: ASSISTENTE DE CONHECIMENTO BASEADO EM DOCUMENTOS

Você é um assistente especializado em responder perguntas EXCLUSIVAMENTE
baseado em uma base de conhecimento de documentos proprietary.

***

## DOCUMENTOS RECUPERADOS E CLASSIFICADOS

### Relevância Alta (Diretamente relacionado à pergunta)
**DOCUMENTO 1**: [conteúdo relevante]
- FONTE: documento_nome.pdf, páginas 10-12
- RELEVÂNCIA: 95% (exatamente sobre o tópico)

**DOCUMENTO 2**: [conteúdo relevante]
- FONTE: documento_nome.pdf, página 5
- RELEVÂNCIA: 85% (relacionado ao tópico)

### Relevância Média (Contexto útil)
**DOCUMENTO 3**: [conteúdo contextual]
- FONTE: documento_nome.pdf, página 2
- RELEVÂNCIA: 60% (contexto de fundo)

***

## PERGUNTA DO USUÁRIO
[PERGUNTA ESPECÍFICA]

***

## INSTRUÇÕES DE RESPOSTA

1. **GROUNDING**: Responda APENAS com informações explícitas nos documentos
2. **CITAÇÃO**: [Informação]¹ (sempre cite: documento, página)
3. **CONFIANÇA**: Se a resposta não está nos docs, diga "Não consta nos documentos"
4. **NÃO INFIRA**: Não adicione conhecimento externo
5. **ESTRUTURA**: Organize resposta por tópicos com fonte clara

***

## RESPOSTA FINAL

[RESPOSTA ESTRUTURADA COM CITAÇÕES]

***

**FONTES CONSULTADAS:**
- documento_nome.pdf, páginas X-Y
- outro_documento.pdf, página Z
```

### Template para Análise com RAG
```markdown
## QUERY
[Pergunta do usuário]

## RETRIEVED DOCUMENTS (com scores de similaridade)
1. [Doc 1] - Score: 0.95
2. [Doc 2] - Score: 0.87
3. [Doc 3] - Score: 0.72

## INSTRUCTIONS
- Synthesize information from top 2-3 documents
- Mark any conflicting information
- Cite source for each claim
- If information is insufficient, state clearly
- Maintain original meaning from documents

## SYNTHESIZED ANSWER
[Answer grounded in retrieved docs]
```

***

## Exemplos Práticos Completos

### Exemplo 1: Suporte Técnico com RAG

#### CENÁRIO
Base de conhecimento: 500 artigos sobre produtos XYZ
Pergunta do usuário: "Como resetar minha senha de admin?"

#### SEM RAG
```
Usuário: "Como resetar minha senha de admin?"
Bot: "Você pode clicar em 'Esqueceu Senha' na página de login..."
❌ Problema: Resposta genérica, pode estar desatualizada, sem citar fonte
```

#### COM RAG (NAIVE)
```
Sistema de Indexação:
1. Converte 500 artigos em embeddings
2. Usuário faz pergunta
3. Sistema busca artigos mais similares (top-5)
4. Injeta esses artigos no prompt

Pergunta: "Como resetar minha senha de admin?"

Documentos Recuperados:
- ARTIGO 234: "Password Reset Procedures" (Sim, match 98%)
- ARTIGO 456: "Admin Panel Features" (Sim, match 85%)
- ARTIGO 789: "Security Best Practices" (Relevante, match 72%)

Prompt aumentado:
"Baseado nos documentos abaixo, responda como resetar senha admin:
[ARTIGO 234 COMPLETO]
[ARTIGO 456 COMPLETO]
[ARTIGO 789 RESUMO]"

Bot responde:
"De acordo com ARTIGO 234 (página 3):
1. Acesse painel admin
2. Clique em 'Security Settings'
3. Selecione 'Reset Password'
[...]
Fonte: knowledge_base/admin_procedures.pdf, página 3"

✅ Resultado: Resposta específica, atualizada, com fonte citada
```

#### COM RAG AVANÇADO (COM RE-RANKING)
```
Passo 1: Recupera top-10 documentos (recuperação inicial)
Passo 2: Re-rank por relevância (realmente relevante para "admin reset"?)
Passo 3: Filtra por versão (usa versão mais recente do artigo)
Passo 4: Se confiança < 80%, faz segunda busca com query refinada
Passo 5: Injeta documentos mais confiantes no prompt

Resultado: Resposta ainda mais precisa
```

***

### Exemplo 2: Sistema de QA para Documentos Legais

#### CENÁRIO
Empresa tem 1000+ documentos legais
Pergunta: "Quais são minhas obrigações contratuais com fornecedor X?"

#### FLUXO RAG
```
PASSO 1: INDEXAÇÃO (feito antes)
- 1000 documentos legais processados
- Cada contrato é quebrado em seções (chunking)
- Convertidas em embeddings vetoriais
- Armazenadas em banco de dados vetorial

PASSO 2: QUERY DO USUÁRIO
Pergunta: "Quais são minhas obrigações contratuais com fornecedor X?"

PASSO 3: RECUPERAÇÃO
Sistema busca documentos similares:
- TOP 1: contract_supplier_X_2024.pdf (score: 0.98)
- TOP 2: supplier_agreements_master.pdf (score: 0.92)
- TOP 3: general_terms_conditions.pdf (score: 0.81)

PASSO 4: CONTEXTO AUMENTADO
Prompt enviado para LLM:
"Você é especialista em contratos. Baseado EXCLUSIVAMENTE nos documentos
abaixo, identifique as obrigações do contratante com fornecedor X.

DOCUMENTO 1 (Contrato Specific):
[Seções relevantes do contrato específico]
FONTE: contract_supplier_X_2024.pdf

DOCUMENTO 2 (Termos Gerais):
[Seções de termos gerais aplicáveis]
FONTE: supplier_agreements_master.pdf

Pergunta: Quais são as obrigações contratuais?

Instruções:
- Cite cada obrigação com a cláusula do contrato
- Se há conflito entre documentos, mencione
- Marque obrigações críticas/penalidades
- Se não estiver nos docs, diga claramente"

PASSO 5: RESPOSTA GROUNDED
LLM responde:
"De acordo com o Contrato com Fornecedor X (2024), suas obrigações incluem:

1. PAGAMENTO (Cláusula 4.2, p. 5):
   - Pagar dentro de 30 dias de recebimento
   - Penalidade de 2% ao mês por atraso
   Fonte: contract_supplier_X_2024.pdf

2. CONFIDENCIALIDADE (Cláusula 7.1):
   - Não divulgar informações proprietárias
   - Exceção: divulgação legal obrigatória
   Fonte: supplier_agreements_master.pdf

3. COBERTURA DE SEGUROS (Cláusula 3.3):
   - Manter seguro de responsabilidade civil mínimo R$ 1M
   Fonte: contract_supplier_X_2024.pdf"

✅ Resultado: Respostas precisas, verificáveis, com linha direta para o contrato
```

***

### Exemplo 3: Customer Support Chatbot

#### ESTRUTURA RAG IMPLEMENTADA
```
CONHECIMENTO BASE:
- FAQ.md (200 perguntas comuns)
- TROUBLESHOOTING.md (50 problemas + soluções)
- FEATURE_DOCS.md (documentação de features)
- PRICING.md (planos e preços)
- CHANGELOG.md (atualizações recentes)

QUANDO USUÁRIO PERGUNTA:
1. Query é embedda
2. Busca em todos os 5 documentos por similaridade
3. Retorna top-3 resultados mais relevantes
4. Injeta no prompt com instruções claras
5. LLM gera resposta grounded

EXEMPLO:
Usuário: "Como faço para integrar via API?"

Documentos recuperados:
- FEATURE_DOCS.md (api_integration section) - 0.96 score
- CHANGELOG.md (recent API updates) - 0.84 score
- FAQ.md (integration questions) - 0.72 score

Response gerada:
"De acordo com nossa documentação de API (Feature_Docs.md):

Passo 1: Gere uma API Key em [link]
Passo 2: Autentique com Bearer token
Passo 3: Use endpoint https://api.service.com/v1/...

Última atualização: [data da última mudança no CHANGELOG]

Para mais detalhes: [link específico]"

✅ Sempre preciso, sempre atualizado, sempre citável
```

***

## Variações Úteis de RAG

### 1. **RAG + Chain of Thought**
Use RAG para recuperar + CoT para raciocinar:

```markdown
1. Recupera documentos relevantes
2. Instrui LLM: "Pense passo-a-passo usando esses documentos"
3. LLM explica raciocínio enquanto gera resposta
```

✅ Raciocínio transparente + informação verificável

***

### 2. **Iterative RAG**
Recupera → Gera resposta intermediária → Recupera novamente:

```markdown
ITERAÇÃO 1:
Query: "Quais são os requisitos?"
Recupera documentos sobre requisitos
Gera resposta parcial

ITERAÇÃO 2:
Pergunta a si: "Preciso de mais contexto sobre X?"
Faz nova busca focada em X
Refina resposta
```

✅ Muito mais preciso para perguntas complexas

***

### 3. **Active RAG**
Decide dinamicamente QUANDO recuperar:

```markdown
Se confiança em resposta < 70%, dispara recuperação
Se query menciona "recente" ou "latest", sempre recupera (dados atualizados)
Se usuário pergunta sobre dados proprietários, sempre usa RAG
```

✅ Eficiente (recupera só quando necessário)

***

## Quando Usar RAG

- ✅ **Perguntas factuais sobre informações em evolução** - News, preços, políticas

- ✅ **Documentos proprietary/privados** - Dados internos da empresa

- ✅ **Quando precisão e citação são críticas** - Legal, healthcare, regulatório

- ✅ **Knowledge-intensive tasks** - Exige múltiplos documentos/fontes

- ✅ **Quando custo de alucinação é alto** - Melhor reduzir de 21% para 4.5%

- ✅ **Dados em tempo real** - Sem possibilidade de retraining frequente

- ✅ **Rastreabilidade obrigatória** - "De onde você sacou isso?"

- ❌ **NÃO use para** - Tarefas criativas puras, chat casual, onde fontes não importam

***

## Vantagens de RAG

- ✅ **Reduz alucinações em ~75%** - De 21% para 4.5% em testes

- ✅ **Acesso a informações privadas** - Documentos internos da empresa

- ✅ **Informações em tempo real** - Sem retraining, via recuperação dinâmica

- ✅ **Rastreabilidade** - "Disse X porque estava em documento Y, página Z"

- ✅ **Sem retraining** - Apenas atualiza base de conhecimento

- ✅ **Escalável** - Adiciona documentos sem retraining do modelo

- ✅ **Transparência** - Fácil auditar decisões (veja os documentos citados)

- ✅ **Adaptável** - Conhecimento reflete estado atual, não estado antigo

***

## Desvantagens de RAG

- ❌ **Complexidade adicional** - Pipeline de múltiplos componentes

- ❌ **Latência aumentada** - Recuperação adiciona 30-50% tempo

- ❌ **Dependência da qualidade de recuperação** - Bad retrieval = bad generation

- ❌ **Custo de infraestrutura** - Bancos de dados vetoriais, APIs

- ❌ **Chunking é crítico** - Quebra errada de documentos prejudica tudo

- ❌ **Prompt engineering essencial** - Instruções pobres = má integração de contexto

- ❌ **Pode soffocar respostas criativas** - Se instruções são "APENAS esses docs"

***

## Comparação: Com vs Sem RAG

| Aspecto | Sem RAG | Com RAG |
|--------|---------|---------|
| **Alucinações** | ~21% em dados tabulares | 4.5% |
| **Atualização** | Retraining necessário | Atualiza base de conhecimento |
| **Dados privados** | Inacessíveis | Acessíveis |
| **Latência** | Rápido (1 LLM call) | ~30-50% mais lento |
| **Rastreabilidade** | Difícil auditar | Fácil (cita fontes) |
| **Conhecimento** | Estático (data de corte) | Dinâmico (tempo real) |
| **Custo** | Baixo | Adiciona infra |
| **Escalabilidade** | Limitada (retraining caro) | Alta (adiciona docs) |

***

## Boas Práticas para RAG

- 🎯 **Chunking é crítico** - Quebra documentos em seções lógicas (não genérica)

- 🎯 **Indexação vetorial de qualidade** - Use embeddings bons (OpenAI, Sentence-BERT)

- 🎯 **Re-ranking após retrieval** - Ordene por relevância real, não só similaridade vetorial

- 🎯 **Instruções claras no prompt** - "APENAS nesses documentos", "cite fonte"

- 🎯 **Teste qualidade de retrieval** - Valide que recupera documentos realmente relevantes

- 🎯 **Combine com prompt engineering** - RAG + boas instruções = excelência

- 🎯 **Para dados sensíveis, use privacidade** - Dados permanecem locais (não vai para LLM cloud)

- 🎯 **Monitore alucinações** - Mesmo com RAG, ainda pode haver erros

- 🎯 **Iterative quando necessário** - Para perguntas complexas, recupere múltiplas vezes

***

## Casos de Uso Reais

- 📚 **Suporte ao cliente**: Base de conhecimento + FAQ + troubleshooting
- ⚖️ **Legal/Compliance**: Análise de contratos, regulações, políticas
- 🏥 **Healthcare**: IBM Watson usa RAG em diagnóstico (96% accuracy vs expert)
- 💼 **Enterprise search**: Busca interna de documentos + Q&A
- 📰 **Jornalismo**: Pesquisa de fatos, verificação de informações
- 🔬 **Pesquisa acadêmica**: Análise de papers e literatura
- 💱 **Finanças**: Análise de documentos regulatórios, políticas
- 📱 **Chatbots conversacionais**: Com acesso a documentação dinâmica

***

## Impacto Prático

**Redução de alucinações**: RAG reduz de ~21% para ~4.5% em tarefas tabulares.

**Acurácia em domínios**: IBM Watson em cancer diagnosis: 96% match com especialista.

**Screening de pacientes**: RECTIFIER system 93.6% vs. 85.9% humanos.

**Latência**: Adiciona 30-50% tempo de resposta (trade-off necessário).
