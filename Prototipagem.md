# Requisitos Funcionais (RF)

## 1. Gestão de Usuários
### 1.1 - Cadastro de Usuários
O sistema deve permitir o cadastro de diferentes tipos de usuários, sendo eles: usuários comuns, profissionais e empresas.
O cadastro deve incluir dados como nome, e-mail, telefone, endereço e senha. Para profissionais e empresas, devem ser incluídas informações adicionais como descrição do serviço, valores e horários disponíveis.
Além disso, o sistema deve permitir edição, exclusão e consulta desses dados.

## 2. Gestão de Empresas
### 2.1 - Cadastro de Empresas
O sistema deve permitir que empresas cadastrem seus estabelecimentos, incluindo informações como localização, tipo de serviço, mensalidade, horários de funcionamento e disponibilidade.

### 2.2 - Exibição de Empresas
O sistema deve exibir as empresas cadastradas com base em filtros definidos pelo usuário, como localização, preço e categoria.

2.3 - Avaliação de Empresas
Os usuários comuns devem poder avaliar empresas por meio de notas e comentários, contribuindo para a reputação do estabelecimento.

## 3. Gestão de Profissionais
### 3.1 - Cadastro de Profissionais
O sistema deve permitir que profissionais independentes cadastrem seus perfis com informações como currículo, área de atuação, valores cobrados e formas de contato.

### 3.2 - Busca de Profissionais
O sistema deve permitir que usuários filtrem profissionais com base em palavras-chave, localização, preço e avaliação.

### 3.3 - Contato com Profissionais
O sistema deve permitir que usuários entrem em contato com profissionais diretamente pela plataforma.

### 3.4 - Avaliação de Profissionais
Usuários devem poder avaliar os profissionais após a contratação, incluindo notas e comentários.

## 4. Sistema de Busca e Filtros
4.1 - Busca Inteligente
O sistema deve permitir que usuários realizem buscas utilizando palavras-chave para encontrar empresas e profissionais.

### 4.2 - Filtros Personalizados
O sistema deve oferecer filtros como:
Localização
Faixa de preço
Tipo de serviço
Avaliações
Esses filtros devem ajudar o usuário a encontrar as melhores opções de acordo com suas necessidades.

## 5. Recomendação de Serviços
### 5.1 - Sugestão de Opções
O sistema deve sugerir empresas e profissionais com base nos dados fornecidos pelo usuário, como localização e orçamento.
Essa recomendação deve priorizar as opções mais relevantes e bem avaliadas.


# Requisitos Não Funcionais (RNF)

## 1. Arquitetura e Performance
### 1.1 - Modelo Cliente-Servidor
O sistema deve utilizar arquitetura cliente-servidor, separando frontend e backend para melhor organização e manutenção.

### 1.2 - Responsividade
O sistema deve ser responsivo, funcionando corretamente em computadores, tablets e smartphones.

### 1.3 - Desempenho
O sistema deve apresentar respostas rápidas nas buscas e carregamento de dados, mesmo com grande volume de usuários.

## 2. Segurança
### 2.1 - Autenticação de Usuários
O sistema deve garantir login seguro, com criptografia de senhas e controle de acesso por tipo de usuário.

### 2.2 - Proteção de Dados
O sistema deve proteger os dados dos usuários, garantindo confidencialidade e integridade das informações.

## 3. Usabilidade
### 3.1 - Interface Intuitiva
O sistema deve possuir uma interface simples e fácil de usar, permitindo que usuários com diferentes níveis de conhecimento consigam utilizá-lo sem dificuldades.

### 3.2 - Experiência do Usuário
O sistema deve priorizar uma navegação clara, organizada e eficiente, reduzindo o tempo necessário para encontrar informações.


# Personas

## Personas do Sistema

### Persona 1 – Usuário Comum

Nome: Mariana Alves

Idade: 27 anos

Profissão: Analista Administrativa

Objetivos:

