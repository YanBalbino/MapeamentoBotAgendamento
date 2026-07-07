Aqui é registrado um compilado geral das informações que o bot de atendimento da clínica Vitalis tanto mostra (principalmente informações de médico e procedimento) quanto solicita (principalmente sobre o paciente).
### Informações do médico 
- Nome
- Especialidade/área
- ~~Local de atendimento (pouquíssimo usado no bot e no SoftMedical)~
- Modelo de atendimento
	- Particular ou convênio
		- Listar convênios por médico
	- Agendamento ou ordem de chegada
- Horários de atendimento
- Valores
	- Consulta
	- Procedimentos específicos
- Forma de pagamento (quando existe)
- Observações do médico (por ex.)
	- "Não realiza parto pelo SUS"
	- "No momento, não está realizando pré-natal nem consultas em pacientes gestantes"

### Informações do Procedimento (apenas em casos específicos)
- Nome
- Código do procedimento
- Valor
- Requisitos
	- Documentos
	- Condições do paciente (jejum, medicamento)
- Contraindicações
- Cuidados pré e pós procedimento
- Orientações sobre retorno
- Observações gerais

### Informações pedidas do paciente 
_"Gostaria de agendar sua consulta com \[nome do(a) doutor(a)]? Responda às seguintes perguntas:"_
Início
- Nome completo 
- Particular ou convênio (qual)?
- É paciente cadastrado
- Foto da requisição médica/pedido médico
- Objetivo do agendamento
	- consulta ou consulta + exames (quais)?
	- \[[[7- Nutrição]]] Introdução alimentar, emagrecimento?
- \[[[2 - Obstetrícia - Gestantes - CONSULTA]]] Quantidade de semanas e dias de gestação 
- \[[[2 - Obstetrícia - Gestantes - CONSULTA]]] Médico que realiza o pré-natal
- [[5 - Dermatologia (consulta ou Procedimento)]] Foto do local (em ambiente iluminado)
- [[5 - Dermatologia (consulta ou Procedimento)]] Foto da solicitação médica
- [[5 - Dermatologia (consulta ou Procedimento)]] Foto da lesão/sinal
- [[6 - Testes Alérgicos]] Nome do médico solicitante
- \[[[8 - Implanon - Implante Contraceptivo]]] Fará BETA ou está menstruada?
- \[[[8 - Implanon - Implante Contraceptivo]]] Possui autorização do convênio?
- \[[[8 - Implanon - Implante Contraceptivo]]] Tem o dispositivo?
- \[[[8 - Implanon - Implante Contraceptivo]]] Inserção ou também retirada do atual
- \[[[9 - Pediatria]]] Quantos anos a criança tem
