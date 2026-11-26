**📌 Contexto Acadêmico:** Projeto desenvolvido na Situação de Aprendizagem Prática do preparatório **SAEP 2026** *(SENAI — Técnico em Desenvolvimento de Sistemas)*. 

#### 🎯 O Problema & A Solução

Em uma final de campeonato, dois headsets queimaram ao mesmo tempo e a equipe técnica descobriu tarde demais que não havia reserva no almoxarifado. Ninguém sabia qual técnico tinha retirado os últimos equipamentos, pois o controle era feito em planilhas soltas e mensagens de WhatsApp. 

O **ArenaXP** resolve esse gargalo ao centralizar o inventário de equipamentos gamer (mouses, teclados, headsets, monitores e placas de captura), garantindo: 

* ✅ **Rastreabilidade total** de quem retirou ou devolveu cada item.
* 🛡️ **Bloqueio automático** de saídas maiores que o saldo disponível.
* 🚨 **Alertas visuais imediatos** quando um equipamento atinge o nível mínimo de segurança.

#### ✨ Funcionalidades Principais

MóduloRecursos Implementados
**🔐 **Autenticação & Sessão****
Login e logout com e-mail e senha; exibição contínua do técnico logado no cabeçalho de todas as telas.
**🖥️ **CRUD de Equipamentos****
Cadastro, edição, listagem e exclusão com validação de campos e feedback visual (sucesso/erro).
**🔍 **Busca & Filtros****
Pesquisa instantânea por nome ou código de patrimônio (*case-insensitive*) combinada com filtro por categoria.
**📦 **Gestão de Estoque****
Listagem em ordem alfabética (A–Z) exibindo saldo atual, estoque mínimo e indicador visual (**Verde = OK** / **Vermelho = Crítico**).
**🔄 **Movimentações****
Registro de entradas e saídas com data/hora, observação do evento/torneio e vínculo automático ao usuário logado.
**📊 **Dashboard****
Painel inicial consolidado com total de equipamentos, itens em estado crítico e histórico recente.

#### 🛡️ Regras de Negócio

RegraComportamento Esperado no Sistema
****Saldo Insuficiente****
Saídas maiores que o saldo disponível são bloqueadas com mensagem de erro; o estoque permanece intacto.
****Alerta de Estoque Mínimo****
Sempre que saldo <= estoque mínimo após uma saída, o sistema destaca o alerta **"ESTOQUE CRÍTICO / ABAIXO DO MÍNIMO"**.
****Unicidade de Patrimônio****
O código de patrimônio é único; tentativas de cadastro duplicado são rejeitadas no formulário.
****Valores Não Negativos****
Quantidade atual e estoque mínimo possuem validação para impedir números negativos.
****Integridade Histórica****
Equipamentos que já possuem movimentações não podem ser excluídos, preservando a auditoria.
****Proteção de Rotas****
Todas as páginas internas exigem autenticação; acessos não autorizados redirecionam para /login.
****Concorrência Segura****
Atualizações de saldo utilizam **bloqueio pessimista**, evitando inconsistências em saídas simultâneas.

#### 🛠️ Stack Tecnológica

* **Back-end:** Java 17+, Spring Boot 3.5 (Spring Web, Spring Data JPA, Spring Validation)
* **Segurança:** Spring Security com criptografia de senhas em hash **BCrypt**
* **Front-end:** Thymeleaf, HTML5 e CSS3 customizado
* **Banco de Dados:** MySQL 8+ (arenaxp_db)
* **Build & Testes:** Apache Maven, **JUnit 5** e **Mockito**

#### 🗄️ Modelo de Dados

O banco arenaxp_db é estruturado em **3 tabelas principais**, onde cada movimentação está vinculada a um equipamento e ao usuário responsável: 

Mostrar código

Ocultar código

Baixar SVG do diagrama

ER

