# 🛡️ CyberAudit

### Plataforma Desktop de Auditoria de Segurança e Gestão de Vulnerabilidades

<p align="center">
  <img src="caminho/para/logotipo.png" alt="CyberAudit Logo" width="220">
</p>

<p align="center">
  <strong>Analyze. Assess. Secure.</strong>
</p>

<p align="center">
  Uma plataforma centralizada para analisar aplicações, identificar vulnerabilidades, avaliar riscos e acompanhar a sua resolução.
</p>

<p align="center">
  ![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
  ![PySide6](https://img.shields.io/badge/Interface-PySide6-41CD52?logo=qt&logoColor=white)
  ![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white)
  ![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)
  ![Project](https://img.shields.io/badge/PAP-2027-blue)
</p>

---

## 📌 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Objetivos](#-objetivos)
- [Aplicações Suportadas](#-aplicações-suportadas)
- [Funcionalidades](#-funcionalidades)
- [Motores de Análise](#-motores-de-análise)
- [Ferramentas Integradas](#-ferramentas-integradas)
- [Tecnologias](#-tecnologias)
- [Arquitetura](#-arquitetura)
- [Segurança](#-segurança)
- [Plano de Desenvolvimento](#-plano-de-desenvolvimento)
- [Resultado Esperado](#-resultado-esperado)

---

## 🔍 Sobre o Projeto

O **CyberAudit** é um projeto de desenvolvimento de uma aplicação desktop dedicada à auditoria de segurança informática e à gestão de vulnerabilidades em aplicações e sistemas.

O objetivo é criar uma plataforma que centralize diferentes processos de análise de segurança, permitindo identificar possíveis vulnerabilidades, avaliar os riscos associados e acompanhar a resolução dos problemas encontrados.

A aplicação será desenvolvida para funcionar em **Windows, macOS e Linux**, através de uma interface gráfica própria, sem necessidade de utilização de um navegador de Internet.

O projeto será desenvolvido no âmbito da **Prova de Aptidão Profissional (PAP) de 2027**.

## 🎯 Objetivos

O CyberAudit pretende:

- Desenvolver uma aplicação desktop intuitiva e de fácil utilização.
- Permitir a gestão de organizações e utilizadores.
- Implementar um sistema de autenticação seguro.
- Registar e gerir diferentes aplicações e sistemas.
- Integrar ferramentas externas de análise de segurança.
- Identificar e classificar vulnerabilidades.
- Apresentar recomendações para a resolução dos problemas.
- Avaliar os riscos associados às vulnerabilidades.
- Acompanhar o estado das correções.
- Gerar relatórios técnicos de auditoria.
- Comparar resultados de auditorias realizadas em diferentes momentos.

## 💻 Aplicações Suportadas

O CyberAudit pretende permitir a análise de diferentes tipos de aplicações e projetos.

| Tipo | Descrição |
|---|---|
| 🌐 Aplicações Web | Sites, plataformas online e aplicações Web. |
| 🔌 APIs | Serviços e interfaces de programação, incluindo REST APIs. |
| 🖥️ Aplicações Desktop | Programas desenvolvidos para Windows, macOS e Linux. |
| 📂 Projetos de Código | Projetos desenvolvidos em Python, Java, JavaScript, C#, PHP, entre outras linguagens. |

A compatibilidade das análises dependerá das tecnologias utilizadas e das ferramentas disponíveis.

## ⚙️ Funcionalidades

### 👥 Gestão de Organizações e Utilizadores

Gestão de várias organizações, com separação dos respetivos dados.

Estão previstos três níveis de acesso:

| Perfil | Permissões |
|---|---|
| `ADMIN` | Gestão de organizações, utilizadores e configurações. |
| `ANALISTA` | Criação e execução de auditorias e gestão de vulnerabilidades. |
| `LEITOR` | Consulta de auditorias, informações e relatórios. |

### 🔐 Autenticação e Segurança

- Autenticação local através de email e palavra-passe.
- Proteção das palavras-passe com Argon2id.
- Nunca armazenar palavras-passe em texto simples.
- Configuração inicial da aplicação.
- Criação da primeira organização e conta de administrador.

### 📁 Gestão e Seleção de Aplicações

O utilizador poderá adicionar aplicações através de duas modalidades:

**Seleção local**
- Selecionar pastas ou ficheiros do computador.
- Identificar linguagens e tecnologias utilizadas.
- Analisar código-fonte, ficheiros de configuração e dependências.

**Seleção remota**
- Introduzir o URL de uma aplicação Web.
- Introduzir o endereço de uma API.
- Importar especificações OpenAPI.

### 🐛 Gestão de Vulnerabilidades

Cada vulnerabilidade poderá apresentar:

- Nome e descrição.
- Identificador CWE, quando aplicável.
- Classificação de gravidade.
- Pontuação CVSS, quando disponível.
- Ficheiro ou componente afetado.
- Recomendações de correção.
- Responsável pela resolução.
- Estado atual.

Estados previstos:

`Por analisar` · `Confirmada` · `Por corrigir` · `Em correção` · `Resolvida` · `Risco aceite`

### 📊 Gestão de Riscos

Avaliação dos riscos considerando:

- Gravidade técnica.
- Exposição da aplicação.
- Impacto potencial para a organização.
- Prioridade de resolução.

### 📄 Relatórios e Histórico

- Histórico de auditorias.
- Relatórios técnicos.
- Resumos de vulnerabilidades por gravidade.
- Comparação entre auditorias.
- Acompanhamento da evolução da segurança.
- Identificação de vulnerabilidades corrigidas e ainda existentes.

---

## 🔬 Motores de Análise

O CyberAudit pretende integrar diferentes métodos de análise de segurança.

| Motor | Descrição |
|---|---|
| **SAST** | Análise estática do código-fonte, sem executar a aplicação. |
| **DAST** | Testes de segurança em aplicações em execução. |
| **SCA** | Identificação de vulnerabilidades em bibliotecas e dependências. |
| **API Security** | Análise da segurança de APIs e dos seus endpoints. |
| **Configuration Analysis** | Identificação de configurações potencialmente inseguras. |

A arquitetura modular permitirá adicionar novas ferramentas e métodos de análise ao longo do desenvolvimento.

## 🧰 Ferramentas Integradas

Em vez de desenvolver todos os motores de análise de raiz, o CyberAudit pretende integrar ferramentas especializadas.

| Ferramenta | Utilização |
|---|---|
| [SonarQube](https://www.sonarsource.com/products/sonarqube/) | Análise estática de código. |
| [OWASP ZAP](https://www.zaproxy.org/) | Testes dinâmicos de aplicações Web. |
| [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) | Identificação de dependências vulneráveis. |
| [Trivy](https://trivy.dev/) | Análise de vulnerabilidades em dependências, imagens e configurações. |

Os resultados serão recolhidos e apresentados numa interface centralizada, facilitando a sua consulta e gestão.

## 🛠️ Tecnologias

As tecnologias previstas para o desenvolvimento são:

| Tecnologia | Finalidade |
|---|---|
| **Python 3.12+** | Linguagem principal. |
| **PySide6** | Desenvolvimento da interface gráfica. |
| **SQLite** | Base de dados local. |
| **Argon2id** | Hashing de palavras-passe. |
| **Pytest** | Testes automáticos. |
| **PyInstaller** | Criação de executáveis. |
| **Git** | Controlo de versões. |
| **GitHub** | Alojamento e gestão do código. |

## 🏗️ Arquitetura

O CyberAudit será desenvolvido segundo uma arquitetura modular, separando as diferentes responsabilidades da aplicação.

| Componente | Responsabilidade |
|---|---|
| `UI` | Interface gráfica e interação com o utilizador. |
| `Models` | Representação dos dados e entidades. |
| `Services` | Regras e lógica de negócio. |
| `Repositories` | Comunicação com a base de dados. |
| `Analyzers` | Coordenação dos motores de análise. |
| `Integrations` | Integração com ferramentas externas. |
| `Security` | Autenticação, permissões e proteção dos dados. |
| `Database` | Inicialização e gestão da base de dados. |

A base de dados SQLite será armazenada localmente, num ficheiro próprio da aplicação, permitindo guardar organizações, utilizadores, aplicações, auditorias e vulnerabilidades.

## 🔒 Segurança

A segurança será uma prioridade durante todo o desenvolvimento.

Serão consideradas as seguintes medidas:

- Hashing seguro das palavras-passe.
- Separação dos dados das diferentes organizações.
- Validação de ficheiros, caminhos e endereços.
- Utilização de consultas SQL parametrizadas.
- Registo das operações relevantes.
- Limitação dos recursos utilizados nas análises.
- Isolamento dos processos externos sempre que possível.

**Nota:** As análises dinâmicas serão realizadas exclusivamente em aplicações e sistemas próprios ou para os quais exista autorização explícita.

Os resultados das ferramentas poderão incluir falsos positivos. Por esse motivo, as vulnerabilidades identificadas deverão ser avaliadas antes de serem consideradas confirmadas.

O CyberAudit não pretende garantir a deteção de todas as vulnerabilidades existentes numa aplicação.

## 🗺️ Plano de Desenvolvimento

O desenvolvimento será realizado progressivamente, através das seguintes etapas:

| Fase | Desenvolvimento |
|---|---|
| 01 | Preparação do ambiente e estrutura do projeto. |
| 02 | Desenvolvimento da interface gráfica. |
| 03 | Autenticação e gestão de utilizadores. |
| 04 | Implementação da base de dados. |
| 05 | Gestão e seleção de aplicações. |
| 06 | Desenvolvimento dos primeiros motores de análise. |
| 07 | Integração de ferramentas externas. |
| 08 | Gestão de vulnerabilidades e riscos. |
| 09 | Relatórios e comparação de auditorias. |
| 10 | Testes, documentação e criação dos executáveis. |

## 🚀 Resultado Esperado

Pretende-se desenvolver uma aplicação desktop capaz de centralizar diferentes processos de auditoria de segurança informática.

O utilizador deverá conseguir selecionar aplicações locais ou remotas, executar análises compatíveis, consultar vulnerabilidades, avaliar riscos, acompanhar correções e gerar relatórios técnicos.

A arquitetura modular permitirá ainda expandir o CyberAudit futuramente, através da integração de novas ferramentas, linguagens e métodos de análise.

---

<p align="center">
  <strong>CyberAudit</strong>
  <br>
  Analyze. Assess. Secure.
  <br><br>
  Desenvolvido no âmbito da Prova de Aptidão Profissional — 2027.
</p>


