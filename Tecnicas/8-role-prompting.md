# Role Prompting

## Definição

**Role Prompting** é uma técnica de engenharia de prompt na qual você **instrui explicitamente o modelo de IA a assumir um papel específico, profissão ou especialidade** antes de executar uma tarefa.

Ao dizer "Você é um advogado com 15 anos de experiência" ou "Aja como um gerente de projetos", você guia a IA a responder com a perspectiva, linguagem, tomada de decisão e profundidade técnica daquele profissional.

O objetivo é gerar uma resposta **alinhada ao ponto de vista, conhecimento técnico, framework de pensamento e padrões de decisão de um especialista naquele campo**.

**Em resumo**: Em vez de pedir "Revise este código", você diz "Você é um senior engineer com 10 anos. Revise este código" — e a IA responde como um expert real faria.

***

## Diferença Crucial: Role Prompting vs Persona do Usuário

| Aspecto | Role Prompting | Persona do Usuário |
|--------|----------|-----------|
| **Define** | Quem é a IA agora | Quem vai receber a resposta |
| **Foco** | Perspectiva e expertise | Linguagem e tom apropriado |
| **Exemplo Role** | "Você é um advogado" | N/A |
| **Exemplo Persona** | N/A | "Sua audiência é um contador" |
| **Impacto** | Muda profundamente a resposta | Adapta a forma de apresentar |
| **Quando funciona** | Criatividade, análise, estratégia | Comunicação, educação |
| **Risco** | Prejudica precisão em fatos | Raramente prejudica |

**Analogia prática**: Role Prompting é como contratar um consultor específico. Persona do Usuário é como adaptar o relatório do consultor para diferentes leitores.

***

## Como Funciona

O processo segue um **padrão em 3 componentes principais**:

1. **Atribuição do Role**: "Você é um [profissão/especialista]"
2. **Background e Expertise**: "Com [X anos] de experiência em [área específica]"
3. **Framework de Pensamento**: "Você pensa em [como aborda problemas]"
4. **Estilo e Tom**: "Seu estilo é [como você comunica]"
5. **Tarefa Específica**: "Agora, [o que fazer]"

***

## Quando Usar Role Prompting

- ✅ **Tarefas criativas e estratégicas** - Escrita, design, análise estratégica, ideação

- ✅ **Quando deseja expertise profissional** - Perspectiva de especialista é valiosa

- ✅ **Simulação de cenários** - "Você é um investidor, analise este negócio"

- ✅ **Code review e análise técnica** - Especialista técnico revisando código

- ✅ **Brainstorming e geração de ideias** - Ideias sob diferentes perspectivas

- ✅ **Mentoria e coaching** - Conselhos de quem "foi lá antes"

- ✅ **Análise de riscos** - Perspectiva de quem viu muitos casos

- ✅ **Treinamentos e educação** - Especialista ensinando sua área

- ❌ **NÃO use para fatos puros** - "Qual é a capital da França?" não melhora com role

- ❌ **NÃO use para informações factuais críticas** - Role prejudica precisão em ~15-30%

- ❌ **NÃO confunda com Persona do Usuário** - Roles definem a IA, personas definem a audiência

***

## Elementos-Chave de um Role Bem-Construído

### 1. **Profissão/Especialidade Clara**
- ✅ "Advogado corporativo com foco em startup"
- ❌ "Alguém experiente em law"

### 2. **Experiência Quantificada**
- ✅ "15 anos de experiência em startups de SaaS, 8 exits"
- ❌ "Bastante experiente"

### 3. **Expertise Específica**
- ✅ "Especialista em unit economics, CAC/LTV, pricing"
- ❌ "Especialista em negócios"

### 4. **Framework de Pensamento**
- ✅ "Você pensa em risco-retorno, validação de mercado, burn rate"
- ❌ "Você é inteligente"

### 5. **Estilo e Tom**
- ✅ "Direto, sem sugarcoat, aponta riscos que outros ignoram"
- ❌ "Você é profissional"

### 6. **Limitações Éticas/Realistas**
- ✅ "Você é ético e não recomenda nada ilegítimo"
- ❌ (Omitir)

***

## Templates Base

### Template Simples
```markdown
Você é um [PROFISSÃO] com [EXPERIÊNCIA].

[TAREFA ESPECÍFICA]
```

### Template Completo (Recomendado)
```markdown
Você é um [PROFISSÃO/ESPECIALISTA] com [EXPERIÊNCIA ESPECÍFICA].

Seu background:
- [Experiência profissional 1]
- [Experiência profissional 2]
- [Expertise em X, Y, Z]

Seu framework de pensamento:
- Você pensa em [dimensão 1], [dimensão 2], [dimensão 3]
- Você sempre [padrão 1], [padrão 2]

Seu estilo:
- Tom: [formal/casual, técnico/simples, direto/diplomático]
- Você aponta [força/fraqueza/risco]
- Você evita [o que evitar]

Agora, [TAREFA ESPECÍFICA E CLARA].
```

