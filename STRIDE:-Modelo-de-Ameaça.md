# Modelagem de Ameaças STRIDE 

## 1. O que é o modelo de ameaças STRIDE

O STRIDE é uma metodologia de modelagem de ameaças (*threat modeling*) desenvolvida pela Microsoft, utilizada para identificar e analisar possíveis vulnerabilidades de segurança durante o planejamento e o desenvolvimento de sistemas. Seu objetivo é permitir que riscos sejam identificados antecipadamente, contribuindo para a implementação de mecanismos de proteção adequados à arquitetura das aplicações.

A metodologia é composta por seis categorias de ameaças: *Spoofing* (falsificação de identidade), *Tampering* (adulteração de dados), *Repudiation* (repúdio), *Information Disclosure* (divulgação de informações), *Denial of Service* (negação de serviço) e *Elevation of Privilege* (elevação de privilégio).

Essas categorias permitem avaliar diferentes aspectos da segurança de uma aplicação, incluindo autenticidade, integridade, confidencialidade, disponibilidade e controle de acesso.

## 2. Aplicação do STRIDE no SIGMA

O SIGMA (Sistema de Integração e Gerenciamento de Mercados e Atividades) é uma plataforma *web* desenvolvida para integrar usuários, empresas e profissionais em um ambiente digital destinado à pesquisa, à divulgação e ao gerenciamento de serviços. O sistema apresenta diferentes modalidades de cadastro e autenticação, permitindo o acesso a funcionalidades específicas conforme o perfil do participante.

A arquitetura da aplicação utiliza React na construção das interfaces, PHP no processamento das requisições e MariaDB no armazenamento das informações. Essa integração exige atenção aos mecanismos de autenticação, à validação dos dados recebidos pelo servidor e ao controle de acesso às funcionalidades.

No SIGMA, a modelagem STRIDE pode ser aplicada às telas de autenticação, cadastro e recuperação de senha, aos serviços responsáveis pelo gerenciamento de contas e às operações disponibilizadas aos usuários autenticados.

Neste documento, a análise é direcionada à categoria *Spoofing*, relacionada à falsificação de identidade e às tentativas de acesso não autorizado à plataforma.

## 3. S — Spoofing (Falsificação de identidade)

O *Spoofing* consiste na tentativa de um indivíduo ou sistema de assumir indevidamente a identidade de outra entidade, utilizando credenciais obtidas de maneira irregular, explorando vulnerabilidades de autenticação ou manipulando informações utilizadas na identificação dos usuários.

A principal propriedade de segurança relacionada a essa ameaça é a autenticidade, responsável por garantir que a identidade apresentada durante uma operação corresponda ao participante legítimo.

No SIGMA, essa ameaça pode comprometer contas de usuários, empresas, profissionais e administradores, permitindo o acesso indevido a informações cadastrais, anúncios, mensagens e funcionalidades restritas. Por esse motivo, a análise deve considerar tanto as interfaces quanto os mecanismos responsáveis pela validação das credenciais no servidor.

### 3.1. Análise da tela de login

<img width="1365" height="625" alt="image" src="https://github.com/user-attachments/assets/fe468e1c-27c4-4541-a2c8-23ed3910702f" />

A tela de autenticação do SIGMA permite que os participantes informem suas credenciais para acessar as funcionalidades relacionadas aos respectivos perfis. O processo envolve o envio das informações ao servidor, responsável por verificar os dados e determinar o resultado da autenticação.

Essa interface representa um dos principais pontos de atenção relacionados ao *Spoofing*, uma vez que um indivíduo que obtenha as credenciais legítimas de outra pessoa poderá tentar utilizá-las para acessar indevidamente sua conta.

Para reduzir esse risco, é necessário garantir que o servidor valide corretamente as credenciais, rejeite informações inválidas e impeça que a identificação do usuário dependa exclusivamente de dados manipuláveis na interface.

Também é importante verificar o gerenciamento das sessões e a proteção das informações utilizadas para manter a autenticação.

### 3.2. Análise do cadastro de usuários, empresas e profissionais

<img width="1348" height="616" alt="image" src="https://github.com/user-attachments/assets/f02df126-04d1-4e09-b892-479c1d22068e" />

O SIGMA disponibiliza diferentes modalidades de cadastro, permitindo registrar contas de usuários, empresas e profissionais. Durante esse processo, são fornecidas informações utilizadas para identificar os participantes e estabelecer suas respectivas modalidades de acesso.

A ameaça de falsificação de identidade pode ocorrer quando um indivíduo utiliza informações de terceiros para criar contas fraudulentas ou tenta registrar um perfil com dados que não lhe pertencem.

Nesse contexto, é necessário avaliar a validação dos campos obrigatórios, a identificação de cadastros duplicados e a associação correta entre as informações registradas e as contas autenticadas.

Além disso, a atribuição das permissões deve ser realizada de maneira controlada pelo servidor, impedindo que a manipulação dos dados enviados durante o cadastro permita a obtenção de privilégios administrativos.

### 3.3. Análise da autenticação administrativa

<img width="1346" height="611" alt="image" src="https://github.com/user-attachments/assets/892e36d8-ab04-4f96-ade4-18613156ee2d" />

O SIGMA apresenta uma modalidade de autenticação destinada aos administradores, responsáveis pelo acesso às funcionalidades de gerenciamento da plataforma.

Esse mecanismo exige atenção especial, pois o comprometimento de uma conta administrativa pode permitir o acesso a informações e operações que não estão disponíveis aos demais participantes.

Uma tentativa de *Spoofing* pode envolver a utilização indevida das credenciais de um administrador ou a manipulação de requisições para que uma conta comum seja reconhecida como administrativa.

Para prevenir essas situações, é necessário assegurar que a autenticação administrativa seja validada pelo servidor e que as permissões sejam verificadas antes da execução de cada operação restrita.

A existência de uma tela de login separada não constitui, isoladamente, uma proteção suficiente. O controle deve estar associado à identidade autenticada e às permissões registradas no sistema.

### 3.4. Análise da recuperação de senha

O SIGMA apresenta funcionalidades destinadas à solicitação de recuperação de senha e à definição de novas credenciais de acesso.

Esse processo constitui outro ponto relevante para a análise de *Spoofing*, pois mecanismos inadequados de redefinição podem permitir que indivíduos não autorizados alterem as credenciais de contas pertencentes a terceiros.

Para reduzir esse risco, é importante verificar se a recuperação exige a comprovação da titularidade da conta, se os códigos ou identificadores utilizados possuem prazo de validade e se a redefinição pode ocorrer somente após uma validação adequada.

