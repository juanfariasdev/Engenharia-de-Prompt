# Few-Shot Prompting

## Definição

**Few-Shot Prompting** é uma técnica de engenharia de prompt na qual você fornece um **pequeno número de exemplos** (geralmente entre 2 e 10) de entrada e saída esperada para um modelo de linguagem. Esses exemplos funcionam como **"demonstrações concretas"** que ensinam ao modelo exatamente como você quer que ele responda.

**Em resumo**: Você mostra alguns exemplos e o modelo "aprende" o padrão para aplicar em novos casos.

***

## Como Funciona

O modelo de IA segue este processo:

1. **Análise dos exemplos**: Examina os padrões de entrada e saída fornecidos
2. **Reconhecimento de padrão**: Identifica a lógica ou estrutura por trás das respostas
3. **Generalização**: Compreende qual é a tarefa solicitada
4. **Aplicação**: Aplica esse aprendizado à nova entrada não vista

**Analogia**: É como mostrar a um colega alguns emails bem redigidos e depois pedir que ele redija um novo seguindo o mesmo padrão - ele entenderá o tom, estrutura e estilo esperados.

***

## Quando Usar

- ✅ **Respostas em formato ou tom específico**: Quando você precisa de um padrão visual, estrutural ou de linguagem consistente

- ✅ **Consistência em múltiplas respostas**: Quando está processando vários itens e quer garantir que todos saiam no mesmo padrão

- ✅ **Treinar a IA para um estilo específico**: Técnico, casual, formal, criativo, etc.

- ✅ **Tarefas complexas com múltiplas etapas**: Quando a tarefa exige nuance ou raciocínio profundo

- ✅ **Classificação ou categorização**: Especialmente com categorias subjetivas ou ambíguas

- ✅ **Geração de conteúdo profissional**: Scripts, emails, propostas, artigos

- ✅ **Reduzir erros e alucinações**: Exemplos concretos diminuem interpretações erradas

- ✅ **Adaptar modelos a domínios específicos**: Linguagem médica, jurídica, técnica, etc.

- ❌ **NÃO use quando**: A tarefa é muito simples, você não tem exemplos ou quer economizar muitos tokens

***

## Template Base

```
[Descrição clara da tarefa]

[Exemplo 1]
Input: [entrada 1]
Output: [saída esperada 1]

[Exemplo 2]
Input: [entrada 2]
Output: [saída esperada 2]

[Exemplo 3]
Input: [entrada 3]
Output: [saída esperada 3]

[Nova entrada]
Input: [entrada nova]
```

### Variante Simplificada:

```
Faça a seguinte tarefa:

Exemplo 1:
[entrada 1] → [saída esperada 1]

Exemplo 2:
[entrada 2] → [saída esperada 2]

Exemplo 3:
[entrada 3] → [saída esperada 3]

Agora processe:
[entrada nova]
```

***

## Exemplos Práticos

### Exemplo 1: Classificação de Sentimentos

```
Classifique o sentimento das frases como Positivo, Negativo ou Neutro.

Exemplo 1:
Frase: "Estou muito feliz com o atendimento, foi excelente!"
Sentimento: Positivo

Exemplo 2:
Frase: "O produto não funcionou como esperado e ainda chegou com defeito."
Sentimento: Negativo

Exemplo 3:
Frase: "Recebi o pedido ontem."
Sentimento: Neutro

Exemplo 4:
Frase: "O serviço é ok, nada excepcional."
Sentimento: Neutro

Agora classifique:
Frase: "Adorei a qualidade, mas a entrega foi lenta."
Sentimento:
```

**Resultado esperado**: `Positivo` (a ênfase está em "adorei")

***

### Exemplo 2: Geração de Email Profissional

```
Gere um email profissional seguindo o padrão dos exemplos abaixo.

Exemplo 1:
Assunto: Reunião de Alinhamento
Contexto: Agendar reunião com cliente
Output:
Assunto: Reunião de Alinhamento

Prezado [Cliente],

Espero que este email o encontre bem. Gostaria de agendar uma reunião para discutirmos os próximos passos do projeto.

Estaria disponível nos seguintes horários:
- Terça, 14h
- Quarta, 15h

Fico no aguardo de sua confirmação.

Atenciosamente,
[Seu nome]

***

Exemplo 2:
Assunto: Atualização de Status
Contexto: Informar progresso do projeto
Output:
Assunto: Atualização de Status

Prezado [Cliente],

Segue abaixo um resumo do progresso até o momento:

✓ Fase 1 concluída (100%)
✓ Fase 2 em andamento (75%)
○ Fase 3 prevista para próxima semana

Qualquer dúvida, estou à disposição.

Atenciosamente,
[Seu nome]

***

Agora gere um email para:
Contexto: Solicitar feedback sobre apresentação realizada
Output:
```

***

### Exemplo 3: Extração de Informações

```
Extraia as informações solicitadas do texto e forneça em formato estruturado.

Exemplo 1:
Texto: "João Silva, 32 anos, trabalha em São Paulo há 5 anos."
Informações extraídas:
Nome: João Silva
Idade: 32
Cidade: São Paulo
Experiência: 5 anos

Exemplo 2:
Texto: "Maria começou sua carreira em 2015 em Belo Horizonte como analista."
Informações extraídas:
Nome: Maria
Cidade: Belo Horizonte
Ano de início: 2015
Cargo: Analista

Exemplo 3:
Texto: "Pedro, 28 anos, é desenvolvedor full-stack e mora no Rio de Janeiro desde 2022."
Informações extraídas:
Nome: Pedro
Idade: 28
Profissão: Desenvolvedor full-stack
Cidade: Rio de Janeiro
Desde: 2022

Agora extraia de:
Texto: "Ana, 26 anos, trabalha como UX designer em Curitiba desde 2021."
Informações extraídas:
```

