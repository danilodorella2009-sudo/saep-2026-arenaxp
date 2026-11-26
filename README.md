#### 🎮 ArenaXP — Sistema de Gestão de Equipamentos e Estoque

Sistema web full-stack desenvolvido em **Java & Spring Boot** para o controle de inventário, categorização de equipamentos e rastreabilidade de movimentações de estoque (**SAEP 2026 — Projeto 01**). 

#### 📋 Sobre o Projeto

O **ArenaXP** foi projetado para centralizar e automatizar o gerenciamento de equipamentos, garantindo integridade nos registros de entrada e saída e oferecendo visibilidade rápida sobre o estado do estoque. A aplicação segue o padrão arquitetural **MVC (Model-View-Controller)**, integrando regras de negócio validadas no back-end, autenticação segura e interfaces responsivas renderizadas no servidor. 

#### ✨ Funcionalidades

MóduloDescriçãoComponentes Principais
**🔐 **Autenticação****
Controle de acesso e proteção de rotas com Spring Security.SecurityConfig, UsuarioDetailsService, LoginController
**📊 **Dashboard****
Painel inicial com visão consolidada dos indicadores do sistema.DashboardController, dashboard.html
**🖥️ **Equipamentos****
Cadastro, consulta, edição e classificação por categorias.EquipamentoController, Equipamento, Categorias
**📦 **Estoque****
Monitoramento de saldos e validação de regras de negócio.EstoqueController, EstoqueService, RegraNegocioException
**🔄 **Movimentações****
Registro e histórico detalhado de entradas e saídas (TipoMovimentacao).MovimentacaoController, Movimentacao

#### 🛠️ Stack Tecnológica

* **Linguagem:** Java
* **Framework Back-end:** Spring Boot (Spring MVC, Spring Data JPA, Spring Security)
* **Front-end:** HTML5, CSS3, Thymeleaf
* **Banco de Dados:** SQL (arenaxp_db.sql)
* **Build & Dependências:** Apache Maven (pom.xml)
* **Qualidade & Testes:** JUnit (EstoqueServiceTest) e documentação de evidências

#### 📂 Arquitetura e Estrutura de Pastas

Mostrar código

Ocultar código

Baixar SVG do diagrama

ASCII

SAEP_2026_Projeto01_ArenaXP_GuilhermeFelberque/
├── 📁 01_Documentacao/
│   ├── 🖼️ DER_Conceitual_ArenaXP.png          # Diagrama Entidade-Relacionamento Conceitual
│   ├── 🖼️ MER_Logico_ArenaXP.png              # Modelo Entidade-Relacionamento Lógico
│   └── 📄 README_Execucao.txt                 # Guia complementar de execução
│
├── 📁 02_Banco_de_Dados/
│   └── 🗄️ arenaxp_db.sql                      # Script DDL/DML de criação e carga do banco
│
├── 📁 03_Codigo_Fonte/
│   └── 📁 arenaxp-app/                        # Projeto Maven / Spring Boot
│       ├── 📁 src/main/java/br/senai/arenaxp/
│       │   ├── 📂 controller/                 # Controladores web e advices globais
│       │   ├── 📂 model/                      # Entidades JPA e Enums de domínio
│       │   ├── 📂 repository/                 # Camada de persistência (Spring Data JPA)
│       │   ├── 📂 security/                   # Configuração de segurança e sessão
│       │   └── 📂 service/                    # Regras de negócio e exceções customizadas
│       ├── 📁 src/main/resources/
│       │   ├── 📂 static/css/                 # Estilização (style.css)
│       │   ├── 📂 templates/                  # Views Thymeleaf e fragmentos reutilizáveis
│       │   └── ⚙️ application.properties      # Configurações de banco e servidor
│       └── 📁 src/test/java/br/senai/arenaxp/
│           └── 📂 service/                    # Testes unitários (EstoqueServiceTest)
│
└── 📁 04_Testes/
    └── 📑 Relatorio_Testes_Evidencias.pdf     # Relatório completo de testes e evidências

Use o código com cuidado.

Copiar o texto do código para a área de transferência.

#### 🚀 Como Executar o Projeto

#### 1. Pré-requisitos

Certifique-se de ter instalado em sua máquina: 

* **JDK** (Java Development Kit 17 ou superior)
* **Apache Maven** (3.8+)
* **SGBD Relacional** compatível com o script SQL (ex.: MySQL ou PostgreSQL)

#### 2. Configuração do Banco de Dados

1. Abra seu cliente SQL de preferência.
2. Execute o script disponível em 02_Banco_de_Dados/arenaxp_db.sql para criar o schema, as tabelas e os dados iniciais.
3. Configure o acesso ao banco no arquivo 03_Codigo_Fonte/arenaxp-app/src/main/resources/application.properties: 

properties

spring.datasource.url=jdbc:mysql://localhost:3306/arenaxp_db
spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha

Use o código com cuidado.

Copiar o texto do código para a área de transferência.

#### 3. Inicialização da Aplicação

1. Acesse a pasta raiz da aplicação Spring Boot: 

bash

cd SAEP_2026_Projeto01_ArenaXP_GuilhermeFelberque/03_Codigo_Fonte/arenaxp-app

Use o código com cuidado.

Copiar o texto do código para a área de transferência.
2. Compile e inicie o servidor embutido: 

bash

mvn spring-boot:run

Use o código com cuidado.

Copiar o texto do código para a área de transferência.
3. Abra o navegador e acesse localhost:8080.

#### 🧪 Testes e Qualidade

O projeto conta com testes unitários automatizados para validar as regras críticas de movimentação e saldo de estoque, além de um relatório formal de evidências: 

* **Executar testes automatizados:** 

bash

mvn test

Use o código com cuidado.

Copiar o texto do código para a área de transferência.
* **Documentação de testes:** Consulte o arquivo 04_Testes/Relatorio_Testes_Evidencias.pdf para visualizar os cenários testados e as evidências de execução.

#### 👤 Autor

**Guilherme Felberque**
Projeto desenvolvido para a avaliação prática **SAEP 2026 — SENAI**.
