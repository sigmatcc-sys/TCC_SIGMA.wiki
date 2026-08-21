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

# CT-006 — Cadastro de usuário

Código do Teste: CT-006

Nome do Teste: Validar formulário de criação de conta

Responsável: Marcus Oliver

Data do Teste: 19/08/2026

Versão do Sistema: 0.0.0

Módulo/Tela: Cadastro

Tipo de Teste: Funcional

Prioridade: Alta

## Objetivo do Teste

Verificar se o formulário de cadastro apresenta os campos necessários para criação de uma conta.

## Pré-condições

Acessar a opção de cadastro de um dos perfis.

## Dados de Entrada

Nome: Usuário Teste

E-mail: usuario@email.com

Telefone: (16) 99999-9999

Senha: 123456

Confirmar senha: 123456

## Passos para Execução

Acessar a área do usuário.

Clicar em Criar conta.

Preencher nome.

Preencher e-mail.

Preencher telefone.

Preencher senha.

Preencher confirmação da senha.

Clicar em Criar Conta.

## Resultado Esperado

O formulário deve permitir o preenchimento dos dados obrigatórios e o envio do formulário.

## Resultado Obtido

Todos os campos possuem required e o formulário possui onSubmit={handleSubmit}.

Entretanto, o método handleSubmit() apenas executa um console.log, não realiza cadastro no banco nem direciona para outra tela.

## Status

Reprovado

## Evidências

<img width="886" height="401" alt="image" src="https://github.com/user-attachments/assets/c18289c0-94d7-4af3-8cd4-6cae9f704c33" />


## Observações

É necessário implementar a comunicação com o backend para que o cadastro seja efetivamente realizado.

# CT-007 — Recuperação de senha

Código do Teste: CT-007

Nome do Teste: Validar solicitação de recuperação de senha

Responsável: Marcus Oliver

Data do Teste: 19/08/2026

Versão do Sistema: 0.0.0

Módulo/Tela: Recuperação de Senha

Tipo de Teste: Funcional

Prioridade: Alta

## Objetivo do Teste

Verificar se o usuário consegue informar um e-mail para solicitar a recuperação da senha.

## Pré-condições

Estar na tela de recuperação de senha.

## Dados de Entrada

E-mail: usuario@email.com

## Passos para Execução

Acessar a tela de login.

Clicar em Esqueceu sua senha?

Informar o e-mail cadastrado.

Clicar em Enviar Código.

## Resultado Esperado

O sistema deve enviar um código ou instruções de recuperação para o e-mail informado.

## Resultado Obtido

O formulário é submetido e a função handleSubmit() apenas registra uma mensagem no console. Não existe implementação de envio de e-mail ou código.

## Status

Reprovado

## Evidências

<img width="886" height="404" alt="image" src="https://github.com/user-attachments/assets/b461ba7e-8348-48c2-a609-d088a1cf855d" />

<img width="886" height="406" alt="image" src="https://github.com/user-attachments/assets/fd3d676e-05eb-436e-9f68-9445d59b16a0" />


## Observações

A integração com backend para envio do código ainda não foi implementada.

# CT-008 — Login administrativo

Código do Teste: CT-008

Nome do Teste: Validar formulário de login administrativo

Responsável: Marcus Oliver

Data do Teste: 19/08/2026

Versão do Sistema: 0.0.0

Módulo/Tela: Painel Administrativo

Tipo de Teste: Funcional / Segurança

Prioridade: Crítica

## Objetivo do Teste

Verificar o funcionamento do formulário de autenticação da gestão.

## Pré-condições

A aplicação deve estar em execução.

## Dados de Entrada

E-mail: admin@email.com

Senha: 123456

Opção Lembrar de mim: marcada.

## Passos para Execução

Acessar a página inicial.

Selecionar Gestão.

Informar o e-mail.

Informar a senha.

Marcar Lembrar de mim.

Clicar em Entrar.

## Resultado Esperado

O sistema deveria validar as credenciais e permitir acesso ao painel administrativo.

## Resultado Obtido

O formulário executa handleLogin(), que apenas registra email, password e remember no console. Não existe autenticação nem redirecionamento para um painel administrativo.

## Status

Reprovado

## Evidências

<img width="886" height="407" alt="image" src="https://github.com/user-attachments/assets/1cf6bf5e-1d0e-48a8-9ad5-c5c529f070da" />

<img width="886" height="404" alt="image" src="https://github.com/user-attachments/assets/5e55a700-c680-4c19-8dc3-7e31d2ca746a" />


## Observações

A autenticação administrativa precisa ser implementada antes que essa funcionalidade possa ser considerada concluída.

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

