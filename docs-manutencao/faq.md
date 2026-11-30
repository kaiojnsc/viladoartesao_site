# Perguntas frequentes

As perguntas ficam em `data/faq.json`; a página `pages/faq.html` agrupa os registros por categoria e oferece busca instantânea.

Cada registro contém:

- `id`: identificador único em letras minúsculas, números e hífens.
- `pergunta`, `categoria` e `resposta`: textos exibidos no acordeão.
- `link`: opcional; um texto e uma URL HTTPS ou um caminho para uma página interna.

O antigo campo `provisoria` não é mais usado: publique apenas respostas confirmadas. Não publique horários, preços, serviços ou localização de chalés sem confirmação. Ao alterar textos, atualize as traduções em `js/i18n/dynamic-catalog.js`.

O acordeão usa os elementos nativos `details` e `summary`, com suporte a teclado e tecnologia assistiva.
