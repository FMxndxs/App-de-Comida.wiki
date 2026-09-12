

**Projeto:** Serviço de Assinatura de Marmitas – Plataforma Minha Refeição
**Equipe:**

* Felipe Mendes Campos - RA 10740655
* Eric Kanomata Schutz Cabrera - RA 10736688
* Pedro Henrique Sanchez de Souza - RA 10737795

---

## 1. Identificação e Dicionário de Classes (Passos 2 a 5)

Para identificar os candidatos a classes, os substantivos da descrição do cenário do problema foram grifados e listados. Em seguida, a lista foi analisada para eliminar termos redundantes, similares ou não relevantes (como atores externos e construções de implementação). O resultado formou o seguinte dicionário de classes:

* **Assinante:** Representa o cliente que interage com o sistema para contratar refeições.
* **Endereco:** Localidade física informada para a entrega.
* **PlanoAssinatura:** O pacote comercial disponível, contendo limites e regras de entrega.
* **Assinatura:** O contrato em vigência estabelecido entre o assinante e a plataforma.
* **Pedido:** O agrupamento de itens selecionados para a entrega do ciclo atual.
* **ItemPedido (Classe Associativa):** Classe intermediária criada para gerenciar a relação de quantidade entre um pedido e os itens do cardápio.
* **Refeicao (Superclasse):** Abstração geral dos pratos disponíveis no cardápio.
* **PratoPrincipal (Subclasse):** Refeição principal que respeita preferências alimentares.
* **Acompanhamento (Subclasse):** Guarnição complementar.
* **Sobremesa (Subclasse):** Item doce do cardápio.


* **Pagamento:** A transação financeira necessária para ativar a assinatura.
* **CartaoCredito:** Os dados do método de pagamento fornecidos pelo usuário.

---

## 2. Identificação de Atributos (Passo 7)

Para cada classe, foram identificadas as propriedades relevantes que descrevem e qualificam a entidade no contexto do cenário:

* **Assinante:** `celular`, `preferenciaAlimentar`.
* **Endereco:** `cep`, `rua`, `numero`, `complemento`.
* **PlanoAssinatura:** `nome`, `quantidadeRefeicoes`, `periodicidade`, `valor`.
* **Assinatura:** `protocolo`, `status`.
* **Pedido:** `valorTotal`, `status`.
* **ItemPedido:** `quantidade`.
* **Refeicao:** `nome`, `descricao`.
* **Pagamento:** `data`, `valor`, `status`.
* **CartaoCredito:** `numero`, `titular`, `validade`, `cvv`.

---

## 3. Detalhamento das Associações e Semântica (Passos 6, 8 e 9)

As relações entre as classes no mundo real foram nomeadas com verbos. A quantidade de ocorrências em ambas as extremidades das associações foi analisada para definir as multiplicidades. Por fim, as regras da semântica foram aplicadas para identificar composições e agregações:

* **Assinante e Endereco / CartaoCredito (Composição):** O assinante é o proprietário existencial desses dados.
* *Sentido:* Assinante *cadastra/possui* Endereco / CartaoCredito.
* *Multiplicidade:* 1 Assinante para 1..* Endereços e Cartões.


* **Assinante e Assinatura (Associação Simples):**
* *Sentido:* Assinante *realiza* Assinatura.
* *Multiplicidade:* 1 Assinante para 0..* Assinaturas.


* **Assinatura e PlanoAssinatura (Associação Simples):**
* *Sentido:* Assinatura é *baseada em* PlanoAssinatura.
* *Multiplicidade:* 0..* Assinaturas para 1 PlanoAssinatura.


* **Assinatura e Pedido / Pagamento (Composição):** A assinatura gerencia o ciclo de vida do pedido e do seu respectivo pagamento.
* *Sentido:* Assinatura *contém* Pedido e *gera* Pagamento.
* *Multiplicidade:* 1 Assinatura para 1 Pedido; 1 Assinatura para 1..* Pagamentos.


* **Pedido, ItemPedido e Refeicao (Agregação):** O pedido agrega as refeições do cardápio por meio de uma classe associativa para gerenciar as quantidades. O cardápio existe independentemente do pedido.
* *Sentido:* Pedido é *composto por* ItemPedido, que é *referente a* Refeicao.
* *Multiplicidade:* 1 Pedido para 1..* ItensPedido; 0..* ItensPedido para 1 Refeicao.



---

## 4. Diagrama de Classes UML Refinado (Passo 10)

```mermaid
classDiagram
  class Assinante {
    +String celular
    +String preferenciaAlimentar
  }
  class Endereco {
    +String cep
    +String rua
    +String numero
    +String complemento
  }
  class PlanoAssinatura {
    +String nome
    +int quantidadeRefeicoes
    +String periodicidade
    +float valor
  }
  class Assinatura {
    +String protocolo
    +String status
  }
  class Pedido {
    +float valorTotal
    +String status
  }
  class ItemPedido {
    +int quantidade
  }
  class Refeicao {
    +String nome
    +String descricao
  }
  class PratoPrincipal { }
  class Acompanhamento { }
  class Sobremesa { }
  
  class Pagamento {
    +Date data
    +float valor
    +String status
  }
  class CartaoCredito {
    +String numero
    +String titular
    +String validade
    +String cvv
  }

  %% Relacionamentos UML e Multiplicidades
  Assinante "1" *-- "1..*" Endereco : cadastra >
  Assinante "1" *-- "1..*" CartaoCredito : possui >
  Assinante "1" -- "0..*" Assinatura : realiza >
  
  Assinatura "0..*" -- "1" PlanoAssinatura : baseada em >
  Assinatura "1" *-- "1" Pedido : contem >
  Assinatura "1" *-- "1..*" Pagamento : gera >
  
  Pagamento "0..*" -- "1" CartaoCredito : processado por >
  
  Pedido "1" *-- "1..*" ItemPedido : composto por >
  ItemPedido "0..*" o-- "1" Refeicao : referente a >
  
  %% Herança
  Refeicao <|-- PratoPrincipal
  Refeicao <|-- Acompanhamento
  Refeicao <|-- Sobremesa

```