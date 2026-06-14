# Automações com n8n e IA

Repositório criado para documentar projetos de automação desenvolvidos com **n8n**, **Inteligência Artificial** e integrações com ferramentas como **Gmail**, **Google Sheets**, **Google Calendar**, **Telegram**, **Webhooks** e modelos de IA.

> Os workflows completos não estão disponíveis publicamente por questões de acesso, credenciais, webhooks e segurança.  
> Este repositório apresenta a documentação dos projetos, prints dos fluxos e explicação do funcionamento de cada automação.

---

## Sobre

Este repositório reúne automações criadas com foco em produtividade, organização de dados, atendimento automatizado e análise inteligente de informações.

Os projetos foram desenvolvidos como parte dos meus estudos e prática com n8n, agentes de IA e integrações entre plataformas.

---

## Tecnologias e ferramentas

<p align="left">
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" />
  <img src="https://img.shields.io/badge/IA-Google%20Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
  <img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" />
  <img src="https://img.shields.io/badge/Google%20Calendar-4285F4?style=for-the-badge&logo=googlecalendar&logoColor=white" />
  <img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" />
  <img src="https://img.shields.io/badge/Webhooks-111111?style=for-the-badge&logo=webhook&logoColor=white" />
</p>

---

## Projetos documentados

### 1. Assistente Pessoal Automatizada

Automação criada para funcionar como uma assistente pessoal com IA, utilizando informações de e-mails, tarefas e reuniões para responder perguntas e organizar dados do usuário.

**Funcionalidades principais:**

- Leitura de dados em planilhas
- Organização de e-mails, tarefas e reuniões
- Integração com agente de IA
- Resposta via Webhook
- Estrutura pensada para dashboard de produtividade

![Assistente Pessoal](./prints/assistente-pessoal-principal.png)

---

### 2. Agente de Resposta a E-mails

Fluxo simples criado para receber e-mails, interpretar o conteúdo com IA e responder automaticamente dúvidas do usuário.

**Funcionalidades principais:**

- Disparo por Gmail Trigger
- Análise da mensagem recebida
- Uso de agente de IA
- Memória simples para contexto
- Resposta automática por e-mail

![Agente de E-mail](./prints/agente-email.png)

---

### 3. Agente Financeiro com Subagentes

Automação com agente principal e subagentes especializados para responder dúvidas financeiras, analisar situações e encaminhar o usuário quando necessário.

**Funcionalidades principais:**

- Atendimento via Telegram
- Transcrição de áudio
- Agente principal com IA
- Subagentes especializados
- Respostas personalizadas
- Possibilidade de encaminhamento para suporte ou reunião

![Agente Financeiro](./prints/agente-financeiro.png)

---

### 4. Agente de Reembolso

Fluxo criado para analisar solicitações de reembolso, verificar o perfil do cliente e decidir o melhor encaminhamento.

**Funcionalidades principais:**

- Recebimento de solicitação via Webhook
- Consulta de dados em planilha
- Classificação do cliente
- Resposta automática ao cliente
- Encaminhamento para equipe quando necessário
- Tratamento de clientes bons, comuns ou problemáticos

![Agente de Reembolso](./prints/agente-reembolso.png)

---

### 5. Automação de Notas Fiscais

Projeto mais completo, desenvolvido para analisar notas fiscais, classificar documentos entre uso pessoal e corporativo, organizar arquivos e registrar informações em planilha.

**Funcionalidades principais:**

- Recebimento de notas fiscais por e-mail
- Análise de documentos com IA
- Separação entre documentos pessoais e corporativos
- Upload e organização no Google Drive
- Registro das informações em Google Sheets
- Tratamento de múltiplos anexos

![Automação de Notas Fiscais](./prints/automacao-notas-fiscais.png)

---

## Outros fluxos do projeto de assistente pessoal

Além dos projetos principais, também foram criados fluxos auxiliares para:

- API do dashboard
- Leitura de reuniões
- Monitoramento de e-mails
- Secretária com IA
- Extração de tarefas

### API Dashboard

![API Dashboard](./prints/api-dashboard.png)

### Leitor de Reuniões

![Leitor de Reuniões](./prints/leitor-reunioes.png)

### Monitor de E-mails

![Monitor de E-mails](./prints/monitor-emails.png)

### Secretária IA

![Secretária IA](./prints/secretaria-ia.png)

### Extrator de Tarefas

![Extrator de Tarefas](./prints/extrator-tarefas.png)

---

## Objetivo

Meu objetivo com esses projetos é evoluir na criação de automações inteligentes, agentes de IA e integrações capazes de resolver problemas reais, melhorar processos e aumentar produtividade.

---

## Status

Projetos desenvolvidos em ambiente de estudos e prática.

Alguns fluxos representam simulações de cenários reais, enquanto outros foram criados para estruturar soluções mais completas com uso de IA, automação e integração entre sistemas.
