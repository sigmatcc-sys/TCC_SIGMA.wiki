# Modelagem de Ameaças STRIDE — Spoofing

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

A tela de autenticação do SIGMA permite que os participantes informem suas credenciais para acessar as funcionalidades relacionadas aos respectivos perfis. O processo envolve o envio das informações ao servidor, responsável por verificar os dados e determinar o resultado da autenticação.

Essa interface representa um dos principais pontos de atenção relacionados ao *Spoofing*, uma vez que um indivíduo que obtenha as credenciais legítimas de outra pessoa poderá tentar utilizá-las para acessar indevidamente sua conta.

Para reduzir esse risco, é necessário garantir que o servidor valide corretamente as credenciais, rejeite informações inválidas e impeça que a identificação do usuário dependa exclusivamente de dados manipuláveis na interface.

Também é importante verificar o gerenciamento das sessões e a proteção das informações utilizadas para manter a autenticação.

### 3.2. Análise do cadastro de usuários, empresas e profissionais

O SIGMA disponibiliza diferentes modalidades de cadastro, permitindo registrar contas de usuários, empresas e profissionais. Durante esse processo, são fornecidas informações utilizadas para identificar os participantes e estabelecer suas respectivas modalidades de acesso.

A ameaça de falsificação de identidade pode ocorrer quando um indivíduo utiliza informações de terceiros para criar contas fraudulentas ou tenta registrar um perfil com dados que não lhe pertencem.

Nesse contexto, é necessário avaliar a validação dos campos obrigatórios, a identificação de cadastros duplicados e a associação correta entre as informações registradas e as contas autenticadas.

Além disso, a atribuição das permissões deve ser realizada de maneira controlada pelo servidor, impedindo que a manipulação dos dados enviados durante o cadastro permita a obtenção de privilégios administrativos.

### 3.3. Análise da autenticação administrativa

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

A comunicação entre as interfaces React e o servidor PHP do SIGMA ocorre por meio de requisições utilizadas para consultar, cadastrar, atualizar e gerenciar informações.

Durante essas operações, determinados dados podem identificar o usuário responsável pela solicitação ou o registro que será consultado ou modificado.

Uma vulnerabilidade pode ocorrer caso o servidor aceite um identificador enviado pela interface como prova suficiente da identidade do solicitante. Nesse cenário, um indivíduo poderia modificar parâmetros de uma requisição para tentar acessar ou alterar informações pertencentes a outra conta.

Por esse motivo, a autenticação deve ser verificada pelo servidor, e a autorização deve considerar a identidade efetivamente autenticada antes de permitir operações relacionadas a perfis, anúncios, avaliações e mensagens.

Essa verificação é essencial para impedir que a manipulação de parâmetros resulte na utilização indevida da identidade de outro participante.

### 3.6. Análise dos mecanismos de mensagens e anúncios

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