
# Desafio Técnico — Prompt Engineer | Monest

## Projeto

Solução para o desafio de Prompt Engineer da Monest, com desenvolvimento dos templates de identificação e negociação da Mia, assistente virtual do Banco Nova Era.

## Objetivo

Criar templates reutilizáveis com Handlebars para:

- Confirmar a identidade do titular antes de apresentar informações financeiras.
- Adaptar a identificação para CPF ou CNPJ.
- Apresentar as dívidas e as primeiras propostas de negociação.
- Respeitar as regras comerciais de cada produto.
- Tratar diferentes respostas dos clientes com uma comunicação natural e segura.

## Tecnologias

- JavaScript
- Node.js
- Handlebars
- JSON

## Estrutura do projeto

```text
teste-prompt/
├── contextos/
│   ├── devedor_1.json
│   └── devedor_2.json
├── src/
│   ├── prompt.js
│   └── prompt_pronto.txt
├── README.md
├── REFERENCIA.md
└── SOLUTION.md
```

## Como executar

Instale o Handlebars, caso ainda não esteja disponível no projeto:

```bash
npm install handlebars
```

Execute o arquivo principal:

```bash
node src/prompt.js
```

O script lê os contextos oficiais de Pedro e Mariana, renderiza os templates e gera o arquivo `src/prompt_pronto.txt`.

## Organização da solução

### Identificação

O template utiliza `isCPF` para solicitar CPF ou CNPJ e orienta o uso da ferramenta `validate_customer`.

A identidade só é considerada confirmada após o retorno positivo da ferramenta.

### Negociação

O template percorre as dívidas com o helper `each` e utiliza `ifCond` para aplicar regras específicas a cada produto.

A ferramenta `calculator` deve ser utilizada para simular as propostas e retornar os valores oficiais.

### Segurança

A solução propõe separar o acesso aos dados financeiros da etapa de identificação e validar os limites comerciais no backend antes da execução das ferramentas.

## Documentação

- `REFERENCIA.md`: material oficial fornecido pela Monest.
- `SOLUTION.md`: templates, conversas simuladas, decisões de engenharia e respostas às questões de segurança.
- `src/prompt_pronto.txt`: resultado da renderização dos templates.

## Escopo

O projeto contempla os templates, sua renderização e as simulações solicitadas no desafio.

Não implementa integração real com as ferramentas, fechamento de acordos, geração de boletos ou confirmação de pagamentos.
