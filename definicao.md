# Engenharia de Prompt: Guia Completo

Atualmente estou fazendo alguns cursos sobre IA, e Engenharia de Prompt.
Isso tudo é minha documentação sobre o que aprendi nos cursos + Pesquisas + Conhecimento pessoal + Documentação de IA que encontrei na internet. 

Irei atualizando os documentos de acordo com o que eu for estudando.

## Definição

**Engenharia de Prompt** é a prática sistemática e científica de criar, estruturar, otimizar e refinar comandos, perguntas e instruções para modelos de linguagem de grande porte (LLMs) com o objetivo de obter respostas mais precisas, relevantes, confiáveis e de alta qualidade.

É essencialmente a **ciência e arte de "conversar" com inteligência artificial de forma estratégica**, orientando seu raciocínio, estruturando seu pensamento e controlando sua saída para gerar resultados excepcionais. Diferente do fine-tuning (que modifica o modelo) ou do treinamento (que custa muito), prompt engineering trabalha com o modelo já existente, extraindo seu máximo potencial através da formulação inteligente de instruções.

**Em resumo**: Prompt engineering é aprender a fazer perguntas e dar instruções de forma que a IA compreenda exatamente o que você quer e entregue exatamente isso.

***

## Por Que Prompt Engineering Importa?

A qualidade de sua resposta é **99% determinada pela qualidade de seu prompt**. Um prompt bem estruturado pode:

- ✅ Aumentar acurácia em **+30-80%** dependendo da técnica
- ✅ Reduzir alucinações em **~75%** (de 21% para 4.5%)
- ✅ Economizar **10-50% de tokens** através de estrutura eficiente
- ✅ Eliminar necessidade de **retraining ou fine-tuning**
- ✅ Reutilizar o **mesmo modelo para múltiplas tarefas**
- ✅ Entregar **resultados em horas vs dias**

***

## Quando Usar Engenharia de Prompt

Engenharia de prompt é útil em praticamente qualquer situação envolvendo LLMs, mas é especialmente recomendada em:

### Casos de Alto Impacto

- **Decisões críticas**: Quando errar tem consequências (legal, financeiro, saúde)
- **Documentação/análise técnica**: Precisão e citação de fontes são essenciais
- **Atendimento ao cliente**: Consistência e qualidade de resposta importa
- **Conteúdo estratégico**: Posts, artigos, comunicados que representam marca

### Casos de Volume

- **Processamento em lote**: Múltiplas tarefas similares onde consistência importa
- **Pipelines automatizados**: Quando resposta vai alimentar outro sistema
- **Análise de dados**: Estruturação de insights de grandes volumes

### Casos de Complexidade

- **Problemas multi-etapa**: Exigem raciocínio estruturado, decomposição
- **Análise estratégica**: Múltiplas perspectivas, múltiplas variáveis
- **Tarefas criativas**: Quando qualidade final deve bater padrão profissional

### Casos de Desenvolvimento

- **Prototipagem rápida**: Testar soluções em horas sem retraining
- **Adaptação a novos contextos**: Mesmo modelo, múltiplas aplicações
- **Refinamento iterativo**: Quando resultados iniciais não são satisfatórios

***

## Framework P-A-C-F-T-R (Completo)

Um framework comprovado para estruturar seus prompts é o modelo **P-A-C-F-T-R**, que inclui componentes estratégicos:

| Componente | Descrição | Obrigatório | Quando Usar |
|-----------|-----------|-----------|-----------|
| **Persona (P)** | Quem a IA deve ser ou qual papel deve assumir (especialista, mentor, revisor) | Não, mas recomendado | Quando você quer expertise simulada ou perspectiva específica |
| **Ação (A)** | O que exatamente a IA deve fazer (analisar, explicar, criar, refatorar) | **SIM** | SEMPRE — é o núcleo |
| **Contexto (C)** | Informações de fundo necessárias para entender a tarefa (situação, background, constraints) | Sim (para tarefas complexas) | Quando problema é complex ou exige conhecimento prévio |
| **Formato (F)** | Como a resposta deve ser apresentada (tabela, lista, markdown, JSON, prosa) | Recomendado | Quando você quer output estruturado para processar depois |
| **Tom (T)** | Qual tom ou estilo a resposta deve ter (formal, casual, técnico, educado) | Não, mas recomendado | Quando audiência é específica ou tom importa para contexto |
| **Restrições (R)** | Limitações, limites, proibições (máximo X palavras, evite Y, use Z) | Conforme necessário | Quando há boundary importante ou limite técnico |

