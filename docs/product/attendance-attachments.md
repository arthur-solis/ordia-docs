# Anexos vinculados ao atendimento

Incremento de implementação para revisão, apoiado na base hospitalar e no contrato 0.4.0. Não é catálogo completo de documentos clínicos nem implantação de produção.

## Vínculo e classificação

Cada anexo pertence a um atendimento e conserva categoria, origem e título desde a inclusão. A origem EXTERNAL indica arquivo recebido; HOSPITAL indica arquivo já emitido pelo hospital e informado pelo usuário. Fazer upload não emite, assina ou finaliza um documento clínico.

Categorias deste incremento: REGISTRATION (cadastral), CLINICAL (assistencial) e BILLING (convênio/cobrança). O servidor valida instituição, setor ativo, vínculo e permissão da categoria em cada operação, inclusive download de versão antiga. O cabeçalho de setor não concede acesso.

| Perfil operacional no setor | Cadastral | Assistencial | Convênio/cobrança |
|---|---|---|---|
| Recepção | Consultar, incluir e adicionar versão | Sem concessão | Sem concessão |
| Gestão | Consultar, incluir, versionar e retirar | Sem concessão | Sem concessão |
| Profissional assistencial | Sem concessão | Consultar, incluir, versionar e retirar | Sem concessão |
| Gestão de contas | Sem concessão | Sem concessão | Consultar, incluir, versionar e retirar |
| TI, administrador legado e auditoria | Sem concessão automática | Sem concessão automática | Sem concessão automática |

As permissões `attachment:<categoria>:read/upload/remove` pertencem aos pares perfil–setor. Profissional no setor A e recepção no B não ganha permissão assistencial no B. Papéis funcionais mais específicos, finalidade de auditoria e concessões excepcionais precisam de detalhamento próprio; não são criados por este incremento.

## Versões e retirada

- Inclusão cria versão 1. Nova versão exige motivo e `expectedVersion` correspondente à atual.
- O servidor serializa as alterações. Duas correções da mesma versão geram uma aceita e um conflito 409; não sobrescreve bytes anteriores.
- Cada versão mantém arquivo criptografado próprio, autor, data, nome original, tipo e tamanho. Categoria/origem/título/atendimento não podem ser trocados para contornar o acesso.
- Histórico e downloads continuam sujeitos à autorização atual. Não há link público nem URL assinada que dispense essa verificação.
- Retirada exige a permissão da categoria e motivo. Some da consulta comum; versões, bytes, autor e motivo ficam preservados. Rotas comuns não permitem baixar o que foi retirado.
- Atendimento arquivado exige também `account:decide` no mesmo setor para consulta; isso não concede leitura de outra categoria. Não aceita inclusão, nova versão ou retirada. Uma combinação de papéis só funciona com as permissões necessárias no mesmo setor.

## Segurança e limites

PDF, JPEG ou PNG, até 10 MB por arquivo; assinatura de formato, estrutura e antivírus são verificados antes da disponibilização. Sem scanner configurado/disponível: 503, sem criar ou avançar versão. Rejeição pelo scanner: 422, sem disponibilizar conteúdo.

Até 10 anexos ativos por atendimento e 100 versões por anexo. A quota de 1 GiB por instituição inclui todas as versões e arquivos retirados, além dos anexos legados; retirar não libera quota artificialmente. Listagem, histórico, upload, nova versão, retirada e download são auditados sem incluir o conteúdo do arquivo no evento.

A V012 é aditiva. Arquivos anteriores de paciente/agendamento **não são reclassificados nem migrados**: conservam vínculo e permissões legados. A nova classificação protege o fluxo de anexos do atendimento; não certifica a classificação do acervo anterior. As rotas legadas de arquivos não disponibilizam bytes do novo fluxo.

## Interface e contrato

Na lista de atendimentos, abrir Anexos. O detalhe conserva a identificação do paciente e oferece as abas Resumo e Documentos e anexos. A tela mostra somente categorias autorizadas; permite consultar autor/data, histórico, baixar uma versão e, quando permitido, incluir, corrigir ou retirar com motivo. Alterar atendimento reinicia o formulário. Atualizar a lista pede confirmação para descartar dados não enviados.

[OpenAPI](../api/openapi-mvp.yaml) e [catálogo](../api/mvp-contracts.md) descrevem as seis operações específicas. O conteúdo binário não passa por JSON. Falta de acesso a uma categoria em um anexo conhecido é tratada como 404 para não revelar metadados.

## Validação e limites da evidência

A suite inclui sete testes de integração novos com MySQL, autorização e criptografia reais; scanner controlado para testar aceitação, rejeição e indisponibilidade. Cobrem categoria, setor, instituição, bloqueio das rotas legadas, concorrência, versões/autor, retirada/quota e estado arquivado.

Quatro testes de navegador usam respostas controladas para categoria, contexto do formulário, nova versão, download anterior, preservação do contexto entre abas e largura de celular. O roteiro Windows com scanner/SMTP reais foi ampliado: o profissional envia e corrige pela interface, recepção não acessa a categoria assistencial e as duas versões são baixadas com bytes preservados.

Não foram executados EICAR, homologação manual completa de acessibilidade, carga, retenção de produção, migração/classificação de acervo existente ou validação de documento clínico assinado. O histórico administrativo consolidado e o catálogo de produção/finalização de documentos permanecem incrementos separados.

## Referência visual

A estrutura do atendimento e do rascunho SP/SADT usa como referência os [protótipos 14](https://github.com/arthur-solis/ordia-docs/blob/main/docs/prototypes/images/14-resumo-atendimento.png) e [18](https://github.com/arthur-solis/ordia-docs/blob/main/docs/prototypes/images/18-preparar-guia-spsadt.png): menu com ícones, cabeçalho compacto, identificação do paciente, abas e cartões. Somente funções disponíveis são apresentadas; as demais áreas conceituais ainda precisam de implementação. O rascunho agrupa identificação, solicitação profissional, procedimentos e dados complementares, sem transmissão à operadora. A marca exibe o Conceito Fusão da [prancha original](https://github.com/arthur-solis/ordia-application/blob/main/docs/images/imagens.md), recuperada pela sessão autenticada. O arquivo original fica no frontend privado, sem alteração de pixels; um viewport SVG mostra o lockup aprovado e uma máscara torna transparente o fundo escuro, preservando a geometria da fonte. Um arquivo próprio da marca em vetor/transparência permanece uma melhoria de empacotamento, sem redesenhar o símbolo. A [revisão das 19 referências](../quality/visual-review.md) registra as correções, capturas e diferenças funcionais preservadas. A revisão visual não equivale à homologação clínica, normativa ou de produção.
