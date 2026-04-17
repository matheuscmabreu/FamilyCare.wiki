# Matriz de Rastreabilidade
 
## Índices de Requisitos
 
| ID | Requisito |
|----|-----------|
| R1 | O sistema deve permitir cadastrar filhos responsáveis pelo cuidado do idoso |
| R2 | O sistema deve gerar escala de revezamento garantindo cobertura contínua (24h) sem lacunas |
| R3 | O sistema deve emitir alertas de medicamento no horário prescrito para o cuidador ativo |
| R4 | O sistema deve registrar confirmação de administração de medicamento pelo cuidador |
| R5 | O sistema deve gerar relatório de handoff automático na troca de turno entre filhos |
 
## Índices de Modos de Falha
 
| ID | Modo de Falha |
|----|---------------|
| F1 | Ausência de filho responsável no horário designado — gap na cobertura (MF-01) |
| F2 | Sistema não dispara alerta de medicamento no horário correto (MF-02) |
| F3 | Cuidador não confirma administração e o sistema não detecta a omissão (MF-03) |
| F4 | Troca de turno ocorre sem handoff — novo responsável não recebe informações (MF-04) |
| F5 | Sistema permite cadastro de medicamentos com interação perigosa sem alerta (MF-05) |
 
## Índices de Testes de Aceite
 
| ID | Descrição do Teste de Aceite |
|----|------------------------------|
| T1 | Verificar se o sistema permite cadastrar múltiplos filhos com dados válidos (nome, telefone, e-mail) e impede cadastro com campos obrigatórios vazios |
| T2 | Verificar se o sistema gera escala semanal distribuindo turnos entre todos os filhos cadastrados, cobrindo todas as 168 horas da semana sem sobreposição |
| T3 | Verificar se o alerta de medicamento é recebido pelo cuidador ativo no horário cadastrado com tolerância de ±1 minuto, contendo nome e dosagem |
| T4 | Verificar se, ao confirmar administração de medicamento, o sistema registra o evento com timestamp, nome do cuidador e medicamento no histórico |
| T5 | Verificar se, ao encerrar turno, o sistema gera relatório automático com resumo de medicamentos administrados, refeições e ocorrências do período |
 
## Índices de Testes de Controle de Falha
 
| ID | Descrição do Teste de Controle de Falha | Modo de Falha Controlado |
|----|------------------------------------------|--------------------------|
| TF1 | Tentar salvar escala com intervalo de 2h sem responsável e verificar se o sistema bloqueia e exibe mensagem de erro indicando o período descoberto | F1 |
| TF2 | Cadastrar medicamento com horário futuro e verificar se a notificação é disparada; simular indisponibilidade do serviço push e verificar se o canal secundário (SMS) é acionado | F2 |
| TF3 | Disparar alerta de medicamento e não confirmar administração por 15 min; verificar se o sistema envia alerta de escalação ao próximo responsável na escala | F3 |
| TF4 | Simular troca de turno e verificar se o sistema gera relatório de handoff com eventos do turno anterior e exige confirmação de recebimento pelo novo responsável | F4 |
| TF5 | Cadastrar dois medicamentos com interação conhecida (ex: Varfarina + Ibuprofeno) e verificar se o sistema emite alerta e bloqueia cadastro sem confirmação médica | F5 |
 
## Matriz de Rastreabilidade
 
| Teste | R1 | R2 | R3 | R4 | R5 | F1 | F2 | F3 | F4 | F5 |
|:-----:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| T1    | I  | -  | -  | -  | -  | -  | -  | -  | -  | -  |
| T2    | -  | C  | -  | -  | -  | -  | -  | -  | -  | -  |
| T3    | -  | -  | I  | -  | -  | -  | -  | -  | -  | -  |
| T4    | -  | -  | -  | C  | -  | -  | -  | -  | -  | -  |
| T5    | -  | -  | -  | -  | P  | -  | -  | -  | -  | -  |
| TF1   | -  | A  | -  | -  | -  | I  | -  | -  | -  | -  |
| TF2   | -  | -  | A  | -  | -  | -  | C  | -  | -  | -  |
| TF3   | -  | -  | -  | A  | -  | -  | -  | P  | -  | -  |
| TF4   | -  | -  | -  | -  | A  | -  | -  | -  | P  | -  |
| TF5   | -  | -  | -  | -  | -  | -  | -  | -  | -  | C  |
 
## Legenda de Estados
 
| Estado | Significado |
|:------:|-------------|
| P | Pendente — teste planejado, ainda não iniciado |
| C | Em construção — teste em desenvolvimento |
| I | Implementado — teste pronto para execução |
| A | Aprovado — teste executado e aprovado |
| R | Reprovado — teste executado e reprovado |
| - | Não se aplica |