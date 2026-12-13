# Contratos REST · Base hospitalar 0.4.0

Catálogo alinhado ao [OpenAPI](openapi-mvp.yaml). Base direta `/api/v1`; contexto, erros e limites em [padrões da API](README.md). Permissões acumuladas continuam sujeitas ao par perfil–setor. `x-permissions` indica requisitos combinados quando há mais de um; a extensão é informativa, não substitui o servidor.

| Método e rota | Permissão/condição | Sucesso |
|---|---|---|
| `POST /tenants` | fixture isolada (normalmente 404) | 201 |
| `POST /auth/login` | pública/token específico | 200 |
| `POST /auth/refresh` | pública/token específico | 200 |
| `POST /auth/logout` | sessão válida | 204 |
| `GET /auth/me` | sessão válida | 200 |
| `POST /auth/switch-tenant` | sessão válida | 200 |
| `POST /auth/password-recovery` | pública/token específico | 202 |
| `POST /auth/password-reset` | pública/token específico | 204 |
| `GET /tenants/current` | tenant:read | 200 |
| `PATCH /tenants/current` | tenant:update | 200 |
| `GET /memberships` | tenant:manage_members | 200 |
| `PATCH /memberships/{id}` | status: manage_members; roles: manage_roles | 200 |
| `POST /memberships/invitations` | tenant:manage_members + tenant:manage_roles | 201 |
| `POST /memberships/invitations/accept` | pública/token específico | 204 |
| `GET /patients` | patient:read | 200 |
| `POST /patients` | patient:create | 201 |
| `GET /patients/{id}` | patient:read | 200 |
| `PATCH /patients/{id}` | patient:update | 200 |
| `POST /patients/{id}/archive` | patient:archive + account:decide | 204 |
| `POST /patients/{id}/reactivate` | patient:update | 204 |
| `GET /resources` | resource:read | 200 |
| `POST /resources` | resource:manage | 201 |
| `GET /resources/{id}` | resource:read | 200 |
| `PATCH /resources/{id}` | resource:manage | 200 |
| `POST /resources/{id}/deactivate` | resource:manage | 204 |
| `GET /appointments` | appointment:read | 200 |
| `POST /appointments` | appointment:create | 201 |
| `GET /appointments/{id}` | appointment:read | 200 |
| `PATCH /appointments/{id}` | appointment:update | 200 |
| `POST /appointments/{id}/confirm` | appointment:confirm | 200 |
| `POST /appointments/{id}/cancel` | appointment:cancel + account:decide | 200 |
| `POST /appointments/{id}/complete` | appointment:complete | 200 |
| `POST /appointments/{id}/no-show` | appointment:mark_no_show | 200 |
| `GET /files` | file:read e leitura do proprietário | 200 |
| `POST /files` | file:upload e leitura do proprietário | 201 |
| `GET /files/{id}/download` | file:read e leitura do proprietário | 200 |
| `DELETE /files/{id}` | file:remove e leitura do proprietário | 204 |
| `GET /reports/{type}` | report:read e leitura da fonte | 200 |
| `GET /audit-events` | audit:read | 200 |
| `GET /exports` | report:export e leitura da fonte | 200 |
| `POST /exports` | report:export e leitura da fonte | 202 |
| `GET /exports/{id}` | report:export e leitura da fonte | 200 |
| `GET /exports/{id}/download` | report:export e leitura da fonte | 200 |
| `POST /patients/duplicates` | patient:create | 200 |
| `GET /sectors` | tenant:read | 200 |
| `POST /sectors` | tenant:manage_roles | 200 |
| `GET /sectors/current-permissions` | authenticated | 200 |
| `GET /sectors/memberships/{id}` | tenant:manage_roles | 200 |
| `PUT /sectors/memberships/{id}` | tenant:manage_roles | 200 |
| `POST /patients/provisional` | patient:create | 201 |
| `POST /patients/{id}/regularize` | patient:update | 200 |
| `GET /attendances` | patient:read | 200 |
| `POST /attendances` | patient:create | 201 |
| `PATCH /attendances/{id}/responsible` | patient:update | 200 |
| `GET /cancellation-requests` | patient:read | 200 |
| `POST /cancellation-requests` | patient:create | 201 |
| `POST /cancellation-requests/{id}/decision` | account:decide | 200 |
| `GET /attendances/{id}/guide-drafts` | patient:read | 200 |
| `POST /guide-drafts` | patient:create | 201 |

## Semântica hospitalar

- Novos convites removem pares antigos; omitir `assignments` concede zero acesso operacional. TI cria setor e substitui pares, inclusive lista vazia. O par não concede outro setor por combinação de perfis.
- Regularizar mantém os vínculos da ficha provisória. `hasCpf=true` exige CPF válido; `false` exige `document` vazio. Nome/nascimento/contato e declaração são exigidos na regularização; cadastro provisório não inventa identificação.
- Entrada espontânea não exige agendamento. Regime, caráter e forma de atendimento são rótulos internos; atribuir responsável não gera solicitação profissional.
- Recepção solicita cancelamento; contas decide. Aprovar arquiva atendimento ou cancela agendamento, preservando histórico. Pedido duplicado pendente retorna 409. Contas vê pedidos do setor; demais usuários veem os próprios.
- A lista de atendimentos oculta arquivados para quem não pode decidir contas. A consulta de rascunhos respeita o mesmo acesso ao atendimento.
- Cada gravação cria outro rascunho. Campos incompletos são permitidos; itens, tipos, tamanhos e campos desconhecidos são verificados. Particular não admite rascunho de guia de convênio.
- Arquivos legados pertencem a paciente/agendamento. Anexos novos do atendimento têm classificação e versões próprias; não são acessíveis pelas rotas legadas. Downloads são bytes autorizados, sem URL pública/assinada.
- Exportações são genéricas, solicitadas/baixadas pelo usuário autorizado no contexto; não há PDF SP/SADT nem transmissão externa.

## Limites de uso

Os testes HTTP são cenários selecionados da implementação; o catálogo não declara que todas as combinações de papéis/estados foram executadas. Use o contrato do commit em execução, não uma cópia antiga. Primeiro acesso/SMTP usa provisionamento por comando; cadastro fixture é somente infraestrutura de testes.

## Anexos vinculados ao atendimento

| Método e rota | Requisito no contexto | Sucesso |
|---|---|---|
| `GET /attendances/{id}/attachments` | patient:read + leitura de categoria no setor | 200 |
| `POST /attendances/{id}/attachments` | patient:read + upload da categoria | 201 |
| `GET /attendance-attachments/{id}/versions` | patient:read + leitura da categoria | 200 |
| `POST /attendance-attachments/{id}/versions` | patient:read + leitura/upload da categoria + expectedVersion | 201 |
| `GET /attendance-attachments/{id}/versions/{version}/download` | patient:read + leitura da categoria | 200 binário |
| `DELETE /attendance-attachments/{id}` | patient:read + leitura/remoção da categoria + motivo | 204 |

Upload e substituição usam multipart. Nova versão exige motivo e versão esperada; divergência retorna 409. Classificação e vínculo são imutáveis; versões/retirada preservam os registros. [Política de categorias e limites](../product/attendance-attachments.md). Atendimento arquivado requer também account:decide e não admite escrita.