# CT-011 — Acesso ao dashboard profissional

Código do Teste: CT-011

Nome do Teste: Validar redirecionamento do profissional após login

Responsável: Marcus Oliver

Data do Teste: 19/08/2026

Versão do Sistema: 0.0.0

Módulo/Tela: Login do Profissional

Tipo de Teste: Funcional / Navegação

Prioridade: Alta

## Objetivo do Teste

Verificar se o login do profissional direciona para o dashboard correspondente.

## Pré-condições

Estar no login do profissional.

## Dados de Entrada

E-mail: profissional@email.com

Senha: 123456

## Passos para Execução

Preencher o e-mail.

Preencher a senha.

Clicar em Entrar.

## Resultado Esperado

O sistema deve direcionar para o dashboard profissional.

## Resultado Obtido

O código executa:

navigate("/professional-dashboard").

Porém, não existe uma rota /professional-dashboard no main.jsx.

## Status

Reprovado

## Evidências

<img width="886" height="438" alt="image" src="https://github.com/user-attachments/assets/86fe2f90-1670-417f-b677-1e6e54434e88" />


## Observações

É necessário criar a página/rota /professional-dashboard ou alterar o redirecionamento para uma rota existente.

# CT-012 — Acesso ao dashboard do usuário

Código do Teste: CT-012

Nome do Teste: Validar redirecionamento do usuário após login

Responsável: Marcus Oliver

Data do Teste: 19/08/2026

Versão do Sistema: 0.0.0

Módulo/Tela: Login do Usuário

Tipo de Teste: Funcional / Navegação

Prioridade: Alta

## Objetivo do Teste

Verificar se o login do usuário direciona para seu dashboard.

## Pré-condições

Estar na tela de login do usuário.

## Dados de Entrada

E-mail: usuario@email.com

Senha: 123456

## Passos para Execução

Preencher o e-mail.

Preencher a senha.

Clicar em Entrar.

## Resultado Esperado

O usuário deveria ser direcionado ao dashboard do usuário.

## Resultado Obtido

O código executa navigate("/user-dashboard").

Entretanto, não existe uma rota /user-dashboard cadastrada no main.jsx.

## Status

Reprovado

## Evidências

<img width="886" height="438" alt="image" src="https://github.com/user-attachments/assets/d22bd425-6227-4aaa-8548-6486839b6978" />


## Observações

É necessário implementar a rota e a página do dashboard do usuário.

# CT-013 — Links do dashboard empresarial

Código do Teste: CT-013

Nome do Teste: Validar navegação do menu do dashboard empresarial

Responsável: Marcus Oliver

Data do Teste: 19/08/2026

Versão do Sistema: 0.0.0

Módulo/Tela: Dashboard da Empresa

Tipo de Teste: Funcional / Navegação

Prioridade: Alta

## Objetivo do Teste

Verificar se os itens do menu empresarial direcionam para páginas funcionais.

## Pré-condições

Estar no dashboard da empresa.

## Dados de Entrada

Cliques nas opções:

Serviços

Agenda

Clientes

Avaliações

Perfil

## Passos para Execução

Acessar o dashboard.

Clicar em Serviços.

Retornar ao dashboard.

Clicar em Agenda.

Repetir para Clientes, Avaliações e Perfil.

## Resultado Esperado

Cada opção deveria abrir sua respectiva funcionalidade.

## Resultado Obtido

O dashboard possui links para:

/company-services

/company-appointments

/company-clients

/company-reviews

/company-profile

Porém, essas rotas não estão cadastradas no main.jsx.

## Status

Reprovado

## Evidências

<img width="886" height="411" alt="image" src="https://github.com/user-attachments/assets/b30c4874-182e-4f14-9945-99b6c9ced3df" />

<img width="886" height="441" alt="image" src="https://github.com/user-attachments/assets/6d8d6a76-a04f-4679-b102-44493313e296" />

<img width="886" height="437" alt="image" src="https://github.com/user-attachments/assets/31cca844-5887-4975-be2c-825257d5fa28" />

<img width="886" height="437" alt="image" src="https://github.com/user-attachments/assets/84c12b76-ebc0-46f5-9f7d-a69419b966fd" />

<img width="886" height="437" alt="image" src="https://github.com/user-attachments/assets/d43426ee-ded2-4c1f-bb79-e9072e776b20" />

<img width="886" height="438" alt="image" src="https://github.com/user-attachments/assets/a97739fd-bc93-481c-a22d-2fcd20148a12" />


## Observações

O menu visual está implementado, mas as páginas correspondentes ainda não estão disponíveis nas rotas da aplicação.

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
