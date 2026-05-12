# Prompt Codex — SimpleSupport

Este arquivo contém o prompt principal usado para orientar a implementação do projeto no Codex.

## Produto

SimpleSupport é um SaaS de helpdesk simples para pequenos negócios registrarem e acompanharem chamados, solicitações, clientes, comentários e atendimentos.

## Stack obrigatória

- Laravel 13
- Vue.js 3
- TypeScript
- MySQL
- Tailwind CSS
- Vite
- Inertia.js

## Regras principais

- Seguir SOLID e Clean Code.
- Usar Controllers finos.
- Usar Services para regras de negócio.
- Usar Form Requests para validação.
- Usar Policies para autorização.
- Usar Enums para status de chamados, prioridades, visibilidade de comentários e roles.
- Criar painel admin.
- Criar CRUD de planos.
- Criar pelo menos um Plano Gratuito.
- Criar SEO básico.
- Criar `public/robots.txt`.
- Criar `public/sitemap.xml`.
- Criar manual em Markdown.
- Preparar deploy para VPS Hostinger KVM 1 com CloudPanel, Nginx, PHP-FPM, MySQL e Cloudflare.

## Observação importante

O MVP não deve implementar e-mail inbound, WhatsApp API ou automações complexas. O foco é registrar, acompanhar e organizar chamados de forma simples.

## Prompt completo

Você é um especialista em arquitetura SaaS com Laravel 13, Vue.js 3, TypeScript, MySQL, SOLID, Clean Code e sistemas de atendimento.

Crie um SaaS chamado "AtendeSimples", um helpdesk simples para pequenos negócios controlarem solicitações, chamados e atendimentos internos/externos.

Stack:
- Laravel 13
- Vue.js 3
- TypeScript
- MySQL
- Tailwind CSS
- Vite
- Inertia.js com Vue 3
- Autenticação compatível com Laravel 13

Objetivo:
Permitir que pequenos negócios registrem chamados, acompanhem status, categorizem demandas e respondam clientes de forma organizada.

Personas:
1. Pequena empresa de TI.
2. Assistência técnica.
3. Agência ou freelancer com suporte recorrente.
4. Pequeno SaaS que precisa controlar chamados.
5. Prestador de manutenção.

Funcionalidades:
- Cadastro/login.
- Dashboard:
  - chamados abertos;
  - chamados em andamento;
  - chamados aguardando cliente;
  - chamados resolvidos;
  - chamados atrasados;
  - limite do plano.
- CRUD de clientes.
- CRUD de chamados.
- Chamado deve conter:
  - cliente;
  - título;
  - descrição;
  - categoria;
  - prioridade;
  - status;
  - responsável opcional;
  - prazo;
  - origem;
  - observações internas.
- Status:
  - aberto;
  - em andamento;
  - aguardando cliente;
  - aguardando terceiro;
  - resolvido;
  - encerrado;
  - cancelado.
- Prioridades:
  - baixa;
  - média;
  - alta;
  - crítica.
- Comentários no chamado.
- Comentários internos e externos.
- Anexos.
- Link público para cliente acompanhar chamado.
- Formulário público de abertura de chamado, configurável por usuário/plano.
- Notificações internas simples no sistema.
- Cores configuráveis por variáveis.

Painel admin:
- Role admin.
- CRUD de planos.
- CRUD de usuários.
- Alteração manual de plano.
- Configurações globais:
  - nome;
  - domínio;
  - e-mail;
  - cores;
  - SEO;
  - limites.
- Relatórios:
  - usuários por plano;
  - chamados criados;
  - chamados por status.

Planos:
- Gratuito:
  - até 20 chamados por mês;
  - 1 usuário operacional;
  - sem formulário público.
- Pro:
  - até 300 chamados por mês;
  - formulário público;
  - anexos.
- Plus:
  - chamados ilimitados;
  - mais usuários;
  - personalização visual.

SEO:
- Home.
- Recursos.
- Preços.
- Termos.
- Privacidade.
- Implementar metatags, canonical, Open Graph, Twitter Card.
- Schema.org SoftwareApplication.
- Criar public/robots.txt.
- Criar public/sitemap.xml.
- Não indexar chamados, links públicos com token, dashboard ou admin.

