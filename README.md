# Oficina mecânica — esquema conceitual

Projeto de modelagem conceitual de banco de dados para uma oficina mecânica, desenvolvido no contexto do desafio DIO. Abrange clientes, veículos, equipes de mecânicos e ordens de serviço, incluindo autorização do cliente, cálculo de mão de obra e peças, status e prazos de conclusão.

**Todos os exemplos deste repositório são fictícios.**

## Objetivo e contexto

A oficina recebe veículos para consertos ou revisões periódicas. Uma equipe avalia o veículo, identifica os serviços e abre uma ordem de serviço (OS), registrando diagnóstico, emissão e previsão de conclusão. O orçamento usa uma tabela de referência de mão de obra e os preços das peças. Após a autorização do cliente, a mesma equipe executa o trabalho.

Este projeto entrega o **modelo conceitual**, independente de banco de dados ou linguagem SQL. Os atributos indicados como identificadores representam a identidade das entidades; chaves estrangeiras e tipos físicos serão definidos em uma futura modelagem lógica.

## Esquema conceitual

O diagrama usa a notação pé de galinha em Mermaid. `||` significa exatamente um, `o|` zero ou um, `o{` zero ou muitos e `|{` um ou muitos.

```mermaid
erDiagram
    CLIENTE ||--o{ VEICULO : possui
    CLIENTE ||--o{ ORDEM_SERVICO : solicita
    VEICULO ||--o{ ORDEM_SERVICO : recebe
    EQUIPE ||--o{ ORDEM_SERVICO : avalia_e_executa
    EQUIPE ||--|{ MECANICO : composta_por
    ORDEM_SERVICO ||--o| AUTORIZACAO : recebe
    CLIENTE ||--o{ AUTORIZACAO : concede_ou_recusa
    ORDEM_SERVICO ||--o{ ITEM_SERVICO : inclui
    SERVICO_REFERENCIA ||--o{ ITEM_SERVICO : precifica
    ORDEM_SERVICO ||--o{ ITEM_PECA : utiliza
    PECA ||--o{ ITEM_PECA : compoe

    CLIENTE {
        identificador codigo
        texto nome
        texto telefone
        texto endereco
    }
    VEICULO {
        identificador codigo
        texto placa
        texto marca
        texto modelo
        inteiro ano
    }
    EQUIPE {
        identificador codigo
        texto nome
    }
    MECANICO {
        identificador codigo
        texto nome
        texto endereco
        texto especialidade
    }
    ORDEM_SERVICO {
        identificador numero
        data data_emissao
        texto motivo "Conserto ou revisao"
        texto diagnostico
        texto status
        data data_prevista_conclusao
        data data_conclusao_real "Opcional"
        monetario valor_total "Derivado dos itens"
    }
    AUTORIZACAO {
        identificador codigo
        data_hora registrada_em
        texto decisao "Autorizada ou recusada"
        texto observacao
    }
    SERVICO_REFERENCIA {
        identificador codigo
        texto descricao
        texto unidade_cobranca
        monetario valor_referencia
    }
    ITEM_SERVICO {
        identificador numero_item "Unico dentro da OS"
        decimal quantidade
        monetario valor_unitario_aplicado
        monetario subtotal "Derivado"
    }
    PECA {
        identificador codigo
        texto descricao
        texto unidade_medida
        monetario valor_atual
    }
    ITEM_PECA {
        identificador numero_item "Unico dentro da OS"
        decimal quantidade
        monetario valor_unitario_aplicado
        monetario subtotal "Derivado"
    }
```

Fonte editável: [diagrama.mmd](diagrama.mmd).

## Entidades e atributos