**Nota importante**: 
- Para tarefas **simples** (ex: "Explique Bitcoin"), apenas **A (Ação)** é suficiente
- Para tarefas **moderadas**, combine **A + C + F** (Ação + Contexto + Formato)
- Para tarefas **complexas**, use **A + C + F + P + T + R** (todos os componentes)

***

## Exemplo Prático Completo (Framework P-A-C-F-T-R)

Aqui está um exemplo de prompt bem estruturado aplicando todos os componentes:

```markdown
# PROMPT ESTRUTURADO: Code Review de Performance

## PERSONA
Você é um senior software engineer com 12 anos de experiência em otimização de sistemas.
Expertise: Node.js, arquitetura de sistemas, performance tuning, segurança.
Seu estilo: técnico mas acessível, como se estivesse mentorando um desenvolvedor bom mas junior.

## AÇÃO
Analise o código Node.js abaixo identificando:
1. Problemas de PERFORMANCE (gargalos, ineficiências)
2. Problemas de SEGURANÇA (vulnerabilidades, exposições)
3. Problemas de DESIGN (padrões ruins, anti-patterns)

Para cada problema, forneça:
- Descrição clara do problema
- Por que é um problema
- Solução específica com código
- Impacto da solução (performance/segurança gain)

## CONTEXTO
- Sistema: API REST para plataforma SaaS de e-learning
- Volume: 1000-5000 requisições/segundo em pico
- Stack: Node.js 21, Express, PostgreSQL, Redis
- Usuários: 50k-100k usuarios ativos simultâneos
- SLA: 99.9% uptime, latência <200ms p95
- Dependências: Não mudar DB, manter compatibility com Node 21+

## FORMATO
Estruture resposta como:

### Problema 1: [Título]
**Severidade**: [CRÍTICA | ALTA | MÉDIA | BAIXA]
**Descrição**: [1-2 linhas]
**Código Problemático**:
\`\`\`javascript
[código atual]
\`\`\`
**Solução**:
\`\`\`javascript
[código refatorado]
\`\`\`
**Impacto**: [Melhoria de performance/segurança quantificada]

[repita para cada problema]

**Resumo**: [1-2 parágrafos sintetizando todo análise]

## TOM
- Técnico (use termos específicos, não simplismo)
- Educacional (explique o "por quê" não só "o quê")
- Respeitoso (assumir código foi escrito com intenção, não criticar estilo pessoal)

## RESTRIÇÕES
- Máximo 1500 palavras (seja conciso)
- Não sugira mudanças em DB schema (fora de escopo)
- Não use bibliotecas proprietárias
- Mantenha compatibilidade com Node.js 21+
- Foque em TOP 3-5 problemas (não liste tudo)

***

[AQUI VOCÊ COLA SEU CÓDIGO A SER ANALISADO]
```

***

## Vantagens de Prompt Engineering

### Eficiência
- ✅ **Resultados mais precisos**: Instruções claras eliminam ambiguidades, produzem respostas alinhadas ao objetivo
- ✅ **Maior controle**: Você dita o comportamento do sistema com precisão
- ✅ **Rápida prototipagem**: Teste soluções em horas sem fine-tuning/retraining
- ✅ **Economia de tokens**: Estrutura eficiente reduz processamento desnecessário

