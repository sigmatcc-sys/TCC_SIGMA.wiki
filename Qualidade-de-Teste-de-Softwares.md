# CT-001 — Acesso à página inicial

Código do Teste: CT-001

Nome do Teste: Validar carregamento da página inicial

Responsável: Marcus Oliver

Data do Teste: 19/08/2026

Versão do Sistema: 0.0.0

Módulo/Tela: Landing Page

Tipo de Teste: Funcional / Interface

Prioridade: Alta

## Objetivo do Teste

Verificar se a página inicial do sistema SIGMA é carregada corretamente e apresenta as opções de acesso disponíveis.

## Explicação da Tela

A Landing Page apresenta a identidade do sistema SIGMA e quatro opções de acesso: Gestão, Empresas, Profissional e Usuário.

## Pré-condições

A aplicação deve estar instalada e em execução.

## Dados de Entrada

Acesso à URL inicial /.

## Passos para Execução

Iniciar a aplicação.

Acessar a rota /.

Verificar o conteúdo apresentado.

Verificar se os quatro perfis estão disponíveis.

## Resultado Esperado

A página inicial deve ser exibida corretamente, apresentando as opções de Gestão, Empresas, Profissional e Usuário.

## Resultado Obtido

O código possui uma rota / associada ao componente Landing e apresenta os quatro perfis configurados.

## Status

Aprovado

## Evidências

<img width="886" height="404" alt="image" src="https://github.com/user-attachments/assets/288c4ef9-9740-42ea-93ae-1e321c54bcaf" />

## Observações

A Landing Page também possui o botão de alteração de tema.

# CT-002 — Acesso à área da empresa

Código do Teste: CT-002

Nome do Teste: Validar acesso à área da empresa

Responsável: Marcus Oliver

Data do Teste: 19/08/2026

Versão do Sistema: 0.0.0

Módulo/Tela: Área da Empresa

Tipo de Teste: Funcional / Navegação

Prioridade: Alta

## Objetivo do Teste

Verificar se o usuário consegue acessar a área destinada às empresas.

## Explicação da Tela

A tela apresenta as opções para entrar em uma conta existente ou criar uma nova conta empresarial.

## Pré-condições

A aplicação deve estar em execução e a Landing Page deve estar disponível.

## Dados de Entrada

Clique no card Empresas.

## Passos para Execução

Acessar a página inicial.

Localizar o card Empresas.

Clicar no card.

Verificar a página apresentada.

## Resultado Esperado

O sistema deve direcionar para /auth/company e apresentar a Área da Empresa, com as opções Entrar e Criar conta.

## Resultado Obtido

O código define o card de Empresas com a rota /auth/company. A rota está cadastrada no main.jsx e utiliza o componente AuthChoice.

## Status

Aprovado

## Evidências

<img width="886" height="409" alt="image" src="https://github.com/user-attachments/assets/7547e768-b9c9-4516-8e53-cc448c4f4977" />

## Observações

A navegação para login e cadastro empresarial também está implementada.

# CT-003 — Acesso ao login da empresa

Código do Teste: CT-003

Nome do Teste: Validar acesso ao login da empresa

Responsável: Marcus Oliver

Data do Teste: 19/08/2026

Versão do Sistema: 0.0.0

Módulo/Tela: Login da Empresa

Tipo de Teste: Funcional

Prioridade: Alta

## Objetivo do Teste

Verificar se o formulário de login da empresa pode ser acessado e submetido com os campos obrigatórios preenchidos.

## Pré-condições

Estar na Área da Empresa.

## Dados de Entrada

E-mail: empresa@email.com

Senha: 123456

## Passos para Execução

Acessar /auth/company.

Clicar em Entrar.

Informar um e-mail válido.

Informar uma senha.

Clicar em Entrar.

## Resultado Esperado

O sistema deve aceitar o envio do formulário e direcionar a empresa para o painel empresarial.

## Resultado Obtido

O código utiliza handleSubmit() e, quando o tipo é company, executa:

navigate("/company-dashboard").

A rota /company-dashboard está cadastrada no sistema.

## Status

Aprovado

## Evidências

<img width="886" height="407" alt="image" src="https://github.com/user-attachments/assets/c761bf62-0368-43cf-bc0a-ae791fe5e308" />

<img width="886" height="405" alt="image" src="https://github.com/user-attachments/assets/48b3903e-f4a8-4cd6-b9cb-c28273927950" />


## Observações

O código ainda não realiza autenticação real. A própria implementação informa que a validação por API e banco será adicionada posteriormente.

# CT-004 — Login com campos obrigatórios vazios

Código do Teste: CT-004

Nome do Teste: Validar obrigatoriedade dos campos de login

