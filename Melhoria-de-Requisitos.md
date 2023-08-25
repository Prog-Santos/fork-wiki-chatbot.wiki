O seguinte fluxo de processo será adotado para melhoria de requisitos do chatbot:
* Listar Limitações: busca identificar as limitações existentes no chatbot para compreender onde estão os pontos fracos ou as áreas que precisam de melhoria.
* Classificar Limitações: busca distinguir limitações ou melhorias relacionadas a requisitos completamente novos ou funcionalidades pré-existentes que precisam ser melhoradas.
* Decompor: busca detalhar as limitações para entender se elas representam um único requisito ou se podem ser divididas em vários requisitos menores. 
* Criação de Quadro de Funcionalidades: busca organizar e representar visualmente os requisitos após a análise das limitações, permitindo a adição de novas funcionalidades ao sistema.
* Modelagem Inicial de Diálogos: visa refinar os requisitos e entender como eles serão implementados na interação do chatbot com os usuários. Poderá ser realizada a partir de análise documental, casos de teste, histórias de usuários e outros métodos de elicitação.

#### Limitações do bot
* Baixo repertório para assuntos relacionados à instituição e de âmbito geral
* Não têm integração com outros aplicativos de mensagens.
* Não reconhece mais de uma solicitação por mensagem. Exemplo: qual o número de contato da coordenação e do centro acadêmico?
* Não realiza desambiguação de solicitação de lugares em frases que mencionam mais de um local. Exemplo: onde fica o posto da unifap? (Posto e unifap podem ser considerados locais diferentes).
* Não envia notificações personalizadas sobre o curso ou universidade
* O chatbot tem apresentado demora ou lentidão na resposta para alguns usuários
* Não tem app próprio.

#### Classificação e decomposição de limitações

##### Requisitos novos
* Baixo repertório para assuntos relacionados à instituição e de âmbito geral.
  - Adição de diálogos para dúvidas sobre recursos do SIGAA
    - Portal do Docente
    - Portal do Discente
  - Adição de diálogos para dúvidas sobre o curso respondidas a partir do Blog
  - Responder dúvidas sobre critérios para perda de vaga
  - Responder dúvidas sobre Atividades Complementares
  - Integrar chatbot a LLM
* Não têm integração com outros aplicativos de mensagens.
  - Integrar chatbot ao whatsapp via configurações do próprio framework.
  - Integrar chatbot ao facebook messenger via configurações do próprio framework.
* Não tem app próprio.
  - Implementar aplicativo próprio que permita aos usuários interagir com o sistema de forma nativa em sistemas operacionais móveis (iOS e Android).


##### Requisitos pré-existentes
* Não reconhece mais de uma solicitação por mensagem. Exemplo: qual o número de contato da coordenação e do centro acadêmico?
* Não realiza desambiguação em frases que mencionam mais de um local.  Exemplo: onde fica o posto da UNIFAP? (Posto e UNIFAP podem ser considerados locais diferentes).
* Não responde dúvidas sobre todos os locais da universidade.
* Não envia notificações personalizadas sobre o curso ou a universidade.
  - O chatbot deve enviar notificações sobre as últimas notícias publicadas no blog do curso
* O chatbot tem apresentado demora ou lentidão na resposta para alguns usuários
  - Definir alertas automáticos para tempo de resposta
  - Definir alertas automáticos para renovação de licença
* O sistema deve utilizar informações públicas ou que passaram por triagem ou curadoria de seus usuários. Caso estas informações estejam sob uma licença Creative Commons, deve-se informar o autor ou referência a fonte.

#### Quadro de funcionalidades para melhoria de requisitos

