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
- 2.1 Histórico escolar do Ensino Médio
- 2.2 Certificado de conclusão do Ensino Médio
- 2.3 Diploma referente a conclusão da graduação
- 2.4 Certificado referente a pós-graduações

## FLUXO PRINCIPAL
1. Secretária seleciona na página inicial do sistema o item _"Cadastrar Professores"_
2. Sistema exibe uma tela com a opção de _"Procurar Professore"_ já cadastrados ou a opção de _"Cadastrar Professor"_
3. Secretária seleciona a opção de _"Cadastrar Professor"_
4. Sistema exibe a tela para realizar o cadastro do professor
5. Secretária preenche todos os campos e clica no botão "_Salvar"_
6. Sistema realiza a validação de acordo com as regras:RN1, RN2
7. Sistema exibe a mensagem de sucesso _"Professor cadastro com sucesso" _ou _"Não foi possível realizar o cadastro do professor "_
8. Sistema exibe uma tela para imprimir o comprovante de cadastro
9. Secretária imprime o comprovante do cadastro
10. Sistema volta para a página inicial


## FLUXOS ALTERNATIVOS
**(A1) Editar cadastro**
- 1.1 Secretária solicita ao administrador a opção para editar o cadastro
- 1.2 Administrador entra no sistema com o seu login e senha (de admin)
- 1.3 Administrador procura no sistema o cadastro do professor que sofrerá modificações
- 1.4 Sistema mostra o cadastro do aluno e as opções visíveis apenas para o Administrador: _"Editar Cadastro", "Excluir Cadastro", "Incluir novo Cadastro", "Visualizar Cadastro"_
- 1.5 Administrador escolhe a opção _"Editar Cadastro"_
- 1.6 Sistema exibe o cadastro do professor
- 1.7 Administrador realizada as alterações necessárias
- 1.8 Sistema exibe a opção: _"Salvar Alterações"_
- 1.9 Administrador escolhe a opção _"Salvar Alterações"_
- 1.10 Sistema solicita novamente o login e senha para confirmar a alteração
- 1.11 Administrado preenche seu login e senha e aperta no botão "Confirmar Administrador"
- 1.12 Sistema emite mensagem _"Alteração de cadastro realizado com sucesso!"_

**(A2) Excluir cadastro**
- 2.1 Administrador entra no sistema com o seu login e senha (de admin)
- 2.2 Administrador procura no sistema o cadastro que será excluído
- 2.3 Sistema mostra o cadastro e as opções visíveis apenas para o Administrador: _"Editar Cadastro", "Excluir Cadastro", "Incluir novo Cadastro", "Visualizar Cadastro"_
- 2.4 Administrador escolhe a opção _"Excluir Cadastro"_
- 2.5 Sistema exibe o cadastro do professor
- 2.6 Administrador visualiza do cadastro e aperta novamente na opção _"Excluir Cadastro"_
- 2.7 Sistema exibe a mensagem: "Tem certeza que deseja excluir o cadastro?"
- 2.8 Administrador confirma a exclusão 
- 2.9 Sistema solicita novamente o login e senha para confirmar ação
- 2.10 Administrado preenche seu login e senha e aperta no botão "Excluir Cadastro"
- 2.11 Sistema emite mensagem _"Cadastro Excluído com sucesso!"_

## ESTRUTURA DE DADOS
**(ED1) Informações Pessoais**
- 1.1 Nome
- 1.2 Sexo: ()Feminino  ()Masculino
- 1.3 Data de Nascimento
- 1.4 Endereço
- 1.5 CPF
- 1.6 RG
- 1.7 Telefone/Celular
- 1.8 E-mail
- 1.9 Título de Eleitor

**(ED2) Informações Acadêmicas**
- 2.1 Formação
- 2.2 Turno
- 2.3 Ano/Semestre
- 2.4 Certificado de Conclusão de Ensino Médio
- 2.5 Histórico Escolar
- 2.6 Disciplinas que irá lecionar
- 2.7 Cursos que dará aula
- 2.8 Turnos que dará aula

## REGRAS DE NEGÓCIO
**(RN1)** Validar o nome do professor
- O sistema não deve permitir o cadastro com o nome já existente

**(RN2)** Validar o CPF do professor
- O sistema não deve permitir o cadastro com o CPF já existente

**(RN3)** Validar o RG do professor
- O sistema não deve permitir o cadastro com o RG já existente

**(RN4)** Validar os requisitos necessários
- O sistema não deve permitir o cadastro se não houver o certificado de conclusão de ensino médio

**(RN5)** Validar a existência do histórico escolar
- O sistema não deve permitir o cadastro se não houver o histórico escolar do professor

**(RN6)** Validar o nome do curso
- O sistema não deve permitir o cadastro se não for digitado o nome do curso

**(RN7)** Validar o turno do curso
- O sistema não deve permitir o cadastro se não for preenchido o turno do curso

**(RN8)** Validar o ano/semestre do curso
- O sistema não deve permitir o cadastro se não for preenchido o ano/semestre do curso

**(RN9)** Validar a formação
- O sistema não deve permitir o cadastro se não for preenchido a formação que o professor possui