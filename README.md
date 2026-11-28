# CyberAudit
### Plataforma Desktop de Auditoria de Segurança e Gestão de Vulnerabilidades

**Projeto de Prova de Aptidão Profissional (PAP) — 2027**

## 1. Apresentação do Projeto

O **CyberAudit** é um projeto que consiste no desenvolvimento de uma aplicação desktop destinada à auditoria de segurança informática e à gestão de vulnerabilidades em aplicações e sistemas.

A aplicação pretende disponibilizar uma plataforma centralizada que permita analisar diferentes tipos de aplicações, identificar possíveis vulnerabilidades, avaliar os riscos associados e acompanhar o processo de correção dos problemas encontrados.

O CyberAudit será desenvolvido para funcionar em Windows, macOS e Linux, através de uma interface gráfica própria, sem necessidade de utilização de um navegador de Internet.

## 2. Objetivos do Projeto

O principal objetivo do CyberAudit é facilitar o processo de identificação, análise e gestão de vulnerabilidades de segurança.

Entre os objetivos específicos encontram-se:

- Desenvolver uma aplicação desktop intuitiva e de fácil utilização.
- Permitir a gestão de organizações e utilizadores.
- Implementar um sistema de autenticação seguro.
- Permitir o registo e a gestão de aplicações e sistemas.
- Integrar ferramentas de análise de segurança.
- Identificar e classificar vulnerabilidades.
- Apresentar recomendações para a resolução dos problemas identificados.
- Acompanhar o estado das vulnerabilidades ao longo do tempo.
- Gerar relatórios técnicos de auditoria.
- Comparar resultados de auditorias anteriores e posteriores às correções.

## 3. Tipos de Aplicações a Analisar

O CyberAudit pretende suportar diferentes tipos de aplicações e projetos:

- **Aplicações Web:** sites, plataformas online e aplicações web.
- **APIs:** serviços e interfaces de programação, incluindo APIs REST.
- **Aplicações Desktop:** programas desenvolvidos para Windows, macOS e Linux.
- **Projetos de Código:** projetos desenvolvidos em linguagens como Python, Java, JavaScript, C#, PHP, entre outras.

A compatibilidade de cada análise dependerá das tecnologias utilizadas e das ferramentas disponíveis.

## 4. Funcionalidades Previstas

### 4.1. Gestão de Organizações e Utilizadores

A aplicação deverá permitir a gestão de várias organizações, mantendo os respetivos dados separados.

Estão previstos três níveis de acesso:

- **ADMIN:** gestão de organizações, utilizadores e configurações.
- **ANALISTA:** criação e execução de auditorias e gestão de vulnerabilidades.
- **LEITOR:** consulta de informações, auditorias e relatórios, sem permissões de alteração.

### 4.2. Autenticação e Segurança

O acesso à aplicação será realizado através de autenticação local por email e palavra-passe.

As palavras-passe serão armazenadas através de algoritmos de hashing seguros, utilizando Argon2id, nunca sendo guardadas em texto simples.

No primeiro arranque, será disponibilizado um processo de configuração inicial para a criação da organização e da primeira conta de administrador.

### 4.3. Gestão de Aplicações

Os utilizadores poderão registar aplicações para análise através de duas modalidades:

**Seleção local:**
- Seleção de pastas ou ficheiros do computador.
- Identificação das linguagens e tecnologias utilizadas.
- Análise do código-fonte, ficheiros de configuração e dependências.

**Seleção remota:**
- Introdução do endereço de uma aplicação Web.
- Introdução do endereço de uma API.
- Possibilidade de importar especificações OpenAPI.

### 4.4. Motores de Análise de Segurança

O CyberAudit pretende integrar diferentes tipos de análise:

- **SAST (Static Application Security Testing):** análise estática do código-fonte, sem necessidade de executar a aplicação.
- **DAST (Dynamic Application Security Testing):** análise dinâmica de aplicações em execução.
- **SCA (Software Composition Analysis):** identificação de vulnerabilidades em bibliotecas e dependências utilizadas pelos projetos.
- **API Security:** análise de segurança de interfaces de programação.
- **Configuration Analysis:** identificação de configurações potencialmente inseguras.

A integração de ferramentas externas permitirá aumentar progressivamente a capacidade de análise da aplicação.

### 4.5. Gestão de Vulnerabilidades

As vulnerabilidades identificadas deverão ser apresentadas com informação relevante, incluindo:

- Nome e descrição.
- Identificador CWE, quando aplicável.
- Classificação de gravidade.
- Pontuação CVSS, quando disponível.
- Componente ou ficheiro afetado.
- Recomendações de correção.
- Estado de resolução.
- Responsável pela correção.

Os estados previstos incluem:

- Por analisar.
- Confirmada.
- Por corrigir.
- Em correção.
- Resolvida.
- Risco aceite.

### 4.6. Gestão de Riscos

