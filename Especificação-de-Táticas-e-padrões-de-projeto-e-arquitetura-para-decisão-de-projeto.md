Não sei se está certo 
# Especificação de Táticas, Padrões de Projeto e Arquitetura para Decisão de Projeto

## 1. Introdução

Este documento apresenta as decisões arquiteturais, táticas de qualidade e padrões de projeto recomendados para o sistema de revenda segura de ingressos.

O objetivo é definir uma arquitetura robusta, escalável, segura e de fácil manutenção, alinhada aos requisitos funcionais e não funcionais levantados.

O sistema atua como mediador entre compradores e vendedores de ingressos, garantindo segurança nas transações, validação de usuários e controle das negociações.

---

# 2. Objetivos Arquiteturais

A arquitetura do sistema deve atender principalmente aos seguintes atributos de qualidade:

- Segurança
- Escalabilidade
- Disponibilidade
- Desempenho
- Manutenibilidade
- Confiabilidade
- Auditabilidade
- Usabilidade

Esses atributos estão diretamente relacionados aos requisitos não funcionais definidos no projeto.

---

# 3. Estilo Arquitetural Escolhido

## 3.1 Arquitetura em Camadas (Layered Architecture)

O sistema utilizará arquitetura em camadas devido à simplicidade de organização, separação de responsabilidades e facilidade de manutenção.

### Camadas da aplicação

### 1. Camada de Apresentação (Frontend)

Responsável pela interface com o usuário.

#### Funções

- Exibição de anúncios
- Cadastro e login
- Busca de eventos
- Negociação
- Painel administrativo
- Avaliações

#### Tecnologias sugeridas

- React
- Next.js
- Tailwind CSS

---

### 2. Camada de Aplicação (Backend/API)

Responsável pelas regras de negócio.

#### Funções

- Processamento de pagamentos
- Controle de negociações
- Gestão de anúncios
- Validação de usuários
- Controle de autenticação
- Mediação de conflitos

#### Tecnologias sugeridas

- Node.js
- NestJS ou Express

---

### 3. Camada de Domínio

Responsável pelas entidades e regras centrais do negócio.

#### Entidades principais

- Usuário
- Comprador
- Vendedor
- Evento
- Ingresso
- Anúncio
- Negociação
- Pagamento
- Avaliação
- Chamado

---

### 4. Camada de Persistência

Responsável pelo acesso ao banco de dados.

#### Tecnologias sugeridas

- PostgreSQL
- Prisma ORM ou TypeORM

---

### 5. Camada de Infraestrutura

Responsável pelos serviços externos.

#### Funções

- Gateway de pagamento
- Serviço de e-mail
- Serviço de notificações
- Logs
- Monitoramento
- Armazenamento de documentos

#### Tecnologias sugeridas

- AWS S3
- Stripe/Mercado Pago
- Redis
- RabbitMQ
- Docker

---

# 4. Arquitetura Geral do Sistema

## 4.1 Modelo Arquitetural

O sistema seguirá inicialmente um modelo monolítico modular.

### Motivos da escolha

- Facilidade de desenvolvimento inicial
- Menor complexidade operacional
- Facilidade de manutenção para equipes pequenas
- Menor custo de infraestrutura
- Melhor integração entre módulos no início do projeto

### Evolução futura

O sistema poderá evoluir para microsserviços conforme crescimento da plataforma.

#### Serviços candidatos para separação futura

- Serviço de pagamentos
- Serviço de notificações
- Serviço de autenticação
- Serviço de chat
- Serviço de auditoria

---

# 5. Táticas Arquiteturais por Atributo de Qualidade

## 5.1 Segurança

### Objetivo

Garantir proteção de dados, autenticação segura e prevenção contra fraudes.

### Táticas adotadas

#### Autenticação JWT

- Tokens para autenticação de usuários
- Sessões stateless
- Expiração automática

#### Criptografia de senhas

- Uso de bcrypt
- Hash irreversível

#### Controle de acesso por papéis (RBAC)

##### Papéis

- Visitante
- Comprador
- Vendedor
- Administrador

#### HTTPS obrigatório

- Criptografia de tráfego
- Proteção contra interceptação

#### Validação de documentos

- Aprovação manual ou automatizada
- Prevenção de fraudes

#### Logs de auditoria

- Registro de ações críticas
- Histórico de pagamentos
- Registro de alterações

#### Proteção contra ataques

