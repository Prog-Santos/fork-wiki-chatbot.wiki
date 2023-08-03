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
    - Professores
    - Acadêmicos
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
SIGAA ou Sistema Integrado de Gestão de Atividades Acadêmicas é a plataforma utilizada pela universidade para gerenciamento de atividades administrativas e cursos de graduação, incluindo matrículas, histórico acadêmico, frequência, entre outros aspectos relacionados à vida acadêmica dos estudantes de graduação.

###### Sigaa - Alunos
Como eu baixo meu histórico?
Passo a passo para baixar o histórico

Quando começa o semestre?
Passo a passo para encontrar essa informação no sigaa

Quantas vezes posso faltar em Cálculo?
Breve explicação da regra e caminho no sigaa para encontrar a resposta por disciplina

###### Sigaa - Professores
Como enviar avisos?
Como fazer lançamento de nota?
Como fazer o lançamento de frequência?
Como identificar os alunos que estão acessando os materiais disponibilizados?
Onde acessar as tarefas enviadas pelo aluno?
Como consolidar o diário?
Como solicitar reabertura do diário para correção de nota?

###### Atividades Complementares

###### Blog

###### Critérios de perda de vaga

#### Fontes para Análise documental:
Sigaa:
   - [Documentação UFRPE](http://manuais.sigs.ufrpe.br/doku.php?id=inicial)
   - [Documentação UFRN](https://docs.info.ufrn.br/doku.php?id=suporte:manuais:sigaa:turma_virtual:portal_do_docente:menu_turma_virtual:turma:principal)
   - [SIGAA](https://sigaa.unifap.br/sigaa/public/home.jsf)

Blog: 
   - https://www2.unifap.br/ccomputacao/

Atividades Complementares:
   - http://www2.unifap.br/ccomputacao/files/2017/09/RegulamentoDeAtividadesComplementares.pdf

Demais documentos do blog:
   - https://www2.unifap.br/ccomputacao/organizacao-do-curso/resolucoes-e-regimentos/
