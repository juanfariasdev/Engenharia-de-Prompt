# Prompt de Dois Passos

## Definição

**Prompt de Dois Passos** (Two-Step Prompting) é uma técnica de engenharia de prompt na qual você **divide deliberadamente a tarefa em duas fases sequenciais**:

1. **Passo 1 – Planejamento/Estruturação**: A IA cria uma base, outline, plano, checklist ou estrutura do problema — sem resolver ainda.

2. **Passo 2 – Execução/Desenvolvimento**: Usando a estrutura do Passo 1, a IA gera o resultado final completo e coerente.

O objetivo é **evitar respostas rasas, desorganizadas ou genéricas** ao forçar a IA a planejar antes de executar, resultando em conteúdo muito mais claro, estruturado e profundo.

**Em resumo**: Não peça tudo de uma vez. Peça "pense e organize", depois "execute usando sua organização".

***

## O Problema: Por Que 2 Passos Funcionam Melhor?

Quando você pede "Crie um artigo sobre X", a IA frequentemente:
- ❌ Começa a escrever sem planejar
- ❌ Muda de direção no meio do texto
- ❌ Repete informações
- ❌ Fica genérica e rasa
- ❌ Perde o fio condutor

**Com 2 passos**:
- ✅ Passo 1 força planejamento explícito
- ✅ Passo 2 segue esse plano rigorosamente
- ✅ Resultado é coeso, profundo, bem-organizado

***

## Como Funciona

O processo é bem simples:

1. **Passo 1 - Planejamento** (5-10 minutos)
   - Você descreve o problema
   - Pede que a IA crie um outline, checklist, estrutura ou plano
   - A IA responde com a estrutura
   - Você pode ajustar/refinar se necessário

2. **Passo 2 - Execução** (processamento da IA)
   - Você passa a estrutura do Passo 1 como contexto
   - Pede que a IA desenvolva cada ponto seguindo a estrutura
   - A IA gera resultado final coeso

***

## Elementos-Chave de um Bom Prompt de Dois Passos

### 1. **Separação Clara Entre os Passos**
- ✅ "Passo 1: Liste. Passo 2: Desenvolva."
- ❌ "Crie algo relacionado a X"

### 2. **Passo 1 Bem-Definido**
- ✅ "Liste 5 tópicos principais, com uma frase descritiva cada"
- ❌ "Prepare algo"

### 3. **Passo 2 Referenciando o Passo 1**
- ✅ "Agora, usando os 5 tópicos do Passo 1, desenvolva cada um"
- ❌ "Agora escreva"

### 4. **Critérios para Cada Passo**
- ✅ "Passo 1: 5 tópicos, 1 frase cada. Passo 2: 100-150 palavras por tópico"
- ❌ Sem critérios claros

### 5. **Contexto Completo no Passo 2**
- ✅ Reintroduzir o contexto e a estrutura do Passo 1
- ❌ Assumir que a IA "lembrada" do Passo 1

***

## Templates Base

### Template Simples
```markdown
**Passo 1**: Liste os principais pontos sobre [TEMA].

**Passo 2**: Desenvolva cada ponto em detalhes.
```

### Template Estruturado (Recomendado)
```markdown
## Passo 1 – Planejamento/Estruturação

Tarefa: [Descrição clara da tarefa]

Crie uma estrutura para resolver isso:
- Identifique [aspecto 1]
- Liste [número] de [elementos]
- Defina [critério]
- Proponha [componente]

Forneça apenas a estrutura, sem executar ainda.
Formato: [bullet points / tabela / checklist]

***

## Passo 2 – Execução/Desenvolvimento

Agora, usando a estrutura que você definiu no Passo 1:

1. Desenvolva cada [elemento] em detalhes
2. Adicione [tipo de conteúdo: exemplos, dados, explicação]
3. Mantenha a ordem e hierarquia do Passo 1
4. Chegue a uma conclusão/síntese

Formate o resultado como: [formato final esperado]
```

