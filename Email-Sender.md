Para configurar/alterar o email para envio de contato pela página, siga os passos abaixo:

Requisitos:
- O email deve ser do Gmail

1 - Ative o acesso a aplicativos menos seguros na conta do email, acessando o link:
https://myaccount.google.com/lesssecureapps?pli=1

2 - Acesse a conta do Heroku, selecione o aplicativo em que o projeto está rodando e abra a aba configurações (Settings).

3 - No item Config Variables clique em "Reveal Config Vars"

4 - Altere as variáveis GMAIL_USER e GMAIL_PASSWORD para as credencias da conta Gmail.

5 - Teste na página e verifique se está enviando corretamente os emails.