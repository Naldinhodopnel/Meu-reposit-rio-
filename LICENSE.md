<!DOCTYPE html><html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Meu Site</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f4f4f4;
    }header {
  background: #333;
  color: white;
  padding: 15px;
  text-align: center;
}

nav {
  background: #555;
  padding: 10px;
  text-align: center;
}

nav a {
  color: white;
  margin: 0 10px;
  text-decoration: none;
  font-weight: bold;
}

nav a:hover {
  text-decoration: underline;
}

.container {
  padding: 20px;
}

.card {
  background: white;
  padding: 15px;
  margin-bottom: 15px;
  border-radius: 10px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

footer {
  background: #333;
  color: white;
  text-align: center;
  padding: 10px;
  position: fixed;
  bottom: 0;
  width: 100%;
}

button {
  padding: 10px 15px;
  border: none;
  background: #28a745;
  color: white;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background: #218838;
}

  </style>
</head>
<body><header>
  <h1>Meu Primeiro Site</h1>
  <p>Feito com HTML, CSS e JavaScript</p>
</header><nav>
  <a href="#">Início</a>
  <a href="#">Sobre</a>
  <a href="#">Contato</a>
</nav><div class="container">
  <div class="card">
    <h2>Bem-vindo!</h2>
    <p>Esse é um site simples criado do zero.</p>
    <button onclick="mostrarMensagem()">Clique aqui</button>
  </div>  <div class="card">
    <h2>Sobre</h2>
    <p>Você pode modificar esse código como quiser.</p>
  </div>
</div><footer>
  <p>© 2026 - Meu Site</p>
</footer><script>
  function mostrarMensagem() {
    alert("Você clicou no botão!");
  }
</script></body>
</html>
