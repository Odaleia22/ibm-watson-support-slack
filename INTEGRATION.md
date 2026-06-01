# ⚙️ SETUP — Criação do Agente e Integração com Slack

Esta é a documentação completa do processo que realizei para a criação da ARIA no watsonx Orchestrate e sua respectiva integração com o Slack via Slack App.

📋 Índice
* Pré-requisitos
* Criação da Instância no IBM Cloud
* Criação do Agente no watsonx Orchestrate
* Configuração do Comportamento e Prompt
* Criação do App no Slack
* Configuração de Scopes (Permissões)
* Integração Slack ↔ watsonx Orchestrate
* Configuração da URL do Orchestrate no Slack
* Instalação do App no Workspace
* Teste da Integração

---

## 1. Pré-requisitos
Antes de iniciar o desenvolvimento, validei e garanti os seguintes acessos:
* [x] Conta ativa na IBM Cloud com acesso ao watsonx Orchestrate
* [x] Permissão de administrador no workspace do Slack
* [x] Acesso ao Slack API Portal
* [x] Instância do watsonx Orchestrate devidamente provisionada

---

## 2. Criação da Instância no IBM Cloud
O primeiro passo foi provisionar o ambiente técnico. Para este projeto, consegui o acesso gratuito à plataforma IBM Cloud utilizando o meu e-mail acadêmico de estudante (`ogc1@aluno.ifnmg.edu.br`), o que liberou a utilização dos recursos necessários:

1. Acessei o `cloud.ibm.com` e efetuei o login com minhas credenciais de estudante.
2. No catálogo, busquei por **watsonx Orchestrate**.
3. Selecionei a região e o plano ideal para o projeto.
4. Cliquei em **Create** para subir a instância.
5. Com a instância ativa, acessei a aba *Manage → Credenciais de serviço* onde copiei e armazenei a **API Key** e a **URL da instância** para as próximas etapas de integração.

![alt text](image.png)

---

## 3. Criação do Agente no watsonx Orchestrate
Com o ambiente pronto, passei para a construção da identidade do bot:
1. Cliquei em **Launch watsonx Orchestrate** para abrir o painel de controle.
2. Naveguei até *Agents → Create Agent*.
3. Defini as informações básicas do agente conforme a tabela abaixo:

| Campo | Valor Definido |
| :--- | :--- |
| **Nome** | ARIA |
| **Descrição** | Agente de suporte técnico IBM |
| **Idioma** | Português (Brasil) |
---

## 4. Configuração do Comportamento e Prompt
Esta foi a etapa estratégica onde calibrei a personalidade e a inteligência da ARIA.

### 4.1 System Prompt
No campo *Instructions*, estruturei o prompt de comportamento completo da ARIA. Aqui, amarrei os seguintes pilares:
* Identidade e tom de voz (personalidade).
* Escopo exato de atuação (quais áreas de suporte ela domina).
* Regras críticas de comportamento (o que ela pode e o que não pode fazer).
* Fluxo ideal de atendimento e diretrizes para escalonamento.

![alt text](image-1.png)


