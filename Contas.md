### DESCRIÇÃO
Efetuar cadastro de contas

### ATORES
1. Financeiro

### FLUXO PRINCIPAL
1.Usuário acessa o link "Cadastro de contas"

2.Sistema mostra consulta de contas já cadastradas 

3.Usuário clica no botão "Novo"

4.Sistema abre a tela de cadastro

5.Usuário preenche as informações

6.Usuário clica no botão salvar 

7.Sistema valida a regra de negócio (RN1),(RN2)

8.Sistema exibe mensagem "Salvo com sucesso"

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 7**

1.Usuário não inseriu nome da conta

2.Sistema valida RN1

3.Sistema exibe mensagem "Nome deve conter no mínimo 3 caracteres"

**Alternativa ao passo 7**

1.Usuário não preencheu campos obrigatórios 

2.Sistema valida RN2

3.Sistema exibe mensagem "Campos obrigatórios não estão preenchidos"

### ESTRUTURA DE DADOS
**Contas**

1.NOME

2.AGÊNCIA

3.CONTA

4.[BANCO](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Bancos)

5.DATA DA ABERTURA

### REGRAS DE NEGÓCIO

1.RN1 - Validar nome do banco (tamanho mínimo)

2.RN2 - Campos obrigatórios (Preenchimento de campos obrigatórios)