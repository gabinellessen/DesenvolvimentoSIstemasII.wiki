# **Modelo de Domínio:**
![image](https://github.com/user-attachments/assets/e477871f-ca6b-4439-b78c-ae04589cea42)

**1. Definição das Entidades e Atributos**
**Base para Definição:** As entidades principais (Fabricante, Produto, Pagamento, Pedido, Item de Pedido, Avaliação e Cliente) foram identificadas com base nos requisitos do sistema e nos casos de uso.

**Casos de Uso:** Por exemplo, o caso de uso "Realizar Pedido" ajudou a definir as entidades Pedido, Item de Pedido e Produto, enquanto o caso de uso "Avaliar Pedido" contribuiu para a criação da entidade Avaliação.

**Atributos:** Os atributos de cada entidade foram definidos com base nas informações necessárias para suportar os casos de uso. Por exemplo:

**Produto:** Atributos como nome, preco, descrição e estoque foram incluídos para suportar funcionalidades como consulta de produtos e gestão de estoque.

**Cliente:** Atributos como nome, cpf, endereco e telefone foram definidos para permitir a identificação e contato do cliente.

**2. Definição dos Relacionamentos**
**Padrões de Análise:** Foram utilizados padrões de análise como Associações, Agregações e Multiplicidades para definir como as entidades se relacionam.

Exemplo: O relacionamento entre Cliente e Pedido foi modelado como uma associação de "um para muitos" (1..*), indicando que um cliente pode fazer vários pedidos, mas cada pedido pertence a um único cliente.

O relacionamento entre Produto e Item de Pedido foi modelado como uma agregação, onde um produto pode estar em vários itens de pedido, mas cada item de pedido contém apenas um produto.

**Modificações Realizadas:**

A associação entre Pagamento e Pedido foi ajustada de "Realiza" para "Gera", refletindo melhor a lógica de negócio, onde um pagamento é gerado a partir de um pedido.

A associação entre Avaliação e Pedido foi corrigida para indicar que uma avaliação está associada a um único pedido, e não a vários.

**3. Influência dos Casos de Uso**
**Casos de Uso como Base:**

O caso de uso "Realizar Pagamento" influenciou a criação da entidade Pagamento e seu relacionamento com Pedido.

O caso de uso "Avaliar Pedido" ajudou a definir a entidade Avaliação e seu relacionamento com Pedido e Cliente.

O caso de uso "Consultar Produtos" contribuiu para a definição dos atributos da entidade Produto.

**Fluxos Alternativos:** Casos de uso como "Cancelar Pedido" ou "Devolver Produto" não foram detalhados no diagrama, mas poderiam ser incluídos em uma versão futura com novas entidades ou relacionamentos.

**4. Uso de Padrões de Modelagem**
**Padrão de Agregação:** Foi utilizado para representar a relação entre Pedido e Item de Pedido, onde um pedido é composto por vários itens, mas cada item pertence a um único pedido.

**Padrão de Associação:** Foi aplicado para relacionar Cliente e Pedido, Produto e Item de Pedido, e Avaliação e Pedido.

**Padrão de Generalização/Especialização: **Não foi necessário neste modelo, mas poderia ser aplicado se houvesse, por exemplo, diferentes tipos de clientes (pessoa física e jurídica).

**5. Validação e Refinamento**
**Validação com Stakeholders: ** O diagrama foi validado com base nos requisitos do negócio e nos casos de uso, garantindo que todas as entidades e relacionamentos atendam às necessidades do sistema.

**Refinamento:** Durante a validação, foram identificadas e corrigidas inconsistências, como a associação inadequada entre Pagamento e Pedido e a multiplicidade incorreta entre Avaliação e Pedido.

**6. Resultado Final**
O diagrama resultante reflete claramente as entidades e relacionamentos necessários para suportar os casos de uso do sistema.

As modificações realizadas melhoraram a clareza e a precisão do modelo, garantindo que ele esteja alinhado com as regras de negócio.
Modelagem de dominio realizada com base nos exemplos dados em sala e com base no caso de uso do projeto

# **Prototipação:**
1. **Prototipação das Telas e Navegabilidade:** Considerando as interações que os usuários terão com o sistema proposto, desenvolva a prototipação das telas, focando na usabilidade e na experiência do usuário.

2. **Criação de Wireframes (Baixa Fidelidade):** Elabore wireframes de baixa fidelidade para representar a estrutura básica e o layout das telas, priorizando a clareza e a organização das informações.

3. **Utilização do Figma:** Realize essa atividade utilizando a ferramenta Figma, aproveitando seus recursos para criar protótipos interativos e colaborativos.

4. **Documentação na Wiki do Projeto:** Na Wiki do projeto, inclua imagens das telas prototipadas e descreva os principais elementos de cada uma, explicando seus objetivos e funcionalidades. Adicionalmente, compartilhe o link interativo do protótipo para facilitar a visualização e o teste por parte da equipe.

![image](https://github.com/user-attachments/assets/8beb8f42-3149-4750-82b0-3a4fba1396b5)
