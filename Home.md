<html><head></head><body><h1>Análise e Controle de Risco de Produto</h1>
<h2>Tabela FMEA</h2>

ID | Função do Sistema | Modo de Falha | Efeito da Falha | Causa Potencial | Severidade (S) | Ocorrência (O) | Detecção (D) | RPN (S×O×D) | Ação Recomendada
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
MF-01 | Gerenciar escala de revezamento dos filhos para acompanhamento contínuo do idoso | Ausência de filho responsável no horário designado (gap na cobertura) | Idoso fica desamparado, sem supervisão, com risco de queda, mal-estar ou emergência sem atendimento | Falha no algoritmo de alocação da escala; conflito de horário não tratado pelo sistema; ausência de validação de cobertura contínua | 9 | 6 | 4 | 216 | Implementar validação automática que impeça salvar escala com lacunas de cobertura; gerar alerta ao responsável seguinte 30 min antes da troca
MF-02 | Emitir alertas de horário de medicamento para o cuidador presente | Sistema não dispara alerta de medicamento no horário correto | Idoso deixa de tomar medicamento no horário prescrito, podendo causar agravamento de condição de saúde, crise ou internação | Erro no módulo de agendamento de alarmes; falha no cálculo de fuso horário; serviço de notificação indisponível | 10 | 4 | 3 | 120 | Adicionar serviço watchdog que verifique se alarmes pendentes estão enfileirados; implementar redundância com canal secundário (SMS)
MF-03 | Registrar confirmação de administração de medicamento pelo cuidador | Cuidador não confirma administração e o sistema não detecta a omissão | Incerteza sobre dose administrada; risco de dose duplicada ou perdida | Ausência de mecanismo de escalação para confirmação pendente; timeout de confirmação não implementado | 8 | 5 | 5 | 200 | Implementar timeout de confirmação (15 min) com escalação automática para outro filho e registro no log de eventos
MF-04 | Realizar transição de responsabilidade entre filhos (troca de turno) | Troca de turno ocorre sem handoff — novo responsável não recebe informações do turno anterior | Novo cuidador desconhece eventos recentes (medicamentos, sintomas, alimentação), comprometendo a continuidade do cuidado | Sistema não possui funcionalidade de relatório de turno; dados não consolidados automaticamente na transição | 7 | 7 | 6 | 294 | Gerar relatório automático de turno com resumo de medicamentos, alimentação, ocorrências e pendências, exigindo aceite do novo responsável
MF-05 | Impedir conflito de medicamentos (interação medicamentosa) | Sistema permite cadastro de medicamentos com interação perigosa sem emitir alerta | Idoso recebe combinação de medicamentos contraindicada, podendo causar reação adversa grave, intoxicação ou risco de vida | Base de dados de interações medicamentosas desatualizada ou inexistente; ausência de validação cruzada no cadastro | 10 | 3 | 7 | 210 | Integrar base de dados de interações medicamentosas atualizada; validar automaticamente cada novo cadastro contra medicamentos já registrados


