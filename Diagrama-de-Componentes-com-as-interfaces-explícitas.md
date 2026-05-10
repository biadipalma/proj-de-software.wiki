
<img width="952" height="548" alt="diagram da rossi 4 3" src="https://github.com/user-attachments/assets/4ffc8c32-5426-4bf7-9f42-54900da7a2ae" />

| **Componente** | **Interface Implementada** | **Descrição da Interface / Responsabilidade** | **Consumido por** |
|----------------|----------------------------|-----------------------------------------------|-------------------|
| **Portal Web / App Mobile** | `IClienteFrontend` | Interface de interação com o usuário final, permitindo cadastro, login, pesquisa de eventos, anúncios, compra, venda e acompanhamento de negociações. | Cliente |
| **Autenticação** | `IAutenticacao` | Gerencia login, logout, cadastro, validação de credenciais, recuperação de senha e controle de sessão. | Portal Web/App, Usuários |
| **Usuários** | `IUsuarios` | Gerencia dados de usuários, perfis (visitante, comprador, vendedor, mediador), permissões e histórico de uso. | Autenticação, Eventos, Compra e Venda |
| **Eventos** | `IEventos` | Disponibiliza consulta, cadastro, filtragem e gerenciamento de eventos por data, local, artista, categoria, preço e disponibilidade. | Portal Web/App, Compra e Venda |
| **Anúncios** | `IAnuncios` | Gerencia criação, edição, remoção e visualização de anúncios de ingressos ou serviços relacionados. | Portal Web/App, Compra e Venda |
| **Compra e Venda** | `ICompraVenda` | Coordena transações entre compradores e vendedores, valida disponibilidade, registra operações e integra pagamento. | Eventos, Anúncios, Pagamento |
| **Negociação** | `INegociacao` | Intermedia propostas, contrapropostas e comunicação entre comprador, vendedor e mediador. | Compra e Venda |
| **Pagamento** | `IPagamento` | Processa pagamentos, confirma transações, gera comprovantes e comunica o gateway externo. | Compra e Venda, Gateway de Pagamento |
| **Transferência** | `ITransferencia` | Gerencia transferência segura de ingressos ou titularidade após confirmação de pagamento. | Compra e Venda |
| **Suporte** | `ISuporte` | Disponibiliza atendimento, resolução de conflitos, denúncias e suporte operacional. | Cliente, Admin |
| **Avaliação** | `IAvaliacao` | Registra avaliações de usuários, reputação de vendedores/compradores e feedback pós-transação. | Compra e Venda |
| **Admin** | `IAdmin` | Gerencia controle administrativo, moderação de usuários, auditoria, relatórios e manutenção do sistema. | Banco de Dados, Suporte |
| **Gateway de Pagamento** | `IGatewayPagamento` | Interface externa para processamento financeiro, autenticação de transações e retorno de status. | Pagamento |
| **Banco de Dados** | `IDataRepository` | Persistência e recuperação de dados relacionados a usuários, eventos, anúncios, transações e avaliações. | Todos os componentes internos |
```
