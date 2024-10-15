## Tema
TaTooL - Ferramenta para registro e controle de agendamentos de sessões de tatuagem.

## Observações
- O código deve ser escrito em inglês.
- Não serão aceitos trabalhos que usem frameworks prontos. 
- O projeto deve seguir o modelo proposto na disciplina.
- Caso a entrega seja rejeitada, o aluno terá o prazo de uma semana para ajustar o item de entrega, se não o fizer, a entrega é invalidada, sendo atribuído nota zero.

## Tecnologias
O projeto deve ser implementado utilizando as seguintes tecnologias:
- **Docker**: Todo projeto deve ser desenvolvido usando o Docker e Docker Compose.
- **Github**: Deve trabalhar com Pull Requests (PR), e realizar o CI da aplicação usando o Github Actions e o README do projeto deve conter as seguintes seções:  
1. Descrição do projeto;
2. Como executar o projeto;
3. Como contribuir;
4. Licença;
- GitHub Projects: Para realizar o gerenciamento do projeto, tasks e etc.
- **PHP**: Deve ser usado o PHP de maneira orientada a objetos com o padrão MVC, e com o mini-frameworkdesenvolvido em sala de aula.
**Testes**: Testes automatizados através da ferramenta PHPUnit.

## Requisitos do Sistema
O sistema deve ter no mínimo os seguintes requisitos:
1. Uma área administrativa restrita.
2. Uma área de usuário restrita.
3. No mínimo um CRUD (CREATE, RETRIVE, UPDATE, DELETE).
4. Deve existir pelo menos uma relação 1xN.
5. Deve existir pelo menos uma relação NxN.
6. Upload de Imagem.
7. O sistema deve fazer uso dos seguintes tipos de campos:
- - Input, text, e-mail, password, date, file
- - Select
- - Checkbox
- - Radio
8. Deve ter pelo menos uma requisição usando Ajax.
9. Validações tanto de acesso quanto de formulários.
10. O sistema de estar devidamente testado com o uso do PHPUnit, conforme exemplos da aula.

## Entregas

### [Entrega 1](Entrega-1): Tema e Descrição do Sistema.

Nesta etapa o aluno/equipe deve definir os seguintes tópicos:
**1. O tema do Sistema:**
Identifique um problema real que pode ser solucionado por meio de um sistema web. Justifique a escolha do tema, explicando sua relevância e impacto.

**2. Descrição do Sistema:**
Defina quais serão as funcionalidades principais do sistema. Explique de forma clara o que o sistema irá realizar e como ele ajudará a solucionar o problema identificado.

**3. Impacto Esperado:**
Discuta os benefícios que o sistema trará para os usuários e para a organização ou comunidade onde ele será aplicado. Como ele impactará o dia a dia das pessoas envolvidas?

**4. Requisitos Técnicos:**
Especifique as tecnologias que serão utilizadas no desenvolvimento, como linguagens de programação, frameworks, bibliotecas e banco de dados. Justifique suas escolhas.

**⇒ O que devo entregar:**

Como entrega, o aluno/equipe deve criar um repositório no GitHub com um Wiki para o projeto. O Wiki deve conter uma página com a descrição de todos os itens solicitados e um vídeo (link para YouTube) apresentando o sistema conforme os tópicos solicitados.

**⇒ Avaliação:**

- Qualidade e estrutura da página.
- - Organização e Clareza: A página apresenta as informações de forma clara, estruturada e de fácil navegação?
- - Divisão de seções: As diferentes seções do projeto (tema, descrição, requisitos técnicos, impacto) estão bem divididas e visíveis?
- - Coesão visual: O layout da página é consistente, com bom uso de espaçamento, cabeçalhos e formatação?
- Coerência do conteúdo apresentado.
- - Alinhamento com o tema: O conteúdo corresponde ao tema escolhido e ao problema proposto para solução?
- - Consistência técnica: Os termos e conceitos técnicos estão coerentes e alinhados com as tecnologias mencionadas?
- - Relevância: O conteúdo está focado nos requisitos e objetivos do projeto, evitando informações irrelevantes ou fora do escopo?
- Qualidade e organização do vídeo.
- - Clareza da apresentação: O vídeo é claro na apresentação dos pontos principais do sistema, com uma explicação objetiva e fácil de entender?
- - Estrutura e fluxo: O vídeo segue uma sequência lógica, apresentando o sistema de maneira organizada e fluente?
- - Qualidade técnica: O vídeo tem boa qualidade de áudio e imagem, sem ruídos ou interferências que prejudiquem a compreensão?

ATENÇÃO: Todos os membros da equipe devem aparecer no vídeo, alunos que não estiverem no vídeo não receberão a nota da entrega.