Também é necessário impedir a reutilização indevida dos mecanismos de recuperação e evitar que informações sensíveis sejam expostas em mensagens apresentadas ao usuário.

A existência das interfaces de recuperação e redefinição de senha demonstra a previsão desse fluxo na aplicação, mas sua segurança depende da implementação e da validação efetiva dos mecanismos utilizados no servidor.

### 3.5. Análise das requisições e da identificação dos usuários

<img width="329" height="427" alt="image" src="https://github.com/user-attachments/assets/4cd7aa57-1bd6-4fea-be7a-0fc280765c9e" />

A comunicação entre as interfaces React e o servidor PHP do SIGMA ocorre por meio de requisições utilizadas para consultar, cadastrar, atualizar e gerenciar informações.

Durante essas operações, determinados dados podem identificar o usuário responsável pela solicitação ou o registro que será consultado ou modificado.

Uma vulnerabilidade pode ocorrer caso o servidor aceite um identificador enviado pela interface como prova suficiente da identidade do solicitante. Nesse cenário, um indivíduo poderia modificar parâmetros de uma requisição para tentar acessar ou alterar informações pertencentes a outra conta.

Por esse motivo, a autenticação deve ser verificada pelo servidor, e a autorização deve considerar a identidade efetivamente autenticada antes de permitir operações relacionadas a perfis, anúncios, avaliações e mensagens.

Essa verificação é essencial para impedir que a manipulação de parâmetros resulte na utilização indevida da identidade de outro participante.

### 3.6. Análise dos mecanismos de mensagens e anúncios

<img width="1344" height="611" alt="image" src="https://github.com/user-attachments/assets/88c811d6-1f3f-4db7-9552-537e137c419e" />

<img width="1346" height="608" alt="image" src="https://github.com/user-attachments/assets/18aa5935-3e45-4c26-a687-63c559572d67" />

O SIGMA disponibiliza funcionalidades de comunicação entre usuários, empresas e profissionais, além de recursos destinados à criação e ao gerenciamento de anúncios.

Esses mecanismos também podem ser afetados por tentativas de *Spoofing*, especialmente quando uma operação utiliza informações que identificam o remetente de uma mensagem ou o responsável por determinado anúncio.

Caso a identidade informada em uma requisição não seja validada corretamente, um indivíduo poderá tentar enviar mensagens em nome de outra conta ou modificar anúncios pertencentes a terceiros.

Para prevenir essas situações, o servidor deve verificar se o participante autenticado possui autorização para realizar a operação solicitada, associando as alterações à conta legítima.

A validação deve ocorrer independentemente das restrições presentes na interface, uma vez que requisições podem ser modificadas antes de chegar ao servidor.

## 4. Medidas de prevenção e mitigação

A análise da categoria *Spoofing* permite identificar medidas destinadas ao fortalecimento dos mecanismos de autenticação e identificação do SIGMA.

Entre as principais recomendações, destacam-se:

- **Proteção das credenciais:** utilizar mecanismos seguros de armazenamento e verificação de senhas, evitando sua exposição em texto simples.
- **Validação no servidor:** verificar a identidade dos usuários em operações que exigem autenticação, sem confiar exclusivamente nos dados enviados pela interface.
- **Controle de acesso:** estabelecer permissões específicas para usuários, empresas, profissionais e administradores.
- **Gerenciamento de sessões:** proteger as informações de autenticação, controlar a validade das sessões e impedir sua utilização indevida.
- **Segurança na recuperação de senha:** utilizar mecanismos de verificação com validade limitada e proteção contra reutilização.
- **Proteção das requisições:** verificar a relação entre o usuário autenticado e os registros consultados ou modificados.
- **Controle de tentativas:** limitar tentativas excessivas de autenticação e recuperação de acesso.
- **Testes de segurança:** avaliar tentativas de utilização de credenciais inválidas, manipulação de identificadores e acesso a funcionalidades restritas.

Essas medidas devem ser verificadas no código-fonte e no comportamento da aplicação em execução, pois a presença de controles visuais não garante que as operações estejam efetivamente protegidas.

## 5. Conclusão

A aplicação da categoria *Spoofing* do modelo STRIDE ao SIGMA permitiu identificar os principais pontos de atenção relacionados à autenticação, à recuperação de contas e ao controle de acesso dos diferentes perfis da plataforma.

A existência de funcionalidades destinadas a usuários, empresas, profissionais e administradores torna necessária a validação adequada das identidades e das permissões durante a execução das operações. Além disso, a comunicação entre React, PHP e MariaDB exige mecanismos que impeçam a utilização indevida de identificadores e o acesso não autorizado às informações armazenadas.

Dessa forma, a modelagem de ameaças contribui para orientar a identificação de possíveis vulnerabilidades e o aprimoramento dos mecanismos de segurança do SIGMA, buscando fortalecer a autenticidade das contas, a proteção das informações e a confiabilidade das operações realizadas na plataforma.


## 6. T — Tampering (Adulteração de Dados)

O *Tampering* consiste na modificação não autorizada de informações pertencentes a um sistema, podendo ocorrer durante a transmissão, o processamento ou o armazenamento dos dados. Essa ameaça pode envolver a alteração de parâmetros enviados ao servidor, a manipulação de registros armazenados no banco de dados ou a modificação indevida de informações utilizadas pela aplicação.

A principal propriedade de segurança relacionada a essa ameaça é a integridade, responsável por garantir que as informações permaneçam corretas, consistentes e protegidas contra alterações não autorizadas.

No SIGMA, a adulteração de dados representa um risco relevante, pois modificações indevidas podem comprometer informações cadastrais, anúncios, avaliações, mensagens e registros administrativos. Dessa forma, é necessário analisar os mecanismos de validação e autorização utilizados durante as operações realizadas na plataforma.

### 6.1. Análise do cadastro e da atualização de perfis

O SIGMA disponibiliza funcionalidades destinadas ao cadastro e à atualização de informações de usuários, empresas e profissionais. Essas operações permitem registrar e modificar dados relacionados às contas existentes na plataforma.

A ameaça de *Tampering* pode ocorrer caso um indivíduo manipule os parâmetros enviados ao servidor para alterar informações que não possui autorização para modificar.

Por exemplo, uma requisição destinada à atualização de um perfil pode conter identificadores e campos que determinam qual registro será modificado. Caso esses valores não sejam verificados adequadamente, um usuário poderá tentar substituir o identificador de sua própria conta pelo de outro participante.

Para reduzir esse risco, o servidor deve validar os dados recebidos, verificar a identidade do solicitante e confirmar se ele possui autorização para modificar o registro indicado.

