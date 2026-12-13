# Estado de implementação · Base hospitalar do TCC

Revisão documental: **13/12/2026 (America/Cuiaba)**. Referência conferida: [main de ordia-application, commit `4b5e2a4`](https://github.com/arthur-solis/ordia-application/commit/4b5e2a4a8f152cdaefa49c701554dda982769bc1). Substitui a fotografia de novembro; o histórico permanece no Git. O [PR #20](https://github.com/arthur-solis/ordia-application/pull/20) e as atualizações de dependências #17, #18, #21, #22 e #23 foram integrados.

**A base administrativa hospitalar está integrada e teve validação local e automatizada. O sistema hospitalar completo e o TCC não estão concluídos.** A próxima etapa é consolidar os contratos e a reprodução do ambiente e seguir com os incrementos de documentos, conforme o [backlog](implementation-backlog.md). Gravação e apresentação acadêmica não são o próximo bloqueio de implementação.

## Como ler o estado

- **Integrado:** comportamento presente na main fixada e com evidência indicada; não significa que todos os critérios visuais ou operacionais estejam encerrados.
- **Parcial:** existe uma base utilizável, mas faltam requisitos do planejamento.
- **Pendente:** não foi encontrada a entrega no escopo conferido, ou sua validação continua aberta.
- **Evidência:** código, execução de CI ou resultado local identificado abaixo. **Inferência:** prioridade proposta para organizar o trabalho; não é nova aprovação de escopo pelo autor/orientador.

## Situação por domínio

| Domínio | Estado na main | O que funciona e o que falta |
|---|---|---|
| Identidade e sessão | Integrado | Login, refresh rotacionado, logout, recuperação/reset e troca de instituição. Cadastro público de hospital desabilitado por padrão; a opção de cadastro inicial da API fica restrita às fixtures habilitadas explicitamente nos testes. Não confundir esse modo com o primeiro acesso de funcionários. |
| Hospital e primeira TI | Integrado; validado localmente | Operador provisiona hospital por comando sem servidor HTTP e gera convite; primeira TI aceita o link e define sua senha. Sem painel de operador, sem entrega de e-mail externo homologada. |
| Equipe e setores | Integrado | Pares explícitos perfil–setor; TI administra contas sem ganhar acesso assistencial automaticamente. Reconvite remove atribuições antigas. V011 permite descoberta de setores pelos perfis operacionais. Matriz completa de combinações e validação visual continuam a revisar. |
| Pacientes | Integrado na base administrativa | Ficha única na instituição, número interno, busca por nome/documento/número, CPF quando declarado, documento alternativo, provisório e regularização na mesma ficha. Não há mesclagem de fichas; documento já cadastrado exige conferência. |
| Recursos e agenda | Integrado; planejamento parcial | Profissional/sala/equipamento, disponibilidade, bloqueios, conflitos e ciclo da agenda. Recursos continuam vinculados ao setor; compartilhamento entre setores ainda não foi entregue. |
| Atendimento | Integrado na base administrativa | Registro independente do agendamento, entrada espontânea, regime, caráter, forma de atendimento e atribuição administrativa do médico responsável. Não equivale a prontuário clínico, internação/leitos ou solicitação profissional emitida pelo sistema. |
| Cancelamento e arquivamento | Integrado na base interna | Recepção solicita com justificativa; Gestão de contas decide no setor autorizado e preserva o registro. Cancelamento/arquivamento exigem autorização de contas no servidor; pedido duplicado pendente retorna 409. Não é cancelamento de guia na operadora. |
| Guia SP/SADT | Parcial | Rascunho vinculado ao atendimento, dados de conferência e itens; cada gravação preserva o rascunho anterior. Troca de atendimento limpa o formulário e confirma descarte. Elegibilidade fica não consultada e autorização não solicitada; sem transmissão. Faltam ciclo completo de guia, solicitação profissional estruturada e validações específicas da mensagem. |
| Arquivos | Parcial | Anexos privados criptografados de paciente/agendamento, inspeção antes da gravação, autorização, limites e remoção lógica. ClamAV real aceitou PNG benigno na validação local. Faltam vínculo ao atendimento, categorias, versões e acesso por categoria/contexto. |
| Relatórios e PDF/CSV | Parcial | Exportações genéricas de pacientes, agenda e auditoria com geração assíncrona, escopo e download autorizado. CSV/PDF genéricos foram baixados localmente. Não há gerador de PDF de conferência SP/SADT. |
| Auditoria e histórico | Parcial | Eventos transacionais de identidade e negócio, incluindo os novos fluxos. Falta consulta administrativa consolidada do atendimento e ampliação dos acessos sensíveis conforme o planejamento. |
| Interface | Parcial | Paleta azul/turquesa e componentes dos novos fluxos integrados. Marca original, biblioteca completa, acessibilidade e responsividade global não estão concluídas. Testes de navegador não equivalem a homologação manual de todas as telas. |
| Contratos e operação | Parcial | Backend, frontend, contêineres, inventário OSV e varredura de segredos têm evidências de CI. OpenAPI dos dois repositórios ainda omite as novas rotas hospitalares. Compose padrão sobe somente MySQL. NVD e armazenamento de artefatos continuam com pendências próprias. |

Os pacientes compartilham a ficha administrativa **dentro da instituição**. Isso não significa liberar todos os dados assistenciais por setor. Recursos, agenda, atendimentos, pedidos, exportações e eventos novos usam o contexto autorizado. O cabeçalho de setor escolhe um contexto, mas não concede acesso.

## Evidências verificáveis

O código da aplicação é privado: os links exigem acesso; esta página não reproduz seu código.

### Código integrado

- Acesso: [comando do operador](https://github.com/arthur-solis/ordia-application/blob/4b5e2a4a8f152cdaefa49c701554dda982769bc1/backend/src/main/java/br/com/ordia/tenancy/ProvisionHospitalCommand.java), [provisionamento](https://github.com/arthur-solis/ordia-application/blob/4b5e2a4a8f152cdaefa49c701554dda982769bc1/backend/src/main/java/br/com/ordia/tenancy/HospitalProvisioning.java), [autorização](https://github.com/arthur-solis/ordia-application/blob/4b5e2a4a8f152cdaefa49c701554dda982769bc1/backend/src/main/java/br/com/ordia/shared/security/DomainAccess.java).
- Equipe: [setores e pares](https://github.com/arthur-solis/ordia-application/blob/4b5e2a4a8f152cdaefa49c701554dda982769bc1/backend/src/main/java/br/com/ordia/tenancy/SectorController.java), [convites e vínculos](https://github.com/arthur-solis/ordia-application/blob/4b5e2a4a8f152cdaefa49c701554dda982769bc1/backend/src/main/java/br/com/ordia/tenancy/MembershipService.java), [V011](https://github.com/arthur-solis/ordia-application/blob/4b5e2a4a8f152cdaefa49c701554dda982769bc1/backend/src/main/resources/db/migration/V011__operational_sector_discovery.sql).
- Pacientes: [cadastro e regularização](https://github.com/arthur-solis/ordia-application/blob/4b5e2a4a8f152cdaefa49c701554dda982769bc1/backend/src/main/java/br/com/ordia/patients/PatientService.java).
- Atendimento, pedidos e rascunhos: [serviço hospitalar](https://github.com/arthur-solis/ordia-application/blob/4b5e2a4a8f152cdaefa49c701554dda982769bc1/backend/src/main/java/br/com/ordia/hospital/HospitalService.java), [interface da guia](https://github.com/arthur-solis/ordia-application/blob/4b5e2a4a8f152cdaefa49c701554dda982769bc1/frontend/src/lib/HospitalWorkspace.svelte), [V010](https://github.com/arthur-solis/ordia-application/blob/4b5e2a4a8f152cdaefa49c701554dda982769bc1/backend/src/main/resources/db/migration/V010__hospital_workflows.sql).
- Limites: [anexos](https://github.com/arthur-solis/ordia-application/blob/4b5e2a4a8f152cdaefa49c701554dda982769bc1/backend/src/main/java/br/com/ordia/files/FileService.java), [PDF/CSV genéricos](https://github.com/arthur-solis/ordia-application/blob/4b5e2a4a8f152cdaefa49c701554dda982769bc1/backend/src/main/java/br/com/ordia/reports/ExportRenderer.java), [Compose](https://github.com/arthur-solis/ordia-application/blob/4b5e2a4a8f152cdaefa49c701554dda982769bc1/docker-compose.yml), [OpenAPI da aplicação](https://github.com/arthur-solis/ordia-application/blob/4b5e2a4a8f152cdaefa49c701554dda982769bc1/docs/api/openapi-mvp.yaml) e [OpenAPI público](../api/openapi-mvp.yaml).

### CI e dependências

Na main fixada: [backend](https://github.com/arthur-solis/ordia-application/actions/runs/49139331616) com **15 testes unitários e 51 de integração**, [frontend](https://github.com/arthur-solis/ordia-application/actions/runs/49139331612) com **12 testes**, análise sem erros/avisos, build e auditoria npm aprovados; [segredos](https://github.com/arthur-solis/ordia-application/actions/runs/49139331632) aprovado. Contagens conferidas nos logs; não são testes novos desta revisão documental.

A combinação final também foi aprovada antes do merge no commit `7ef55b2e170b672fb73477c1f932d73c7ec87d6f`, cuja árvore de arquivos é idêntica à main fixada: [aceitação integrada](https://github.com/arthur-solis/ordia-application/actions/runs/49138772779), [contêineres](https://github.com/arthur-solis/ordia-application/actions/runs/49138772790) e [inventário OSV](https://github.com/arthur-solis/ordia-application/actions/runs/49138772942). A aceitação integrada usa fixtures para o cadastro inicial; não comprova, sozinha, o SMTP da primeira TI.

Java 21 e Spring Boot 4.0.10; frontend com Vite 8.3.8, Playwright 1.65.1, Svelte 5.58.0, SvelteKit 3.4.0 e adapter-node 6.0.5. São as versões da referência conferida, não uma recomendação permanente.

**Pendências distintas:** a [última auditoria NVD agendada consultada](https://github.com/arthur-solis/ordia-application/actions/runs/47949349306), de 07/12, no commit anterior `63b04d9`, falhou com chave ausente; não foi encontrada execução NVD posterior bem-sucedida para a main atual. Os logs do backend/frontend da main ainda registram falha de upload por quota de artefatos. O aviso de upload não invalida os testes aprovados, mas impede depender dos artefatos para recuperar os relatórios. OSV aprovado não encerra a pendência NVD nem certifica produção.

### Execução local anterior nesta sessão

Em 13/12, no commit `c6fe04b01b54e20f09d18256b60bf2c3ddbdd061`, antes das cinco atualizações de dependências, dez grupos do roteiro local passaram: hospital/primeira TI, TI sem acesso clínico, equipe convidada, negação de setor indevido, provisório/regularização, troca de atendimento na guia, decisão de contas, PNG com ClamAV real e exportações CSV/PDF. O resultado foi registrado na [descrição do PR #20](https://github.com/arthur-solis/ordia-application/pull/20).

O roteiro combinou navegador e API pelo proxy autenticado, MySQL isolado, hospital/pessoas fictícios, HTTPS local e Mailpit com SMTP autenticado/STARTTLS obrigatório. Convites e guia passaram pela interface; várias operações administrativas usaram API. A JVM confiou explicitamente no certificado SMTP local; o navegador de teste aceitou o certificado HTTPS local. Não houve entrega a destinatários externos nem implantação.

Após as atualizações, os 12 testes locais do frontend passaram com as cinco versões juntas. **O roteiro completo com SMTP/ClamAV não foi repetido nessas versões**; a CI integrada aprovada não cobre esse transporte real.

## O que continua sem validação completa

- Roteiro do ambiente versionado e reproduzido por outra instalação; scripts/arquivos locais desta sessão não constituem um pacote de demonstração entregue.
- Recuperação de senha com transporte SMTP real nesse roteiro; detecção EICAR/malware real; teste de carga; migração de banco existente; backup/restauração.
- Homologação visual completa, acessibilidade e responsividade por módulo.
- Elegibilidade/autorização de operadora, XML/XSD/transmissão e PDF SP/SADT.
- Uso de dados reais, conformidade operacional ou prontidão de produção.

Esta atualização altera somente planejamento e documentação. Não executa os testes da aplicação novamente, não migra bancos e não encerra esses critérios por inferência.

## Recorte e portão de produção

Pronto-socorro clínico, internação/leitos, prontuário, enfermagem, farmácia, exames, centro cirúrgico e faturamento continuam áreas planejadas; o registro administrativo de atendimento não entrega esses módulos. O recorte final do TCC ainda deve ser priorizado pelo autor/orientador. A produção permanece posterior ao TCC, exigindo validação própria de infraestrutura, segredos, HTTPS, restauração, acesso, dependências e cenários de aceite.

As decisões de produto continuam em [escopo](hospital-scope.md), [perfis](hospital-user-profiles.md), [atendimento/TISS](hospital-attendance-tiss.md), [documentos](hospital-documents.md) e [roteiro](planning-progress.md). Uma imagem ou regra aprovada não equivale a funcionalidade entregue.
