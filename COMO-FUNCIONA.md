# Resumo:

Este arquivo se propõe a ser um resumo executivo de como a aplicação funciona. OBS.: feito por IA durante o processo de desenvolvimento da solução (etapa de estruturação técnica).

---

# 1) Texto polido — respostas às três perguntas (versão definitiva para o MVP)

### COMO VAI ACHAR A NOSSA SOLUÇÃO? (aquisição / outreach)

Nossa abordagem para encontrar e alcançar pessoas trans combina estratégias digitais e presenciais, com foco em redes já existentes que atendem o público:

* **Parcerias com organizações e serviços de referência** — estabelecer convênios ou parcerias com ONGs, coletivos LGBTQIA+, centros de atenção psicossocial (CAPS), clínicas (serviços de saúde mental e atenção à população trans), abrigos, centros de reabilitação e CRAS/CREAS. Essas instituições atuam como pontos de referência para divulgar a plataforma e indicar usuários.
* **Sistema outbound orientado por comunidades** — uma campanha proativa de contato (e-mail e mensagens para responsáveis/gestores das instituições parceiras) para apresentar a solução e pedir que repassem a informação aos atendidos. Esse fluxo é humano + automatizado: primeiro outreach por e-mail/telefone para organizações, depois suporte via equipe de campo / voluntários.
* **Integração com canais de fácil acesso (WhatsApp)** — usar WhatsApp (número institucional + bot) como primeiro ponto de contato, já que é o canal principal de comunicação para grande parte do público.
* **Eventos e espaços presenciais** — criação e apoio a encontros (grupos de partilha, rodas, oficinas) para apresentar a plataforma, treinar voluntários e gerar confiança comunitária.
* **Divulgação dirigida nas redes** — anúncios segmentados e conteúdo orgânico em grupos e páginas específicas para o público trans (com linguagem e imagens acolhedoras).
* **Estratégia "embaixadores"** — formar uma rede de pessoas trans em diferentes cidades que indiquem a plataforma e auxiliem novos usuários.

> Objetivo: priorizar confiança e presença em locais já frequentados pelo público, evitando “cold outreach” direto a indivíduos sem vínculo.

---

### COMO VAI SER O CADASTRO DESSA PESSOA? (fluxo de onboarding)

O cadastro será **progressivo, seguro e mobile-first**:

1. **Ponto de entrada simples — WhatsApp ou web mobile**

   * Usuário inicia conversa no WhatsApp (ou acessa o site mobile). Um bot IA faz um acolhimento breve: explica o propósito, pergunta se a pessoa quer ajuda para encontrar serviços e pede consentimento para coletar dados.
   * Importante: linguagem acolhedora, opção de falar com atendente humano e opção de navegar anonimamente por informações públicas.

2. **Cadastro mínimo inicial (coleta essencial)**

   * Campos iniciais mínimos: nome (ou apelido), faixa etária, estado/município, necessidade principal (ex.: retificação de registro; hormonioterapia; acolhimento por violência), nível de acesso à internet (sim/não) e preferência de contato.
   * Esses dados permitem recomendações imediatas sem exigir documentação.

3. **Cadastro estendido opcional (quando necessário)**

   * Caso a pessoa queira ajuda prática para iniciar um pedido (ex.: retificação), pediremos dados adicionais (CPF, telefone, endereço) **somente após consentimento explícito** e com explicação clara de por que tais dados são necessários.
   * Quando possível, permitir upload de documentos via interface segura e opcional.

4. **Autenticação via gov.br (opcional e segura)**

   * Oferecer login com GOV.BR para quem quiser (reduz tempo de preenchimento e permite pré-preenchimento de dados cadastrais), sempre com opção de não usar — o uso é **opcional** e só com consentimento. O gov.br disponibiliza mecanismos de autenticação (OAuth / OpenID Connect) para integrações com serviços externos. ([Serviços e Informações do Brasil][1])

5. **Perfis de usuário**

   * **Beneficiário**: pessoa trans que usa a plataforma; perfil com histórico, recomendações e tutoriais.
   * **Assistente social**: interface para profissionais/voluntários que registram usuários presencialmente e gerenciam atendimentos.
   * **Editor (admin / governo)**: painel para que agentes autorizados adicionem/atualizem benefícios e canais de atendimento (RAG / base de conhecimento).

6. **UX e usabilidade**

   * Mobile-first, textos curtos, botões grandes, linguagem simples, leitura em alto contraste e suporte para leitura em voz (acessibilidade).
   * Permitir “salvar rascunho” do cadastro para completar depois.

---

### A PARTIR DO CADASTRO, O QUE VEM DPS? (fluxo pós-cadastro / valor prático)

Depois do cadastro, o usuário entra em um **fluxo guiado e personalizável**:

1. **Análise de elegibilidade**

   * IA processa os dados mínimos e compara com a base de benefícios (RAG + regras) para gerar uma lista priorizada de serviços elegíveis (ex.: retificação civil, atendimento transexualizador no SUS, benefícios sociais, proteção em caso de violência).
