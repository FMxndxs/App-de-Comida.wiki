# Documentação Completa do Projeto – Plataforma Minha Refeição

**Disciplina:** Projeto de Software – Bacharelado em Ciência da Computação (Universidade Presbiteriana Mackenzie)  
**Projeto:** Serviço de Assinatura de Marmitas – Plataforma Minha Refeição  
**Caso de Uso:** Assinar Plano de Refeições  
**Equipe:**
- Felipe Mendes Campos – RA 10740655
- Eric Kanomata Schutz Cabrera – RA 10736688
- Pedro Henrique Sanchez de Souza – RA 10737795

---

# Entrega 1: Especificação do Cenário do Projeto – StoryBoard (10% da Nota da N1)

**Ator Principal:** Assinante  
**Ator Secundário:** Operadora de Cartão de Crédito  

## 1.1. Sequência de Navegação do Fluxo Principal (Caminho Feliz)

Mapeamento passo a passo da transição entre as interfaces do protótipo para cumprir o objetivo do caso de uso:

- **[Tela 1] Autenticação:** Recebimento de celular $\rightarrow$ Envio e validação de código SMS.
- **[Tela 2] Planos:** Exibição (Refeições / Periodicidade / Valor) $\rightarrow$ Seleção de plano.
- **[Tela 3] Perfil Alimentar:** Solicitação de preferências (Tradicional, Vegetariana, Sem Lactose) $\rightarrow$ Armazenamento da seleção.
- **[Tela 4] Pratos Principais:** Apresentação do cardápio filtrado $\rightarrow$ Adição ao pedido considerando o limite do plano.
- **[Tela 5] Acompanhamentos:** Apresentação de guarnições $\rightarrow$ Adição ao pedido.
- **[Tela 6] Sobremesas:** Apresentação de doces $\rightarrow$ Adição ao pedido.
- **[Tela 7] Carrinho:** Exibição da composição completa do pedido $\rightarrow$ Confirmação dos itens.
- **[Tela 8] Endereço:** Solicitação de dados de entrega e cobrança $\rightarrow$ Validação e armazenamento.
- **[Tela 9] Pagamento:** Alteração de status (Aguardando Pagamento) $\rightarrow$ Inserção de dados do cartão $\rightarrow$ Solicitação de autorização à Operadora.
- **[Tela 10] Sucesso:** Alteração de status (Ativa / Aprovado) $\rightarrow$ Geração de protocolo e previsão de entrega $\rightarrow$ Exibição do resumo final da assinatura.

*https://www.figma.com/design/VBXcEKgMcJRXF1SvdQ1Ewm/Untitled?node-id=0-1&t=4HD6kXTujso7IdnT-1.*

<img width="445" height="627" alt="image" src="https://github.com/user-attachments/assets/5890b3b8-3dd3-4cd1-b46f-72a4e2eb36c1" />
<img width="445" height="627" alt="image" src="https://github.com/user-attachments/assets/d5757e40-2ebc-499e-afd0-98fade80aa7c" />
<img width="445" height="627" alt="image" src="https://github.com/user-attachments/assets/8eb1ae57-234e-4fa4-9c85-e7b87429dada" />
<img width="445" height="627" alt="image" src="https://github.com/user-attachments/assets/b45321dd-26cc-4553-9723-fae40bddbc97" />
<img width="445" height="627" alt="image" src="https://github.com/user-attachments/assets/4e6de07a-2c99-4692-aa27-0d1e1c8b41d" />
<img width="445" height="627" alt="image" src="https://github.com/user-attachments/assets/84dd00a6-1f86-4572-9a60-4e5ff08103fd" />
<img width="445" height="627" alt="image" src="https://github.com/user-attachments/assets/864a9c9b-52a6-4ffe-9d67-8e04ba8d9e4f" />
<img width="445" height="627" alt="image" src="https://github.com/user-attachments/assets/bb7c5d93-a048-4a4a-9f27-759cda2c027d" />



## 1.2. Vídeo Explicativo e Distribuição de Responsabilidades (StoryBoard)

**Acesse o vídeo da apresentação aqui:** `[INSERIR O LINK DO VÍDEO DO STORYBOARD AQUI]`