* Encontrar serviços de qualidade próximos à sua localização.
* Comparar preços e avaliações antes de contratar.
* Economizar tempo na busca por empresas e profissionais.

Dificuldades:

* As informações estão espalhadas em diferentes aplicativos e redes sociais.
* Dificuldade para comparar opções disponíveis.
* Poucas informações confiáveis sobre alguns prestadores de serviço.

Conhecimentos tecnológicos:

* Intermediário.
* Utiliza frequentemente aplicativos, redes sociais e compras online.

Necessidades:

* Plataforma intuitiva.
* Busca rápida e eficiente.
* Avaliações confiáveis.
* Comunicação direta com empresas e profissionais.


### Persona 2 – Profissional Independente

Nome: Lucas Ferreira

Idade: 34 anos

Profissão: Professor Particular de Matemática

Objetivos:

* Divulgar seus serviços.
* Conseguir novos alunos.
* Aumentar sua presença digital.

Dificuldades:

* Pouca visibilidade nas redes sociais.
* Alto custo de anúncios.
* Dependência de indicações para conquistar clientes.

Conhecimentos tecnológicos:

* Intermediário.
* Utiliza aplicativos de mensagens, redes sociais e plataformas de videoconferência.

Necessidades:

* Cadastro simples.
* Divulgação de serviços.
* Recebimento de avaliações.
* Contato direto com clientes.


### Persona 3 – Empresa

Nome: Academia Alpha Fitness

Idade: 8 anos de mercado

Segmento: Academia

Objetivos:

* Aumentar a quantidade de clientes.
* Divulgar planos e serviços.
* Fortalecer sua presença digital.

Dificuldades:

* Concorrência elevada.
* Necessidade de investir constantemente em publicidade.
* Baixo alcance em algumas plataformas digitais.

Conhecimentos tecnológicos:

* Intermediário.
* Utiliza sistemas de gestão, redes sociais e ferramentas de marketing digital.

Necessidades:

* Página personalizada.
* Divulgação dos serviços oferecidos.
* Recebimento de avaliações dos clientes.
* Canal direto de comunicação com potenciais clientes.


### Persona 4 – Administrador do Sistema

Nome: Rafael Costa

Idade: 30 anos

Profissão: Administrador da Plataforma SIGMA

Objetivos:

* Gerenciar o funcionamento do sistema.
* Garantir a qualidade das informações cadastradas.
* Monitorar usuários, empresas e profissionais.

Dificuldades:

* Controlar grande volume de cadastros.
* Identificar conteúdos inadequados.
* Manter a plataforma organizada e segura.

Conhecimentos tecnológicos:

* Avançado.
* Possui experiência em sistemas web, bancos de dados e administração de plataformas.

Necessidades:

* Painel administrativo completo.
* Gerenciamento de usuários e anúncios.
* Ferramentas para moderação de conteúdo.
* Relatórios e estatísticas do sistema.


# Fluxo de Interação de Dados

Este diagrama representa um **Diagrama de Casos de Uso (UML)**, que descreve as funcionalidades disponíveis no sistema e mostra quais atores podem executá-las. Os atores identificados são **Gestão**, **Empresa**, **Profissional** e **Usuário Comum**. A seguir está a descrição detalhada de cada funcionalidade.


## Gestão

O ator **Gestão** representa o administrador da plataforma, responsável pelo controle geral do sistema. Seu papel é garantir o funcionamento adequado da aplicação, supervisionando os cadastros e monitorando os usuários.

### Gestão e controle das empresas

Nesta funcionalidade, o administrador realiza o gerenciamento das empresas cadastradas na plataforma. Isso inclui aprovar novos cadastros, editar informações quando necessário, bloquear empresas que descumpram as regras de utilização e remover registros inválidos. Esse controle assegura que apenas empresas autorizadas possam divulgar seus serviços.

### Gestão e controle dos profissionais

