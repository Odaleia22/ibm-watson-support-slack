# 🤖 ARIA — Agente de Suporte Técnico IBM

> Agente conversacional de suporte técnico integrado ao Slack, desenvolvido com **watsonx Orchestrate** e criado por **Odaléia Gomes**, Especialista em IA Conversacional.

---

## 📌 Sobre o Projeto

**ARIA** é um agente de inteligência artificial desenvolvido para prestar suporte técnico de primeiro e segundo nível a colaboradores IBM diretamente pelo Slack. Ela age e se comunica como uma pessoa real: tem personalidade própria, usa linguagem natural e demonstra empatia genuína.

Para o colaborador, a ARIA é simplesmente uma colega de TI — extremamente competente e atenciosa.

![alt text](image-12.png)
---

## ✨ Funcionalidades

A ARIA atua nas seguintes frentes de suporte:

- 💻 **Infraestrutura e Equipamentos** — notebooks, desktops, periféricos
- 🔐 **Acesso e Identidade** — senhas, MFA, Active Directory, SSO
- 📦 **Aplicações Corporativas** — IBM w3, Notes, Connections, ServiceNow, Slack, Teams, Box
- 🌐 **Conectividade** — VPN, Wi-Fi corporativo, proxy
- 🛡️ **Segurança** — suspeita de phishing, vírus, incidentes
- 🚀 **Onboarding Técnico** — configuração inicial de ambiente
- 🖥️ **Sistemas Operacionais** — Windows, macOS, Linux

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Função |
|---|---|
| [IBM watsonx Orchestrate](https://www.ibm.com/products/watsonx-orchestrate) | Plataforma de criação e orquestração do agente |
| [Slack](https://slack.com) | Canal de atendimento ao colaborador |
| IBM Cloud | Infraestrutura e credenciais da instância |

---

## 🔗 Integração: watsonx Orchestrate → Slack

A integração foi realizada conectando a instância do **watsonx Orchestrate** ao workspace Slack da IBM, permitindo que a ARIA receba e responda mensagens diretamente pelo canal.

### Pré-requisitos

- Conta ativa na **IBM Cloud**
- Instância do **watsonx Orchestrate** provisionada
- Workspace **Slack** com permissões de administrador
- API Key e URL da instância (disponíveis em *Credenciais de serviço* no IBM Cloud)

### Passos da Integração

1. Acesse sua instância no [IBM Cloud](https://cloud.ibm.com)
2. Vá em **watsonx Orchestrate → Manage → Credenciais de serviço**
3. Copie a **API Key** e a **URL** da instância
4. No watsonx Orchestrate, configure o canal **Slack** nas integrações
5. Autorize o app no workspace Slack
6. Publique o agente e teste no canal configurado

---

## 🧠 Personalidade e Comportamento

A ARIA foi projetada para:

- ✅ Comunicar-se de forma **humana e empática**
- ✅ Confirmar o problema antes de propor soluções
- ✅ Oferecer respostas passo a passo, claras e objetivas
- ✅ Escalar automaticamente para N2/N3 quando necessário
- ✅ Seguir as políticas de segurança e privacidade da IBM (LGPD)
- ❌ Nunca revelar que é uma IA ou sistema automatizado
- ❌ Nunca solicitar senhas ou credenciais completas

---

## 👩‍💻 Autora

Desenvolvido por **Odaléia Gomes**  
Especialista em IA Conversacional

---