| Responsável | Escopo da Apresentação no Vídeo | Telas Abordadas |
| :--- | :--- | :--- |
| **Felipe Mendes Campos**<br>*(RA 10740655)* | **Abertura e Onboarding:** Apresentação do objetivo do caso de uso, validação de identidade do Ator Principal via SMS, critérios de seleção do plano e registro do perfil alimentar. | Telas 1, 2 e 3 |
| **Eric Kanomata Schutz Cabrera**<br>*(RA 10736688)* | **Regras de Negócio do Cardápio:** Demonstração da filtragem e montagem das refeições (Pratos Principais, Acompanhamentos e Sobremesas), controle de limites e revisão no Carrinho. | Telas 4, 5, 6 e 7 |
| **Pedro Henrique Sanchez de Souza**<br>*(RA 10737795)* | **Logística, Transação e Fechamento:** Demonstração do cadastro de endereço, integração com o Ator Secundário (Operadora de Cartão), efetivação do pagamento e geração do protocolo. | Telas 8, 9 e 10 |

---

# Entrega 2: Especificação do Modelo de Domínio (30% da Nota da N1)

## 2.1. Lista de Classes Candidatas (Extração e Filtragem de Substantivos)

A partir da análise textual do cenário do problema, foram extraídos os seguintes substantivos candidatos a classes:

- **Candidatos Mantidos (Conceitos de Domínio):** Assinante, Código de Confirmação, Plano de Assinatura, Cardápio, Refeição, Prato Principal, Acompanhamento, Sobremesa, Assinatura, Pedido, Item do Pedido, Endereço (Entrega e Cobrança), Pagamento, Cartão de Crédito, Operadora de Cartão de Crédito.
- **Candidatos Eliminados (Fora de escopo, redundantes ou termos de interface/implementação):** *Sistema, Plataforma, Tela, Carrinho (sinônimo de Pedido), SMS (meio de transporte do Código de Confirmação), Botão, Banco de Dados.*

## 2.2. Dicionário de Classes de Domínio

- **Assinante:** Cliente que interage com a plataforma para contratar e gerenciar seu plano de refeições.
- **CodigoConfirmacao:** Token numérico temporário gerado para autenticar o número de celular do assinante.
- **PlanoAssinatura:** Pacote comercial ofertado pela plataforma, definindo quantidade de refeições, periodicidade e valor.
- **Cardapio:** Catálogo periódico que disponibiliza as refeições ofertadas para montagem dos pedidos.
- **Refeicao (Superclasse):** Item alimentar genérico presente no cardápio.
  - **PratoPrincipal (Subclasse):** Especialização de refeição principal filtrada conforme a preferência alimentar.
  - **Acompanhamento (Subclasse):** Especialização de guarnição complementar.
  - **Sobremesa (Subclasse):** Especialização de item doce complementar.
- **Assinatura:** Vínculo contratual entre o assinante e um plano escolhido, controlando protocolo, status e previsão da primeira entrega.
- **Pedido:** Conjunto de refeições selecionadas pelo assinante para compor seu ciclo de entrega.
- **ItemPedido (Classe Associativa):** Registra a quantidade específica de cada refeição vinculada a um pedido.
- **Endereco:** Localidade física associada ao assinante, diferenciada entre endereço de entrega e endereço de cobrança.
- **Pagamento:** Registro financeiro vinculado à assinatura e submetido à autorização.
- **CartaoCredito:** Instrumento financeiro informado pelo assinante para quitação da assinatura.
- **OperadoraCartaoCredito:** Entidade responsável por processar e autorizar ou recusar a transação via cartão de crédito.

## 2.3. Identificação de Atributos

- **Assinante:** `celular`, `preferenciaAlimentar`
- **CodigoConfirmacao:** `codigo`, `dataExpiracao`, `validado`
- **PlanoAssinatura:** `nome`, `quantidadeRefeicoes`, `periodicidade`, `valor`
- **Cardapio:** `semanaValidade`
- **Refeicao:** `nome`, `descricao`, `categoriaAlimentar`
- **Assinatura:** `protocolo`, `status`, `previsaoPrimeiraEntrega`
- **Pedido:** `valorTotal`, `status`
- **ItemPedido:** `quantidade`
- **Endereco:** `tipoEndereco` *(Entrega ou Cobrança)*, `cep`, `rua`, `numero`, `complemento`
- **Pagamento:** `data`, `valor`, `status`
- **CartaoCredito:** `numero`, `titular`, `validade`, `cvv`
- **OperadoraCartaoCredito:** `nomeOperadora`