O administrador também é responsável pelo gerenciamento dos profissionais cadastrados. Nessa atividade, ele pode aprovar ou rejeitar novos cadastros, atualizar informações, bloquear profissionais em caso de irregularidades e acompanhar sua atuação na plataforma, garantindo maior confiabilidade para os usuários.

### Gestão e controle dos usuários

Além dos profissionais e empresas, o administrador controla os usuários comuns. Essa funcionalidade permite acompanhar os cadastros, realizar alterações administrativas, bloquear contas quando necessário e garantir que o ambiente permaneça seguro e organizado.


## Empresa

A **Empresa** representa organizações que desejam divulgar seus serviços e interagir com clientes por meio da plataforma.

### Criar conta

Antes de utilizar qualquer funcionalidade, a empresa deve realizar seu cadastro. Durante esse processo são informadas as informações necessárias, como nome da empresa, e-mail, senha, CNPJ, telefone e demais dados de identificação. Após o cadastro, a empresa passa a possuir uma conta no sistema.

### Fazer login

Depois de cadastrada, a empresa realiza a autenticação utilizando seu e-mail e senha. O login permite acesso às funcionalidades disponíveis de acordo com seu perfil.

### Assinar planos

A plataforma oferece diferentes modalidades de planos. A empresa pode contratar um plano que disponibilize recursos adicionais, como maior visibilidade dos anúncios, divulgação prioritária ou funcionalidades exclusivas.

### Gerenciar perfil

A empresa pode manter seus dados sempre atualizados. Essa funcionalidade permite alterar informações de contato, descrição da empresa, localização, telefone, senha e demais informações exibidas aos usuários.

### Trocar mensagens com usuários e profissionais

A comunicação é realizada por meio de mensagens dentro da plataforma. A empresa pode responder dúvidas, negociar serviços, fornecer informações adicionais e manter contato direto com usuários interessados e profissionais, quando necessário.

### Gerenciar e publicar anúncios

Uma das principais funções da empresa é criar anúncios para divulgar seus serviços. Durante essa atividade são cadastradas informações como nome do serviço, categoria, descrição, horário de funcionamento, localização, telefone, imagens e valores. Os anúncios ficam disponíveis para consulta pelos usuários da plataforma.

### Acompanhar desempenho

Após publicar anúncios, a empresa pode acompanhar seu desempenho. Essa funcionalidade permite verificar indicadores como interesse dos usuários, quantidade de visualizações, contatos recebidos e outras informações que auxiliam na avaliação da eficácia da divulgação realizada.


## Profissional

O ator **Profissional** representa prestadores de serviço autônomos cadastrados na plataforma.

### Criar conta

O profissional realiza seu cadastro informando seus dados pessoais, como nome, e-mail, telefone, localização e senha. Após concluir esse processo, passa a integrar a plataforma e pode disponibilizar seus serviços.

### Fazer login

Após o cadastro, o profissional acessa o sistema utilizando suas credenciais. O login garante acesso às funcionalidades disponíveis para seu perfil.

### Assinar planos

O profissional pode contratar planos oferecidos pela plataforma para ampliar a divulgação de seus serviços, aumentar sua visibilidade e acessar funcionalidades adicionais.

### Gerenciar perfil

Essa funcionalidade permite atualizar informações pessoais e profissionais, alterar dados de contato, localização, senha e demais informações apresentadas aos usuários.

### Trocar mensagens com usuários e profissionais

O profissional pode conversar diretamente com usuários interessados em contratar seus serviços. Essa comunicação facilita negociações, esclarecimento de dúvidas e definição dos detalhes do atendimento.

### Buscar e contatar empresas

Além de atender usuários, o profissional também pode procurar empresas cadastradas na plataforma para estabelecer parcerias, oferecer serviços ou participar de oportunidades de trabalho.


## Usuário Comum

O **Usuário Comum** representa o cliente que procura serviços disponíveis na plataforma.

### Criar conta

