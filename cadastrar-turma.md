### DESCRIÇÃO
Cadastro turmas no sistema

### ATORES
1. Secretária

### PRÉ-CONDIÇÕES
1. Cadastro de curso
2. Cadastro de disciplina

### FLUXO PRINCIPAL
1. Acessar a tela de cadastro de turmas
2. O sistema lista as turmas
4. Ao selecionar cadastro de turma o sistema exibe a tela de cadastro de turmas, com os campos: NOME, TURNO, CURSO, ANO, DISCIPLINA
5. Usuário preenche todos os dados e salva
6. Sistema valida as informações
7. Sistema exibe uma mensagem

### FLUXOS ALTERNATIVOS
**turma duplicada**
1. Sistema valida regra de negócio RN1
2. Sistema exibe mensagem de turma duplicada

### ESTRUTURA DE DADOS
**TURMA**
1. NOME
2. TURNO
3. CURSO
4. DISCIPLINA
5. ANO LETIVO

### REGRAS DE NEGÓCIO
**(RN1)** Validar o nome da turma

- O sistema não deve permitir o cadastro de turma com um nome já existente

**(RN2)** Validar a duplicidade de curso, ano, ou disciplina

- O sistema deve permitir cadastro de uma única turma por ano para disciplina e curso