## 2.4. Diagrama de Classes de Domínio (UML)

```mermaid
classDiagram
    class Assinante {
        +String celular
        +String preferenciaAlimentar
    }
    class CodigoConfirmacao {
        +String codigo
        +DateTime dataExpiracao
        +boolean validado
    }
    class Endereco {
        +String tipoEndereco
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
    class Cardapio {
        +String semanaValidade
    }
    class Refeicao {
        +String nome
        +String descricao
        +String categoriaAlimentar
    }
    class PratoPrincipal { }
    class Acompanhamento { }
    class Sobremesa { }
    class Assinatura {
        +String protocolo
        +String status
        +DateTime previsaoPrimeiraEntrega
    }
    class Pedido {
        +float valorTotal
        +String status
    }
    class ItemPedido {
        +int quantidade
    }
    class Pagamento {
        +DateTime data
        +float valor
        +String status
    }
    class CartaoCredito {
        +String numero
        +String titular
        +String validade
        +String cvv
    }
    class OperadoraCartaoCredito {
        +String nomeOperadora
    }

    %% Associações Simples, Composições, Agregações e Multiplicidades
    Assinante "1" --> "1..*" CodigoConfirmacao : autentica-se com >
    Assinante "1" --> "1..*" Endereco : possui >
    Assinante "1" --> "1..*" CartaoCredito : titular de >
    Assinante "1" --> "0..*" Assinatura : contrata >

    Assinatura "0..*" --> "1" PlanoAssinatura : vinculada a >
    Assinatura "1" *-- "1" Pedido : contem >
    Assinatura "1" --> "1" Endereco : destino de entrega >
    Assinatura "1" --> "1..*" Pagamento : quitada por >

    Pagamento "0..*" --> "1" CartaoCredito : utiliza >
    Pagamento "0..*" --> "1" OperadoraCartaoCredito : autorizado por >
    CartaoCredito "0..*" --> "1" Endereco : endereco de cobranca >

    Pedido "1" *-- "1..*" ItemPedido : composto por >
    ItemPedido "0..*" --> "1" Refeicao : refere-se a >
    Cardapio "1" o-- "1..*" Refeicao : disponibiliza >

    %% Generalização / Especialização
    Refeicao <|-- PratoPrincipal
    Refeicao <|-- Acompanhamento
    Refeicao <|-- Sobremesa
```

---

# Entrega 3: Diagrama de Sequência e Classes de Projeto (20% da Nota da N2)

## 3.1. Diagrama de Sequência (Fluxo Principal e Fluxos Alternativos)