### Flexibilidade e Escalabilidade
- ✅ **Reutilização**: Mesmo modelo para múltiplas tarefas diferentes
- ✅ **Adaptabilidade**: Ajuste rapidamente para novo contexto/usuário/aplicação
- ✅ **Sem retraining**: Conhecimento estático + recuperação dinâmica (RAG)

### Qualidade e Confiabilidade
- ✅ **Menos alucinações**: Técnicas como RAG reduzem de 21% para 4.5%
- ✅ **Rastreabilidade**: Prompts bem estruturados permitem auditar decisões
- ✅ **Experiência melhorada**: Respostas mais relevantes e úteis para usuários

### Economia
- ✅ **Reduz custo total**: Versus fine-tuning, retraining, custom models
- ✅ **Operacional**: Menos erros = menos correção = menos custo

***

## Desvantagens e Limitações

### Técnicas
- ❌ **Requer experimentação constante**: Não existe "fórmula mágica" — é processo iterativo
- ❌ **Sensibilidade a variações**: Pequenas mudanças no prompt podem impactar resultado
- ❌ **Erros de interpretação**: Mesmo com boa estrutura, modelo pode interpretar diferente
- ❌ **Ceiling de qualidade**: Há limite para o que prompt engineering consegue — alguns problemas precisam fine-tuning

### Recursos
- ❌ **Custo com tokens**: Prompts bem estruturados consomem mais tokens (trade-off: qualidade vs custo)
- ❌ **Latência aumentada**: Técnicas avançadas (RAG, iteração) adicionam latência
- ❌ **Custo operacional**: Manter versionamento de prompts, testing, monitoramento

### Contexto
- ❌ **Limitado por contexto do modelo**: LLMs têm máximo de tokens — não conseguem "lembrar" tudo em conversas longas
- ❌ **Knowledge cutoff**: Treino terminou em data X — informação pós essa data = desconhecida
- ❌ **Sem acesso a dados privados**: Sem RAG, não consegue acessar documentos internos

***

## 16 Técnicas de Engenharia de Prompt

### 1. Zero-Shot Prompting
Sem exemplos, apenas instruções claras. Rápido, para tarefas simples.
**Quando usar**: Prototipagem, economia de tokens, tarefas triviais
**Impacto**: +0-20% vs baseline
📄 **[Arquivo Completo disponível](/Tecnicas/1-zero-shot.md)**

***

### 2. Few-Shot Prompting
Forneça 2-10 exemplos de entrada/saída esperada. Máxima qualidade.
**Quando usar**: Quando precisa de formato específico, alta qualidade importa
**Impacto**: +30-50% vs baseline
📄 **[Arquivo Completo disponível](/Tecnicas/2-few-shot.md)**

***

### 3. Follow-Up Prompting
Conversação contínua onde cada prompt constrói sobre o anterior. Refinamento iterativo.
**Quando usar**: Análise profunda, quando você aprende durante conversação
**Impacto**: +40-70% qualidade progressiva
📄 **[Arquivo Completo disponível](/Tecnicas/3-follow-up.md)**

***

### 4. Meta-Prompt
Crie prompts que geram melhores prompts. Otimização recursiva.
**Quando usar**: Automação em larga escala, quando precisa versionar prompts
**Impacto**: +50-80% vs baseline
📄 **[Arquivo Completo disponível](/Tecnicas/4-meta-prompt.md)**

***

### 5. Refinamento de Pergunta
Aprimore e estruture pergunta inicial para torná-la mais clara, específica e orientada aos resultados desejados.
**Quando usar**: Quando pergunta inicial é vaga ou ambígua
**Impacto**: +40-60% qualidade
📄 **[Arquivo Completo disponível](/Tecnicas/5-refinamento-de-pergunta.md)**

***

### 6. Verificação Cognitiva
Instrua modelo a revisar, validar e criticar sua própria resposta.
**Quando usar**: Decisões críticas, quando errar é caro
**Impacto**: +20-40% confiabilidade, reduz erros óbvios
📄 **[Arquivo Completo disponível](/Tecnicas/6-verificacao-cognitiva.md)**

