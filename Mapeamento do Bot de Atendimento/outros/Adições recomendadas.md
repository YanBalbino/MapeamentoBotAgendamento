Certos fluxos do bot de atendimento revelam lacunas nas versões atuais do SoftMedical, indicando o caminho para possíveis melhorias do sistema em direção a uma aplicação mais completa. 
### Escolher grupo de procedimento
Atualmente, os procedimentos do bot utilizado pela clínica são utilizados _"as is"_, através de uma seleção feita logo no início do atendimento. 
Porém, trazendo para o contexto do SoftMedical, um sistema de natureza intrisecamente abrangente, percebe-se que listar todos os procedimentos disponíveis ao usuário seria por vezes inadequado. 
Portanto, a opção de agrupar procedimentos por grupo/área/especialidade (como obstetrícia, pediatria, fisioterapia, etc) criaria uma interface de uso mais agradável e melhoraria a experiência do usuário final. 
### Informações sobre procedimento
\*ver [[Informações (mostradas e requeridas)]]

Consultas e exames, independente da clínica, unidade de atendimento ou qualquer instalação hospitalar, trazem mais informações do que atualmente é salvo no sistema:
- valores
- requisitos
- documentos
- orientações
- observações...
Ampliar o cadastro de procedimentos para permitir o registro dessas outras informações é uma decisão de desenvolvimento que pode ser diferencial na apresentação e uso do sistema.
### Envio de arquivos (sistema -> paciente)
Certos procedimentos fazem uso de estruturas além das próprias informações padronizadas, como documentos de orientação sobre o exame, guias de pré e pós atendimento, entre outros arquivos. 
Trazer para o SoftMedical a possibilidade de atrelar arquivos a procedimentos pode ser interessante na completude do atendimento ao paciente. 
### Lógica de modificar info e perguntas do procedimento individualmente
\*ver [[Informações (mostradas e requeridas)]]

Por mais que os procedimentos presentes no bot de agendamento da clínica Vitalis sigam um certo padrão no que diz respeito ao fluxo da sua árvore de decisões, praticamente cada procedimento individualmente traz perguntas diferentes aos pacientes:
- Exames de gestantes pedem informações a mais sobre gravidez
- Exames de pediatria pedem informações adicionais sobre a criança a ser atendida
A partir disso, nota-se a necessidade de mudar as perguntas feitas pelo bot a partir do procedimento selecionado, deixando mais completo o pré-atendimento automático.
Também, há a necessidade de avaliar a possibilidade de modificar dados necessários à pré-triagem e/ou prontuário do paciente dentro do SoftMedical a depender do procedimento requerido, pois apesar de compartilharem a estrutura, eles se diferenciam nos detalhes.
### Adição encadeada de procedimentos
Certas operações feitas numa clínica, especialmente as mais críticas/sensíveis, muitas vezes exigem múltiplas ações dentro do ambiente médico até sua conclusão, ou seja, envolvem a aplicação de múltiplos procedimentos.
Por isso, deve-se considerar a possibilidade de modificar os procedimentos do SoftMedical, de modo que eles possam "puxar" outros procedimentos junto com sua aplicação, a depender da escolha do paciente e/ou expertise do médico em atendimento. 
### Validação de imagens
(Não sei o que fazer aqui, tem um bocado de imagens sendo pedidas em certas partes do bot, então deixei aqui pra registrar que vi)