### 4.2 Modelo de IA
Selecionei o modelo LLM base que melhor respondeu aos testes de interpretação de texto e contexto para o cenário. Neste caso, selecione o GPT-OSS 120B, mas poderia ser `ibm/granite` ou `meta-llama', por exemplo.
![alt text](image-2.png)

---

## 5. Criação do App no Slack
Com o cérebro da ARIA pronto, fui para a interface de comunicação:
1. Acessei o portal `api.slack.com/apps` e cliquei em **Create New App**.
2. Optei pela criação **From Scratch**.
3. Defini o nome como `ARIA - Suporte IBM` e vinculei ao workspace correspondente.
![alt text](image-3.png)

---

## 6. Configuração de Scopes (Permissões)
Para que a ARIA consiga interagir perfeitamente com os usuários, mapeei e apliquei as permissões exatas no Slack.

### 6.1 Acessar OAuth & Permissions
No menu lateral do Slack App, naveguei até a seção **OAuth & Permissions**.
![alt text](image-4.png)

### 6.2 Bot Token Scopes
Adicionei rigorosamente os seguintes escopos na sessão *Bot Token Scopes*:

| Scope | Finalidade Atribuída |
| :--- | :--- |
| `app_mentions:read` | Ler mensagens onde o bot for mencionado diretamente |
| `chat:write` | Permitir que o bot envie mensagens nos canais |
| `im:history` | Ler o histórico de mensagens nas conversas privadas |
| `im:read` | Ler as mensagens diretas recebidas |
| `im:write` | Abrir novos canais de mensagem direta com usuários |
| `channels:history` | Ler histórico de interações em canais públicos |
| `channels:read` | Visualizar informações gerais dos canais públicos |
| `users:read` | Ler informações básicas de perfil dos usuários |
| `users:read.email` | Coletar o e-mail corporativo do usuário para validação |
![alt text](image-5.png)

### 6.3 Event Subscriptions
Ativei a chave **Enable Events** na aba *Event Subscriptions* e assinei os eventos de bot necessários para disparar a IA:
* `message.im` (para capturar DM enviada ao bot).
* `app_mention` (para capturar menções em canais).
![alt text](image-6.png)

---

## 7. Integração Slack ↔ watsonx Orchestrate

### 7.1 Configurar Canal Slack no Orchestrate
Voltei ao painel do watsonx Orchestrate, acessei as configurações do agente ARIA e entrei em *Channels → Slack → Add Channel*.

### 7.2 Inserir Credenciais do Slack no Orchestrate
Preenchi o formulário com os dados que o app do Slack me forneceu:
* **Bot Token:** Resgatei em *OAuth & Permissions* (`xoxb-...`).
* **Signing Secret:** Coletei em *Basic Information*.
* **App Token:** Configurei gerando a chave em *App-Level Tokens*.

Ao clicar em **Save**, o Orchestrate gerou com sucesso a minha **Webhook URL** exclusiva para esse canal.

![alt text](image-7.png)

---

## 8. Configuração da URL do Orchestrate no Slack

### 8.1 Copiar a URL gerada
Copiei a URL gerada pelo Orchestrate, que segue o padrão de deployment da API da IBM Cloud.

### 8.2 Registrar a URL no Slack
Retornei ao painel do Slack App, acessei *Event Subscriptions* e colei esse endereço no campo **Request URL**. O Slack realizou o handshake e validou a URL com o status **Verified ✅**.

---

## 9. Instalação do App no Workspace
1. Na página do Slack App, acessei *OAuth & Permissions* e cliquei em **Install to Workspace**.
2. Revisees as permissões concedidas e dei o **Allow**.
3. O Slack gerou o token final de acesso que usei para consolidar a autenticação de ponta a ponta.

![alt text](image-9.png)

---

## 10. Teste da Integração

### 10.1 Teste de Homologação no Slack
Abri o Slack e iniciei um chat direto com o app `ARIA - Suporte IBM`. Mandei a seguinte mensagem:
> *"Oi, preciso de ajuda com minha VPN"*

A ARIA processou o prompt, respondeu com a saudação personalizada planejada e iniciou o roteiro de diagnóstico com sucesso.
![alt text](image-8.png)

### 10.2 Validação Interna (Orchestrate)
Também utilizei o ambiente de **Preview** nativo dentro do watsonx Orchestrate para testar as camadas de memória da IA antes de liberar a versão final.
![alt text](image-10.png)
---

## 🔁 Fluxo Resumido da Integração que Desenhei
Colaborador (Slack)
↓  envia mensagem
App Slack (bot)
↓  evento via webhook
watsonx Orchestrate
↓  processa com LLM + instruções
ARIA
↓  retorna resposta
App Slack (bot)
↓  entrega mensagem
Colaborador (Slack)


---

## ⚠️ Troubleshooting (Mapeamento de Erros)
Durante a homologação, mapeei os seguintes cenários de atenção para suporte:

| Problema Identificado | Causa Provável | Solução Aplicada/Recomendada |
| :--- | :--- | :--- |
| **URL não verificada no Slack** | Instância instável ou erro na cópia da string | Validar a rota exata da URL gerada na IBM Cloud e refazer o teste. |
| **Bot não responde no chat** | Escopos ausentes no token instalado | Revisar a lista de *Bot Token Scopes*, atualizar e reinstalar o app no workspace. |
| **Erro de autenticação geral** | Token expirado ou revogado | Gerar uma nova credencial em *OAuth & Permissions*. |
| **ARIA responde em inglês** | Perda de contexto no prompt principal | Ajustar a instrução inicial reforçando a obrigatoriedade da língua portuguesa. |

---

## 👩‍💻 Autora
**Odaléia Gomes**  
*Especialista em IA Conversacional*