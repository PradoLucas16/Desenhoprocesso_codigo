graph LR
    %% Definição das Raias (Lanes)
    subgraph Vendas
        Start((Início)) --> A1[Inserir Pedido no Sistema]
    end

    subgraph Logística
        A1 --> G1{Tem Estoque?}
        G1 -- Não --> A2[Solicitar Compra ao Fornecedor]
        A2 --> E1((Espera: Chegada Mercadoria))
        E1 --> A3
        
        G1 -- Sim --> A3[Solicitar Picking]
        
        G2{Carga > 50kg?}
        A5 --> G2
        G2 -- Sim --> A6[Contratar Transportadora]
        G2 -- Não --> A7[Acionar Mensageiro Próprio]
        
        A6 --> A8[Anexar Canhoto]
        A7 --> A8
        A8 --> End((Fim))
    end

    subgraph Depósito
        A3 --> A4[Picking e Embalagem]
        A4 --> A5[Emitir Nota Fiscal]
        A5 -.-> M1(Envio de E-mail Automático)
    end# Desenhoprocesso_codigo
