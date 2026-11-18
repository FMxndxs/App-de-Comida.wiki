**Projeto:** Serviço de Assinatura de Marmitas – Plataforma Minha Refeição  
**Ator Principal:** Assinante  
**Ator Secundário:** Operadora de Cartão de Crédito  
**Equipe:**

* Felipe Mendes Campos - RA 10740655
* Eric Kanomata Schutz Cabrera - RA 10736688
* Pedro Henrique Sanchez de Souza - RA 10737795

## 1. Sequência de Navegação do Fluxo Principal (Caminho Feliz)

Abaixo está o mapeamento passo a passo do fluxo principal ("Assinar Plano de Refeições"), detalhando a transição entre as interfaces do sistema para atingir o objetivo do caso de uso.

* **[Tela 1] Autenticação:** Recebimento de celular → Envio e validação de código SMS.
* **[Tela 2] Planos:** Exibição (Refeições/Periodicidade/Valor) → Seleção de plano.
* **[Tela 3] Perfil Alimentar:** Solicitação de preferências (Tradicional, Vegetariana, Sem Lactose) → Armazenamento da seleção.
* **[Tela 4] Pratos Principais:** Apresentação do cardápio filtrado → Adição ao pedido considerando o limite do plano.
* **[Tela 5] Acompanhamentos:** Apresentação de guarnições → Adição ao pedido.
* **[Tela 6] Sobremesas:** Apresentação de doces → Adição ao pedido.
* **[Tela 7] Carrinho:** Exibição da composição completa do pedido → Confirmação dos itens.
* **[Tela 8] Endereço:** Solicitação de dados de entrega → Validação e armazenamento.
* **[Tela 9] Pagamento:** Alteração de status (Aguardando Pagamento) → Inserção de dados do cartão → Solicitação de autorização à Operadora.
* **[Tela 10] Sucesso:** Alteração de status (Ativa/Aprovado) → Geração de protocolo → Exibição do resumo final da assinatura.

## 2. Vídeo Explicativo e Distribuição de Responsabilidades

**Acesse o vídeo da apresentação aqui:** [https://youtu.be/7n4ZuzuZN7s](https://youtu.be/7n4ZuzuZN7s)

No vídeo acima, a equipe demonstra o protótipo em funcionamento. Para garantir a clareza da arquitetura e das regras de negócio do cenário, a apresentação foi dividida técnica e sequencialmente entre os 3 componentes do grupo:

| Responsável | Escopo da Apresentação no Vídeo | Telas Abordadas |
|---|---|---|
| **Felipe Mendes Campos** (RA 10740655) | **Abertura e Onboarding:** Apresenta o objetivo do caso de uso, explica a validação de identidade via SMS, os critérios do plano de assinatura e o armazenamento do perfil alimentar. | Telas 1, 2 e 3 |
| **Eric Kanomata Schutz Cabrera** (RA 10736688) | **Regras de Negócio do Cardápio:** Demonstra a montagem das refeições, a lógica de controle de limites (Pratos, Acompanhamentos e Sobremesas) e exibe o resumo completo no Carrinho. | Telas 4, 5, 6 e 7 |
| **Pedro Henrique Sanchez de Souza** (RA 10737795) | **Logística, Transação e Fechamento:** Demonstra o armazenamento do endereço, explica a integração com o Ator Secundário (Operadora de Cartão), a efetivação do pagamento e a geração do protocolo de sucesso. | Telas 8, 9 e 10 |