***

### 7. Persona do Usuário
Define o perfil de quem vai consumir a resposta (cargo, conhecimento, contexto).
**Quando usar**: Comunicação para públicos específicos, adaptação de tom
**Impacto**: +40-60% relevância e engajamento
📄 **[Arquivo Completo disponível](/Tecnicas/7-persona-do-usuario.md)**

***

### 8. Role Prompting
Instrui a IA a assumir um papel específico, profissão ou especialidade.
**Quando usar**: Quando você quer expertise simulada, perspectiva especializada
**Impacto**: +30-50% qualidade para tarefas especializadas
⚠️ **Cuidado**: Prejudica precisão em tarefas factuais em -15-30%
📄 **[Arquivo Completo disponível](/Tecnicas/8-role-prompting.md)**

***

### 9. Ancoragem de Memória
Reafirma fatos críticos, instruções ou contexto em cada turno de conversação.
**Quando usar**: Conversas multi-turnos longas (5+ turnos), séries de conteúdo
**Impacto**: Reduz context drift em ~70%
📄 **[Arquivo Completo disponível](/Tecnicas/9-ancoragem-de-memoria.md)**

***

### 10. Chain of Thought (CoT)
Peça ao modelo para "pensar em etapas" antes de responder. Raciocínio explícito.
**Quando usar**: Problemas complexos, matemática, lógica, multi-step
**Impacto**: +30% acurácia em problemas matemáticos
💡 **Insight**: Combine com Self Consistency para +50% acurácia
📄 **[Arquivo Completo disponível](/Tecnicas/10-chain-of-thought.md)**

***

### 11. Prompt de Dois Passos
Divide tarefa em duas fases: Planejamento → Execução.
**Quando usar**: Conteúdo estruturado (artigos, planos, apresentações)
**Impacto**: +60-80% qualidade final
📄 **[Arquivo Completo disponível](/Tecnicas/11-prompt-de-dois-passos.md)**

***

### 12. Prompt Layering
Estrutura prompt complexo em múltiplas camadas independentes: Base → Restrições → Instruções → Formato → Validação.
**Quando usar**: Tarefas muito complexas, work em equipe, reutilização
**Impacto**: +70% clareza, +80% reutilização
📄 **[Arquivo Completo disponível](/Tecnicas/12-prompt-layering.md)**

***

### 13. Self Consistency
Gera múltiplas respostas independentes para o mesmo problema, depois seleciona a mais consistente.
**Quando usar**: Decisões críticas, problemas com resposta única verificável
**Impacto**: +20-30% acurácia para problemas com resposta objetiva
⚠️ **Custo**: 3-5x mais tokens
📄 **[Arquivo Completo disponível](/Tecnicas/13-self-consistency.md)**

***

### 14. Iterative Prompting
Refina resposta em múltiplos ciclos: Pergunta → Resposta → Feedback → Pergunta Melhorada → Resposta Refinada.
**Quando usar**: Quando você não sabe exatamente o que quer, prototipagem
**Impacto**: +60-80% qualidade final através de refinamento progressivo
📄 **[Arquivo Completo disponível](/Tecnicas/14-iterative-prompting.md)**

***

### 15. Self-Ask Prompting
A IA faz perguntas intermediárias para si mesma antes de responder (Socrático).
**Quando usar**: Problemas complexos, análise multi-variável, diagnóstico
**Impacto**: +70% clareza, raciocínio totalmente transparente
📄 **[Arquivo Completo disponível](/Tecnicas/15-self-ask-prompting.md)**

***

### 16. RAG (Retrieval-Augmented Generation)
Recupera documentos relevantes de base de dados e injeta como contexto antes da geração.
**Quando usar**: Dados dinâmicos, documentos proprietary, precisão crítica
**Impacto**: Reduz alucinações em ~75% (21% → 4.5%)
📄 **[Arquivo Completo disponível](/Tecnicas/16-rag.md)**

