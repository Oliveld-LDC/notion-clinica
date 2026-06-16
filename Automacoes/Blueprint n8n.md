# Blueprint de automações com n8n

## Objetivo
Automatizar agenda, confirmações, evoluções e financeiro a partir do Notion.

---

## Workflow 1 — Notion → Google Calendar

### Gatilho
- Nova sessão criada em **Sessões**
- Status da sessão = Agendada

### Entradas
- Paciente
- Data e hora
- Formato
- Observações rápidas

### Ações
1. Criar evento no Google Calendar
2. Salvar no Notion:
   - ID Evento Google
   - Link do evento
   - Sincronizado com Google = true

---

## Workflow 2 — Atualizar evento do Google Calendar

### Gatilho
- Sessão editada
- ID Evento Google preenchido

### Ações
1. Atualizar data/hora
2. Atualizar título
3. Atualizar descrição
4. Registrar Última sincronização

---

## Workflow 3 — Confirmação via WhatsApp

### Gatilho
- Sessão para ocorrer em ~24h
- Enviar confirmação? = true
- Mensagem enviada em vazio

### Mensagem sugerida
Olá! Passando para confirmar sua sessão agendada para amanhã às [horário]. Se estiver tudo certo, responda com "Confirmo". Se precisar remarcar, me avise por aqui.

### Ações
1. Enviar mensagem
2. Atualizar no Notion:
   - Mensagem enviada em = agora
   - Status WhatsApp = Enviado
   - Confirmação enviada = true

---

## Workflow 4 — Processar resposta do paciente

### Regras
Se a resposta contiver:
- confirmo
- ok
- confirmado

### Atualizações
- Confirmado pelo paciente = true
- Status da sessão = Confirmada
- Status WhatsApp = Respondido
- Resposta do paciente = conteúdo recebido

### Se contiver remarcar/cancelar
- Status WhatsApp = Respondido
- Resposta do paciente = conteúdo recebido
- sinalizar acompanhamento manual

---

## Workflow 5 — Criar evolução automática

### Gatilho
- Sessão mudou para Realizada

### Ações
1. Criar item em **Evoluções**
2. Preencher:
   - Título
   - Paciente
   - Sessão relacionada
   - Data
   - Modelo padrão
3. Marcar Evolução criada automaticamente = true

---

## Workflow 6 — Estruturar evolução com IA

### Gatilho
- Em Evoluções: Gerar com IA = true
- Resumo bruto preenchido

### Prompt sugerido
Transforme as anotações abaixo em uma evolução clínica estruturada, objetiva e profissional, no modelo SOAP. Mantenha linguagem técnica, sem inventar informações, sem extrapolar conclusões, e preserve apenas o que estiver explícito nas anotações.

### Ações
1. Enviar resumo bruto para IA
2. Salvar resposta em Evolução estruturada
3. Marcar:
   - Gerada por IA = true
   - IA processada em = agora
   - Revisada = false

---

## Workflow 7 — Criar lançamento financeiro automático

### Gatilho
- Sessão mudou para Realizada
- Lançamento financeiro criado = false

### Regras
#### Particular
- Criar item em Financeiro:
  - Tipo = Entrada
  - Origem = Particular
  - Valor = valor da sessão
  - Status financeiro = Pendente

#### Convênio
- Criar item em Financeiro:
  - Tipo = Repasse pendente
  - Origem = Convênio
  - Data prevista = data da sessão + prazo de repasse
  - Status financeiro = Previsto

---

## Workflow 8 — Alertar repasse atrasado

### Gatilho
- Execução diária

### Regra
- Status financeiro != Recebido
- Data prevista < hoje

### Ações
1. Atualizar Status financeiro = Atrasado
2. Opcional: enviar alerta interno

---

## Workflow 9 — Resumo diário

### Gatilho
- Execução diária pela manhã

### Conteúdo
- Sessões de hoje
- Confirmações pendentes
- Evoluções faltantes
- Recebimentos previstos/atrasados

### Destino
- Email
- Telegram
- WhatsApp pessoal

---

## Campos extras recomendados no Notion

### Sessões
- ID Evento Google
- Sincronizado com Google
- Link do evento
- Enviar confirmação?
- Mensagem enviada em
- Status WhatsApp
- Resposta do paciente
- Última sincronização
- Lançamento financeiro criado
- Evolução criada automaticamente

### Evoluções
- Gerar com IA
- Prompt usado
- IA processada em
- Versão IA

### Financeiro
- Criado por automação
- Última atualização
- ID externo