***

### Exemplo 4: Geração de Código com Padrão Específico

```
Gere uma função JavaScript seguindo o padrão de código dos exemplos.

Exemplo 1:
Tarefa: Validar email
Output:
/**
 * Valida se uma string é um email válido
 * @param {string} email - Email a validar
 * @returns {boolean} true se válido, false caso contrário
 */
function isValidEmail(email) {
  const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return regex.test(email);
}

Exemplo 2:
Tarefa: Capitalizar primeira letra
Output:
/**
 * Capitaliza a primeira letra de uma string
 * @param {string} str - String a capitalizar
 * @returns {string} String capitalizada
 */
function capitalize(str) {
  if (str.length === 0) return str;
  return str[0].toUpperCase() + str.slice(1).toLowerCase();
}

Exemplo 3:
Tarefa: Remover duplicatas de array
Output:
/**
 * Remove elementos duplicados de um array
 * @param {array} arr - Array com possíveis duplicatas
 * @returns {array} Array sem duplicatas
 */
function removeDuplicates(arr) {
  return [...new Set(arr)];
}

Agora gere uma função para:
Tarefa: Verificar se um número é primo
Output:
```

***

## Vantagens

- ✅ **Clareza extrema sobre o formato esperado**: O modelo vê exatamente como deve estruturar as respostas

- ✅ **Respostas mais personalizadas e consistentes**: Todas as saídas seguem o mesmo padrão, tom e estilo

- ✅ **Reduz erros de interpretação**: Exemplos concretos eliminam ambiguidades e alucinações

- ✅ **Adaptação rápida a domínios específicos**: Funciona para linguagem médica, jurídica, técnica, casual, etc.

- ✅ **Sem necessidade de fine-tuning**: Não requer retrainamento do modelo ou grande infraestrutura

- ✅ **Desempenho superior ao zero-shot**: Melhora significativa na qualidade das respostas em tarefas complexas

- ✅ **Requisitos mínimos de dados**: 2-5 bons exemplos geralmente são suficientes

- ✅ **Ideal para automação**: Perfeito para scripts, atendimento ao cliente, geração de documentos, processamento em lote

- ✅ **Altamente flexível**: Pode ser modificado rapidamente para novos casos e contextos

***

## Desvantagens

- ❌ **Maior consumo de tokens**: Cada exemplo adiciona tokens, aumentando custo e tempo de processamento

- ❌ **Requer preparação prévia**: Você precisa ter exemplos relevantes, bem estruturados e sem erros

- ❌ **Qualidade dos exemplos é crítica**: Exemplos ruins, enviesados ou imprecisos degradam muito o resultado

- ❌ **Seleção de exemplos é desafiadora**: Escolher quais exemplos usar é uma habilidade própria

- ❌ **Ordem dos exemplos importa**: A sequência em que você apresenta os exemplos pode afetar os resultados

- ❌ **Sensível a vieses**: Se os exemplos contiverem preconceitos ou padrões indesejados, o modelo reproduz

- ❌ **Manutenção de prompts**: Documentar e versionr bons prompts few-shot adiciona complexidade

- ❌ **Ainda inadequado para tarefas extremamente complexas**: Problemas de raciocínio muito elaborado podem exigir Chain-of-Thought

***

## Casos de Uso Reais

- 📧 **Geração de emails profissionais**: Templates padronizados para diferentes contextos
- 🏷️ **Classificação de dados**: Sentimentos, intenções, categorias subjetivas
- 📝 **Criação de conteúdo**: Artigos, scripts, posts com tom consistente
- 💻 **Geração de código**: Funções ou snippets com padrão específico
- 📊 **Extração de informações**: Estruturação de dados desestruturados
- 🤖 **Chatbots e atendimento**: Respostas padronizadas e profissionais
- 📋 **Preenchimento de formulários**: Respostas estruturadas e validadas
- 🎯 **Tradução com contexto**: Manutenção de tom e estilo na língua alvo

***

## Boas Práticas para Few-Shot Prompting

- 🎯 **Selecione exemplos diversos**: Represente a distribuição real de entradas, incluindo casos comuns e extremos

- 🎯 **Garanta alta qualidade dos exemplos**: Todos devem estar corretos, relevantes e bem estruturados

- 🎯 **Combine níveis de complexidade**: Os exemplos devem estar alinhados com a complexidade esperada da tarefa

- 🎯 **Use formatação consistente**: Estruture todos os exemplos exatamente da mesma forma

- 🎯 **Evite vieses e preconceitos**: Certifique-se de que não há padrões indesejados nos exemplos

- 🎯 **Teste diferentes combinações**: Experimente diferentes números e conjuntos de exemplos

- 🎯 **Documente seus prompts**: Mantenha uma biblioteca dos melhores prompts few-shot que funcionam

- 🎯 **Comece com 2-3 exemplos**: Aumente gradualmente se necessário, não é sempre que 10 exemplos são melhores que 3

***

## Impacto Prático

Estudos mostram que o uso de few-shot learning em **sistemas de automação pode aumentar a precisão em até 40%** e reduzir significativamente erros de interpretação em comparação ao zero-shot.

Para tarefas críticas como atendimento ao cliente ou extração de dados financeiros, a diferença entre zero-shot e few-shot é **frequentemente a diferença entre viável e não-viável**.
