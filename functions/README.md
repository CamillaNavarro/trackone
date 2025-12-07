# functions/README.md

# TrackOne - Funções Avançadas

Este arquivo serve como um guia para documentar opções avançadas para lembretes automáticos via WhatsApp utilizando Cloud Functions e Twilio.

## Lembretes Automáticos via WhatsApp

### Visão Geral

A integração de lembretes automáticos via WhatsApp pode ser realizada utilizando o Firebase Cloud Functions em conjunto com a API do Twilio. Isso permitirá que o aplicativo TrackOne envie mensagens de cobrança automaticamente para os devedores em datas específicas.

### Passos para Implementação

1. **Configuração do Twilio**
   - Crie uma conta no Twilio e obtenha um número de telefone.
   - Anote as credenciais da API (Account SID e Auth Token).

2. **Configuração do Firebase Cloud Functions**
   - Instale o Firebase CLI e inicialize as funções no seu projeto.
   - Adicione as dependências necessárias no `package.json` para utilizar o Twilio.

3. **Criação da Função de Envio de Mensagem**
   - Crie uma função que será acionada em um horário específico (por exemplo, usando um cron job).
   - Utilize a API do Twilio para enviar mensagens via WhatsApp.

4. **Integração com o Firestore**
   - Armazene os lembretes no Firestore, incluindo informações como `loanId`, `reminderDate`, e `message`.
   - A função deve consultar o Firestore para verificar quais lembretes precisam ser enviados.

### Exemplo de Código

```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');
const twilio = require('twilio');

admin.initializeApp();

const accountSid = 'SEU_ACCOUNT_SID';
const authToken = 'SEU_AUTH_TOKEN';
const client = twilio(accountSid, authToken);

exports.enviarLembrete = functions.pubsub.schedule('every day 09:00').timeZone('America/Sao_Paulo').onRun(async (context) => {
    const lembretesSnapshot = await admin.firestore().collection('lembretes').get();
    
    lembretesSnapshot.forEach(doc => {
        const lembrete = doc.data();
        const mensagem = `Lembrete: ${lembrete.message}`;
        
        client.messages.create({
            from: 'whatsapp:+14155238886', // Número do Twilio
            to: `whatsapp:${lembrete.phone}`,
            body: mensagem
        })
        .then(message => console.log(`Mensagem enviada: ${message.sid}`))
        .catch(error => console.error(`Erro ao enviar mensagem: ${error}`));
    });
});
```

### Considerações Finais

- **Segurança**: Certifique-se de que as credenciais do Twilio estejam seguras e não expostas no código.
- **Testes**: Teste a função localmente antes de implantar no Firebase.
- **Limitações**: Esteja ciente das limitações de envio de mensagens do Twilio e das políticas de uso do WhatsApp.

Para mais informações, consulte a [documentação do Twilio](https://www.twilio.com/docs/whatsapp) e a [documentação do Firebase](https://firebase.google.com/docs/functions).