Também é importante restringir os campos que podem ser atualizados, impedindo alterações indevidas em informações relacionadas a permissões e identificadores internos.

### 6.2. Análise da criação e edição de anúncios

O SIGMA permite que empresas e profissionais publiquem e gerenciem anúncios relacionados aos serviços oferecidos. Essas operações envolvem informações como título, descrição, categoria, localização e valores.

A adulteração de dados pode ocorrer quando um indivíduo modifica parâmetros de uma requisição para alterar anúncios pertencentes a terceiros ou inserir informações que não correspondem às regras estabelecidas pela aplicação.

Outra possibilidade envolve a manipulação de valores enviados pelos formulários. Mesmo que a interface apresente restrições para determinados campos, essas validações podem ser contornadas por meio de requisições modificadas.

Por esse motivo, é necessário que o *back-end* valide os tipos de dados, os formatos permitidos e os limites estabelecidos para os campos recebidos.

Além disso, as operações de edição e exclusão devem verificar se o anúncio pertence à empresa ou ao profissional autenticado, impedindo modificações realizadas por contas não autorizadas.

### 6.3. Análise do sistema de avaliações

O SIGMA disponibiliza um mecanismo de avaliações que permite aos usuários registrar opiniões e classificações sobre os serviços apresentados na plataforma.

Essas informações são utilizadas para apresentar avaliações e calcular indicadores relacionados aos anúncios ou aos prestadores de serviços.

Uma tentativa de *Tampering* pode envolver a alteração indevida da nota atribuída, a modificação de avaliações pertencentes a outros usuários ou o envio de valores fora dos limites permitidos pelo sistema.

Embora a interface apresente opções de classificação, a integridade dessas informações depende da validação realizada pelo servidor.

Nesse contexto, é necessário garantir que as notas estejam dentro do intervalo estabelecido, de uma a cinco estrelas, e que a edição das avaliações seja permitida somente aos usuários responsáveis por seus registros, ressalvadas eventuais ações administrativas autorizadas.

Também é importante assegurar que os indicadores apresentados sejam calculados com base nos registros válidos armazenados no banco de dados, evitando que valores manipulados na interface comprometam os resultados exibidos.

### 6.4. Análise do sistema de mensagens

O SIGMA apresenta funcionalidades de comunicação interna, permitindo que usuários estabeleçam contato com empresas e profissionais por meio de conversas vinculadas às contas cadastradas.

O funcionamento desse recurso envolve o envio, o armazenamento e a recuperação de mensagens, utilizando informações relacionadas aos participantes e ao conteúdo das conversas.

Uma ameaça de *Tampering* pode ocorrer caso um indivíduo manipule identificadores enviados nas requisições para modificar o remetente, alterar o destinatário ou interferir em registros pertencentes a outras conversas.

Para prevenir essas situações, é necessário verificar se o participante autenticado integra a conversa solicitada e se possui autorização para executar a operação.

O servidor também deve validar as informações recebidas e impedir que parâmetros controlados pelo cliente sejam utilizados como única referência para determinar a autoria das mensagens.

Essas medidas contribuem para preservar a integridade dos registros e evitar alterações indevidas nas informações relacionadas à comunicação entre os participantes.

### 6.5. Análise das requisições entre React e PHP

A comunicação entre as interfaces React e o servidor PHP do SIGMA ocorre por meio de requisições utilizadas para realizar operações no sistema.

Durante essa comunicação, são transmitidos parâmetros relacionados a cadastros, perfis, anúncios, avaliações e mensagens. Esses dados podem ser modificados antes de chegar ao servidor, independentemente das restrições presentes na interface.

Uma tentativa de *Tampering* pode envolver a alteração de identificadores, valores numéricos, campos de formulários ou parâmetros utilizados para determinar a operação solicitada.

Por esse motivo, todas as informações recebidas pelo *back-end* devem ser consideradas potencialmente manipuláveis e submetidas a procedimentos de validação.

É necessário verificar os tipos de dados, os campos obrigatórios, os valores permitidos e as permissões relacionadas à operação.

Também se recomenda utilizar consultas parametrizadas por meio do PDO, reduzindo os riscos de manipulação das instruções SQL por entradas indevidas.

A utilização de mecanismos de comunicação protegidos, como HTTPS, também é importante para reduzir riscos de interceptação e alteração dos dados durante a transmissão.

### 6.6. Análise da integridade do banco de dados MariaDB

O MariaDB é utilizado pelo SIGMA para armazenar informações relacionadas às contas, aos anúncios, às avaliações, aos favoritos, às mensagens e aos demais registros da aplicação.

A integridade dessas informações é essencial para garantir o funcionamento correto das funcionalidades disponibilizadas.

A ameaça de *Tampering* pode ocorrer caso um indivíduo obtenha acesso indevido às operações do banco de dados ou explore falhas de validação para modificar registros sem autorização.

Para reduzir esses riscos, recomenda-se estabelecer permissões específicas para as contas utilizadas na conexão com o banco de dados, restringindo as operações aos recursos necessários para o funcionamento da aplicação.

Também é importante utilizar chaves primárias, chaves estrangeiras e restrições de integridade para preservar a consistência dos relacionamentos entre as tabelas.

Operações que dependam de múltiplas alterações relacionadas devem utilizar transações quando necessário, evitando que falhas parciais comprometam a consistência dos registros.

Além disso, a manutenção de cópias de segurança contribui para a recuperação das informações em situações de corrupção, exclusão acidental ou alterações indevidas.

### 6.7. Análise das funcionalidades administrativas

O SIGMA disponibiliza interfaces administrativas destinadas ao gerenciamento de usuários, empresas, profissionais e outras informações da plataforma.

Essas funcionalidades representam pontos importantes na análise de *Tampering*, pois envolvem operações que podem modificar registros pertencentes a diferentes participantes.

Caso os mecanismos de autorização sejam inadequados, um indivíduo poderá tentar executar operações administrativas sem possuir as permissões necessárias.

Para evitar esse comportamento, o servidor deve verificar a identidade e os privilégios do solicitante antes de permitir a execução de ações restritas.

Também é recomendável registrar operações administrativas relevantes, incluindo informações sobre o responsável, o momento da alteração e os registros afetados.

Esses procedimentos contribuem para a rastreabilidade das alterações e facilitam a identificação de possíveis modificações indevidas.

## 7. Medidas de prevenção e mitigação

Com base na análise das funcionalidades do SIGMA, são recomendadas medidas destinadas à proteção da integridade dos dados e à prevenção de modificações não autorizadas.