Este diagrama mapeia a interação temporal entre o Ator (`Assinante`), a Fronteira (`AppView`), o Controlador (`AssinaturaController`), as Coleções (`Assinantes`, `Planos`, `Cardapio`, `Assinaturas`), as Entidades de Domínio e as Interfaces Externas (`IServicoSMS` e `IOperadoraCartaoCredito`), respeitando o padrão *Creator* (o controlador delega a criação de instâncias para as coleções e entidades agregadoras).

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    participant UI as ":AppView"
    participant C as ":AssinaturaController"
    participant ColAss as ":Assinantes"
    participant Assin as ":Assinante"
    participant Cod as ":CodigoConfirmacao"
    participant SMS as ":IServicoSMS"
    participant ColPlan as ":Planos"
    participant Plan as ":PlanoAssinatura"
    participant Card as ":Cardapio"
    participant Ref as ":Refeicao"
    participant Ass as ":Assinatura"
    participant Ped as ":Pedido"
    participant Item as ":ItemPedido"
    participant Ender as ":Endereco"
    participant Ent as ":Entrega"
    participant Cart as ":CartaoCredito"
    participant Pag as ":Pagamento"
    participant Op as ":IOperadoraCartaoCredito"
    participant ColAssinaturas as ":Assinaturas"

    %% Etapa 1: Autenticação e Validação SMS
    rect rgb(240, 248, 255)
    A->>UI: solicitarAutenticacao(celular: String)
    UI->>C: iniciarAutenticacao(celular: String)
    C->>ColAss: buscarOuCriarAssinante(celular: String): Assinante
    ColAss-->>Assin: <<create>> Assinante(celular: String)
    ColAss-->>C: assinante
    C->>Assin: gerarCodigoConfirmacao(): String
    Assin-->>Cod: <<create>> CodigoConfirmacao()
    Assin-->>C: codigo
    C->>SMS: enviarSMS(celular: String, codigo: String): boolean
    SMS-->>C: true
    C-->>UI: exibirTelaValidacaoSMS()
    UI-->>A: solicitarCodigoSMS()
    A->>UI: confirmarCodigoSMS(codigo: String)
    UI->>C: validarCodigoSMS(codigo: String): boolean
    C->>Assin: validarCodigo(codigo: String): boolean
    Assin->>Cod: isValido(codigo: String): boolean

    alt Código SMS Válido (Fluxo Principal)
        Cod-->>Assin: true
        Assin-->>C: true
        C-->>UI: autenticacaoConfirmada()
        UI-->>A: exibirConfirmacaoAcesso()
    else Código SMS Inválido ou Expirado (Fluxo Alternativo 1)
        Cod-->>Assin: false
        Assin-->>C: false
        C-->>UI: exibirErroAutenticacao(msg: String)
        UI-->>A: solicitarNovoCodigo()
    end
    end

    %% Etapa 2: Seleção de Plano e Preferência Alimentar
    rect rgb(245, 245, 245)
    A->>UI: consultarPlanosDisponiveis()
    UI->>C: listarPlanos(): List[PlanoAssinatura]
    C->>ColPlan: getPlanosDisponiveis(): List[PlanoAssinatura]
    ColPlan->>Plan: getDadosPlano(): PlanoAssinatura
    Plan-->>ColPlan: dadosPlano
    ColPlan-->>C: listaPlanos
    C-->>UI: exibirPlanos(listaPlanos)
    UI-->>A: apresentarPlanos()
    A->>UI: selecionarPlano(idPlano: int)
    UI->>C: escolherPlano(idPlano: int)
    C->>ColPlan: buscarPlanoPorId(idPlano: int): PlanoAssinatura
    ColPlan-->>C: planoSelecionado
    C->>Assin: iniciarAssinatura(planoSelecionado: PlanoAssinatura): Assinatura
    Assin-->>Ass: <<create>> Assinatura(planoSelecionado)
    Ass-->>Ped: <<create>> Pedido()
    Assin-->>C: assinatura
    A->>UI: definirPreferenciaAlimentar(preferencia: String)
    UI->>C: registrarPreferenciaAlimentar(preferencia: String)
    C->>Assin: setPreferenciaAlimentar(preferencia: String)
    end

    %% Etapa 3: Cardápio e Montagem do Pedido
    rect rgb(240, 255, 240)
    A->>UI: consultarCardapioFiltrado()
    UI->>C: obterCardapio(preferencia: String): List[Refeicao]
    C->>Card: filtrarRefeicoes(preferencia: String): List[Refeicao]
    Card->>Ref: verificarCompatibilidade(preferencia: String): boolean
    Ref-->>Card: true
    Card-->>C: refeicoesDisponiveis
    C-->>UI: exibirCardapio(refeicoesDisponiveis)
    UI-->>A: apresentarCardapio()
    A->>UI: adicionarRefeicaoAoPedido(idRefeicao: int, quantidade: int)
    UI->>C: adicionarItemPedido(idRefeicao: int, quantidade: int)
    C->>Card: buscarRefeicaoPorId(idRefeicao: int): Refeicao
    Card-->>C: refeicao
    C->>Ass: adicionarItem(refeicao: Refeicao, quantidade: int)
    Ass->>Ped: adicionarItem(refeicao: Refeicao, quantidade: int)
    Ped-->>Item: <<create>> ItemPedido(refeicao: Refeicao, quantidade: int)
    Ped->>Ped: calcularValorTotal(): float
    A->>UI: confirmarComposicaoPedido()
    UI->>C: finalizarPedido(): Pedido
    C->>Ass: confirmarPedido(): Pedido
    Ass->>Ped: setStatus("Confirmado")
    Ass-->>C: pedidoConfirmado
    C-->>UI: exibirResumoPedido(pedidoConfirmado)
    end

    %% Etapa 4: Endereço, Entrega e Pagamento
    rect rgb(255, 250, 240)
    A->>UI: confirmarEnderecoEntrega(cep: String, rua: String, numero: String, complemento: String)
    UI->>C: definirEnderecoEntrega(cep: String, rua: String, numero: String, complemento: String)
    C->>Ass: registrarEnderecoEntrega(cep: String, rua: String, numero: String, complemento: String)
    Ass-->>Ender: <<create>> Endereco(cep, rua, numero, complemento, "Entrega")
    Ass-->>Ent: <<create>> Entrega(endereco)
    A->>UI: confirmarPagamentoCartao(numero: String, titular: String, validade: String, cvv: String)
    UI->>C: processarPagamento(numero: String, titular: String, validade: String, cvv: String): boolean
    C->>Ass: realizarPagamento(numero: String, titular: String, validade: String, cvv: String): boolean
    Ass-->>Cart: <<create>> CartaoCredito(numero, titular, validade, cvv)
    Ass-->>Pag: <<create>> Pagamento(valorTotal, cartao)
    Ass->>Op: solicitarAutorizacao(cartao: CartaoCredito, valorTotal: float): boolean

    alt Pagamento Autorizado (Fluxo Principal)
        Op-->>Ass: true
        Ass->>Pag: setStatus("Autorizado")
        Ass->>Ass: ativarAssinatura()
        Ass->>Ent: agendarPrimeiraEntrega(): DateTime
        Ent-->>Ass: previsaoEntrega
        Ass-->>C: true
        C->>ColAssinaturas: registrarAssinatura(assinatura: Assinatura)
        C-->>UI: exibirConfirmacaoAssinatura(protocolo: String, previsaoEntrega: DateTime)
        UI-->>A: apresentarComprovante(protocolo, previsaoEntrega)
    else Pagamento Recusado pela Operadora (Fluxo Alternativo 2)
        Op-->>Ass: false
        Ass->>Pag: setStatus("Recusado")
        Ass->>Ass: setStatus("Pagamento Pendente")
        Ass-->>C: false
        C-->>UI: exibirFalhaPagamento(msg: String)
        UI-->>A: solicitarOutroCartao()
    end
    end
