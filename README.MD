# Quicklist - Lista de Compras da Semana

Uma aplicação web simples e interativa para gerir a sua lista de compras, permitindo adicionar, marcar e remover itens de forma dinâmica.

## 🚀 Funcionalidades

* **Adicionar Itens:** Adicione novos produtos à sua lista de compras facilmente.
* **Validação de Formulário:** Alerta visual (borda vermelha e mensagem) caso o utilizador tente adicionar um item com o campo vazio.
* **Remover Itens:** Elimine itens da lista clicando no ícone da lixeira.
* **Feedback Visual de Remoção:** Exibição de um banner de aviso na parte inferior sempre que um item é removido, informando o nome do item apagado.
* **Checkboxes Customizadas:** Opção para marcar os itens já recolhidos/comprados com um design personalizado.
* **Formatação Automática:** A primeira letra de cada novo item inserido é capitalizada automaticamente através de JavaScript.

## 🛠️ Tecnologias Utilizadas

* **HTML5:** Estruturação semântica da página.
* **CSS3:** * Estrutura modular e organizada (separação em ficheiros como `global.css`, `main.css` e subpastas para o formulário).
  * Utilização de variáveis CSS (Custom Properties) para manter a consistência da paleta de cores (`--color-brand`, `--color-danger`, etc.) e tipografia.
* **JavaScript (Vanilla):** * Manipulação dinâmica do DOM para criar e remover elementos da lista.
  * Gestão de eventos (`addEventListener` e `onsubmit`).
  * Extensão do `String.prototype` para criar um método `capitalize()`.

## 📁 Estrutura de Ficheiros

* `index.html`: Ficheiro principal contendo a estrutura da interface.
* `script.js`: O motor da aplicação com toda a lógica de interação.
* `styles/`: Diretório com a estilização modular do projeto (incluindo botões, inputs, listas e variáveis globais).
* `assets/`: Diretório com os recursos visuais em SVG (logótipo, ícones de aviso, lixeira, etc.).

## 💻 Como Executar o Projeto

1. Faça o clone do repositório para a sua máquina local ou descarregue o código-fonte.
2. Navegue até à pasta raiz do projeto (`quicklist`).
3. Abra o ficheiro `index.html` no seu navegador web (browser) preferido.
4. Comece a adicionar os itens para a sua semana!

---
*Projeto desenvolvido para aprimorar as bases de desenvolvimento web frontend, com foco em manipulação do DOM e organização modular de CSS.*