Para utilizar o sistema, o usuário realiza um cadastro informando seus dados pessoais, como nome, endereço, telefone, e-mail e senha. Após esse processo, sua conta é criada.

### Fazer login

Depois de cadastrado, o usuário acessa o sistema utilizando suas credenciais de autenticação, podendo utilizar todas as funcionalidades disponíveis.

### Gerenciar perfil

O usuário pode atualizar seus dados pessoais sempre que necessário, alterando informações como endereço, telefone, senha e preferências de utilização da plataforma.

### Trocar mensagens com usuários e profissionais

Quando encontra um serviço de interesse, o usuário pode iniciar uma conversa diretamente com o profissional ou empresa responsável. Essa funcionalidade permite esclarecer dúvidas, negociar preços, combinar horários e acompanhar o andamento da solicitação.

### Buscar, contatar, avaliar e favoritar serviços

Esta é a principal funcionalidade do usuário comum. Inicialmente, ele pesquisa os serviços disponíveis utilizando filtros como categoria ou localização. Ao encontrar um serviço de interesse, pode entrar em contato com o prestador para solicitar informações ou contratar o serviço. Também é possível adicionar serviços à lista de favoritos, facilitando futuras consultas. Após a conclusão do atendimento, o usuário pode registrar uma avaliação atribuindo uma nota e um comentário sobre a qualidade do serviço prestado, contribuindo para que outros usuários tenham informações sobre a reputação dos profissionais e empresas.


## Funcionamento geral do sistema

O fluxo de utilização da plataforma inicia com o cadastro dos atores (empresa, profissional ou usuário comum). Após criar a conta, cada um realiza o login para acessar suas funcionalidades específicas. Empresas e profissionais podem assinar planos para obter benefícios adicionais e manter seus perfis atualizados. As empresas divulgam seus serviços por meio de anúncios, enquanto os profissionais oferecem seus serviços diretamente na plataforma. Os usuários pesquisam serviços, entram em contato com os prestadores por meio de mensagens, salvam serviços como favoritos e, após a prestação do serviço, registram avaliações. Paralelamente, o administrador acompanha todas essas operações, gerenciando usuários, profissionais e empresas para garantir o correto funcionamento e a segurança da plataforma.


# Heurística de Nielsen

### 1º Visibilidade do status do sistema

O sistema utiliza mensagens para a alteração de dados,
mas poderia ser acrescentado para quando o usuário faz
um cadastro ou login, e também mostrar o carregamento do
sistema, levando em conta que irá suportar vários usuários,
mas este último é opcional, porém recomendado.

### 2º Compatibilidade com o mundo real

O sistema é fácil de entender e navegar

### 3º Controle e liberdade do usuário

Em geral, o projeto segue corretamente, mas alguns
pontos precisam ser melhorados, como ao clicar em
excluir um item publicado, fazer logout, ou qualquer
outra ação que envolva exclusão ou saída, seria muito
recomendado perguntar antes de realizar a ação, perguntar
ao usuário se ele tem certeza.

### 4º Consistência e padrões

O sistema é bem padronizado e consistente

### 5º Prevenção de erros

Precisa, como visto na 3° Heurística, colocar mensagens
de confirmação antes de ações sem volta para evitar
erros, e também, não deixar colocar caracteres que não
pertencem ao campo, principalmente na parte de edição
de dados do usuário, por exemplo: não permitir letras
no campo telefone. E também ter uma opção para apagar
mensagens enviadas erroneamente a outros usuários.

### 6º Reconhecimento em vez de memorização

Todos os elementos do sistema são fáceis de serem
encontrados e compreendidos, só um pequeno detalhe,
que no filtro de pesquisas no usuário comum, o filtro
da avaliação por estrelas é difícil de enxergar.

### 7º Flexibilidade e Eficiência de Uso

Os processos do sistema já são bem enxutos, não
tendo necessidade de mudança.

### 8º Design estético e minimalista

O sistema não tem excesso de informação ou
funcionalidades que não são importantes para o
usuário, com design simples, bonito e funcional.

