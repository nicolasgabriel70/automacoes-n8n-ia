# Agente de Reembolso

Automação com n8n para análise de solicitações de reembolso.

## Como funciona

O fluxo recebe uma solicitação via Webhook, consulta dados do cliente em uma planilha e utiliza IA para classificar o perfil do cliente. Dependendo da classificação, o sistema responde automaticamente ou encaminha o caso para avaliação da equipe.

## Tecnologias usadas

- n8n
- Webhook
- Google Gemini
- Google Sheets
- Gmail
- Telegram

## Funcionalidades

- Recebimento de solicitações
- Consulta de dados do cliente
- Classificação de perfil
- Resposta automática
- Encaminhamento para equipe em casos especiais

## Print do fluxo

![Agente de Reembolso](../prints/agente-reembolso.png)
