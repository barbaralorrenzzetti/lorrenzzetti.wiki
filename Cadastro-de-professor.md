### DESCRIÇÃO
Efetuar cadastro de professores

### ATORES
1. Secretaria

### FLUXO PRINCIPAL
1.Usuário acessa o link "Cadastro de professores"

2.Sistema mostra consulta de professores já cadastradas 

3.Usuário clica no botão "Novo"

4.Sistema abre a tela de cadastro

5.Usuário preenche as informações

6.Usuário clica no botão salvar 

7.Sistema valida a regra de negócio (RN1)

8.Sistema exibe mensagem "Salvo com sucesso"

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 7**

1.Usuário não preencheu campo obrigatório

2.Sistema valida RN1

3.Sistema exibe mensagem "Campo obrigatório não preenchido"


### ESTRUTURA DE DADOS
**Professores**

1.NOME

2.CPF 

3.RG

4.ADMISSÃO

5.NASCIMENTO

6.NATURALIDADE

7.CARGO

8.ENDEREÇO


### REGRAS DE NEGÓCIO
RN1 - Campos obrigatórios (valida preenchimento de campos obrigatórios)