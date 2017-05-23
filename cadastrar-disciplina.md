## NOME
Cadastrar Disciplina

## DESCRIÇÃO
Efetuar o cadastro das disciplinas

## ATORES
- **1.** Administrador
- **2.** Secretária

## PRÉ-CONDIÇÕES
- **1.** Deverá ter o cadastro de curso onde terá a disciplina cadastrada
- **2.** Cadastro deverá ser realizado apenas pelo Administrador do sistema

## FLUXO PRINCIPAL
1. Administrador entra no sistema e escolha a opção: _"Disciplinas"_
2. Sistema exibe uma tela com todas as disciplinas já cadastradas em ordem alfabética
3. Administrador escolhe a opção "Cadastrar Disciplina"
4. Sistema exibe a tela para realizar o cadastro da disciplina
5. Administrador preenche os dados necessários e aperta o botão _"Salvar"_
6. Administrador preenche seu login e senha
7. Sistema valida as informações de acordo com as regras: 
8. Sistema solicita o login e a senha para confirmar a ação
9. Administrador preenche os dados
10. Sistema exibe a mensagem _"Disciplina cadastrada com sucesso"_

## FLUXOS ALTERNATIVOS
**(A1) Editar cadastro**
- **1.1** Administrador entra no sistema com o seu login e senha (de admin)
- **1.2** Administrador procura no sistema o cadastro do disciplina que sofrerá modificações
- **1.3** Sistema mostra o cadastro e as opções visíveis apenas para o Administrador: _"Editar Cadastro", "Excluir Cadastro", "Incluir novo Cadastro", "Visualizar Cadastro"_
- **1.4** Administrador escolhe a opção _"Editar Cadastro"_
- **1.5** Sistema exibe o cadastro da disciplina
- **1.6** Administrador realizada as alterações necessárias
- **1.7** Sistema exibe a opção: _"Salvar Alterações"_
- **1.8** Administrador escolhe a opção _"Salvar Alterações"_
- **1.9** Sistema solicita novamente o login e senha para confirmar a alteração
- **1.10** Administrado preenche seu login e senha e aperta no botão "Confirmar Administrador"
- **1.11** Sistema emite mensagem _"Alteração de cadastro realizado com sucesso!"_

**(A2) Excluir cadastro**
- **2.1** Administrador entra no sistema com o seu login e senha (de admin)
- **2.2** Administrador procura no sistema o cadastro da disciplina que será excluído
- **2.3** Sistema mostra o cadastro e as opções visíveis apenas para o Administrador: _"Editar Cadastro", "Excluir Cadastro", "Incluir novo Cadastro", "Visualizar Cadastro"_
- **2.4** Administrador escolhe a opção _"Excluir Cadastro"_
- **2.5** Sistema exibe o cadastro da disciplina
- **2.6** Administrador visualiza do cadastro e aperta novamente na opção _"Excluir Cadastro"_
- **2.7** Sistema exibe a mensagem: "Tem certeza que deseja excluir o disciplina?"
- **2.8** Administrador confirma a exclusão 
- **2.9** Sistema solicita novamente o login e senha para confirmar ação
- **2.10** Administrado preenche seu login e senha e aperta no botão "Excluir Cadastro"
- **2.11** Sistema emite mensagem _"Disciplina Excluída com sucesso!"_

## ESTRUTURA DE DADOS
**(ED1) Disciplina**
- **1.1** Nome da Disciplina
- **1.2** Sigla da Disciplina
- **1.3** Descrição da Disciplina
- **1.4** Horários
- **1.5** Nome do Professor da Disciplina
- **1.6** Disciplina no MEC

## REGRAS DE NEGÓCIO
**(RN1)** Validar o nome da disciplina
- O sistema não deve permitir o cadastro com o nome já existente
- O sistema não deve permitir o cadastro com o nome escrito errado

**(RN2)** Validar a disciplina no MEC
- O sistema não deve permitir se não existir a disciplina de acordo com as normas do MEC

**(RN3)** Validar a sigla da disciplina
- O sistema não deve permitir o cadastro com o sigla já existente

**(RN4)** Validar o nome da disciplina
- O sistema não deve permitir o cadastro se não tem no min 144 caracteres na descrição