# 🗺️ Guia de Navegação - Help System

## 📋 Índice de Páginas

### 1. **Página Inicial - Mapa do Site** (`/`)
- 🎯 **O que é**: Página de boas-vindas com visão geral de todas as 11 páginas
- 🔗 **Como acessar**: Primeira página ao abrir o app
- ✨ **Recursos**: Cards visuais com todas as páginas disponíveis
- 🎬 **Ação**: Clique em "Acessar →" em qualquer card ou nos links de Login/Registro no rodapé

---

### 2. **Login** (`/login`)
- 🎯 **O que é**: Autenticação de usuários
- 🔗 **Como acessar**: Pelo Mapa do Site ou direto em `/login`
- ✨ **Recursos**:
  - Validação de e-mail
  - Campos: E-mail e Senha
  - Link para Registro
- 🧪 **Como testar**:
  1. Primeiro, vá para `/register` e crie uma conta
  2. Use as credenciais para fazer login
  3. Você será redirecionado para o Dashboard

**⚠️ IMPORTANTE**: Se você ainda não tem conta, clique em "Registre-se"

---

### 3. **Registro** (`/register`)
- 🎯 **O que é**: Cadastro de novos usuários
- 🔗 **Como acessar**: Link na página de Login ou direto em `/register`
- ✨ **Recursos**:
  - Validação de e-mail único
  - Campos: Nome, E-mail, Senha, Departamento
  - Dropdown de departamentos
- 🧪 **Como testar**:
  1. Preencha todos os campos
  2. Escolha um departamento
  3. Clique em "Cadastrar"
  4. Você será redirecionado para o Dashboard automaticamente

**Exemplo de dados para teste:**
- Nome: João Silva
- E-mail: joao@empresa.com
- Senha: 123456
- Departamento: TI

---

### 4. **Dashboard** (`/dashboard`) 🔒
- 🎯 **O que é**: Tela inicial pós-login com visão geral
- 🔗 **Como acessar**: Após login ou pelo menu
- ✨ **Recursos**:
  - Cards com estatísticas (Total, Pendentes, Em Andamento, Resolvidas)
  - Lista das 5 solicitações mais recentes
  - Menu de navegação no header
  - Botões de ação rápida
- 🧪 **Como testar**:
  1. Faça login
  2. Veja as estatísticas no topo
  3. Clique em "Nova Solicitação" para criar uma
  4. Clique em "Ver Todas" para ir para a listagem completa
  5. Clique em qualquer solicitação da lista para ver detalhes

---

### 5. **Criar Solicitação** (`/create-request`) 🔒
- 🎯 **O que é**: Formulário para criar novas perguntas/solicitações
- 🔗 **Como acessar**:
  - Botão "Nova Solicitação" no Dashboard
  - Botão "+ Criar" no menu de navegação
- ✨ **Recursos**:
  - Campos: Título, Descrição, Categoria
  - Dropdown de categorias (Técnico, RH, Financeiro, etc.)
  - Validação de campos obrigatórios
- 🧪 **Como testar**:
  1. Preencha o título (ex: "Como resetar minha senha?")
  2. Escreva a descrição detalhada
  3. Escolha uma categoria
  4. Clique em "Criar Solicitação"
  5. Você será redirecionado para o Dashboard

---

### 6. **Listagem de Solicitações** (`/requests`) 🔒
- 🎯 **O que é**: Tabela completa com todas as solicitações
- 🔗 **Como acessar**:
  - Botão "Ver Todas" no Dashboard
  - Ícone "List" no menu
- ✨ **Recursos**:
  - Filtros por: Título, Categoria, Colaborador, Status
  - Ordenação por data
  - Estatísticas em tempo real
  - Ações: Ver detalhes, Responder, Editar (se for o criador)
- 🧪 **Como testar**:
  1. Use os filtros para buscar solicitações
  2. Clique em "Ver" para ver detalhes
  3. Clique em "Responder" para adicionar uma resposta
  4. Clique em "Editar" (só aparece se você criou a solicitação)

---

### 7. **Responder Solicitação** (`/answer-request/:id`) 🔒
- 🎯 **O que é**: Página para visualizar detalhes e responder solicitações
- 🔗 **Como acessar**:
  - Clicando em uma solicitação no Dashboard
  - Botão "Responder" na listagem
- ✨ **Recursos**:
  - Detalhes completos da solicitação
  - Histórico de respostas
  - Formulário para adicionar nova resposta
  - Atualização de status
- 🧪 **Como testar**:
  1. Escolha uma solicitação existente
  2. Leia a descrição e respostas anteriores
  3. Escreva uma resposta
  4. Altere o status se necessário
  5. Clique em "Enviar Resposta"

---

### 8. **Editar Solicitação** (`/edit-request/:id`) 🔒
- 🎯 **O que é**: Editar solicitações que você criou
- 🔗 **Como acessar**:
  - Botão "Editar" na listagem (só aparece se você é o criador)
  - Botão "Editar" nos detalhes da solicitação
