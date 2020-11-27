**Caso de Solicita Aluguel - Visão Cliente**
| _                  | _   |
|:-------------------|:----|
| Identificador      | UC001 |
| Nome               | Solicitar Aluguel |
| Atores             | Cliente |
| Sumário            | Permitir com que o aluguel da bicicleta seja efetuado |
| Complexidade       | media |
| Pré-condições      | Bicicleta seja disponível para alugar |
| Pós-condição       | Aluguel da Bicicleta efetuada |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |

**Fluxo Principal**
| Ações do Ator                    | Ações do Sistema |
|:---------------------------------|:-----------------|
| 1) Cliente Solicita o aluguel de bicicleta | 2) Sistema pede o cadastro do cliente |
| 3) Cliente fornece as informações que o sistema pediu  | 4) Sistema valida as informações do cliente |
|                                   | 5) Sistema informa cadastro do cliente |
| 6) Cliente paga o custo do aluguel | 7) Sistema recebe a transferência do pagamento 
|                                   | 8) Sistema envia o recibo ao email do cliente |
|                                   | 9) Sistema valida o aluguel e libera a bicicleta ao cliente  |


**Fluxo Alternativo - Passo 4 - informações não validas**
| Ações do Ator                    | Ações do Sistema |
|:---------------------------------|:-----------------|
|                      | 5) Sistema informa que houve um erro no cadastro |
|                      | 6) Sistema encerra o processo do aluguel |

**Fluxo Alternativo - Passo 7 - Não recebeu a transferência**
| Ações do Ator                    | Ações do Sistema |
|:---------------------------------|:-----------------|
|                                   | 8) Sistema informa que não recebeu a transferência |
|                                   | 9) Sistema continua no passo 7 |
