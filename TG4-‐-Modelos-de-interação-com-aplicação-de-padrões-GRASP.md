# Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema.
# Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos.
![image](https://github.com/user-attachments/assets/00c78c97-7d75-48e1-ac5e-a9293dd1b738)

# Descreva como os padrões foram aplicados e o motivo de sua utilização.
## Explicação do Diagrama e Aplicação dos Padrões GRASP

O diagrama de sequência representa o caso de uso **"Realizar Pedido"**, detalhando a interação entre o usuário e os componentes do sistema durante o processo de compra. O fluxo inicia quando o usuário seleciona um produto na interface do sistema (**View**), que então encaminha essa ação ao **Controlador**, responsável por orquestrar a lógica do processo.

O controlador consulta a disponibilidade do produto, adiciona o item ao carrinho, e em seguida solicita a criação do pedido. Após isso, aciona o sistema de pagamento para processar a transação. Uma vez confirmada a operação, o **status e o recibo** são retornados à interface, que por sua vez exibe a confirmação ao usuário.

---

## Aplicação dos Padrões GRASP

### Creator (Criador)

- **Aplicação:** O **Pedido** é criado pelo **Carrinho**.
- **Justificativa:** O Carrinho contém as informações necessárias (itens selecionados) para instanciar um Pedido. Esse padrão define que um objeto deve criar outro quando ele possui os dados necessários para isso.

---

### Controller (Controlador)

- **Aplicação:** A responsabilidade de coordenar o caso de uso está com o **Controlador**.
- **Justificativa:** O controlador centraliza as requisições da interface e distribui as responsabilidades aos objetos adequados, promovendo **baixo acoplamento** com a interface e evitando lógica de negócio em camadas impróprias.

---

### Information Expert (Especialista em Informação)

- **Aplicação:**
  - O **Carrinho** valida os itens, pois detém os dados dos produtos adicionados.
  - O **Produto** verifica a disponibilidade, pois possui essa informação.
- **Justificativa:** A responsabilidade é atribuída aos objetos que possuem o conhecimento necessário para executar a tarefa, aumentando a **coesão** e a **clareza**.

---

### Low Coupling (Baixo Acoplamento)

- **Aplicação:** Os objetos interagem apenas com os elementos que lhes são diretamente relevantes.
- **Justificativa:** O controlador não acessa diretamente o sistema de estoque ou pagamento, delegando essas tarefas aos objetos responsáveis. Isso reduz dependências e facilita a manutenção.

---

### High Cohesion (Alta Coesão)

- **Aplicação:** Cada objeto realiza apenas tarefas relacionadas ao seu papel:
  - **Carrinho** gerencia os itens.
  - **Produto** verifica o estoque.
  - **Pedido** consolida os dados do pedido.
- **Justificativa:** Cada classe mantém um foco claro, o que melhora a organização e facilita a evolução do sistema.

---

### Polymorphism (Polimorfismo)

- **Aplicação:** Pode ser utilizado no módulo de **Pagamento**, caso existam múltiplos métodos (ex: cartão, boleto, PIX).
- **Justificativa:** O comportamento de pagamento pode ser delegado dinamicamente à implementação adequada, permitindo **flexibilidade** e **extensibilidade**.

---

### Protected Variations (Variações Protegidas)

- **Aplicação:** A **interface** e o **controlador** isolam o núcleo do sistema de mudanças em serviços externos (estoque, pagamento).
- **Justificativa:** Isso protege o sistema contra alterações em APIs externas, permitindo que as variações sejam encapsuladas por pontos bem definidos de interação.
