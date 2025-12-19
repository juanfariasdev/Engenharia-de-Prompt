# Prompt Layering (Empilhamento de Prompts)

## Definição

**Prompt Layering** (Empilhamento de Prompts / Stratificação de Prompts) é uma técnica de engenharia de prompt na qual você **constrói um prompt complexo em múltiplas "camadas" ou componentes independentes e sequenciais que se acumulam e se reforçam**.

Em vez de um único prompt gigante e confuso, você estrutura **como camadas sobrepostas**: cada camada adiciona contexto, restrição, instrução ou formato de forma modular e reutilizável.

O objetivo é **manter o prompt organizado, claro, modular e escalável**, permitindo **construir respostas complexas com controle total, clareza estrutural e profundidade garantida**, etapa por etapa.

**Em resumo**: Não peça tudo de uma vez em um prompt caótico. Estruture em camadas: Base → Restrições → Instruções → Formato → Validação.

***

## O Problema: Por Que Layering Funciona Melhor?

Quando você tenta colocar tudo em um único prompt:

- ❌ Fica gigante e confuso
- ❌ Difícil de ler e entender
- ❌ Impossível ajustar uma parte sem quebrar outras
- ❌ Difícil reutilizar componentes
- ❌ A IA se perde entre tantas instruções conflitantes

**Com Prompt Layering**:
- ✅ Cada camada é clara e independente
- ✅ Fácil adicionar, remover ou modificar uma camada
- ✅ Componentes são reutilizáveis
- ✅ Melhor organização e documentação
- ✅ A IA executa sequencialmente, sem confusão

***

## Como Funciona

O processo é **empilhamento intencional em camadas lógicas**:

### Estrutura Típica de Camadas

1. **Camada Base (Contexto/Situação)**: Qual é a situação? Quem é o usuário? O que se busca?
2. **Camada de Restrições (Limites/Regras)**: O que NÃO fazer? Quais são os limites? O que evitar?
3. **Camada de Instruções (Ações/Passos)**: O que fazer exatamente? Passo-a-passo?
4. **Camada de Formato (Apresentação/Estrutura)**: Como estruturar a resposta? Qual formato?
5. **Camada de Validação (Checklist/Verificação)**: O que validar antes de responder?

**Cada camada é relativamente independente** — você pode adicionar, remover ou modificar uma camada sem quebrar as outras.

***

## Elementos-Chave de um Bom Prompt Layering

### 1. **Separação Visual Clara Entre Camadas**
- ✅ `## CAMADA 1: CONTEXTO`, `## CAMADA 2: RESTRIÇÕES`
- ❌ Tudo junto misturado

### 2. **Cada Camada Tem Um Propósito Específico**
- ✅ Base = contexto, Restrições = limites, Instruções = ações
- ❌ Camadas que se sobrepõem ou repetem

### 3. **Camadas são Independentes Mas Complementares**
- ✅ Você pode ler apenas a Camada 3 e entender o que fazer
- ❌ Camada 3 depende da Camada 1 para fazer sentido

### 4. **Sequência Lógica**
- ✅ Base → Restrições → Instruções → Formato → Validação
- ❌ Ordem aleatória

### 5. **Modularidade Pensada**
- ✅ Você pode reutilizar a "Camada de Validação" em múltiplos prompts
- ❌ Camadas muito específicas que não podem ser reutilizadas

***

## Templates Base

### Template Simples (3 Camadas)
```markdown
## CAMADA 1: CONTEXTO
[Situação, quem, o quê]

## CAMADA 2: INSTRUÇÕES
[O que fazer]

## CAMADA 3: FORMATO
[Como apresentar]
```

### Template Completo (5 Camadas) — Recomendado
```markdown
## CAMADA 1: CONTEXTO/SITUAÇÃO
[Qual é a situação? Quem é o usuário? O que você está resolvendo?]
[Background, cenário, problema central]

## CAMADA 2: RESTRIÇÕES/LIMITES
[O que NÃO fazer? Quais são os limites? O que evitar?]
[Regras, limites de escopo, proibições]

## CAMADA 3: INSTRUÇÕES/AÇÕES
[Passo-a-passo: o que fazer exatamente?]
[Ações sequenciais, etapas, componentes]

## CAMADA 4: FORMATO/APRESENTAÇÃO
[Como estruturar a resposta? Qual formato?]
[Estrutura, layout, estilo de apresentação]

## CAMADA 5: VALIDAÇÃO
[Checklist: o que validar antes de responder?]
[Validações de qualidade, completude, precisão]
```