Administração | Professores | Acadêmicos | Desenvolvedor
-- | -- | -- | --
**ER1 (RF2) - Responder diretamente dúvidas sobre o curso a partir de dados encontrados no blog ou enviar os links das páginas específicas do blog que respondam às demandas dos usuários. | **ER2 (RF5) - Responder dúvidas sobre uso do SIGAA para professores | **ER3 (RF5) - Responder dúvidas sobre uso do SIGAA para acadêmicos | ***RF25 - Definir alertas automáticos caso o tempo de resposta ultrapasse 6 segundos.
***RF26 - Responder dúvidas sobre critérios de perda de vaga |   | ***ER4 (RF14) - Ampliar informações sobre locais dentro da universidade | ***RF27 - Definir alertas automáticos para renovação de licença, com 15 dias de antecedência.
***RF28 - Responder dúvidas sobre Atividades Complementares |   | **RF29 - Enviar notificações sobre as últimas notícias publicadas no blog do curso | ***ER5 (RF14) - Definir configurações de desambiguação de locais
**RF12 - Responder dúvidas relacionadas a normas de avaliação |   |   | **RF29 - Integrar chatbot ao messenger via configurações do próprio framework
  |   |   | *RF30 - Integrar chatbot ao whatsapp via configurações do próprio framework
  |   |   | *RF31 - Implementar aplicativo próprio que permita aos usuários interagir com o sistema de forma nativa em sistemas operacionais móveis (iOS e Android).
  |   |   | *RF32 - Integrar chatbot a LLM

Legenda: ***Item essêncial | **Item importante | *Item desejável

#### Modelagem inicial de diálogos

##### Sigaa

O que é o sigaa?

R: SIGAA ou Sistema Integrado de Gestão de Atividades Acadêmicas é a plataforma utilizada pela universidade para gerenciamento de atividades administrativas e cursos de graduação, incluindo matrículas, histórico acadêmico, frequência, entre outros aspectos relacionados à vida acadêmica dos estudantes de graduação.

###### Sigaa - Alunos
Como eu baixo meu histórico?

R: Para emitir o histórico, você deve acessar o portal do Sigaa e ir na aba de Ensino. Em seguida, clique na opção "Emitir Histórico".

Quando começa o semestre?

R: Para saber quando começa o semestre, faça login no SIGAA e na aba ensino clique na opção Calendário Acadêmico. Na página seguinte clique no ícone de lupa referente ao calendário do semestre atual. Você deverá encontrar a resposta no item Período Letivo, na seção “Dados do calendário acadêmico”.
Você geralmente também pode encontrar o calendário acadêmico atualizado na página de horários, no blog do curso, no link abaixo. Talvez ele contenha a informação que você busca.
https://www2.unifap.br/ccomputacao/horarios-de-aula/


Quantas vezes posso faltar em Cálculo?

R: A porcentagem máxima de faltas é de 25% das aulas ministradas. Para informações mais detalhadas da sua situação, no portal do Sigaa acesse a sua disciplina, clique no quadro de Alunos, em seguida, clique em Frequência. Você deverá encontrar as informações sobre a C.H cumprida. 

###### Sigaa - Professores
Como enviar avisos?

Como fazer lançamento de nota?

Como fazer o lançamento de frequência?

Como identificar os alunos que estão acessando os materiais disponibilizados?

Onde acessar as tarefas enviadas pelo aluno?

Como consolidar o diário?

Como solicitar reabertura do diário para correção de nota?

###### Atividades Complementares

O que são atividades complementares?

R: Atividades complementares são componente curricular obrigatório, como estudos e atividades independentes não compreendidas nas práticas pedagógicas previstas no desenvolvimento regular das disciplinas.

Quais atividades são consideradas atividades complementares? ou O que posso usar como atividade complementar?

R: São consideradas atividades complementares: Trabalhos de iniciação científica, Visitas técnicas, Desenvolvimento de protótipos, Monitorias, Participação em empresas juniores, Participação em eventos científicos, Seminários, Estágios não obrigatórios, Participação em projetos de ensino, pesquisa e extensão, Participação em Programas de Educação Tutorial (PET), Estudos dirigidos, Realização de disciplinas de cursos de Mestrado em Ciência da Computação ou áreas afins e outras atividades que necessariamente apresentem natureza, conteúdo ou afinidade com a ciência do curso, analisadas e autorizadas previamente pela coordenação do Curso.

Quantas horas de carga horária vale cada tipo de atividade complementar? ou As atividades complementares têm a mesma carga horária?

R: Qual atividade complementar tem maior carga horária?
O quadro de carga horária por atividade complementar atualizado está disponível no Anexo A do Regulamento de Atividades Complementares: https://www2.unifap.br/ccomputacao/files/2017/09/RegulamentoDeAtividadesComplementares.pdf

