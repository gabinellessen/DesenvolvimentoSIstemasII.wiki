# **Cenário de Negócio**  

O sistema proposto trata-se de um **e-commerce especializado na venda de semijoias**, oferecendo uma plataforma acessível tanto para fabricantes quanto para consumidores que buscam acessórios sofisticados e de alta qualidade.  

Atualmente, há **poucas opções de sites dedicados exclusivamente à venda de semijoias**, e muitos fabricantes possuem **pouco conhecimento técnico** para criar e gerenciar lojas virtuais. Como resultado, a maioria das vendas ainda ocorre em lojas físicas ou por meio de redes sociais, **limitando o alcance e o crescimento das marcas**.  

A solução apresentada é um **site de vendas completo e intuitivo**, que fornecerá **todas as ferramentas necessárias para a compra e venda de semijoias**, incluindo um sistema de pedidos, pagamentos, avaliações e acompanhamento de entregas.  

---

## **Público-alvo**  

### **Clientes finais:**  
- Mulheres e homens que buscam acessórios de qualidade, sofisticados e acessíveis.  

### **Fabricantes e revendedores:**  
- Pequenos e médios produtores de semijoias que desejam expandir suas vendas para o ambiente digital.  

---

## **Critérios de Qualidade**  

- **Facilidade na realização de pedidos:** Processo intuitivo e rápido para selecionar produtos, pagar e acompanhar a entrega.  
- **Interface amigável e intuitiva:** Design simples e elegante, favorecendo a experiência do usuário.  
- **Suporte eficiente para compradores e vendedores:** Canal de atendimento para dúvidas, devoluções e problemas com pedidos.  

---

# **Modelo de Caso de Uso**  

## **1. Atores:**  

- **Cliente:** Usuário que acessa o site para visualizar produtos, realizar compras, acompanhar pedidos e interagir com o sistema (avaliações, devoluções, cancelamentos).  
- **Sistema de Pagamento:** Plataforma externa responsável por validar e processar transações financeiras.  
- **Transportadora:** Empresa responsável pela entrega dos pedidos.  

---

# **2. Casos de Uso**  

## **2.1 Realizar Pedido**  

### **Fluxo principal:**  

1. O cliente acessa o site e seleciona as semijoias desejadas (brincos, colares, pulseiras, anéis, etc.).  
2. O sistema calcula o total do pedido, incluindo valores de produtos e frete.  
3. O cliente informa os dados de pagamento e endereço de entrega.  
4. O sistema valida os dados junto ao **Sistema de Pagamento**.  
5. Se aprovado, o sistema registra o pedido, atualiza o estoque e gera um número de rastreio.  
6. O cliente recebe um recibo digital e um código de rastreio para acompanhamento.  

### **Fluxos de exceção:**  

- **Falha no pagamento:** Se a transação não for aprovada, o sistema exibe uma mensagem de erro e solicita uma nova tentativa.  
- **Estoque indisponível:** Se um produto estiver fora de estoque no momento da compra, o sistema alerta o cliente e sugere produtos similares.  

---

## **2.2 Acompanhar Pedido**  

1. O cliente acessa sua conta e insere o código de rastreio do pedido.  
2. O sistema recupera as informações e exibe o status da entrega (em processamento, enviado, em transporte, entregue).  

### **Fluxos de exceção:**  

- **Código de rastreio inválido:** O sistema exibe uma mensagem de erro e permite nova tentativa.  
- **Pedido extraviado:** O sistema aciona automaticamente o suporte para investigação.  

---

## **2.3 Cancelar Pedido**  

1. O cliente acessa sua conta e seleciona o pedido que deseja cancelar.  
2. O sistema verifica se o pedido ainda pode ser cancelado (antes do envio).  
3. O cliente escolhe o motivo do cancelamento e o método de reembolso.  
4. O sistema confirma o cancelamento, gera o reembolso e atualiza o estoque.  

### **Fluxos de exceção:**  

- **Pedido já enviado:** O sistema alerta que o cancelamento não é possível e orienta sobre devolução.  
- **Problema no reembolso:** O cliente recebe uma notificação para contatar o suporte.  

---

## **2.4 Avaliar Pedido**  

1. O cliente acessa sua conta, visualiza seus pedidos concluídos e seleciona o que deseja avaliar.  
2. O cliente avalia os produtos individualmente e pode adicionar comentários sobre qualidade, durabilidade e acabamento.  
3. O sistema atualiza a reputação dos produtos e exibe as avaliações na loja.  

### **Fluxos de exceção:**  

- **Pedido ainda não entregue:** O sistema bloqueia a avaliação e exibe uma mensagem informando que só é possível avaliar pedidos concluídos.  

---

## **2.5 Devolver Pedido**  

1. O cliente acessa sua conta, seleciona o pedido e escolhe o item a devolver.  
2. O sistema apresenta um questionário de justificativa e opções de devolução (troca ou reembolso).  
3. O cliente escolhe a forma de devolução e confirma a solicitação.  
4. O sistema gera uma etiqueta de devolução e orienta sobre o envio.  
5. Após a chegada do produto ao fabricante, o sistema processa o reembolso ou a troca.  

### **Fluxos de exceção:**  

- **Prazo de devolução expirado:** O sistema alerta o cliente e impede a solicitação.  
- **Produto danificado na devolução:** O suporte avalia o caso antes de processar o reembolso.  

---

# **3. Casos de Uso Modificados: "Produto" e "Pedidos"**  

## **3.1 Produto**  

1. O fabricante cadastra uma nova semijoia na plataforma, informando nome, descrição, fotos, preço, material (banho de ouro, prata, ródio), tamanhos e cores disponíveis.  
2. O sistema valida as informações e disponibiliza o produto para venda.  
3. O estoque é atualizado conforme os pedidos são realizados.  
4. Os clientes podem visualizar os produtos, adicionar ao carrinho e consultar avaliações de outros usuários.  

### **Fluxos de exceção:**  

- **Erro no cadastro:** Se houver informações faltando, o sistema exibe mensagens para correção.  
- **Produto esgotado:** O sistema alerta os clientes e oculta a opção de compra.  

---

## **3.2 Pedidos**  

1. O sistema gerencia o status dos pedidos (pendente, aprovado, em preparação, enviado, entregue, cancelado, devolvido).  
2. O cliente pode visualizar o histórico de compras, acompanhar pedidos e solicitar cancelamentos ou devoluções.  
3. O fabricante pode gerenciar os pedidos recebidos, atualizando o status e preparando a embalagem para envio.  
4. O sistema notifica a transportadora assim que o pedido estiver pronto para envio.  

### **Fluxos de exceção:**  

- **Erro na atualização do status:** Se um pedido não for atualizado corretamente, um alerta é enviado ao suporte.  
- **Pedido não entregue dentro do prazo:** O sistema notifica o suporte e permite abertura de reclamação.  

---

## **Especificação de Caso de Uso:**  
[TG1-Especificacao.de.caso.de.uso.xlsx](https://github.com/user-attachments/files/18951235/TG1-Especificacao.de.caso.de.uso.xlsx)

---
# **Diagrama de Caso de Uso:**
![image](https://github.com/user-attachments/assets/6515297e-ee94-4c60-b4a2-b10c6e26cb43)