### Template para Conteúdo Estruturado
```markdown
## Passo 1 – Esqueleto/Outline

Crie um outline para [tipo de conteúdo: artigo, apresentação, plano]:
- [Seção 1]: [breve descrição]
- [Seção 2]: [breve descrição]
- [Seção 3]: [breve descrição]

Não escreva o conteúdo, apenas a estrutura.

***

## Passo 2 – Conteúdo Completo

Usando o outline do Passo 1, escreva:
- Introdução (contexto)
- Cada seção com [X] parágrafos
- Conclusão (síntese)

Total: [número de palavras] aproximadamente
Tom: [tom esperado]
Exemplos: [sim/não, quantos]
```

### Template para Análise/Estratégia
```markdown
## Passo 1 – Identificar Elementos

Analise [cenário] e liste:
1. Variáveis/fatores principais
2. Limitações e restrições
3. Oportunidades e riscos
4. Stakeholders envolvidos

Apenas identifique; não analise profundamente ainda.

***

## Passo 2 – Análise Profunda

Agora, analisando cada elemento do Passo 1:
- Impacto de cada variável
- Trade-offs entre fatores
- Recomendação estratégica
- Cronograma de implementação
```

***

## Exemplos Práticos Completos

### Exemplo 1: Artigo sobre Produtividade Remota

**Passo 1 – Planejamento**
```markdown
Quero criar um artigo sobre "5 Hábitos para Produtividade em Home Office".

Passo 1: Crie um outline com:
- 5 hábitos específicos (máximo 2 linhas cada)
- Ordem lógica (do mais fácil ao mais transformacional)
- Uma breve intro e conclusão

Formate como lista com bullets.
NÃO DESENVOLVA O ARTIGO AINDA, apenas a estrutura.
```

**Resposta esperada do Passo 1**:
```
OUTLINE: 5 Hábitos para Produtividade em Home Office

Introdução: Desafios do trabalho remoto e importância de hábitos

Hábito 1: Estabelecer horário fixo de trabalho
- Descrição: Ter início e fim de dia definidos

Hábito 2: Criar um espaço dedicado
- Descrição: Local físico separado do resto da casa

Hábito 3: Fazer pausas estruturadas (Pomodoro)
- Descrição: 25 min trabalho, 5 min pausa

Hábito 4: Eliminar distrações durante trabalho
- Descrição: Celular longe, notificações desligadas

Hábito 5: Encerrar dia com ritual de "leaving the office"
- Descrição: Rotina que marca fim da jornada

Conclusão: Transformação gradual com consistência
```

**Passo 2 – Desenvolvimento**
```markdown
Agora, usando o outline que você criou no Passo 1:

Desenvolva cada hábito em 150-200 palavras incluindo:
- Explicação do hábito
- Por que funciona
- Exemplo prático
- Como implementar

Comece com uma introdução de 100 palavras.
Termine com conclusão de 80 palavras.

Use tom: amigável, direto, baseado em experiência real.
```

**Resultado esperado**: Artigo coeso, bem-estruturado, profundo

***

### Exemplo 2: Plano de Marketing para Startup

**Passo 1 – Planejamento**
```markdown
Preciso de um plano de marketing para minha startup de SaaS nos próximos 3 meses.

Passo 1: Identifique e liste:
1. Objetivos SMART (2-3)
2. Canais de marketing (top 3)
3. Métricas de sucesso
4. Restrições (orçamento, time, time-to-market)
5. Marcos/milestones mensais

Não crie o plano detalhado, apenas os componentes principais.
```

