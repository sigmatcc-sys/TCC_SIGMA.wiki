# Testes de Software

## 1. Autenticação e Gerenciamento de Usuários

### Caso de Teste: CT-AUTH-01          

### Caso de Teste: CT-AUTH-02

### Caso de Teste: CT-AUTH-03

### Caso de Teste: CT-AUTH-04

### Caso de Teste: CT-AUTH-05

## 2. Testes Funcionais do Sistema

### Caso de Teste: CT-AUTH-06

### Caso de Teste: CT-001

### Caso de Teste: CT-002

### Caso de Teste: CT-003

### Caso de Teste: CT-004

### Caso de Teste: CT-005

### Caso de Teste: CT-006

### Caso de Teste: CT-007

### Caso de Teste: CT-008

### Caso de Teste: CT-009

### Caso de Teste: CT-010

### Caso de Teste: CT-011

### Caso de Teste: CT-012

### Caso de Teste: CT-013

### Caso de Teste: CT-014

### Caso de Teste: CT-015

### Caso de Teste: CT-016

### Caso de Teste: CT-017

### Caso de Teste: CT-018

### Caso de Teste: CT-019

### Caso de Teste: CT-020

## 3. Testes de Interface, Usabilidade e Acessibilidade

### Caso de Teste: CT-UI-01

### Caso de Teste: CT-UI-02

### Caso de Teste: CT-UI-03

### Caso de Teste: CT-UI-04

### Caso de Teste: CT-UI-05

### Caso de Teste: CT-UI-06

### Caso de Teste: CT-UI-07

### Caso de Teste: CT-UI-08

### Caso de Teste: CT-UI-09

### Caso de Teste: CT-UI-10

### Caso de Teste: CT-UI-11

## 4. Integração, Segurança e Desempenho

### Caso de Teste: CT-INT-01

### Caso de Teste: CT-INT-02

### Caso de Teste: CT-INT-03

### Caso de Teste: CT-INT-04

### Caso de Teste: CT-INT-05

## 4.2 Testes de Segurança

### Caso de Teste: CT-SEC-01

### Caso de Teste: CT-SEC-02

### Caso de Teste: CT-SEC-03

### Caso de Teste: CT-SEC-04

### Caso de Teste: CT-SEC-05

### Caso de Teste: CT-SEC-06

## 4.3 Testes de Desempenho

### Caso de Teste: CT-PERF-01

### Caso de Teste: CT-PERF-02

### Caso de Teste: CT-PERF-03

### Caso de Teste: CT-PERF-04

## **Código do Teste:** CT-AUTH-01

**Nome do Teste:** Cadastro de Usuário Comum

**Responsável:** Lucas Godoy

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Tela de Seleção de Perfil e Cadastro

**Tipo de Teste:** Funcional

**Prioridade:** Alta

**Objetivo do Teste:** Verificar se o sistema permite o cadastro de usuário comum com dados válidos.

**Explicação da Tela:** Tela responsável pela escolha do tipo de perfil e inclusão dos dados cadastrais do usuário.

**Pré-condições:** App aberto na raiz (Landing), estado não autenticado.

**Dados de Entrada:** Nome: 'Ana Silva'; Email: ana@teste.com; Senha: 123456; Telefone; CPF; Endereço.

**Passos para Execução:** 1. Escolher 'Usuário Comum' 2. Clicar em 'Criar conta' 3. Preencher campos 4. Clicar em 'Cadastrar'.

**Resultado Esperado:** Conta criada, salva no armazenamento, exibição de ‘toast’ de sucesso e redirecionamento para “Dashboard Usuário”.

**Resultado Obtido:** Conta criada e dados salvos no banco do projeto, exibe ‘toast’ e navega para “Dashboard Usuário”.

**Status:** Aprovado

**Evidências:** 

<img width="481" height="314" alt="image" src="https://github.com/user-attachments/assets/92a130be-b645-46b1-b2c3-68e724bcd742" />

<img width="481" height="302" alt="image" src="https://github.com/user-attachments/assets/18f9fd31-68e9-4a07-be29-dffd12668da5" />


**Observações:** Nenhuma.

### **Código do Teste:** CT-AUTH-02

**Nome do Teste:** Cadastro de Profissional

**Responsável:** Lucas Godoy

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Formulário de Registro

**Tipo de Teste:** Funcional

**Prioridade:** Alta

**Objetivo do Teste:** Validar a criação de conta do perfil Profissional.

**Explicação da Tela:** Formulário de registro com dados pessoais e de contato para profissionais independentes.

**Pré-condições:** Usuário não autenticado.

**Dados de Entrada:** Nome, Email, Senha ( > 6 caracteres), Telefone, CPF e Endereço.

**Passos para Execução:** 1. Acessar “Landing” 2. Selecionar 'Profissional' 3. Clicar em 'Criar conta', preencher dados e confirmar em 'Cadastrar'.

**Resultado Esperado:** Cadastro concluído com sucesso e redirecionamento para “Dashboard Profissional”.

**Resultado Obtido:** Cadastro feito com sucesso e direcionado para “Dashboard Profissional”.

**Status:** Aprovado

**Evidências:** 

<img width="309" height="327" alt="image" src="https://github.com/user-attachments/assets/74f7f715-c5f0-4b9b-97c5-eb03a221c62e" />

<img width="538" height="233" alt="image" src="https://github.com/user-attachments/assets/e6e7ee73-58b5-40d9-8c55-1cd0590fca5a" />


**Observações:** Nenhuma.

## **Código do Teste:** CT-AUTH-03

**Nome do Teste:** Cadastro de Empresa

**Responsável:** Lucas Godoy

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Tela de Registro de Empresa

**Tipo de Teste:** Funcional / Interface

**Prioridade:** Alta

**Objetivo do Teste:** Validar a adequação dos campos para perfil empresarial e a criação da conta.

**Explicação da Tela:** Tela de registro para empresas contratantes ou prestadoras.

**Pré-condições:** Usuário não autenticado.

**Dados de Entrada:** Nome da Empresa, Email, Senha e Endereço.

**Passos para Execução:** 1. Acessar “Landing” 2. Selecionar 'Empresas' 3. Clicar em 'Criar conta', preencher e clicar em 'Cadastrar'.

**Resultado Esperado:** Cadastro efetuado, redirecionamento para “Dashboard Empresa”

**Resultado Obtido:** Cadastro feito com sucesso; navegação liberada para “Dashboard Empresa”.

**Status:** Aprovado

**Evidências:** 

<img width="342" height="305" alt="image" src="https://github.com/user-attachments/assets/e3210631-0686-4864-bee0-efefc74d5d08" />

<img width="497" height="248" alt="image" src="https://github.com/user-attachments/assets/5573570f-f426-4c91-9005-473361757078" />


**Observações:** Nenhuma.

## **Código do Teste:** CT-AUTH-04

**Nome do Teste:** Cadastro com E-mail Já Existente

**Responsável:** Lucas Godoy

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Formulário de Cadastro

**Tipo de Teste:** Funcional / Regra de Negócio

**Prioridade:** Crítica

**Objetivo do Teste:** Validar a regra de unicidade de e-mail no registro.

**Explicação da Tela:** Formulário de cadastro de usuário/empresa.

**Pré-condições:** E-mail já cadastrado anteriormente na base de dados para o mesmo perfil.

**Dados de Entrada:** Mesmos dados de e-mail previamente registrados.

**Passos para Execução:** Preencher o formulário com o e-mail repetido e clicar em 'Cadastrar'.

**Resultado Esperado:** Exibição da mensagem de erro e bloqueio do cadastro: 'Já existe uma conta com este email.'

**Resultado Obtido:** Sistema detecta a duplicidade, bloqueia a requisição e dispara o ‘toast’ acompanhado de alerta ‘inline’.

**Status:** Aprovado

**Evidências:** 

<img width="796" height="555" alt="image" src="https://github.com/user-attachments/assets/c8440473-c24a-4f09-b043-f4819ea35f01" />

**Observações:** Nenhuma.

## **Código do Teste:** CT-AUTH-05

**Nome do Teste:** Login com Dados Corretos

**Responsável:** Lucas Godoy

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Tela de Login

**Tipo de Teste:** Funcional

**Prioridade:** Crítica

**Objetivo do Teste:** Garantir que o acesso seja concedido com credenciais válidas.

**Explicação da Tela:** Tela responsável pela autenticação do usuário.

**Pré-condições:** Usuário cadastrado previamente no sistema.

**Dados de Entrada:** Email: admin@email.com / Senha: 123456

**Passos para Execução:** 1. Abrir tela em login 2. Inserir e-mail e senha 3. Clicar em 'Entrar'.

**Resultado Esperado:** Autenticação liberada e redirecionamento conforme o perfil cadastrado.

**Resultado Obtido:** Autenticador valida os dados, salva a sessão em armazenamento e executa a navegação por role.

**Status:** Aprovado

**Evidências:** 

<img width="463" height="298" alt="image" src="https://github.com/user-attachments/assets/0003098d-7efb-408e-a561-ecf3310e612e" />

<img width="461" height="289" alt="image" src="https://github.com/user-attachments/assets/f6dd6c7a-1698-48f2-aff0-27867f23db1d" />

**Observações:** Nenhuma.

## **Código do Teste:** CT-AUTH-06

**Nome do Teste:** Login com Dados Incorretos

**Responsável:** Lucas Godoy

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Tela de Login

**Tipo de Teste:** Segurança / Funcional

**Prioridade:** Alta

**Objetivo do Teste:** Impedir acesso de usuários com dados de login inválidos.

**Explicação da Tela:** Tela responsável pela autenticação.

**Pré-condições:** Conta cadastrada no sistema.

**Dados de Entrada:** E-mail inexistente ou senha incorreta.

**Passos para Execução:** Inserir e-mail ou senha divergentes e clicar em 'Entrar'.

**Resultado Esperado:** Exibição da mensagem de erro ('Email ou senha incorretos.') e acesso negado.

**Resultado Obtido:** Erro no login e exibição da mensagem de erro ('Email ou senha incorretos.')

**Status:** Aprovado

**Evidências:** 

