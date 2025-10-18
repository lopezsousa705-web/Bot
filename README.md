# Bot
Bot para WhatsApp 
index.js
// index.js
const { Client, LocalAuth } = require('whatsapp-web.js');
const qrcode = require('qrcode-terminal');
const fs = require('fs');
const path = require('path');

const BANNED_FILE = path.join(__dirname, 'banned.json');

// carrega lista de banidos (ou cria vazia)
let banned = [];
if (fs.existsSync(BANNED_FILE)) {
  try { banned = JSON.parse(fs.readFileSync(BANNED_FILE,'utf8')) || []; }
  catch(e){ banned = []; }
}

// cria client com LocalAuth (mantém sessão)
const client = new Client({
  authStrategy: new LocalAuth()
});

// mostra QR no terminal (na primeira vez)
client.on('qr', (qr) => {
  console.log('QR code gerado, abra o WhatsApp e escaneie:');
  qrcode.generate(qr, { small: true });
});

// ready
client.on('ready', () => {
  console.log('Client pronto!');
});

// ====== EVENTO: quando alguém entra no grupo ======
// OBS: whatsapp-web.js emite eventos de NOTIFICAÇÃO de grupo (ex: 'group_join').
// o payload pode variar entre versões — abaixo tratamos de forma genérica.
client.on('group_join', async (notification) => {
  try {
    // tentativa de extrair dados do notification
    // muitos exemplos trazem notification.id / notification.participants
    const chatId = notification?.id?._serialized || notification?.chatId || notification?.id;
    const participants = notification?.participants || notification?.participantsAdded || [];

    if (!chatId || !participants.length) {
      // fallback: tentar extrair participantes diretamente do objeto
      console.log('group_join recebido, mas estrutura inesperada:', notification);
      return;
    }

    const chat = await client.getChatById(chatId);

    for (const participantId of participants) {
      // se participante estiver na lista de banidos: remove e bloqueia
      if (banned.includes(participantId)) {
        try {
          await chat.removeParticipants([participantId]);       // precisa do bot como admin
          const contact = await client.getContactById(participantId);
          if (contact) await contact.block();                  // bloqueia o contato
          await chat.sendMessage(`@${participantId.split('@')[0]} foi removido (ban permanente).`, { mentions: [contact] });
        } catch (err) {
          console.error('Erro ao remover/ bloquear banido:', err);
        }
        continue;
      }

      // mensagem de boas-vindas (menciona o novo participante)
      try {
        const contact = await client.getContactById(participantId);
        const welcome = `Seja bem-vindo(a) @${participantId.split('@')[0]}!\n\nLeia as regras do grupo e seja gentil.`;
        await chat.sendMessage(welcome, { mentions: contact ? [contact] : [] });
      } catch (err) {
        console.error('Erro ao enviar boas-vindas:', err);
      }
    }

  } catch (e) {
    console.error('Erro no handler group_join:', e);
  }
});

// ====== COMANDOS DE MODERAÇÃO via mensagem no grupo ======
// Comandos (exemplos):
//  - !ban (respondendo à mensagem da pessoa a banir)  -> ban permanente
//  - !unban +5511999999999                            -> remove do arquivo de banidos
// Apenas admins do grupo podem executar.
client.on('message', async (message) => {
  try {
    // só processa comandos em grupos
    if (!message.isGroupMsg) return;

    const chat = await message.getChat();

    // checa se autor é admin
    const authorId = message.author || message.from; // em groups, message.author costuma ser quem enviou
    const participant = chat.participants.find(p => p.id._serialized === authorId);
    const isAdmin = participant && (participant.isAdmin || participant.isSuperAdmin);

    if (!isAdmin) return; // só admins podem mandar comandos abaixo

    const body = (message.body || '').trim();

    // === BAN (reply) ===
    if (body === '!ban') {
      // precisa ser resposta a mensagem da pessoa alvo
      if (!message.hasQuotedMsg) {
        await chat.sendMessage('Responda à mensagem da pessoa que deseja banir com o comando `!ban`.');
        return;
      }
      const quoted = await message.getQuotedMessage();
      // quoted.author existe para mensagens em grupo; fallback para quoted.from
      const targetId = quoted.author || quoted.from;
      if (!targetId) {
        await chat.sendMessage('Não consegui identificar o participante a banir.');
        return;
      }

      // atua: remove, bloqueia e adiciona à lista de banidos
      try {
        await chat.removeParticipants([targetId]); // remove do grupo (requere admin)
      } catch (err) {
        console.warn('Falha ao remover (pode não ser admin ou erro):', err.message || err);
      }

      try {
        const targetContact = await client.getContactById(targetId);
        if (targetContact) await targetContact.block(); // bloqueia contato
      } catch (err) {
        console.warn('Falha ao bloquear contato:', err.message || err);
      }

      if (!banned.includes(targetId)) {
        banned.push(targetId);
        fs.writeFileSync(BANNED_FILE, JSON.stringify(banned, null, 2));
      }

      await chat.sendMessage(`Usuário ${targetId.split('@')[0]} banido permanentemente.`);

      return;
    }

    // === UNBAN by number ===
    if (body.startsWith('!unban ')) {
      const arg = body.split(' ')[1]?.trim();
      if (!arg) {
        await chat.sendMessage('Use: `!unban 5511999999999` (número em formato internacional sem +).');
        return;
      }
      const jid = arg.includes('@') ? arg : `${arg}@c.us`;
      const idx = banned.indexOf(jid);
      if (idx === -1) {
        await chat.sendMessage('Esse número não está na lista de banidos.');
        return;
      }
      banned.splice(idx,1);
      fs.writeFileSync(BANNED_FILE, JSON.stringify(banned, null, 2));
      await chat.sendMessage(`Usuário ${arg} removido da lista de banidos.`);
      return;
    }

  } catch (err) {
    console.error('Erro no handler de message:', err);
  }
});

// inicia client
client.initialize();
