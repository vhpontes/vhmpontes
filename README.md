<div align="center">

# Victor Hugo Manata Pontes

**Analista de Sistemas · Desenvolvimento Full-Stack e Infraestrutura**<br/>
Prefeitura Municipal de Poços de Caldas (MG) · Criador da M-Labs

[![Portfólio](https://img.shields.io/badge/Portfólio-0F172A?style=for-the-badge&logo=githubpages&logoColor=white)](https://vhpontes.github.io/vhpontes/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vhpontes/)
[![E-mail](https://img.shields.io/badge/E--mail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vhpontes@gmail.com)

</div>

---

### Sobre

Sou analista de sistemas na Prefeitura Municipal de Poços de Caldas, onde desenvolvo sistemas de gestão pública usados por cidadãos e servidores. Sou formado em Ciência da Computação, com pós-graduação pela PUC Minas.

Trabalho com software público que precisa ser auditável: trilha de auditoria, conformidade com a LGPD, acessibilidade e documentação versionada junto com o código (ADRs, diagramas C4, OpenAPI).

Além do desenvolvimento, atuo em infraestrutura: instalação, configuração, administração e manutenção de servidores Red Hat com espelhamento, bancos de dados Oracle, Solaris, Windows Active Directory e firewalls FortiGate, além da rede do projeto Cidade Digital.

### Sistemas que desenvolvi na Prefeitura

> O código-fonte pertence ao município e fica em repositórios privados.

- **Portal da Inclusão** — solicitação e emissão das carteirinhas CIPTEA e Girassol, conforme a legislação federal, estadual e municipal. Em produção. Atuei no desenvolvimento e na implantação, como integrante da equipe técnica. Correção de dados sem apagar o histórico, com versionamento e trilha de auditoria encadeada por SHA-256. Leitura de documentos por OCR, biometria facial 1:1 no navegador (MediaPipe/WebAssembly) e autenticação JWT.<br/>`PHP` `Vue.js` `MySQL` `PHPUnit` `OpenAPI 3.1` `MediaPipe`
- **Sistemas de caixa — Thermas Antônio Carlos** — arrecadação de serviços com PIX e emissão de comprovantes em impressora térmica, com módulo de segurança e auditoria. Testes ponta a ponta com Playwright simulando o caixa e o terminal do cliente em tempo real.<br/>`PHP 8` `PIX` `Playwright` `CI/CD`
- **Helpdesk de TI** — abertura e acompanhamento de chamados de suporte de TI.
- **GED** — gestão eletrônica de documentos.

### Análise e documentação de sistemas

- **SIG-Parcerias** — análise de sistema e documentação técnica da plataforma eletrônica de gestão de parcerias e emendas parlamentares do município, conforme o MROSC (Lei 13.019/2014), com integrações ao Transferegov e ao SICOM/TCE-MG.

### Infraestrutura e administração de sistemas

**Projeto Cidade Digital — Prefeitura Municipal de Poços de Caldas**<br/>
Wi-Fi gratuito em praças e conexão de escolas, creches e postos de saúde por links dedicados de rádio: implantação, administração e manutenção da rede e, depois, substituição dessa infraestrutura por links dedicados de fibra óptica terceirizados. Projeto iniciado em 2009; atuei como chefe da Seção de Informática da Prefeitura.

Instalação, configuração, administração e manutenção de:

- **Red Hat Enterprise Linux** em servidores com espelhamento
- **Oracle Database**
- **Solaris**
- **Windows Active Directory**
- **Firewall appliance FortiGate**

### Reconhecimentos e imprensa

- **Votos de Congratulações da Câmara Municipal de Poços de Caldas** (Requerimento nº 3078/2026, Ofício nº 717/2026, de 19/08/2026), pela contribuição para a modernização tecnológica do Município e pela atuação no desenvolvimento e na implantação do Portal da Inclusão. [Registro na Câmara](https://siave.pocosdecaldas.mg.leg.br/Vereadores/Proposituras/51?documento=1001)
- **Jornal Mantiqueira** (10/07/2026) — apresentação do Portal da Inclusão à população, como integrante da equipe técnica. [Matéria](https://www.jornalmantiqueira.com.br/2026/07/10/encontro-reforca-direitos-e-orienta-populacao-sobre-acesso-ao-portal-da-inclusao/)
- **Prefeitura de Poços de Caldas** (09/05/2013) — ampliação da internet pública gratuita do projeto Cidade Digital. [Notícia](https://pocosdecaldas.mg.gov.br/noticias/mais-tres-bairros-e-parque-municipal-recebem-internet-publica-gratuita/)

### Projetos pessoais (código aberto)

- **[AutoViP](https://github.com/vhpontes/AutoViP)** — plugin para servidores de Minecraft (Paper 1.21): VIP por códigos de uso único, expiração automática, recompensas e SQLite ou MySQL. Criado em 2012 e reescrito em 2026.<br/>`Java 21` `Paper API` `JUnit` `GitHub Actions`
- **[multiscreen-sync-playwright](https://github.com/vhpontes/multiscreen-sync-playwright)** — demonstração de testes ponta a ponta de duas telas sincronizadas (caixa e tablet do cliente) por Server-Sent Events.<br/>`Playwright` `TypeScript` `Node.js` `SSE`
- **[orcamento-lajes-fortran](https://github.com/vhpontes/orcamento-lajes-fortran)** — orçamento de lajes de concreto no terminal: volume, materiais por fck, mão de obra e custo total. Escrito em 2014 e revisado em 2026.<br/>`Fortran` `gfortran` `GitHub Actions`
- **[WheaSentinel](https://github.com/vhpontes/WheaSentinel)** — monitor flutuante para Windows que mostra temperatura e carga de CPU e GPU e alerta erros de barramento PCIe (WHEA-Logger, ID 17) lidos do Log de Eventos.<br/>`C++17` `Win32 API`
- **[PDVPrinterSim](https://github.com/vhpontes/PDVPrinterSim)** — emulador visual de impressora térmica de rede (TCP/IP) que interpreta comandos ESC/POS, para testar impressão sem o equipamento.<br/>`C++` `SFML`
- **[JustA2DGame](https://github.com/vhpontes/JustA2DGame)** — jogo 2D em Java puro, feito para estudar game loop, animação de sprites, colisão e pathfinding.<br/>`Java`
- **[AStartPathFindingDemo](https://github.com/vhpontes/AStartPathFindingDemo)** — demonstração visual do algoritmo de busca A*.<br/>`Java`
- **[TwitchIRCDing](https://github.com/vhpontes/TwitchIRCDing)** — aplicativo de bandeja que toca um som a cada nova mensagem no chat da Twitch, via IRC.<br/>`Java` `PircBotX`

### Tecnologias

**Principais:** PHP · Vue.js · React · JavaScript / TypeScript · MySQL / MariaDB · PostgreSQL · Docker · PHPUnit · Playwright · OpenAPI · Git e CI/CD<br/>
**Infraestrutura:** Red Hat Enterprise Linux · Oracle Database · Solaris · Windows Active Directory · FortiGate<br/>
**Também:** Java · C++ · Lua · Fortran<br/>
**Práticas:** ADRs · diagramas C4 · docs-as-code · LGPD · acessibilidade (WCAG 2.1, eMAG) · desenvolvimento assistido por IA com revisão e verificação

---

<sub>Fora do código: marcenaria e mountain bike.</sub>