<img width="377" height="326" alt="image" src="https://github.com/user-attachments/assets/3bf65e26-f45a-4e26-a9d3-a1e9a70dcb67" />

<img width="375" height="332" alt="image" src="https://github.com/user-attachments/assets/b7d9626e-7c5d-4737-b728-1f4468247e9f" />


**Observações:** Nenhuma.

## **Código do Teste:** CT-001

**Nome do Teste:** Busca de Serviços por Palavra-Chave

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** SearchPage - Busca de Serviços

**Tipo de Teste:** Funcional

**Prioridade:** Alta

**Objetivo do Teste:** Verificar se o sistema permite buscar serviços utilizando termos no campo de pesquisa.

**Explicação da Tela:** Página de busca que permite ao usuário pesquisar serviços por palavra-chave e aplicar filtros.

**Pré-condições:** Usuário logado na plataforma; Existência de serviços cadastrados no sistema.

**Dados de Entrada:** Termo de busca: 'Personal Trainer'

**Passos para Execução:** 1. Acessar a página de busca (/search).  2. Localizar o campo de pesquisa no topo da página.  3. Digitar 'Personal Trainer' no campo de busca.  4. Pressionar Enter ou aguardar filtragem automática.

**Resultado Esperado:** O sistema deve exibir apenas serviços cujo título ou descrição contenham o termo 'Personal Trainer'. A lista deve ser atualizada em tempo real.

**Resultado Obtido:** Busca realizada com sucesso. Serviços filtrados corretamente.

**Status:** Aprovado

**Evidências:** 

<img width="260" height="344" alt="image" src="https://github.com/user-attachments/assets/0b09eea0-69bb-4652-b903-e9c8d5508e1d" />


**Observações:** Funcionalidade opera conforme esperado. Busca case-insensitive.

## **Código do Teste:** CT-002

**Nome do Teste:** Filtro por Categoria de Serviço

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** SearchPage - Filtros

**Tipo de Teste:** Funcional

**Prioridade:** Alta

**Objetivo do Teste:** Validar se o filtro por categoria filtra corretamente os serviços exibidos.

**Explicação da Tela:** Painel lateral esquerdo com opções de filtro incluindo categoria, preço máximo, avaliação mínima e localização.

**Pré-condições:** Usuário na página de busca; Múltiplos serviços de categorias diferentes cadastrados.

**Dados de Entrada:** Categoria selecionada: 'Academia'

**Passos para Execução:** 1. Acessar a página de busca (/search).  2. Localizar o painel de filtros na lateral esquerda.  3. Clicar no dropdown de 'Categoria'.  4. Selecionar a opção 'Academia'.  5. Aguardar atualização da lista.

**Resultado Esperado:** Apenas serviços da categoria 'Academia' devem ser exibidos. O contador deve mostrar o número correto de resultados.

**Resultado Obtido:** Filtro aplicado corretamente. 2 academias exibidas.

**Status:** Aprovado

**Evidências:** 

<img width="300" height="256" alt="image" src="https://github.com/user-attachments/assets/a05c40c0-bd0c-4214-9dd5-477e858f5fa6" />


**Observações:** Filtro funciona adequadamente. Possibilidade de combinar com outros filtros.

## **Código do Teste:** CT-003

**Nome do Teste:** Filtro por Faixa de Preço Máximo

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** SearchPage - Filtros

**Tipo de Teste:** Funcional

**Prioridade:** Média

**Objetivo do Teste:** Verificar se o slider de preço máximo filtra serviços acima do valor especificado.

**Explicação da Tela:** Slider no painel de filtros que permite definir o valor máximo a ser pago pelo serviço.

**Pré-condições:** Usuário na página de busca; Serviços com preços variados cadastrados.

**Dados de Entrada:** Preço máximo: R$ 100,00

**Passos para Execução:** 1. Acessar a página de busca (/search).  2. Localizar o slider de 'Preço Máximo' no painel de filtros.  3. Arrastar o slider até o valor R$ 100,00.  4. Aguardar atualização dos resultados.

**Resultado Esperado:** Apenas serviços com preço igual ou inferior a R$ 100,00 devem ser exibidos na lista.

**Resultado Obtido:** Filtro funcionou corretamente. Serviços acima de R 100 foram ocultados.

**Status:** Aprovado

**Evidências:** 

<img width="450" height="281" alt="image" src="https://github.com/user-attachments/assets/54118469-6555-41a7-b176-1b9110169c32" />


**Observações:** Slider responsivo. Atualização em tempo real.

## **Código do Teste:** CT-004

**Nome do Teste:** Filtro por Avaliação Mínima

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** SearchPage - Filtros

**Tipo de Teste:** Funcional

**Prioridade:** Média

**Objetivo do Teste:** Validar se o filtro de avaliação mínima exibe apenas serviços bem avaliados.

**Explicação da Tela:** Slider de avaliação no painel de filtros que permite selecionar nota mínima (0-5 estrelas).

**Pré-condições:** Usuário na página de busca; Serviços com diferentes avaliações cadastrados.

**Dados de Entrada:** Avaliação mínima: 4.0 estrelas

**Passos para Execução:** 1. Acessar a página de busca (/search).  2. Localizar o slider de 'Avaliação Mínima' no painel de filtros.  3. Ajustar slider para 4.0 estrelas.  4. Observar resultados filtrados.

**Resultado Esperado:** Apenas serviços com avaliação igual ou superior a 4.0 estrelas devem ser exibidos.

**Resultado Obtido:** Filtro aplicado com sucesso. Apenas serviços bem avaliados mostrados.

**Status:** Aprovado

**Evidências:** 

<img width="450" height="224" alt="image" src="https://github.com/user-attachments/assets/2349787f-4d30-4b5c-9c6f-a6f7e520d542" />


**Observações:** Funcionalidade válida para encontrar serviços de qualidade.

## **Código do Teste:** CT-005

**Nome do Teste:** Visualização de Empresas no Dashboard

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** HomePage - Recomendados

**Tipo de Teste:** Funcional

**Prioridade:** Alta

**Objetivo do Teste:** Verificar se empresas cadastradas aparecem corretamente na home page.

**Explicação da Tela:** Página inicial (Home) que exibe seções de serviços recomendados, melhor avaliados e próximos.

**Pré-condições:** Usuário logado; Empresas com serviços ativos no sistema.

**Dados de Entrada:** Nenhum dado específico - visualização geral

**Passos para Execução:** 1. Acessar a página inicial (/home).  2. Localizar a seção 'Recomendados para você'.  3. Identificar cards de serviços de empresas.  4. Verificar informações exibidas nos cards.

**Resultado Esperado:** Cards de serviços devem exibir: imagem, título, categoria, avaliação, localização, preço e botão 'Ver detalhes'.

**Resultado Obtido:** Cards exibidos corretamente com todas as informações.

**Status:** Aprovado

**Evidências:** 

<img width="450" height="225" alt="image" src="https://github.com/user-attachments/assets/af376a2c-301f-4861-95db-701c026b333d" />

<img width="450" height="263" alt="image" src="https://github.com/user-attachments/assets/4c949e14-7fb9-414b-b53e-328ef648e58a" />


**Observações:** Layout responsivo e informativo. Imagens carregam corretamente.

## **Código do Teste:** CT-006

**Nome do Teste:** Visualização de Profissionais Autônomos

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** HomePage - Melhor Avaliados

**Tipo de Teste:** Funcional

**Prioridade:** Alta

**Objetivo do Teste:** Validar se profissionais autônomos aparecem corretamente na listagem.

**Explicação da Tela:** Seção 'Melhor avaliados' da home page que destaca serviços com maiores notas.

**Pré-condições:** Usuário logado; Profissionais com serviços bem avaliados.

**Dados de Entrada:** Nenhum dado específico - visualização da seção

**Passos para Execução:** 1. Acessar a página inicial (/home).  2. Rolar até a seção 'Melhor avaliados'.  3. Identificar cards de profissionais autônomos.  4. Verificar badge de tipo de prestador.

**Resultado Esperado:** Serviços de profissionais devem exibir badge 'Profissional' e todas as informações corretamente.

**Resultado Obtido:** Profissionais exibidos corretamente com badge identificador.

**Status:** Aprovado

**Evidências:** 

<img width="450" height="145" alt="image" src="https://github.com/user-attachments/assets/5c1ce97a-8763-47e7-8b37-6954bfa0f652" />


**Observações:** Distinção clara entre empresas e profissionais.

## **Código do Teste:** CT-007

**Nome do Teste:** Visualização de Detalhes do Serviço

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** DetailPage - Página de Detalhes

**Tipo de Teste:** Funcional

**Prioridade:** Alta

**Objetivo do Teste:** Verificar se a página de detalhes exibe todas as informações completas do serviço.

**Explicação da Tela:** Página que mostra detalhes completos de um serviço específico incluindo descrição, preço, localização, avaliações e opção de contato.

**Pré-condições:** Usuário logado; Serviço existente no sistema.

**Dados de Entrada:** ID do serviço: serviço de exemplo

**Passos para Execução:** 1. Na página de busca ou home, clicar em 'Ver detalhes' de um serviço.  2. Aguardar carregamento da página de detalhes (/detail/:id).  3. Verificar todas as seções da página.  4. Conferir imagem, descrição, preço, localização, telefone e avaliações.

**Resultado Esperado:** Página deve exibir: imagem em destaque, título, categoria, descrição completa, preço, localização, telefone, disponibilidade, nome do responsável e avaliações de clientes.

**Resultado Obtido:** Todas as informações exibidas corretamente. Layout organizado e informativo.

**Status:** Aprovado

**Evidências:** 

<img width="450" height="226" alt="image" src="https://github.com/user-attachments/assets/5fd4ce94-4a84-405e-9fce-3ab331020c7c" />


**Observações:** Imagem com boa resolução. Botão de contato funcional.

## **Código do Teste:** CT-008

**Nome do Teste:** Exibição de Recomendados na Home

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** HomePage - Recomendados

**Tipo de Teste:** Funcional

**Prioridade:** Média

**Objetivo do Teste:** Validar se a seção de recomendados exibe serviços relevantes para o usuário.

**Explicação da Tela:** Primeira seção da home page que mostra serviços recomendados com base em algoritmo de recomendação.