A aplicação deverá permitir avaliar os riscos associados às vulnerabilidades, considerando a gravidade técnica, a exposição e o impacto potencial para a organização.

### 4.7. Relatórios e Histórico

O CyberAudit deverá disponibilizar:

- Histórico de auditorias.
- Relatórios técnicos.
- Resumos de vulnerabilidades por gravidade.
- Comparação entre auditorias.
- Acompanhamento da evolução da segurança das aplicações.

## 5. Tecnologias a Utilizar

O desenvolvimento será realizado recorrendo às seguintes tecnologias:

| Tecnologia | Finalidade |
|---|---|
| Python 3.12 ou superior | Linguagem principal |
| PySide6 | Desenvolvimento da interface gráfica |
| SQLite | Base de dados local |
| Argon2id | Hashing de palavras-passe |
| Pytest | Testes automáticos |
| PyInstaller | Criação de executáveis |
| Git | Controlo de versões |
| GitHub | Alojamento e gestão do código |

### Ferramentas de segurança a integrar

Estão previstas integrações com ferramentas já existentes, tais como:

- SonarQube — análise estática de código.
- OWASP ZAP — análise dinâmica de aplicações Web.
- OWASP Dependency-Check — identificação de dependências vulneráveis.
- Trivy — análise de vulnerabilidades em dependências, imagens e configurações.

A utilização de cada ferramenta dependerá da compatibilidade com o tipo de aplicação analisada.

## 6. Arquitetura da Aplicação

O CyberAudit será desenvolvido segundo uma arquitetura modular, separando a interface gráfica, a lógica de negócio, os motores de análise e o acesso à base de dados.

A organização principal do projeto será:

- **Interface gráfica:** interação entre o utilizador e a aplicação.
- **Services:** implementação das regras e operações da aplicação.
- **Models:** representação dos dados e entidades.
- **Repositories:** comunicação com a base de dados.
- **Analyzers:** coordenação dos diferentes tipos de análise.
- **Integrations:** comunicação com ferramentas externas.
- **Security:** autenticação, permissões e proteção dos dados.
- **Database:** inicialização e gestão da base de dados.

A base de dados SQLite será armazenada localmente, num ficheiro próprio da aplicação, permitindo guardar os dados de organizações, utilizadores, aplicações, auditorias e vulnerabilidades.

## 7. Segurança e Limitações

A segurança será uma preocupação fundamental durante o desenvolvimento.

Serão consideradas medidas como:

- Proteção das palavras-passe através de hashing seguro.
- Separação dos dados das diferentes organizações.
- Validação de ficheiros, caminhos e endereços.
- Utilização de consultas SQL parametrizadas.
- Registo das operações relevantes.
- Limitação dos recursos utilizados durante as análises.
- Isolamento dos processos externos sempre que possível.

As análises dinâmicas serão realizadas exclusivamente em aplicações e sistemas próprios ou para os quais exista autorização explícita.

O CyberAudit não pretende garantir a deteção de todas as vulnerabilidades. Os resultados das ferramentas de análise poderão incluir falsos positivos e deverão ser avaliados antes de serem considerados vulnerabilidades confirmadas.

## 8. Desenvolvimento do Projeto

O desenvolvimento será dividido em várias etapas:

1. Preparação do ambiente de desenvolvimento e estrutura do projeto.
2. Criação da interface gráfica.
3. Implementação da autenticação e gestão de utilizadores.
4. Implementação da base de dados.
5. Desenvolvimento da gestão de aplicações.
6. Implementação dos primeiros motores de análise.
7. Integração de ferramentas externas de segurança.
8. Desenvolvimento da gestão de vulnerabilidades e riscos.
9. Criação de relatórios e comparação de auditorias.
10. Realização de testes, documentação e criação dos executáveis.

A implementação será progressiva, começando pelas funcionalidades essenciais e acrescentando novos módulos ao longo do desenvolvimento.

## 9. Resultado Esperado

Pretende-se desenvolver uma aplicação desktop funcional, capaz de centralizar diferentes processos de auditoria de segurança informática.

O resultado final deverá permitir aos utilizadores selecionar aplicações locais ou remotas, executar análises compatíveis, consultar vulnerabilidades, acompanhar as respetivas correções e gerar relatórios que facilitem a avaliação da segurança dos sistemas.

O projeto pretende demonstrar conhecimentos de programação em Python, desenvolvimento de interfaces gráficas, bases de dados, segurança informática, integração de ferramentas externas e desenvolvimento de software.

## 10. Âmbito do Projeto

O CyberAudit será desenvolvido no âmbito da Prova de Aptidão Profissional de 2027.

O projeto será implementado de forma modular e progressiva, permitindo a evolução futura da aplicação através da integração de novas ferramentas, tecnologias e métodos de análise de segurança.

---

**CyberAudit — Analyze. Assess. Secure.**

*Projeto de desenvolvimento de software e auditoria de segurança informática — PAP 2027.*


