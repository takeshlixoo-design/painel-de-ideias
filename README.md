# Painel de Ideias

Projeto feito com React e Vite. A página permite cadastrar ideias, marcar as que foram concluídas, excluir itens e filtrar a lista.

## Funcionalidades

- Adicionar uma ideia pelo campo de texto.
- Impedir o envio quando o campo estiver vazio.
- Marcar e desmarcar ideias como concluídas.
- Excluir ideias da lista.
- Filtrar entre todas, pendentes e concluídas.
- Acompanhar os totais de cada situação.

## Tecnologias

- React 18
- Vite
- JavaScript
- CSS

## Como executar

É necessário ter o Node.js instalado.

1. Abra o terminal na pasta `painel-de-ideias`.
2. Instale as dependências com `npm install`.
3. Inicie o projeto com `npm run dev`.
4. Acesse o endereço mostrado no terminal. Normalmente é `http://localhost:5173`.

Para gerar a versão de produção, execute `npm run build`.

## Como o código funciona

A lista fica no estado `ideas`. Cada ideia tem um identificador, o texto e um valor (`done`) que indica se ela foi concluída.

O campo de cadastro é controlado pelo estado `newIdea`. Antes de adicionar uma ideia, o código usa `trim()` para verificar se existe texto além de espaços.

A função `toggleIdea` usa `map()` para atualizar o item marcado. A função `removeIdea` usa `filter()` para criar uma lista sem o item escolhido.

Os números exibidos no final da página são calculados a partir da própria lista. O filtro também é aplicado sobre `ideas`, sem criar uma segunda lista.

As ideias ficam apenas no estado do React. Por isso, ao atualizar a página, a lista começa vazia novamente.

obs: eu já tinha feito esse projeto a alguns messes atrás, mas eu tinha deixado como privado, corrigi esse erro e dei mais alguns ajustes no projeto