**Resposta esperada do Passo 1**:
```
PLANEJAMENTO: Marketing SaaS 3 meses

OBJETIVOS:
- 500 sign-ups (de 50 atuais)
- 20% de conversão do free tier para pago
- 1000 newsletter subscribers

CANAIS:
1. Content marketing (LinkedIn + Blog)
2. Referral program
3. Partnerships com complementary tools

RESTRIÇÕES:
- Orçamento: R$ 5k/mês (marketing)
- Time: 1 pessoa (você)
- Dev suporte: 20h/mês máximo

MÉTRICAS:
- MRR growth
- CAC (Customer Acquisition Cost)
- Newsletter open rate
- Trial-to-paid conversion

MARCOS MENSAIS:
- Mês 1: Setup infrastructure (landing page, email, analytics)
- Mês 2: Launch content + referral program
- Mês 3: Optimize based on data, scale o que funciona
```

**Passo 2 – Desenvolvimento**
```markdown
Usando a estrutura do Passo 1, desenvolva:

1. Um plano detalhado de conteúdo (postagens por semana, temas)
2. Estrutura do referral program (incentivos, mechanics)
3. Lista de 5 potenciais partners
4. Cronograma semanal com ações específicas
5. Dashboard de métricas para acompanhar

Cada seção: 50-100 palavras, acionável e específica.
```

***

### Exemplo 3: Estruturação de Apresentação

**Passo 1 – Planejamento**
```markdown
Vou apresentar "A Importância da IA em 2025" para executivos C-suite.

Passo 1: Crie uma estrutura de apresentação com:
- 1 slide de abertura (hook)
- 4-5 tópicos principais
- 1 slide de conclusão

Para cada tópico, apenas o título e uma frase que resume o ponto.
Torne a narrativa persuasiva e orientada a negócio.
```

**Passo 2 – Desenvolvimento**
```markdown
Agora, para cada slide do Passo 1:

1. Escreva o texto falado (3-4 minutos de apresentação)
2. Liste 2-3 pontos principais
3. Sugira 1 visual/dado que reforça o ponto

Tom: Executive-friendly, data-driven, actionable insights.
Cada slide: máximo 300 palavras de script.
```

***

### Exemplo 4: Análise de Competidor

**Passo 1 – Identificação**
```markdown
Quero análise de [COMPETIDOR].

Passo 1: Identifique:
1. Modelo de negócio (como ganham dinheiro)
2. Público-alvo principal
3. Proposição de valor diferenciadora
4. Principais produtos/features
5. Canais de distribuição
6. Ameaças e oportunidades para mim

Apenas identifique; não faça análise profunda.
```

**Passo 2 – Análise**
```markdown
Usando os elementos do Passo 1:

Análise profunda:
1. Por que seu modelo funciona (ou não)
2. Como eles dominam o público-alvo
3. Seu diferencial real vs posicionamento
4. Vulnerabilidades que posso explorar
5. Movimento de resposta recomendado para mim

Formato: Documento estruturado, 1-2 páginas máximo.
```

***

## Comparação: Com vs Sem Dois Passos

| Aspecto | Sem Dois Passos | Com Dois Passos |
|--------|---------|----------|
| **Coesão** | Média, pode rolar | Excelente, estruturada |
| **Profundidade** | Superficial | Profunda |
| **Organização** | Aleatória | Lógica e clara |
| **Erros/Repetições** | Frequentes | Raros |
| **Flexibilidade** | Baixa (refazer tudo) | Alta (ajustar Passo 1) |
| **Tempo humano** | Mais iterações | Menos ajustes |
| **Tokens totais** | Menos (mas pior qualidade) | Mais (mas excelente qualidade) |

***

## Quando Usar Prompt de Dois Passos

- ✅ **Conteúdo estruturado** - Artigos, relatórios, apresentações, manuais

- ✅ **Planejamento e estratégia** - Planos de marketing, negócio, projetos

- ✅ **Análise complexa** - Competidores, cenários, decisões

- ✅ **Educação e treinamento** - Cursos, módulos, material didático

- ✅ **Código estruturado** - Arquitetura, design system, documentação

- ✅ **Quando qualidade > velocidade** - Você quer excelência, não rapidez