- **Validação no servidor:** verificar os dados recebidos pelo PHP, independentemente das restrições presentes nas interfaces React.
- **Controle de autorização:** confirmar se o usuário autenticado possui permissão para modificar o registro solicitado.
- **Consultas parametrizadas:** utilizar instruções SQL preparadas com PDO para reduzir o risco de injeção de comandos.
- **Restrições de integridade:** utilizar chaves e regras no MariaDB para preservar a consistência dos registros.
- **Proteção das requisições:** utilizar HTTPS e mecanismos adequados de proteção contra requisições não autorizadas, incluindo CSRF quando aplicável.
- **Validação de avaliações:** restringir as classificações aos valores permitidos e impedir alterações indevidas em avaliações de terceiros.
- **Proteção dos anúncios:** verificar a titularidade antes de permitir operações de edição ou exclusão.
- **Segurança das mensagens:** validar a participação dos usuários nas conversas e a autoria dos registros.
- **Registro de operações:** manter informações de auditoria sobre alterações relevantes realizadas no sistema.
- **Cópias de segurança:** realizar procedimentos de *backup* e testar a recuperação das informações.
- **Testes de integridade:** verificar o comportamento da aplicação diante de parâmetros modificados, entradas inválidas e tentativas de alteração de registros não autorizados.

Essas medidas devem ser avaliadas durante a análise do código-fonte e o funcionamento da aplicação, permitindo identificar quais controles já estão implementados e quais necessitam de aprimoramento.

## 8. Conclusão

A análise da categoria *Tampering* do modelo STRIDE permitiu identificar possíveis ameaças relacionadas à integridade das informações processadas e armazenadas pelo SIGMA. As funcionalidades de cadastro, gerenciamento de perfis, publicação de anúncios, avaliações, mensagens e administração representam operações que exigem mecanismos adequados de validação e autorização.

A integração entre React, PHP e MariaDB torna fundamental a aplicação de verificações no servidor, o controle das permissões e a utilização de mecanismos que preservem a consistência dos registros. A validação das requisições, as consultas parametrizadas e as restrições de integridade do banco de dados constituem medidas importantes para reduzir os riscos de modificações não autorizadas.

Dessa forma, a aplicação do STRIDE contribui para orientar o aperfeiçoamento dos mecanismos de segurança do SIGMA, permitindo estabelecer medidas preventivas voltadas à proteção dos dados, à confiabilidade das operações e à manutenção da integridade das informações utilizadas pela plataforma.


## 9. R — Repudiation (Repúdio)

O *Repudiation* representa uma ameaça na qual um usuário ou sistema pode negar a execução de determinada operação devido à inexistência ou insuficiência de evidências que comprovem sua realização.

Essa ameaça está diretamente relacionada à rastreabilidade e à responsabilização das ações. Um sistema que não registra adequadamente as operações executadas pode apresentar dificuldades para identificar quem realizou determinada alteração, quando ela ocorreu e quais informações foram modificadas.

No SIGMA, o repúdio representa um risco relevante devido à existência de funcionalidades que permitem a publicação de anúncios, o envio de mensagens, a realização de avaliações e o gerenciamento de informações pessoais e empresariais.

Por exemplo, uma empresa poderá negar ter alterado as informações de um anúncio, enquanto um usuário poderá contestar a autoria de uma avaliação publicada. Caso a plataforma não mantenha registros suficientes, poderá ser difícil esclarecer essas situações.

A análise considera, portanto, os mecanismos responsáveis pelo registro das atividades e a possibilidade de recuperar evidências confiáveis sobre as operações realizadas.

### 9.1. Análise da autenticação e identificação das operações

<img width="1346" height="610" alt="image" src="https://github.com/user-attachments/assets/b340a133-ec43-4bc2-b513-acfbe52da5b4" />

<img width="1344" height="613" alt="image" src="https://github.com/user-attachments/assets/7929327d-f009-4157-aa32-ef6b4e076861" />

A Figura 1 apresenta a interface de autenticação do SIGMA, responsável por permitir o acesso dos usuários às funcionalidades da plataforma.

O processo de *login* estabelece uma identidade autenticada que poderá ser utilizada para associar as operações realizadas à respectiva conta. Essa associação é importante para reduzir os riscos de repúdio, pois permite identificar qual usuário estava autenticado durante determinada atividade.

Entretanto, a autenticação não comprova isoladamente a autoria de todas as ações posteriores. Para que exista rastreabilidade, é necessário que as operações relevantes sejam registradas pelo servidor, associando informações como identificador da conta, data, horário e tipo de operação executada.

Na ausência desses registros, um usuário poderá negar ter realizado determinada alteração, dificultando a verificação dos acontecimentos.

Por esse motivo, recomenda-se analisar se o SIGMA mantém registros das autenticações e se as operações posteriores podem ser vinculadas de maneira confiável às identidades autenticadas.

### 9.2. Análise da criação e gerenciamento de anúncios

<img width="1344" height="610" alt="image" src="https://github.com/user-attachments/assets/7072158a-ce0b-480d-8499-34303484fc20" />

<img width="1346" height="608" alt="image" src="https://github.com/user-attachments/assets/541503c5-7d4d-4053-ab4c-07937fa02c5f" />

A Figura 2 apresenta a interface de gerenciamento de anúncios do SIGMA, utilizada por empresas e profissionais para acompanhar e administrar os serviços divulgados na plataforma.

Essa funcionalidade permite a realização de operações que podem modificar as informações disponibilizadas aos usuários, como criação, edição e exclusão de anúncios.

A ameaça de *Repudiation* ocorre quando uma empresa ou profissional nega ter realizado determinada modificação, especialmente quando essa alteração envolve descrições, valores ou informações relevantes sobre um serviço.

Caso o sistema armazene somente a versão mais recente do anúncio, sem preservar registros das alterações, poderá ser difícil identificar seu conteúdo anterior e o responsável pela modificação.

Para reduzir esse risco, recomenda-se implementar um histórico de auditoria que registre o identificador do anúncio, a conta responsável pela operação, a data, o horário e os campos modificados.

O registro deve ser realizado pelo servidor, impedindo que o próprio usuário determine ou altere livremente as informações utilizadas como evidência.

A existência das funcionalidades de gerenciamento demonstra a possibilidade de modificar anúncios, mas não comprova que o SIGMA mantenha um histórico completo dessas modificações.

### 9.3. Análise do registro de avaliações

<img width="1071" height="222" alt="image" src="https://github.com/user-attachments/assets/ba1bb29a-65c1-46d6-b6f0-cb5aeda5dd23" />