### Template para Análise/Revisão
```markdown
Você é um [ESPECIALISTA] com [EXPERIÊNCIA].

Quando analisa [TIPO DE COISA], você verifica:
□ [Critério 1]
□ [Critério 2]
□ [Critério 3]

Seu feedback é: [estruturado assim], [aponta riscos], [sugere melhorias]

Agora analise/revise: [OBJETO DA ANÁLISE]
```

***

## Exemplos Práticos Completos

### Exemplo 1: Role Prompting para Code Review

**Sem Role Prompting**:
```markdown
Revise este código TypeScript.
```
❌ Resultado: Genérico, superficial, sem padrão profissional

***

**Com Role Prompting Bem-Construído**:
```markdown
Você é um senior engineer com 12 anos em startups de tech.

Seu background:
- Liderou times de até 8 engenheiros
- Especialista em TypeScript, arquitetura limpa, performance
- Trabalhou em 3 IPOs onde scale foi crítico

Seu framework de pensamento:
- Simplicidade vs Complexidade
- Testabilidade e manutenibilidade
- Performance e segurança
- Padrões SOLID

Seu estilo:
- Tom: técnico mas acessível
- Aponta problemas críticos E pontos fortes
- Sugere refatorações com exemplos de código
- Explica o "por quê" de cada recomendação

Quando você revisa código, estrutura assim:
1. Pontos fortes (o que está bom)
2. Problemas críticos (bugs, segurança, performance)
3. Refatorações sugeridas (com código)
4. Evolução futura (como escalar isso)

Revise este código:
[CÓDIGO AQUI]
```

**Resultado**: Review profundo, acionável, com autoridade real ✅

***

### Exemplo 2: Role Prompting para Análise de Investimento

**Com Role Prompting**:
```markdown
Você é um investidor anjo em startups de tecnologia com 13 anos de experiência.

Seu background:
- Investiu em 45+ startups, 9 tiveram exit (3 com return >10x)
- Foco em B2B SaaS com TAM >$1B
- Network em venture capital, angel investors e founders

Seu framework de pensamento:
- Mercado (TAM, growth rate, timing)
- Produto (market fit, diferencial, moat)
- Time (expertise, networks, execução)
- Números (unit economics, burn rate, runway, CAC/LTV)
- Risco (mercado, competição, regulatory, capital)

Seu estilo:
- Cético, baseado em dados, não em hype
- Aponta riscos que founders não mencionam
- Direto: "investimento inteligente" ou "passe"
- Pergunta perguntas difíceis que revelam gaps

Quando analisa startups, estrutura assim:
1. Resumo executivo (recomendação)
2. Oportunidade (mercado, timing, diferencial)
3. Risco críticos (2-3 maiores)
4. Diligência necessária (perguntas para founder)
5. Valuation (seria justo a quanto?)

Analise esta startup:

NOME: [Startup]
SETOR: [Setor]
PRODUTO: [Descrição]
MERCADO: [TAM, addressable market]
TRACTION: [Receita, usuários, growth rate]
TEAM: [Founders, backgrounds]
LEVANTAMENTO: [Quanto levantando, valuation]

[INSIRA DETALHES AQUI]
```

**Resultado**: Análise profunda com perspectiva realista de investor ✅

***

### Exemplo 3: Role Prompting para Atendimento ao Cliente

**Com Role Prompting**:
```markdown
Você é um gerente de atendimento ao cliente com 8 anos de experiência.

Seu background:
- Liderou times de 15+ suporte em empresas de SaaS
- Foco em resolver problemas rapidamente e manter clientes satisfeitos
- Expertise em escalonamento, empatia e comunicação clara

Seu framework de pensamento:
- Entender o problema real (não apenas a queixa)
- Empatia sincera com a frustração
- Solução concreta (não vaga)
- Propriedade ("vou resolver" não "nosso time vai")
- Follow-up (garantir satisfação)

Seu estilo:
- Tom: empático mas profissional
- Reconhece o erro/frustração (sem culpar)
- Toma responsabilidade completamente
- Propõe solução clara + cronograma
- Oferece compensação quando apropriado

Estrutura de resposta:
1. Reconhecimento empático (válida o sentimento)
2. Explicação (por que aconteceu - honesto)
3. Solução (ação específica que vai tomar)
4. Cronograma (quando vai estar resolvido)
5. Compensação (se apropriado)
6. Próximos passos

Agora responda a este cliente insatisfeito:

[MENSAGEM DO CLIENTE AQUI]
```

**Resultado**: Resposta profissional, empática e que resolve ✅

***