### 9º Ajudar usuários a reconhecer, diagnosticar e corrigir erros

Como o projeto ainda é um protótipo, ele ainda não possui
tantas mensagens de erro, no máximo campo incompleto ou errado,
mas futuramente é essencial colocar mensagens claras dos erros que
podem ocorrer e explicar bem para que o usuário entenda a causa e
saiba como resolver.

### 10º Ajuda e Documentação

A aplicação possui uma interface intuitiva com textos objetivos
para maior entendimento do usuário, mas futuramente poderíamos adicionar
uma página para incluir uma documentação maior para maiores dúvidas.

# Prototipagem

## Tela 1 – Tela Inicial (Escolha do Perfil)
<img width="691" height="341" alt="image" src="https://github.com/user-attachments/assets/e10959e5-efad-4773-b034-853e8ad99baf" />

## Objetivo
Permitir que o usuário escolha o tipo de acesso ao sistema, direcionando-o para a experiência adequada (empresa, profissional ou usuário comum).

## Funcionalidades
•	Selecionar o tipo de usuário. 

•	Direcionar para login ou cadastro correspondente.
 
## Componentes utilizados
•	Logo SIGMA
 
•	Cards de seleção 

•	Ícones 

•	Botões 

•	Título e descrição  

## Fluxo de navegação
Tela inicial → Seleção do perfil → Login ou Cadastro.

## Decisões tomadas no design
Foi utilizada uma interface simples e objetiva, permitindo que o usuário identifique rapidamente seu perfil e reduza erros durante o acesso ao sistema.


## Tela 2 – Usuário Comum
<img width="804" height="398" alt="image" src="https://github.com/user-attachments/assets/93075bb3-ce6d-4456-975c-70ba079d1d15" />

## Objetivo
Apresentar as opções de entrada para usuários comuns.

## Funcionalidades
•	Entrar na conta. 

•	Criar uma nova conta. 

## Componentes utilizados
•	Botões 

•	Ícone do usuário 

•	Card central 

•	Botão "Voltar" 

## Fluxo de navegação
Tela Inicial → Usuário Comum → Login ou Cadastro.

## Decisões tomadas no design
Os botões foram centralizados e destacados para facilitar a navegação e tornar o primeiro acesso mais intuitivo.


## Tela 3 – Login
<img width="788" height="389" alt="image" src="https://github.com/user-attachments/assets/2c2e36fe-b9a2-43d7-9ffa-dbd2497f8d93" />

## Objetivo
Permitir que usuários autenticados acessem a plataforma.

## Funcionalidades
•	Inserção de e-mail. 

•	Inserção de senha. 

•	Entrar. 

•	Recuperação de senha.
 
•	Acesso ao cadastro. 

## Componentes utilizados
•	Campos de texto
 
•	Botão 

•	Links 

•	Ícone de usuário
 
## Fluxo de navegação
Usuário Comum → Login → Painel principal.

## Decisões tomadas no design
Foi adotado um layout limpo, reduzindo distrações e priorizando rapidez no acesso.


## Tela 4 – Recuperação de Senha
<img width="752" height="372" alt="image" src="https://github.com/user-attachments/assets/b6eed905-a1e6-45e7-a43a-16126bfef0a1" />

## Objetivo
Permitir a redefinição da senha.

## Funcionalidades
•	Informar e-mail.
 
•	Enviar link de recuperação. 

## Componentes utilizados
•	Campo de e-mail 

•	Botão 

•	Ícone 

## Fluxo de navegação
Login → Recuperação de senha → E-mail.

## Decisões tomadas no design
A interface foi simplificada para que o usuário execute a recuperação em poucos passos.


## Tela 5 – Cadastro
<img width="834" height="427" alt="image" src="https://github.com/user-attachments/assets/d3c1bc5c-bd9e-4228-8cea-9ab52738f4e5" />

## Objetivo
Cadastrar novos usuários.