Arquitetura:
- Services:
  - TicketService;
  - TicketCommentService;
  - PlanLimitService;
  - PublicTicketService.
- Form Requests.
- Policies.
- Enums:
  - TicketStatus;
  - TicketPriority;
  - CommentVisibility;
  - UserRole.
- Seeders:
  - admin;
  - planos;
  - configurações.
- Factories.
- Testes:
  - criação de chamado;
  - limite do plano gratuito;
  - comentário interno não aparece no link público;
  - usuário não acessa chamado de outro usuário;
  - admin altera plano.

Entidades:
- User
- Plan
- UserPlan
- Customer
- Ticket
- TicketCategory
- TicketComment
- TicketAttachment
- TicketPublicToken
- AppSetting

Manual:
- Criar docs/MANUAL.md.
- Explicar:
  - criação de clientes;
  - abertura de chamado;
  - status;
  - comentários internos/externos;
  - link público;
  - formulário público;
  - planos;
  - admin.
- Criar README.md.
- Criar docs/DEPLOY.md para VPS Hostinger KVM 1.

Não implementar e-mail inbound, WhatsApp API ou automações complexas no MVP. Preparar arquitetura para futura evolução.

### Regras globais do projeto:

1. Stack obrigatória:
   - Laravel 13
   - Vue.js 3
   - TypeScript
   - MySQL
   - Tailwind CSS
   - Vite

2. Arquitetura:
   - Seguir SOLID, Clean Code e separação de responsabilidades.
   - Controllers devem ser finos.
   - Usar Form Requests para validação.
   - Usar Policies para autorização.
   - Usar Services/Actions para regras de negócio.
   - Usar Enums para status, roles e tipos fixos.
   - Usar migrations com foreign keys, índices e constraints.
   - Usar seeders para dados iniciais.
   - Usar factories e testes mínimos.

3. SaaS:
   - Todo projeto deve ter planos.
   - Deve existir no mínimo Plano Gratuito.
   - Planos devem ser configuráveis pelo painel admin.
   - Admin deve poder alterar plano do usuário manualmente.
   - Não implementar pagamento online no MVP.
   - Preparar estrutura para futura integração com cobrança.

4. Admin:
   - Criar role admin.
   - Criar painel admin protegido.
   - Admin deve gerenciar usuários, planos e configurações globais.
   - Admin deve visualizar relatórios básicos.

5. SEO:
   - Criar páginas públicas:
     - Home
     - Recursos
     - Preços
     - Termos de Uso
     - Política de Privacidade
   - Implementar title, meta description, canonical, Open Graph e Twitter Card.
   - Criar Schema.org SoftwareApplication quando aplicável.
   - Criar public/robots.txt.
   - Criar public/sitemap.xml.
   - Não indexar rotas autenticadas, admin, dashboard ou dados privados.

6. Front-end:
   - Usar Vue 3 com TypeScript.
   - Componentizar telas e elementos reutilizáveis.
   - Usar Tailwind CSS.
   - Cores principais devem ser configuráveis via variáveis CSS.
   - Evitar cores hardcoded espalhadas no projeto.
   - Criar layout público, layout autenticado e layout admin.

7. Deploy:
   - Preparar para VPS KVM 1 da Hostinger com Nginx, PHP-FPM, MySQL e Node.
   - Criar docs/DEPLOY.md.
   - Documentar:
     - composer install
     - npm install
     - npm run build
     - php artisan migrate --seed
     - php artisan storage:link
     - permissões
     - configuração .env
     - cache de config, routes e views

8. Documentação:
   - Criar / Atualizart README.md técnico.
   - Criar / Atualizart docs/MANUAL.md para uso do sistema.
   - Criar / Atualizart docs/ROADMAP.md com melhorias futuras.
   - Criar / Atualizart docs/DEPLOY.md.

9. Segurança:
   - Isolar dados por usuário.
   - Nunca permitir que um usuário acesse dados de outro.
   - Validar permissões via Policies.
   - Proteger rotas admin.
   - Não expor dados privados no sitemap.
   - Não indexar páginas privadas.

10. Qualidade:
   - Criar testes mínimos para regras principais.
   - Evitar overengineering.
   - Priorizar MVP funcional, limpo, simples e evolutivo.