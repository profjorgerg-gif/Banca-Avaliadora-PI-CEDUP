# Banca Avaliadora – Projeto Interdisciplinar
**CEDUP Hermann Hering · EMIEP e Pós-Médio**

Plataforma para os professores avaliarem, em banca, os trabalhos do Projeto Interdisciplinar.
Funciona no celular, no tablet e no computador. Login com conta Google + matrícula.
Os dados ficam no Firebase (Firestore), compartilhados entre todos os professores.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | A plataforma completa |
| `firebase-config.js` | Dados de ligação com o seu projeto Firebase (**você preenche**) |
| `firestore.rules` | Regras de segurança (colar no Firebase Console) |
| `manifest.json`, `icon-192.png`, `icon-512.png` | Ícone e "Adicionar à tela inicial" no celular |

---

## PARTE 1 – Firebase Console

### 1. Criar o projeto
1. Acesse **https://console.firebase.google.com** com a conta Google da coordenação.
2. **Adicionar projeto** → nome: `banca-avaliadora-pi` → Continuar.
3. Google Analytics: pode **desativar** → **Criar projeto**.

### 2. Ativar o login com Google
1. Menu **Criação › Authentication** → **Vamos começar**.
2. Aba **Método de login** → **Google** → **Ativar**.
3. Escolha o **e-mail de suporte** → **Salvar**.

### 3. Criar o banco de dados (Firestore)
1. Menu **Criação › Firestore Database** → **Criar banco de dados**.
2. Local: **southamerica-east1 (São Paulo)** → Avançar.
3. Escolha **Iniciar no modo de produção** → **Criar**.

### 4. Publicar as regras de segurança
1. No Firestore, abra a aba **Regras**.
2. Apague todo o texto e cole o conteúdo do arquivo **`firestore.rules`**.
3. Clique em **Publicar**.

### 5. Cadastrar o coordenador (somente o primeiro, feito à mão)
No Firestore, aba **Dados** → **Iniciar coleção**:
- **ID da coleção:** `professores`
- **ID do documento:** a **matrícula** do coordenador (ex.: `123456`)
- Campos:

| Campo | Tipo | Valor |
|---|---|---|
| `nome` | string | Seu nome |
| `papel` | string | `coord` |
| `mods` | array | dois itens string: `EMIEP` e `POS` |
| `uid` | **null** | (sem valor) |
| `email` | **null** | (sem valor) |

> Atenção: em `uid` e `email` escolha o **tipo null**, e não a palavra "null" como texto.
> Os demais professores serão cadastrados depois, pela própria plataforma.

### 6. Registrar o app da Web e copiar a configuração
1. Clique na **engrenagem › Configurações do projeto** → aba **Geral**.
2. Em **Seus apps**, clique no ícone **`</>`** (Web).
3. Apelido: `Banca PI Web` (não marque Firebase Hosting) → **Registrar app**.
4. Copie os valores do bloco `firebaseConfig` (apiKey, authDomain, projectId…).

---

## PARTE 2 – GitHub

### 7. Criar o repositório
1. Em **https://github.com** → **New repository**.
2. Nome: `Banca-Avaliadora-PI-CEDUP` → **Public** → **Create repository**.

### 8. Enviar os arquivos
1. No repositório: **Add file › Upload files**.
2. Arraste **todos os arquivos** deste pacote → **Commit changes**.

### 9. Preencher o `firebase-config.js`
1. Clique no arquivo `firebase-config.js` → ícone do **lápis** (editar).
2. Substitua os valores pelos copiados no passo 6 → **Commit changes**.

> A `apiKey` do Firebase pode ficar visível: ela só identifica o projeto.
> A proteção dos dados é feita pelas regras do passo 4.

### 10. Ativar o GitHub Pages
1. **Settings › Pages**.
2. Source: **Deploy from a branch** → Branch: **main** e pasta **/(root)** → **Save**.
3. Aguarde 1 a 2 minutos. O endereço será:
   `https://SEU-USUARIO.github.io/Banca-Avaliadora-PI-CEDUP/`

---

## PARTE 3 – Ligar o GitHub ao Firebase

### 11. Autorizar o domínio
1. Firebase → **Authentication › Configurações › Domínios autorizados**.
2. **Adicionar domínio** → `SEU-USUARIO.github.io` → Adicionar.

