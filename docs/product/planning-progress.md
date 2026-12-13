# Roteiro do TCC · Progresso

Atualizado em **13/12/2026 (America/Cuiaba)**. Referência: [main da aplicação `4b5e2a4`](https://github.com/arthur-solis/ordia-application/commit/4b5e2a4a8f152cdaefa49c701554dda982769bc1), após integração do PR #20 e das cinco atualizações de dependências.

**14 etapas discutidas e aprovadas no planejamento. A base administrativa hospitalar está integrada; existem validações locais e automatizadas, mas o sistema e o TCC continuam em desenvolvimento.** O número de etapas aprovadas não mede módulos concluídos. Evidências, limites e distinção entre planejamento e implementação estão no [estado de implementação](implementation-status.md).

| Etapa | Foco | Situação e resultado |
|---|---|---|
| 1 | Escopo do TCC | Hospital geral privado, convênios/particulares; recorte demonstrável final ainda a priorizar com autor/orientador |
| 2 | Perfis de usuário | Funcionários; portal de paciente fora do cenário inicial |
| 3 | Mapa de telas | Mapa inicial aprovado; detalhamento acompanha cada incremento |
| 4 | Navegação | Ambiente único integrado, com contexto de instituição/setor e ações conforme permissão |
| 5 | Identidade visual | Paleta azul/turquesa integrada; marca original, tokens finais e biblioteca completa pendentes |
| 6 | Acesso | Operador provisiona hospital e convida primeira TI; TI convida funcionários. Fluxo local com SMTP capturado validado; sem painel de operador |
| 7 | Pacientes | Provisório e regularização na mesma ficha, CPF declarado, documento alternativo, número interno e busca integrados; sem mesclagem de fichas |
| 8 | Profissionais e recursos | Recursos e reservas por setor integrados; compartilhamento entre setores permanece pendente |
| 9 | Agenda | Disponibilidade, conflitos, alterações e ciclo de vida integrados; continuar aceite por perfil/contexto |
| 10 | Equipe e permissões | Pares perfil–setor e administração separada da TI integrados; descoberta de setores corrigida; matriz completa ainda a conferir |
| 11 | Documentos e arquivos | Anexos privados existentes; vínculo ao atendimento, categorias, versões e catálogo por módulo pendentes |
| 12 | Relatórios e auditoria | PDF/CSV genéricos e eventos existentes; PDF SP/SADT, histórico consolidado e auditoria ampliada de leitura pendentes |
| 13 | Configurações e visão geral | Base integrada; definição final e revisão dos fluxos permanecem abertas |
| 14 | Comportamentos comuns | Pedido interno de cancelamento, decisão de contas, conflitos e confirmação de descarte na guia integrados; aceite global não encerrado |
| 15 | Protótipos | Pausa da prototipação antecipada mantida; próximas telas conforme a implementação |
| 16 | Responsividade e acessibilidade | Alguns cenários automatizados existem; concluir por módulo, sem homologação global |
| 17 | Revisão dos fluxos | Base hospitalar revisada no PR #20; seguir nos incrementos restantes e combinações ainda não validadas |
| 18 | Conferência do código existente | Main, integração e CI reconferidas nesta atualização; fotografia de novembro substituída |
| 19 | Ambiente local com dados fictícios | Execução realizada com SMTP local e ClamAV real; roteiro versionado/reproduzível e nova execução completa após as atualizações ainda pendentes |
| 20 | Plano de implementação por módulo | Backlog reclassificado entre integrado, parcial e pendente; próximos incrementos propostos abaixo |

## Ponto de retomada

**Continuar consolidando a implementação. Não refazer acesso, setores, provisório, atendimento ou cancelamento como se não existissem.**

Ordem proposta, como inferência de prioridade a partir das divergências confirmadas:

1. **Consolidar a base:** atualizar contratos OpenAPI para os fluxos hospitalares (DOC-01) e entregar instruções reproduzíveis do ambiente local (TEC-02). São pendências documentais/técnicas; não exigem gravação de apresentação.
2. **Próximo incremento funcional:** anexos do atendimento com categoria, autoria, versão e acesso por contexto (IMP-08), definindo o recorte com os requisitos já aprovados.
3. Avançar no PDF de conferência SP/SADT (IMP-09), com snapshot e identificação de rascunho, e no histórico administrativo do atendimento (IMP-10).
4. Refinar a guia interna (IMP-07), recursos compartilhados (IMP-11) e demais itens conforme a prioridade do recorte final. Integração de operadora depende de decisão e especificação próprias.

NVD e quota de artefatos continuam no TEC-01; não declarar a pendência encerrada por haver OSV e testes aprovados. O [backlog](implementation-backlog.md) define estados e critérios de aceite. Nenhum novo módulo foi implementado por esta atualização.

## Protótipos e limites

A [galeria](../prototypes/README.md) conserva o conjunto de 19 imagens e o histórico visual. Nem todas as revisões posteriores do chat foram incorporadas aos arquivos. O PDF ilustrativo de duas páginas é separado e não comprova um gerador SP/SADT na aplicação.

O autor interrompeu a produção antecipada de telas; não é necessário terminá-las para continuar o código. Isso não conclui responsividade, acessibilidade, fluxos restantes ou critérios de cada módulo.

## Regras mantidas

- Hospedagem e serviços de produção ficam para depois do TCC.
- Hospital e pessoas fictícios; acesso somente por funcionários.
- Não usar aprovação de imagem ou regra como prova de implementação.
- Novos merges exigem autorização do autor; o roteiro não é autorização automática.
- Rascunho SP/SADT não representa consulta de elegibilidade, autorização ou transmissão reais.
- Material acadêmico e gravação serão tratados no momento adequado; não substituem a consolidação funcional.

## Documentação complementar

- [Estado de implementação](implementation-status.md)
- [Backlog e critérios de aceite](implementation-backlog.md)
- [Documentos e arquivos](hospital-documents.md)
- [Relatórios e auditoria](hospital-reports-audit.md)
- [Configurações e painel](hospital-settings-dashboard.md)
- [Comportamentos comuns e cancelamentos](hospital-interface-behavior.md)
- [Atendimento e TISS](hospital-attendance-tiss.md)
