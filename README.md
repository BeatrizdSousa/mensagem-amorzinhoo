<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Para Você 😘</title>
  <style>
    body {
      background-color: #ffe6ec;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      height: 100vh;
      font-family: Arial, sans-serif;
    }

    #emojis {
      font-size: 3rem;
      margin-bottom: 20px;
    }

    #mensagem {
      font-size: 2rem;
      font-weight: bold;
      color: #d6336c;
      opacity: 0;
      transition: opacity 2s;
    }
  </style>
</head>
<body>

  <div id="emojis"></div>
  <div id="mensagem">Gostosa da minha vida</div>

  <script>
    const emojis = "😘😘😘😘😘😘😘";
    const container = document.getElementById("emojis");
    const mensagem = document.getElementById("mensagem");

    let index = 0;

    const intervalo = setInterval(() => {
      container.textContent += emojis[index];
      index++;

      if (index === emojis.length) {
        clearInterval(intervalo);
        setTimeout(() => {
          mensagem.style.opacity = 1;
        }, 1000);
      }
    }, 700);
  </script>

</body>
</html>