### Template para Análise Estratégica
```markdown
## CAMADA 1: CONTEXTO
Situação: [descreva]
Público: [quem são]
Objetivo: [o que quer alcançar]

## CAMADA 2: RESTRIÇÕES
Orçamento: [limite]
Timeline: [prazo]
Equipe: [recursos disponíveis]
Proibições: [o que não fazer]

## CAMADA 3: PESQUISA/ANÁLISE
Identifique:
- [Fator 1]
- [Fator 2]
- [Fator 3]

## CAMADA 4: RECOMENDAÇÃO
Baseado na análise acima:
- [Recomendação 1]
- [Recomendação 2]
- [Recomendação 3]

## CAMADA 5: IMPLEMENTAÇÃO
Timeline: [cronograma]
Responsáveis: [quem faz]
Métricas: [como medir sucesso]
```

### Template para Conteúdo Progressivo
```markdown
## CAMADA 1: ESTRUTURA/OUTLINE
[Esqueleto, tópicos principais]

## CAMADA 2: DESENVOLVIMENTO
[Detalhe cada tópico]

## CAMADA 3: REFINAMENTO
[Reescreva para tom, estilo, público específico]

## CAMADA 4: FORMATAÇÃO
[Estruture para formato final (artigo, email, slide, etc)]

## CAMADA 5: QA/VALIDAÇÃO
[Revise completude, precisão, coerência]
```

***

## Exemplos Práticos Completos

### Exemplo 1: Estratégia de Marketing Digital

#### Sem Prompt Layering (Caótico)
```markdown
Você é especialista em marketing digital para startups B2B SaaS.
A empresa está em estágio de validação com orçamento R$ 5k/mês e time de 2 pessoas.
Público-alvo: empresas 5-50 pessoas.
Crie estratégia de 3 meses considerando:
- Canais de baixo custo
- Foco em conteúdo
- Métricas de sucesso
- Timeline
Não recomende ads pagos caros.
Não use jargão.
Estruture como: objetivos, canais, conteúdo, métricas.
Valide se é realista.
```
❌ **Problema**: Tudo misturado, difícil entender, impossível ajustar

***

#### Com Prompt Layering (Claro e Modular)
```markdown
## CAMADA 1: CONTEXTO/SITUAÇÃO
Você é especialista em marketing para startups B2B SaaS em estágio de validação.

Situação:
- Público-alvo: empresas B2B com 5-50 employees
- Orçamento: R$ 5k/mês
- Timeline: 3 meses
- Team: 2 pessoas (você mesmo + 1 suporte)

Objetivo:
Criar estratégia de marketing executável que gere validação do produto
e primeiros leads qualificados

***

## CAMADA 2: RESTRIÇÕES/LIMITES
Limitações importantes:
- Orçamento máximo: R$ 5k/mês (não pode exceder)
- NÃO recomende advertising pago de alto custo (ex: Google Ads scale, Facebook ads premium)
- NÃO use jargão técnico complexo (explique conceitos)
- Timeline realista: 3 meses (não prometa resultados em 2 semanas)
- Tudo deve ser executável internamente (sem agências externas)
- Não suponha recursos que não existem (2 pessoas é o limite)

***

## CAMADA 3: INSTRUÇÕES/AÇÕES
Crie uma estratégia estruturada que inclua:

1. OBJETIVOS SMART (2-3 objetivos específicos)
   - Ex: "500 sign-ups no produto"
   - Ex: "50 conversations com leads potenciais"

2. CANAIS RECOMENDADOS (máximo 3)
   - Priorize: baixo custo, rápido setup, aproveitável por 2 pessoas

3. PLANO DE CONTEÚDO
   - Tipos de conteúdo (posts, artigos, vídeos, etc)
   - Frequência (X posts por semana)
   - Temas a cobrir

4. MÉTRICAS DE SUCESSO
   - O que medir
   - Targets mensuráveis
   - Como acompanhar

5. CRONOGRAMA SEMANAL
   - Ações específicas semana-a-semana
   - Quem faz cada ação

***

## CAMADA 4: FORMATO/APRESENTAÇÃO
Estruture a resposta como:

- Resumo executivo (3-4 linhas)
- Cada seção (objetivos, canais, conteúdo, métricas) em tópico numerado
- Tabela: cronograma semanal (semana | ação | responsável | tempo estimado)
- Checklist de implementação (✓ quando pronto)

Tone: Profissional mas conversacional, prático, direto.

***

## CAMADA 5: VALIDAÇÃO
Antes de responder, valide:

✓ Os objetivos propostos são realistas em 3 meses?
✓ Cada ação pode ser executada por 2 pessoas?
✓ O orçamento total está dentro de R$ 5k/mês?
✓ Todos os canais têm baixo/zero custo?
✓ Nenhuma ação depende de skills que o team não tem?
✓ Há um plano claro de como medir cada métrica?
✓ Timeline é factível semana-a-semana?

Se alguma validação falhar, ajuste antes de responder.
```

