# BNHUB-TROLL API

Bem-vindo à documentação oficial da API Crash/Spam BNHUB-TROLL.

Esta API disponibiliza endpoints para crash de salas, spam via código de equipe e spam de convites para jogadores, utilizando múltiplas contas/bots.

> ⚠️ **Aviso:** Todos os endpoints estão em versão v1, podendo conter bugs. Correções e melhorias estão em andamento.

---

## 🌐 URL Base

`http://72.61.58.165:25565/`

---

## 🔑 Autenticação

Todos os endpoints exigem o uso de uma `Key` válida através do parâmetro:

`key=SEU_TOKEN_AQUI`

Caso a key seja inválida ou ausente, a requisição será negada.

---

## 🚀 Endpoints Disponíveis

### 🔥 Crash de Sala (Room)

**Endpoint**

`GET /api/crash:room`

**Descrição**

Este endpoint serve para crashar uma sala, fazendo com que vários bots entrem simultaneamente, impossibilitando a decolagem.

**Parâmetros**

| Parâmetro | Tipo   | Obrigatório | Descrição                           |
|-----------|--------|-------------|-------------------------------------|
| `key`     | string | ✅          | Key de autenticação                 |
| `roomid`  | number | ✅          | ID da sala                          |
| `duration`| number | ✅          | Duração do ataque (em segundos)     |
| `senha`   | string | ❌          | Senha da sala (caso exista)         |

**Exemplo de Requisição**

`/api/crash:room?key=SEU_TOKEN&roomid=17624226&duration=30`

---

### 📊 Verificação das Contas do Crash

**Endpoint**

`GET /api/crash/info`

**Descrição**

Retorna informações sobre as contas/bots utilizados no crash.

**Parâmetros**

| Parâmetro | Tipo   | Obrigatório | Descrição           |
|-----------|--------|-------------|---------------------|
| `key`     | string | ✅          | Key de autenticação |

**Exemplo**

`/api/crash/info?key=SEU_TOKEN`

---

### 💣 Crash via Código de Equipe

**Endpoint**

`GET /api/spam:team`

**Descrição**

Primeira versão do crash utilizando código de equipe.

> ⚠️ Por ser a primeira versão, podem ocorrer instabilidades.

**Parâmetros**

| Parâmetro | Tipo   | Obrigatório | Descrição                       |
|-----------|--------|-------------|---------------------------------|
| `key`     | string | ✅          | Key de autenticação             |
| `codigo`  | string | ✅          | Código da equipe                |
| `duration`| number | ✅          | Duração do ataque (em segundos) |

**Exemplo de Requisição**

`/api/spam:team?key=SEU_TOKEN&codigo=ABC123&duration=60`

---

### 📩 Spam de Convites para Jogador

**Endpoint**

`GET /api/spam:player`

**Descrição**

Envia convites em massa para um jogador específico, em qualquer lugar do jogo (exceto salas personalizadas).

- São enviados 3 convites a cada 2 segundos.
- Limitação imposta pela própria Garena.

**Parâmetros**

| Parâmetro  | Tipo   | Obrigatório | Descrição                     |
|------------|--------|-------------|-------------------------------|
| `key`      | string | ✅          | Key de autenticação           |
| `playerid` | number | ✅          | ID do jogador                 |
| `duration` | number | ✅          | Duração do spam (em segundos) |

**Exemplo de Requisição**

`/api/spam:player?key=SEU_TOKEN&playerid=13818210618&duration=20`

---

## 🧪 Status da API

- **Versão atual:** v1
- Endpoints em constante atualização
- Bugs conhecidos estão sendo corrigidos

---

## 📌 Observações Finais

- Utilize a API de forma responsável.
- Abusos podem resultar em banimento da key.
- Novos endpoints serão adicionados futuramente.
