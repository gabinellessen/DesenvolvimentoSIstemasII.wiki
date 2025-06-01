## Diagrama de pacotes para representar a arquitetura do sistema do projeto:
![image](https://github.com/user-attachments/assets/3a96c178-848d-453e-bc14-39e21aa9419f)

## **Fluxo entre Camadas Arquiteturais**

1. **Camada de Apresentação → Camada de Negócio**  
A camada de apresentação atua como interface com o usuário, capturando suas interações e transmitindo as requisições para a camada de negócio, onde toda a lógica principal é executada.

2. **Camada de Negócio → Camada de Persistência**  
Para realizar suas operações, a camada de negócio acessa dados persistentes através desta camada, que centraliza todas as operações de armazenamento e recuperação de informações.

3. **Camada de Negócio → Camada de Serviços Externos**  
A lógica de negócio se integra com sistemas externos especializados para funcionalidades complementares como verificação de estoque, processamento financeiro e logística de entregas.

4. **Camada de Serviços Externos (Estoque, Pagamento, Entrega)**  
Cada serviço externo opera de forma independente, oferecendo funcionalidades específicas:
   - Controle e consulta de estoque
   - Processamento de transações financeiras
   - Gestão do fluxo de entregas

5. **Camada de Persistência (BDPedidos, BDProdutos, BDUsuarios)**  
Organiza os dados por domínios específicos, garantindo:
   - Armazenamento estruturado de informações
   - Recuperação eficiente de dados
   - Segregação lógica por contextos (pedidos, produtos, usuários)

Esta estrutura garante a separação de responsabilidades, permitindo que cada componente se especialize em sua função específica enquanto mantém interfaces claras entre as camadas.