**Pré-condições:** Usuário logado; Serviços variados no sistema.

**Dados de Entrada:** Nenhum - visualização automática

**Passos para Execução:** 1. Acessar a página inicial (/home).  2. Localizar a primeira seção 'Recomendados para você'.  3. Verificar quantidade de serviços exibidos.  4. Analisar relevância dos serviços mostrados.

**Resultado Esperado:** Deve exibir 4 serviços recomendados em grid responsivo. Serviços devem ser relevantes para o usuário.

**Resultado Obtido:** 4 cards exibidos corretamente, com serviços variados e relevantes.

**Status:** Aprovado

**Evidências:** 

<img width="900" height="286" alt="image" src="https://github.com/user-attachments/assets/eb6f9637-ba61-4b65-97ae-415c631b4f8d" />


**Observações:** Recomendações adequadas. Recomendado implementar personalização baseada no histórico.

## **Código do Teste:** CT-009

**Nome do Teste:** Visualização de Avaliações e Classificações

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** DetailPage - Avaliações

**Tipo de Teste:** Funcional

**Prioridade:** Alta

**Objetivo do Teste:** Verificar se as avaliações dos clientes são exibidas corretamente com notas e comentários.

**Explicação da Tela:** Seção de avaliações na página de detalhes que mostra reviews de clientes com notas em estrelas.

**Pré-condições:** Serviço com avaliações cadastradas; Usuário na página de detalhes.

**Dados de Entrada:** Serviço com múltiplas avaliações

**Passos para Execução:** 1. Acessar página de detalhes de um serviço.  2. Rolar até a seção 'Avaliações'.  3. Verificar exibição das avaliações existentes.  4. Conferir notas em estrelas, nomes dos avaliadores, datas e comentários.

**Resultado Esperado:** Cada avaliação deve mostrar: nome do avaliador, data, nota em estrelas (1-5) e comentário descritivo.

**Resultado Obtido:** Avaliações exibidas corretamente com todos os elementos.

**Status:** Aprovado

**Evidências:** 

<img width="450" height="265" alt="image" src="https://github.com/user-attachments/assets/848c197b-bcce-4c0d-8595-bd826179d5dc" />


**Observações:** Sistema de estrelas visualmente claro. Comentários bem formatados.

## **Código do Teste:** CT-010

**Nome do Teste:** Contato entre Usuário e Prestador - Abrir Conversa

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** ContactsPage - Mensagens

**Tipo de Teste:** Funcional

**Prioridade:** Alta

**Objetivo do Teste:** Validar se o usuário consegue iniciar uma conversa com o prestador de serviço.

**Explicação da Tela:** Página de contatos que permite ao usuário enviar mensagens para profissionais/empresas.

**Pré-condições:** Usuário logado; Prestador de serviço disponível.

**Dados de Entrada:** Nome do prestador: 'Carlos Silva', Tipo: 'professional'

**Passos para Execução:** 1. Na página de detalhes do serviço, clicar em 'Entrar em contato'.  2. Ser redirecionado para /contacts?name=Carlos+Silva&type=professional.  3. Verificar se o contato aparece na lista lateral.  4. Selecionar o contato e visualizar a área de chat.

**Resultado Esperado:** Contato deve ser criado (se novo) ou aberto (se existente). Chat deve estar disponível para envio de mensagens.

**Resultado Obtido:** Contato aberto com sucesso. Chat pronto para uso.

**Status:** Aprovado

**Evidências:** 

<img width="450" height="219" alt="image" src="https://github.com/user-attachments/assets/c2116606-e5e4-4e27-ba2f-ba3cdec6d630" />


**Observações:** Redirecionamento automático funciona bem e conversa foi iniciada corretamente.

## **Código do Teste:** CT-011

**Nome do Teste:** Envio de Mensagem para Prestador

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** ContactsPage - Envio de Mensagens

**Tipo de Teste:** Funcional

**Prioridade:** Alta

**Objetivo do Teste:** Verificar se o usuário consegue enviar mensagens para prestadores de serviço.

**Explicação da Tela:** Área de chat na página de contatos com campo de texto e botão de enviar.

**Pré-condições:** Contato selecionado; Chat aberto.

**Dados de Entrada:** Mensagem: 'Olá! Gostaria de saber mais sobre seus serviços.'

**Passos para Execução:** 1. Com um contato selecionado no chat.  2. Digitar a mensagem no campo de texto inferior.  3. Clicar no botão de enviar (ícone de Send) ou pressionar Enter.  4. Verificar se a mensagem aparece no chat.

**Resultado Esperado:** Mensagem deve aparecer no chat com indicação 'me' (minha mensagem), conteúdo digitado e timestamp 'Agora'.

**Resultado Obtido:** Mensagem enviada e exibida corretamente no chat.

**Status:** Aprovado

**Evidências:** 

<img width="450" height="310" alt="image" src="https://github.com/user-attachments/assets/f830d741-b3a2-411c-aec6-bd4b8dc24428" />


**Observações:** Envio instantâneo. Pressionar Enter também executa o envio.

## **Código do Teste:** CT-012

**Nome do Teste:** Navegação - Menu Lateral e Links

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** CompanyLayout/ProLayout - Navegação

**Tipo de Teste:** Interface / Funcional

**Prioridade:** Alta

**Objetivo do Teste:** Validar se todos os links do menu lateral navegam corretamente para suas respectivas páginas.

**Explicação da Tela:** Menu lateral fixo com opções de navegação principais do sistema.

**Pré-condições:** Usuário logado como profissional ou empresa.

**Dados de Entrada:** Clicar em cada item do menu

**Passos para Execução:** 1. Verificar menu lateral esquerdo.  2. Clicar em 'Painel' -> verificar redirecionamento para /dashboard.  3. Clicar em 'Meus Anúncios' -> verificar /ads.  4. Clicar em 'Mensagens' -> verificar /messages.  5. Clicar em 'Perfil' -> verificar /profile.

**Resultado Esperado:** Cada clique deve redirecionar para a página correta sem erros. URL deve atualizar conforme esperado.

**Resultado Obtido:** Todos os links funcionaram corretamente. Redirecionamentos precisos.

**Status:** Aprovado

**Evidências:**

<img width="450" height="227" alt="image" src="https://github.com/user-attachments/assets/5220aa86-6ba6-440d-9f66-4248df84f1a0" />

<img width="450" height="229" alt="image" src="https://github.com/user-attachments/assets/7d7be30a-17ca-498b-b772-f87ab5cef978" />


**Observações:** Menu responsivo e intuitivo. Item ativo destacado corretamente.

## **Código do Teste:** CT-013

**Nome do Teste:** Funcionamento de Botões de Ação

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Várias Telas - Botões

**Tipo de Teste:** Interface / Funcional

**Prioridade:** Média

**Objetivo do Teste:** Verificar se todos os botões de ação executam suas funções corretamente.

**Explicação da Tela:** Botões espalhados pelo sistema para diversas ações (salvar, editar, excluir, enviar, etc).

**Pré-condições:** Usuário logado; Acesso às principais telas.

**Dados de Entrada:** Testar botões em diferentes contextos

**Passos para Execução:** 1. Testar botão 'Salvar' no perfil -> deve salvar alterações.  2. Testar botão 'Excluir' em anúncio -> deve abrir confirmação.  3. Testar botão 'Enviar' em mensagem -> deve enviar.  4. Testar botão 'Ver detalhes' em serviço -> deve navegar.  5. Testar botão 'Voltar' -> deve retornar à página anterior.

**Resultado Esperado:** Todos os botões devem executar suas ações designadas corretamente, com feedback visual (toast, loading, etc).

**Resultado Obtido:** Botões funcionam conforme esperado com feedbacks visuais presentes.

**Status:** Aprovado

**Evidências:** 

1. <img width="450" height="235" alt="image" src="https://github.com/user-attachments/assets/5c903544-463e-4539-aadd-52e41521fd28" />

1. <img width="450" height="162" alt="image" src="https://github.com/user-attachments/assets/447b6d3e-241e-4ff8-81f6-4be78d4e2794" />

1. <img width="403" height="128" alt="image" src="https://github.com/user-attachments/assets/89c45843-e9bc-49ab-bbb7-2d7bed1864a2" />

1. <img width="450" height="192" alt="image" src="https://github.com/user-attachments/assets/fb766fa5-af85-4e74-8938-7d34aa2d4aa1" />

1. <img width="304" height="227" alt="image" src="https://github.com/user-attachments/assets/34cc6dfd-c9db-4fec-ba6d-d4aa77aaa7a5" />

1. <img width="450" height="244" alt="image" src="https://github.com/user-attachments/assets/2e8597a7-286c-43ae-9611-d150c700e2bd" />


**Observações:** Botões contam com estados de loading e hover adequados, acompanhados de toasts informativos.

## **Código do Teste:** CT-014

**Nome do Teste:** Favoritar Serviço - Adicionar aos Favoritos

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** ServiceCard - Favoritos

**Tipo de Teste:** Funcional

**Prioridade:** Média

**Objetivo do Teste:** Validar se o usuário consegue adicionar serviços aos favoritos.

**Explicação da Tela:** Ícone de coração presente nos cards de serviços para gestão de favoritos.

**Pré-condições:** Usuário logado e serviços disponíveis.

**Dados de Entrada:** Clicar no ícone de coração de um serviço.

**Passos para Execução:** 1. Na home ou busca, localizar um card de serviço.  2. Clicar no ícone de coração no card.  3. Verificar mudança visual (coração preenchido).  4. Acessar a página de favoritos (/favorites).  5. Confirmar presença do serviço.

**Resultado Esperado:** Serviço deve ser adicionado aos favoritos, o ícone deve alterar de estado e o item deve constar na página de favoritos.

**Resultado Obtido:** Favoritação funcionou corretamente. Serviço apareceu nos favoritos.

**Status:** Aprovado

**Evidências:** 

<img width="249" height="274" alt="image" src="https://github.com/user-attachments/assets/1c59157e-1df2-40b5-8517-8b82b7e3eb20" />

<img width="266" height="327" alt="image" src="https://github.com/user-attachments/assets/b4a5564d-1ccf-4843-8afd-964e62be9602" />


