graph TD
    %% Definição das Raias (Lanes) como subgráficos
    subgraph Vendas
        Start(( )) --&gt; A1[Inserir Pedido no Sistema]
    end

    subgraph Logistica
        A1 --&gt; G1{Tem Estoque?}
        G1 -- Não --&gt; A2[Solicitar Compra]
        A2 --&gt; E1(( ))
        E1 -- Chegada da Mercadoria --&gt; A3
        
        G1 -- Sim --&gt; A3[Solicitar Picking]
        
        G2{Peso &gt; 50kg?}
        A5 --&gt; G2
        G2 -- Sim --&gt; A6[Transportadora]
        G2 -- Não --&gt; A7[Mensageiro Próprio]
    end

    subgraph Deposito
        A3 --&gt; A4[Picking e Embalagem]
        A4 --&gt; A5[Emitir Nota Fiscal]
        A5 -.-&gt; M1(Envio de E-mail Automático)
    end

    A6 --&gt; A8[Anexar Canhoto]
    A7 --&gt; A8
    A8 --&gt; End(( ))

    %% Estilização para ficar com cara de Workshop
    style Start fill:#9f9,stroke:#333
    style End fill:#f99,stroke:#333
    style E1 fill:#fff,stroke:#333,stroke-dasharray: 5 5
    style G1 fill:#fff4dd,stroke:#d4a017
    style G2 fill:#fff4dd,stroke:#d4a017
