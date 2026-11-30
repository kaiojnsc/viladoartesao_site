# Solicitações de visita

O formulário da página `pages/agendamento.html` envia dados diretamente a um endpoint Formspree quando configurado. O site não inclui backend e não grava dados pessoais em `localStorage`, cookies próprios ou arquivos estáticos.

## Habilitar o envio

O destino definido para as solicitações é o e-mail oficial da Vila, `viladoartesaocgpb@gmail.com`. Os passos 1 a 3 devem ser feitos por alguém da equipe com acesso a essa caixa. Não compartilhe a senha do e-mail nem a do Formspree.

1. Em https://formspree.io, crie uma conta usando o e-mail oficial e confirme o cadastro pelo link recebido.
2. Crie um formulário (por exemplo, "Solicitação de visita") e confira se o destinatário é o e-mail oficial.
3. Copie o endereço do formulário, no formato `https://formspree.io/f/IDENTIFICADOR`, e envie à equipe que mantém o site. Esse endereço é público por natureza.
4. Antes de usar o plano gratuito no site publicado, confirme nos termos ou com o suporte se isso é permitido: a página de planos o descreve como "For testing and development". Consultada em 29 de novembro de 2026, ela informava 50 envios por mês, exibição dos últimos 30 dias no painel e armazenamento até a exclusão. Confira os valores atuais em https://formspree.io/plans.
5. Revise e aprove o [rascunho do aviso de privacidade](rascunho-aviso-privacidade.md) e leve o texto aprovado para `pages/privacidade.html`, com as traduções em `js/i18n/static-catalog.js`.
6. Preencha `formspree_endpoint` em `vila_site/data/agendamento-config.json`.
7. Somente depois da aprovação, altere `privacy_notice_approved` para `true`.
8. No site publicado em HTTPS, faça um envio de teste e confira a validação, a chegada ao e-mail oficial (inclusive na pasta de spam) e a mensagem de confirmação.

Enquanto o endpoint estiver vazio ou o aviso de privacidade não estiver aprovado, os campos e o botão de envio permanecem desabilitados. A página não afirma que recebeu uma solicitação. Após uma resposta HTTP bem-sucedida do Formspree, informa que a solicitação foi recebida, mas que a visita só será confirmada após contato da equipe responsável.

## Campos e validação

Nome, e-mail, telefone com DDD informado pelo visitante, data desejada, quantidade, tipo de visita e concordância com o aviso são necessários para enviar. Observações são opcionais. O telefone deve conter 10 ou 11 dígitos, com DDD e sem código de país; nenhum DDD ou código é presumido. Não existe limite inventado para o tamanho do grupo. A data mínima é o dia corrente no fuso local do navegador.

O telefone recebe máscara visual brasileira para DDD e número nacional. Antes do envio, a máscara é removida; o serviço externo recebe apenas os dígitos informados pela pessoa visitante.

## Privacidade

O formulário solicita dados de contato e contexto para tratar a solicitação. No momento, o endpoint está vazio e o aviso não está aprovado, portanto os campos e o envio permanecem desabilitados e nenhum dado é transmitido. Antes de habilitar a coleta, confirme controlador, base legal, retenção, destinatários e canal para exercício de direitos.