| Entidade | Identificação e finalidade |
|---|---|
| Cliente | Código; nome, telefone e endereço. Possui veículos, solicita OS e decide sobre sua autorização. |
| Veículo | Código; placa única, marca, modelo e ano. Pode retornar à oficina em diferentes ocasiões. |
| Equipe | Código e nome. Responsável pela avaliação e execução das OS atribuídas a ela. |
| Mecânico | Código, nome, endereço e especialidade, conforme a narrativa. Integra uma equipe. |
| Ordem de serviço | Número único, data de emissão, motivo, diagnóstico, status, previsão de conclusão, conclusão real opcional e valor total derivado. |
| Autorização | Código, data/hora, decisão e observação opcional. Registra a manifestação do cliente sobre o orçamento da OS. |
| Serviço de referência | Código, descrição, unidade de cobrança e valor de referência da mão de obra. Constitui a tabela de referência. |
| Item de serviço | Número do item dentro da OS, quantidade, valor unitário aplicado e subtotal derivado. Relaciona a OS ao serviço de referência. |
| Peça | Código, descrição, unidade de medida e valor atual de catálogo. |
| Item de peça | Número do item dentro da OS, quantidade, valor unitário aplicado e subtotal derivado. Relaciona a OS à peça utilizada. |

Item de serviço e Item de peça são entidades associativas dependentes da OS. Cada uma é identificada pelo par **(número da OS, número do item)**. Os números dos itens podem se repetir em OS diferentes.

## Relacionamentos e cardinalidades

| Relacionamento | Regra |
|---|---|
| Cliente — Veículo | Um cliente possui 0..N veículos; cada veículo pertence a exatamente 1 cliente neste escopo. |
| Cliente — OS | Um cliente solicita 0..N OS; cada OS tem exatamente 1 cliente solicitante. |
| Veículo — OS | Um veículo recebe 0..N OS ao longo do tempo; cada OS refere-se a exatamente 1 veículo. |
| Equipe — OS | Uma equipe assume 0..N OS; cada OS tem exatamente 1 equipe para avaliar e executar. |
| Equipe — Mecânico | Uma equipe possui 1..N mecânicos; cada mecânico pertence a exatamente 1 equipe neste modelo. |
| OS — Autorização | Uma OS possui 0..1 registro de decisão; cada registro pertence a exatamente 1 OS. |
| Cliente — Autorização | Um cliente registra 0..N decisões; cada decisão é registrada por exatamente 1 cliente. |
| OS — Item de serviço | Uma OS contém 0..N itens enquanto está em elaboração; cada item pertence a exatamente 1 OS. |
| Serviço de referência — Item de serviço | Um serviço de referência aparece em 0..N itens; cada item utiliza exatamente 1 serviço de referência. |
| OS — Item de peça | Uma OS utiliza 0..N itens de peça; cada item pertence a exatamente 1 OS. |
| Peça — Item de peça | Uma peça aparece em 0..N itens; cada item corresponde a exatamente 1 peça do catálogo. |

As relações OS–Serviço e OS–Peça são N:N, representadas pelas entidades associativas com quantidade e preço aplicado.

## Regras de negócio

1. Cada OS registra um único veículo, cliente solicitante e equipe responsável. A equipe é atribuída ao veículo **por atendimento, através da OS**; o veículo pode ser atendido por outra equipe em uma visita futura.
2. A equipe responsável avalia e executa a mesma OS. Ela e sua composição devem permanecer inalteradas durante o atendimento, evitando substituir a equipe apenas mantendo o mesmo código.
3. O cliente que concede ou recusa a autorização deve ser o solicitante da OS. Neste escopo, o solicitante é o proprietário do veículo no momento da abertura.
4. A ausência de Autorização significa decisão pendente. Apenas uma decisão AUTORIZADA permite iniciar a execução. Uma decisão RECUSADA leva ao cancelamento.
5. A OS pode iniciar sem itens durante o diagnóstico, mas precisa ter pelo menos um serviço antes de ser apresentada para autorização. Peças são opcionais, pois alguns serviços utilizam somente mão de obra.
6. O preço da mão de obra é consultado em Serviço de referência. Ao montar o orçamento, a unidade de cobrança e a quantidade devem ser compatíveis, como horas ou execuções de um serviço.
7. O valor unitário aplicado é preservado no item da OS. Mudanças posteriores no catálogo de peças ou na tabela de mão de obra não alteram orçamentos já autorizados.
8. Quantidades devem ser maiores que zero; valores monetários não podem ser negativos.
9. A previsão de conclusão não pode anteceder a emissão. A data real é opcional enquanto o trabalho não terminou e obrigatória para uma OS concluída; também não pode anteceder a emissão.
10. O orçamento fica congelado após a autorização. Mudanças de escopo exigem uma nova OS e nova autorização neste modelo simplificado.
11. Número da OS, códigos das entidades e placa do veículo são únicos nos respectivos cadastros.
12. O valor total da OS é derivado dos seus itens; não deve divergir da soma de mão de obra e peças.

