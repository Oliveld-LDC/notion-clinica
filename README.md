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