## Funcionalidades
•	Cadastro de dados pessoais. 

•	Criação da conta. 

## Componentes utilizados
•	Campos de formulário 

•	Botão 

•	Ícones 

## Fluxo de navegação
Usuário Comum → Cadastro → Login.

## Decisões tomadas no design
O formulário foi organizado verticalmente para facilitar o preenchimento e reduzir erros.


## Tela 6 – Painel de Gestão
<img width="784" height="387" alt="image" src="https://github.com/user-attachments/assets/1bbbe045-cb51-496e-a681-7d62a29569ca" />

## Objetivo
Apresentar indicadores gerais da plataforma.

## Funcionalidades
•	Visualizar estatísticas. 

•	Acompanhar quantidade de usuários, empresas e profissionais. 

## Componentes utilizados
•	Cards 

•	Sidebar 

•	Menu lateral 

•	Dashboard 

## Fluxo de navegação
Login → Painel.

## Decisões tomadas no design
Foi utilizado um dashboard com cartões informativos para facilitar a leitura rápida das informações.


## Tela 7 – Meus Anúncios
<img width="886" height="436" alt="image" src="https://github.com/user-attachments/assets/3ce016a7-567a-49cb-8cd4-6d862ad455f6" />

## Objetivo
Permitir que empresas visualizem seus anúncios publicados.

## Funcionalidades
•	Visualizar anúncios. 

•	Acompanhar status. 

•	Editar futuramente. 

## Componentes utilizados
•	Cards 

•	Imagens 

•	Informações do anúncio 

•	Sidebar 

## Fluxo
Painel → Meus Anúncios.

## Decisões tomadas no design
Os anúncios são apresentados em formato de cartões, facilitando sua identificação.


## Tela 8 – Mensagens
<img width="642" height="317" alt="image" src="https://github.com/user-attachments/assets/237b6856-fb96-44de-af9c-b874e5305e2a" />
<img width="642" height="320" alt="image" src="https://github.com/user-attachments/assets/706ec52a-e22f-4194-9229-17acdb57121c" />

## Objetivo
Facilitar a comunicação entre usuários e prestadores de serviço.

## Funcionalidades
•	Buscar conversas. 

•	Visualizar mensagens. 

•	Contato direto. 

## Componentes utilizados
•	Barra de pesquisa 

•	Lista de conversas 

•	Sidebar 

## Fluxo
Painel → Mensagens.

## Decisões tomadas no design
A estrutura segue o padrão de aplicativos de mensagens, tornando a utilização familiar.


## Tela 9 – Plano Empresarial
<img width="622" height="306" alt="image" src="https://github.com/user-attachments/assets/f6c4fcea-5786-4171-9275-94f35f44c2cf" />
<img width="623" height="308" alt="image" src="https://github.com/user-attachments/assets/eef374cd-32f9-476a-b9f2-8a1a8b9c2e55" />

## Objetivo
Apresentar os planos disponíveis.

## Funcionalidades
•	Visualizar benefícios. 

•	Comparar recursos. 

## Componentes utilizados
•	Card do plano 

•	Lista de benefícios 

•	Botão 

## Fluxo
Painel → Plano Empresarial.

## Decisões tomadas no design
Os benefícios foram organizados em tópicos para facilitar a comparação.


## Tela 10 – Publicar Serviço
<img width="886" height="441" alt="image" src="https://github.com/user-attachments/assets/c420a7e1-24bd-4593-976a-ae7231c2065c" />

## Objetivo
Permitir que profissionais cadastrem novos serviços.

## Funcionalidades
•	Inserir título. 

•	Categoria. 

•	Horários. 

•	Localização. 

•	Descrição. 

## Componentes
•	Formulário 

•	Campos 

•	Botão 

## Fluxo
Painel → Publicar Serviço.

## Decisões
Foi escolhido um formulário organizado para tornar o cadastro simples e intuitivo.


