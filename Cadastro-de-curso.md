### DESCRIÇÃO
Efetuar cadastro de curso

### ATORES
1. Secretaria

### FLUXO PRINCIPAL
1.Usuário acessa o link "Cadastro de curso"

2.Sistema mostra consulta de cursos já cadastrados

3.Usuário clica no botão "Novo"

4.Sistema abre a tela de cadastro

5.Usuário preenche as informações

6.Usuário clica no botão salvar

7.Sistema valida a regra de negócio (RN1),(RN2)

8.Sistema exibe mensagem "Salvo com sucesso"

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 7**

1.Usuário não preenche o nome do curso

2.Sistema valida RN1

3.Sistema exibe mensagem "Nome do curso deve conter no mínimo 5 caracteres"

**Alternativa ao passo 7**

1.Usuário não preenche o campo carga horária

2.Sistema valida RN2

3.Sistema exibe mensagem "Carga horária não foi preenchida, deseja continuar?"

### ESTRUTURA DE DADOS
**CURSO**

1.NOME 

2.CARGA HORÁRIA

### REGRAS DE NEGÓCIO
RN1 - Validar nome do curso (tamanho mínimo)

RN2 - Preenchimento de carga horária