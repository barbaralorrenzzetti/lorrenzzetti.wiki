### DESCRIÇÃO
Efetuar cadastro de bancos

### ATORES
1. Financeiro

### FLUXO PRINCIPAL
1.Usuário acessa o link "Cadastro de Bancos"

2.Sistema mostra consulta de bancos já cadastradas 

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
**Banco**

1.NOME


### REGRAS DE NEGÓCIO
1.RN1 - Validar nome do banco (tamanho mínimo)
