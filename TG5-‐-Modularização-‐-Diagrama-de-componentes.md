# Uso do diagrama de componentes para representar módulos/componentes do sistema.
![image](https://github.com/user-attachments/assets/bf4d28e4-2412-4f91-b8c9-66f995f7d6cc)

---
# Elabore uma visão de alto nível do sistema do projeto, utilizando o diagrama de componentes. Descreva o motivo de um componente estar conectado a outro.
Interface do Usuário -> Carrinho de Compras: O usuário interage diretamente com o carrinho para adicionar, remover e revisar itens antes de finalizar a compra. O carrinho reflete as escolhas do usuário.

Carrinho de Compras -> Sistema de Pagamento: Após a finalização do pedido no carrinho, os dados de pagamento são enviados ao sistema de pagamento para processamento da transação.

Interface do Usuário -> Sistema de Pagamento: A interface exibe ao usuário o status do pagamento, permitindo que ele forneça dados financeiros e receba a confirmação.

Sistema de Pagamento -> Relatórios e Análise: O sistema de pagamento envia dados financeiros (como valores de transações e status) para análises e geração de relatórios administrativos.

Serviço de Notificações -> Carrinho de Compras: O serviço de notificações informa ao usuário mudanças no status do carrinho, como itens prestes a sair do estoque ou promoções relacionadas.

Serviço de Notificações -> Sistema de Pagamento: Após o pagamento ser concluído, o serviço de notificações comunica o status ao usuário, como confirmações de pagamento ou falhas na transação.

Serviço de Notificações -> Relatórios e Análise: O serviço de notificações contribui com dados sobre engajamento e eficiência das notificações, utilizados para análises administrativas.

Sistema de Recomendação -> Catálogo de Produtos: O sistema de recomendação utiliza os dados do catálogo para sugerir produtos relevantes ao usuário, com base no histórico de navegação e compras.

Catálogo de Produtos -> Controle de Estoque: O catálogo de produtos é sincronizado com o controle de estoque para refletir a disponibilidade em tempo real.

Controle de Estoque -> Relatórios e Análise: O controle de estoque fornece dados essenciais para relatórios, como tendências de produtos e níveis de reposição.

Administração -> Relatórios e Análise: A administração consulta os relatórios para tomada de decisões estratégicas, como campanhas e políticas de estoque.

Administração -> Gestão de Usuários: A administração gerencia permissões, perfis e informações de usuários para garantir o funcionamento do sistema.

Interface do Usuário -> Sistema de Recomendação: A interface exibe ao usuário recomendações personalizadas, que são geradas pelo sistema de recomendação.

Gestão de Usuários -> Interface do Usuário: A gestão de usuários valida credenciais e personaliza a experiência do usuário na interface.