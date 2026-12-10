# Entregável 5 – Semana 12
## React Router e SPA

Projeto simples feito com React, Vite, React Router e Tailwind CSS.

### Páginas e rotas

- `/` – página Home.
- `/listagem` – mostra os itens disponíveis.
- `/item/:id` – mostra os detalhes de um item usando o parâmetro da URL.
- As páginas usam um layout com menu e rodapé compartilhados.

### O que foi usado

- `BrowserRouter` para ativar o roteamento.
- `Routes` e `Route` para configurar os caminhos.
- `NavLink` para destacar o link da página atual.
- `Outlet` para mostrar as páginas dentro do layout.
- `useParams` para ler o ID que vem na URL.

### Como executar

1. Instale o Node.js.
2. Abra a pasta do projeto no VS Code.
3. Abra o terminal dentro da pasta.
4. Execute `npm install`.
5. Execute `npm run dev`.
6. Abra no navegador o endereço mostrado no terminal.

### Reflexão

**Qual a diferença entre o roteamento tradicional do HTML e o roteamento de uma SPA com React Router?**

No roteamento tradicional, ao mudar de página o navegador solicita outro arquivo HTML ao servidor e recarrega a página. Em uma SPA com React Router, a aplicação continua aberta e troca o conteúdo mostrado conforme a rota, sem recarregar a página inteira.

### Observação

O projeto foi feito para estudo e demonstra três rotas principais: Home, Listagem e Detalhes.