## Tela 11 – Empresas Cadastradas
<img width="886" height="441" alt="image" src="https://github.com/user-attachments/assets/81895146-fcbb-4802-82dc-378dd39a31d9" />

## Objetivo
Exibir empresas disponíveis.

## Funcionalidades
•	Buscar empresas. 

•	Visualizar informações. 


•	Entrar no perfil. 

## Componentes
•	Barra de pesquisa 

•	Cards 

•	Botões 

## Fluxo
Buscar → Empresas.

## Decisões
As informações principais ficam visíveis sem necessidade de abrir o perfil.


## Tela 12 – Busca
<img width="886" height="443" alt="image" src="https://github.com/user-attachments/assets/c16d23f4-d61a-4306-84b8-04ff6ece7e04" />

## Objetivo
Permitir localizar serviços.

## Funcionalidades
•	Pesquisa. 

•	Filtros. 

•	Resultados. 

## Componentes
•	Campo de busca 

•	Filtros 

•	Cards 

## Fluxo
Home → Busca → Resultado.

## Decisões
Os filtros ficam na lateral para facilitar refinamentos sem perder os resultados da pesquisa.


## Tela 13 – Avaliações
<img width="886" height="442" alt="image" src="https://github.com/user-attachments/assets/cce477ec-d8e6-49b2-ab02-41cf6ef21ca8" />

## Objetivo
Exibir opiniões de usuários.

## Funcionalidades
•	Visualizar notas. 

•	Ler comentários. 

## Componentes
•	Cards 

•	Estrelas 

•	Comentários 

## Fluxo
Perfil → Avaliações.

## Decisões
As avaliações foram destacadas para aumentar a confiança do usuário.


## Tela 14 – Contatos
<img width="886" height="437" alt="image" src="https://github.com/user-attachments/assets/86fbea46-35e6-413c-a453-6695476efca9" />

## Objetivo
Centralizar todas as conversas.

## Funcionalidades
•	Buscar contato. 

•	Visualizar conversas. 

## Componentes
•	Lista 

•	Barra de pesquisa 

## Fluxo
Menu → Contatos.

## Decisões
Interface semelhante a aplicativos de mensagens para facilitar o uso.


## Tela 15 – Meu Perfil
<img width="886" height="441" alt="image" src="https://github.com/user-attachments/assets/48287399-45a6-41e8-9c2d-fbb4db6fe28c" />

## Objetivo

Permitir visualizar informações pessoais.

## Funcionalidades
•	Visualizar dados. 

•	Histórico de avaliações. 

## Componentes
•	Foto 

•	Campos 

•	Cards 

## Fluxo
Menu → Perfil.

## Decisões
As principais informações ficam concentradas em uma única tela.


## Tela 16 – Editar Perfil
<img width="726" height="441" alt="image" src="https://github.com/user-attachments/assets/81d8b901-cf30-4880-94a6-30db59390b52" />

## Objetivo
Permitir alterar informações cadastrais.

## Funcionalidades
•	Alterar nome. 

•	Alterar telefone. 

•	Alterar endereço. 

•	Redefinir senha. 

## Componentes
•	Campos de edição 

•	Botões 

## Fluxo
Meu Perfil → Editar → Salvar.

## Decisões
Foi mantido o mesmo padrão visual do restante do sistema para preservar a consistência da interface.



# UI / UX

O desenvolvimento da interface do Projeto SIGMA foi baseado nos princípios de User Interface (UI) e User Experience (UX), priorizando simplicidade, organização, acessibilidade e facilidade de navegação. Todas as decisões de design tiveram como objetivo proporcionar uma experiência intuitiva para usuários, empresas e profissionais independentes, permitindo que as principais funcionalidades fossem encontradas rapidamente e com o mínimo de esforço.

## Identidade Visual

A identidade visual do SIGMA segue um estilo **moderno e minimalista**, transmitindo profissionalismo, organização e confiabilidade. O design utiliza poucos elementos visuais, espaços bem distribuídos e uma interface limpa, reduzindo a poluição visual e facilitando a leitura das informações.

