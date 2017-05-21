### DESCRIÇÃO
Efetuar cadastro de formas de pagamento

### ATORES
1. Financeiro

### FLUXO PRINCIPAL
1.Usuário acessa o link "Cadastro de formas de pagamento"

2.Sistema mostra consulta de formas de pagamento já cadastradas 

3.Usuário clica no botão "Novo"

4.Sistema abre a tela de cadastro

5.Usuário preenche as informações

6.Usuário clica no botão salvar 

7.Sistema valida a regra de negócio (RN1)

8.Sistema exibe mensagem "Salvo com sucesso"

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 7**

1.Usuário não inseriu nome do banco 

2.Sistema valida RN1

3.Sistema exibe mensagem "Nome deve conter no mínimo 3 caracteres"


### ESTRUTURA DE DADOS
**Formas de pagamento**

1.NOME

2.TIPO

3.DATA DE VENCIMENTO

### REGRAS DE NEGÓCIO
1.RN1 - Validar nome da forma de pagamento (tamanho mínimo)