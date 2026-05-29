# Requisitos Funcionais — FamilyCare

## RF-01 — Cadastro de cuidador
O sistema deve permitir o cadastro de cuidadores com nome, e-mail, telefone e senha. O e-mail deve ser único.

**Critério de aceitação:** Dado que o usuário preenche todos os campos obrigatórios com dados válidos e clica em "Criar conta", o sistema cria a conta e exibe "Cadastro realizado! Faça login." Dado que o e-mail já existe, o sistema exibe "Este e-mail já está cadastrado."

---

## RF-02 — Autenticação de cuidador
O sistema deve permitir que cuidadores façam login com e-mail e senha cadastrados.

**Critério de aceitação:** Dado que o cuidador informa e-mail e senha corretos, o sistema autentica e redireciona para o dashboard. Dado que as credenciais estão incorretas, o sistema exibe "E-mail ou senha incorretos." sem revelar qual campo está errado.

---

## RF-03 — Cadastro de idoso
O sistema deve permitir cadastrar idosos com nome, data de nascimento, condições médicas e observações.

**Critério de aceitação:** Dado que o administrador preenche nome e data de nascimento e clica em salvar, o sistema cadastra o idoso e o exibe na listagem. A idade deve ser calculada automaticamente a partir da data de nascimento.

---

## RF-04 — Cadastro de medicamento
O sistema deve permitir cadastrar medicamentos vinculados a um idoso, com nome, dosagem, instruções, data de início, data de fim (opcional) e ao menos um horário de administração.

**Critério de aceitação:** Dado que o cuidador preenche todos os campos obrigatórios incluindo ao menos um horário, o sistema salva o medicamento com status ativo. Dado que nenhum horário é informado, o sistema exibe mensagem de erro e impede o salvamento.

---

## RF-05 — Listagem de medicamentos por idoso
O sistema deve listar todos os medicamentos cadastrados, agrupados por idoso, com indicação de status (ativo/inativo).

**Critério de aceitação:** Dado que o cuidador acessa a tela de medicamentos, o sistema exibe os medicamentos ativos de cada idoso com seus horários. Medicamentos inativos devem aparecer colapsados em uma seção separada.

---

## RF-06 — Registro de administração de medicamento
O sistema deve permitir que o cuidador marque um medicamento como "administrado" ou "pulado", registrando data/hora real e o cuidador responsável.

**Critério de aceitação:** Dado que o cuidador clica em ✓ (administrado) ou ✗ (pulado) no medicamento pendente, o sistema registra a ação com timestamp e nome do cuidador e remove o item da lista de pendentes do dashboard.

---

## RF-07 — Criação de escala semanal
O sistema deve permitir criar e visualizar a escala semanal de turnos (manhã, tarde, noite) para cada idoso, atribuindo um cuidador por período.

**Critério de aceitação:** Dado que o administrador atribui um cuidador a um turno disponível, o sistema registra o turno com status "agendado". Dado que o turno já está ocupado, o sistema exibe aviso e impede duplicidade.

---

## RF-08 — Troca de cuidador em turno agendado
O sistema deve permitir substituir o cuidador responsável por um turno já agendado.

**Critério de aceitação:** Dado que o administrador seleciona um novo cuidador para um turno existente e confirma, o sistema atualiza o responsável e mantém o status do turno. A alteração deve ser visível imediatamente na grade semanal.

---

## RF-09 — Registro do diário de turno
O sistema deve permitir que o cuidador registre informações sobre o turno: humor do idoso, alimentação, hidratação, eliminações, mobilidade, intercorrências e observações livres.

**Critério de aceitação:** Dado que o cuidador acessa o formulário de registro de um turno ativo e submete com ao menos um campo preenchido, o sistema salva o registro, marca o turno como "concluído" e exibe mensagem de sucesso.

---

## RF-10 — Dashboard com resumo diário
O sistema deve exibir na tela inicial um resumo do dia contendo: turnos agendados para hoje, medicamentos pendentes de administração e o turno ativo do cuidador logado.

**Critério de aceitação:** Dado que o cuidador acessa o dashboard, o sistema exibe os turnos do dia com status e responsável, a lista de medicamentos pendentes com horário e dosagem, e destaca o turno do cuidador logado caso exista. Se não houver dados, exibe mensagens de estado vazio apropriadas.

---

## RF-11 — Histórico de registros de cuidado
O sistema deve disponibilizar um histórico consultável com os últimos registros de turno, ordenados do mais recente para o mais antigo.

**Critério de aceitação:** Dado que o cuidador acessa a tela de diário, o sistema exibe os últimos 50 registros com data, período, cuidador responsável e resumo das informações registradas. Registros com intercorrências devem ser destacados visualmente.