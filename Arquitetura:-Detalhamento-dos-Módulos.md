# Detalhamento dos Módulos
## Camada de Visualização

A camada de Visualização é subdivida em três módulos: Navegação, Contas e localização. Todos esses módulos ficam contidos dentro de uma Visualização Principal, que acompanha o usuário para onde ele for na aplicação.

O módulo de Navegação é subdividido nas partes Página Inicial busca, Notificações e Mensagens. Essas partes não necessariamente são separadas umas das outras: elas foram assim divididas porque lidam, cada uma, com conceitos particulares que merecem uma especialização maior. As partes também podem incluir mais de um componente ou página (relacionados entre si). As partes de Notificação e Mensagem não constituiem páginas completas, mas apenas abas onde o usuário pode ver suas notificações e interagir com outros usuários por meio de mensagens, respectivamente.

O módulo Contas é subdivido nas partes Transações e Perfil. A parte de Transações é responsável pelas visualizações centradas no histórico de transações do usuário enquanto que a parte de Perfil abarca a exibição de informações de conta do usuário e de suas configurações.

Os módulos não se comunicam entre si diretamente, porém partes do mesmo módulo podem interagir umas com outras sem um intermediário. A comunicação entre módulos diferentes, caso necessário, se dá pelo intermédio da Visualização Principal.

## Camada da Lógica

Os módulos da camada Lógica correspondem às principais classes de dados do produto. Cada um deles é responsável pela lógica relacionada àquela classe específica. Eles todos fazem parte de uma estrutura Lógica maior, que é responsável por, então, distribuir suas verificações e operações aos módulos adequados e, então, comunicar-se com a camada de Visualização ou a camada de Dados ou receber os resultados dos módulos.

## Camdada de dados

A camada de Dados é bem mais atômica que as outras duas. Embora o banco de dados esteja dividido de forma similar à da camada Lógica, toda a comunicação com este por uma api através do backend.

### Padrões de Projetos

A interface da camada de visualização podemos ter dois tipos de usuários os técnicos e clienetes, então usaremos o factory method para gerar essas classes referentes aos usuários.

## Detalhes da Implementação
### Diagrama Geral

Conforme explicado na página da Visão Geral, a aplicação é dividida em três camadas principais: Camada de Visualização, Camada da Lógica e Camada de Dados. No diagrama acima a Camada da Lógica encontra-se na parte direita, envolta por uma elipse amarela, enquanto que a Camada de Dados é representada pela classe de cor laranja, Firebase.js, no centro e na parte esquerda se encontra a Camada de Visualização.

### Diagrama da Camada da Lógica

### Diagrama da Camada de Visualização

### Navegação

### Contas 