erDiagram
    USUARIOS ||--o{ MOVIMENTACOES : registra
    EQUIPAMENTOS ||--o{ MOVIMENTACOES : "sofre"

    USUARIOS {
        BIGINT id PK
        VARCHAR nome
        VARCHAR email UK
        VARCHAR senha
        VARCHAR perfil
    }
    EQUIPAMENTOS {
        BIGINT id PK
        VARCHAR codigo_patrimonio UK
        VARCHAR nome
        VARCHAR categoria
        VARCHAR especificacao_tecnica
        INT quantidade_atual
        INT estoque_minimo
    }
    MOVIMENTACOES {
        BIGINT id PK
        VARCHAR tipo_movimentacao
        INT quantidade
        DATETIME data_hora
        VARCHAR observacao_evento
        BIGINT equipamento_id FK
        BIGINT usuario_id FK
    }

Use o código com cuidado.

Copiar o texto do código para a área de transferência.

💡 O script 02_Banco_de_Dados/arenaxp_db.sql cria o schema, aplica as restrições (UNIQUE, CHECK, FOREIGN KEY) e insere uma carga inicial com **3 usuários, 5 equipamentos e 4 movimentações**. 

#### 🚀 Como Executar o Projeto

#### 📋 Pré-requisitos

* **JDK 17** ou superior
* **Apache Maven 3.8+**
* **MySQL 8+** em execução

#### ⚙️ Passo a Passo

1. **Clone o repositório** 

bash

git clone <url-do-repositorio>
cd <pasta-do-repositorio>

Use o código com cuidado.

Copiar o texto do código para a área de transferência.
2. **Crie o banco de dados e importe a carga inicial** *(⚠️ Atenção: o script recria as tabelas do arenaxp_db)* 

bash

mysql -u root -p < 02_Banco_de_Dados/arenaxp_db.sql

Use o código com cuidado.

Copiar o texto do código para a área de transferência.
3. **Configure as credenciais do banco**
Edite o arquivo 03_Codigo_Fonte/arenaxp-app/src/main/resources/application.properties com o seu usuário e senha do MySQL: 

properties

spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha

Use o código com cuidado.

Copiar o texto do código para a área de transferência.
4. **Execute a aplicação** 

bash

cd 03_Codigo_Fonte/arenaxp-app
mvn spring-boot:run

Use o código com cuidado.

Copiar o texto do código para a área de transferência.
5. **Acesse no navegador**
Abra http://localhost:8080 *(caso a porta esteja em uso, ajuste server.port no application.properties)*.

#### 🔑 Usuários de Teste

Utilize as credenciais abaixo para explorar os diferentes perfis do sistema: 

PerfilE-mailSenha
****ADMIN****
admin@arenaxp.comadmin123
****TECNICO****
carlos@arenaxp.comtecnico123
****COORDENADOR****
marina@arenaxp.comtecnico123

#### 🧭 Mapa de Rotas

RotaAcessoDescrição
**/login**
🌐 PúblicoTela de autenticação com tratamento de erro para credenciais inválidas.
**/**
🔒 AutenticadoDashboard inicial com resumo operacional e alertas de estoque.
**/equipamentos**
🔒 AutenticadoGestão completa de equipamentos, busca e filtros por categoria.
**/estoque**
🔒 AutenticadoControle de saldo (A–Z), lançamentos de entrada/saída e alertas críticos.
**/movimentacoes**
🔒 AutenticadoLinha do tempo cronológica de todas as movimentações registradas.

#### 🧪 Testes e Qualidade

Os testes unitários validam os cenários críticos da regra de negócio (saída superior ao saldo, saída válida, entrada, atingimento do estoque mínimo e quantidades inválidas) de forma isolada, sem depender do MySQL: 

bash

cd 03_Codigo_Fonte/arenaxp-app
mvn test

Use o código com cuidado.

Copiar o texto do código para a área de transferência.

📑 O relatório detalhado contendo os **15 casos de teste** e suas respectivas evidências em tela está disponível em 04_Testes/Relatorio_Testes_Evidencias.pdf. 

#### 📂 Estrutura do Repositório

Mostrar código

Ocultar código

Baixar SVG do diagrama

ASCII

.
├── 📁 01_Documentacao/        # DER conceitual, MER lógico e guia de execução
├── 📁 02_Banco_de_Dados/      # arenaxp_db.sql (DDL + carga inicial de dados)
├── 📁 03_Codigo_Fonte/
│   └── 📁 arenaxp-app/        # Aplicação Maven + Spring Boot
│       └── src/main/java/br/senai/arenaxp/
│           ├── 📂 controller/ # Rotas web e controle de views
│           ├── 📂 model/      # Entidades JPA e enums
│           ├── 📂 repository/ # Interfaces Spring Data JPA
│           ├── 📂 security/   # Configuração Spring Security & BCrypt
│           └── 📂 service/    # Regras de negócio e controle de saldo
└── 📁 04_Testes/              # Relatório completo de testes e evidências

Use o código com cuidado.

Copiar o texto do código para a área de transferência.
