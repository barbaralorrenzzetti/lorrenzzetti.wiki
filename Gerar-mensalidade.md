### DESCRIÇÃO
Gerar mensalidades 

### ATORES
1. Financeiro


### PRÉ-CONDIÇÕES
1.Ter realizado o CDU [Cadastro de aluno](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-aluno)

2.Ter realizado o CDU [Cadastro de contas](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Contas)

3.Ter realizado o CDU [Cadastro de bancos](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Bancos)

4.Ter realizado o CDU [Formas de pagamento](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Formas-de-pagamento)

### FLUXO PRINCIPAL
1.Usuário acessa a tela de mensalidades

2.Usuário seleciona aluno

3.Usuário digita data da mensalidade

4.Sistema mostra os bancos disponíveis

5.Usuário seleciona o banco

6.Sistema mostra os números de contas

7.Usuário seleciona conta desejada

8.Sistema mostra os formas de pagamento 

9.Usuário seleciona forma de pagamento 

10.Usuário seleciona a opção gerar mensalidade

11.Sistema valida regra RN1 - Data deve ser igual a xx/xx/xxxx

12.Sistema valida regra RN2 - Não permitir que o usuário pague mensalidade sem ter pago a do mês anterior 

13.Sistema mostra a mensalidade gerada

14.Usuário seleciona opção "Finalizar"


### FLUXOS ALTERNATIVOS
**Alternativa ao passo 11**

1.Usuário digita data diferente de xx/xx/xxxx

2.Sistema exibe mensagem "Data inválida"

3.Sistema não gera mensalidade

**Alternativa ao passo 12**

1.Usuário seleciona mensalidade mas a do mês anterior não foi quitada

2.Sistema exibe mensagem "Existem pendencias anteriores"

3.Sistema não gera mensalidade 

### ESTRUTURA DE DADOS
**MENSALIDADE**

1.[Aluno](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-aluno)

2.[Contas](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Contas)

3.[Bancos](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Bancos)

4.[Formas de pagamento](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Formas-de-pagamento)

5.Data

### REGRAS DE NEGÓCIO
1. RN1 - Data deve ser igual a xx/xx/xxxx
2. RN2 - Não permitir que o usuário pague mensalidade sem ter pago a do mês anterior 