2. **Painel individual com ações claras**

   * Para cada benefício: **descrição curta**, **passo a passo**, **documentos necessários**, **links diretos** (formularios, agendamento), **endereços/telefones** de referência e **prazo estimado**, além de **checklist** que o usuário pode marcar.
3. **Assistência ativa**

   * Opção de **assistente humano** (via WhatsApp/telefone) para quem precisa de ajuda pra preencher ou ir em órgão. Assistentes (profissionais/voluntários) terão fluxo próprio para registrar progresso e inserir notas.
4. **Histórico e acompanhamento**

   * Registro das interações, histórico de quais passos foram concluídos, documentos enviados (opcional) e mensagens recebidas. Não é um sistema oficial de tramitação do governo, mas serve como referência para o usuário organizar seu processo.
5. **Feedback e aprendizado contínuo**

   * Sempre que uma recomendação for usada com sucesso, o usuário pode avaliar e enviar feedback. Esses feedbacks alimentam o RAG e atualizam as instruções, além de criar métricas de efetividade.
6. **Escalabilidade para outros grupos**

   * O mesmo fluxo (onboarding mínimo → análise → painel de ações → acompanhamento) é reusável para outros públicos: só muda o conjunto de regras, a linguagem e canais de referência.

---

# 2) Recomendações técnicas rápidas (MVP: próximas horas)

### Arquitetura (alto nível)

* **Frontend**: PWA (React / Next.js) — mobile-first; permite instalação como app sem loja.
* **Bot / ingestão**: WhatsApp Business + provider (ex.: Meta/WhatsApp Cloud API ou Twilio) + camada de orquestração que conecta usuário ao chatbot IA.
* **Backend**: Node.js / NestJS (já familiar p/ você), REST/GraphQL, microserviços simples.
* **Auth**: JWT para sessões; opcional GOV.BR via OAuth 2.0 / OpenID Connect para quem quiser. ([Serviços e Informações do Brasil][1])
* **Base de dados**: PostgreSQL (dados relacionais), Redis (fila/cached states).
* **RAG / IA**: RAG pipeline para respostas (vetorização + banco de documentos oficiais). Versão inicial: regras simples + templates; evoluir para embeddings + LLM + verificação humana.
* **Upload/Docs**: S3-compatible with encryption at rest.
* **Admin/editor**: painel protegido para inserir/atualizar benefícios. Histórico de versões para auditar mudanças.

### Segurança & privacidade (essencial)

* **Consentimento explícito** antes de coletar dados sensíveis.
* **Minimização de dados**: só salvar o que for estritamente necessário.
* **Criptografia** em trânsito (TLS) e em repouso.
* **Pseudonimização**: quando possível, permitir uso com apelido/ID interno.
* **Política clara de retenção**: ex.: apagar dados pessoais após X meses de inatividade, a menos que o usuário peça permanência.
* **Fluxo de exclusão**: permitir que o usuário exclua conta/dados facilmente.
* **Registro de consentimento e logs** (apenas metadados) para auditoria.

### Métricas iniciais (MVP)

* Nº de usuários únicos alcançados (via parcerias)
* Nº de cadastros completos e cadastros mínimos
* Nº de recomendações com ação iniciada (clicou no passo a passo / downloads)
* Taxa de conversão via WhatsApp → cadastro
* NPS / satisfação do usuário e taxa de resolução (usuário conseguiu concluir o passo)

---

# 3) Ações imediatas para as próximas horas do hackathon (MVP mínimo viável)

1. **Criar fluxo WhatsApp → pequeno formulário** (bot que aceita respostas e persiste).
2. **Implementar cadastro mínimo** (nome/apelido, município, necessidade principal, consentimento).
3. **Montar 5 serviços prioritários** para pessoas trans (retificação, unidade SUS referência, programas de proteção, apoio psicossocial, guia de emergência) com passos manuais escritos.
4. **Construir painel simples** (React) que mostre a lista de recomendações geradas por regras (if/else) — sem LLM inicialmente.
5. **Criar tela de assistente** para registrar atendimento presencial (um formulário simples).
6. **Documentar o processo de integração com gov.br** como próxima etapa (para usar login opcional). ([Serviços e Informações do Brasil][1])

---

# 5) Sobre a sua dúvida específica: *"Quero pesquisar se é possível pegar dados cadastrais das pessoas por meio do login delas no site GOV.BR"*

Sim — o **gov.br** oferece mecanismos de autenticação centralizada (o “Login Único / Conta gov.br”) e disponibiliza integração via protocolos padronizados (OAuth 2.0 / OpenID Connect) para que aplicações possam solicitar autenticação e obter informações básicas do usuário com o consentimento dele. A integração geralmente exige registro do serviço e seguir o roteiro técnico de integração. ([Serviços e Informações do Brasil][1])

[1]: https://www.gov.br/governodigital/pt-br/estrategias-e-governanca-digital/transformacao-digital/ferramentas/autenticacao-gov.br?utm_source=chatgpt.com "Autenticação gov.br — Governo Digital"
