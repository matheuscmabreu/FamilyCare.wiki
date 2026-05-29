# Regras de Negócio — FamilyCare

## RN-01 — Unicidade de e-mail no cadastro
Cada cuidador deve ter um e-mail único no sistema. Não é permitido cadastrar dois cuidadores com o mesmo endereço de e-mail. O sistema deve bloquear o cadastro e exibir a mensagem "Este e-mail já está cadastrado."

## RN-02 — Unicidade de turno por período
Cada período do dia (manhã, tarde, noite) de um determinado idoso só pode ter um único cuidador responsável por data. O sistema impede a atribuição de dois cuidadores ao mesmo turno/período/idoso/data.

## RN-03 — Medicamento ativo exige ao menos um horário
Um medicamento só pode ser salvo se tiver ao menos um horário de administração cadastrado. Medicamentos sem horário não geram alertas e não são permitidos.

## RN-04 — Registro de turno exige turno existente
O cuidador só pode registrar o diário vinculado a um turno existente no sistema. Não é possível criar um registro de cuidado sem que haja um turno associado.

## RN-05 — Registro duplicado de turno não permitido
Cada cuidador pode registrar o diário de um determinado turno apenas uma vez. Tentativas de registro duplicado pelo mesmo cuidador no mesmo turno são redirecionadas para edição do registro existente.

## RN-06 — Desativação de medicamento preserva histórico
Ao desativar um medicamento, todos os registros de administração anteriores são preservados. A desativação apenas impede a geração de novos alertas futuros.

## RN-07 — Data de término não pode ser anterior ao início
Ao cadastrar ou editar um medicamento, a data de término (quando informada) deve ser igual ou posterior à data de início. Datas inconsistentes são bloqueadas pelo sistema.

## RN-08 — Idoso deve estar cadastrado para criar turnos ou medicamentos
Não é possível criar turnos ou medicamentos sem que haja ao menos um idoso cadastrado no sistema. O sistema exibe estado vazio orientando o cadastro do idoso primeiro.

## RN-09 — Apenas administradores podem excluir idosos e cuidadores
A exclusão de idosos e cuidadores é restrita a usuários com perfil administrador (eh_admin = true). Cuidadores comuns não têm acesso a essa funcionalidade.

## RN-10 — Senha deve ter mínimo de 6 caracteres
O sistema não permite o cadastro de cuidadores com senha inferior a 6 caracteres. A confirmação de senha deve ser idêntica à senha informada, caso contrário o cadastro é bloqueado com a mensagem "As senhas não coincidem."