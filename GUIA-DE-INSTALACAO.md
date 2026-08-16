# Agente de IA para WhatsApp — Template N8N pronto pra copiar

**Por Ricardo Quadri — SYRA Agência de IA**

Este é o mesmo tipo de agente que implementamos para clientes reais — um deles saiu de **20% para 46% de conversão de leads** no WhatsApp depois da implantação.

O que este agente faz:

- Recebe mensagens do WhatsApp em tempo real (via Evolution API)
- Entende e responde com IA (Claude, da Anthropic)
- **Lembra do histórico de cada cliente** (memória por número de telefone, salva no Postgres)
- Responde direto no WhatsApp do cliente, em segundos, 24/7

---

## O que você precisa antes de começar

| Item | Onde conseguir | Custo |
|---|---|---|
| N8N (self-hosted ou cloud) | n8n.io | Grátis (self-hosted) |
| Evolution API rodando com uma instância conectada ao WhatsApp | github.com/EvolutionAPI/evolution-api | Grátis (self-hosted) |
| API key da Anthropic (Claude) | console.anthropic.com | ~centavos por conversa |
| Um banco Postgres (o do próprio N8N ou Supabase) | supabase.com | Grátis no plano free |

> Não tem a Evolution API instalada ainda? É um container Docker. A documentação oficial cobre a instalação em ~15 minutos.

---

## Instalação em 5 passos

### 1. Importe o template
No N8N: **Workflows → Import from File** → selecione `agente-whatsapp-ia-syra.json`.

O workflow abre com notas coloridas explicando cada bloco.

### 2. Conecte o Webhook à Evolution API
1. Clique no nó **Recebe Mensagem (Webhook)** e copie a **Production URL**
2. No manager da Evolution API → sua instância → **Webhook**:
   - Cole a URL
   - Ative **apenas** o evento `MESSAGES_UPSERT`
   - Salve

### 3. Configure a IA
1. Nó **Claude (Modelo)** → crie a credencial com sua API key da Anthropic
2. Nó **Memória (Postgres)** → aponte para seu banco (a tabela de histórico é criada sozinha na primeira execução)
3. Nó **Agente de IA** → abra o **System Message** e preencha os campos `[ENTRE COLCHETES]` com os dados do seu negócio: serviços, horários, endereço, regras de preço

**Este passo 3 é o que separa um bot genérico de um agente que vende.** Quanto mais específico o prompt, melhor o atendimento.

### 4. Configure o envio da resposta
No nó **Enviar Resposta (Evolution)**:
- Troque `SUA-EVOLUTION.com.br` pela URL da sua Evolution API
- Troque `NOME-DA-INSTANCIA` pelo nome da sua instância
- Troque `SUA-API-KEY-DA-EVOLUTION` pela API key global da Evolution

### 5. Ative e teste
1. Salve e ative o workflow (toggle **Active**)
2. Mande um "oi" para o número conectado na instância
3. A resposta deve chegar em poucos segundos

---

## Problemas comuns

**Mandei mensagem e nada aconteceu**
→ Confira se o webhook está cadastrado na instância certa da Evolution e se o evento `MESSAGES_UPSERT` está ativo. Veja em **Executions** no N8N se algo chegou.

**O bot respondeu a si mesmo em loop**
→ O filtro `fromMe` do template já previne isso. Se editou o nó de código, restaure o bloco que descarta `fromMe === true`.

**Erro no nó de memória**
→ Verifique a credencial do Postgres. No Supabase, use a connection string do **Session pooler** (porta 5432).

**A resposta não chega no WhatsApp**
→ Teste a URL de envio direto no navegador/Postman. Erro 401 = apikey errada; 404 = nome da instância errado.

---

## Próximos níveis (o que dá pra plugar em cima)

Este template é a fundação. Nos projetos de clientes, em cima dela entram:

- **Qualificação de leads com scoring** e registro no CRM (Supabase)
- **Agendamento integrado** (Google Calendar / sistema da clínica)
- **Transbordo para humano** com notificação da equipe
- **Follow-up automático** de leads que pararam de responder
- **Áudio**: transcrição de mensagens de voz antes da IA

Se quiser ver isso funcionando no seu negócio — ou não quiser colocar a mão na massa — é o que fazemos na SYRA.

**Ricardo Quadri — SYRA Agência de IA**
