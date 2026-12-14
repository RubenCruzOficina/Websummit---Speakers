# Web Summit Speakers

## Sobre o Projeto

Este projeto consiste numa demonstração de uma página de oradores do Web Summit, desenvolvida com **HTML, CSS e JavaScript**.

O objetivo é apresentar uma lista dinâmica de oradores, permitindo ao utilizador pesquisar por nome e filtrar os resultados por área temática, sem necessidade de recarregar a página.

Os dados utilizados são fictícios e encontram-se armazenados num array JavaScript.

## Funcionalidades

- **Listagem de oradores:** apresentação dos oradores através de cartões dinâmicos.
- **Pesquisa por nome:** permite procurar oradores pelo nome, sem distinguir maiúsculas de minúsculas.
- **Filtro por área temática:** permite selecionar uma área específica.
- **Combinação de filtros:** permite utilizar a pesquisa e o filtro de tema em simultâneo.
- **Contador de resultados:** apresenta o número de oradores encontrados.
- **Limpar filtros:** permite repor a pesquisa e apresentar novamente todos os oradores.
- **Mensagem sem resultados:** informa quando não existem oradores correspondentes à pesquisa.

## Tecnologias Utilizadas

| Tecnologia | Utilização |
|---|---|
| HTML5 | Estrutura da página |
| CSS3 | Estilização e apresentação responsiva |
| JavaScript | Pesquisa, filtros e criação dinâmica dos cartões |

## Estrutura do Projeto

```text
websummit-speakers/
│
├── oradores.html
│
├── css/
│   └── style.css
│
├── js/
│   └── oradores.js
│
└── README.md
```

## Como Executar

1. Descarregar ou clonar este repositório.
2. Abrir a pasta do projeto no Visual Studio Code.
3. Verificar se os ficheiros estão organizados nas pastas corretas.
4. Abrir o ficheiro `oradores.html` num navegador.
5. Utilizar a pesquisa e os filtros para testar as funcionalidades.

Também é possível executar o projeto através da extensão **Live Server** do Visual Studio Code.

## Funcionamento do JavaScript

O JavaScript é responsável por controlar os dados e atualizar a página.

São utilizadas várias funções e métodos:

- `forEach()`: percorre os oradores.
- `map()`: cria novos arrays a partir dos dados existentes.
- `filter()`: seleciona os oradores de acordo com os filtros.
- `createElement()`: cria os elementos HTML dinamicamente.
- `textContent`: define o texto dos elementos.
- `addEventListener()`: deteta alterações nos campos e cliques nos botões.
- `Set`: permite identificar áreas temáticas sem duplicados.

## Testes Realizados

Foram definidos os seguintes testes para verificar o funcionamento da aplicação:

| Pesquisa | Área temática | Resultados esperados |
|---|---|---|
| Vazia | Todas | 4 resultados |
| ANA | Todas | 1 resultado |
| Vazia | IA | 2 resultados |
| ana | Web | 0 resultados |
| xyz | Todas | 0 resultados |
| Limpar filtros | Todas | 4 resultados |

## Melhorias Futuras

Numa próxima versão, poderão ser implementadas algumas melhorias:

- Pesquisa também pelo nome da empresa.
- Pesquisa sem distinguir acentos.
- Obtenção de dados através de uma API.
- Ligação a uma base de dados Supabase.
- Melhorias na apresentação visual dos cartões.

## Recursos

- [MDN – Arrays](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [MDN – Document Object Model (DOM)](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)
- [JavaScript.info – Array Methods](https://javascript.info/array-methods)

## Autor

Projeto desenvolvido no âmbito de um exercício prático de desenvolvimento Web, relacionado com o microsite do **Web Summit**.

**Tecnologias:** HTML5, CSS3 e JavaScript.
