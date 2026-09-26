# Diagrama de Sequência e Classes de Projeto (Entrega 3)

**Projeto:** Serviço de Assinatura de Marmitas – Plataforma Minha Refeição
**Cenário de Uso:** Assinar Plano de Refeições (Fluxo Principal)
**Equipe:**
* Felipe Mendes Campos - RA 10740655
* Eric Kanomata Schutz Cabrera - RA 10736688
* Pedro Henrique Sanchez de Souza - RA 10737795

---

## 1. Diagrama de Sequência (Caminho Feliz)

Este diagrama mapeia a interação temporal dos objetos no cenário. Os estímulos do Ator (`Assinante`) são recebidos pela Interface de Usuário (`AppView`), que delega a orquestração das regras de negócio para a nova classe de projeto `AssinaturaController`. 

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    participant UI as AppView
    participant C as AssinaturaController
    participant Cod as CodigoConfirmacao
    participant SMS as IServicoSMS
    participant Repo as repositorios(Plano/Cardapio)
    participant Ass as Assinatura
    participant Ped as Pedido
    participant Pag as Pagamento
    participant Op as IOperadoraCartaoCredito

    %% Etapa 1: Autenticação
    rect rgb(240, 248, 255)
    A->>UI: informarCelular(celular)
    UI->>C: iniciarAutenticacao(celular)
    C->>Cod: <<create>> novoCodigo()
    C->>SMS: enviarSMS(celular, codigo)
    SMS-->>C: statusEnvio
    UI-->>A: solicitarCodigo()
    A->>UI: informarCodigo(codigo)
    UI->>C: validarCodigo(codigo)
    C->>Cod: isValid(codigo)
    Cod-->>C: true
    C-->>UI: autenticado
    end

    %% Etapa 2: Planos e Perfil
    rect rgb(245, 245, 245)
    UI->>C: solicitarPlanosDisponiveis()
    C->>Repo: buscarPlanos()
    Repo-->>C: List<PlanoAssinatura>
    C-->>UI: exibePlanos()
    A->>UI: selecionarPlano(idPlano)
    UI->>C: setPlanoEscolhido(idPlano)
    A->>UI: informarPreferencias(prefAlimentar)
    UI->>C: setPreferencia(prefAlimentar)
    end

    %% Etapa 3: Cardápio e Montagem do Pedido
    rect rgb(240, 255, 240)
    UI->>C: solicitarCardapio()
    C->>Repo: buscarCardapioFiltrado(prefAlimentar, idPlano)
    Repo-->>C: Cardapio (List<Refeicao>)
    C-->>UI: exibeCardapio()
    A->>UI: selecionarRefeicoes(List<ItemPedido>)
    UI->>C: criarPedido(List<ItemPedido>)
    C->>Ped: <<create>> gerarPedido(List<ItemPedido>)
    Ped-->>C: resumoPedido
    C-->>UI: exibeResumo()
    end

    %% Etapa 4: Logística e Pagamento
    rect rgb(255, 250, 240)
    A->>UI: informarEndereco(cep, rua, num, tipo="Entrega")
    UI->>C: registrarEndereco(Endereco)
    C->>Ass: <<create>> instanciarAssinatura(Assinante, Plano, Pedido, Endereco)
    Ass->>Ass: setStatus("Aguardando Pagamento")
    UI-->>A: solicitarPagamento(valorTotal)
    A->>UI: informarPagamento(CartaoCredito)
    UI->>C: processarAssinatura(CartaoCredito)
    C->>Pag: <<create>> gerarPagamento(valorTotal, CartaoCredito)
    C->>Op: solicitarAutorizacao(CartaoCredito, valorTotal)
    Op-->>C: true (Autorizado)
    C->>Pag: setStatus("Autorizado")
    C->>Ass: efetivarAssinatura()
    Ass->>Ass: setStatus("Ativa")
    Ass->>Ass: calcularPrevisaoEntrega()
    Ass->>Ass: gerarProtocolo()
    Ass-->>C: protocolo, previsao
    C-->>UI: sucesso(protocolo, previsao)
    UI-->>A: exibeConfirmacao()
    end

    %% Etapa 4: Logística e Pagamento
    rect rgb(255, 250, 240)
    A->>UI: informarEndereco(cep, rua, num, tipo="Entrega")
    UI->>C: registrarEndereco(Endereco)
    C->>Ass: <<create>> instanciarAssinatura(Assinante, Plano, Pedido, Endereco)
    Ass->>Ass: setStatus("Aguardando Pagamento")
    UI-->>A: solicitarPagamento(valorTotal)
    A->>UI: informarPagamento(CartaoCredito)
    UI->>C: processarAssinatura(CartaoCredito)
    C->>Pag: <<create>> gerarPagamento(valorTotal, CartaoCredito)
    C->>Op: solicitarAutorizacao(CartaoCredito, valorTotal)
    Op-->>C: true (Autorizado)
    C->>Pag: setStatus("Autorizado")
    C->>Ass: efetivarAssinatura()
    Ass->>Ass: setStatus("Ativa")
    Ass->>Ass: calcularPrevisaoEntrega()
    Ass->>Ass: gerarProtocolo()
    Ass-->>C: protocolo, previsao
    C-->>UI: sucesso(protocolo, previsao)
    UI-->>A: exibeConfirmacao()
    end
