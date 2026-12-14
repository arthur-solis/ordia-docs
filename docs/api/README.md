# API · Base hospitalar

Contrato **0.4.0**, alinhado às 65 operações dos controladores da referência de implementação. Disponibilidade depende da versão e configuração em execução; não é contrato de integração com operadora.

## Fontes e cópias

- [OpenAPI](openapi-mvp.yaml): JSON válido como YAML, com schemas e respostas HTTP.
- [Catálogo REST](mvp-contracts.md): operações e permissões.
- [Ambiente local com dados fictícios](../operations/local-demo.md).

A aplicação mantém cópias idênticas em `docs/api/openapi-mvp.yaml` e `scripts/openapi-contract.json`. O repositório público mantém a mesma especificação documental. A CI da aplicação confere cópias locais e cobertura das rotas dos controladores; a CI documental valida a sintaxe e os links. Sincronizar os dois repositórios ao alterar o contrato.

## Contexto, acesso e dados

- API direta: `/api/v1` e Bearer token. Proxy da interface: `/api` com cookies HttpOnly; não expor o token no navegador nem confundir as duas respostas de login.
- Instituição deriva da sessão. `X-Ordia-Sector` é contexto candidato, validado no servidor; ausente usa Geral e não dispensa autorização. Listar setor não concede permissão operacional.
- TI administra instituição/vínculos, sem acesso assistencial automático. Alterar `roles` administra somente `HOSPITAL_IT` ou lista vazia; acessos operacionais usam pares explícitos em `PUT /sectors/memberships/{id}`.
- `POST /tenants` é fixture legada, desabilitada por padrão: payload válido retorna **404**. Não é cadastro de hospital disponível ao funcionário. Operador provisiona por comando local e primeira TI recebe convite.
- Cadastro normal exige nome, nascimento não futuro e contato. Provisório dispensa identificação desconhecida; regularização exige `hasCpf` booleano explícito, preserva a ficha e não faz mesclagem. Documento já existente bloqueia com 409.
- Datas de calendário são `YYYY-MM-DD`; timestamps são UTC. Horários de disponibilidade são locais no fuso IANA da instituição.
- Rascunho de guia permanece `DRAFT`, `NOT_QUERIED`, `NOT_REQUESTED` e `transmissionAvailable=false`. Dados internos não são códigos/mensagens ANS validados.
- Atendimento/pedido/rascunho: até 100, sem paginação ampliada. Pacientes, relatórios e auditoria paginam; não assumir paginação em toda listagem.

## Status

| Situação | HTTP |
|---|---:|
| Credencial ausente/inválida ou sessão inativa | 401 |
| Permissão/contexto insuficiente | 403 |
| Recurso inexistente/fora do escopo; cadastro fixture desabilitado | 404 |
| Conflito de estado, integridade ou pedido pendente duplicado | 409 |
| JSON/parâmetro inválido | 400 |
| Validação de negócio/DTO | 422 |
| Arquivo acima do limite | 413 |
| Limite temporário | 429 |
| Dependência não configurada/indisponível | 503 |

Erros usam `code`, `message`, `traceId` e `fields` quando aplicável. Duplicidade de pedido pendente pode retornar `CANCELLATION_PENDING`. Não retornar stack trace, SQL ou credenciais. Há mutações hospitalares com sucesso **200 e corpo vazio**, conforme o servidor; não pressupor 204 nem tentar interpretar JSON nesses casos.

## Verificação

Na aplicação, `node scripts/check-api-contract.mjs` compara as cópias e as operações dos controladores. `python scripts/validate_api_contract.py` valida OpenAPI, entradas válidas e respostas reais contra schemas, inclusive recusas de acesso, CPF explícito, guia e decisão interna. Esse último roteiro exige servidor local isolado com fixture de cadastro explicitamente habilitada, como na CI; **não habilitar essa fixture para o roteiro de primeiro acesso/SMTP**.

A verificação estática de rotas não prova o formato de todo payload. Os cenários HTTP não cobrem todas as combinações de perfil, estado e dado. SMTP/ClamAV reais são verificados pelo roteiro local separado; sintaxe OpenAPI válida não certifica conformidade TISS ou produção.

## Anexos do atendimento

Categorias e versões usam permissões próprias, além de patient:read e contexto autorizado. Recepção recebe cadastral; profissional recebe assistencial; contas recebe convênio/cobrança; gestão recebe cadastral. TI, administrador legado e auditoria não ganham essas categorias automaticamente. Arquivado exige também account:decide para consultar e rejeita escrita. Arquivos legados não são reclassificados. Veja a [política e o ciclo de versões](../product/attendance-attachments.md).