### Cálculo do orçamento

- Subtotal de serviço = quantidade × valor unitário de mão de obra aplicado.
- Subtotal de peça = quantidade × valor unitário da peça aplicado.
- **Valor da OS = soma dos subtotais dos serviços + soma dos subtotais das peças.**

O atributo valor total aparece explicitamente na OS, conforme a narrativa, com natureza derivada. Valores monetários devem ter duas casas decimais, com arredondamento por subtotal. Descontos, impostos e pagamentos não foram incluídos por não fazerem parte do escopo solicitado.

### Fluxo de status

```mermaid
stateDiagram-v2
    [*] --> EM_AVALIACAO
    EM_AVALIACAO --> AGUARDANDO_AUTORIZACAO: Orcamento preparado
    AGUARDANDO_AUTORIZACAO --> AUTORIZADA: Cliente autoriza
    AGUARDANDO_AUTORIZACAO --> CANCELADA: Cliente recusa
    AUTORIZADA --> EM_EXECUCAO: Equipe inicia
    EM_EXECUCAO --> CONCLUIDA: Trabalho finalizado
    EM_AVALIACAO --> CANCELADA: Atendimento cancelado
    AGUARDANDO_AUTORIZACAO --> CANCELADA: Atendimento cancelado
    AUTORIZADA --> CANCELADA: Cancelado antes da execucao
    CONCLUIDA --> [*]
    CANCELADA --> [*]
```

O status da OS e a decisão da autorização são informações diferentes: a decisão registra o consentimento; o status acompanha o atendimento. As regras acima são especificações conceituais e precisam ser implementadas na futura aplicação ou no banco de dados.

## Premissas de modelagem

A narrativa não detalha todas as cardinalidades. Foram adotadas estas decisões:

- Um proprietário por veículo e um solicitante por OS; o vínculo da OS com o cliente preserva quem solicitou o atendimento caso o veículo mude de proprietário.
- Um mecânico participa de uma equipe por vez e possui uma especialidade principal. Histórico de participação e múltiplas especialidades podem ser extensões futuras.
- Uma única decisão por OS, para o orçamento completo. Autorizações parciais e revisões versionadas de orçamento ficam fora deste escopo.
- A data de entrega prevista é representada por `data_prevista_conclusao`. A retirada efetiva do veículo pelo cliente não foi detalhada na narrativa.
- Gestão de estoque, compras, fornecedores, faturamento e pagamentos não estão no escopo.

## Exemplo fictício e arquivos

O atendimento demonstrativo da OS **1001** pertence ao cliente **Lucas Almeida**, para um **Fiat Uno 2018**, e é avaliado e executado pela **Equipe Alfa**. O orçamento totaliza **R$ 580,00**, sendo R$ 230,00 de mão de obra e R$ 350,00 de peças e materiais.

- [README.md](README.md): contexto, diagrama, entidades, cardinalidades e regras.
- [diagrama.mmd](diagrama.mmd): fonte Mermaid editável.
- [dados-ficticios.md](dados-ficticios.md): cadastros e orçamento demonstrativo completo.

Para visualizar, basta abrir este README no GitHub. Não é necessário instalar um SGBD: a entrega é um esquema conceitual.