***

## Comparações-Chave para Decisão

### Zero-Shot vs Few-Shot vs One-Shot

| Critério | Zero-Shot | One-Shot | Few-Shot |
|----------|-----------|----------|----------|
| **Exemplos necessários** | Nenhum | 1 exemplo | 2-10 exemplos |
| **Qualidade de resposta** | Boa para simples | Melhor | Excelente |
| **Tokens consumidos** | Menor | Moderado | Maior |
| **Tempo de setup** | Imediato | Rápido | Moderado |
| **Custo** | Mais barato | Moderado | Mais caro |
| **Melhor para** | Prototipagem rápida | Formato básico | Máxima precisão |
| **Quando escolher** | Simples, rápido | Formato importante | Qualidade crítica |

***

### Follow-Up vs Iterative vs Self-Ask

| Aspecto | Follow-Up | Iterative | Self-Ask |
|--------|-----------|-----------|----------|
| **Número de turnos** | 3-10+ | 3-5 | 1-2 |
| **Controle do usuário** | Alto | Muito alto | Baixo |
| **Estrutura esperada** | Conversação natural | Feedback explícito | Interno (IA decide) |
| **Profundidade** | Muito profunda | Progressiva | Estruturada |
| **Melhor para** | Exploração | Refinamento | Decomposição lógica |
| **Custo (tokens)** | Alto | Alto | Moderado |

***

### Quando Usar Role Prompting vs Persona do Usuário

| Dimensão | Role Prompting | Persona do Usuário |
|----------|--------|---------|
| **O que define** | Quem é a IA agora | Quem vai receber a resposta |
| **Objetivo** | Expertise simulada | Linguagem apropriada |
| **Impacto em criatividade** | +40-50% melhoria | Sem impacto negativo |
| **Impacto em fatos** | -15-30% prejudica | Sem impacto negativo |
| **Quando usar** | Análise, criatividade | SEMPRE (comunicação clara) |
| **Exemplo** | "Você é advogado" | "Público é contador" |

**Regra de ouro**: Role ativa expertise (cuidado com fatos). Persona personaliza comunicação (sempre seguro).

***

### Chain of Thought + Self Consistency = Máxima Confiabilidade

| Técnica | Acurácia | Quando | Custo |
|---------|----------|--------|-------|
| **Sem CoT** | ~70% (base) | Rápido | Baixo |
| **CoT** | +30% (+30 = 100%) | Sempre para complexo | Moderado |
| **Self Consistency** | +20-30% em top of CoT | Crítico | Alto |
| **CoT + Self Consistency** | +50% (120% total) | Máxima confiabilidade | Muito alto |

**Combinação mais poderosa**: Chain of Thought (raciocínio) + Self Consistency (validação) + RAG (fatos)

***

## Dicas Práticas Essenciais

### Estrutura e Clareza
1. ✅ **Comece simples**: Inicie com prompts básicos, adicione complexidade gradualmente
2. ✅ **Use separadores claros**: `###` ou tags XML para separar seções
3. ✅ **Seja específico**: Quanto mais detalhe, melhor o resultado
4. ✅ **Use Markdown**: Títulos, listas, formatação para legibilidade
5. ✅ **Estruture com framework**: P-A-C-F-T-R ou similar

### Conteúdo
6. ✅ **Foque no fazer, não no evitar**: Diga o que quer, não só o que não quer
7. ✅ **Use exemplos**: Few-shot learning melhora significativamente
8. ✅ **Seja explícito sobre restrições**: Limite de palavras, formato, tom
9. ✅ **Contexto é ouro**: Mais contexto = resposta melhor
10. ✅ **Cite fontes esperadas**: "De acordo com documento X"

### Otimização
11. ✅ **Use inglês quando possível**: Reduz tokens, modelo treinado principalmente nele
12. ✅ **Teste iterativamente**: Compare com/sem técnica, meça impacto
13. ✅ **Versione seus prompts**: Guarde o que funciona
14. ✅ **Documente decisões**: Por que usar CoT? RAG? Que problema resolve?