Responsável: Marcus Oliver

Data do Teste: 19/08/2026

Versão do Sistema: 0.0.0

Módulo/Tela: Login

Tipo de Teste: Funcional / Validação

Prioridade: Alta

## Objetivo do Teste

Verificar se o sistema impede o envio do formulário de login quando os campos obrigatórios estão vazios.

## Pré-condições

Estar em uma das telas de login.

## Dados de Entrada

E-mail: vazio

Senha: vazia

## Passos para Execução

Abrir a tela de login.

Não preencher o campo de e-mail.

Não preencher o campo de senha.

Clicar em Entrar.

## Resultado Esperado

O navegador deve impedir o envio do formulário devido aos campos definidos como required.

## Resultado Obtido

Os campos de e-mail e senha possuem o atributo required.

## Status

Aprovado

## Evidências

<img width="886" height="406" alt="image" src="https://github.com/user-attachments/assets/3c3c09d1-3cd5-4305-8032-930e593a311a" />

<img width="886" height="404" alt="image" src="https://github.com/user-attachments/assets/ea3ebf8d-3b2e-4e76-bfd9-261cb8b525e7" />


## Observações

A validação é realizada pelo HTML, não por uma rotina própria do sistema.

# CT-005 — Visualização da senha

Código do Teste: CT-005

Nome do Teste: Validar exibição e ocultação da senha

Responsável: Marcus Oliver

Data do Teste: 19/08/2026

Versão do Sistema: 0.0.0

Módulo/Tela: Login

Tipo de Teste: Funcional / Interface

Prioridade: Média

## Objetivo do Teste

Verificar se o usuário consegue alternar entre senha oculta e senha visível.

## Pré-condições

Estar na tela de login.

## Dados de Entrada

Senha: 123456

## Passos para Execução

Acessar o login.

Informar uma senha.

Verificar que a senha está inicialmente ocultada.

Clicar no botão com o ícone de olho.

Verificar a senha.

Clicar novamente no botão.

## Resultado Esperado

A senha deve inicialmente ser exibida como campo password. Ao clicar no botão, deve passar para text. Ao clicar novamente, deve voltar para password.

## Resultado Obtido

O componente AuthLogin possui o estado showPassword e alterna o tipo do campo entre text e password.

## Status

Aprovado

## Evidências

<img width="886" height="406" alt="image" src="https://github.com/user-attachments/assets/50340761-3a64-442c-98b0-8ce1c1e38018" />

<img width="886" height="406" alt="image" src="https://github.com/user-attachments/assets/2293e767-4bae-4d7a-9d45-f7fa247bfd30" />


## Observações

A funcionalidade também possui aria-label para indicar a ação do botão.

# CT-009 — Alteração de tema

Código do Teste: CT-009

Nome do Teste: Validar alternância entre tema claro e escuro

Responsável: Marcus Oliver

Data do Teste: 19/08/2026

Versão do Sistema: 0.0.0

Módulo/Tela: Sistema / Tema

Tipo de Teste: Interface / Funcional

Prioridade: Média

## Objetivo do Teste

Verificar se o usuário consegue alternar entre os temas claro e escuro.

## Pré-condições

A aplicação deve estar carregada.

## Dados de Entrada

Clique no botão de tema.

## Passos para Execução

Abrir a aplicação.

Verificar o tema inicial.

Clicar no botão de tema.

Verificar a alteração visual.

Clicar novamente.

Verificar o retorno ao tema anterior.

## Resultado Esperado

O sistema deve alternar entre os temas claro e escuro.

## Resultado Obtido

O ThemeContext possui a função toggleTheme(), que alterna entre dark e light. O tema também é salvo no localStorage.

## Status

Aprovado

## Evidências

<img width="886" height="406" alt="image" src="https://github.com/user-attachments/assets/3a440d74-f83b-4bbe-8207-7d386025ec91" />

<img width="886" height="408" alt="image" src="https://github.com/user-attachments/assets/3088a73c-2567-4658-ba4b-07cef80b42b1" />


## Observações

O tema inicial é dark quando não existe preferência salva.

# CT-010 — Logout da empresa

Código do Teste: CT-010

Nome do Teste: Validar saída do painel empresarial

Responsável: Marcus Oliver

Data do Teste: 19/08/2026

Versão do Sistema: 0.0.0

Módulo/Tela: Dashboard da Empresa

Tipo de Teste: Funcional

Prioridade: Alta

## Objetivo do Teste

Verificar se a opção de saída do painel direciona o usuário para a página inicial.

## Pré-condições

Estar no /company-dashboard.

## Dados de Entrada

Clique no botão Sair.

## Passos para Execução