- ✨ **Recursos**:
  - Editar título, descrição, categoria e status
  - Opção de excluir solicitação
  - Validação de permissão (só o criador pode editar)
- 🧪 **Como testar**:
  1. Crie uma solicitação
  2. Vá para a listagem e clique em "Editar"
  3. Modifique os campos
  4. Clique em "Salvar Alterações"

---

### 9. **Perfil do Usuário** (`/profile`) 🔒
- 🎯 **O que é**: Página com estatísticas e informações do usuário
- 🔗 **Como acessar**:
  - Ícone "User" no header
  - Menu mobile
- ✨ **Recursos**:
  - Informações pessoais
  - Estatísticas (Total, Pendentes, Em Andamento, Resolvidas)
  - Gráfico de Pizza mostrando distribuição por status
  - Gráfico de Barras com respostas fornecidas
  - Taxa de resolução
  - Ações rápidas
- 🧪 **Como testar**:
  1. Crie algumas solicitações primeiro
  2. Clique no ícone de perfil no header
  3. Veja os gráficos interativos (passe o mouse sobre eles)
  4. Use as ações rápidas para navegar

---

### 10. **Configurações** (`/settings`) 🔒
- 🎯 **O que é**: Gerenciar dados pessoais e segurança
- 🔗 **Como acessar**:
  - Ícone "Settings" no header
  - Menu mobile
- ✨ **Recursos**:
  - Atualizar nome, e-mail e departamento
  - Alterar senha (com confirmação)
  - Zona de perigo: excluir conta
  - Sincronização com localStorage
- 🧪 **Como testar**:
  1. Clique em "Configurações" no header
  2. Atualize seus dados pessoais
  3. Teste a alteração de senha
  4. **CUIDADO**: Excluir conta é permanente!

---

### 11. **Notificações** (`/notifications`) 🔒
- 🎯 **O que é**: Centro de notificações do sistema
- 🔗 **Como acessar**:
  - Ícone "Bell" (sino) no header
  - Menu mobile
- ✨ **Recursos**:
  - Lista de notificações de:
    - Novas respostas às suas solicitações
    - Mudanças de status
  - Filtros: Todas / Não Lidas
  - Contador de notificações não lidas
  - Navegação direta para solicitações
  - Marcar como lida
- 🧪 **Como testar**:
  1. Crie uma solicitação
  2. Peça a outro usuário para respondê-la (ou use outra conta)
  3. Você receberá uma notificação
  4. Clique no sino no header
  5. Clique na notificação para ir direto para a solicitação

---

### 12. **Histórico de Atividades** (`/history`) 🔒
- 🎯 **O que é**: Linha do tempo de todas as suas atividades
- 🔗 **Como acessar**:
  - Ícone "History" (relógio) no header
  - Menu mobile
- ✨ **Recursos**:
  - Linha do tempo cronológica
  - Agrupamento por data
  - Filtros: Todas / Solicitações / Respostas
  - Ícones visuais por tipo de atividade
  - Navegação contextual
- 🧪 **Como testar**:
  1. Use o sistema (crie solicitações, responda, etc.)
  2. Clique no ícone de histórico no header
  3. Veja todas as suas atividades
  4. Use os filtros para ver só solicitações ou só respostas
  5. Clique em uma atividade para ir para a página correspondente

---

## 🚀 Passo a Passo para Testar Tudo

### **Teste Completo em 10 Minutos:**

1. **📍 Início** (`/`)
   - Abra o app → Veja o Mapa do Site
   - Clique em "Registre-se"

2. **✍️ Registro** (`/register`)
   - Crie uma conta com seus dados
   - Você será redirecionado automaticamente

3. **🏠 Dashboard** (`/dashboard`)
   - Veja a tela inicial
   - Clique em "Nova Solicitação"

4. **➕ Criar Solicitação** (`/create-request`)
   - Crie 2-3 solicitações diferentes
   - Volte para o Dashboard

5. **📋 Listagem** (`/requests`)
   - Clique em "Ver Todas"
   - Teste os filtros
   - Clique em "Responder" em uma solicitação

6. **💬 Responder** (`/answer-request/:id`)
   - Adicione uma resposta
   - Mude o status para "Em Andamento"

7. **👤 Perfil** (`/profile`)
   - Clique no ícone de perfil no header
   - Veja os gráficos com suas estatísticas

8. **⚙️ Configurações** (`/settings`)
   - Clique em "Settings" no header
   - Atualize seu nome ou departamento

9. **🔔 Notificações** (`/notifications`)
   - Clique no sino no header
   - Veja notificações de atividades

10. **📜 Histórico** (`/history`)
    - Clique no ícone de relógio
    - Veja toda sua linha do tempo

11. **🚪 Sair**
    - Clique no ícone de "Sair" no header
    - Você volta para o Mapa do Site

