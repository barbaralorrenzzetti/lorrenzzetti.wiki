### DESCRIÇÃO
Transferir aluno de turma

### ATORES
1. Secretaria

2. Coordenador 

### PRÉ-CONDIÇÕES
1.Ter realizado o CDU [Cadastro de aluno](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-aluno)

2.Ter realizado o CDU [Cadastro de turma](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-turma)

3.Ter realizado o CDU [Cadastro de curso](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-curso)

### FLUXO PRINCIPAL
1.Usuário acessa a tela de transferencia

2.Sistema exibe a listagem de cursos 

3.Usuário seleciona o curso

4.Sistema exibe a listagem de turmas do ano letivo atual

5.Usuário seleciona turma 

6.Sistema exibe alunos da turma selecionada

7.Usuário seleciona aluno para transferência 

8.Usuário seleciona a turma para transferência 

9.Usuário clica em "transferência"

11.Sistema valida regra RN1 - Preencher campos obrigatórios

13.Sistema atualiza listagem de alunos nas turmas

14.Usuário seleciona opção "Finalizar"

15.Sistema atualiza listagem de turmas 

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 11**

1.Usuário não seleciona a turma de transferência

2.Sistema exibe mensagem "Turma não selecionada"

3.Sistema não efetua a transferência

### ESTRUTURA DE DADOS
**TRANSFERÊNCIA**

1.[Aluno](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-aluno)

2.[Turma](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-turma)

3.[Curso](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-curso)

### REGRAS DE NEGÓCIO
1. RN1 - Preencher campos obrigatórios

