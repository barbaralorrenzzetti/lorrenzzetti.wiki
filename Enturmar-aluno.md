### DESCRIÇÃO
Efetua enturmação de alunos em turmas disponíveis

### ATORES
1. Secretaria

2. Coordenador 

### PRÉ-CONDIÇÕES
1.Ter realizado o CDU [Cadastro de aluno](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-aluno)

2.Ter realizado o CDU [Cadastro de turma](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-turma)

### FLUXO PRINCIPAL
1.Usuário acessa a tela de enturmação

2.Sistema exibe a listagem de turmas do ano letivo atual

3.Usuário seleciona turma (protótipo anexo)

4.Sistema exibe alunos já enturmados na turma selecionada

5.Usuário seleciona pesquisa de alunos

6.Sistema mostra os alunos aptos a fazer parte da turma 

7.Usuário seleciona aluno a ser enturmado

8.Usuário clica em "enturmar"

9.Sistema valida regra RN1 - Validar número máximo de alunos por turma

10.Sistema valida regra RN2 - Não permitir enturmação de aluno com pendencia financeira

11.Sistema atualiza listagem de alunos na turma

12.Usuário seleciona opção "Finalizar"

13.Sistema atualiza listagem de turmas com contadores

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 9**

1.Usuário seleciona mais alunos que o permitido no cadastro da turma

2.Sistema exibe mensagem "Número de aluno excedido"

3.Sistema não efetua enturmação

**Alternativa ao passo 10**

1.Usuário seleciona aluno com pendência financeira

2.Sistema exibe mensagem "Aluno com pendência financeira"

3.Sistema não efetua enturmação

### ESTRUTURA DE DADOS
**ENTURMAÇÃO**

1.[Aluno](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-aluno)

2.[Turma](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-turma)

3.DataHora

4.Usuário

### REGRAS DE NEGÓCIO
1. RN1 - Validar número máximo de alunos por turma

2. RN2 - Não permitir enturmação de aluno com pendencia financeira

### PROTÓTIPO

![Enturmar aluno](https://github.com/barbaralorrenzzetti/lorrenzzetti/blob/master/Enturmar%20aluno.jpg)