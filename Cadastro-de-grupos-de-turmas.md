### DESCRIÇÃO
Efetuar cadastro de grupo de turmas

### ATORES
1. Secretaria

### PRÉ-CONDIÇÕES
1.Ter executado CDU [Cadastro de curso](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-curso)

### FLUXO PRINCIPAL
1.Usuário acessa o link "Cadastro de grupo de turmas"

2.Usuário seleciona o curso 

3.Usuário clica no botão "Novo"

4.Sistema abre a tela de cadastro

5.Usuário preenche as informações

6.Usuário clica no botão salvar 

7.Sistema valida a regra de negócio (RN1)

8.Sistema exibe mensagem "Salvo com sucesso"

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 7**

1.Usuário não preenche o nome do grupo

2.Sistema valida RN1

3.Sistema exibe mensagem "Nome deve ter no mínimo 5 caracteres"


### ESTRUTURA DE DADOS
**Grupo de turma**

1.NOME

2.[CURSO](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-curso)

### REGRAS DE NEGÓCIO
1.RN1 - Descrição do nome (Quantidade mínima)