<p><strong>Critério de classificação:</strong></p>
<ul>
<li>🔴 <strong>Alto</strong> — RPN ≥ 200: ação imediata necessária</li>
<li>🟡 <strong>Médio</strong> — RPN entre 100 e 199: monitorar e planejar ação</li>
<li>🟢 <strong>Baixo</strong> — RPN &lt; 100: aceitável com controles existentes</li>
</ul>
<hr>
<h1>Controle de Risco</h1>
<h2>Ações de Controle Baseadas em Teste</h2>
<h3>TC-01 — Bloqueio de escala com lacuna de cobertura</h3>
<p><strong>Referência ao modo de falha:</strong> MF-01 — Ausência de filho responsável no horário designado</p>
<p><strong>Descrição sucinta do teste:</strong><br>
Tentar salvar uma escala semanal que contenha um intervalo de tempo sem nenhum filho responsável atribuído e verificar se o sistema impede o salvamento.</p>
<p><strong>Pré-condição:</strong> Sistema com 3 filhos cadastrados; escala semanal aberta para edição.</p>
<p><strong>Passos:</strong></p>
<ol>
<li>Criar escala deixando intervalo de 2h sem responsável</li>
<li>Tentar salvar a escala</li>
</ol>
<p><strong>Resultado esperado:</strong> Sistema bloqueia o salvamento e exibe: <em>"Há intervalo sem cobertura entre [hora_início] e [hora_fim]. Atribua um responsável."</em></p>
<hr>
<h3>TC-02 — Disparo de alerta de medicamento no horário correto</h3>
<p><strong>Referência ao modo de falha:</strong> MF-02 — Sistema não dispara alerta de medicamento no horário correto</p>
<p><strong>Descrição sucinta do teste:</strong><br>
Cadastrar um medicamento com horário próximo e verificar se a notificação é recebida pelo cuidador ativo dentro da tolerância de ±1 minuto.</p>
<p><strong>Pré-condição:</strong> Medicamento cadastrado para horário 5 min no futuro; cuidador logado no app.</p>
<p><strong>Passos:</strong></p>
<ol>
<li>Cadastrar medicamento com horário 5 min no futuro</li>
<li>Aguardar o horário</li>
<li>Observar notificação no dispositivo do cuidador ativo</li>
</ol>
<p><strong>Resultado esperado:</strong> Notificação push recebida com ±1 min de tolerância, contendo nome do medicamento e dosagem.</p>
<hr>
<h3>TC-03 — Escalação por falta de confirmação de medicamento</h3>
<p><strong>Referência ao modo de falha:</strong> MF-03 — Cuidador não confirma administração e o sistema não detecta a omissão</p>
<p><strong>Descrição sucinta do teste:</strong><br>
Disparar alerta de medicamento e não confirmar a administração, verificando se o sistema aciona o próximo responsável após o timeout de 15 minutos.</p>
<p><strong>Pré-condição:</strong> Alerta disparado para Filho A; Filho B cadastrado como próximo na escala.</p>
<p><strong>Passos:</strong></p>
<ol>
<li>Disparar alerta de medicamento</li>
<li>Não confirmar administração por 15 min</li>
<li>Verificar notificação recebida por Filho B</li>
</ol>
<p><strong>Resultado esperado:</strong> Filho B recebe alerta: <em>"Medicamento [nome] não confirmado por [Filho A]. Verifique imediatamente."</em></p>
<hr>
<h3>TC-04 — Geração de relatório de handoff na troca de turno</h3>
<p><strong>Referência ao modo de falha:</strong> MF-04 — Troca de turno sem handoff</p>
<p><strong>Descrição sucinta do teste:</strong><br>
Simular encerramento de turno e verificar se o sistema gera relatório com eventos do turno anterior, exigindo confirmação de recebimento pelo novo responsável.</p>
<p><strong>Pré-condição:</strong> Filho A encerrou turno com 2 medicamentos dados, 1 refeição e 1 ocorrência registrada.</p>
<p><strong>Passos:</strong></p>
<ol>
<li>Filho A encerra turno no sistema</li>
<li>Sistema gera relatório automático</li>
<li>Filho B recebe relatório</li>
<li>Filho B confirma recebimento</li>
</ol>
<p><strong>Resultado esperado:</strong> Relatório contém resumo de medicamentos, alimentação e ocorrências. Sistema registra confirmação de Filho B com timestamp.</p>
<hr>
<h3>TC-05 — Detecção de interação medicamentosa no cadastro</h3>
<p><strong>Referência ao modo de falha:</strong> MF-05 — Sistema permite cadastro de medicamentos com interação perigosa sem alerta</p>
<p><strong>Descrição sucinta do teste:</strong><br>
Tentar cadastrar um medicamento com interação conhecida com outro já registrado para o idoso e verificar se o sistema emite alerta e bloqueia o cadastro sem confirmação médica.</p>
<p><strong>Pré-condição:</strong> Idoso já possui <em>Varfarina</em> cadastrada; usuário tenta cadastrar <em>Ibuprofeno</em>.</p>
<p><strong>Passos:</strong></p>
<ol>
<li>Acessar cadastro de medicamentos</li>
<li>Adicionar Ibuprofeno 400mg</li>
<li>Confirmar cadastro</li>
</ol>
<p><strong>Resultado esperado:</strong> Sistema exibe: <em>"ATENÇÃO: Interação medicamentosa detectada entre Varfarina e Ibuprofeno (risco de sangramento). Cadastro requer confirmação médica."</em> O cadastro permanece bloqueado até anexar autorização.</p></body></html>