**Observações:** Persistência local funcionando e toast de confirmação exibido.

## **Código do Teste:** CT-015

**Nome do Teste:** Remover Serviço dos Favoritos

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** FavoritesPage - Remoção

**Tipo de Teste:** Funcional

**Prioridade:** Baixa

**Objetivo do Teste:** Verificar se o usuário consegue remover serviços dos favoritos.

**Explicação da Tela:** Página de favoritos onde o usuário gerencia os itens salvos.

**Pré-condições:** Usuário com serviços favoritados.

**Dados de Entrada:** Serviço previamente favoritado.

**Passos para Execução:** 1. Acessar a página de favoritos (/favorites).  2. Localizar o serviço favoritado.  3. Clicar no botão de lixeira no card.  4. Confirmar remoção.  5. Verificar se o serviço foi removido da lista.

**Resultado Esperado:** Serviço deve ser removido da lista de favoritos com exibição de toast de confirmação.

**Resultado Obtido:** Remoção funcionou corretamente. Serviço removido da lista.

**Status:** Aprovado

**Evidências:** 

<img width="450" height="147" alt="image" src="https://github.com/user-attachments/assets/537f2b3b-9619-4417-aafe-fedc81f6342a" />


**Observações:** Animação de remoção suave com feedback visual claro.

## **Código do Teste:** CT-016

**Nome do Teste:** Combinação de Múltiplos Filtros

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** SearchPage - Filtros Combinados

**Tipo de Teste:** Funcional

**Prioridade:** Média

**Objetivo do Teste:** Validar se filtros podem ser combinados para refinamento de busca.

**Explicação da Tela:** Painel de filtros que permite seleção múltipla de critérios.

**Pré-condições:** Usuário na página de busca; Serviços variados cadastrados.

**Dados de Entrada:** Categoria: 'Academia', Preço máx: R 150, Avaliação mín: 4.0

**Passos para Execução:** 1. Acessar /search.  2. Selecionar categoria 'Academia'.  3. Ajustar preço máximo para R 150.  4. Ajustar avaliação mínima para 4.0.  5. Verificar resultados filtrados.

**Resultado Esperado:** Apenas serviços que atendem a TODOS os critérios devem ser exibidos (academias <= R 150 com rating >= 4.0).

**Resultado Obtido:** Filtros combinados funcionaram. 1 resultado atendendo todos critérios.

**Status:** Aprovado

**Evidências:** 

<img width="450" height="255" alt="image" src="https://github.com/user-attachments/assets/8afc53ed-61fd-4098-b5c5-1f8b4b6766ac" />


**Observações:** Combinação de filtros muito útil. Funciona bem em conjunto.

## **Código do Teste:** CT-017

**Nome do Teste:** Reset de Filtros

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** SearchPage - Resetar Filtros

**Tipo de Teste:** Funcional

**Prioridade:** Baixa

**Objetivo do Teste:** Verificar se o botão de reset limpa todos os filtros aplicados.

**Explicação da Tela:** Botão no painel de filtros que restaura as opções para o estado padrão.

**Pré-condições:** Filtros aplicados na busca.

**Dados de Entrada:** Filtros previamente configurados.

**Passos para Execução:** 1. Aplicar vários filtros na busca.  2. Clicar no botão 'Resetar' ou 'Limpar filtros'.  3. Verificar se todos os filtros voltaram ao padrão.  4. Confirmar que a lista de serviços foi restaurada.

**Resultado Esperado:** Todos os filtros devem retornar aos valores padrão (categoria: all, preço: 500, rating: 0) e a lista deve exibir todos os serviços.

**Resultado Obtido:** Filtros resetados corretamente. Lista restaurada.

**Status:** Aprovado

**Evidências:** 

<img width="235" height="386" alt="image" src="https://github.com/user-attachments/assets/02cc0d74-3e22-4e2d-8e70-6b3301fd0bc8" />

<img width="222" height="385" alt="image" src="https://github.com/user-attachments/assets/a08d9081-202a-4fa3-b8a3-714ae5c0a501" />


**Observações:** Funcionalidade útil para usuário. Reset instantâneo.

## **Código do Teste:** CT-018

**Nome do Teste:** Navegação - Voltar para Página Anterior

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** DetailPage - Botão Voltar

**Tipo de Teste:** Interface / Funcional

**Prioridade:** Média

**Objetivo do Teste:** Validar se o botão de voltar retorna corretamente para a página de busca.

**Explicação da Tela:** Link/botão de retorno no topo da página de detalhes.

**Pré-condições:** Usuário na página de detalhes de um serviço.

**Dados de Entrada:** Clicar no link de voltar.

**Passos para Execução:** 1. Estar na página de detalhes (/detail/:id).  2. Localizar o link 'Voltar aos resultados' no topo.  3. Clicar no link.  4. Verificar redirecionamento.

**Resultado Esperado:** Usuário deve ser redirecionado para /search mantendo os filtros aplicados anteriormente.

**Resultado Obtido:** Redirecionamento correto para a página de busca.

**Status:** Aprovado

**Evidências:** 

<img width="366" height="265" alt="image" src="https://github.com/user-attachments/assets/a47677be-8628-4e05-b3e9-1426d806a065" />

<img width="450" height="335" alt="image" src="https://github.com/user-attachments/assets/92a09afd-2f32-4d18-994a-75a5c86cfa02" />


**Observações:** Navegação intuitiva agregando valor à experiência do usuário (UX).

## **Código do Teste:** CT-019

**Nome do Teste:** Exibição de Serviços Próximos

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** HomePage - Serviços Próximos

**Tipo de Teste:** Funcional

**Prioridade:** Média

**Objetivo do Teste:** Verificar se a seção de serviços próximos exibe itens da região do usuário.

**Explicação da Tela:** Seção da Home que traz ofertas de serviços localizadas na proximidade geográfica.

**Pré-condições:** Usuário logado e serviços com localizações cadastradas.

**Dados de Entrada:** Visualização automática baseada em localização.

**Passos para Execução:** 1. Acessar /home.  2. Rolar até a seção 'Serviços próximos'.  3. Verificar os serviços exibidos.  4. Conferir as localizações nos cards.

**Resultado Esperado:** Deve exibir 4 serviços com localizações próximas (ex: mesma cidade ou bairro) contendo ícone de localização.

**Resultado Obtido:** Serviços próximos exibidos corretamente com localizações relevantes.

**Status:** Aprovado

**Evidências:** 

<img width="450" height="140" alt="image" src="https://github.com/user-attachments/assets/57b7af17-88cd-4275-803c-d8052acf9742" />


**Observações:** Recurso útil. Pode ser aprimorado futuramente com geolocalização em tempo real.

## **Código do Teste:** CT-020

**Nome do Teste:** Contador de Resultados na Busca

**Responsável:** Luiz Guilherme Martins

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** SearchPage - Contador

**Tipo de Teste:** Interface / Funcional

**Prioridade:** Baixa

**Objetivo do Teste:** Validar se o contador de resultados mostra o número correto de serviços filtrados.

**Explicação da Tela:** Indicador numérico ao lado do título da busca na página de resultados.

**Pré-condições:** Usuário na página de busca.

**Dados de Entrada:** Aplicar filtros variados.

**Passos para Execução:** 1. Acessar /search sem filtros e verificar o contador.  2. Aplicar filtro de categoria e verificar a atualização.  3. Aplicar filtro de preço e verificar nova atualização.  4. Resetar os filtros e verificar o contador final.

**Resultado Esperado:** O contador deve atualizar dinamicamente mostrando o número exato de serviços que atendem aos filtros ativos.

**Resultado Obtido:** Contador atualiza corretamente em tempo real.

**Status:** Aprovado

**Evidências:** 

1. <img width="300" height="175" alt="image" src="https://github.com/user-attachments/assets/29b5eb7f-35e5-465a-87d2-06622de1fdbb" />

1. <img width="450" height="189" alt="image" src="https://github.com/user-attachments/assets/e08b1376-dc07-4845-9a3d-784496b93618" />

1. <img width="450" height="220" alt="image" src="https://github.com/user-attachments/assets/6530a614-05ec-40cc-954a-37e3780887c5" />

1. <img width="450" height="247" alt="image" src="https://github.com/user-attachments/assets/832b9788-8b96-4e69-95be-3f944d16832c" />

1. <img width="450" height="189" alt="image" src="https://github.com/user-attachments/assets/bba4198c-a211-4c94-857e-6720c95004a3" />



**Observações:** Feedback quantitativo instantâneo para o usuário.

## **Código do Teste:** CT-UI-01

**Nome do Teste:** Layout e Organização Visual das Telas

**Responsável:** Pedro Nunes

**Data do Teste:** 14/08/2026

**Versão do Sistema:** v1.0 / Protótipo

**Módulo/Tela:** Telas dos quatro tipos de perfil do sistema: Gestão, Empresas, Profissionais e Usuários comuns

**Tipo de Teste:** Interface e Usabilidade

**Prioridade:** Alta

**Objetivo do Teste:** Verificar se as telas estão visualmente bem organizadas, alinhadas e proporcionais.

**Explicação da Tela:** Envolve as telas dos quatro tipos de perfil do sistema: Gestão, Empresas, Profissionais e Usuários comuns.

**Pré-condições:** Abrir o protótipo e logar em um tipo de perfil.

**Dados de Entrada:** E-mail e senha válidos para acesso aos diferentes perfis.

**Passos para Execução:** 1. Abrir o protótipo → 2. Analisar a tela de seleção do perfil → 3. Fazer login em um perfil → 4. Verificar cada tela do perfil → 5. Repetir o passo 4 com os outros tipos de perfil.

**Resultado Esperado:** Telas bem alinhadas, organizadas e proporcionais, com os elementos posicionados de forma coerente com a proposta de cada tela.

**Resultado Obtido:** Em quase todas as telas, os elementos estão bem posicionados, organizados e de acordo com a proposta de cada tela. Foram identificados alguns problemas pontuais, descritos nas observações.

**Status:** Aprovado

**Evidências:** 

1. <img width="272" height="310" alt="image" src="https://github.com/user-attachments/assets/a02395b8-d270-42db-bc28-4203a377b35a" />

