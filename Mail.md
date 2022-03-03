# Iniciando mail
## :page_facing_up: 1 - Caixa de entrada(Inbox)
### 1. Iniciando com "Abrindo janela de listagem de mail"
> #### **ZC** - Recebe o aviso para abrir a janela do mail
> `ZC_MAIL_WINDOWS`
> _____________________________________________________________________
> #### **CZ** - Faz pedido da lista do mail
> `CZ_MAIL_GET_LIST`
> _____________________________________________________________________
> #### **ZC** - Recebe a listagem dos mail
> `ZC_MAIL_REQ_GET_LIST`
> **read** = `{MailNumber: int,mailList: Array(0)}`
> _____________________________________________________________________
### 2. Ao mudar de tela de Caixa de entrada(Inbox) para Escrever(Write)
> #### **CZ** - Solicitação para redefinir o item de correio e/ou Zeny
> `CZ_MAIL_RESET_ITEM`

## :page_facing_up: 2 - Escrever(Write)
### 1. Adicionando um item no Email
> #### **CZ** - Solicitação para adicionar um item ou Zeny ao e-mail
> `CZ_MAIL_ADD_ITEM`
> **index**, **count**
> _____________________________________________________________________
> #### **ZC** - Notificação sobre o resultado da adição de um item ao e-mail
> `ZC_ACK_MAIL_ADD_ITEM`
> **result** = success(0) OU failure(1)
> _____________________________________________________________________



[BtnSend]: CZ_MAIL_SEND
[BtnSend]: ZC_MAIL_REQ_SEND
[BtnCancel]: CZ_MAIL_RESET_ITEM
[Btn-Inbox]: CZ_MAIL_GET_LIST
[Btn-Inbox]: ZC_MAIL_REQ_GET_LIST


[OpenEmail]: CZ_MAIL_OPEN
[OpenEmail]: ZC_MAIL_REQ_OPEN
[OpenEmail]: CZ_MAIL_GET_LIST
[OpenEmail]: ZC_MAIL_REQ_GET_LIST
[OpenEmail]: ZC_MAIL_RECEIVE

[DeleteEmail]: CZ_MAIL_DELETE CZ_REQ_DELETE_MAIL
[DeleteEmail]: ZC_ACK_MAIL_DELETE ZC_ACK_DELETE_MAIL
[DeleteEmail]: ZC_MAIL_REQ_GET_LIST

[ReturnEmail]: CZ_REQ_MAIL_RETURN
[ReturnEmail]: ZC_MAIL_RECEIVE
[ReturnEmail]: ZC_ACK_MAIL_RETURN
[ReturnEmail]: CZ_MAIL_GET_LIST
[ReturnEmail]: CZ_MAIL_GET_LIST
[ReturnEmail]: ZC_MAIL_REQ_GET_LIST

[GetItemMail]: CZ_MAIL_GET_ITEM
[GetItemMail]: ZC_MAIL_REQ_GET_ITEM



