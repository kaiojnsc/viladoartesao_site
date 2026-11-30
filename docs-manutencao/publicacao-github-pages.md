# Publicação no GitHub Pages

Situação em 29/11/2026: o GitHub Pages não está ativo nos repositórios `kaiojnsc/viladoartesao_site` e `thayslancosta/viladoartesao_site`, e nenhum domínio foi informado.

O projeto não usa build. O ponto de atenção é a estrutura: o site fica em `vila_site/`, mas a opção **Deploy from a branch** só publica a raiz (`/(root)`) ou a pasta `/docs`. Escolha uma das alternativas:

1. **GitHub Actions (recomendado):** em **Settings → Pages → Source**, escolha **GitHub Actions** e crie um workflow que publique a pasta `vila_site/` (ações `actions/upload-pages-artifact` com `path: vila_site` e `actions/deploy-pages`). A estrutura do repositório não muda.
2. **Mover o site para a raiz:** mova o conteúdo de `vila_site/` para a raiz da `main` e publique `main` em `/(root)`. Isso exige atualizar os caminhos citados nos guias.

Antes de publicar, retire a planilha de recadastramento de `vila_site/docs/` (veja `../PENDENCIAS_PRIVACIDADE.md`); caso contrário ela ficará acessível pelo endereço do site.

## Conferir a publicação

O endereço de um repositório de projeto costuma ser `https://USUARIO.github.io/REPOSITORIO/`; não use esse exemplo como endereço real. Confira pelo menos:

- a página inicial e as páginas internas, por exemplo `pages/artesaos.html`;
- os arquivos de `data/`, uma imagem, um CSS, um JavaScript e `favicon.svg`;
- menu, rodapé, seletor de idioma, segmentos e busca do catálogo, links externos e e-mail;
- console e aba Network, sem erros 404 nos recursos do site.

Caminhos locais iniciados por `/` apontam para a raiz do domínio e quebram em páginas de projeto; mantenha os caminhos relativos.

O formulário de visita só funcionará depois de configurado (veja [`agendamento.md`](agendamento.md)). Teste-o no endereço HTTPS publicado.

## Atualizações

Depois de ativado, cada envio para `main` publica o site novamente. Aguarde o término da implantação e recarregue sem cache.

O `sitemap.xml` não deve receber domínio de exemplo. Preencha URLs absolutas apenas depois de confirmar o endereço final; veja [`seo.md`](seo.md).