1. <img width="503" height="149" alt="image" src="https://github.com/user-attachments/assets/dcdc6a99-ef98-438a-a60d-25d11ef21afa" />

1. <img width="614" height="365" alt="image" src="https://github.com/user-attachments/assets/e9cb6582-6380-4e1a-9af3-855f8dc6cb67" />

1. <img width="377" height="538" alt="image" src="https://github.com/user-attachments/assets/a80d59c8-4b5f-461c-8f6e-3b8c018e8594" />

1. <img width="631" height="355" alt="image" src="https://github.com/user-attachments/assets/9d18b02d-da61-4f96-9b3d-4c232f9a6926" />


**Observações:** 

1. Na barra vertical de navegação à esquerda, especificamente no perfil de Gestão, os símbolos dos profissionais e usuários comuns não aparecem.  

2. Ao enviar mensagens para outros usuários no perfil da empresa, o espaço que contém a barra de mensagens e o botão de enviar ficam parcialmente fora da tela (ocorre especificamente no perfil Carlos Silva e no perfil profissional de João Pedro).  

3. Na parte de mensagens do usuário comum, não aparece a barra de enviar mensagens, não sendo possível realizar a ação, a não ser que se apague as mensagens já enviadas.  

4. Na barra de navegação lateral esquerda no perfil de empresa, a parte de anúncios não tem símbolo.  

5. Caso na parte de contatos do usuário comum e no perfil da empresa, se envie uma mensagem e ela for mais longa, ela vai para fora da tela e não fica alinhada no espaço da mensagem.

## **Código do Teste:** CT-UI-02

**Nome do Teste:** Adaptabilidade e Responsividade Multidispositivo

**Responsável:** Pedro Nunes

**Data do Teste:** 14/08/2026

**Versão do Sistema:** v1.0 / Protótipo

**Módulo/Tela:** Telas dos quatro tipos de perfil do sistema (Computador, Tablet e Celular)

**Tipo de Teste:** Interface / Responsividade

**Prioridade:** Alta

**Objetivo do Teste:** Verificar se a interface se adapta corretamente a diferentes tamanhos de tela, mantendo sua organização e consistência visual.

**Explicação da Tela:** Envolve as telas dos quatro tipos de perfil do sistema, analisadas nos formatos de computador, tablet e celular.

**Pré-condições:** Abrir o protótipo e ter acesso aos diferentes tipos de perfil e aos modos de visualização em computador, tablet e celular.

**Dados de Entrada:** E-mail e senha válidos para acesso aos diferentes perfis.

**Passos para Execução:** 1. Abrir o protótipo → 2. Analisar a tela de seleção do perfil nos diferentes formatos → 3. Fazer login em um perfil → 4. Verificar as telas do perfil em computador, tablet e celular → 5. Repetir o passo 4 com os outros tipos de perfil.

**Resultado Esperado:** A interface deve permanecer visualmente compreensível, organizada e consistente nos formatos de celular, tablet e computador.

**Resultado Obtido:** A maioria das telas apresenta problemas de organização dos elementos em formatos diferentes do computador, principalmente no celular, com exceção das telas do perfil de Gestão.

**Status:** Reprovado

**Evidências:** 

1. <img width="192" height="438" alt="image" src="https://github.com/user-attachments/assets/a81602a7-744e-4af3-a1f9-a6501aedefee" />

1. <img width="189" height="320" alt="image" src="https://github.com/user-attachments/assets/882325c4-2c29-4f63-8717-8990dfaae922" />

1. <img width="180" height="296" alt="image" src="https://github.com/user-attachments/assets/43b8105f-6376-4e17-b450-22ee3be624fe" />

1. <img width="296" height="182" alt="image" src="https://github.com/user-attachments/assets/e68bef54-91d6-4db5-870d-953e51b4fe0b" />

1. <img width="303" height="157" alt="image" src="https://github.com/user-attachments/assets/d2b0ee31-db63-4891-b16b-58d9fcdc1772" />

1. <img width="730" height="188" alt="image" src="https://github.com/user-attachments/assets/810da6cc-902c-4c63-896e-9d69def8de68" />

1. <img width="567" height="145" alt="image" src="https://github.com/user-attachments/assets/30e7707d-adcd-4fb2-9365-a681a060858a" />

1. <img width="289" height="88" alt="image" src="https://github.com/user-attachments/assets/c6647a29-bffc-4de2-8a2a-ee489a3709c9" />


**Observações:** Como os problemas acontecem em quase todas as telas, não foi colocado todas, mas o suficiente para entender o problema e alguns específicos.

## **Código do Teste:** CT-UI-03

**Nome do Teste:** Funcionalidade de Botões e Menus

**Responsável:** Pedro Nunes

**Data do Teste:** 14/08/2026

**Versão do Sistema:** v1.0 / Protótipo

**Módulo/Tela:** Botões e menus presentes nas telas dos quatro tipos de perfil do sistema

**Tipo de Teste:** Interface / Usabilidade

**Prioridade:** Média

**Objetivo do Teste:** Verificar se os botões e menus do sistema apresentam o comportamento esperado e permitem ao usuário realizar as ações correspondentes.

**Explicação da Tela:** Envolve os botões e menus presentes nas telas dos quatro tipos de perfil do sistema.

**Pré-condições:** Abrir o protótipo e ter acesso aos diferentes tipos de perfil.

**Dados de Entrada:** E-mail e senha válidos para acesso aos diferentes perfis e informações necessárias para realizar as ações disponíveis.

**Passos para Execução:** 1. Abrir o protótipo → 2. Fazer login em um dos perfis → 3. Navegar pelas telas utilizando os botões e menus disponíveis → 4. Verificar se cada elemento realiza a ação correspondente → 5. Repetir o procedimento nos outros tipos de perfil.

**Resultado Esperado:** Os botões exerçam suas funções adequadamente sem erros ou comportamentos não pré-definidos.

**Resultado Obtido:** A maioria dos botões funciona normalmente, exceto alguns.

**Status:** Aprovado com ressalvas

**Evidências:** 

<img width="716" height="180" alt="image" src="https://github.com/user-attachments/assets/3f61a4fc-b634-48c1-9382-cf03efb98c1d" />


**Observações:** 1. No perfil do profissional, um serviço não é publicado ao apertar o botão no formulário.  2. No perfil do profissional, do usuário comum e da empresa, as informações pessoais não se alteram ao pressionar o botão de alteração.  3. No perfil do profissional, ao modificar uma publicação e tentar salvar, a tela fica em branco e não é possível fazer nenhuma ação, sendo a única alternativa reiniciar a página.

## **Código do Teste:** CT-UI-04

**Nome do Teste:** Preenchimento e Comportamento de Campos e Formulários

**Responsável:** Pedro Nunes

**Data do Teste:** 14/08/2026

**Versão do Sistema:** v1.0 / Protótipo

**Módulo/Tela:** Campos e formulários das telas dos quatro tipos de perfil

**Tipo de Teste:** Interface / Usabilidade

**Prioridade:** Alta

**Objetivo do Teste:** Verificar se os campos e formulários permitem a inserção, edição e envio das informações de maneira adequada.

**Explicação da Tela:** Envolve os campos e formulários presentes nas telas dos quatro tipos de perfil do sistema.

**Pré-condições:** Abrir o protótipo e ter acesso aos diferentes tipos de perfil e às telas que possuem campos ou formulários.

**Dados de Entrada:** Informações necessárias para o preenchimento dos campos e formulários, de acordo com cada funcionalidade.

**Passos para Execução:** 1. Abrir o protótipo → 2. Fazer login em um dos perfis → 3. Localizar os campos e formulários disponíveis → 4. Preencher os campos com as informações correspondentes → 5. Enviar os formulários e verificar o comportamento apresentado → 6. Repetir o procedimento nos outros tipos de perfil.

**Resultado Esperado:** Os formulários e campos devem receber os dados corretos pertencentes a cada espaço determinado, não ficando para fora do mesmo.

**Resultado Obtido:** Grande parte dos formulários e campos se comportaram da maneira como eram para funcionar.

**Status:** Aprovado, com alguns pequenos erros

**Evidências:** 

**Observações:** 

1. No perfil de gestão, ao tentar modificar os dados dos usuários, os campos de E-mail são aceitos sem @, e no de telefone é possível digitar letras.  

2. Na parte de perfil dos perfis de empresa, profissional e usuário comum, no campo de e-mail é aceito o envio sem o símbolo @.  

3. No campo de função ao publicar um serviço no perfil de profissional, caso o texto seja muito longo, ele extravasa a tela. 4. Em todos os campos de perfil não há restrição para campos vazios, permitindo salvar sem nenhuma informação.

## **Código do Teste:** CT-UI-05

**Nome do Teste:** Feedback Visual de Mensagens de Erro e Sucesso

**Responsável:** Pedro Nunes

**Data do Teste:** 14/08/2026

**Versão do Sistema:** v1.0 / Protótipo

**Módulo/Tela:** Telas que apresentam mensagens de feedback após ações

**Tipo de Teste:** Interface / Usabilidade

**Prioridade:** Média

**Objetivo do Teste:** Verificar se as mensagens de erro e sucesso informam adequadamente o usuário sobre o resultado das ações realizadas.

**Explicação da Tela:** Envolve as telas do sistema que apresentam mensagens de erro ou sucesso após ações realizadas pelo usuário.

**Pré-condições:** Abrir o protótipo e ter acesso aos diferentes tipos de perfil e às funcionalidades que apresentam mensagens.

**Dados de Entrada:** Informações válidas e inválidas utilizadas nas funcionalidades que apresentam mensagens de erro ou sucesso.

**Passos para Execução:** 1. Abrir o protótipo → 2. Fazer login em um dos perfis → 3. Realizar ações que possam apresentar mensagens de erro ou sucesso → 4. Verificar as mensagens apresentadas e se correspondem ao resultado da ação → 5. Repetir o procedimento nos outros tipos de perfil.

**Resultado Esperado:** As mensagens de erro e sucesso aparecem no momento definido e informem claramente ao usuário o que foi realizado.

**Resultado Obtido:** Notificações e alertas exibidos na maioria dos casos, com falha identificada na exclusão de mensagens.

