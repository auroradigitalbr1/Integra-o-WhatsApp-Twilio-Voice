📞 Integração WhatsApp + Twilio Voice

Projeto de integração usando Twilio para enviar mensagens via WhatsApp e realizar chamadas de voz automáticas, permitindo comunicação completa com clientes para notificações, suporte, cobranças e automações.

📚 Descrição

Este projeto oferece uma solução completa para empresas que desejam automatizar comunicações via WhatsApp e chamadas de voz utilizando a plataforma Twilio.

Com ele, é possível:

Enviar mensagens WhatsApp a partir de eventos do sistema

Realizar ligações automáticas com mensagens gravadas (TTS)

Receber e responder mensagens via Webhook

Criar fluxos inteligentes de comunicação

Integrar com sistemas internos (ERP, CRM, cobrança, suporte)

🚀 Funcionalidades
🟢 WhatsApp

Envio de mensagens de texto

Envio de templates aprovados

Respostas automáticas via Webhook

Fluxos de atendimento automatizados

🔵 Voice (Chamada Telefônica)

Ligações automáticas usando TwiML

Conversão de texto para voz (Text-to-Speech)

Coleta de dígitos do usuário (DTMF)

Webhook para resposta da chamada

Fluxos personalizados de voz

🛠 Tecnologias Utilizadas

Node.js / Python (ajustável)

Twilio API (WhatsApp + Voice)

Express (para endpoints)

Dotenv (configuração segura)

📦 Instalação e Configuração
1. Clone o repositório
git clone https://github.com/SEU-USUARIO/twilio-whatsapp-voice.git
cd twilio-whatsapp-voice

2. Instale as dependências
npm install

3. Configure o arquivo .env
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_WHATSAPP_NUMBER=whatsapp:+14155238886
TWILIO_VOICE_NUMBER=+15017122661

▶️ Enviando Mensagem WhatsApp
const client = require("twilio")(process.env.TWILIO_ACCOUNT_SID, process.env.TWILIO_AUTH_TOKEN);

client.messages.create({
    from: process.env.TWILIO_WHATSAPP_NUMBER,
    to: "whatsapp:+5511999999999",
    body: "Olá! Esta é uma mensagem via WhatsApp usando Twilio 📲"
});

🔊 Realizando Chamada de Voz (TTS)
client.calls.create({
    url: "https://SEU-SERVIDOR.com/twiml/voice",
    to: "+5511999999999",
    from: process.env.TWILIO_VOICE_NUMBER
});

Exemplo de TwiML retornado:
<Response>
  <Say voice="alice">Olá! Esta é uma chamada automática usando Twilio Voice.</Say>
</Response>

🔄 Webhook WhatsApp
app.post("/webhook/whatsapp", (req, res) => {
    const msg = req.body.Body;
    const from = req.body.From;

    console.log(`Mensagem recebida de ${from}: ${msg}`);

    res.send(`
        <Response>
          <Message>Recebido! Obrigado pela mensagem.</Message>
        </Response>
    `);
});

☎️ Webhook Voice (para fluxo de voz)
app.post("/twiml/voice", (req, res) => {
    res.type("text/xml");

    res.send(`
        <Response>
          <Say voice="alice">Obrigado por atender. Pressione 1 para confirmar.</Say>
          <Gather action="/voice/response" numDigits="1" />
        </Response>
    `);
});

📁 Estrutura do Projeto
📦 twilio-whatsapp-voice
 ┣ 📂 src
 ┃ ┣ whatsapp.js
 ┃ ┣ voice.js
 ┃ ┗ server.js
 ┣ 📄 .env.example
 ┣ 📄 package.json
 ┣ 📄 README.md

🤝 Contribuições

Contribuições são bem-vindas!
Abra um PR ou issue para melhorias.

📄 Licença

MIT License.
