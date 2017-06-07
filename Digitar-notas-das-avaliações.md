### DESCRIÇÃO
Digitar notas das avaliações

### ATORES
1. Secretaria

2. Coordenador 

### PRÉ-CONDIÇÕES
1.Ter realizado o CDU [Cadastro de aluno](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-aluno)

2.Ter realizado o CDU [Cadastro de turma](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-turma)

3.Ter realizado o CDU [Enturmar aluno](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Enturmar-aluno)


### FLUXO PRINCIPAL
1.Usuário acessa a tela de notas de avaliações

2.Sistema exibe a listagem de turmas do ano letivo atual

3.Usuário seleciona turma (protótipo anexo)

4.Sistema exibe listagem de alunos

5.Usuário seleciona o aluno desejado

6.Usuário seleciona o bimestre desejado 

7.Usuário clica em "inserir nota"

8.Usuário digita as notas

9.Sistema valida regra RN1 - Nota não pode ser menor que 1,00

10.Sistema valida regra RN2 - Nota não pode ser maior que 10,00

11.Usuário seleciona opção "Finalizar"

12.Sistema atualiza notas do aluno

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 9**

1.Usuário digita nota inferior a 1,00

2.Sistema exibe mensagem "Nota inválida"

3.Sistema não grava a nota

**Alternativa ao passo 10**

1.Usuário digita nota superior a 10,00

2.Sistema exibe mensagem "Nota inválida"

3.Sistema não grava a nota

### ESTRUTURA DE DADOS
**NOTAS**

1.[Aluno](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-aluno)

2.[Turma](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-turma)

3.Bimestre


### REGRAS DE NEGÓCIO
1. RN1 - Nota não pode ser menor que 1,00

2. RN2 - Nota não pode ser maior que 10,00


### PROTÓTIPO
![Inserir notas](https://github.com/barbaralorrenzzetti/lorrenzzetti/blob/master/Inserir%20notas%20de%20avalia%C3%A7%C3%B5es.jpg)