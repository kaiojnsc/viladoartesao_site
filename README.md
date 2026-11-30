# Vila do Artesão — site institucional

Site estático do projeto de extensão universitária da UNIFACISA, em parceria com a Vila do Artesão e a Casa do Empreendedor. O site fica em `vila_site/`; os guias de manutenção ficam em `docs-manutencao/`, fora da pasta publicada.

## Páginas

- `vila_site/index.html` — página inicial: apresentação, segmentos, galeria, vídeos e localização.
- `vila_site/pages/sobre.html` — história, inclusão produtiva, revitalização, visitação, galeria e fontes.
- `vila_site/pages/artesaos.html` — segmentos e catálogo de artesãos.
- `vila_site/pages/visite.html` — horário, localização, programação confirmada, Instagram e e-mail oficial. É o destino do link "Contato" do menu.
- `vila_site/pages/agendamento.html` — formulário de solicitação de visita (desativado até a configuração; veja abaixo).
- `vila_site/pages/privacidade.html` — aviso de privacidade provisório do formulário de visita.
- `vila_site/pages/midia.html` — reportagens, vídeos, Reels e depoimentos.
- `vila_site/pages/avaliacoes.html` — vídeos da Vila.
- `vila_site/pages/faq.html`, `vila_site/pages/mapa.html` e `vila_site/pages/roteiros.html` — perguntas frequentes, localização e orientações para a visita.

As páginas antigas `calendario.html` e `contato.html` redirecionam para `visite.html`; `historias.html` e `experiencias.html` redirecionam para `midia.html`.

## Manutenção

- Horário e endereço: `vila_site/js/site-config.js`.
- E-mail oficial (`viladoartesaocgpb@gmail.com`): rodapé em `vila_site/js/components.js` e página `vila_site/pages/visite.html`.
- Catálogo: `vila_site/data/artesaos.json`. Programação: `vila_site/data/eventos.json`.
- Traduções em inglês e espanhol: `vila_site/js/i18n/`.
- Formulário de visita: envio pelo Formspree para o e-mail oficial, ainda desativado. Veja `docs-manutencao/agendamento.md`.
- Pendências abertas: `PENDENCIAS_PRIVACIDADE.md`, `Pendências de informações que foram removidas do site.md` e `relatorio-pendencias-vila-do-artesao.md`.
- A planilha de recadastramento (`vila_site/docs/`) ainda está versionada e precisa ir para um armazenamento institucional restrito antes de ser removida.

Para testar, sirva `vila_site/` com um servidor estático, por exemplo `python3 -m http.server 8765 --directory vila_site`, e abra `http://localhost:8765`.