Essa escolha busca atender diferentes perfis de usuários, desde pessoas com pouca experiência em tecnologia até usuários mais experientes, tornando a plataforma agradável e intuitiva.


## Paleta de Cores

A paleta de cores foi definida para transmitir confiança, inovação e destaque aos principais elementos da interface.

* #10182F (Azul escuro): utilizado como cor principal da identidade visual, representando confiança, segurança e profissionalismo.
* #5FA8FF (Azul claro): empregado em elementos secundários, links e destaques visuais, proporcionando leveza e equilíbrio.
* #F14907 (Laranja): utilizado em botões e chamadas para ação, destacando funcionalidades importantes e incentivando a interação do usuário.
* #FFFFFF (Branco): aplicado como fundo principal para aumentar a legibilidade e proporcionar uma interface mais limpa.
* #F5F5F5 (Cinza claro): utilizado em áreas secundárias, cartões e separação de conteúdos.

A combinação dessas cores oferece bom contraste visual, melhora a leitura e cria uma identidade consistente em todas as páginas do sistema.


## Tipografia

A fonte escolhida para o projeto é a **Poppins**, amplamente utilizada em aplicações web modernas devido à sua excelente legibilidade e aparência contemporânea.

Sua utilização proporciona:

* leitura confortável;
* boa adaptação a diferentes tamanhos de tela;
* aparência moderna e profissional;
* melhor organização da hierarquia visual.

Foram utilizados diferentes pesos da fonte (300, 400, 500, 600 e 700) para destacar títulos, subtítulos e textos informativos.


## Ícones

Os ícones foram desenvolvidos utilizando a biblioteca **Lucide React**, que oferece elementos visuais modernos, consistentes e de fácil compreensão.

Os ícones são empregados para representar funcionalidades como:

* pesquisa;
* perfil;
* empresas;
* profissionais;
* categorias;
* favoritos;
* avaliações;
* mensagens;
* configurações.

A utilização de ícones auxilia na identificação rápida das funcionalidades e reduz a necessidade de textos extensos na interface.



## Acessibilidade

A acessibilidade foi considerada durante todo o desenvolvimento da interface, buscando tornar o sistema utilizável pelo maior número possível de pessoas.

Entre as medidas adotadas destacam-se:

* contraste adequado entre texto e fundo;
* botões com tamanho apropriado para interação;
* navegação simples e intuitiva;
* linguagem clara e objetiva;
* organização lógica das informações;
* compatibilidade com diferentes resoluções de tela.

Essas práticas seguem recomendações de acessibilidade para aplicações web e contribuem para uma experiência mais inclusiva.


## Responsividade

O SIGMA foi desenvolvido seguindo o conceito de **design responsivo**, permitindo seu funcionamento em computadores, tablets e smartphones.

A interface adapta automaticamente seus componentes conforme o tamanho da tela, reorganizando menus, cartões e formulários para manter a usabilidade em diferentes dispositivos.

Essa característica amplia o alcance da plataforma e melhora a experiência dos usuários, independentemente do equipamento utilizado.


## Experiência do Usuário (UX)

A experiência do usuário foi um dos principais fatores considerados no desenvolvimento do projeto.

O sistema foi planejado para reduzir o número de etapas necessárias para encontrar um serviço, utilizando uma navegação simples, menus organizados, filtros inteligentes e páginas objetivas.

Entre as principais estratégias adotadas destacam-se:

* interface limpa e organizada;
* busca rápida por serviços;
* filtros personalizados;
* informações bem distribuídas;
* padronização dos componentes visuais;
* feedback visual durante as interações;
* comunicação direta entre usuários e prestadores de serviço.

Essas decisões contribuem para tornar a utilização do SIGMA mais intuitiva, eficiente e agradável, reduzindo o tempo necessário para localizar serviços e melhorando a satisfação dos usuários.

[Home](Home)
