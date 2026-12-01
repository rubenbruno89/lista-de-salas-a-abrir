# 🏫 Lista de Salas a Abrir

Página web simples para montar a lista de salas agendadas que precisam ser abertas, com **data do agendamento**, **horário de início** e **horário de término**. A lista pode ser **impressa** ou salva em **PDF** com um clique.

Feito em um único arquivo HTML, sem dependências, sem instalação e sem servidor.

🔗 **Acesse online:** [rubenbruno89.github.io/lista-de-salas-a-abrir](https://rubenbruno89.github.io/lista-de-salas-a-abrir/)

## ✨ Funcionalidades

- Cadastro de sala, data, início, término e observação (opcional)
- Validação: o horário de término deve ser posterior ao de início
- Ordenação automática por data, horário e número da sala
- Filtro por data
- Remoção individual de salas e limpeza total da lista
- Impressão otimizada: sem formulário e botões, com data/hora de geração e total de salas
- Exportação para PDF pelo diálogo de impressão do navegador
- Tema claro e escuro automático
- Layout responsivo (computador e celular)
- Lista salva no próprio navegador (`localStorage`)

## 🚀 Como usar

1. Acesse a [versão online](https://rubenbruno89.github.io/lista-de-salas-a-abrir/) ou baixe o arquivo `index.html` (ou clone este repositório).
2. Se baixou o arquivo, abra-o em qualquer navegador moderno (Chrome, Edge, Firefox, Safari).
3. Preencha os campos e clique em **Adicionar sala**.
4. Use **Filtrar por data** se quiser listar apenas um dia.
5. Clique em **Imprimir / salvar PDF**.

### Gerando o PDF

Na janela de impressão, escolha **Salvar como PDF** como destino e confirme. Se necessário, ajuste a orientação (retrato ou paisagem) e as margens.

## 🌐 Publicando no GitHub Pages

1. Renomeie o arquivo para `index.html` na raiz do repositório.
2. Vá em **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**, escolha a branch `main` e a pasta `/ (root)`.
4. Salve. O site ficará disponível em https://rubenbruno89.github.io/lista-de-salas-a-abrir/.

## 🗂️ Estrutura

```
.
├── index.html   # aplicação completa (HTML + CSS + JavaScript)
└── README.md
```

## 💾 Sobre os dados

Os dados ficam salvos apenas no navegador de quem usa (`localStorage`). Isso significa que:

- a lista **não é enviada** a nenhum servidor;
- a lista **não é compartilhada** entre computadores ou pessoas;
- limpar os dados do navegador apaga a lista.

Para guardar um registro, gere o PDF.

## 🛠️ Personalização

Todo o código está em um único arquivo. Para adaptar:

- **Cores:** altere as variáveis CSS no bloco `:root` (`--ac`, `--bg`, `--card` etc.).
- **Título e campos:** edite o HTML e a função `render()` no `<script>`.
- **Impressão:** ajuste as regras dentro de `@media print`.

## 🧰 Tecnologias

HTML5, CSS3 e JavaScript puro (vanilla). Sem frameworks e sem bibliotecas externas.

## 📄 Licença

Distribuído sob a licença MIT. Sinta-se à vontade para usar, copiar e modificar.
