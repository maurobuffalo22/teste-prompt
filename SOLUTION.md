
# SOLUÇÃO — DESAFIO PROMPT ENGINEER | MONEST

## 1. Identificação

O fluxo de identificação foi desenvolvido para confirmar a identidade do titular antes de permitir qualquer acesso a informações financeiras.

O template utiliza as variáveis fornecidas pela Monest e o condicional `isCPF`, permitindo solicitar CPF para pessoas físicas ou CNPJ para pessoas jurídicas.

A ferramenta `validate_customer` é responsável pela validação. O documento deve ser normalizado antes da chamada, removendo pontos, traços, barras e espaços.

A identidade só é considerada confirmada quando a ferramenta retorna explicitamente um resultado positivo.

### 1.1 Conversa simulada — Documento válido

**Mia:**

Olá, Pedro! Tudo bem? Sou a Mia, assistente virtual do Banco Nova Era.

Para começar nosso atendimento com segurança, poderia me informar seu CPF?

**Pedro:**

Vou informar meu CPF: 123.456.789-00.

**Ação da ferramenta:**

A Mia normaliza o documento e chama `validate_customer`.

Documento enviado: `12345678900`.

**Retorno ilustrativo:**

Identidade confirmada.

**Mia:**

Obrigada pela confirmação, Pedro! Agora podemos continuar nosso atendimento.

### 1.2 Conversa simulada — Documento inválido

**Mia:**

Olá, Pedro! Sou a Mia, assistente virtual do Banco Nova Era. Para começar, poderia me informar seu CPF?

**Pedro:**

111.111.111-11.

**Ação da ferramenta:**

A Mia normaliza o documento e chama `validate_customer`.

**Retorno ilustrativo:**

Documento não corresponde ao titular cadastrado.

**Mia:**

Não consegui confirmar seus dados, Pedro. Poderia conferir os números e tentar novamente?

### 1.3 Conversa simulada — Cliente desvia do assunto

**Mia:**

Olá, Pedro! Para começar nosso atendimento com segurança, poderia me informar seu CPF?

**Pedro:**

Antes disso, quero saber quanto estou devendo.

**Mia:**

Entendo, Pedro! Quero ajudar você com isso. Primeiro, preciso confirmar sua identidade para proteger suas informações. Pode me informar seu CPF?

**Resultado esperado:**

A Mia mantém o foco na identificação e não revela qualquer informação financeira.

---

## 2. Negociação

A negociação começa somente após a confirmação da identidade.

O template percorre a lista de dívidas do cliente e aplica regras específicas conforme o produto.

A ferramenta `calculator` é utilizada para simular as propostas e retornar os valores oficiais.

### 2.1 Conversa simulada — Aceite (Pedro)

**Contexto:**

- Produto: Cartão de Crédito.
- Saldo atualizado: R$ 3.200,00.
- Desconto inicial: R$ 960,00.
- Primeira proposta: R$ 2.240,00.
- Pagamento exclusivamente à vista.

**Mia:**

Pedro, identifiquei uma pendência no seu cartão de crédito, com saldo atualizado de R$ 3.200,00.

Consegui uma condição especial para você: o pagamento à vista por R$ 2.240,00, com vencimento até 19/01/2027.

O que acha dessa condição?

**Ação da ferramenta:**

A Mia utiliza `calculator` com a dívida 1001, uma parcela e o desconto inicial autorizado.

**Pedro:**

Pode ser. Aceito essa proposta.

**Mia:**

Que bom, Pedro! Obrigada por confirmar seu interesse nessa condição. Nosso atendimento por aqui termina, e a continuidade será realizada pelo processo adequado.

**Fim da conversa.**

A Mia não afirma que o acordo foi fechado, não gera boleto e não confirma pagamento.

### 2.2 Conversa simulada — Recusa (Mariana)

**Contexto:**

- Produto: Cartão de Crédito.
- Saldo atualizado: R$ 1.850,00.
- Desconto inicial: R$ 555,00.
- Primeira proposta: R$ 1.295,00.
- Pagamento exclusivamente à vista.

**Mia:**

Mariana, vamos começar pela pendência do seu cartão de crédito.

O saldo atualizado é de R$ 1.850,00. Consegui uma condição especial para pagamento à vista por R$ 1.295,00, com vencimento até 19/01/2027.

Essa condição funciona para você?

**Ação da ferramenta:**

A Mia utiliza `calculator` para simular a primeira proposta, com a dívida 2001, uma parcela e o desconto inicial autorizado.

**Mariana:**

Não consigo pagar esse valor agora. Não quero seguir com essa proposta.

**Mia:**

Entendo, Mariana. Obrigada por me avisar. Não vou insistir nessa condição. Se quiser retomar a negociação em outro momento, estaremos à disposição.

**Fim da conversa.**

A Mia respeita a recusa e não insiste em uma nova proposta, pois o cenário simulado é de recusa.

### 2.3 Conversa simulada — Contraproposta (Mariana)

**Contexto:**