---

## 🎯 Rotas Disponíveis

| Rota | Página | Autenticação | Descrição |
|------|--------|--------------|-----------|
| `/` | Mapa do Site | ❌ Pública | Visão geral do sistema |
| `/login` | Login | ❌ Pública | Autenticação |
| `/register` | Registro | ❌ Pública | Cadastro |
| `/dashboard` | Dashboard | ✅ Protegida | Tela inicial |
| `/create-request` | Criar | ✅ Protegida | Nova solicitação |
| `/requests` | Listagem | ✅ Protegida | Todas as solicitações |
| `/answer-request/:id` | Responder | ✅ Protegida | Ver/Responder |
| `/edit-request/:id` | Editar | ✅ Protegida | Editar (só criador) |
| `/profile` | Perfil | ✅ Protegida | Estatísticas do usuário |
| `/settings` | Configurações | ✅ Protegida | Gerenciar conta |
| `/notifications` | Notificações | ✅ Protegida | Centro de notificações |
| `/history` | Histórico | ✅ Protegida | Linha do tempo |

---

## 🔧 Solução de Problemas

### ❌ "Não consigo acessar nenhuma página protegida"
**Solução**: Você precisa fazer login primeiro!
1. Vá para `/login`
2. Se não tem conta, clique em "Registre-se"
3. Faça login com suas credenciais

### ❌ "A página está em branco"
**Solução**: Verifique o console do navegador (F12)
1. Abra o DevTools (F12)
2. Vá para a aba "Console"
3. Veja se há erros
4. Tente limpar o localStorage: `localStorage.clear()`

### ❌ "Não vejo notificações"
**Solução**: Notificações são geradas quando há atividades
1. Crie uma solicitação
2. Responda a ela (ou peça a outro usuário)
3. As notificações aparecem automaticamente

### ❌ "Os gráficos não aparecem no Perfil"
**Solução**: Você precisa ter solicitações criadas
1. Crie pelo menos 1 solicitação
2. Os gráficos são gerados automaticamente
3. Recarregue a página do perfil

---

## 📱 Navegação Mobile

O sistema é totalmente responsivo!

- **No desktop**: Menu de ícones no header
- **No mobile**:
  - Clique no ícone "☰" (hambúrguer) no header
  - Menu lateral aparece com todas as opções
  - Clique em qualquer opção para navegar

---

## 💾 Persistência de Dados

Todos os dados são salvos no **localStorage** do navegador:

- `help_system_users` - Lista de usuários cadastrados
- `help_system_user` - Usuário logado atualmente
- `help_system_requests` - Todas as solicitações
- `help_system_activities` - Histórico de atividades
- `help_system_notifications` - Notificações

**Para limpar todos os dados:**
```javascript
localStorage.clear()
```

---

## ✅ Checklist de Funcionalidades

### 🔐 Autenticação
- [x] Login com validação de e-mail
- [x] Registro com e-mail único
- [x] Logout
- [x] Proteção de rotas
- [x] Persistência de sessão

### 📝 Solicitações
- [x] Criar solicitação
- [x] Listar todas
- [x] Filtrar por título, categoria, colaborador, status
- [x] Responder solicitação
- [x] Editar solicitação (só criador)
- [x] Excluir solicitação (só criador)
- [x] Atualizar status

### 👤 Perfil
- [x] Ver informações do usuário
- [x] Estatísticas completas
- [x] Gráfico de Pizza (distribuição por status)
- [x] Gráfico de Barras (respostas fornecidas)
- [x] Taxa de resolução
- [x] Ações rápidas

### ⚙️ Configurações
- [x] Atualizar nome
- [x] Atualizar e-mail
- [x] Atualizar departamento
- [x] Alterar senha
- [x] Excluir conta

### 🔔 Notificações
- [x] Notificações de novas respostas
- [x] Notificações de mudança de status
- [x] Filtro (Todas / Não Lidas)
- [x] Contador de não lidas
- [x] Marcar como lida
- [x] Navegação contextual

### 📜 Histórico
- [x] Linha do tempo de atividades
- [x] Agrupamento por data
- [x] Filtros (Todas / Solicitações / Respostas)
- [x] Ícones por tipo
- [x] Navegação contextual

### 🎨 Interface
- [x] Design moderno com gradientes
- [x] Responsivo (desktop e mobile)
- [x] Menu de navegação
- [x] Menu mobile hambúrguer
- [x] Toasts de feedback
- [x] Loading states

---

## 🎉 Sistema 100% Funcional!

Todas as 11 páginas estão implementadas e funcionando perfeitamente!

**Próximos passos sugeridos:**
1. Testar todas as funcionalidades usando este guia
2. Criar múltiplas contas para testar interações entre usuários
3. Explorar os gráficos e estatísticas
4. Testar a responsividade em diferentes tamanhos de tela

**Divirta-se explorando o Help System!** 🚀
