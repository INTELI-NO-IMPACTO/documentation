🎉 Modelos Criados e Aplicados no Supabase

  Estrutura Implementada:

  ✅ 1. Users (Atualizado)

  - id (PK)
  - email (unique, indexed)
  - name, social_name
  - cpf (unique, indexed)
  - password_hash
  - role: BENEFICIARIO | ASSISTENTE | ADMIN  # ✅ 3 roles conforme pedido
  - is_active
  - assistente_id (FK → users)  # Beneficiário vinculado a assistente
  - org_id (FK → orgs)          # Vínculo com ONG
  - created_at, updated_at
  - Relationships: chats, beneficiarios, org

  ✅ 2. Chats (NOVO)

  - id (PK)
  - user_id (FK → users, nullable)  # Pode ser NULL para anônimos
  - session_id (unique, indexed)     # ✅ Sessão anônima para chat
  - title, summary
  - is_active
  - created_at, updated_at
  - Relationships: user, messages

  ✅ 3. ChatMessages (NOVO)

  - id (PK)
  - chat_id (FK → chats)
  - role (user | assistant)
  - content (text)
  - message_metadata (JSON)  # Metadados opcionais
  - created_at
  - Relationship: chat

  ✅ 4. Articles (Atualizado)

  - id (PK)
  - title, slug (unique, indexed)
  - body_md (text)
  - link_doc  # ✅ Novo campo conforme requisito
  - link_image  # ✅ Novo campo conforme requisito
  - tags  # ✅ String de tags
  - status: DRAFT | PENDING | APPROVED | REJECTED
  - version  # Versionamento
  - author_id (FK → users)
  - approved_by_id (FK → users)
  - created_at, updated_at, approved_at

  ✅ 5. Orgs (Atualizado)

  - id (PK)
  - name, email (unique, indexed), description
  - invite_code (unique, indexed)  # ✅ Sistema de convites
  - verified, approved
  - approved_by_id
  - created_at, updated_at, verified_at, approved_at
  - Relationships: users, donations

  ✅ 6. Donations (NOVO)

  - id (PK)
  - donor_name, donor_email
  - org_id (FK → orgs)
  - amount, currency (default: BRL)
  - status: PENDING | COMPLETED | FAILED
  - message
  - people_impacted  # Impacto estimado
  - created_at, completed_at
  - Relationships: org, ledger_entries

  ✅ 7. DonationLedger (NOVO) - Sistema de Transparência

  - id (PK)
  - donation_id (FK → donations)
  - entry_type (created | completed | allocated | spent)
  - description
  - amount
  - ledger_metadata (JSON)
  - created_at (imutável)
  - Relationship: donation

  ✅ 8. RefreshTokens (NOVO) - Para JWT

  - id (PK)
  - user_id (FK → users)
  - token (unique, indexed)
  - expires_at
  - is_revoked, revoked_at
  - created_at

  ---
  📊 Estrutura de Relacionamentos:

  User (beneficiario)
    ├─ assistente_id → User (assistente)
    ├─ org_id → Org
    └─ chats → [Chat]

  Chat
    ├─ user_id → User (ou NULL para anônimos)
    └─ messages → [ChatMessage]

  Org
    ├─ users → [User]
    └─ donations → [Donation]

  Donation
    ├─ org_id → Org
    └─ ledger_entries → [DonationLedger]  # Transparência

  Article
    ├─ author_id → User
    └─ approved_by_id → User

  ---
  ✅ Tasks Concluídas:

  - Task 3 (Parcial): ✅ Modelos com RBAC (beneficiario, assistente, admin) + hash de senha
  - Estrutura de Chat: ✅ Chat + ChatMessage com suporte a sessão anônima
  - Base de Conhecimento: ✅ Articles com link-doc, tag, link-image, versão
  - Sistema de ONGs: ✅ Org com convites e aprovação
  - Sistema de Doações: ✅ Donations + DonationLedger (transparência)
  - JWT Infrastructure: ✅ RefreshToken model criado

  ---
  🎯 Próximas Etapas (Ainda Pendentes):

  1. Schemas Pydantic (Validação de Dados)

  Criar schemas para requests/responses de todos os endpoints

  2. Task 4 - Auth JWT Completa

  - Login, Refresh Token
  - Sessão anônima para chat
  - Middleware de autenticação
  - Permissões RBAC

  3. Task 5 - CRUD Beneficiários

  - Listar, criar, atualizar beneficiários
  - Vincular beneficiário a assistente

  4. Task 6 - CRUD ONGs

  - Sistema de convites com código
  - Validação de email

  5. Task 7 - Sistema de Emails

  - Configurar SMTP Gmail
  - Endpoints de envio de convites
  - Email de validação de ONGs

  6. Task 9 - Endpoints de Aprovação

  - Aprovar/rejeitar artigos (admin)
  - Aprovar/rejeitar ONGs (admin)

  7. Task 10 - Mock Doações

  - Criar doação
  - Registrar no ledger de transparência

  8. Task 11 - Métricas para LP

  - Total doado
  - Pessoas impactadas
  - Últimas doações
  - Criar mocks no banco de dados

  9. Task 12 - Logs de Chat

  - Salvar histórico de conversas
  - Endpoint de resumo por chat

  10. Task 13 - Seeds

  - Criar usuários de teste (admin, assistente, beneficiário)
  - Dados iniciais

  11. CRUD de Artigos.

  - Ao fazer POST de artigo, aceitar arquivo de fato e vincular o link com o campo correto da tabela.

  ---
  🚀 Como Verificar:

  # Ver logs do docker
  docker compose logs -f api

  # Conectar no banco Supabase
  # Acesse: https://app.supabase.com → SQL Editor

  # Ver tabelas criadas
  SELECT table_name
  FROM information_schema.tables
  WHERE table_schema = 'public';

  ---
  Quer que eu continue implementando as próximas tasks? Posso começar com:
  1. Schemas Pydantic
  2. Auth JWT completa
  3. CRUDs
  4. Sistema de emails
  5. Seeds

  Ou prefere revisar o que foi feito primeiro?

  Todos
  ☒ Criar/atualizar modelos do banco de dados
  ☒ Gerar e aplicar migrações
  ☐ Criar schemas Pydantic para validação
  ☐ Implementar autenticação JWT completa (Task 4)
  ☐ Implementar CRUDs (Tasks 5 e 6)
  ☐ Implementar sistema de emails (Task 7)
  ☐ Implementar endpoints de aprovação (Task 9)
  ☐ Implementar sistema de doações (Task 10)
  ☐ Implementar métricas (Task 11)
  ☐ Implementar logs de chat (Task 12)
  ☐ Criar seeds e usuários de teste (Task 13)