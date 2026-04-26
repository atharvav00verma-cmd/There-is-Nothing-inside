<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Nothing inside</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      background-color: #0f172a;
      color: #e2e8f0;
      font-family: Arial, sans-serif;
      text-align: center;
      padding-top: 100px;
      margin: 0;
    }

    .container {
      width: 80%;
      max-width: 400px;
      margin: auto;
    }

    .progress-bar {
      width: 100%;
      background-color: #1e293b;
      border-radius: 10px;
      overflow: hidden;
      margin-top: 20px;
    }

    .progress {
      height: 20px;
      width: 0%;
      background: linear-gradient(90deg, #22c55e, #4ade80);
      transition: width 0.05s;
    }

    #message {
      margin-top: 30px;
      font-size: 20px;
      display: none;
    }
  </style>
</head>

<body>

  <div class="container">
    <h2>Opening file...</h2>
    <p>Please wait...</p>

    <div class="progress-bar">
      <div class="progress" id="progress"></div>
    </div>

    <div id="message">
      😂 You really thought something was here?<br><br>
      <strong>Gotcha!</strong>
    </div>
  </div>

  <script>
    const progress = document.getElementById("progress");
    const message = document.getElementById("message");

    let width = 0;

    const interval = setInterval(() => {
      if (width >= 100) {
        clearInterval(interval);
        message.style.display = "block";
      } else {
        width += 3;
        progress.style.width = width + "%";
      }
    }, 25);
  </script>

</body>
</html>
