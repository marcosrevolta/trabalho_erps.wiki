## NOME
Cadastrar Aluno

## DESCRIÇÃO
Efetuar o cadastro dos alunos

## ATORES
- Admin
- Secretária
- Aluno

## PRÉ-CONDIÇÕES
**1. Documentos para o cadastro do aluno:**
- 1.1 RG
- 1.2 CPF do Aluno ou responsável
- 1.3 Carteira de Vacinação
- 1.4 Comprovante de Residência
- 1.5 Título de Eleitor (se possuir)

**2. Documentos com informações acadêmicas:**
- 2.1 Histórico escolar
- 2.2 Diploma de conclusão

## FLUXO PRINCIPAL
1. Entrar na página de Cadastro de Alunos
2. Mostrar as opções de Procurar Alunos e Cadastrar Aluno
3. Ao selecionar Cadastro de Alunos aparece uma tela com os campos: Nome, Sexo, Endereço, Telefone, E-mail, CPF, RG, Turno, Curso, Ano, Disciplina
4. Ao salvar, o sistema valida os dados
5. Aparece a opção para imprimir o comprovante
6. Voltar para tela de inicio


## FLUXOS ALTERNATIVOS
**1 Editar cadastro**
- 1.1 Ao selecionar a opção de editar um cadastro o adm deve inserir a senha
- 1.2 Sistema mostra os dados dos alunos e as opções do Administrador: Editar, Excluir, Criar, Visualizar
- 1.3 Ao selecionar o aluno o sistema exibe o cadastro do aluno
- 1.4 Admin edita os dados
- 1.5 Ao salvar, o sistema retorna uma mensagem

**2 Excluir cadastro**
- 2.1 Admin loga no sistema
- 2.2 Admin procura no sistema o cadastro do aluno que será excluído
- 2.3 Sistema mostra o cadastro do aluno
- 2.5 Ao solicitar a exclusão o sistema exibe o cadastro do aluno
- 2.6 O admin confere o cadastro e confirma a exclusão
- 2.7 Sistema retorna uma mensagem

## ESTRUTURA DE DADOS
**1 Informações Pessoais**
- 1.1 Nome
- 1.2 Sexo: ()Feminino  ()Masculino
- 1.3 Data de Nascimento
- 1.4 Endereço
- 1.5 CPF
- 1.6 RG
- 1.7 Telefone/Celular
- 1.8 E-mail

**2 Informações Acadêmicas**
- 2.1 Nome do Curso
- 2.2 Turno
- 2.3 Ano/Semestre
- 2.4 Bolsa de estudo
- 2.5 Certificado de Conclusão de Ensino Médio
- 2.6 Histórico Escolar

## REGRAS DE NEGÓCIO
**Validar o nome do aluno**
- O sistema não deve permitir o cadastro com o nome já existente

**Validar o CPF do aluno**
- O sistema não deve permitir o cadastro com o CPF já existente

**Validar o RG do aluno**
- O sistema não deve permitir o cadastro com o RG já existente

**Validar os requisitos necessários**
- O sistema não deve permitir o cadastro se não houver o certificado de conclusão de ensino médio

**Validar a existência do histórico escolar**
- O sistema não deve permitir o cadastro se não houver o histórico escolar do aluno

**Validar o nome do curso**
- O sistema não deve permitir o cadastro se não for digitado o nome do curso
**Validar o turno do curso**
- O sistema não deve permitir o cadastro se não for preenchido o turno do curso

**Validar o ano/semestre do curso**
- O sistema não deve permitir o cadastro se não for preenchido o ano/semestre do curso