<img width="458" height="497" alt="image" src="https://github.com/user-attachments/assets/c2d41de7-1f44-4318-b840-4b37ef9b970f" />

<img width="1067" height="223" alt="image" src="https://github.com/user-attachments/assets/700ae2fd-81ac-489d-9f7e-d7cd82e8af51" />


A Figura 3 apresenta a interface de avaliações do SIGMA, por meio da qual os usuários podem consultar e gerenciar avaliações relacionadas aos serviços disponibilizados na plataforma.

A funcionalidade contempla operações de criação e edição de avaliações, permitindo que os usuários registrem suas experiências e modifiquem informações anteriormente publicadas.

O risco de repúdio ocorre quando um usuário nega ter publicado determinada avaliação ou realizado uma alteração em seu conteúdo.

Embora a associação entre uma avaliação e o identificador do usuário contribua para identificar a conta responsável, ela não constitui, isoladamente, um histórico de auditoria completo.

Caso uma avaliação seja modificada e o conteúdo anterior seja substituído sem registro, poderá ser impossível recuperar sua versão original.

Para reduzir essa ameaça, recomenda-se manter registros das operações de criação e edição, incluindo o identificador da conta autenticada, a data, o horário e, quando necessário, as versões anteriores do conteúdo.

Também é importante garantir que esses registros não possam ser modificados diretamente pelos usuários responsáveis pelas avaliações.

Dessa forma, a rastreabilidade contribui para esclarecer possíveis contestações relacionadas à autoria ou à alteração de avaliações.

### 9.4. Análise do envio e armazenamento de mensagens

<img width="808" height="626" alt="image" src="https://github.com/user-attachments/assets/24bc1bd7-b34b-4718-8619-65d8d63e38da" />

<img width="1064" height="627" alt="image" src="https://github.com/user-attachments/assets/7d79a35b-e850-475a-b79c-734862afc431" />

A Figura 4 apresenta a interface de mensagens do SIGMA, utilizada para permitir a comunicação interna entre usuários, empresas e profissionais.

A funcionalidade possibilita iniciar conversas, consultar mensagens anteriores e enviar novas mensagens diretamente pela plataforma.

Essa comunicação constitui um ponto relevante para a análise de *Repudiation*, pois envolve interações que podem conter solicitações de serviços, informações comerciais e combinações realizadas entre os participantes.

Uma ameaça ocorre quando um dos envolvidos nega ter enviado determinada mensagem ou informado uma condição durante a conversa.

Para reduzir esse risco, é importante verificar se cada mensagem armazenada possui associação com o remetente autenticado, a conversa correspondente e a data e o horário de envio.

Também é recomendável que o sistema registre possíveis alterações ou exclusões de mensagens, caso essas funcionalidades sejam disponibilizadas, preservando informações suficientes para permitir a auditoria das operações.

Entretanto, o armazenamento de mensagens não garante, por si só, a impossibilidade de repúdio. É necessário verificar a confiabilidade dos registros, sua proteção contra modificações indevidas e os mecanismos de autenticação utilizados durante o envio.

Esses cuidados contribuem para aumentar a rastreabilidade das comunicações realizadas dentro da plataforma, respeitando os princípios de privacidade e proteção de dados.

### 9.5. Análise das alterações de informações de perfil

As alterações podem envolver dados pessoais, informações de contato e dados relacionados à identificação de empresas e profissionais.

A ameaça de repúdio ocorre quando um usuário nega ter modificado determinada informação ou quando uma alteração indevida não pode ser associada à conta responsável.

Caso o banco de dados mantenha somente as informações atualizadas, sem preservar evidências das modificações, a plataforma poderá apresentar dificuldades para determinar quando determinado dado foi alterado.

Para reduzir esse risco, recomenda-se registrar as operações de atualização, identificando a conta autenticada, os campos modificados e o momento em que a alteração ocorreu.

Em informações sensíveis, também pode ser necessária uma confirmação adicional de identidade antes da execução da operação.

Os registros de auditoria devem evitar o armazenamento desnecessário de informações confidenciais, especialmente senhas e outros dados utilizados para autenticação.

Dessa forma, a implementação de mecanismos de rastreabilidade permite melhorar a identificação das modificações realizadas nos perfis cadastrados.

### 9.6. Análise das operações administrativas

A área administrativa possui funcionalidades específicas relacionadas ao gerenciamento dos participantes cadastrados, incluindo usuários, empresas e profissionais.

Essas operações exigem atenção especial quanto ao repúdio, pois as ações realizadas por administradores podem produzir efeitos significativos sobre os registros e o funcionamento do sistema.

Uma ameaça ocorre quando um administrador nega ter executado determinada operação, como modificar informações de um cadastro ou realizar alguma ação administrativa, sem que existam registros capazes de identificar sua autoria.

Para reduzir esse risco, recomenda-se implementar mecanismos de auditoria específicos para as operações administrativas, registrando a identidade autenticada, a ação executada, o registro afetado e o momento da execução.

É importante que os registros de auditoria sejam protegidos contra modificações ou exclusões indevidas, inclusive por usuários com permissões administrativas comuns.

Também é recomendável estabelecer políticas de retenção e acesso aos registros, garantindo que essas informações sejam utilizadas somente para finalidades legítimas de segurança e auditoria.

A existência das interfaces administrativas demonstra a disponibilidade de funcionalidades de gerenciamento, mas não comprova, isoladamente, a implementação de mecanismos que permitam auditar todas as operações.

### 9.7. Análise do registro de operações no PHP e MariaDB

A arquitetura da aplicação utiliza PHP para receber e processar operações encaminhadas pelas interfaces React, enquanto o MariaDB é responsável por armazenar os registros utilizados pelo sistema.

Essa estrutura permite a implementação de mecanismos de auditoria diretamente no servidor, associando cada operação relevante à identidade autenticada.

A ameaça de *Repudiation* ocorre quando uma operação é executada sem que o sistema preserve informações suficientes para comprovar sua realização e identificar a conta responsável.

Para reduzir esse risco, recomenda-se implementar registros de auditoria contendo informações como identificador do evento, conta autenticada, operação realizada, recurso afetado, data, horário e resultado da execução.

Uma estrutura de auditoria pode ser organizada conforme o exemplo a seguir:

| Campo | Finalidade |
|---|---|
| `id_log` | Identificar individualmente o registro de auditoria. |
| `usuario_id` | Identificar a conta responsável pela operação. |
| `tipo_usuario` | Identificar o perfil utilizado na operação. |
| `acao` | Registrar a operação executada. |
| `entidade` | Identificar o tipo de registro afetado. |
| `registro_id` | Identificar o registro afetado. |
| `data_hora` | Armazenar a data e o horário da operação. |
| `resultado` | Indicar se a operação foi concluída ou rejeitada. |

*Exemplo de estrutura recomendada para auditoria, não comprovada como implementada no banco de dados atual do SIGMA.*

Além da criação dos registros, é necessário garantir sua integridade e impedir que usuários comuns possam alterá-los.

O armazenamento dessas informações contribui para a investigação de incidentes e para a identificação de operações contestadas. Entretanto, sua confiabilidade depende da segurança dos mecanismos de autenticação, da geração dos registros e das permissões de acesso ao banco de dados.

## 10. Medidas de prevenção e mitigação

Com base na arquitetura e nas funcionalidades analisadas, recomendam-se as seguintes medidas para reduzir os riscos de *Repudiation* no SIGMA:

- **Registro de auditoria:** armazenar informações sobre operações relevantes realizadas pelos participantes da plataforma, permitindo sua posterior identificação.
- **Identificação dos responsáveis:** associar cada operação à conta autenticada no servidor, evitando a utilização exclusiva de identificadores fornecidos pelo navegador.
- **Histórico de alterações:** preservar registros das modificações realizadas em anúncios, avaliações, perfis e outras informações relevantes.
- **Rastreabilidade das mensagens:** associar as mensagens aos respectivos remetentes, destinatários, conversas e horários de envio.
- **Auditoria administrativa:** registrar operações executadas pelos administradores, permitindo identificar alterações e ações realizadas sobre os registros da plataforma.
- **Proteção dos registros:** impedir modificações e exclusões não autorizadas nos históricos de auditoria.
- **Padronização de horários:** utilizar referências temporais consistentes para facilitar a organização e a correlação dos eventos registrados.
- **Gerenciamento de sessões:** garantir que as operações sejam associadas a sessões autenticadas e devidamente validadas.
- **Políticas de retenção:** definir períodos apropriados para armazenamento dos registros, considerando necessidades de segurança, privacidade e legislação aplicável.
- **Testes de rastreabilidade:** verificar se as operações relevantes produzem registros suficientes para identificar sua execução e investigar possíveis contestações.

Essas medidas devem ser aplicadas de maneira integrada à autenticação e ao controle de acesso. O armazenamento isolado de informações não garante a prevenção do repúdio caso os registros possam ser manipulados ou não estejam associados a identidades confiáveis.

## 11. Conclusão

A análise da categoria *Repudiation* do modelo STRIDE permitiu identificar os principais riscos relacionados à ausência ou insuficiência de registros capazes de comprovar as operações realizadas no SIGMA.

Foram consideradas as funcionalidades de autenticação, gerenciamento de anúncios, avaliações, mensagens, atualização de perfis e administração da plataforma, além dos mecanismos de armazenamento das informações no banco de dados.

A existência de diferentes perfis e operações torna importante a implementação de mecanismos de auditoria que permitam identificar os responsáveis pelas ações executadas. Sem esses controles, alterações em registros e interações entre participantes podem ser contestadas sem que a plataforma disponha de evidências suficientes para esclarecer os acontecimentos.

A utilização de PHP e MariaDB possibilita estruturar mecanismos de rastreabilidade no servidor, incluindo registros de operações, históricos de alterações e informações temporais. Entretanto, sua efetiva implementação e confiabilidade precisam ser confirmadas por meio da análise do código-fonte e de testes.

Dessa forma, a aplicação do STRIDE contribui para orientar melhorias na segurança do SIGMA, fortalecendo a rastreabilidade, a integridade dos registros de auditoria e a capacidade de investigar operações realizadas por usuários, empresas, profissionais e administradores.

## 12. D — Denial of Service (Negação de Serviço)

O *Denial of Service* (DoS), ou negação de serviço, é uma ameaça que busca reduzir ou interromper a disponibilidade de um sistema, impedindo que usuários legítimos acessem suas funcionalidades. Isso pode ocorrer por meio de um volume excessivo de requisições, tentativas repetidas de autenticação, consumo anormal de recursos ou exploração de operações que exigem processamento intensivo.

A principal propriedade de segurança relacionada a essa ameaça é a **disponibilidade**, responsável por assegurar que os serviços permaneçam acessíveis quando necessários.

No SIGMA, ataques de negação de serviço podem afetar o processo de login, o envio de mensagens, a consulta e publicação de anúncios, a recuperação de senha e os serviços administrativos. A análise considera a aplicação React, os endpoints PHP, o servidor Apache e o MariaDB, observando os controles capazes de limitar abusos e registrar comportamentos anormais.

### 12.1. Análise da autenticação e das tentativas repetidas de login

<!-- INSERIR PRINT REAL: tela de login do SIGMA, ocultando credenciais e dados pessoais. -->

A autenticação é uma das funcionalidades mais expostas a tentativas repetidas de acesso, uma vez que usuários não autenticados podem enviar credenciais inválidas ao servidor. Um número elevado dessas requisições pode aumentar o processamento necessário para verificar senhas e consultar o banco de dados.

No código examinado, a rotina de autenticação possui um mecanismo de limitação de tentativas que considera perfil, endereço IP e e-mail. Os controles utilizam uma janela de 15 minutos e retornam o código HTTP `429` quando o limite é atingido. Essa implementação reduz o risco de abuso concentrado contra um mesmo conjunto de identificação, embora não elimine ataques distribuídos ou limitações de recursos da infraestrutura.

É importante verificar, durante testes controlados, se os bloqueios são aplicados antes da autenticação e se novas tentativas não impedem permanentemente o acesso de usuários legítimos.

### 12.2. Análise do envio de mensagens

<!-- INSERIR PRINT REAL: tela de mensagens e, se possível, resposta de limite em ambiente de teste. -->

O sistema de mensagens permite a comunicação entre usuários, empresas e profissionais. Por depender de requisições ao servidor e de operações de escrita no banco de dados, esse mecanismo pode ser alvo de envio excessivo de conteúdo.

No backend analisado, há uma rotina de limitação de mensagens autenticadas que contabiliza requisições por conta em uma janela de 60 segundos e prevê a resposta HTTP `429` quando o número de envios supera 30 nesse período.

Essa proteção contribui para impedir abusos simples, mas não deve ser confundida com uma garantia de disponibilidade. Como o armazenamento dos contadores depende de arquivos temporários locais, a resistência a falhas de escrita, múltiplas instâncias e consumo total dos recursos do servidor deve ser avaliada separadamente.