Acessar o dashboard da empresa.

Localizar o botão Sair.

Clicar no botão.

## Resultado Esperado

O usuário deve sair do painel e retornar para a página inicial.

## Resultado Obtido

A função handleLogout() executa navigate("/").

## Status

Aprovado

## Evidências

<img width="886" height="404" alt="image" src="https://github.com/user-attachments/assets/48d34ab3-2c84-4252-8651-6177452cd70d" />

<img width="886" height="405" alt="image" src="https://github.com/user-attachments/assets/4fe7bf4d-3236-42c9-93e1-0f013a047b2f" />


## Observações

O código possui um comentário indicando que posteriormente deverá ser realizada a limpeza da sessão/token.

# CT-014 — Validação do formato de e-mail

Código do Teste: CT-014

Nome do Teste: Validar preenchimento de e-mail inválido

Responsável: Marcus Oliver

Data do Teste: 19/08/2026

Versão do Sistema: 0.0.0

Módulo/Tela: Login / Cadastro / Recuperação de Senha

Tipo de Teste: Validação

Prioridade: Média

## Objetivo do Teste

Verificar se os campos de e-mail impedem o envio de valores que não estejam no formato esperado.

## Pré-condições

Estar em um formulário que contenha o campo de e-mail.

## Dados de Entrada

E-mail: email-invalido

## Passos para Execução

Abrir o formulário.

Informar email-invalido.

Preencher os demais campos obrigatórios.

Tentar enviar o formulário.

## Resultado Esperado

O navegador deve identificar que o valor informado não corresponde ao formato esperado para um endereço de e-mail.

## Resultado Obtido

Os campos são definidos com type="email".

## Status

Aprovado

## Evidências

<img width="886" height="409" alt="image" src="https://github.com/user-attachments/assets/ee4c5e02-47fb-40ab-9657-a60df94b0b66" />


## Observações

A validação é feita pelo mecanismo nativo do HTML.

# CT-015 — Persistência do tema

Código do Teste: CT-015

Nome do Teste: Validar persistência da preferência de tema

Responsável: Marcus Oliver

Data do Teste: 19/08/2026

Versão do Sistema: 0.0.0

Módulo/Tela: Sistema / Configuração de Tema

Tipo de Teste: Funcional

Prioridade: Média

## Objetivo do Teste

Verificar se a preferência de tema selecionada pelo usuário é armazenada no navegador.

## Pré-condições

A aplicação deve estar em execução.

## Dados de Entrada

Tema selecionado: claro.

## Passos para Execução

Abrir a aplicação.

Alterar o tema para claro.

Recarregar a página.

Verificar o tema apresentado.

## Resultado Esperado

O sistema deve manter a preferência selecionada após o recarregamento.

## Resultado Obtido

O ThemeContext recupera o valor através de localStorage.getItem("theme") e salva a alteração utilizando localStorage.setItem("theme", theme).

## Status

Aprovado

## Observações

A implementação utiliza o armazenamento local do navegador.

## Principais problemas encontrados no código

Além dos testes, a análise revelou alguns pontos importantes que devem ser registrados no trabalho:

1. A autenticação ainda não é real.
O login apenas executa console.log() e, no caso da empresa, redireciona diretamente para o dashboard. Não existe validação de usuário, senha, API ou banco de dados.

2. O cadastro ainda não é funcional.
O formulário existe e possui validações HTML, mas o handleSubmit() apenas registra uma mensagem no console.

3. A recuperação de senha ainda não está implementada.
O sistema possui a interface, mas não existe envio de código ou e-mail.

4. O dashboard profissional não possui rota.
O login tenta acessar /professional-dashboard, mas essa rota não está presente no main.jsx.

5. O dashboard do usuário também não possui rota.
O login tenta acessar /user-dashboard, mas essa rota não está cadastrada.

6. Vários links do dashboard empresarial apontam para rotas inexistentes.
Isso ocorre com Serviços, Agenda, Clientes, Avaliações e Perfil.

7. O login administrativo possui um link para /forgot-password, mas essa rota também não está cadastrada.

8. O logout da empresa funciona apenas como navegação.
O próprio código indica que a limpeza de sessão/token ainda será implementada.

## Resumo dos resultados

Considerando o comportamento implementado no código:

CT-001: Aprovado

CT-002: Aprovado

CT-003: Aprovado

CT-004: Aprovado

CT-005: Aprovado

CT-006: Reprovado

CT-007: Reprovado

CT-008: Reprovado

CT-009: Aprovado

CT-010: Aprovado

CT-011: Reprovado

CT-012: Reprovado

CT-013: Reprovado

CT-014: Aprovado

CT-015: Aprovado