✅ **Vantagem**: Estruturado, modular, fácil ajustar uma camada, claro

***

### Exemplo 2: Curso Online em Camadas

```markdown
## CAMADA 1: CONTEXTO
Criar um módulo de treinamento: "Python para Iniciantes"
Público: Profissionais 25-45 anos, zero experiência em programação
Formato: Texto estruturado (pode virar vídeo depois)
Duração: ~1-2 horas de estudo

***

## CAMADA 2: RESTRIÇÕES
- NÃO assume conhecimento técnico prévio
- Linguagem: Simples, sem jargão
- Exemplos: Do mundo real, do dia-a-dia
- Tom: Amigável, não intimidador, motivacional

***

## CAMADA 3: ESTRUTURA DO MÓDULO
1. Conceito (explicação)
2. Exemplo prático (código)
3. Exercício (desafio)
4. Dica (common mistake)

***

## CAMADA 4: FORMATO
Cada seção em markdown com headers, código destacado,
boxes de "importante" e "dica"

***

## CAMADA 5: VALIDAÇÃO
- Explicações são realmente para iniciante?
- Código é simples e funciona?
- Exercício é desafiador mas realizável?
- Dica é realmente útil?
```

***

### Exemplo 3: Email de Campanha em Camadas

```markdown
## CAMADA 1: CONTEXTO
Email 1 de campanha de onboarding para novo cliente
Objetivo: Bem-vindo + guiar primeiros passos
Público: Novo user que fez sign-up ontem

***

## CAMADA 2: RESTRIÇÕES
- Máximo 150 palavras
- Sem vendas/upsell neste email
- Tone: Acolhedor, de apoio
- Sem jargão técnico

***

## CAMADA 3: ESTRUTURA
1. Saudação personalizadas
2. Validação (você fez bem em se inscrever)
3. Próximo passo simples
4. Assinatura

***

## CAMADA 4: FORMATO
- Subject: [personalizado]
- Body: Parágrafos curtos (2-3 linhas max)
- CTA: Um botão claro

***

## CAMADA 5: VALIDAÇÃO
- Soa pessoal (não genérico)?
- Um único CTA claro?
- Benefício é óbvio?
- Tone combina com brand?
```

***

## Variações Úteis de Prompt Layering

### 1. **Layering por Público**

```markdown
CAMADA 1 - BASE: [Contexto geral, problema]
CAMADA 2 - PARA DEVELOPERS: [Foco técnico, linguagem, exemplos]
CAMADA 3 - PARA PRODUCT MANAGERS: [Foco estratégia, métricas, business]
CAMADA 4 - PARA DESIGNERS: [Foco user experience, usabilidade]
```

**Resultado**: Um prompt que adapta resposta para diferentes públicos

***

### 2. **Layering por Fases de Execução**

```markdown
CAMADA 1 - PESQUISA: [Identifique...]
CAMADA 2 - ANÁLISE: [Avalie...]
CAMADA 3 - SÍNTESE: [Resuma...]
CAMADA 4 - RECOMENDAÇÃO: [Recomende...]
CAMADA 5 - IMPLEMENTAÇÃO: [Cronograma...]
```

**Resultado**: Prompt que passa por fases estruturadas

***

### 3. **Layering por Nível de Qualidade**

```markdown
CAMADA 1 - VERSÃO DRAFT: [Resposta rápida em 5 min]
CAMADA 2 - VERSÃO PADRÃO: [Resposta sólida em 15 min]
CAMADA 3 - VERSÃO PROFISSIONAL: [Resposta publicável/executive]
```

**Resultado**: Você escolhe qual "camada de qualidade" ativar

***

### 4. **Layering por Iteração**

```markdown
CAMADA 1 - PRIMEIRA VERSÃO: [Draft inicial]
CAMADA 2 - REFINAMENTO: [Reescreva para melhorar]
CAMADA 3 - OTIMIZAÇÃO: [Otimize para [métrica específica]]
CAMADA 4 - FINALIZAÇÃO: [Versão final e pronta]
```

**Resultado**: Progression clara de melhoria

***

## Comparação: Com vs Sem Prompt Layering