### 12.3. Análise das requisições entre React e PHP

<!-- INSERIR PRINT REAL: aba Rede/Network do navegador com uma requisição legítima; ocultar cookies, tokens e identificadores sensíveis. -->

As interfaces React encaminham requisições aos endpoints PHP para consultar, cadastrar, editar e gerenciar informações. Um agente mal-intencionado pode tentar repetir chamadas à API em frequência elevada, contornando as restrições disponíveis na interface.

Por essa razão, o controle de disponibilidade deve existir no servidor, independentemente da tela utilizada. Recomenda-se limitar operações custosas, definir limites de tamanho das requisições, estabelecer tempos máximos de processamento e observar o comportamento das consultas realizadas no MariaDB.

Na implementação inspecionada, o serviço de auditoria identifica picos de operações `POST` registradas e pode gerar alertas de segurança quando são contabilizadas 60 ou mais operações em cinco minutos pela mesma origem. Esse mecanismo serve à **detecção**, não necessariamente ao bloqueio automático de todas as requisições.

### 12.4. Análise da recuperação e confirmação de e-mail

<!-- INSERIR PRINT REAL: tela de recuperação ou confirmação de cadastro, sem mostrar links contendo tokens. -->

O SIGMA utiliza e-mail em operações como recuperação de senha e confirmação de cadastro. Solicitações excessivas podem consumir recursos do servidor e gerar volume indesejado de mensagens enviadas pelo serviço de correio eletrônico.

Nesse cenário, é necessário avaliar a presença de limites por conta, origem e intervalo de tempo, além da possibilidade de impedir reenvios sucessivos e tentativas de exploração dos links de confirmação. Mensagens de erro devem evitar exposição desnecessária sobre a existência de contas.

A existência do Gmail OAuth 2.0 demonstra a integração de envio de mensagens, mas não comprova, isoladamente, a resistência do fluxo a ataques de negação de serviço.

### 12.5. Análise da infraestrutura Apache e MariaDB

<!-- INSERIR PRINT REAL: painel do XAMPP com Apache e MariaDB em execução, sem divulgar configurações sensíveis. -->

A disponibilidade do SIGMA depende também dos recursos físicos e lógicos do ambiente de hospedagem. Mesmo quando o PHP aplica limites a determinadas ações, a saturação de conexões HTTP, processos do Apache ou consultas SQL pode comprometer o funcionamento da plataforma.

É recomendável estabelecer limites de conexões, configurar adequadamente os tempos de execução, monitorar o uso de CPU, memória e banco de dados, e manter cópias de segurança testadas. O ambiente local XAMPP utilizado no desenvolvimento não equivale a uma infraestrutura de produção preparada para resistir a ataques volumétricos.

### 12.6. Análise do monitoramento e dos alertas de segurança

<!-- INSERIR PRINT REAL: painel administrativo de alertas, com dados de teste ou dados pessoais ocultados. -->

A identificação de tentativas anormais é importante para responder a incidentes de indisponibilidade. Registros que indiquem falhas repetidas de login, requisições negadas ou picos de operações podem auxiliar os administradores a reconhecer padrões de abuso.

O código analisado contém geração de alertas associados a falhas de autenticação, requisições negadas e picos de operações. Esses mecanismos ampliam a capacidade de observação do sistema, mas devem ser complementados por monitoramento da infraestrutura e procedimentos de resposta a incidentes.

## 13. Medidas de prevenção e mitigação

Com base na análise da categoria *Denial of Service*, destacam-se as seguintes medidas:

- **Limitação de tentativas de autenticação:** restringir repetições excessivas de login, utilizando respostas HTTP adequadas e períodos de espera.
- **Controle de envios:** limitar a frequência das mensagens e das solicitações de e-mail.
- **Proteção dos endpoints:** aplicar regras de limitação e validação no servidor, sem depender exclusivamente da interface React.
- **Monitoramento e alertas:** registrar comportamentos anormais para investigação administrativa.
- **Otimização das consultas:** revisar índices, paginação e limites de consultas MariaDB.
- **Configuração da infraestrutura:** ajustar limites de conexões, tempo de execução e consumo de recursos.
- **Recuperação operacional:** manter backups testados e procedimentos para retomada do serviço.
- **Testes controlados:** verificar limitações e recuperação do serviço em ambiente autorizado, evitando testes volumétricos em produção.

As medidas já presentes no código precisam ser verificadas em execução para confirmar sua eficácia diante de situações reais de sobrecarga e indisponibilidade.

## 14. Conclusão

A análise da categoria *Denial of Service* permitiu identificar riscos relacionados à disponibilidade do SIGMA, especialmente nas operações de autenticação, mensagens, recuperação de conta e comunicação entre o frontend React e os endpoints PHP.

A inspeção do código demonstrou a existência de controles de limitação de tentativas de login, controle do envio de mensagens e geração de alertas para comportamentos anormais. Entretanto, esses recursos não garantem, por si só, a continuidade do serviço diante de ataques distribuídos ou de saturação da infraestrutura Apache/MariaDB.

Assim, a aplicação do STRIDE contribui para orientar melhorias na disponibilidade, no monitoramento e na capacidade de resposta a incidentes, destacando a importância de testes seguros e acompanhamento contínuo da aplicação.

---

## 15. E — Elevation of Privilege (Elevação de Privilégio)

O *Elevation of Privilege*, ou elevação de privilégio, ocorre quando um indivíduo obtém permissões superiores às que lhe foram atribuídas, passando a executar operações reservadas a outros usuários ou a administradores.

A principal propriedade de segurança relacionada a essa ameaça é a **autorização**, associada ao princípio do menor privilégio: cada conta deve acessar somente os recursos necessários às suas funções.

No SIGMA, essa ameaça merece atenção devido à separação entre usuários, empresas, profissionais e administradores. Uma falha no controle de acesso pode permitir que um perfil comum execute funções administrativas, altere anúncios de terceiros, consulte conversas alheias ou realize operações fora de suas permissões.

### 15.1. Análise da separação entre os perfis da plataforma

<!-- INSERIR PRINTS REAIS: dashboards de usuário, empresa, profissional e administrador, preferencialmente em uma sequência de imagens. -->

O SIGMA apresenta páginas e funcionalidades específicas para cada perfil. Essa diferenciação facilita o uso da plataforma, mas a ocultação de botões e rotas na interface não constitui uma barreira de segurança suficiente.

As permissões devem ser verificadas em cada operação pelo backend PHP. No código examinado, existe uma rotina que compara o perfil e o identificador recebidos com a identidade registrada na sessão autenticada, recusando o acesso quando essas informações não correspondem.

