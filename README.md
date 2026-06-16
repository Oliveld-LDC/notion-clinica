Não consigo anexar ou hospedar um `.zip` para download diretamente daqui.

Mas posso te entregar **agora** um **script único** que:
- cria toda a estrutura de pastas,
- gera todos os arquivos `.md` e `.csv`,
- e monta o `.zip` localmente no seu computador.

Você só precisará:
1. salvar o script como arquivo,
2. executar,
3. pegar o zip gerado.

---

## Como usar

Salve o conteúdo abaixo como:

```bash
gerar-notion-clinica.sh
```

Depois rode:

```bash
bash gerar-notion-clinica.sh
```

No final ele vai gerar:

```bash
notion-clinica.zip
```

---

## Script completo

```bash
#!/usr/bin/env bash
set -e

ROOT="notion-clinica"

rm -rf "$ROOT" notion-clinica.zip
mkdir -p "$ROOT/Templates" "$ROOT/Databases" "$ROOT/Automacoes"

cat > "$ROOT/README.md" <<'EOF'
# notion-clinica

Estrutura pronta para importação no Notion de um workspace de clínica psicológica.

## Estrutura
- `Dashboard.md`
- `Configuracoes.md`
- `Templates/`
- `Databases/`
- `Automacoes/`

## Como importar no Notion

### Páginas em Markdown
1. No Notion, crie uma página.
2. Use **Import**.
3. Escolha o arquivo `.md`.

### Bases em CSV
1. No Notion, use **Import**.
2. Escolha o arquivo `.csv`.
3. O Notion criará uma database para cada arquivo.
4. Depois ajuste manualmente os tipos de algumas colunas, relations e rollups.

## Arquivos incluídos

### Páginas
- `Dashboard.md`
- `Configuracoes.md`

### Templates
- `Templates/Novo Paciente.md`
- `Templates/Nova Sessao.md`
- `Templates/Evolucao SOAP.md`
- `Templates/Evolucao Livre.md`
- `Templates/Lancamento Financeiro.md`

### Databases
- `Databases/Pacientes.csv`
- `Databases/Sessoes.csv`
- `Databases/Evolucoes.csv`
- `Databases/Convenios.csv`
- `Databases/Financeiro.csv`

### Automações
- `Automacoes/Blueprint n8n.md`

## Observações importantes
- Para dados clínicos reais, evite inserir informações sensíveis em excesso.
- Prefira nomes reduzidos, iniciais ou códigos de pacientes.
- Recomenda-se revisar permissões do workspace e aplicar boas práticas de sigilo.
- Algumas fórmulas, relations e automações precisarão ser configuradas manualmente após a importação.
EOF

cat > "$ROOT/Dashboard.md" <<'EOF'
# Dashboard da Clínica

Visão rápida da rotina, agenda, evoluções pendentes e recebimentos.

## Atalhos rápidos
- Novo paciente
- Nova sessão
- Nova evolução
- Novo convênio
- Novo lançamento financeiro

## Hoje
Crie uma linked view da database **Sessões** com a view **Hoje**.

## Confirmações pendentes
Crie uma linked view da database **Sessões** com a view **Pendentes de confirmação**.

## Sessões sem evolução
Crie uma linked view da database **Sessões** com a view **Realizadas sem evolução**.

## Recebimentos
Crie uma linked view da database **Sessões** ou **Financeiro** com a view **A receber**.

## Pacientes ativos
Crie uma linked view da database **Pacientes** com a view **Ativos**.

## Convênios ativos
Crie uma linked view da database **Convênios** com a view **Ativos**.

## Sugestão de layout

### Coluna 1
- Hoje
- Sessões sem evolução
- Pacientes ativos

### Coluna 2
- Confirmações pendentes
- Recebimentos
- Convênios ativos
EOF

cat > "$ROOT/Configuracoes.md" <<'EOF'
# Configurações

Esta página centraliza padrões operacionais da clínica.

## Padrões
- Nome dos pacientes: preferir nome reduzido ou código
- Evoluções: usar modelo SOAP ou livre
- Status padrão de paciente: Ativo
- Status padrão de sessão: Agendada

## Convenções de nomenclatura
- Paciente: NOME / CÓDIGO
- Sessão: Sessão - [Paciente] - [Data]
- Evolução: Evolução - [Paciente] - [Data]
- Financeiro: [Tipo] - [Paciente] - [Competência]

## Política de uso
- Evitar inserir dados sensíveis desnecessários
- Limitar visualização do workspace
- Revisar evoluções antes de marcar como finalizadas

## Cores sugeridas

### Status da sessão
- Agendada → cinza
- Confirmada → azul
- Realizada → verde
- Faltou → vermelho
- Cancelada → vermelho
- Reagendada → amarelo

### Status financeiro
- Previsto → azul
- Recebido → verde
- Atrasado → vermelho
- Pendente → amarelo
EOF

cat > "$ROOT/Templates/Novo Paciente.md" <<'EOF'
## Dados principais
- Código:
- Nome de exibição:
- Tipo: Particular / Convênio
- Convênio:
- Status: Ativo
- Telefone:
- WhatsApp:
- Email:

## Preferências
- Dia preferencial:
- Horário preferencial:
- Formato preferido: Online / Presencial

## Financeiro
- Valor da sessão:
- Forma de pagamento:

## Observações administrativas
-

## Checklist inicial
- [ ] Cadastro completo
- [ ] Convênio vinculado, se aplicável
- [ ] Valor da sessão preenchido
- [ ] Contato validado
- [ ] Primeira sessão agendada
EOF

cat > "$ROOT/Templates/Nova Sessao.md" <<'EOF'
## Checklist da sessão
- [ ] Confirmação enviada
- [ ] Confirmado pelo paciente
- [ ] Sessão realizada
- [ ] Evolução preenchida
- [ ] Pagamento/repasse conferido

## Informações rápidas
- Formato:
- Observações:
- Link da videochamada, se houver:

## Pós-sessão
- Tema principal:
- Ponto de atenção:
- Encaminhamento:
EOF

cat > "$ROOT/Templates/Evolucao SOAP.md" <<'EOF'
## Resumo bruto
-

## S — Subjetivo
-

## O — Objetivo
-

## A — Avaliação
-

## P — Plano
-

## Observações complementares
-
EOF

cat > "$ROOT/Templates/Evolucao Livre.md" <<'EOF'
## Tema central da sessão
-

## Pontos importantes relatados
-

## Intervenções realizadas
-

## Resposta do paciente
-

## Encaminhamentos / próximos passos
-

## Observações
-
EOF

cat > "$ROOT/Templates/Lancamento Financeiro.md" <<'EOF'
## Informações
- Paciente:
- Sessão:
- Convênio:
- Origem:
- Valor:
- Competência:

## Controle
- Status:
- Data prevista:
- Data recebida:

## Observações
-
EOF

cat > "$ROOT/Databases/Convenios.csv" <<'EOF'
Nome,Cor,Prazo de repasse (dias),Valor padrão da sessão,Forma de faturamento,Contato administrativo,Observações,Ativo
Unimed,Azul,30,120,Mensal,,Repasse em lote,TRUE
Bradesco,Verde,45,110,Mensal,,Prazo mais longo,TRUE
SulAmérica,Amarelo,30,115,Mensal,,Conferir regras,TRUE
Particular,Cinza,0,180,Por sessão,,Pagamentos diretos,TRUE
EOF

cat > "$ROOT/Databases/Pacientes.csv" <<'EOF'
Nome de exibição,Código,Tipo,Status,Convênio,Tags,Cor do paciente,Telefone,WhatsApp,Email,Dia preferencial,Horário preferencial,Valor da sessão,Forma de pagamento,Data de início,Observações administrativas
Ana C.,PAC-001,Particular,Ativo,Particular,"Adulto,Online,Particular",Azul,,,ana@example.com,Segunda,14:00,180,Pix,2026-06-01,
Beatriz M.,PAC-002,Convênio,Ativo,Unimed,"Adulto,Presencial,Unimed",Verde,,,beatriz@example.com,Quarta,10:00,120,Convênio,2026-06-02,
Carlos R.,PAC-003,Convênio,Pausado,Bradesco,"Adolescente,Online,Bradesco",Amarelo,,,carlos@example.com,Sexta,16:00,110,Convênio,2026-06-05,
EOF

cat > "$ROOT/Databases/Sessoes.csv" <<'EOF'
Título,Paciente,Data e hora,Status da sessão,Formato,Confirmação enviada,Confirmado pelo paciente,Valor,Convênio,Pagamento recebido,Data do recebimento,Observações rápidas,ID Evento Google,Sincronizado com Google,Link do evento,Enviar confirmação?,Mensagem enviada em,Status WhatsApp,Resposta do paciente,Última sincronização,Lançamento financeiro criado,Evolução criada automaticamente
Sessão | Ana C. | 16/06/2026,Ana C.,2026-06-16 14:00,Agendada,Online,FALSE,FALSE,180,Particular,FALSE,,Primeira sessão,,,,TRUE,,Pendente,,,FALSE,FALSE
Sessão | Beatriz M. | 17/06/2026,Beatriz M.,2026-06-17 10:00,Confirmada,Presencial,TRUE,TRUE,120,Unimed,FALSE,,Retorno semanal,,,,TRUE,2026-06-16 10:00,Respondido,Confirmo,,FALSE,FALSE
Sessão | Carlos R. | 18/06/2026,Carlos R.,2026-06-18 16:00,Agendada,Online,FALSE,FALSE,110,Bradesco,FALSE,,Aguardando confirmação,,,,TRUE,,Pendente,,,FALSE,FALSE
EOF

cat > "$ROOT/Databases/Evolucoes.csv" <<'EOF'
Título,Paciente,Sessão relacionada,Data,Modelo,Resumo bruto,Evolução estruturada,Gerada por IA,Revisada
Evolução | Ana C. | 16/06/2026,Ana C.,Sessão | Ana C. | 16/06/2026,2026-06-16,SOAP,"Paciente relatou ansiedade relacionada ao trabalho.",,FALSE,FALSE
Evolução | Beatriz M. | 17/06/2026,Beatriz M.,Sessão | Beatriz M. | 17/06/2026,2026-06-17,Livre,"Sessão de acompanhamento com foco em rotina.",,FALSE,FALSE
EOF

cat > "$ROOT/Databases/Financeiro.csv" <<'EOF'
Título,Paciente,Sessão,Convênio,Tipo,Origem,Valor,Data prevista,Data recebida,Status financeiro,Competência,Observações,Criado por automação,Última atualização,ID externo
Entrada | Ana C. | 06/2026,Ana C.,Sessão | Ana C. | 16/06/2026,Particular,Entrada,Particular,180,2026-06-16,,Pendente,06/2026,,FALSE,,
Repasse pendente | Beatriz M. | 06/2026,Beatriz M.,Sessão | Beatriz M. | 17/06/2026,Unimed,Repasse pendente,Convênio,120,2026-07-17,,Previsto,06/2026,,FALSE,,
Repasse pendente | Carlos R. | 06/2026,Carlos R.,Sessão | Carlos R. | 18/06/2026,Bradesco,Repasse pendente,Convênio,110,2026-08-02,,Previsto,06/2026,,FALSE,,
EOF

cat > "$ROOT/Automacoes/Blueprint n8n.md" <<'EOF'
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
EOF

if command -v zip >/dev/null 2>&1; then
  zip -r notion-clinica.zip "$ROOT" >/dev/null
  echo "Arquivo gerado: notion-clinica.zip"
else
  echo "Comando zip não encontrado."
  echo "A pasta '$ROOT' foi criada normalmente."
  echo "Para compactar manualmente:"
  echo "  zip -r notion-clinica.zip $ROOT"
fi
```

---

## Depois disso

Você vai ter:
- a pasta `notion-clinica/`
- o arquivo `notion-clinica.zip`

---

## Se quiser, eu posso melhorar isso ainda mais

Posso te gerar uma **versão 2** do script com:
- importador mais organizado,
- arquivos extras de instrução,
- um `SETUP.md`,
- um `CHECKLIST.md`,
- e uma versão já pronta para subir no GitHub automaticamente.

Se quiser, eu faço isso no próximo passo.
