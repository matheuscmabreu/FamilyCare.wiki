# Plano de Qualidade — FamilyCare

## Atributo de Qualidade: Confiabilidade

### Definição
Capacidade do sistema de executar suas funções críticas — especialmente alertas de medicamento e controle de escala — sem falhas durante o período de uso contínuo.

### Meta
O sistema deve disparar alertas de medicamento com taxa de sucesso de no mínimo **99%** dos casos, dentro de uma tolerância de ±1 minuto do horário programado, durante um período de operação contínua de 30 dias.

### Métrica

| Métrica | Fórmula | Meta |
|---------|---------|------|
| Taxa de alertas disparados corretamente | (Alertas disparados no prazo ÷ Total de alertas programados) × 100 | ≥ 99% |
| Tempo médio de disparo | Média dos desvios entre horário programado e horário real de disparo | ≤ 60 segundos |

### Metodologia de Validação
1. **Configuração:** Cadastrar 10 medicamentos com horários distribuídos ao longo de 7 dias consecutivos
2. **Monitoramento:** Registrar automaticamente o timestamp de cada alerta disparado versus o horário programado
3. **Análise:** Ao final dos 7 dias, calcular a taxa de sucesso e o tempo médio de desvio
4. **Critério de aprovação:** Taxa ≥ 99% e desvio médio ≤ 60 segundos
5. **Ferramenta:** Logs do servidor + relatório automatizado gerado pelo sistema

---

## Atributo de Qualidade: Usabilidade

### Definição
Capacidade do sistema de ser utilizado por cuidadores sem treinamento técnico, permitindo que completem tarefas principais de forma intuitiva.

### Meta
Um cuidador sem experiência prévia no sistema deve conseguir registrar um turno completo em no máximo **3 minutos** após o primeiro acesso.

### Métrica

| Métrica | Fórmula | Meta |
|---------|---------|------|
| Tempo para completar registro de turno | Tempo entre abertura do formulário e confirmação de envio | ≤ 3 minutos |
| Taxa de erros de preenchimento | Erros cometidos ÷ Total de campos preenchidos | ≤ 5% |

### Metodologia de Validação
1. Selecionar 3 cuidadores sem experiência prévia no sistema
2. Solicitar que cada um complete o registro de um turno sem auxílio
3. Cronometrar o tempo de cada sessão
4. Registrar erros de preenchimento e necessidade de reenvio
5. Critério de aprovação: todos completam em ≤ 3 minutos com ≤ 5% de erros

---

## Atributo de Qualidade: Segurança

### Definição
Capacidade do sistema de proteger dados sensíveis dos idosos e impedir acesso não autorizado.

### Meta
Nenhum usuário não autenticado deve conseguir acessar qualquer rota protegida do sistema. Senhas devem ser armazenadas com hash seguro.

### Métrica

| Métrica | Descrição | Meta |
|---------|-----------|------|
| Rotas protegidas sem autenticação | Tentativas de acesso direto a URLs protegidas sem login | 0 acessos bem-sucedidos |
| Senhas em texto plano | Verificação no banco de dados | 0 senhas em texto plano |

### Metodologia de Validação
1. Tentar acessar todas as rotas protegidas sem estar autenticado
2. Verificar que o sistema redireciona para o login em 100% dos casos
3. Inspecionar o banco de dados e confirmar que todas as senhas estão armazenadas como hash (scrypt)
4. Critério de aprovação: 0 rotas acessíveis sem autenticação, 0 senhas em texto plano