### 12. Primeiro teste
1. Abra o endereço do passo 10 (no celular e no computador).
2. **Entrar com Google** → escolha a conta → digite a **matrícula do coordenador** (passo 5).
3. Devem aparecer as abas: Minhas avaliações, Trabalhos e banca, Resultados, Tutoriais.

### 13. Colocar em uso
1. **Trabalhos e banca:** cadastre os professores (nome, matrícula, perfil e modalidades).
2. Cadastre os trabalhos e marque os professores de cada banca.
3. **Tutoriais:** baixe o guia em PDF ou copie para o WhatsApp e envie aos professores junto com o link.

---

## Como funciona o acesso
- O professor entra com **qualquer conta Google**.
- No **primeiro acesso** digita a matrícula: a conta fica **vinculada** a ela.
- Nos próximos acessos, basta escolher a mesma conta.
- Para trocar de conta: coordenação do PI → **Desvincular conta**.
- Cada professor vê somente os trabalhos da sua banca e das modalidades liberadas.
- Ficha enviada fica bloqueada; só a coordenação do PI reabre (Resultados › Fichas da banca).

## Funcionalidades (perfil Coordenação do PI)
- **Coordenação por modalidade:** o coordenador do PI vê e gerencia só as modalidades marcadas no seu cadastro (EMIEP, Pós-Médio ou as duas).
- **Trabalhos e banca:** cadastro manual ou **importação de PDFs/ZIP** (lê nome do negócio, turma e integrantes da capa e folha de rosto); turma sugerida (para arquivos que não informam a turma); data e local de apresentação individuais para cada trabalho na conferência (ou em branco, para definir depois); banca opcional, vinculada depois em "Editar"; lista em abas por modalidade, ordenada por data, com busca.
- **Painel do dia:** acompanhamento em tempo real das bancas do dia (trabalhos, bancas concluídas, fichas enviadas e pendentes, por sala e avaliador).
- **Resultados:** abas EMIEP | Pós-Médio e abas por data de apresentação; **Relatório da banca – com notas (PDF)**, **Parecer para as equipes – sem notas (PDF)** (recomendações + considerações) e **Baixar Excel (.xlsx)**.
- **Ficha do avaliador:** notas por critério, cronômetro (EMIEP), **Recomendações** para marcar (opcional), **Considerações para a equipe** e **Observações internas** (opcionais).
- **Minhas avaliações:** aviso de prazo (banca de hoje, próxima banca e fichas atrasadas), abas por data e situação Atrasada.
- **Certificados (opcional):** abas por modalidade e por data; configuração separada por modalidade (média mínima, cidade, coordenador do PI que assina); modelo com lacunas.
- **Tutoriais e Ajuda:** guia do avaliador (PDF/WhatsApp), 15 vídeos narrados (pasta `tutoriais/`).
- **Backup:** baixar backup completo (.json) e Excel; **encerrar o ano letivo** (apaga trabalhos e fichas da modalidade, mantém professores e configurações); restaurar backup. Ao encerrar o ano, o resumo (médias e situação dos alunos) vai para o Histórico.
- **Histórico:** consulta dos anos anteriores sem restaurar backup, com busca, Excel por ano e importação de backups antigos.

## Problemas comuns
| Mensagem | Solução |
|---|---|
| "Configuração pendente" | Preencher o `firebase-config.js` (passo 9) |
| "Este endereço ainda não foi autorizado" | Adicionar o domínio (passo 11) |
| "Matrícula não encontrada" | Conferir o ID do documento em `professores` (sem espaços) |
| "Sem permissão" ao vincular o coordenador | `uid` e `email` precisam ser do **tipo null** (passo 5); regras publicadas (passo 4) |
| "Sem permissão" ao salvar a configuração do certificado | Publicar as regras atuais do `firestore.rules` (bloco `config`) |
| Histórico não grava / "Sem permissão" no Histórico | Publicar as regras atuais do `firestore.rules` (bloco `historico`) |
| Login não abre no celular | Permitir pop-ups ou tentar de novo (a plataforma usa redirecionamento automaticamente) |

## Atualizações
Para atualizar a plataforma, envie o novo `index.html` em **Add file › Upload files** (substitui o anterior).
**Não substitua** o `firebase-config.js` já preenchido.

## Custos
O plano gratuito do Firebase (Spark) é suficiente para o uso da escola.
