# Teste Técnico – Users & User Details

## Layout
<img src="layout.png" />

## Objetivo
Desenvolver uma aplicação simples baseada **exatamente no layout fornecido no anexo**, exibindo uma lista de usuários e os detalhes do usuário selecionado.

O foco do teste é avaliar:
- Consumo de API
- Organização de código
- Implementação de UI simples

---

## Layout de referência
O layout do teste é baseado na imagem fornecida no enunciado:

- Coluna esquerda: lista de usuários + filtro por busca local
- Coluna direita: detalhes do usuário selecionado

Não é necessário criar novas telas, fluxos ou funcionalidades além do que aparece na imagem.

---

## Funcionalidades obrigatórias

### 1. Listagem de usuários
- Exibir uma lista de usuários com:
  - Nome
  - Email
- Os dados devem ser carregados a partir da API pública informada abaixo.
- Deve existir um estado simples de **loading** enquanto os dados são carregados. pode ser um spinner ou um texto de carregando...

### 2. Busca
- Campo **"Search by name"**
- Filtrar os usuários pelo campo **name**
- A busca deve funcionar em tempo real (não precisa debounce e nem bater na api para fazer o filtro, depois de buscados na api deve ser filtrado baseado no que já foi buscado).

### 3. Detalhes do usuário
Ao clicar em um usuário da lista, exibir no painel da direita:

- Name  
- Username  
- Email  
- Phone  
- Website  

### 4. Botão Close
- O botão **Close** deve limpar a seleção do usuário e ocultar os detalhes.

---

## API pública

Utilize a API **JSONPlaceholder**:

### Listar usuários
GET `https://jsonplaceholder.typicode.com/users`

### Detalhe do usuário
GET `https://jsonplaceholder.typicode.com/users/:id`

## Tecnologias

Você pode usar **qualquer stack** para desenvolver o teste.

### Exemplos (não obrigatórios):
- Frontend: HTML e Javascript puro, React, Vue, Next.js, etc.

#### como criar um projeto vite

1. Roda o comando de configuração do setup
```
pnpm create vite
```

2. Escolha se o projeto é vue, react (mas pode optar por consumir api usando javascript puro, fica a seu critério)

## Entrega
- Enviar o arquivo `.zip`, pode salvar e levar para casa queira incrementar mais coisas e deixa como portfólio no futuro
- Criar outro README.md ou um arquivo.txt de observações ou decisões técnicas (se houver)
