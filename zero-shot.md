# Zero-Shot Prompting

## Definição

**Zero-Shot Prompting** é uma técnica de engenharia de prompt na qual você fornece uma **instrução direta e clara** para um modelo de linguagem **sem exemplos prévios**, confiando no conhecimento preexistente do modelo adquirido durante seu treinamento.

Em outras palavras: você descreve o que quer, e o modelo responde usando seu conhecimento geral, sem necessidade de exemplos de entrada/saída.

***

## Quando Usar

- ✅ **Tarefas simples e bem definidas**: Quando as instruções claras são suficientes para o modelo entender o objetivo

- ✅ **Testes rápidos e prototipagem**: Quando você quer validar um conceito rapidamente sem investir tempo em estruturação complexa

- ✅ **Ausência de dados rotulados**: Quando você não tem exemplos disponíveis ou não pode fornecer contexto específico

- ✅ **Otimização de tokens**: Quando economizar custos de processamento é importante (menos tokens = resposta mais rápida e barata)

- ✅ **Tarefas criativas ou exploratórias**: Brainstorming, geração de ideias ou conteúdo onde a generalização funciona bem

- ✅ **Entender capacidades gerais do modelo**: Quando você quer testar como a IA interpreta solicitações novas ou inéditas

- ❌ **NÃO use quando**: A tarefa é complexa, exige formato muito específico, ou precisa de alta precisão

***

## Template Base

```
[Instrução clara e direta]

[Contexto opcional]

[Especificação do formato de resposta]

[Dados ou entrada para processar]
```

### Exemplo minimalista:

```
Explique [assunto] de forma [estilo/nível].
```

### Exemplo completo estruturado:

```
Você é um especialista em [domínio].

Explique [conceito] para [público-alvo específico].

Formato: [breve/detalhado/em tópicos].

Conceito: [INSERIR AQUI]
```

***

## Exemplos Práticos

### Exemplo 1: Explicação simples

```
Explique o que é um funil de vendas para um cliente que não tem conhecimento sobre o assunto.
```

**Resposta esperada**: Uma explicação clara, sem jargão técnico, usando analogias simples.

***

### Exemplo 2: Classificação

```
Classifique o sentimento da frase abaixo como positivo, negativo ou neutro.

Frase: "O produto é ok, nada excepcional, mas funciona."

Sentimento:
```

**Resposta esperada**: `Neutro`

***

### Exemplo 3: Geração de conteúdo

```
Gere 3 ideias de títulos para um artigo sobre produtividade para desenvolvedores.

Títulos devem ser atrativos e diretos.
```

**Resposta esperada**: Uma lista com 3 sugestões de títulos.

***

### Exemplo 4: Resposta factual

```
O que é uma API REST? Explique em uma única frase.
```

**Resposta esperada**: Uma definição concisa e precisa.

***

## Vantagens

- ✅ **Rapidez extrema**: Não requer tempo de preparação ou estruturação de exemplos

- ✅ **Simplicidade**: Fácil de usar mesmo para pessoas não técnicas

- ✅ **Economia de tokens**: Consome menos tokens, resultando em respostas mais rápidas e baratas

- ✅ **Flexibilidade**: Pode ser aplicado a qualquer tarefa nova ou inédita

- ✅ **Sem dependência de dados rotulados**: Funciona sem necessidade de exemplos previamente preparados

- ✅ **Ideal para testes iniciais**: Perfeito para explorar capacidades do modelo rapidamente

***

## Desvantagens

- ❌ **Desempenho limitado**: Geralmente produz resultados inferiores em comparação com few-shot ou one-shot prompting

- ❌ **Sensibilidade à redação**: Pequenas mudanças no texto do prompt podem alterar drasticamente o resultado

- ❌ **Falta de controle sobre formato**: Difícil garantir que a resposta siga um formato muito específico ou estruturado

- ❌ **Erros e inconsistências**: Maior probabilidade de respostas incorretas ou mal interpretadas

- ❌ **Inadequado para tarefas complexas**: Não funciona bem em problemas que exigem nuance, raciocínio profundo ou múltiplas etapas

- ❌ **Ambiguidade**: Instruções mal redigidas podem resultar em respostas inesperadas ou fora do escopo


## Dica de Ouro

Para melhorar significativamente os resultados em zero-shot, **seja extremamente específico** nas instruções:

❌ **Fraco**: `Escreva sobre marketing`

⚠️ **Melhor**: `Escreva 3 dicas práticas de marketing para startups de SaaS, em estilo casual e direto`

✅ **Ótimo**: `Você é um estrategista de marketing com 10 anos de experiência. Forneça 3 dicas práticas e acionáveis de marketing para uma startup de SaaS B2B que está começando, com orçamento limitado. Use linguagem casual e direto ao ponto. Cada dica deve incluir: contexto, ação específica e resultado esperado.`

**Instruções detalhadas compensam a ausência de exemplos.**

***

## Casos de Uso Reais

- 💡 Brainstorming e geração de ideias
- 📝 Responder perguntas factuais
- 🏷️ Classificação de textos (sentimento, categoria, intenção)
- 🔄 Tradução e sumarização
- 💻 Geração de código simples
- 📖 Explicações e tutoriais
- 🎨 Criação de conteúdo criativo
- ✅ Validação rápida de conceitos