### Avançado
15. ✅ **Combine técnicas**: Iterative + Few-Shot, RAG + Chain of Thought, etc
16. ✅ **Monitore em produção**: Alucinações, qualidade, feedback de usuários
17. ✅ **Refine baseado em dados**: Qual técnica funciona melhor para SUA tarefa?

***

## Armadilhas Comuns e Como Evitá-las

### ❌ Esperando acertar de primeira
**Problema**: Gasta tempo perfeccionando prompt inicial
**Solução**: Comece com sketch básico, refine iterativamente

### ❌ Role Prompting em tarefas factuais
**Problema**: "Você é médico, o que causa febre?" → IA alucina com confiança
**Solução**: Use Role para criatividade, não para fatos

### ❌ Sem exemplos em Few-Shot
**Problema**: Pede Few-Shot mas não fornece exemplos
**Solução**: SEMPRE forneça 2-10 exemplos bem estruturados

### ❌ Instrução única gigante
**Problema**: Um prompt de 5 parágrafos sem estrutura
**Solução**: Use Layering, separe em seções claras

### ❌ Self-Correction na resposta
**Problema**: "Depois revise sua resposta" → piora em 37%
**Solução**: Use Chain of Thought (melhor), não self-correction

### ❌ Não citar RAG
**Problema**: Usa RAG mas instrução não pede citação
**Solução**: "Cite fonte para cada informação factual"

***

## Como Escolher Técnica Certa

### Para RAPIDEZ
Use **Zero-Shot** (sem exemplos, instruções claras)

### Para QUALIDADE
Use **Few-Shot** (exemplos) + **Chain of Thought** (raciocínio)

### Para CONFIABILIDADE
Use **Chain of Thought** + **Self Consistency** + **RAG**

### Para CONTROLE
Use **Prompt Layering** (estrutura modular)

### Para REFINAMENTO
Use **Iterative Prompting** + **Follow-Up**

### Para ANÁLISE PROFUNDA
Use **Self-Ask Prompting** (perguntas Socrática)

### Para DADOS DINÂMICOS
Use **RAG** (recupera informações em tempo real)

### Para MÚLTIPLAS TAREFAS
Use **Meta-Prompt** (cria melhores prompts automaticamente)

***

## Fluxograma de Decisão

```
┌─────────────────────────────────────┐
│ Qual é sua meta principal?          │
└──────────────┬──────────────────────┘
               │
        ┌──────┴─────┬────────┬────────┬────────┐
        │            │        │        │        │
      RAPIDEZ    QUALIDADE CONTROLE CONFIANÇA ANÁLISE
        │            │        │        │        │
        ▼            ▼        ▼        ▼        ▼
     ZERO-SHOT   FEW-SHOT LAYERING   CoT+CC  SELF-ASK
                    + CoT            + RAG
```

***

## Métricas de Sucesso

Quando sua engenharia de prompt está funcionando:

✅ **Qualidade**: Respostas resolvem problema conforme esperado
✅ **Consistência**: Múltiplas rodadas produzem resultados similares (±5%)
✅ **Eficiência**: Tokens consumidos são razoáveis para tarefa
✅ **Latência**: Tempo de resposta é aceitável (<5s tipicamente)
✅ **Citação**: Quando relevante, fontes são claras
✅ **Alucinações**: Mínimas (<5% após RAG/CoT)
✅ **Reutilização**: Prompt funciona para variações do problema

***

## Recursos

- 📚 **16 arquivos markdown completos** com definições, templates, exemplos
- 🎯 **Mais de 50 templates reutilizáveis** para diferentes tipos de tarefas
- 💡 **100+ exemplos práticos** de prompts em ação
- 📊 **Dados de impacto real** (redução de alucinações, melhoria de acurácia, etc)
- 🔗 **Combinações poderosas documentadas** (CoT + SC, RAG + CoT, etc)
