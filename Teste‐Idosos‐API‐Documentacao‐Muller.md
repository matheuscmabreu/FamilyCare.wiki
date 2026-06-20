<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentação da API — Cadastro de Idoso</h1>
<h2>Endpoint</h2>
<p><code>POST /api/idosos</code></p>
<h2>Descrição</h2>
<p>Responsável pelo cadastro de novos idosos no sistema FamilyCare.</p>
<h2>Requisição</h2>
<h3>Headers</h3>

Key | Value
-- | --
Content-Type | application/json


<h2>Respostas</h2>
<h3>201 — Idoso cadastrado com sucesso</h3>
<pre><code class="language-json">{
  "status": "sucesso",
  "mensagem": "Idoso cadastrado com sucesso",
  "dados": {
    "id": 1,
    "nome": "Maria Silva",
    "idade": 76,
    "dataNascimento": "1950-03-15",
    "dataCriacao": "2026-06-19T21:12:34.990008"
  }
}
</code></pre>
<h3>400 — Data de nascimento obrigatória</h3>
<pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Data de nascimento obrigatória",
  "codigoErro": "DATA_OBRIGATORIA"
}
</code></pre>
<h3>400 — Data de nascimento inválida</h3>
<pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Data de nascimento inválida",
  "codigoErro": "DATA_INVALIDA"
}
</code></pre>
<h3>400 — Data de nascimento não pode estar no futuro</h3>
<pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Data de nascimento não pode estar no futuro",
  "codigoErro": "DATA_FUTURA"
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>