| Aspecto | Sem Layering | Com Layering |
|--------|---------|----------|
| **Legibilidade** | Confusa, gigante | Clara, modular |
| **Manutenção** | Difícil ajustar | Fácil modificar camadas |
| **Reutilização** | Impossível | Fácil reutilizar componentes |
| **Escalabilidade** | Quebra com complexidade | Escala bem |
| **Documentação** | Nenhuma implícita | Auto-documentada |
| **Trabalho em equipe** | Uma pessoa refaz tudo | Diferentes pessoas, diferentes camadas |
| **Comprimento** | Pode ser menor | Mais longo (mas mais claro) |

***

## Quando Usar Prompt Layering

- ✅ **Prompts muito complexos** - Quando uma instrução única fica gigante

- ✅ **Tarefas com múltiplas restrições** - Várias "regras" que precisam ser respeitadas

- ✅ **Quando você quer reutilizar componentes** - "Sempre uso essa camada de validação"

- ✅ **Prompts que serão refatorados** - Fácil ajustar uma camada

- ✅ **Trabalho em equipe** - Diferentes pessoas gerenciam diferentes camadas

- ✅ **Automação e produção** - Quando você vai usar muitas vezes

- ✅ **Projetos com várias fases** - Planos, apresentações, cursos, campanhas, estratégias

- ✅ **Quando precisa controle e clareza** - Dividir para ficar mais preciso

- ❌ **NÃO use para** - Prompts simples ("Qual é 2+2?"), respostas triviais

***

## Vantagens

- ✅ **Prompts mais legíveis** - Cada camada é clara e separada

- ✅ **Modularidade total** - Adicione, remova ou modifique uma camada

- ✅ **Reutilização de componentes** - "Sempre uso essa camada de validação"

- ✅ **Manutenção fácil** - Problema? Ajuste uma camada, não o prompt inteiro

- ✅ **Escalabilidade** - Fácil adaptar para novos casos de uso

- ✅ **Trabalho em equipe** - Diferentes pessoas podem gerenciar camadas diferentes

- ✅ **Auto-documentação** - Cada camada é auto-explicativa

- ✅ **Reduz confusão** - Evita que a IA se perca entre muitas instruções

- ✅ **Mantém coerência** - Entre partes e etapas

- ✅ **Dá controle total** - Você controla cada aspecto explicitamente

***

## Desvantagens

- ❌ **Mais longo** - Prompt fica mais verboso que uma versão compactada

- ❌ **Overhead para tarefas simples** - "Qual é 2+2?" não precisa 5 camadas

- ❌ **Pode parecer redundante** - Se não estruturar bem, camadas podem se sobrepor

- ❌ **Requer planejamento** - Você precisa pensar na arquitetura do prompt upfront

- ❌ **Mais tokens** - Mais comprimento = mais custo

***

## Boas Práticas

- 🎯 **Separe visualmente com headers** - Use `## CAMADA X:` para clareza

- 🎯 **Cada camada tem propósito único** - Não misture conceitos

- 🎯 **Sequência lógica** - Base → Restrições → Instruções → Formato → Validação

- 🎯 **Reutilize camadas** - Se usa a mesma camada em múltiplos prompts, documente

- 🎯 **Valide a sequência** - Cada camada deve fazer sentido independentemente

- 🎯 **Documente intenção** - "Por que esta camada existe?"

- 🎯 **Teste iterativamente** - Comece com 3 camadas, expanda se necessário

- 🎯 **Combine com outras técnicas** - Layering + Few-Shot + Chain-of-Thought = excelência

***

## Casos de Uso Reais

- 📝 **Conteúdo para múltiplos públicos**: Blog para dev + PM + design
- 🤖 **Sistemas de chatbot**: Diferentes behaviors por contexto
- 💼 **Análises estratégicas**: Pesquisa + análise + recomendação
- 🔄 **Processamento de dados**: Extração + validação + transformação
- 📊 **Relatórios**: Coleta + análise + conclusões
- 🎓 **Educação**: Explicação + exemplos + exercícios + validação
- 📧 **Campanhas de email**: Múltiplos emails, cada um em camadas
- 🎨 **Criatividade**: Outline + rascunho + refinamento + finalização
- 💻 **Documentação técnica**: Conceitos + exemplos + troubleshooting

***

## Impacto Prático

**Para tarefas complexas**, Prompt Layering melhora **clareza em +70%** e **reutilização em +80%**.

**Para tarefas em produção**, permite que múltiplas pessoas trabalhem com o mesmo prompt sem confusão.