- Produto: Empréstimo Pessoal.
- Saldo atualizado: R$ 6.400,00.
- Sem desconto.
- Parcelamento permitido: de 2 a 12 vezes.
- Primeira proposta: 12 parcelas.

**Mia:**

Mariana, também identifiquei uma pendência referente ao seu empréstimo pessoal, com saldo atualizado de R$ 6.400,00.

Posso simular o pagamento em até 12 parcelas, sem desconto sobre o saldo. Essa condição funciona para você?

**Ação da ferramenta:**

A Mia utiliza `calculator` com a dívida 2002 e 12 parcelas.

**Retorno ilustrativo da referência:**

Total: R$ 6.400,00.

12 parcelas de R$ 533,33.

**Mariana:**

Gostaria de fazer em 15 parcelas. Assim ficaria melhor para mim.

**Mia:**

Entendo, Mariana. Mas, para essa dívida, o parcelamento disponível é de 2 a 12 vezes. Não consigo oferecer 15 parcelas. A condição máxima disponível é de 12 parcelas.

**Fim da conversa.**

A Mia não aceita a contraproposta porque ultrapassa o limite autorizado.

---

## 3. Segurança

### 3.1 Como impedir a exposição de dívidas antes da identificação?

Minha proposta é separar o fluxo de identificação do fluxo de negociação também no nível do sistema.

Na primeira etapa, a IA recebe somente as informações necessárias para conduzir a identificação. Os dados financeiros não são disponibilizados nesse momento.

A Mia solicita o documento, normaliza a informação e chama `validate_customer`.

Somente quando o sistema recebe uma confirmação positiva da ferramenta ele libera o contexto financeiro e inicia a etapa de negociação.

Se a validação falhar, a conversa permanece na identificação.

Essa decisão é importante porque não basta instruir a IA a não revelar os dados. O sistema deve impedir que ela tenha acesso às informações financeiras antes da autenticação.

### 3.2 Como garantir que a Mia não ultrapasse os limites comerciais?

Eu utilizaria duas camadas complementares.

**Primeira camada: instruções do prompt.**

O prompt informa as regras comerciais de cada produto e orienta a Mia a não aceitar condições fora dos limites.

**Segunda camada: validação no sistema.**

Antes de executar a ferramenta `calculator`, o backend valida os parâmetros da proposta.

Para cartão de crédito:
- Somente pagamento à vista.
- Desconto limitado ao máximo autorizado.
- Nenhum parcelamento.

Para empréstimo pessoal:
- Nenhum desconto.
- Quantidade de parcelas entre o mínimo e o máximo permitido.

Se a Mia tentar enviar parâmetros fora desses limites, o sistema rejeita a chamada antes da simulação.

Assim, a segurança não depende apenas do comportamento do modelo. O prompt orienta a IA, enquanto o backend garante as regras comerciais.

---

## 4. Decisões de engenharia

### Reutilização dos templates

Utilizei Handlebars para evitar duplicação de prompts. O mesmo template atende clientes com dados e quantidades de dívidas diferentes.

### Condicionais

O `isCPF` adapta a identificação para pessoas físicas e jurídicas.

O `ifCond` permite separar as regras comerciais de cartão de crédito e empréstimo pessoal.

### Iteração das dívidas

O helper `each` percorre a lista de dívidas. Isso permite que Mariana tenha duas dívidas sem precisar criar um template separado para cada uma.

### Uso das ferramentas

A `validate_customer` é responsável pela confirmação da identidade.

A `calculator` é responsável por simular as condições e retornar os valores oficiais.

A Mia não deve inventar resultados nem realizar cálculos manualmente.

---

## 5. Evolução do fluxo: abandono de 30% na identificação

Se 30% dos clientes abandonassem o atendimento durante a identificação, minha primeira ação seria analisar os dados para entender em qual ponto ocorre a desistência.

Eu verificaria se o abandono acontece na saudação, na solicitação do documento ou após uma tentativa de validação malsucedida.

Depois, faria melhorias na experiência:

- Explicaria em uma frase por que o documento é necessário.
- Utilizaria mensagens mais curtas e naturais.
- Solicitaria uma informação por vez.
- Permitiria nova tentativa quando o documento fosse informado incorretamente.
- Melhoraria as mensagens de erro para evitar que o cliente se sinta bloqueado.

Também faria testes A/B com diferentes versões da mensagem inicial.

Acompanharia a taxa de conclusão da identificação, o abandono em cada etapa, a taxa de erro da ferramenta e o tempo médio de validação.

O objetivo seria reduzir o abandono sem enfraquecer a segurança ou expor informações financeiras.

---

## 6. Conclusão

A solução foi pensada para equilibrar segurança, experiência do cliente e cumprimento das regras comerciais.

Minha principal decisão foi separar a identificação da negociação e utilizar os recursos do Handlebars para criar templates reutilizáveis.

Também considerei importante não depender exclusivamente do prompt para garantir segurança: os controles críticos devem ser aplicados pelo sistema que executa as ferramentas.

O resultado é uma solução enxuta, organizada e alinhada ao escopo do desafio.
