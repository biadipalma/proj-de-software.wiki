# Plano de Testes — UC05: Compra de Ingresso

## Plataforma de Revenda Segura de Ingressos

**Autores:**  
Beatriz Di Palma Carvalho · Beatriz Silva Nóbrega · Eduardo Kenji Hernandes Ikematu

---

# 1. Objetivo

Validar o funcionamento completo do processo de compra de ingresso na plataforma de revenda segura, garantindo que:

- O comprador consiga adquirir ingressos disponíveis
- O pagamento seja processado e retido corretamente via mecanismo de escrow
- A transferência do ingresso ocorra de forma segura após confirmação do pagamento
- O pagamento seja liberado ao vendedor após confirmação do recebimento pelo comprador
- Todos os fluxos alternativos (A1 e A2) e situações de timeout sejam tratados adequadamente
- A transação seja registrada e auditável no sistema

---

# 2. Caso de Uso Testado

| Campo | Descrição |
|---|---|
| **Identificador** | UC05 — Compra de Ingresso |
| **Atores** | Comprador, Vendedor, Sistema |
| **Pré-condição** | Anúncio ativo e disponível; comprador autenticado e validado |
| **Pós-condição** | Transação concluída, registrada e auditável no sistema |
| **Requisitos Funcionais** | RF17, RF18, RF19, RF20, RF21, RF22, RF24, RF25, RF26, RF27, RF28 |
| **Requisitos Não Funcionais** | RNF01, RNF02, RNF05, RNF07, RNF08, RNF10, RNF11, RNF12, RNF13, RNF21, RNF22 |

---

# 3. Fluxo Principal do Caso de Uso

| Nº | Passo |
|---|---|
| 1 | Comprador seleciona anúncio de ingresso |
| 2 | Sistema verifica disponibilidade do ingresso |
| 3 | Sistema bloqueia ingresso temporariamente |
| 4 | Sistema solicita dados de pagamento ao comprador |
| 5 | Comprador informa dados e realiza pagamento |
| 6 | Sistema processa a transação junto ao gateway de pagamento |
| 7 | Sistema retém o valor (mecanismo de escrow) |
| 8 | Sistema notifica o vendedor sobre a venda |
| 9 | Vendedor transfere o ingresso ao comprador |
| 10 | Comprador confirma o recebimento do ingresso |
| 11 | Sistema libera o pagamento ao vendedor |
| 12 | Sistema registra a transação como concluída |

## Fluxos Alternativos

### A1 — Dados de pagamento inválidos ou incompletos

- Sistema detecta erro nos dados de pagamento antes de acionar o gateway
- Sistema exibe mensagem de validação e solicita correção
- Ingresso permanece bloqueado; fluxo retorna ao passo 4

### A2 — Falha na validação do pagamento pelo gateway

- Gateway rejeita o pagamento (cartão sem saldo, Pix recusado, etc.)
- Sistema cancela a compra e libera o ingresso
- Comprador é notificado com o motivo da rejeição

---

# 4. Estratégia de Teste

## 4.1 Teste Funcional

Valida os requisitos funcionais percorrendo os passos do fluxo principal e dos fluxos alternativos, verificando seleção e bloqueio do ingresso, processamento e retenção do pagamento (escrow), notificação e transferência, confirmação e liberação do pagamento.

## 4.2 Teste Baseado em Caso de Uso

Técnica principal aplicada: geração de casos de teste a partir da especificação do UC05.

Fontes utilizadas:

- Fluxo principal (12 passos)
- Fluxos alternativos A1 e A2
- Pré-condições e pós-condições
- Situações de timeout (CT06 e CT08)

## 4.3 Teste de Integração

Valida a comunicação com o gateway de pagamento e entre os módulos internos:

- Compra
- Pagamento
- Anúncio
- Transferência
- Confirmação

## 4.4 Teste de Validação de Requisitos

Confirma aderência direta à matriz de requisitos funcionais (RF17–RF28) e não funcionais relevantes (RNF01, RNF02, RNF05, RNF07, RNF08, RNF10, RNF11, RNF12, RNF13, RNF21, RNF22).

---

# 5. Especificação dos Casos de Teste

---

# CT01 — Compra realizada com sucesso (Fluxo Principal)

| Campo | Descrição |
|---|---|
| **ID** | CT01 |
| **Objetivo** | Validar a execução completa e bem-sucedida do processo de compra de ingresso |
| **Tipo** | Funcional |
| **Prioridade** | Alta |
| **Pré-condição** | Comprador autenticado e validado; anúncio ativo e disponível; gateway operacional |
| **Entrada** | Dados válidos de pagamento |
| **Fluxo testado** | Fluxo principal — passos 1 a 12 |
| **RF** | RF17, RF18, RF19, RF20, RF21, RF24 |
| **RNF** | RNF01, RNF02, RNF05, RNF07, RNF11, RNF13 |

## Passos

