# Vila do Artesão

Site institucional estático da Vila do Artesão, em Campina Grande, Paraíba. Feito com HTML, CSS, JavaScript ES modules e arquivos JSON, sem backend, etapa de build ou instalação de pacotes.

Os guias de manutenção ficam fora desta pasta, em [`../docs-manutencao/`](../docs-manutencao/README.md).

## Visualizar localmente

Os módulos carregam JSON com `fetch()`, que o navegador bloqueia em páginas abertas como `file://`. Use um servidor estático dentro desta pasta:

```bash
python3 -m http.server 8765
```

Depois abra `http://localhost:8765`.

## Estrutura

| Caminho | Conteúdo |
|---|---|
| `index.html` | Página inicial. |
| `pages/` | Páginas internas. `calendario`, `contato`, `historias` e `experiencias` apenas redirecionam. |
| `assets/imagens_viladoartesao/` | Fotografias da Vila. Os arquivos `.HEIC` não são exibidos pelos navegadores e não são usados nas páginas. |
| `assets/logos/`, `assets/mascote/` | Marcas institucionais e o mascote Lino. |
| `css/` | Estilos globais, componentes, animações, acessibilidade e estilos por página. |
| `js/` | Inicialização, cabeçalho e rodapé compartilhados, traduções e módulos das páginas. |
| `data/` | Conteúdo em JSON: artesãos, eventos, mídia, FAQ, vídeos e configuração do formulário. É público. |
| `docs/` | Contém apenas a planilha de recadastramento, que precisa sair da pasta publicada. |
| `favicon.svg`, `robots.txt`, `sitemap.xml` | Arquivos auxiliares de publicação. |

## Atualizar conteúdo

- **Artesãos:** `data/artesaos.json`. Veja [`artesaos.md`](../docs-manutencao/artesaos.md).
- **Eventos:** `data/eventos.json`. Só aparecem eventos confirmados, com nome, data e descrição. Veja [`calendario.md`](../docs-manutencao/calendario.md).
- **Na mídia e vídeos:** `data/midia.json` e `data/avaliacoes.json`. Veja [`midia.md`](../docs-manutencao/midia.md).
- **Perguntas frequentes:** `data/faq.json`. Veja [`faq.md`](../docs-manutencao/faq.md).
- **Sobre a Vila:** texto em `pages/sobre.html`; as traduções ficam em `js/i18n/static-catalog.js`.
- **Horário e endereço:** `js/site-config.js`.
- **E-mail oficial:** `js/components.js` (rodapé) e `pages/visite.html`. Veja [`contato.md`](../docs-manutencao/contato.md).
- **Formulário de visita:** `data/agendamento-config.json`. Veja [`agendamento.md`](../docs-manutencao/agendamento.md).
- **Traduções:** veja [`i18n.md`](../docs-manutencao/i18n.md).

Não publique contatos, imagens, biografias, eventos ou horários sem autorização ou confirmação. Tudo o que está nesta pasta pode ser baixado por qualquer pessoa.

## Formulário e serviços externos

O único formulário do site é o de solicitação de visita. Ele permanece desativado até que `formspree_endpoint` seja preenchido e `privacy_notice_approved` seja `true`. Quando ativado, envia os dados pelo Formspree para o e-mail oficial da Vila. Não há WhatsApp institucional publicado, porque o número oficial ainda não foi informado.

Não coloque chaves privadas, tokens ou senhas em arquivos do site.

## Publicação

O site ainda não está publicado no GitHub Pages (conferido em 29/11/2026). Como os arquivos ficam em `vila_site/`, e não na raiz do repositório, leia [`publicacao-github-pages.md`](../docs-manutencao/publicacao-github-pages.md) antes de ativar.

## Verificação antes de publicar

- Abra todas as páginas e confira o console e a aba Network, sem erros 404.
- Teste o menu, o seletor de idioma, os segmentos, a busca e os filtros do catálogo.
- Confira os links de Instagram, Google Maps, e-mail e vídeos.
- Teste em celular e computador e navegue também pelo teclado.
- Teste o formulário somente depois de configurado, no endereço HTTPS publicado.
