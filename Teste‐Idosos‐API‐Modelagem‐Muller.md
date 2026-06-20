<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Teste de API — Análise de Valor de Fronteira (BVA)</h1>
<h2>Endpoint</h2>
<p><code>POST /api/idosos</code></p>
<h2>Técnica aplicada: Análise de Valor de Fronteira (BVA)</h2>
<p>A Análise de Valor de Fronteira (BVA — Boundary Value Analysis) testa os valores nos limites das partições de entrada. Para o campo <code>dataNascimento</code>, a regra de negócio define que a data não pode estar no futuro. O limite (fronteira) é a data de hoje (19/06/2026). Os valores testados cobrem: abaixo da fronteira (passado), exatamente na fronteira (hoje), acima da fronteira (futuro), e entradas inválidas.</p>
<h2>Valores de Fronteira</h2>

ID | Valor | Posição na fronteira | Resultado Esperado
-- | -- | -- | --
BVA-1 | 1950-03-15 | Abaixo (passado distante) | 201 — Idoso cadastrado com sucesso
BVA-2 | 2026-06-19 | Exatamente no limite (hoje) | 201 — Idoso cadastrado com sucesso
BVA-3 | 2026-06-20 | Acima (um dia no futuro) | 400 — Data de nascimento não pode estar no futuro
BVA-4 | 19/06/2026 | Formato inválido | 400 — Data de nascimento inválida
BVA-5 | "" | Ausente | 400 — Data de nascimento obrigatória


<h2>Casos de Teste</h2>
<h3>CT01 — BVA-1: Data válida no passado</h3>
<pre><code class="language-json">{
  "nome": "Maria Silva",
  "dataNascimento": "1950-03-15"
}
</code></pre>
<p><strong>Resultado esperado:</strong> 201 — Idoso cadastrado com sucesso</p>
<hr>
<h3>CT02 — BVA-2: Data exatamente hoje (fronteira)</h3>
<pre><code class="language-json">{
  "nome": "Maria Silva",
  "dataNascimento": "2026-06-19"
}
</code></pre>
<p><strong>Resultado esperado:</strong> 201 — Idoso cadastrado com sucesso</p>
<hr>
<h3>CT03 — BVA-3: Data um dia no futuro (acima da fronteira)</h3>
<pre><code class="language-json">{
  "nome": "Maria Silva",
  "dataNascimento": "2026-06-20"
}
</code></pre>
<p><strong>Resultado esperado:</strong> 400 — Data de nascimento não pode estar no futuro</p>
<hr>
<h3>CT04 — BVA-4: Formato de data inválido</h3>
<pre><code class="language-json">{
  "nome": "Maria Silva",
  "dataNascimento": "19/06/2026"
}
</code></pre>
<p><strong>Resultado esperado:</strong> 400 — Data de nascimento inválida</p>
<hr>
<h3>CT05 — BVA-5: Data ausente</h3>
<pre><code class="language-json">{
  "nome": "Maria Silva",
  "dataNascimento": ""
}
</code></pre>
<p><strong>Resultado esperado:</strong> 400 — Data de nascimento obrigatória</p></body></html><!--EndFragment-->
</body>
</html>