- ✅ **Projetos colaborativos** - Você pode ajustar o Passo 1 antes do Passo 2

- ❌ **NÃO use para** - Respostas rápidas, triviais, ou quando tempo é crítico

***

## Vantagens

- ✅ **Melhora drasticamente a qualidade** - Estrutura força clareza

- ✅ **Reduz sobrecarga da IA** - "Pense primeiro, execute depois" é menos error-prone

- ✅ **Permite ajustes humanos** - Você revisa o Passo 1 antes de rodar Passo 2

- ✅ **Evita respostas rasas** - Forçar planejamento = conteúdo profundo

- ✅ **Melhora coesão e lógica** - Resultado segue estrutura planejada

- ✅ **Fácil refinar** - Se Passo 2 não ficou bom, ajuste o Passo 1 e re-execute

- ✅ **Funciona com qualquer tipo de tarefa** - Conteúdo, código, análise, estratégia

- ✅ **Ideal para tarefas grandes** - Onde planejamento faz diferença enorme

***

## Desvantagens

- ❌ **Mais tokens consumidos** - Dois prompts vs um = mais custo

- ❌ **Mais tempo total** - Dois passos = mais processamento

- ❌ **Requer mais input humano** - Você precisa pensar em ambos os passos

- ❌ **Pode ser overhead para tarefas simples** - "Qual é a capital?" não precisa 2 passos

- ❌ **Qualidade do Passo 1 é crítica** - Se outline é ruim, Passo 2 também fica

- ❌ **Requer comunicação clara** - Você precisa instruir bem para cada passo

***

## Variações Úteis

### 1. **Passo 1 = Checklist, Passo 2 = Execução**
Útil para garantir que nada foi esquecido.

```markdown
Passo 1: Crie um checklist de tudo que deve ser incluído
Passo 2: Desenvolva cada item do checklist
```

### 2. **Passo 1 = Dados/Fatos, Passo 2 = Conclusão**
Útil para análise data-driven.

```markdown
Passo 1: Resuma os dados e fatos principais
Passo 2: Usando esses fatos, tire conclusões e recomendações
```

### 3. **Passo 1 = Draft, Passo 2 = Refinamento**
Útil para escrita e conteúdo.

```markdown
Passo 1: Crie um primeiro rascunho
Passo 2: Refine para [tom/nível/audiência específica]
```

***

## Boas Práticas

- 🎯 **Seja muito claro no Passo 1** - Excelente estrutura = excelente Passo 2

- 🎯 **Revise o Passo 1 antes de seguir** - Você pode ajustar antes do Passo 2

- 🎯 **Use para tarefas que valem o tempo** - Conteúdo importante, não trivial

- 🎯 **Inclua critérios em ambos os passos** - Quantas seções? Quantas palavras? Que tom?

- 🎯 **Reintroduza contexto no Passo 2** - A IA às vezes "esquece" do contexto inicial

- 🎯 **Teste com um pequeno exemplo** - Antes de usar em projeto grande

- 🎯 **Combine com outras técnicas** - Dois passos + Few-shot + Chain-of-Thought = excelência

***

## Casos de Uso Reais

- 📝 **Escrita**: Artigos, blogs, reports, whitepapers
- 📊 **Estratégia**: Planos de marketing, negócio, produtos
- 🎓 **Educação**: Cursos, materiais, estruturas pedagógicas
- 💻 **Código**: Arquitetura, design patterns, documentação
- 🎨 **Criatividade**: Roteiros, histórias, conteúdo criativo
- 📈 **Análise**: Competidores, mercado, cenários
- 🤝 **Comunicação**: Apresentações, propostas, comunicados

***

## Impacto Prático

**Para tarefas estruturadas**, Dois Passos aumenta qualidade em **60-80%** comparado a requisição direta.

**Payback**: Tempo extra de dois prompts é compensado pela qualidade superior e menos iterações necessárias.
