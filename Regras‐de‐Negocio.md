# Regras de Negócio — FamilyCare

## RN-01 — Cobertura contínua obrigatória na escala
O sistema deve garantir que a escala semanal cubra todas as 24h dos 7 dias sem lacunas. Não é permitido salvar uma escala com qualquer intervalo sem responsável atribuído.

## RN-02 — Unicidade de turno por período
Cada período do dia (manhã, tarde, noite) de um determinado idoso só pode ter um único cuidador responsável. O sistema deve impedir a atribuição de dois cuidadores ao mesmo turno/período/idoso.

## RN-03 — Medicamento ativo exige ao menos um horário
Um medicamento só pode ser salvo como ativo se tiver ao menos um horário de administração cadastrado. Medicamentos sem horário não geram alertas e não devem ser permitidos.

## RN-04 — Registro de turno exige turno ativo
O cuidador só pode registrar o diário de um turno se esse turno estiver com status "em andamento" ou "agendado". Turnos cancelados ou já concluídos não aceitam novos registros.

## RN-05 — Registro duplicado de turno não permitido
Cada cuidador pode registrar o diário de um determinado turno apenas uma vez. Tentativas de registro duplicado devem ser redirecionadas para a edição do registro existente.

## RN-06 — Desativação de medicamento não apaga histórico
Ao desativar um medicamento, todos os registros de administração anteriores devem ser preservados. A desativação apenas impede a geração de novos alertas futuros.

## RN-07 — Administração de remédio deve ser registrada pelo cuidador do turno
Somente o cuidador responsável pelo turno ativo pode marcar uma administração como "administrado" ou "pulado". Cuidadores sem turno ativo naquele período não devem conseguir registrar.

## RN-08 — Data de término do medicamento não pode ser anterior ao início
Ao cadastrar ou editar um medicamento, a data de término (quando informada) deve ser igual ou posterior à data de início. Datas inconsistentes devem ser bloqueadas.

## RN-09 — Idoso deve estar cadastrado para criar turnos ou medicamentos
Não é possível criar turnos ou medicamentos sem que haja ao menos um idoso cadastrado no sistema. O sistema deve exibir aviso orientando o cadastro do idoso primeiro.

## RN-10 — Apenas administradores podem excluir idosos e cuidadores
A exclusão de idosos e cuidadores é uma operação irreversível e deve estar restrita a usuários com perfil administrador (eh_admin = true). Cuidadores comuns não têm acesso a essa funcionalidade.