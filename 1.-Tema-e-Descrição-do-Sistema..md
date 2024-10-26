[Vídeo apresentação do tema](https://youtu.be/yhckOQxUh_Y)

### **1. O tema do Sistema:**

O tema do projeto é o TaTool, ela é uma ferramenta para registro e controle de agendamentos de sessões de tatuagem. O tema foi escolhido com o objetivo de solucionar os problemas de comunicação entre cliente e tatuador. Para marcar uma sessão de tatuagem, é um trabalho extenso que envolve as duas entidades se comunicarem uma com a outra manualmente através de texto, e o controle desses agendamentos é feito de forma manual, muitas vezes até por mensagem, o que pode resultar em conflito de agenda, falta de organização e ociosidade por parte do tatuador.

A solução foi trazer uma ferramenta que exerce o controle da agenda do tatuador, onde o permitindo os clientes a marcar sessões sem extensas comunicações, facilitando o fluxo e gestão tanto do cliente como do tatuador.

### **2. Descrição do Sistema:**

O TaTool será dividido em entre a área de acesso dos clientes e tatuadores, onde suas permissões e funcionalidades diferem devido as suas funções.

**Login** - Haverá uma tela de login, onde os dois tipos de usuários poderão acessar suas áreas.

**Registro** - O processo de registro será customizado para os dois perfis
- **Cliente** - Poderá criar uma conta padrão para agendar sessões e visualizar tatuadores.
- **Tatuador** - Terá um formulário mais completo já que é a entidade principal da aplicação e também para incluir informações como estúdio onde trabalha, estilo de tatuagem, e foto de perfil, entre outros dados.

**Home** - Tela inicial da aplicação será dinâmica, diferenciando para cada tipo de usuário. Para o cliente deve exibir sugestões de tatuadores, e para os tatuadores um painel gerencial que exibe o controle dos agendamentos e as solicitações de agendamentos pendentes.

**Agendamentos** - Clientes podem agendar sessões de tatuagem, selecionando data, horário, local do corpo e o tamanho. O tatuador pode aprovar os pedidos, negar,  ou sugerir um novo horário com base na sua agenda. Organizando assim sua agenda.

**Perfil Tatuador** - O perfil do tatuador deve ser o local onde as informações necessárias sobre ele devem estar descritas, como o endereço de atendimento, se pertence a um estúdio, foto de perfil, imagens de seus trabalhos e avaliações.

### **3. Impacto Esperado:**
Hoje o sistema conta com duas entidades principais, que é o cliente e o tatuador, vamos separar o que é o beneficial de cada entidade:

**1. Clientes**
- Facilidade no agendamento: Com o foco no agendamento, o tatool torna simples o agendamento, pois só com alguns cliques você tem um agendamento de sessão, onde você consegue descrever e informar quando será a sessão como será.
- Acesso a novos tatuadores: Consiga visualizar vários tatuadores, vendo os seus trabalhos e escolhendo o estilo que mais combina com você.

**2. Tatuadores**
- Organização dos agendamento: Agora será possível o tatuador ter acesso a todos os seus agendamentos, assim tendo controle total dos horário, tendo completo controle do tempo, aprovando ou sugerindo novos horários de forma dinâmica.
- Visibilidade: Os tatuadores poderão exibir seus trabalhos no perfil, mostrando as suas habilidades e atraindo novos clientes.

Facilitar a comunicação entre cliente e tatuador é a missão da plataforma.

### **4. Requisitos Técnicos:**

**PHP** - O PHP será usado com o foco no back-end, com os recursos disponibilizados na sala de aula com o framework desenvolvido dentro da sala de aula no padrão MVC.

**Bootstrap/TailWind/HTML-CSS puro** - Como não é o foco da disciplina o framework front-end, deixei ele para ser escolhido no momento da implementação, onde bootstrap é o conforto, tailwind para testar a técnologia e HTML-CSS puro para não fugir do foco da aplicação.

**MySQL** - Escolhido por ser compatível tanto com o PHP, quanto ao modelo de CRUD

**Docker** - Para facilitar o desenvolvimento em diferentes sistemas, onde caso você tenha o docker instalado, só precisa virtualizar a imagem e começar a desenvolver.

**PHPUnit** - Ferramenta para testes unitários no PHP, permite a criação de testes automatizados, detectando e corrigindo falhas.