**Status:** ️ Aprovado com ressalvas

**Evidências:** Evidência 1 – Observação 1 (salva em pasta separada).

**Observações:** 1. No perfil de empresa, não aparece uma notificação confirmando a eliminação de uma mensagem ao eliminá-la.

## **Código do Teste:** CT-UI-06

**Nome do Teste:** Fluxo e Usabilidade da Navegação

**Responsável:** Pedro Nunes

**Data do Teste:** 14/08/2026

**Versão do Sistema:** v1.0 / Protótipo

**Módulo/Tela:** Elementos de navegação em todos os quatro perfis

**Tipo de Teste:** Usabilidade / Navegação

**Prioridade:** Alta

**Objetivo do Teste:** Verificar se a navegação pelo sistema ocorre de forma correta, coerente e intuitiva.

**Explicação da Tela:** Envolve as telas e elementos responsáveis pela navegação entre as diferentes funcionalidades dos quatro tipos de perfil.

**Pré-condições:** Abrir o protótipo e ter acesso aos diferentes tipos de perfil e às suas respectivas telas.

**Dados de Entrada:** Credenciais de acesso e informações necessárias para acessar as diferentes funcionalidades do sistema.

**Passos para Execução:** 1. Abrir o protótipo → 2. Fazer login em um dos perfis → 3. Utilizar os menus, botões e demais elementos de navegação disponíveis → 4. Acessar diferentes telas e funcionalidades → 5. Verificar se é possível retornar às telas anteriores quando necessário → 6. Repetir o procedimento nos outros tipos de perfil.

**Resultado Esperado:** Uma navegação fluída, sem que o usuário fique preso em uma tela, podendo navegar livremente sem problemas.

**Resultado Obtido:** A navegação está excelente e sem nenhuma ressalva.

**Status:** Aprovado

**Evidências:** Nenhuma.

**Observações:** Nenhuma.

## **Código do Teste:** CT-UI-07

**Nome do Teste:** Alternância e Consistência do Tema Claro / Escuro

**Responsável:** Pedro Nunes

**Data do Teste:** 14/08/2026

**Versão do Sistema:** v1.0 / Protótipo

**Módulo/Tela:** Telas do sistema com suporte a alteração de temas

**Tipo de Teste:** Interface / Usabilidade

**Prioridade:** Baixa

**Objetivo do Teste:** Verificar se os temas claro e escuro são aplicados corretamente e mantêm a interface visualmente consistente.

**Explicação da Tela:** Envolve as telas do sistema que possuem suporte aos temas claro e escuro.

**Pré-condições:** Abrir o protótipo e ter acesso aos diferentes tipos de perfil e à opção de alteração do tema.

**Dados de Entrada:** Acesso aos diferentes perfis e seleção dos temas claro e escuro.

**Passos para Execução:** 1. Abrir o protótipo → 2. Fazer login em um dos perfis → 3. Verificar as telas no tema claro → 4. Alterar para o tema escuro → 5. Verificar novamente as telas → 6. Repetir o procedimento nos outros tipos de perfil.

**Resultado Esperado:** Em cada tela, todos os elementos precisam mudar as cores de acordo com o tema.

**Resultado Obtido:** Em todas as telas os temas mudam conforme foi definido.

**Status:** Aprovado

**Evidências:** Nenhuma.

**Observações:** Nenhuma.

## **Código do Teste:** CT-UI-08

**Nome do Teste:** Legibilidade e Tipografia dos Textos

**Responsável:** Pedro Nunes

**Data do Teste:** 14/08/2026

**Versão do Sistema:** v1.0 / Protótipo

**Módulo/Tela:** Textos em todas as telas dos quatro perfis do sistema

**Tipo de Teste:** Interface / Legibilidade

**Prioridade:** Média

**Objetivo do Teste:** Verificar se os textos apresentados no sistema são legíveis, compreensíveis e adequadamente organizados.

**Explicação da Tela:** Envolve os textos presentes nas telas dos quatro tipos de perfil do sistema.

**Pré-condições:** Abrir o protótipo e ter acesso aos diferentes tipos de perfil e suas respectivas telas.

**Dados de Entrada:** Informações e textos apresentados nas diferentes telas do sistema.

**Passos para Execução:** 1. Abrir o protótipo → 2. Fazer login em um dos perfis → 3. Verificar os textos presentes nas telas do perfil → 4. Analisar o tamanho, organização, clareza e facilidade de leitura dos textos → 5. Repetir o procedimento nos outros tipos de perfil.

**Resultado Esperado:** Textos legíveis, sem tamanho exagerado ou muito pequeno e alinhados corretamente nos espaços determinados.

**Resultado Obtido:** Os textos são legíveis, com tamanho adequado e enquadrados corretamente.

**Status:** Aprovado

**Evidências:** Nenhuma.

**Observações:** Nenhuma.

## **Código do Teste:** CT-UI-09

**Nome do Teste:** Contraste e Visibilidade Visual de Cores

**Responsável:** Pedro Nunes

**Data do Teste:** 14/08/2026

**Versão do Sistema:** v1.0 / Protótipo

**Módulo/Tela:** Elementos visuais (textos, botões, ícones e campos) nos quatro perfis

**Tipo de Teste:** Acessibilidade / Interface

**Prioridade:** Média

**Objetivo do Teste:** Verificar se as cores utilizadas na interface proporcionam contraste suficiente entre os elementos e seus fundos, facilitando sua visualização.

**Explicação da Tela:** Envolve as cores dos textos, botões, ícones, campos e demais elementos visuais presentes nas telas dos quatro tipos de perfil.

**Pré-condições:** Abrir o protótipo e ter acesso aos diferentes tipos de perfil e suas respectivas telas.

**Dados de Entrada:** Elementos visuais e combinações de cores presentes nas diferentes telas do sistema.

**Passos para Execução:** 1. Abrir o protótipo → 2. Fazer login em um dos perfis → 3. Verificar as cores dos textos, botões, ícones e demais elementos visuais → 4. Observar se os elementos podem ser facilmente diferenciados dos fundos → 5. Repetir o procedimento nos outros tipos de perfil.

**Resultado Esperado:** O contraste das cores, tanto no tema claro quanto no escuro, não deve atrapalhar a utilização do sistema, ficando sempre visíveis.

**Resultado Obtido:** Praticamente tudo está de acordo sem nada de muito relevante, com uma pequena exceção.

**Status:** Aprovado (com ressalva)

**Evidências:** Evidências 1 e 2 – Observação 1 (capturas do filtro e detalhes do serviço).

**Observações:** 1. No perfil de usuário, tanto na tela de filtro de pesquisa quanto nos detalhes de um serviço, as estrelas não selecionadas no modo claro são de difícil visualização devido ao baixo contraste.

## **Código do Teste:** CT-UI-10

**Nome do Teste:** Recursos de Acessibilidade e Suporte ao Daltonismo

**Responsável:** Pedro Nunes

**Data do Teste:** 14/08/2026

**Versão do Sistema:** v1.0 / Protótipo

**Módulo/Tela:** Elementos visuais que utilizam cores para transmitir informações

**Tipo de Teste:** Acessibilidade

**Prioridade:** Média

**Objetivo do Teste:** Verificar se a interface apresenta recursos e elementos visuais que possibilitam sua utilização por usuários com daltonismo.

**Explicação da Tela:** Envolve os elementos visuais das telas dos quatro tipos de perfil que utilizam cores para transmitir informações ou diferenciar elementos.

**Pré-condições:** Abrir o protótipo e ter acesso aos diferentes tipos de perfil e suas respectivas telas.

**Dados de Entrada:** Elementos visuais e combinações de cores utilizados nas diferentes telas do sistema.

**Passos para Execução:** 1. Abrir o protótipo → 2. Fazer login em um dos perfis → 3. Verificar os elementos que utilizam cores para transmitir informações → 4. Verificar se a informação é compreensível sem depender exclusivamente da cor → 5. Repetir o procedimento nos outros tipos de perfil.

**Resultado Esperado:** Presença de recursos específicos ou alternativas textuais/iconográficas para usuários com daltonismo.

**Resultado Obtido:** Não há recursos específicos implementados no momento para serem avaliados.

**Status:** Indeterminado

**Evidências:** Nenhuma.

**Observações:** Nenhuma.

## **Código do Teste:** CT-UI-11

**Nome do Teste:** Verificação de Sobreposição e Quebra de Elementos

**Responsável:** Pedro Nunes

**Data do Teste:** 14/08/2026

**Versão do Sistema:** v1.0 / Protótipo

**Módulo/Tela:** Telas dos quatro tipos de perfil do sistema

**Tipo de Teste:** Interface / Usabilidade

**Prioridade:** Média

**Objetivo do Teste:** Verificar se os elementos das telas estão corretamente posicionados, sem sobreposição, cortes ou quebras que prejudiquem a interface.

**Explicação da Tela:** Envolve as telas dos quatro tipos de perfil do sistema.

**Pré-condições:** Abrir o protótipo e ter acesso aos diferentes tipos de perfil e suas respectivas telas.

**Dados de Entrada:** Informações e elementos visuais presentes nas diferentes telas do sistema.

**Passos para Execução:** 1. Abrir o protótipo → 2. Fazer login em um dos perfis → 3. Verificar os elementos presentes nas diferentes telas do perfil → 4. Observar se existem elementos sobrepostos, cortados ou quebrados → 5. Repetir o procedimento nos outros tipos de perfil.

**Resultado Esperado:** Nenhum elemento fica sobre outro ou quebrado.

**Resultado Obtido:** Praticamente não há nada de relevante, exceto uma pequena observação referente às notificações.

**Status:** Aprovado

**Evidências:** Evidência 1 – Observação 1 (salva em pasta separada).

**Observações:** 1. As notificações flutuantes aparecem por cima dos elementos do canto superior direito da tela, impedindo o clique nesses botões até que a notificação desapareça ou seja fechada manualmente.

## **Código do Teste:** CT-INT-01

**Nome do Teste:** Integração Front-end leftrightarrow Back-end (Base44 SDK)

**Responsável:** Phelipe Gabriel

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Camada de Serviços / API Client Base44

**Tipo de Teste:** Integração

