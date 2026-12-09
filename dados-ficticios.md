# Dados fictícios — Oficina Horizonte

Todos os nomes, endereços, placas e demais dados abaixo são inventados para fins didáticos. Os identificadores permitem relacionar os exemplos ao esquema conceitual.

## Cadastros

| Entidade | Código | Dados |
|---|---|---|
| Cliente | 1 | Lucas Almeida; telefone demonstrativo (00) 00000-0000; Rua das Acácias, 120 |
| Veículo | 1 | Placa fictícia ABC1D23; Fiat Uno; ano 2018; proprietário: cliente 1 |
| Equipe | 1 | Equipe Alfa |
| Mecânico | 101 | Rafael Costa; Rua Primavera, 45; especialidade: motores; equipe 1 |
| Mecânico | 102 | Bruno Lima; Rua dos Ipês, 80; especialidade: freios; equipe 1 |

## Tabela de referência de mão de obra

| Código | Serviço | Unidade de cobrança | Valor de referência |
|---|---|---|---:|
| S01 | Troca de óleo | Execução | R$ 80,00 |
| S02 | Substituição das pastilhas de freio | Execução | R$ 150,00 |

## Catálogo de peças e materiais

| Código | Descrição | Unidade | Valor atual |
|---|---|---|---:|
| P01 | Óleo de motor | Litro | R$ 35,00 |
| P02 | Filtro de óleo | Unidade | R$ 30,00 |
| P03 | Pastilhas de freio | Jogo | R$ 180,00 |

## Ordem de serviço 1001

| Atributo ou vínculo | Valor |
|---|---|
| Número | 1001 |
| Cliente solicitante | 1 — Lucas Almeida |
| Veículo | 1 — Fiat Uno |
| Equipe que avalia e executa | 1 — Equipe Alfa |
| Emissão | 01/12/2026 |
| Motivo | Revisão periódica |
| Diagnóstico | Troca de óleo e filtro; substituição de pastilhas desgastadas |
| Previsão de conclusão | 03/12/2026 |
| Conclusão real | Não preenchida |
| Status | EM_EXECUCAO |
| Valor total derivado | R$ 580,00 |

Este é um retrato didático da OS em execução em 02/12/2026, não um atendimento real ou um indicador atualizado da oficina.

### Autorização

| Código | OS | Cliente | Registro | Decisão |
|---|---|---|---|---|
| A01 | 1001 | 1 — Lucas Almeida | 01/12/2026 às 10h30 | AUTORIZADA |

A autorização cobre o orçamento completo. A equipe só inicia os serviços após esse registro.

### Itens de serviço

| Item na OS | Referência | Quantidade | Valor unitário aplicado | Subtotal |
|---|---|---:|---:|---:|
| 1 | S01 — Troca de óleo | 1 | R$ 80,00 | R$ 80,00 |
| 2 | S02 — Substituição das pastilhas | 1 | R$ 150,00 | R$ 150,00 |
| | **Mão de obra** | | | **R$ 230,00** |

### Itens de peça

| Item na OS | Peça/material | Quantidade | Valor unitário aplicado | Subtotal |
|---|---|---:|---:|---:|
| 1 | P01 — Óleo de motor | 4 litros | R$ 35,00 | R$ 140,00 |
| 2 | P02 — Filtro de óleo | 1 unidade | R$ 30,00 | R$ 30,00 |
| 3 | P03 — Pastilhas de freio | 1 jogo | R$ 180,00 | R$ 180,00 |
| | **Peças e materiais** | | | **R$ 350,00** |

**Total da OS = R$ 230,00 + R$ 350,00 = R$ 580,00.**

## Conferência das regras no exemplo

- O veículo e a OS estão associados ao cliente 1.
- A Equipe Alfa faz a avaliação e a execução, sem troca de integrantes.
- A autorização foi concedida pelo solicitante antes da execução.
- Os serviços usam referências de mão de obra; os preços aplicados são preservados nos itens.
- A conclusão prevista ocorre após a emissão.
- A conclusão real ainda está vazia, coerente com o status EM_EXECUCAO.
