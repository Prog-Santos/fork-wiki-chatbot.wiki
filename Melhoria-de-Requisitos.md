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
  - Definir alertas automáticos para disponibilidade

#### Quadro de funcionalidades para melhoria de requisitos

Administração | Professores | Acadêmicos | Desenvolvedor
-- | -- | -- | --
Responder dúvidas cujas respostas sejam encontradas no blog do curso | Responder dúvidas sobre uso do SIGAA para professores | Responder dúvidas sobre uso do SIGAA para acadêmicos | Definir alertas automáticos para tempo de resposta
Responder dúvidas sobre critérios de perda de vaga |   | Ampliar informações sobre locais dentro da universidade | Definir alertas automáticos para renovação de licença
Responder dúvidas sobre Atividades Complementares |   | Enviar notificações sobre as últimas notícias publicadas no blog do curso | Definir alertas automáticos para disponibilidade
Responder dúvidas relacionadas a normas de avaliação |   |   | Definir configurações de desambiguação de locais
  |   |   | Integrar chatbot ao messenger via configurações do próprio framework
  |   |   | Integrar chatbot ao whatsapp via configurações do próprio framework
  |   |   | implementar aplicativo próprio que permita aos usuários interagir com o sistema de forma nativa em sistemas operacionais móveis (iOS e Android).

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