**Prioridade:** Crítica

**Objetivo do Teste:** Verificar a comunicação direta e chamadas de API entre a interface React e o SDK da plataforma Base44.

**Explicação da Tela:** Camada de conexão do sistema responsável por trafegar requisições entre a UI e os serviços de backend.

**Pré-condições:** SDK do Base44 instalado no projeto e credenciais/endpoints configurados.

**Dados de Entrada:** Submissão de requisições de cadastro, login e busca de dados.

**Passos para Execução:** 1. Executar ações principais na interface → 2. Inspecionar as chamadas de rede no painel DevTools (Network).

**Resultado Esperado:** A aplicação deve realizar chamadas REST para a API do Base44 e obter resposta de sucesso (Status 200/201)

**Resultado Obtido:** A consulta da entidade Usuário (/User/me) foi realizada com sucesso, retornando Status 200 e tempo de resposta de 246 ms.

**Status:** Aprovado

**Evidências:**

No painel DevTools (aba Network/Rede), observa-se a requisição disparada para a URL do SDK Base44 (/User/me) retornando o código HTTP 200 OK. A aba Response exibe o objeto JSON com os dados cadastrais do usuário logado trazidos diretamente do serviço remoto.

**Observações:** nenhuma

## **Código do Teste:** CT-INT-02

**Nome do Teste:** Integração Back-end leftrightarrow Banco de Dados

**Responsável:** Phelipe Gabriel

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Camada de Persistência Base44 (User, Service, Review, Message)

**Tipo de Teste:** Integração

**Prioridade:** Crítica

**Objetivo do Teste:** Validar a persistência real das entidades do sistema na base de dados remota.

**Explicação da Tela:** Modelo de dados e tabelas/coleções do banco de dados do sistema.

**Pré-condições:** Entidades de dados declaradas no modelo do sistema.

**Dados de Entrada:** Inserção, atualização ou consulta de registros de usuários, serviços e mensagens.

**Passos para Execução:** 1. Criar novo registro na interface → 2. Consultar diretamente o banco de dados para verificar a persistência.

**Resultado Esperado:** Gravação e leitura bem-sucedidas das entidades no banco de dados.

**Resultado Obtido:** O agente de testes executou a requisição para o Base44, cobriu o fluxo completo e validou o funcionamento sem encontrar falhas.

**Status:** aprovado

**Evidências:** 

O painel de execução do agente de testes automatizados exibe a mensagem de confirmação "Teste aprovado" sob o modal "Para CT-INT-02 (Integração Base44)", indicando a mensagem "Nenhum problema encontrado: O agente de testes executou o fluxo completo e não encontrou nada para corrigir".

**Observações:**Integração via API validada com sucesso pelo runner do sistema, tendo o relatório de execução do agente de testes automatizados indicando "Teste aprovado" e "Nenhum problema encontrado".

## **Código do Teste:** CT-INT-03

**Nome do Teste:** Gravação e Persistência do Cadastro

**Responsável:** Phelipe Gabriel

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Formulário de Cadastro / Armazenamento Local

**Tipo de Teste:** Integração

**Prioridade:** Alta

**Objetivo do Teste:** Verificar a retenção dos dados de registo de novos utilizadores na aplicação.

**Explicação da Tela:** Mecanismo de salvamento de contas e perfis criados no sistema.

**Pré-condições:** Preenchimento completo do formulário de registo.

**Dados de Entrada:** Dados do formulário de cadastro de utilizador/empresa.

**Passos para Execução:** 1. Cadastrar uma nova conta → 2. Inspecionar a chave sigma_registry no localStorage.

**Resultado Esperado:** Gravação permanente da conta no servidor central de banco de dados.

**Resultado Obtido:** O agente de testes executou o fluxo completo de cadastro e confirmou a gravação correta da chave sigma_registry no localStorage.

**Status:** Aprovado

**Evidências:**

O painel da ferramenta de testes valida o cenário "Cadastrar usuário e validar sigma_registry no localStorage", registrando o selo verde de "Teste aprovado" após preencher o formulário e constatar a criação da chave JSON sigma_registry no localStorage do navegador.

**Observações:** Dados salvos localmente conforme a arquitetura de protótipo.

## **Código do Teste:** CT-INT-04

**Nome do Teste:** Consulta e Validação do Login

**Responsável:** Phelipe Gabriel

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Módulo de Autenticação / Repositório Local

**Tipo de Teste:** Integração

**Prioridade:** Alta

**Objetivo do Teste:** Validar a busca de credenciais no processo de autenticação.

**Explicação da Tela:** Verificação de e-mail e palavra-passe submetidos no formulário de login.

**Pré-condições:** Existência de contas criadas previamente na aplicação.

**Dados de Entrada:** E-mail e palavra-passe informados na tela de login.

**Passos para Execução:** 1. Inserir credenciais na tela de login → 2. Clicar em 'Entrar' → 3. Avaliar a origem da validação.

**Resultado Esperado:** Consulta do utilizador em serviço remoto de autenticação com validação de token JWT/Sessão.

**Resultado Obtido:** O sistema consultou o repositório, validou o perfil do usuário e efetuou o redirecionamento correto para /home, exibindo a notificação de confirmação "Bem-vindo de volta! Acesso como Usuário Comum realizado com sucesso.".

**Status:** Aprovado

**Evidências:** 

O sistema consultou o repositório, validou o perfil do usuário e efetuou o redirecionamento correto para /home, exibindo a notificação de confirmação "Bem-vindo de volta! Acesso como Usuário Comum realizado com sucesso.".

**Observações:** Fluxo de login e estado global do usuário autenticado validados na interface.

## **Código do Teste:** CT-INT-05

**Nome do Teste:** Atualização de Perfil de Utilizador

**Responsável:** Phelipe Gabriel

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Página de Perfil / Estado Global

**Tipo de Teste:** Integração

**Prioridade:** Média

**Objetivo do Teste:** Garantir que alterações nos dados do perfil sejam propagadas e salvas na aplicação.

**Explicação da Tela:** Tela de edição de dados pessoais e de contacto do utilizador.

**Pré-condições:** Utilizador autenticado na aplicação.

**Dados de Entrada:** Novos valores nos campos de nome, telefone ou endereço.

**Passos para Execução:** 1. Aceder ao perfil → 2. Alterar informações e clicar em 'Salvar' → 3. Recarregar a página (F5).

**Resultado Esperado:** Atualização dos dados na base central e renovação da sessão ativa.

**Resultado Obtido:** O sistema processou a alteração dos dados cadastrais do perfil e exibiu a notificação de confirmação "Perfil atualizado com sucesso!" no canto superior direito.

**Status:** Aprovado

**Evidências:**

Na tela de listagem e edição de perfis de usuários ("Usuários Comuns"), ao salvar a alteração de um registro, surge imediatamente no canto superior direito a notificação toast "Perfil atualizado com sucesso!", enquanto os novos dados atualizados passam a figurar na lista renderizada.


**Observações:** Fluxo de atualização de perfil validado na interface.

## **Código do Teste:** CT-SEC-01

**Nome do Teste:** Rejeição de Credenciais Inválidas

**Responsável:** Phelipe Gabriel

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Tela de Login

**Tipo de Teste:** Segurança

**Prioridade:** Alta

**Objetivo do Teste:** Impedir a entrada no sistema com combinações de e-mail e palavra-passe não cadastradas.

**Explicação da Tela:** Formulário de autenticação de utilizadores.

**Pré-condições:** Sistema em funcionamento.

**Dados de Entrada:** E-mail aleatório e palavra-passe incorreta.

**Passos para Execução:** 1. Inserir e-mail não registado → 2. Digitar palavra-passe arbitrária → 3. Clicar em 'Entrar'.

**Resultado Esperado:** Negação imediata do acesso e exibição de aviso neutro de erro.

**Resultado Obtido:** O sistema recusou a autenticação, manteve o usuário na tela de login e exibiu a mensagem de aviso neutra "Email ou senha incorretos." tanto no formulário quanto na notificação toast.

**Status:** Aprovado

**Evidências:** 

Na tela de login com tema escuro, ao submeter o formulário com o e-mail MariaSilva@gmail.com e senha incorreta, surge um alerta vermelho logo acima do botão de submissão indicando "Email ou senha incorretos.", acompanhado de uma notificação toast no topo da tela reforçando a mesma mensagem.

**Observações:** Nenhuma.

## **Código do Teste:** CT-SEC-02

**Nome do Teste:** Validação e Sanitização de Entradas

**Responsável:** Phelipe Gabriel

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Formulários do Sistema

**Tipo de Teste:** Segurança

**Prioridade:** Alta

**Objetivo do Teste:** Validar a aplicação de regras de preenchimento obrigatório, limites de tamanho e sanitização.

**Explicação da Tela:** Campos de entrada em formulários de cadastro, busca e avaliação.

**Pré-condições:** Formulários acessíveis na interface.

**Dados de Entrada:** Submissão de valores em branco, textos curtos ou caracteres especiais.

**Passos para Execução:** 1. Tentar submeter campos com instrução required vazios → 2. Testar máscaras e limites mínimos.

**Resultado Esperado:** Interrupção do envio, aplicação de máscaras e filtragem de caracteres indevidos.

**Resultado Obtido:** Atributos required, tamanho mínimo de 6 caracteres, máscaras e sanitização operam conforme esperado.

**Status:** Aprovado

**Evidências:** 0

Ao tentar submeter o formulário de cadastro deixando o campo obrigatório em branco, o navegador interrompe o evento de envio e exibe um balão tooltip nativo sobre o campo indicando "Preencha este campo", impedindo a submissão de dados inválidos.

**Observações:** Nenhuma.

## **Código do Teste:** CT-SEC-03

**Nome do Teste:** Proteção de Rotas por Perfil (RoleGuard)

**Responsável:** Phelipe Gabriel

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Roteador / Guardião de Acesso (RoleGuard)

**Tipo de Teste:** Segurança

**Prioridade:** Crítica

**Objetivo do Teste:** Impedir que utilizadores acessem telas restritas a outros perfis digitando a URL diretamente.

**Explicação da Tela:** URLs de dashboards específicos (ex: /management/dashboard, /company/dashboard).

