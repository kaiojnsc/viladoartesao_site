# Estrutura do projeto

O site é estático: o navegador carrega HTML, CSS, módulos JavaScript e arquivos JSON. Não existe servidor próprio nem banco de dados. Como os módulos carregam JSON com `fetch()`, teste em um servidor HTTP estático; abrir as páginas por `file://` pode ser bloqueado.

```text
vila_site/
  index.html                 Página inicial
  pages/                     Páginas internas; calendario, contato, historias e experiencias redirecionam
  assets/
    imagens_viladoartesao/   Fotografias da Vila (os .HEIC não são usados nas páginas)
    logos/                   Marcas institucionais
    mascote/                 Lino, o mascote
  css/
    reset.css, variables.css, global.css, components.css, responsive.css
    animations.css, carousel.css, accessibility.css
    pages/                   Estilos específicos das páginas
  js/
    main.js                  Inicialização
    components.js            Cabeçalho e rodapé compartilhados (inclui o e-mail oficial)
    site-config.js           Endereço e horário de funcionamento
    navigation.js            Menu responsivo
    i18n.js, i18n/           Seletor de idioma e traduções
    artisans.js              Segmentos, catálogo, busca e filtros
    events.js                Programação confirmada em Visite a Vila
    media.js                 Na mídia
    reviews.js               Vídeos da Vila
    faq.js                   Perguntas frequentes
    booking.js               Formulário de solicitação de visita
    carousel.js              Galerias de fotos
    reveal.js, image-fade.js, skeleton.js   Animações e estados de carregamento
    forms.js, filters.js, search.js         Arquivos reservados, vazios e não carregados
  data/                      artesaos, eventos, midia, faq, avaliacoes e agendamento-config
  docs/                      Somente a planilha de recadastramento, que precisa sair daqui
docs-manutencao/             Estes guias (fora da pasta publicada)
```

## Como manter

- Preserve os nomes dos arquivos e a estrutura JSON esperada pelos módulos.
- Use caminhos relativos. Caminhos iniciados por `/` quebram em páginas de projeto do GitHub Pages.
- Coloque fotografias autorizadas em `assets/imagens_viladoartesao/`, em JPEG, PNG ou WebP, com texto alternativo objetivo.
- Valide o JSON antes de salvar; vírgulas finais não são permitidas.
- Depois de editar, abra a página em um servidor local e confira o console do navegador.
- O cabeçalho e o rodapé são gerados por `js/components.js`; não replique a marcação nas páginas.
- Ao incluir texto novo, acrescente as traduções em `js/i18n/` (veja [`i18n.md`](i18n.md)).

Tudo o que está em `vila_site/` é público. Não guarde segredos nem informações sem autorização de divulgação.