2. Diagrama de Classes de Projeto
Neste diagrama, incorporamos o feedback da entrega anterior (corrigindo agregações/composições e multiplicidades) e adicionamos os métodos identificados no diagrama de sequência, bem como as Classes de Projeto (Controladores, Repositórios e Interfaces Externas).

Snippet de código
classDiagram
    %% Classes de Fronteira / Externas (Design)
    class IServicoSMS {
        <<interface>>
        +enviarSMS(celular: String, codigo: String): boolean
    }
    class IOperadoraCartaoCredito {
        <<interface>>
        +solicitarAutorizacao(cartao: CartaoCredito, valor: float): boolean
    }
    class AssinaturaController {
        <<controller>>
        +iniciarAutenticacao(celular: String): void
        +validarCodigo(codigo: String): boolean
        +setPlanoEscolhido(idPlano: int): void
        +setPreferencia(pref: String): void
        +criarPedido(itens: List~ItemPedido~): Pedido
        +registrarEndereco(end: Endereco): void
        +processarAssinatura(cartao: CartaoCredito): Assinatura
    }

    %% Classes de Domínio com atributos ajustados (Feedback Aplicado)
    class CodigoConfirmacao {
        -String codigo
        -DateTime dataExpiracao
        +novoCodigo(): String
        +isValid(codigo: String): boolean
    }
    class Assinante {
        -String celular
        -String preferenciaAlimentar
    }
    class Endereco {
        -String tipoEndereco
        -String cep
        -String rua
        -String numero
        -String complemento
    }
    class PlanoAssinatura {
        -String nome
        -int quantidadeRefeicoes
        -String periodicidade
        -float valor
    }
    class Assinatura {
        -String protocolo
        -String status
        -DateTime previsaoPrimeiraEntrega
        +setStatus(status: String)
        +efetivarAssinatura()
        +gerarProtocolo(): String
        +calcularPrevisaoEntrega()
    }
    class Pedido {
        -float valorTotal
        -String status
        +gerarPedido(itens: List~ItemPedido~)
    }
    class ItemPedido {
        -int quantidade
    }
    class Cardapio {
        -String semanaValidade
        +getRefeicoes(): List~Refeicao~
    }
    class Refeicao {
        -String nome
        -String descricao
    }
    class PratoPrincipal { }
    class Acompanhamento { }
    class Sobremesa { }
    
    class Pagamento {
        -DateTime data
        -float valor
        -String status
        +setStatus(status: String)
    }
    class CartaoCredito {
        -String numero
        -String titular
        -String validade
        -String cvv
    }

    %% Mapeamento de Relacionamentos Ajustados (Feedback Aplicado)
    AssinaturaController ..> IServicoSMS : usa
    AssinaturaController ..> IOperadoraCartaoCredito : usa
    AssinaturaController ..> Assinatura : orquestra
    
    Assinante "1" --> "1..*" CodigoConfirmacao : valida
    Assinante "1" --> "1..*" Endereco : possui
    Assinante "1" --> "0..*" Assinatura : realiza
    Assinante "1" --> "1..*" CartaoCredito : possui
    
    Assinatura "0..*" --> "1" PlanoAssinatura : baseada em
    Assinatura "1" --> "1" Pedido : referente a
    Assinatura "1" --> "1..*" Pagamento : associada a
    
    Pagamento "0..*" --> "1" CartaoCredito : processado por
    
    Pedido "1" *-- "1..*" ItemPedido : composto por
    Cardapio "1" --> "1..*" Refeicao : disponibiliza
    ItemPedido "0..*" --> "1" Refeicao : seleciona
    
    %% Herança
    Refeicao <|-- PratoPrincipal
    Refeicao <|-- Acompanhamento
    Refeicao <|-- Sobremesa
3. Justificativa do Mapeamento (Checklist de Critérios da N2)
Estímulos do Ator: O diagrama de sequência reflete as interações diretas do Assinante (ex: informarCelular(), selecionarPlano(), informarPagamento()) mapeadas diretamente das telas do protótipo.

Distribuição de Objetos e Respostas: A resposta do sistema foi delegada da View (UI) para o Controlador (AssinaturaController), que instancia objetos (CodigoConfirmacao, Pedido, Assinatura) e aciona serviços (IServicoSMS, IOperadoraCartaoCredito).

Novas Classes de Projeto: Foram inseridas classes exclusivas da fase de projeto para suportar a arquitetura, como o AssinaturaController e as Interfaces Externas IOperadoraCartaoCredito e IServicoSMS. Também foi adicionada a classe Cardapio.

Mapeamento de Métodos (Assinaturas): As trocas de mensagens no diagrama de sequência foram declaradas como métodos tipados (com parâmetros e retornos) nas respectivas classes do Diagrama de Classes de Projeto.

Correção dos Relacionamentos: Atendendo ao feedback da N1, as composições inadequadas foram alteradas para associações simples dirigidas (-->), como em Assinante -> Endereco e ItemPedido -> Refeicao. A previsão da primeira entrega foi incluída como atributo na Assinatura.