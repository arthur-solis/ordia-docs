# DEC-HOSP-006 · Documentos e arquivos
Planejamento das etapas 11 a 14 consolidado em 19/11/2026. Estas decisões descrevem a evolução hospitalar; não certificam implementação.

## Produção e recebimento
O Ordia deve produzir documentos a partir dos registros do hospital e receber anexos externos. Evoluções, prescrições, solicitações, declarações, atestados, termos, alta e documentos financeiros serão especificados com seus módulos. Não se trata de converter todos esses documentos em um formulário genérico.

| Categoria | Vínculo e exemplos | Acesso planejado |
|---|---|---|
| Cadastral | Ficha do paciente; identificação e comprovantes | Recepção autorizada |
| Assistencial | Atendimento; exames externos, laudos e encaminhamentos | Equipe assistencial autorizada |
| Convênio e cobrança | Atendimento ou conta; guias, autorizações e comprovantes | Responsáveis autorizados de convênios, contas e faturamento |

O vínculo e a categoria delimitam o acesso, junto de instituição, setor e permissão. Acumular perfis não libera todos os documentos.

## Ciclo e acesso
- Documentos produzidos: rascunho, conferência e finalização, com responsáveis e regras por tipo. Correções preservam versões e autoria.
- Anexos: PDF, JPEG ou PNG, inicialmente até 10 MB por arquivo; nome, categoria, data e autor disponíveis.
- Inspeção antes da disponibilização e autorização no servidor para visualizar ou baixar.
- Retirada de arquivo incorreto da consulta comum apenas por pessoa autorizada, com motivo e histórico. Não implica eliminação dos registros de auditoria.
- Visualizações e downloads sensíveis também integram a auditoria planejada.
- A recepção não ganha permissão para produzir ou finalizar documentos clínicos por cadastrar o paciente.

## Pendências
Detalhar catálogo por módulo, campos, assinatura/finalização, retificação, retenção e permissões de retirada. A base de anexos existente não comprova que o catálogo hospitalar esteja implementado. Veja [estado do código](implementation-status.md) e [relatórios e auditoria](hospital-reports-audit.md).


## Incremento de anexos para revisão

O [incremento de anexos do atendimento](attendance-attachments.md) especifica a implementação proposta de categorias, pares perfil–setor, autoria, versões, retirada motivada e inspeção. Ele recebe arquivos e preserva versões; produção, assinatura e finalização de documentos por módulo continuam pendentes. Arquivos legados de paciente/agendamento não são reclassificados automaticamente. Não altera o estado de main antes da integração dos PRs.
