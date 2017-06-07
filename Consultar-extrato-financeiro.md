### DESCRIÇÃO
Consultar movimentações da instituição

### ATORES
1. Financeiro


### PRÉ-CONDIÇÕES
1.Ter realizado o CDU [Cadastro de contas](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Contas)

2.Ter realizado o CDU [Cadastro de bancos](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Bancos)

3.Ter realizado o CDU [Formas de pagamento](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Formas-de-pagamento)


### FLUXO PRINCIPAL
1.Usuário acessa a tela de extrato financeiro

2.Sistema exibe a listagem de Bancos (protótipo anexo)

3.Usuário seleciona banco desejado

4.Sistema exibe listagem de Contas

5.Usuário seleciona a conta desejada

6.Sistema exibe listagem de Formas de pagamento

7.Usuário seleciona a forma desejada

8.Usuário digita a data 

9.Sistema valida regra RN1 - Data válida

10.Usuário seleciona opção "Exibir extrato"

12.Sistema mostra extrato

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 9**

1.Usuário digita data diferente de xx/xx/xxxx

2.Sistema exibe mensagem "Data inválida"

3.Sistema não exibe o extrato


### ESTRUTURA DE DADOS
**EXTRATO**

1. [Cadastro de contas](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Contas)

2. [Cadastro de bancos](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Bancos)

3. [Formas de pagamento](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Formas-de-pagamento)

4. Data

### REGRAS DE NEGÓCIO
1. RN1 - Data válida

### PROTÓTIPO

![Extrato](https://github.com/barbaralorrenzzetti/lorrenzzetti/blob/master/Consultar%20extrato%20financeiro%20.jpg)