| Nº | Passo |
|---|---|
| 1 | Comprador acessa e seleciona anúncio disponível |
| 2 | Sistema verifica disponibilidade e bloqueia ingresso |
| 3 | Sistema exibe tela de pagamento |
| 4 | Comprador informa dados válidos |
| 5 | Sistema envia dados ao gateway |
| 6 | Gateway aprova transação |
| 7 | Sistema retém valor (escrow) |
| 8 | Sistema notifica vendedor |
| 9 | Vendedor transfere ingresso |
| 10 | Comprador confirma recebimento |
| 11 | Sistema libera pagamento |
| 12 | Sistema registra transação como “Concluída” |

## Resultado Esperado

- Pagamento aprovado e retido
- Comprovante gerado
- Vendedor notificado
- Ingresso transferido
- Pagamento liberado ao vendedor
- Transação concluída
- Log de auditoria gerado

---

# CT02 — Tentativa de compra com ingresso indisponível

| Campo | Descrição |
|---|---|
| **ID** | CT02 |
| **Objetivo** | Validar bloqueio de compra para ingresso indisponível |
| **Tipo** | Funcional |
| **Prioridade** | Alta |

## Resultado Esperado

- Compra bloqueada
- Mensagem “Ingresso indisponível”
- Nenhuma transação registrada

---

# CT03 — Pagamento rejeitado pelo gateway (A2)

| Campo | Descrição |
|---|---|
| **ID** | CT03 |
| **Objetivo** | Validar rejeição do pagamento pelo gateway |
| **Tipo** | Funcional |
| **Prioridade** | Alta |

## Resultado Esperado

- Compra cancelada
- Ingresso liberado novamente
- Nenhum valor retido em escrow
- Mensagem de erro exibida

---

# CT04 — Dados de pagamento inválidos (A1)

| Campo | Descrição |
|---|---|
| **ID** | CT04 |
| **Objetivo** | Validar campos inválidos sem acionar gateway |
| **Tipo** | Validação |
| **Prioridade** | Média |

## Resultado Esperado

- Campos inválidos identificados
- Gateway não acionado
- Ingresso continua bloqueado
- Usuário pode corrigir dados

---

# CT05 — Confirmação de recebimento pelo comprador

| Campo | Descrição |
|---|---|
| **ID** | CT05 |
| **Objetivo** | Validar liberação do pagamento após confirmação |
| **Tipo** | Funcional |
| **Prioridade** | Alta |

## Resultado Esperado

- Pagamento liberado
- Transação concluída
- Usuários notificados
- Avaliação habilitada

---

# CT06 — Cancelamento por expiração do prazo de transferência

| Campo | Descrição |
|---|---|
| **ID** | CT06 |
| **Objetivo** | Validar cancelamento automático por timeout |
| **Tipo** | Integração / Exceção |
| **Prioridade** | Alta |

## Resultado Esperado

- Transação cancelada
- Reembolso iniciado
- Ingresso liberado novamente
- Cancelamento registrado

---

# CT07 — Registro e auditoria da transação

| Campo | Descrição |
|---|---|
| **ID** | CT07 |
| **Objetivo** | Garantir persistência e auditoria dos dados |
| **Tipo** | Banco de Dados / Auditoria |
| **Prioridade** | Média |

## Resultado Esperado

- Dados completos registrados
- Status “Concluída”
- Log auditável disponível

---

# CT08 — Confirmação automática por timeout do comprador

| Campo | Descrição |
|---|---|
| **ID** | CT08 |
| **Objetivo** | Validar confirmação automática após timeout |
| **Tipo** | Funcional / Exceção |
| **Prioridade** | Média |

## Resultado Esperado

- Confirmação automática executada
- Pagamento liberado
- Transação concluída
- Evento registrado em auditoria

---

# 6. Matriz de Rastreabilidade

| CT | Requisitos Funcionais | Requisitos Não Funcionais |
|---|---|---|
| CT01 | RF17, RF18, RF19, RF20, RF21, RF24 | RNF01, RNF02, RNF05, RNF07, RNF11, RNF13 |
| CT02 | RF17 | RNF05, RNF10, RNF11 |
| CT03 | RF18, RF19 | RNF02, RNF05, RNF07, RNF10, RNF11 |
| CT04 | RF18, RF19 | RNF05, RNF08, RNF10 |
| CT05 | RF24, RF25 | RNF05, RNF11, RNF13 |
| CT06 | RF26, RF27, RF28 | RNF11, RNF12, RNF13 |
| CT07 | RF22 | RNF11, RNF21, RNF22 |
| CT08 | RF24, RF25 | RNF11, RNF13, RNF21 |

---

# 7. Critérios de Entrada e Saída

## 7.1 Critérios de Entrada

- Ambiente de teste configurado
- Banco de dados ativo
- Gateway disponível
- Usuários de teste cadastrados
- Anúncios ativos cadastrados

## 7.2 Critérios de Saída

- 100% dos testes executados
- Casos prioritários aprovados
- Evidências documentadas
- Defeitos críticos corrigidos
- Relatório final emitido

## 7.3 Critérios de Aceitação

- Fluxo principal executado com sucesso
- Fluxos A1 e A2 tratados corretamente
- Timeouts funcionando automaticamente
- Dados auditáveis corretamente
- Regras de escrow respeitadas
- Nenhuma falha bloqueante aberta