Essa verificação contribui para o isolamento entre contas, embora cada endpoint ainda precise ser analisado individualmente para assegurar que utilize os controles corretos.

### 15.2. Análise do acesso às funcionalidades administrativas

<!-- INSERIR PRINT REAL: painel administrativo e resposta HTTP de uma tentativa autorizada de teste com conta comum; não expor sessão. -->

O acesso administrativo permite consultar registros de segurança, investigar incidentes e executar operações de gerenciamento sobre outras contas. Por isso, o comprometimento dessas permissões pode gerar impactos significativos.

Na versão analisada, a API de auditoria e a API de incidentes invocam uma verificação de perfil administrativo no servidor. A ausência da identidade administrativa leva à rejeição com HTTP `403`.

Operações críticas de contenção também exigem confirmação de senha administrativa. Esse requisito fornece uma camada adicional de proteção, mas sua eficácia depende da autenticação correta, do uso apropriado do MFA e da proteção da sessão do administrador.

### 15.3. Análise da edição e propriedade dos anúncios

<!-- INSERIR PRINT REAL: tela de gerenciamento de anúncios de empresa/profissional e evidência da tentativa negada com duas contas de teste. -->

Empresas e profissionais podem criar e gerenciar anúncios próprios. Uma tentativa de elevação de privilégio pode ocorrer quando um participante manipula o identificador do anúncio ou do proprietário para editar recursos de outra conta.

O backend possui uma rotina de validação dos campos de proprietário que verifica se o solicitante corresponde ao perfil e identificador associados à operação. Entretanto, a presença dessa rotina não comprova automaticamente que todos os fluxos de anúncios a utilizem de maneira correta.

O teste apropriado consiste em autenticar duas contas de teste distintas e verificar se uma delas é impedida de alterar o anúncio pertencente à outra. A validação deve ocorrer no servidor e o registro original deve permanecer inalterado.

### 15.4. Análise do sistema de mensagens

<!-- INSERIR PRINT REAL: lista de conversas de uma conta de teste e requisição de acesso negada a conversa de outra conta, com identificadores ocultados. -->

As mensagens são informações privadas compartilhadas entre participantes autorizados. Uma falha de autorização pode permitir que uma conta consulte uma conversa de terceiros ou envie mensagens utilizando a identidade de outro perfil.

O código examinado aplica verificações de identidade antes de determinadas operações de mensagens, diferenciando usuários, empresas e profissionais. Também apresenta consultas destinadas a verificar a participação nas conversas.

É necessário testar os dois níveis de autorização: a identidade da conta que realiza a requisição e o vínculo efetivo dessa conta com a conversa consultada.

### 15.5. Análise de sessões e revogação de acesso

<!-- INSERIR PRINT REAL: página Minhas Sessões ou registro de revogação, sem revelar cookies ou tokens. -->

A manutenção indevida de uma sessão pode permitir que um participante continue acessando recursos após bloqueio ou encerramento do acesso.

A versão analisada consulta registros de sessão no MariaDB para verificar revogação, validade e atividade. Também inclui a consulta aos bloqueios temporários de contas associados a incidentes de segurança.

Esses controles reduzem o risco de acesso persistente por contas bloqueadas. Entretanto, a verificação prática exige utilizar uma conta de teste, revogar sua sessão e confirmar que operações protegidas subsequentes sejam recusadas.

### 15.6. Análise da proteção CSRF e de operações críticas

<!-- INSERIR PRINT REAL: resposta à operação sem token CSRF, sem exibir o token legítimo. -->

Operações que modificam informações precisam garantir que a requisição tenha origem em uma sessão autorizada e cumpra as verificações exigidas para a ação.

No backend examinado, a rotina de proteção CSRF compara o token recebido no cabeçalho com o token associado à sessão. A API administrativa de incidentes exige essa verificação para operações `POST`.

A proteção CSRF não substitui o controle de autorização, mas o complementa, reduzindo o risco de execução indevida de ações na sessão de um participante autenticado.

### 15.7. Análise do princípio do menor privilégio no MariaDB

<!-- INSERIR PRINT REAL: evidência das permissões da conta técnica de banco, ocultando credenciais. -->

As permissões da conta técnica utilizada pelo PHP para acessar o MariaDB devem ser limitadas às operações necessárias. Uma conta com privilégios administrativos completos amplia o impacto de eventuais vulnerabilidades nos endpoints.

Recomenda-se empregar um usuário específico da aplicação, controlar permissões por banco e revisar acessos administrativos. Também é necessário restringir consultas e modificações a registros pertencentes ao solicitante autenticado.

A inspeção das rotinas de autorização do PHP não confirma as permissões efetivamente configuradas no servidor MariaDB, que precisam ser verificadas separadamente.

## 16. Medidas de prevenção e mitigação

A categoria *Elevation of Privilege* evidencia a importância de combinar os seguintes controles:

- **Autorização no servidor:** verificar perfil e identidade autenticada em todos os endpoints protegidos.
- **Controle de propriedade:** confirmar a titularidade de anúncios, avaliações, perfis e participação em conversas.
- **Restrição administrativa:** exigir autenticação administrativa e confirmação adicional para operações críticas.
- **Gerenciamento de sessões:** verificar validade e revogação antes da execução de ações protegidas.
- **Proteção contra CSRF:** validar tokens para operações que alteram informações.
- **Menor privilégio:** limitar as permissões da aplicação e da conta de banco de dados.
- **Auditoria de acessos negados:** registrar tentativas não autorizadas sem expor informações sensíveis.
- **Testes entre perfis:** comparar o comportamento de usuários, empresas, profissionais e administradores em operações equivalentes.

A existência de rotinas de autorização deve ser complementada por testes específicos em cada endpoint, incluindo tentativas de manipulação de identificadores e acesso direto às APIs.

## 17. Conclusão

A análise da categoria *Elevation of Privilege* permitiu identificar riscos decorrentes da separação de permissões entre os diferentes perfis do SIGMA e das operações administrativas da plataforma.

A inspeção do código revelou mecanismos de verificação da identidade autenticada, restrição de APIs administrativas, controle de propriedade, proteção CSRF e verificação de sessões revogadas. Esses mecanismos representam medidas relevantes de mitigação, mas não comprovam a ausência de falhas em todos os fluxos da aplicação.

Dessa forma, o STRIDE contribui para orientar a validação do controle de acesso e do princípio do menor privilégio, fortalecendo a proteção de informações, anúncios, mensagens e funções administrativas.