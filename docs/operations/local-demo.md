# Ambiente local reproduzível · Windows

Roteiro da base administrativa hospitalar, somente com hospital e pessoas fictícios. Não é instalação de produção nem roteiro de gravação do TCC.

## O que o roteiro prepara

`scripts/local-demo.ps1`, no repositório da aplicação, cria **uma base MySQL nova por execução**, certificados locais, segredos independentes em memória, captura SMTP autenticada com STARTTLS obrigatório, ClamAV com bases oficiais, backend e frontend HTTPS. Provisiona hospital e primeira TI por comando, mantendo cadastro público/fixtures desabilitados.

As ferramentas precisam estar disponíveis antes de iniciar. O script não instala serviços, não altera o MySQL já instalado, não confia certificados no Windows e não publica o ambiente. Se uma porta estiver ocupada, interrompe antes de iniciar serviços; não encerra processos de outra execução.

## Pré-requisitos exercitados

- Windows com PowerShell 7.4 ou superior e fonte Arial disponível para PDF.
- JDK 21 (execução exercitada com 21.0.13.1), Maven 3.9.11 e Node.js 24.24.0.
- MySQL Server 8.0.46, com os executáveis `mysqld.exe`, `mysql.exe` e `mysqladmin.exe`. Informar a pasta `bin`; não usar o serviço instalado para este roteiro.
- Mailpit 1.35.1 e ClamAV 1.5.5 portáteis para Windows.
- Acesso à rede para Maven/npm, download do navegador de teste e atualização das bases ClamAV. Não substituir scanner indisponível por aprovação automática.