- Rate limiting
- Proteção CSRF
- Sanitização de entrada
- Proteção XSS
- Proteção SQL Injection

---

## 5.2 Desempenho

### Objetivo

Garantir respostas rápidas mesmo com múltiplos usuários.

### Táticas adotadas

#### Cache com Redis

##### Aplicações

- Eventos populares
- Consultas frequentes
- Sessões temporárias

#### Paginação

Evitar carregamento excessivo de anúncios.

#### Processamento assíncrono

##### Aplicações

- Envio de e-mails
- Notificações
- Auditoria
- Geração de comprovantes

#### Filas com RabbitMQ

Melhora processamento concorrente.

#### Índices no banco de dados

##### Campos indexados

- Evento
- Cidade
- Data
- Usuário
- Status da transação

---

## 5.3 Escalabilidade

### Objetivo

Permitir crescimento da plataforma sem perda de desempenho.

### Táticas adotadas

#### Escalabilidade horizontal

- Uso de containers Docker
- Balanceamento de carga

#### Separação modular

##### Módulos independentes

- Usuários
- Eventos
- Pagamentos
- Negociações
- Avaliações
- Suporte

#### Banco relacional escalável

- PostgreSQL
- Replicação futura

#### Serviços desacoplados

Comunicação por filas e eventos.

---

## 5.4 Disponibilidade

### Objetivo

Garantir funcionamento contínuo do sistema.

### Táticas adotadas

#### Deploy em nuvem

##### Sugestões

- AWS
- Azure
- Google Cloud

#### Balanceamento de carga

Distribuição de requisições.

#### Monitoramento contínuo

##### Ferramentas

- Grafana
- Prometheus
- CloudWatch

#### Backups automáticos

- Backup diário
- Recuperação rápida

#### Health Checks

Monitoramento dos serviços ativos.

---

## 5.5 Confiabilidade

### Objetivo

Garantir integridade das transações.

### Táticas adotadas

#### Transações ACID

Principalmente em:

- Compras
- Pagamentos
- Liberação de valores

#### Sistema de escrow

Valor fica retido até confirmação do ingresso.

#### Confirmação dupla

- Transferência registrada
- Recebimento confirmado

#### Recuperação automática

Rollback em falhas críticas.

---

## 5.6 Manutenibilidade

### Objetivo

Facilitar manutenção e evolução do sistema.

### Táticas adotadas

#### Separação de responsabilidades

Uso de arquitetura em camadas.

#### Código modular

Cada domínio isolado.

#### Padrões de projeto

Uso de padrões para padronização.

#### Documentação contínua

- Swagger/OpenAPI
- Diagramas UML
- Documentação técnica

#### Testes automatizados

- Testes unitários
- Testes de integração
- Testes E2E

---

# 6. Padrões de Projeto Utilizados

## 6.1 Repository Pattern

### Objetivo

Separar lógica de acesso ao banco da regra de negócio.

### Aplicação

- Usuários
- Eventos
- Pagamentos
- Negociações

### Benefícios

- Facilidade de manutenção
- Melhor testabilidade
- Desacoplamento

---

## 6.2 Service Layer Pattern

### Objetivo

Centralizar regras de negócio.

### Aplicação

- CompraService
- PagamentoService
- AuthService
- NegociacaoService

### Benefícios

- Organização do código
- Reutilização
- Facilidade de manutenção

---

## 6.3 Factory Pattern

### Objetivo

Padronizar criação de objetos.

### Aplicação

- Criação de notificações
- Estratégias de pagamento
- Tipos de usuário

### Benefícios

- Flexibilidade
- Redução de dependência

---

## 6.4 Strategy Pattern

### Objetivo

Permitir múltiplas estratégias de pagamento.

### Aplicação

#### Métodos

- Pix
- Cartão
- Carteira digital

### Benefícios

- Extensibilidade
- Baixo acoplamento

---

## 6.5 Observer Pattern

### Objetivo

Implementar sistema de notificações.

### Aplicação

#### Eventos

- Compra realizada
- Nova proposta
- Transferência confirmada
- Suporte aberto

### Benefícios

- Comunicação desacoplada
- Melhor escalabilidade

---

## 6.6 Singleton Pattern

### Objetivo

Garantir instância única.

### Aplicação

- Logger
- Configurações
- Conexão de banco

---

## 6.7 MVC (Model-View-Controller)

### Objetivo

Separar interface, controle e dados.

### Aplicação

Frontend e backend.