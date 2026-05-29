# Regras de Negócio — FamilyCare

## RN-01 — Cobertura contínua obrigatória na escala

O sistema deve garantir que a escala semanal de revezamento entre os filhos cubra todas as 24 horas de todos os dias da semana sem lacunas. Não é permitido salvar uma escala que contenha qualquer intervalo de tempo sem um responsável atribuído ao cuidado do idoso.

**Consequência da violação:** O sistema deve bloquear o salvamento da escala e exibir uma mensagem indicando o período descoberto, solicitando que o usuário atribua um responsável antes de prosseguir.