Como faço para creditar as atividades complementares?

R: Em geral, os estudantes entregam a Ficha de Registro de AC preenchida na coordenação, bem como as fotocópias dos comprovantes de cada atividade informada, para que seja entregue aos professores responsáveis por avaliar e emitir parecer de concessão de créditos sobre elas.

Qual o prazo para creditar as atividades complementares?

R: Atividades Complementares devem ser desenvolvidas durante a trajetória acadêmica e devem ser protocoladas ao final de cada semestre ou período letivo, em data previamente estabelecida.

Qual a carga horária de AC preciso cumprir?

R: As Atividades Complementares estão descritas no currículo do curso de Bacharelado em
Ciência da Computação com carga horária de 210 horas.

Me envie o formulário de atividades complementares?

R: O formulário de atividades complementares pode ser obtido na coordenação, mas também pode ser impresso a partir do Regulamenteo de Atividades Complementares:  https://www2.unifap.br/ccomputacao/files/2017/09/RegulamentoDeAtividadesComplementares.pdf

Quem avalia as atividades complementares?

R: Os professores que compõem a Comissão responsável pela Coordenação das Atividades Complementares estão relacionados na portaria disponível na página de Comissões de Apoio do blog do curso: https://www2.unifap.br/ccomputacao/organizacao-do-curso/comissoes-de-apoio/


###### Blog

###### Critérios de perda de vaga

Quais as regras para perda de vaga?

R: A perda da vaga ocorre quando o aluno interrompe seus estudos por (04) semestres consecutivos ou (05) semestres intercalados. Em que o trancamento da matrícula, a não efetivação da matrícula semestral e o coeficiente de rendimento do período letivo igual a zero são considerados formas de interrompimento dos estudos. Você pode verificar no seu histórico quantos semestres você interrompeu, se for o seu caso.

#### Artefatos Adicionais:


Quais são os stakeholders? 


Os stakeholders, também conhecidos como partes interessadas, são grupos ou indivíduos que têm algum tipo de interesse ou participação em uma organização, projeto ou iniciativa específica. Neste contexto, os principais stakeholders envolvidos são:


Discentes: Refere-se aos estudantes ou alunos que frequentam uma instituição de ensino ou que estão envolvidos em um projeto educacional. Eles são fundamentais para o sucesso da instituição, pois são os destinatários diretos dos serviços educacionais.


Docentes: São os professores, instrutores ou educadores responsáveis por ministrar as aulas e orientar os discentes em seu processo de aprendizado. Eles desempenham um papel crucial na qualidade da educação fornecida pela instituição.

Técnicos: Engloba o pessoal técnico-administrativo que apoia o funcionamento geral da instituição de ensino. Isso pode incluir funcionários envolvidos em serviços administrativos, manutenção de infraestrutura, tecnologia da informação, entre outros.

Empresa (funcionários e gestores): No contexto acadêmico, a empresa pode se referir a organizações externas que têm parcerias com a instituição de ensino para fins de pesquisa, estágios ou programas de cooperação. Os funcionários e gestores dessas empresas são considerados stakeholders, pois seu envolvimento pode afetar a colaboração e a aplicação prática dos conhecimentos gerados na instituição.

Cada um desses grupos tem suas próprias expectativas, necessidades e objetivos em relação à instituição de ensino ou ao projeto em questão. É importante que haja uma comunicação clara e uma abordagem colaborativa para garantir que as necessidades de todos os stakeholders sejam atendidas da melhor maneira possível. O envolvimento e a satisfação dos stakeholders são essenciais para o crescimento e o sucesso contínuo da instituição ou projeto educacional.

Funcionalidade: Como fazer matrícula em matérias do sigaa?

Descrição inicial: Como o chatbot abordará as perguntas e como entregará as respostas ao ser perguntado sobre a efetuação da matrícula.

Estória de usuário:
Eu como aluno, quero as informações necessárias para realizar a matrícula.

1.1 - Cenário 1 

1. Dado que o aluno que solicitou pergunta

O calendário academico indique que está em período de matrícula das matérias

Quando perguntado ao chatbot

