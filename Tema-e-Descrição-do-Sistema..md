Tema e Descrição do Sistema.

(Apresentação do tema e Descrição do Sistema)[#]

### **1. O tema do Sistema:**
_Identifique um problema real que pode ser solucionado por meio de um sistema web. Justifique a escolha do tema, explicando sua relevância e impacto._

O tema do projeto é o TaTool, ela é uma Ferramenta para registro e controle de agendamentos de sessões de tatuagem. O tema foi escolhido com o objetivo de facilitar o controle das sessões.

### **2. Descrição do Sistema:**
_Defina quais serão as funcionalidades principais do sistema. Explique de forma clara o que o sistema irá realizar e como ele ajudará a solucionar o problema identificado._

Login: Como serão 3 tipos diferentes de usuários e é um sistema administrativo, será utilizado uma tela de login, onde o usuário pode logar no sistema, ou pode escolher se registrar no sistema

Registro: O usuário possui a possibilidade de registrar na plataforma ou como usuário normal, ou como tatuador, cada formulário ira ser diferente devido aos seus papeis diferentes no sistema.

Home: Tela inicial da aplicação, irá diferenciar para cada tipo de usuário.

Agendamentos - O sistema terá um sistema de agendamento, onde no caso usuários podem agendar sessões com o tatuador, porem o tatuador pode ou não aprovar esses agendamentos, ou seja, para uma tarde de um dia, o tatuador pode ter 5 pedidos de agendamento, onde ele pode aprovar 1 ou mais conforme o tempo da sessão, ele pode negar o/os pedidos e ele pode enviar para o usuário novamente uma sugestão de outro horário, onde ele pode aceitar ou não.

Perfil Tatuador - O perfil do tatuador deve ser o local onde os usuários possam ter todas as informações necessárias sobre ele, como o endereço de atendimento, se pertence a um estúdio e a qual estúdio de tatuagem, caso sim em que sala ele se encontra, Foto de perfil, Imagens de seus trabalhos.

Cadastro de usuários/Gerenciamento de Perfis:

### **3. Impacto Esperado:**
_Discuta os benefícios que o sistema trará para os usuários e para a organização ou comunidade onde ele será aplicado. Como ele impactará o dia a dia das pessoas envolvidas?_



Ele ira tornar o agendamento e controle da agenda mais dinâmico, pois hoje tatuadores podem ter agendas muito extensas, onde a mesma pode estar cheia por meses, ou seja, para ter um controle melhor sobre 

### **4. Requisitos Técnicos:**

**PHP** - O PHP será usado com o foco no back-end, com os recursos disponibilizados na sala de aula com o framework desenvolvido dentro da sala de aula no padrão MVC.

**Bootstrap/TailWind/HTML-CSS puro** - Como não é o foco da disciplina o framework front-end, deixei ele para ser escolhido no momento da implementação, onde bootstrap é o conforto, tailwind para testar a técnologia e HTML-CSS puro para não fugir do foco da aplicação.

**MySQL** - Escolhido por ser compatível tanto com o PHP, quanto ao modelo de CRUD

**Docker** - Para facilitar o desenvolvimento em diferentes sistemas, onde caso você tenha o docker instalado, só precisa virtualizar a imagem e começar a desenvolver.