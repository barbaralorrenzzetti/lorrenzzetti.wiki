### DESCRIÇÃO
Efetuar cadastro de aluno

### ATORES
1. Secretaria

### PRÉ-CONDIÇÕES
1.Ter executado CDU [Cadastro de responsáveis](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-respons%C3%A1veis)

2.Ter executado CDU [Cadastro de turmas](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-turma)


### FLUXO PRINCIPAL
1.Usuário acessa o link "Cadastro de alunos"

2.Sistema mostra consulta de alunos já cadastradas 

3.Usuário clica no botão "Novo"

4.Sistema abre a tela de cadastro

5.Usuário preenche as informações

6.Usuário clica no botão salvar 

7.Sistema valida a regra de negócio (RN1)

8.Sistema exibe mensagem "Salvo com sucesso"


### FLUXOS ALTERNATIVOS
**Alternativa ao passo 7**

1.Usuário não preenche campo CPF 

2.Sistema valida RN1

3.Sistema exibe aviso "Aluno sem CPF cadastrado. Deseja continuar?"

### ESTRUTURA DE DADOS
**ALUNO**

1.NOME

2.CPF

3.RG

4.NASCIMENTO

5.SEXO

6.NATURALIDADE

7.ENDEREÇO

### REGRAS DE NEGÓCIO
1.CPF (Verificar quando não preenchido)