```

## 3.2. Diagrama de Classes de Projeto

Diagrama estrutural com total correspondência em relação ao Diagrama de Sequência: inclui a camada de Fronteira (`AppView`), o Controlador (`AssinaturaController`), as Classes de Coleção (`Assinantes`, `Planos`, `Cardapio`, `Assinaturas`), as Interfaces Externas e todas as assinaturas de métodos e navegabilidades mapeadas.

```mermaid
classDiagram
    %% Fronteira e Controle
    class AppView {
        <<boundary>>
        +exibirTelaValidacaoSMS(): void
        +autenticacaoConfirmada(): void
        +exibirErroAutenticacao(msg: String): void
        +exibirPlanos(planos: List~PlanoAssinatura~): void
        +exibirCardapio(refeicoes: List~Refeicao~): void
        +exibirResumoPedido(pedido: Pedido): void
        +exibirConfirmacaoAssinatura(protocolo: String, previsao: DateTime): void
        +exibirFalhaPagamento(msg: String): void
    }

    class AssinaturaController {
        <<controller>>
        -assinanteAtual: Assinante
        -assinaturaAtual: Assinatura
        +iniciarAutenticacao(celular: String): void
        +validarCodigoSMS(codigo: String): boolean
        +listarPlanos(): List~PlanoAssinatura~
        +escolherPlano(idPlano: int): void
        +registrarPreferenciaAlimentar(preferencia: String): void
        +obterCardapio(preferencia: String): List~Refeicao~
        +adicionarItemPedido(idRefeicao: int, quantidade: int): void
        +finalizarPedido(): Pedido
        +definirEnderecoEntrega(cep: String, rua: String, numero: String, complemento: String): void
        +processarPagamento(numero: String, titular: String, validade: String, cvv: String): boolean
    }

    %% Interfaces de Serviços Externos
    class IServicoSMS {
        <<interface>>
        +enviarSMS(celular: String, codigo: String): boolean
    }

    class IOperadoraCartaoCredito {
        <<interface>>
        +solicitarAutorizacao(cartao: CartaoCredito, valorTotal: float): boolean
    }

    %% Classes de Coleção
    class Assinantes {
        <<collection>>
        -listaAssinantes: List~Assinante~
        +buscarOuCriarAssinante(celular: String): Assinante
    }

    class Planos {
        <<collection>>
        -listaPlanos: List~PlanoAssinatura~
        +getPlanosDisponiveis(): List~PlanoAssinatura~
        +buscarPlanoPorId(idPlano: int): PlanoAssinatura
    }

    class Cardapio {
        <<collection>>
        -semanaValidade: String
        -refeicoes: List~Refeicao~
        +filtrarRefeicoes(preferencia: String): List~Refeicao~
        +buscarRefeicaoPorId(idRefeicao: int): Refeicao
    }

    class Assinaturas {
        <<collection>>
        -listaAssinaturas: List~Assinatura~
        +registrarAssinatura(assinatura: Assinatura): void
    }

    %% Classes de Domínio / Entidades
    class Assinante {
        -celular: String
        -preferenciaAlimentar: String
        +Assinante(celular: String)
        +gerarCodigoConfirmacao(): String
        +validarCodigo(codigo: String): boolean
        +iniciarAssinatura(plano: PlanoAssinatura): Assinatura
        +setPreferenciaAlimentar(preferencia: String): void
    }

    class CodigoConfirmacao {
        -codigo: String
        -dataExpiracao: DateTime
        +CodigoConfirmacao()
        +isValido(codigo: String): boolean
    }

    class PlanoAssinatura {
        -idPlano: int
        -nome: String
        -quantidadeRefeicoes: int
        -periodicidade: String
        -valor: float
        +getDadosPlano(): PlanoAssinatura
    }

    class Assinatura {
        -protocolo: String
        -status: String
        -previsaoPrimeiraEntrega: DateTime
        +Assinatura(plano: PlanoAssinatura)
        +adicionarItem(refeicao: Refeicao, quantidade: int): void
        +confirmarPedido(): Pedido
        +registrarEnderecoEntrega(cep: String, rua: String, numero: String, complemento: String): void
        +realizarPagamento(numero: String, titular: String, validade: String, cvv: String): boolean
        +ativarAssinatura(): void
        +setStatus(status: String): void
    }

    class Pedido {
        -valorTotal: float
        -status: String
        +Pedido()
        +adicionarItem(refeicao: Refeicao, quantidade: int): void
        +calcularValorTotal(): float
        +setStatus(status: String): void
    }

    class ItemPedido {
        -quantidade: int
        +ItemPedido(refeicao: Refeicao, quantidade: int)
    }

    class Refeicao {
        -idRefeicao: int
        -nome: String
        -descricao: String
        -categoriaAlimentar: String
        +verificarCompatibilidade(preferencia: String): boolean
    }

    class PratoPrincipal { }
    class Acompanhamento { }
    class Sobremesa { }

    class Endereco {
        -tipoEndereco: String
        -cep: String
        -rua: String
        -numero: String
        -complemento: String
        +Endereco(cep: String, rua: String, numero: String, complemento: String, tipo: String)
    }

    class Entrega {
        -dataPrevista: DateTime
        -statusEntrega: String
        +Entrega(endereco: Endereco)
        +agendarPrimeiraEntrega(): DateTime
    }

    class Pagamento {
        -data: DateTime
        -valor: float
        -status: String
        +Pagamento(valor: float, cartao: CartaoCredito)
        +setStatus(status: String): void
    }

    class CartaoCredito {
        -numero: String
        -titular: String
        -validade: String
        -cvv: String
        +CartaoCredito(numero: String, titular: String, validade: String, cvv: String)
    }

    %% Relacionamentos Mapeados do Diagrama de Sequência
    AppView --> AssinaturaController : aciona
    AssinaturaController ..> IServicoSMS : utiliza
    AssinaturaController --> Assinantes : consulta
    AssinaturaController --> Planos : consulta
    AssinaturaController --> Cardapio : consulta
    AssinaturaController --> Assinaturas : registra
    AssinaturaController --> Assinante : coordena
    AssinaturaController --> Assinatura : coordena

    Assinantes "1" o-- "0..*" Assinante : gerencia
    Planos "1" o-- "1..*" PlanoAssinatura : contem
    Cardapio "1" o-- "1..*" Refeicao : disponibiliza
    Assinaturas "1" o-- "0..*" Assinatura : armazena

    Assinante "1" --> "1..*" CodigoConfirmacao : valida
    Assinante "1" --> "0..*" Assinatura : realiza

    Assinatura "0..*" --> "1" PlanoAssinatura : baseada em
    Assinatura "1" *-- "1" Pedido : possui
    Assinatura "1" --> "1" Endereco : entrega em
    Assinatura "1" *-- "1..*" Entrega : programa
    Assinatura "1" --> "1..*" Pagamento : gera
    Assinatura ..> IOperadoraCartaoCredito : solicita autorizacao

    Pagamento "0..*" --> "1" CartaoCredito : processado por
    Pedido "1" *-- "1..*" ItemPedido : composto por
    ItemPedido "0..*" --> "1" Refeicao : referencia

    %% Generalização
    Refeicao <|-- PratoPrincipal
    Refeicao <|-- Acompanhamento
    Refeicao <|-- Sobremesa