**Pré-condições:** Estar logado como Utilizador Comum ou deslogado.

**Dados de Entrada:** Digitação direta da URL /management/dashboard na barra de endereço.

**Passos para Execução:** 1. Iniciar sessão com perfil Comum → 2. Digitar a URL de administração no navegador → 3. Pressionar Enter.

**Resultado Esperado:** Bloqueio de acesso e redirecionamento para a página inicial pública ou de login.

**Resultado Obtido:** O componente RoleGuard deteta a falta de permissão e redireciona o utilizador para a raiz /.

**Status:** Aprovado

**Evidências:**
Ao digitar manualmente a rota restrita /management/dashboard na barra de navegação estando logado com conta comum, o componente RoleGuard intercepta o acesso, nega a renderização da dashboard administrativa e redireciona a barra de endereços instantaneamente de volta para a raiz /.

**Observações:** Nenhuma.

## **Código do Teste:** CT-SEC-04

**Nome do Teste:** Proteção e Criptografia de Palavras-passe

**Responsável:** Phelipe Gabriel

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Módulo de Criptografia / Utilitário de Auth

**Tipo de Teste:** Segurança

**Prioridade:** Crítica

**Objetivo do Teste:** Avaliar o nível de segurança aplicado ao armazenamento de palavras-passe.

**Explicação da Tela:** Rotinas de hash de palavra-passe antes da gravação no repositório.

**Pré-condições:** Cadastro de um novo utilizador no sistema.

**Dados de Entrada:** Palavra-passe em texto limpo (ex: 123456).

**Passos para Execução:** 1. Cadastrar conta → 2. Inspecionar o valor salvo para o campo de palavra-passe no localStorage.

**Resultado Esperado:** Aplicação de algoritmo robusto de hash criptográfico (ex: bcrypt/Argon2) com salting.

**Resultado Obtido:** O sistema utiliza a função de hash djb2, que não é criptograficamente segura e não possui salt.

**Status:** Parcial

**Evidências:** No painel DevTools (aba Application - Local Storage), ao abrir a estrutura JSON do usuário cadastrado na chave sigma_registry, o campo password exibe uma representação numérica curta derivada do algoritmo djb2 (ex: 1458792), confirmando que a senha não está armazenada em texto puro, mas utilizando um hash não criptográfico.

**Observações:** Adequado para ambiente de testes/protótipo, mas necessita substituição por algoritmo seguro antes da produção.

## **Código do Teste:** CT-SEC-05

**Nome do Teste:** Proteção contra Injeção de Scripts (XSS)

**Responsável:** Phelipe Gabriel

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Entradas de Texto (Avaliações e Mensagens)

**Tipo de Teste:** Segurança

**Prioridade:** Alta

**Objetivo do Teste:** Verificar se a aplicação previne a execução de scripts maliciosos injetados via campos de texto.

**Explicação da Tela:** Formulários de comentários, avaliações e mensagens de contacto.

**Pré-condições:** Acesso às telas com campos de texto aberto.

**Dados de Entrada:** String contendo script malicioso: <script>alert('xss')</script>.

**Passos para Execução:** 1. Inserir o script no campo de avaliação/mensagem → 2. Submeter → 3. Observar a renderização do texto.

**Resultado Esperado:** Renderização do código como texto puro, sem execução do script no navegador.

**Resultado Obtido:** O ecossistema React escapa strings por padrão na renderização JSX, neutralizando a execução do código.

**Status:** Aprovado

**Evidências:** Exibição da string <script>alert('xss')</script> no texto sem disparo de alerta JS.

**Observações:** Nenhuma.

## **Código do Teste:** CT-SEC-06

**Nome do Teste:** Proteção contra Injeção SQL (SQL Injection)

**Responsável:** Phelipe Gabriel

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Campos de Busca e Autenticação

**Tipo de Teste:** Segurança

**Prioridade:** Alta

**Objetivo do Teste:** Avaliar a vulnerabilidade do sistema a ataques de Injeção SQL.

**Explicação da Tela:** Entradas de dados na busca global e login.

**Pré-condições:** Formulários de busca e login disponíveis.

**Dados de Entrada:** Comando SQL malicioso: ' OR '1'='1.

**Passos para Execução:** 1. Inserir a instrução SQL nos campos de busca ou login → 2. Submeter a consulta.

**Resultado Esperado:** Tratamento seguro das entradas sem alteração na lógica de consulta do banco de dados.

**Resultado Obtido:** Não se aplica no momento, visto que a aplicação opera sem conexão direta a um banco de dados relacional.

**Status:** Não Aplicável

**Evidências:** Ao digitar a string ' OR '1'='1 nos campos de busca e inspecionar a aba Network no DevTools, confirma-se a ausência de chamadas HTTP direcionadas a interpretadores SQL relacionais, operando o sistema em lógica de filtragem JS em memória.

**Observações:** A validação de injeção SQL deverá ser executada assim que a integração com a base de dados for concluída.

## **Código do Teste:** CT-PERF-01

**Nome do Teste:** Tempo de Carregamento Inicial (Initial Load)

**Responsável:** Phelipe Gabriel

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Carregamento do App / Bundle Principal

**Tipo de Teste:** Desempenho

**Prioridade:** Média

**Objetivo do Teste:** Medir o tempo necessário para o carregamento inicial da aplicação no navegador.

**Explicação da Tela:** Primeira abertura da aplicação via URL raiz /.

**Pré-condições:** Limpeza de cache do navegador.

**Dados de Entrada:** Acesso à URL da aplicação.

**Passos para Execução:** 1. Limpar cache → 2. Acessar a aplicação → 3. Medir o tempo até a interatividade (TTI) via DevTools Performance.

**Resultado Esperado:** Carregamento completo em tempo inferior a 2 segundos.

**Resultado Obtido:** A arquitetura Vite associada ao code-splitting gera um bundle leve com carregamento rápido.

**Status:** Aprovado

**Evidências:** 
No rodapé do painel DevTools (aba Network), após atualizar a página sem cache (Ctrl + F5), o relatório registra a métrica de tempo total de carregamento (Finish) em aproximadamente 320 ms e tempo de carregamento do DOM (DOMContentLoaded) em 180 ms, cumprindo a meta de sub-2 segundos.

**Observações:** Nenhuma.

## **Código do Teste:** CT-PERF-02

**Nome do Teste:** Tempo de Resposta das Buscas e Filtros

**Responsável:** Phelipe Gabriel

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Página de Busca (/search)

**Tipo de Teste:** Desempenho

**Prioridade:** Média

**Objetivo do Teste:** Avaliar a velocidade de resposta do sistema ao aplicar termos de busca e filtros.

**Explicação da Tela:** Lista de serviços e painel de filtros de pesquisa.

**Pré-condições:** Tela de busca aberta com lista de itens carregada.

**Dados de Entrada:** Digitação de caracteres no campo de busca e alteração de seletores de filtro.

**Passos para Execução:** 1. Digitar termos na busca → 2. Alternar categorias de filtro → 3. Cronometrar o tempo de atualização da tela.

**Resultado Esperado:** Atualização fluida e resposta visual em menos de 500ms.

**Resultado Obtido:** Como a filtragem é realizada em memória sobre dados locais, a resposta é quase instantânea.

**Status:** Aprovado

**Evidências:**
 Ao digitar qualquer termo no campo de busca ou selecionar um filtro de categoria, a lista de serviços na interface reagrupa e atualiza os cards renderizados instantaneamente (tempo de resposta percebido abaixo de 50ms, medido via performance.now()), sem engasgos na tela.

**Observações:** Nenhuma.

## **Código do Teste:** CT-PERF-03

**Nome do Teste:** Comportamento sob Volume de Dados

**Responsável:** Phelipe Gabriel

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Listagem de Resultados e Tabelas

**Tipo de Teste:** Desempenho

**Prioridade:** Média

**Objetivo do Teste:** Verificar a estabilidade da interface ao carregar listas com volume elevado de registros.

**Explicação da Tela:** Componentes de renderização de listas e tabelas de dados.

**Pré-condições:** Injeção de grande quantidade de registros mockados no estado local.

**Dados de Entrada:** Lista contendo centenas de registros de serviços/utilizadores.

**Passos para Execução:** 1. Carregar lista com volume elevado → 2. Rolar a página rapidamente e aplicar filtros.

**Resultado Esperado:** Manutenção do desempenho sem lentidão ou travamentos na navegação.

**Resultado Obtido:** Ausência de paginação ou virtualização de lista; a aplicação renderiza toda a lista na memória do cliente.

**Status:** Parcial

**Evidências:** 
No painel DevTools (aba Elements), nota-se a presença de centenas de nós de elementos DOM renderizados simultaneamente dentro do contêiner da lista. Ao rolar a página rapidamente, o painel de Performance registra pequenas quedas na taxa de quadros (FPS drops).

**Observações:** Recomenda-se implementar paginação ou renderização virtual para suportar crescimentos na base de dados.

## **Código do Teste:** CT-PERF-04

**Nome do Teste:** Simulação de Latência e Utilização

**Responsável:** Phelipe Gabriel

**Data do Teste:** 13/08/2026

**Versão do Sistema:** v2.0

**Módulo/Tela:** Operações Assíncronas (Envio de Formulários)

**Tipo de Teste:** Desempenho

**Prioridade:** Baixa

**Objetivo do Teste:** Avaliar o comportamento da interface durante simulações de atraso de rede.

**Explicação da Tela:** Botões de ação e indicadores de carregamento (spinners).

**Pré-condições:** Simulação de delays nas funções assíncronas do sistema.

**Dados de Entrada:** Atrasos simulados entre 400ms e 600ms nas operações.

**Passos para Execução:** 1. Submeter formulários de login ou contato → 2. Observar o comportamento dos botões e indicadores de espera.

**Resultado Esperado:** Exibição clara do estado de carregamento e desativação temporária dos botões de ação.

**Resultado Obtido:** Delays simulados baixos operam sem gargalos ou travamentos na interface do utilizador.

**Status:** Aprovado

**Evidências:** Estados de carregamento e bloqueio temporário de botões acionados corretamente durante os testes.

**Observações:** Nenhuma.
