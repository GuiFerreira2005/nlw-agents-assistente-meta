# Assistente de Meta — NLW Agents

Aplicação web que usa a API do Gemini para responder perguntas sobre
estratégias, builds e dicas de Valorant, League of Legends e CS:GO.

Projeto desenvolvido durante a imersão **NLW Agents**, da **Rocketseat**.
As anotações de aula da imersão estão em
[`docs/anotacoes-da-imersao.md`](docs/anotacoes-da-imersao.md).

![Assistente de Meta](docs/screenshot.png)

## Como funciona

1. Você informa a sua própria chave da API do Gemini (ela não fica salva
   no código nem é enviada para nenhum servidor além do Google).
2. Escolhe o jogo e escreve a pergunta.
3. O JavaScript monta um prompt estruturado — com regras para não inventar
   itens fora do patch atual — e chama o modelo `gemini-2.0-flash`,
   com busca do Google ativada.
4. A resposta, em Markdown, é convertida para HTML com Showdown e
   exibida na página.

## Stack

- HTML, CSS e JavaScript puro (sem framework e sem build)
- API do Gemini (`gemini-2.0-flash`) via `fetch`
- Showdown (Markdown → HTML) via CDN
- Fundo em gradiente CSS e logo tipográfico/SVG inline (sem imagens externas)

## Como rodar

Abra o `index.html` no navegador e informe uma chave válida da API do
Gemini. Não é necessário instalar nada.

## O que aprendi

- Estruturar prompts com especialidade, tarefa, regras e formato de saída
- Consumir uma API de LLM direto do front-end com `fetch`
- Manipulação do DOM e estados de carregamento/erro em JavaScript