```

## 3.3. Justificativa do Mapeamento (Critérios da N2)

- **Estímulos do Ator e Fluxos Alternativos:** Os estímulos recebidos pela `AppView` (`solicitarAutenticacao`, `confirmarCodigoSMS`, `selecionarPlano`, `adicionarRefeicaoAoPedido`, `confirmarEnderecoEntrega`, `confirmarPagamentoCartao`) descrevem claramente a intenção do usuário e contemplam tanto o caminho feliz quanto os fragmentos `alt` de exceção (código SMS inválido e pagamento recusado).
- **Uso de Coleções e Padrão Creator:** As estruturas de armazenamento em memória na camada de projeto são representadas pelas classes de coleção (`Assinantes`, `Planos`, `Cardapio`, `Assinaturas`). O `AssinaturaController` apenas orquestra as chamadas, delegando a criação (`<<create>>`) às classes responsáveis pela agregação/contenção (`Assinantes` cria `Assinante`; `Assinante` cria `CodigoConfirmacao` e `Assinatura`; `Assinatura` cria `Pedido`, `Endereco`, `Entrega`, `CartaoCredito` e `Pagamento`; `Pedido` cria `ItemPedido`).
- **Correspondência entre Diagramas:** Todas as classes, assinaturas de métodos (parâmetros e retornos) e associações navegáveis presentes no Diagrama de Classes de Projeto refletem fielmente as trocas de mensagens do Diagrama de Sequência.

---

# Entrega 4: Implementação do Cenário do Caso de Uso em Java (20% da Nota da N2)

Nesta etapa, o modelo dinâmico (Diagrama de Sequência) e o modelo estrutural (Diagrama de Classes de Projeto) foram traduzidos para uma aplicação Java funcional com persistência de dados em arquivo texto (`assinaturas.txt`).

## 4.1. Repositório do Código-Fonte e Orientações de Execução

O projeto completo em Java, estruturado nos pacotes `boundary`, `controller`, `domain` e persistência em arquivo `.txt`, acompanhado do `README.md` detalhado para compilação e execução, está disponível na branch principal:

👉 **[Acessar Repositório com Código-Fonte Java e README.md](https://github.com/FMxndxs/App-de-Comida)**

## 4.2. Vídeo Explicativo: Rastreabilidade UML x Java e Demonstração

👉 **[INSERIR O LINK DO VÍDEO DA ENTREGA 4 (YOUTUBE / DRIVE) AQUI]**

### Roteiro e Divisão de Apresentação da Equipe:

- **Felipe Mendes Campos (RA 10740655):**
  - Apresenta a arquitetura geral do projeto no GitHub e demonstra a correspondência direta entre o **Diagrama de Sequência** e a classe de Fronteira (`AppView`), executando os primeiros estímulos de autenticação e seleção de plano.
- **Eric Kanomata Schutz Cabrera (RA 10736688):**
  - Explica a camada de Controle (`AssinaturaController`) e as Coleções/Entidades (`domain`), destacando como as mensagens do diagrama UML foram mapeadas para os métodos em Java e como o padrão *Creator* delega a instanciação dos objetos.
- **Pedro Henrique Sanchez de Souza (RA 10737795):**
  - Executa ao vivo os **Fluxos Alternativos** (código SMS inválido e cartão recusado pela operadora) e o **Fluxo Principal (Caminho Feliz)**, comprovando a persistência dos dados gravados no arquivo `assinaturas.txt`.