São as versões exercitadas, não uma declaração de que serão sempre as mais recentes. Obter ferramentas apenas de fontes oficiais: [JDK Temurin](https://adoptium.net/temurin/releases/?version=21), [Maven](https://maven.apache.org/download.cgi), [Node](https://nodejs.org/dist/v24.24.0/), [MySQL](https://dev.mysql.com/downloads/mysql/), [Mailpit 1.35.1](https://github.com/axllent/mailpit/releases/tag/v1.35.1) e [ClamAV 1.5.5](https://github.com/Cisco-Talos/clamav/releases/tag/clamav-1.5.5).

Organizar **uma única versão de cada ferramenta** em uma pasta dedicada, por exemplo:

```text
C:\OrdiaTools\
  jdk-21...\bin\java.exe e keytool.exe
  apache-maven-3.9.11\bin\mvn.cmd
  node-v24.24.0-win-x64\node.exe e npm.cmd
  mailpit\mailpit.exe
  clamav\clamav-1.5.5.win.x64\clamd.exe e freshclam.exe
```

MySQL pode ficar na pasta de instalação existente; o script grava dados apenas no novo diretório de execução. A pasta dedicada evita selecionar por engano outra instalação de Java/Node. Não colocar projetos ou múltiplas versões em `ToolRoot`.

## Executar a verificação integrada

No checkout da aplicação que contém este roteiro, abrir PowerShell na raiz do repositório:

```powershell
pwsh -File scripts/local-demo.ps1 -ToolRoot C:\OrdiaTools -MySqlBin "C:\Program Files\MySQL\MySQL Server 8.0\bin" -Verify
```

Ajustar somente os caminhos das ferramentas. O script deve ser executado como processo próprio, não carregado por dot-source. Primeira execução pode demorar no download das bases oficiais e do navegador. Maven usa cache do projeto em `.ordia-demo/maven-cache`; não requer escrever no cache global do usuário.

Resultado esperado: doze grupos `PASS`, relatório JSON e encerramento dos processos criados pelo roteiro. Falha em qualquer grupo gera saída diferente de zero, preserva logs para diagnóstico e encerra os processos do próprio roteiro. `-SkipBuild` existe apenas para diagnóstico com JAR já construído; não usar essa opção para comprovar o build de um checkout novo.

## Executar para exploração manual

Omitir `-Verify`:

```powershell
pwsh -File scripts/local-demo.ps1 -ToolRoot C:\OrdiaTools -MySqlBin "C:\Program Files\MySQL\MySQL Server 8.0\bin"
```

Enquanto o script aguarda Enter:

1. Abrir `http://127.0.0.1:18025` (Mailpit) e localizar o convite de `ti@hospital-ficticio.test`.
2. Abrir o link de convite local, definir nome/senha fictícios e entrar. Usuário que já exista usa sua senha atual; o roteiro novo cria dados novos.
3. Criar setores e convidar somente endereços terminados em `@hospital-ficticio.test`. O Mailpit está configurado para capturar esses destinatários e não tem relay externo.
4. Trabalhar com pares explícitos de perfil–setor; TI não ganha acesso aos pacientes por administrar contas.
5. Ao terminar, pressionar Enter no terminal do roteiro. Os serviços criados por ele são encerrados.

O certificado HTTPS é autoassinado para localhost/127.0.0.1, válido por sete dias e restrito a essa execução. No navegador manual, a confiança nesse certificado é uma decisão local do usuário; não desabilitar proteções globalmente. A JVM usa truststore SMTP exclusivo e verifica a identidade do servidor. O navegador automatizado aceita somente o certificado desse servidor local conhecido; isso não configura produção.

## Portas e dados

| Serviço | Endereço local |
|---|---|
| MySQL isolado | 127.0.0.1:13306 |
| SMTP com STARTTLS | 127.0.0.1:11025 |
| Captura de e-mail | http://127.0.0.1:18025 |
| ClamAV | 127.0.0.1:13310 |
| API | http://127.0.0.1:18080 |
| Interface | https://localhost:18443 |

Cada execução cria `.ordia-demo/<data-hora-id>/`, ignorado pelo Git, com banco fictício, certificados e logs. Relatório e arquivos de exemplo ficam em `evidence/`; logs de verificação em `verification.log`. O roteiro mostra o caminho ao terminar. Navegador e cache Maven podem ser reaproveitados entre execuções; cada banco/hospital é novo.

JWT, chave de conteúdo, autenticação do proxy e senhas temporárias são gerados independentemente por execução e não são impressos. As variáveis de ambiente anteriores são restauradas ao sair. O script não oferece retomada do banco anterior: chaves de conteúdo não são persistidas para reuso. Não use esse armazenamento para dados a preservar.

Não versionar nem anexar a PR diretórios de execução, certificados, bancos, convites, tokens ou logs brutos. Para registrar resultados, usar somente evidências fictícias conferidas e sem segredos. Não depender da quota de artefatos do GitHub: a geração local continua disponível no diretório de execução.

## O que a verificação cobre

O roteiro `scripts/demo/verify.cjs` usa navegador e API através do proxy autenticado:

- hospital e convite inicial entregues por SMTP/TLS, aceitação e login pela interface;
- TI sem acesso clínico, quatro funcionários convidados e negação de acesso a setor não atribuído;
- paciente provisório, dois atendimentos e regularização na mesma ficha;
- guia pela interface, confirmação de descarte na troca de atendimento e gravação apenas no contexto escolhido;
- recepção solicita cancelamento, não pode decidir, contas aprova e registro permanece arquivado;
- PNG benigno analisado pelo ClamAV e baixado com bytes idênticos;
- exportações CSV/PDF genéricas processadas e baixadas pelo solicitante;
- anexos assistenciais no atendimento: envio e correção pela interface com ClamAV real, negação à recepção e preservação dos downloads de ambas as versões.

O décimo segundo grupo captura login, equipe, recepção, pacientes, cadastro, provisório, ficha, atendimento, resumo, convênio, guias e cancelamentos em desktop/celular com API real; confere ausência de transbordamento e preservação de contexto. As imagens ficam em `evidence/visual/`. A comparação das 19 referências e seus limites está na [revisão visual](../quality/visual-review.md). Não executar instalação de dependências e outro teste de navegador simultaneamente na mesma pasta.

A criação de setores, vários registros e a decisão de contas são exercitados pela API; não alegar homologação manual completa de todas as telas. O antivírus real precisa estar conectado, mas o PNG benigno não comprova detecção de todas as ameaças. O roteiro não executa EICAR, recuperação/reset com SMTP real, carga, backup/restauração, migração de banco existente, PDF SP/SADT, XML/XSD ou transmissão de operadora.

Os contratos vivos da CI são outro roteiro: usam fixture explícita em banco isolado para testar respostas e recusas. **Não habilitar `ORDIA_TEST_FIXTURES_REGISTRATION_ENABLED=true` para esta demonstração.**

## Diagnóstico

- Porta ocupada: encerre o outro ambiente conscientemente ou use outra máquina; o script não interfere nele.
- FreshClam falhou: consultar `freshclam.log`, rede, assinatura e eventual limite do provedor; respeitar o prazo de nova tentativa. O roteiro falha antes de disponibilizar conteúdo.
- Convite não chegou: consultar logs de Mailpit, backend e provisionamento; verificar TLS/auth e bases/variáveis. Não registrar ou copiar tokens para a conversa/PR.
- Build/instalação falhou: consultar `backend-build.log` ou `frontend-install.log`; usar as versões documentadas. Não ignorar a falha.
- Verificação falhou: consultar `verification.log` e `evidence/results.json`. Confirmar o grupo que falhou; um serviço iniciado não equivale a fluxo aprovado.

A execução fica local e é encerrada ao final. Hospedagem, provedores externos e critérios de produção permanecem separados.
