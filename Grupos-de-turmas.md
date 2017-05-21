DESCRIÇÃO

Efetuar cadastro de turmas

ATORES

Secretaria
PRÉ-CONDIÇÕES

1.Ter executado CDU Cadastro de disciplina

2.Ter executado CDU Cadastro de curso

FLUXO PRINCIPAL

1.Usuário acessa o link "Cadastro de turmas"

2.Sistema mostra consulta de turmas já cadastradas

3.Usuário clica no botão "Novo"

4.Sistema abre a tela de cadastro

5.Usuário preenche as informações

6.Usuário clica no botão salvar

7.Sistema valida a regra de negócio (RN1)

8.Sistema exibe mensagem "Salvo com sucesso"

FLUXOS ALTERNATIVOS

Alternativa ao passo 7

1.Usuário excedeu número de vagas

2.Sistema valida RN1

3.Sistema exibe mensagem "Numero de vagas excedido"

ESTRUTURA DE DADOS

Turma

1.NOME

2.ANO

3.DISCIPLINA

4.CURSO

REGRAS DE NEGÓCIO

1.RN1 - Número de vagas