### Entrega 2: Diagrama de Atividades
Diagrama de Atividades é um tipo de diagrama da UML (Unified Modeling Language) utilizado na engenharia de software para modelar o fluxo de atividades de um sistema ou processo. Ele representa a sequência de ações, decisões e interações entre diferentes componentes de um sistema, oferecendo uma visão clara de como tarefas são executadas e como as diferentes atividades estão interconectadas.


Vejamos um exemplo de diagrama de atividades da UTFPR para entrega da versão final do TCC:
![image](https://github.com/user-attachments/assets/d71d1f64-3bfa-4e34-bee0-4b81947e26c5)

Perceba que nesse diagrama temos 4 atores e ações em sequência que cada um deve realizar.


Assim, nessa etapa o aluno/equipe deve fazer os diagramas de atividades do sistema proposto.


⇒ O que devo entregar:

Uma página no Wiki do repositório do aluno contento:
Os diagramas de atividades.
Um vídeo (YouTube) explicando os diagramas.

⇒ Avaliação:

Convenção para desenvolvimento dos diagramas.
Qualidade, coerência dos diagramas.
Qualidade e organização do vídeo.
Clareza da apresentação: O vídeo é claro na apresentação detalhadamente cada um dos diagramas com uma explicação objetiva e fácil de entender?
Estrutura e fluxo: O vídeo segue uma sequência lógica, apresentando os diagramas de maneira organizada e fluente?
Qualidade técnica: O vídeo tem boa qualidade de áudio e imagem, sem ruídos ou interferências que prejudiquem a compreensão?

### Entrega 3: Modelagem do Banco de Dados

Nesta etapa o aluno/equipe deve realizar a modelagem do banco de dados do sistema proposto. O Diagrama Entidade relacionamento, deve conter:

Entidades.
Relacionamentos e cardinalidades.
Atributos com seus tipos.

⇒ O que devo entregar:

Uma página no Wiki do repositório do aluno contento o modelo entidade e relacionamento do sistema proposto e um vídeo (YouTube) explicando como o banco cumpre os requisitos propostos por esse projeto.

⇒ Avaliação:

A modelagem do banco de dados está no padrão correto.
O aluno/equipe deve explicar como a modelagem do banco de dados cumpre os requisitos. Não focar na leitura da modelagem, mas sim como ela resolve o problema proposto. Para cada requisito, o aluno de explicar como o banco proposto, permite cumprir o requisito.
Qualidade e organização do vídeo.
Clareza da apresentação: O vídeo é claro na apresentação detalhadamente os protótipos com uma explicação objetiva e fácil de entender?
Estrutura e fluxo: O vídeo segue uma sequência lógica, apresentando os protótipos de maneira organizada e fluente?
Qualidade técnica: O vídeo tem boa qualidade de áudio e imagem, sem ruídos ou interferências que prejudiquem a compreensão?

Padrão para nomes de tabelas e atributos.

Tudo em inglês.
Nomes de tabelas devem ser no plural, e ter nome que representam de maneira significativa os dados salvos

|      Correto       |  Incorreto  |
| ------------------ | ----------- |
|       users        |    user     |
| product_categories | categories  |

Chaves primárias: Deve ser nomeada somente como id

Chaves estrangeiras

Deve ser nomeada com o nome da tabela que referencia no singular, seguido de, seguido da coluna referenciada. Por exemplo, user_id.

### Entrega 4: Sistema
Nesta etapa, a equipe deve entregar o sistema funcional, com todas as suas principais funcionalidades implementadas.

A entrega será dividida em 6 etapas, que incluem:

- Área administrativa e área do usuário, com funcionalidades de login e logout;
- CRUD completo do sistema (Create, Read, Update, Delete);
- Implementação de uma relação 1xN entre entidades;
- Implementação de uma relação NxN entre entidades;
- Upload de imagem para a aplicação;
- Uso de Ajax para melhorar a interatividade da interface.

Para cada uma dessas etapas, o aluno deve produzir um vídeo explicativo e disponibilizá-lo no wiki do repositório. O vídeo deve abordar os seguintes pontos:

1. Apresentação da funcionalidade: Descrever o objetivo da funcionalidade e sua importância dentro do sistema.
2. Demonstração prática no sistema: Mostrar passo a passo como a funcionalidade funciona na aplicação, incluindo validações e mensagens de erro ou sucesso.
3. Exposição do código: Apresentar e explicar todo o código responsável pelo funcionamento da funcionalidade.
4. Testes realizados: Demonstrar os testes desenvolvidos, mostrando como cada funcionalidade foi testada para garantir seu correto funcionamento.

⇒ **O que devo entregar:** Vídeo explicativo disponibilizado no Wiki do repositório

⇒ **Avaliação:** Cumprimento dos 4 pontos citados acima.