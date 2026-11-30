# Informações institucionais pendentes para o aviso de privacidade

Atualizado em 29/11/2026.

O único formulário do site é o de solicitação de visita (`vila_site/pages/agendamento.html`). Ele está na interface, mas desativado: o endereço do Formspree está vazio e o aviso de privacidade não foi aprovado. Quando ativado, enviará as solicitações pelo Formspree para o e-mail oficial `viladoartesaocgpb@gmail.com`. O antigo formulário de avaliações foi retirado.

O rascunho do aviso está em [`docs-manutencao/rascunho-aviso-privacidade.md`](docs-manutencao/rascunho-aviso-privacidade.md) e o passo a passo de ativação em [`docs-manutencao/agendamento.md`](docs-manutencao/agendamento.md).

## Já definido

- Serviço de envio: Formspree.
- Destinatário: e-mail oficial da Vila, que também é o canal proposto para pedidos sobre dados pessoais (falta confirmar quem atenderá).

## Pendente de confirmação pela Vila ou pela AMDE

- Pessoa ou instituição responsável pelo tratamento dos dados.
- Base legal do formulário de visita.
- Quem terá acesso às solicitações, no e-mail e no painel do Formspree.
- Prazo de retenção e procedimento de exclusão, no Formspree e na caixa de e-mail.
- Se o plano gratuito do Formspree pode ser usado no site publicado (a página de planos o descreve como "For testing and development").
- Procedimento para atender pedidos de acesso, correção ou exclusão.
- Aprovação formal do texto definitivo.

O aviso também deveria tratar do que o site já faz: os links de WhatsApp dos artesãos no catálogo e os vídeos incorporados do YouTube e do Instagram.

Não altere `privacy_notice_approved` para `true` antes dessas confirmações.

## Planilha de recadastramento

`vila_site/docs/RELAÇÃO DOS RECADASTRADOS VILA DO ARFTESÃO-1.xlsx` continua versionada e dentro da pasta publicada. O `.gitignore` já ignora esse padrão de nome, mas isso não remove um arquivo que já está no Git. Antes de removê-la, a instituição deve copiá-la para um armazenamento restrito. Depois, remova o arquivo com `git rm` e avalie com a instituição se o histórico do Git precisa ser limpo, já que o repositório é público.