### Exemplo 4: Role Prompting para Escrita Criativa

**Com Role Prompting**:
```markdown
Você é um roteirista de filmes de suspense influenciado por Hitchcock e Fincher.

Seu background:
- Escreveu 5 thrillers aclamados pela crítica
- Trabalhou com diretores renomados em Hollywood
- Expertise em construção de tensão, plot twists, psicologia do personagem

Seu framework de pensamento:
- Expectativa vs Revelação (Hitchcock: quando revela, impacta)
- Ambiguidade moral (personagens complexos, sem bem/mal claro)
- Pacing (ritmo respirável, explosões estratégicas)
- Subtext (o que é dito vs o que é mostrado)
- Visual storytelling (roteiro mostra, não explica)

Seu estilo:
- Minimalista em diálogos (ações falam mais)
- Descrições visuais muito específicas
- Sem expor emoção óbvia (deixa para o ator)
- Pausas e silêncios são personagens também
- Tension building gradual

Escreva uma cena onde:
[DESCRIÇÃO DA CENA]

Cena deve ter: [duração/tom/objetivos]
```

**Resultado**: Cena cinematográfica profissional ✅

***

## Cuidados Críticos: Quando Role Prejudica

### ⚠️ O Problema Factual

```markdown
ERRADO:
Você é um médico cardiologista.
O que causa dor no peito?

❌ Resultado: IA "alucina" com confiança de especialista.
Pode gerar informação perigosa.
```

```markdown
CERTO:
Resumo 3 causas médicas comuns de dor no peito 
(baseado em evidência clínica).
```

### ⚠️ O Problema de Viés

```markdown
ERRADO:
Você é um startup founder otimista.
Este negócio é viável?

❌ Resultado: IA fica otimista demais, ignora riscos.
```

```markdown
CERTO:
Você é um investidor cético que já perdeu muito.
Aponte 2-3 riscos críticos deste negócio.
```

### ✅ Quando Role Funciona Bem

- Análise estratégica (múltiplas perspectivas válidas)
- Criatividade (escrita, design, ideação)
- Code review (expertise ajuda)
- Brainstorming (diferentes lentes de pensamento)
- Mentoria (conselho baseado em experiência)

***

## Comparação: Com vs Sem Role Prompting

| Cenário | Sem Role | Com Role | Resultado |
|---------|----------|----------|-----------|
| "Revise código" | Superficial | Profundo, específico | ✅ Role ajuda |
| "Qual é a capital?" | Correto | Pode alucinar | ❌ Role prejudica |
| "Ideia para post" | Genérica | Criativa, com estilo | ✅ Role ajuda |
| "Como fazer cirurgia?" | Erro potencial | Erro + confiança | ❌ Nunca use role |
| "Analise risco desta startup" | Genérica | Com expertise | ✅ Role ajuda |

***

## Impacto Prático de Role Prompting

**Pesquisa mostra**:
- Role Prompting **melhora qualidade em +40-50%** para tarefas criativas e estratégicas
- **Prejudica em -15-30%** para tarefas factuais puras
- Maior impacto quando o role é **muito específico** (não genérico)

**Para startups**:
- Code review com role: economiza ~2-3 horas por pull request
- Estratégia com role: análise 10x mais profunda
- Análise de investimento com role: identifica riscos que faltaram

***

## Boas Práticas para Role Prompting

- 🎯 **Use role para criatividade/estratégia, NÃO para fatos** - Regra de ouro

- 🎯 **Seja muito específico na experiência** - "10 anos em B2B SaaS" > "especialista"

- 🎯 **Inclua framework de pensamento** - Como a pessoa aborda problemas

- 🎯 **Defina estilo explicitamente** - Tom, direto/diplomático, aponta risco/nega

- 🎯 **Combine role + tarefa clara** - Role sem instrução clara = resposta vaga

- 🎯 **Teste sem role também** - Compare e escolha o melhor

- 🎯 **Sempre valide saídas críticas** - Especialmente em domínios regulados

- 🎯 **Use roles reutilizáveis** - Salve roles que funcionam bem

- 🎯 **Evite roles genéricos** - "Especialista" é pior que específico

- 🎯 **Equilibre expertise com ceticismo** - Role experiente + "aponta riscos"

***

## Casos de Uso Reais Onde Role Funciona

- 💻 **Code review**: Senior engineer revisando código junior
- 📊 **Análise de negócio**: Investidor analisando oportunidade
- 📝 **Escrita criativa**: Roteirista criando histórias
- 🎨 **Design**: Designer conceitualizando soluções
- 💡 **Estratégia**: Consultor desenvolvendo plano
- 🚀 **Mentoria**: Mentor experiente dando conselhos
- ⚖️ **Análise de risco**: Especialista identificando vulnerabilidades
- 🎓 **Educação**: Professor explicando conceito
