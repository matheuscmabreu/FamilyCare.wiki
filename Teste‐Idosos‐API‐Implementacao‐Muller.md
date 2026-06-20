<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Implementação no Postman — Cadastro de Idoso</h1>
<h2>Endpoint</h2>
<p><code>POST http://localhost:5000/api/idosos</code></p>
<h2>Configuração padrão da requisição</h2>
<h3>Headers</h3>

Key | Value
-- | --
Content-Type | application/json


<h3>Autenticação</h3>
<p>Não aplicável.</p>
<hr>
<h2>Caso de Teste 01 — Data válida no passado</h2>
<h3>Body (Request)</h3>
<pre><code class="language-json">{
  "nome": "Maria Silva",
  "dataNascimento": "1950-03-15"
}
</code></pre>
<h3>Script (Postman — Scripts &gt; Post-res)</h3>
<pre><code class="language-javascript">pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Idoso cadastrado com sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Idoso cadastrado com sucesso");
});
</code></pre>
<hr>
<h2>Caso de Teste 02 — Data exatamente hoje (fronteira)</h2>
<h3>Body (Request)</h3>
<pre><code class="language-json">{
  "nome": "Maria Silva",
  "dataNascimento": "2026-06-19"
}
</code></pre>
<h3>Script (Postman — Scripts &gt; Post-res)</h3>
<pre><code class="language-javascript">pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Idoso cadastrado com sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Idoso cadastrado com sucesso");
});
</code></pre>
<hr>
<h2>Caso de Teste 03 — Data um dia no futuro</h2>
<h3>Body (Request)</h3>
<pre><code class="language-json">{
  "nome": "Maria Silva",
  "dataNascimento": "2026-06-20"
}
</code></pre>
<h3>Script (Postman — Scripts &gt; Post-res)</h3>
<pre><code class="language-javascript">pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Data futura rejeitada", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Data de nascimento não pode estar no futuro");
});
</code></pre>
<hr>
<h2>Caso de Teste 04 — Formato de data inválido</h2>
<h3>Body (Request)</h3>
<pre><code class="language-json">{
  "nome": "Maria Silva",
  "dataNascimento": "19/06/2026"
}
</code></pre>
<h3>Script (Postman — Scripts &gt; Post-res)</h3>
<pre><code class="language-javascript">pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Data inválida", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Data de nascimento inválida");
});
</code></pre>
<hr>
<h2>Caso de Teste 05 — Data ausente</h2>
<h3>Body (Request)</h3>
<pre><code class="language-json">{
  "nome": "Maria Silva",
  "dataNascimento": ""
}
</code></pre>
<h3>Script (Postman — Scripts &gt; Post-res)</h3>
<pre><code class="language-javascript">pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Data obrigatória", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Data de nascimento obrigatória");
});
</code></pre></body></html><!--EndFragment-->
</body>
</html>