Então o chatbot responderá : “Para fazer a matrícula é necessário: Entrar no Portal Sigaa: [SIGAA - Sistema Integrado de Gestão de Atividades Acadêmicas (unifap.br)](https://sigaa.unifap.br/sigaa/verTelaLogin.do), 

Entrar na área de “Ensino” 

Ir em “Matrícula On-line”

E por último em Realizar Matrícula”



1.2 - Cenário 2
1. Dado que o período de matrícula já tenha encerrado

Quando perguntado ao chatbot

Então o chatbot responderá: “O período de matrícula já foi encerrado. Cheque o calendário acadêmico do seu semestre para ver quando será a próximo período de matrícula.”



2. Funcionalidade: Quando devo fazer a matrícula?

Descrição inicial: Como o chatbot deve se comportar ao ser perguntando sobre quando deve ser efetuada a matrícula.
Estória de usuário: 

Eu como aluno,  quero as informações necessárias para entender quando devo fazer a matrícula.

2.1 Cenário 1: 

Dado que o período de matrícula esteja em aberto

Quando perguntado ao chatbot

Então o chatbot irá informar: “Você pode fazer agora. O período de matrícula já está em andamento. Quaisquer informações a mais verifique no SIGAA: [SIGAA - Sistema Integrado de Gestão de Atividades Acadêmicas (unifap.br)](https://sigaa.unifap.br/sigaa/verTelaLogin.do)”

2.2 Cenário 2: 

Dado que o período de matrícula esteja encerrado

Quando perguntado ao chatbot

Então o chatbot irá informar: “O período de matrícula já foi encerrado. Será possível fazer a matrícula quando abrirem o período de inscrições. Para mais detalhes entre no SIGAA: [SIGAA - Sistema Integrado de Gestão de Atividades Acadêmicas (unifap.br)](https://sigaa.unifap.br/sigaa/verTelaLogin.do) ou no portal de notícias da unifap: [Início - UNIFAP](http://www.unifap.br/)


3. Funcionalidade: O que é o Sigaa?

Descrição Inicial: Como o chatbot deverá responder quando perguntado sobre “o que é o Sigaa?”

Estória de usuário: 

Eu como aluno, quero saber o que é o sigaa para retirar um dúvida.

3.1 Cenário 1:

O chatbot deverá responder: SIGAA ou Sistema Integrado de Gestão de Atividades Acadêmicas é a plataforma utilizada pela universidade para gerenciamento de atividades administrativas e cursos de graduação, incluindo matrículas, histórico acadêmico, frequência, entre outros aspectos relacionados à vida acadêmica dos estudantes de graduação.


4. Funcionalidade: Como emitir atestado de matrícula?

Descrição Inicial: Como o chatbot deverá se comportar para atender a demanda do aluno.

Estória de usuário:

Eu como aluno, quero  saber como emitir o atestado de matrícula para fins pessoais.

4.1 Cenário 1: 

Dado que o aluno perguntou “Como emitir o atestado de matrícula?”

Quando perguntado ao chatbot

Então o chatbot responderá: “Para emitir a o atestado de matrícula entre no portal do Sigaa: [SIGAA - Sistema Integrado de Gestão de Atividades Acadêmicas (unifap.br)](https://sigaa.unifap.br/sigaa/verTelaLogin.do) e faça seu login. 

Em seguida, vá “Ensino” no canto superior esquerdo.

Procure “Emitir atestado de matrícula”




5. Funcionalidade: Como eu baixo meu histórico de matrícula?

Descrição Inicial: Como o chatbot deve se comportar quando perguntado sobre “Como eu baixo meu histórico de matrícula?

Estória de usuário:

Eu como aluno, quero saber como baixo o histórico de matrícula.

5.1 Cenário 1:

Dado que o aluno solicitou “Como eu baixo meu histórico de matrícula?”

Então o chatbot responderá: 

“ Para baixar o histórico de matrícula, você deve entrar no Sigaa usando seu login e senha. 
Após esta etapa, você irá procurar a área “Ensino” localizada no canto superior esquerdo.
Por último clique em “Emitir histórico”.”



6. Funcionalidade: Quando começa o semestre?

Descrição Inicial: Como o chatbot deve responder quando perguntado sobre “Quando começa o semestre?”

Estória de usuário: 

Eu como aluno, quero saber quando começa o semestre.

6.1 Cenário 1:

Dado que o semestre já começou

Quando perguntado para o chatbot

Então o chatbot informará que o semestre já começou

6.2 Cenário 2:

Dado que o semestre não começou

Quando perguntado ao chatbot

Então o chatbot irá informar o estudante quando o semestre começará e irá lhe fornecer o link do portal da UNIFAP: [Início - UNIFAP](http://www.unifap.br/) para mais informações.




7. Funcionalidade: Qual o número de avaliações por semestre?

Descrição Inicial: Como o chatbot deve informar quando questionado sobre “Qual o número de avaliações por semestre?”

Estória de usuário:

 Eu como aluno, quero me informar sobre qual o número de avaliações por semestre

7.1 Cenário 1:

Dado que o mínimo de instrumentos avaliativos é dois

Quando perguntado ao chatbot

Então a resposta do chatbot será que o número mínimo de instrumentos avaliativos é dois

7.2 Cenário 2:

Dado que a quantidade de instrumentos avaliativos é definido pelo docente

Quando perguntado ao chatbot

Então o chatbot informará a informação de que o docente designado para a matéria é que irá definir a quantidade de instrumentos avaliativos.

7.3 Cenário 3:

Dado que a ementa ainda não foi definida

Quando perguntar ao chatbot

Então o chatbot irá informar que devido a ementa ainda não ter sido definida, ainda não há a quantidade de avaliações definidas. 

7.4 Cenário 4:

Dado que o chatbot não possui acesso direto a ementa das matérias cadastradas

Quando perguntado ao chatbot

Então o chatbot irá informar que não possui essas informações, porém, irá informar o caminho para obtê-las, compartilhar o link onde está situada as ementas https://www2.unifap.br/ccomputacao/apresentacao-do-curso-2/estrutura-curricular/.



8. Funcionalidade : Qual o percentual para ser reprovado por faltas?

Descrição inicial: Como o chatbot deve responder ao ser questionado sobre “Qual o percentual para ser reprovado por faltas?”

Estória de usuário:

Eu como aluno quero saber qual é o percentual de faltas para ser reprovado

8.1 Cenário 1: 

Dado que o chatbot possui essa informação  

Quando for questionado sobre isso

Então ele informará que o percentual máximo de faltas corresponde a 25% da CH completa da matéria.

8.2 Cenário 2: 

Dado que o chatbot não tem informação sobre isso

Quando for questionado sobre o percentual de faltas para reprovação 

Então ele irá mostrar os caminhos em que o aluno possa chegar até essa informação, sendo eles : Entrar no sigaa -> Entrar em alguma matéria em que já está cadastrado -> ir na aba Alunos -> Ver Frequência. Lá estarão todas as informações necessárias.



#### Fontes para Análise documental:
Sigaa:
   - [SIGAA](https://sigaa.unifap.br/sigaa/public/home.jsf)
   - [Documentação UFRN](https://docs.info.ufrn.br/doku.php?id=suporte:manuais:sigaa:turma_virtual:portal_do_docente:menu_turma_virtual:turma:principal), obtida via site do [NTI](https://www2.unifap.br/nti/)
   - [Documentação UFRPE](http://manuais.sigs.ufrpe.br/doku.php?id=inicial)

Blog: 
   - https://www2.unifap.br/ccomputacao/

Atividades Complementares:
   - [Regulamento de Atividades Complementares](http://www2.unifap.br/ccomputacao/files/2017/09/RegulamentoDeAtividadesComplementares.pdf)

Normas de Avaliação:
   - [Resolução nº 026/2011-CONSU](https://www2.unifap.br/enfermagem/files/2020/02/Resolu%C3%A7%C3%A3o-n%C2%BA-26-11-Sistem%C3%A1tica-de-avalia%C3%A7%C3%A3o.pdf)

Demais documentos do blog:
   - [Resoluções e Regimentos](https://www2.unifap.br/ccomputacao/organizacao-do-curso/resolucoes-e-regimentos/)

Locais:
   - [Mapa Campus Marco Zero](https://www.google.com/maps/d/u/0/viewer?mid=1_cdJHvb0LGvPRJy0Yk-QWhzmSByExtEs&hl=en_US&ll=-0.0065511037164889575%2C-51.08400540461578&z=17)

