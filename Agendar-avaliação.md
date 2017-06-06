### DESCRIÇÃO
Agendar avaliações

### ATORES
1. Secretaria

2. Coordenador 

3. Professor

### PRÉ-CONDIÇÕES
1.Ter realizado o CDU [Cadastro de disciplina](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-disciplina)

2.Ter realizado o CDU [Cadastro de turma](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-turma)

3.Ter realizado o CDU [Cadastro de curso](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-curso)

### FLUXO PRINCIPAL
1.Usuário acessa a tela de agenda de avaliações

2.Sistema exibe a listagem de cursos 

3.Usuário seleciona curso

4.Sistema exibe listagem de turmas do ano letivo 

5.Usuário seleciona o turma desejada

6.Usuário seleciona a disciplina desejada 

7.Usuário clica em "agendar avaliação"

8.Usuário usuário seleciona a data desejada 

9.Sistema valida regra RN1 - Data válida 

10.Usuário seleciona opção "Finalizar"

11.Sistema atualiza avaliações agendadas

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 9**

1.Usuário digita data diferente de xx/xx/xxxx

2.Sistema exibe mensagem "Data inválida"

3.Sistema não efetua o agendamento


### ESTRUTURA DE DADOS
**AGENDA DE AVALIAÇÕES**

1.[Disciplina](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-disciplina)

2.[Turma](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-turma)

3.[Cadastro de curso](https://github.com/barbaralorrenzzetti/lorrenzzetti/wiki/Cadastro-de-curso)


### REGRAS DE NEGÓCIO
1. RN1 - Data válida 
