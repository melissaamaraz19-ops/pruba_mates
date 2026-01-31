# [prueba_mate.txt](https://github.com/user-attachments/files/24986969/prueba_mate.txt)
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Latencia de Redes usando Ecuaciones Diferenciales</title>
  <style>
    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      margin: 0;
      padding: 0;
      color: #e0e6f0;
      background: #000814;
      overflow-x: hidden;
    }
    /* Fondo animado */
    #fondo {
      position: fixed;
      top: 0; left: 0;
      width: 100%; height: 100%;
      background: radial-gradient(circle at top, #0a1a3f, #000814);
      z-index: -1;
      overflow: hidden;
    }
    .estrella {
      position: absolute;
      width: 2px; height: 2px;
      background: white;
      border-radius: 50%;
      animation: mover 10s linear infinite;
    }
    @keyframes mover {
      from {transform: translateY(0);}
      to {transform: translateY(100vh);}
    }

    /* Portada */
    #portada {
      text-align: center;
      padding: 100px 20px;
    }
    #portada h1 {
      font-size: 2.5em;
      color: #4da3ff;
      text-shadow: 0 0 20px #00d4ff;
    }
    #portada p {
      font-size: 1.2em;
      margin-top: 20px;
      color: #c7d4ff;
      max-width: 700px;
      margin-left: auto;
      margin-right: auto;
    }
    #portada button {
      margin-top: 40px;
      padding: 16px 40px;
      background: linear-gradient(135deg, #00d4ff, #1f6ed4);
      color: white;
      border: none;
      border-radius: 12px;
      font-size: 20px;
      cursor: pointer;
      transition: transform 0.2s, box-shadow 0.2s;
    }
    #portada button:hover {
      transform: translateY(-3px);
      box-shadow: 0 0 25px #00d4ff;
    }

    /* Contenido principal */
    #contenido {
      display: none;
      animation: fadeIn 1s ease-in-out;
    }
    section {
      padding: 30px;
      margin: 30px auto;
      max-width: 800px;
      background: rgba(255,255,255,0.05);
      border-radius: 20px;
      box-shadow: 0 0 25px rgba(0,153,255,0.25);
      backdrop-filter: blur(8px);
    }
    h2 {
      color: #4da3ff;
      border-bottom: 2px solid #4da3ff;
      padding-bottom: 8px;
    }
    label {
      display: block;
      margin-top: 15px;
      color: #c7d4ff;
      font-weight: bold;
    }
    input {
      width: 100%;
      padding: 12px;
      margin-top: 8px;
      background-color: #0a192f;
      color: #ffffff;
      border: 1px solid #4da3ff;
      border-radius: 10px;
      font-size: 16px;
      transition: box-shadow 0.3s;
    }
    input:focus {
      outline: none;
      box-shadow: 0 0 15px #00d4ff;
    }
    button.calc {
      margin-top: 25px;
      padding: 14px;
      width: 100%;
      background: linear-gradient(135deg, #00d4ff, #1f6ed4);
      color: white;
      border: none;
      border-radius: 12px;
      font-size: 18px;
      cursor: pointer;
      transition: transform 0.2s, box-shadow 0.2s;
    }
    button.calc:hover {
      transform: translateY(-3px);
      box-shadow: 0 0 20px #00d4ff;
    }
    .resultado {
      margin-top: 20px;
      padding: 18px;
      background: rgba(0, 153, 255, 0.15);
      border-left: 5px solid #00d4ff;
      border-radius: 10px;
      font-size: 18px;
      font-weight: bold;
      text-shadow: 0 0 10px #00d4ff;
    }
    footer {
      background-color: #0a192f;
      color: #7faaff;
      text-align: center;
      padding: 15px;
      font-size: 14px;
      border-top: 2px solid #00d4ff;
    }
    @keyframes fadeIn {
      from {opacity: 0; transform: translateY(20px);}
      to {opacity: 1; transform: translateY(0);}
    }
  </style>
</head>
<body>
  <!-- Fondo animado -->
  <div id="fondo"></div>

  <!-- Portada inicial -->
  <div id="portada">
    <h1>Latencia de Redes usando Ecuaciones Diferenciales</h1>
    <p>Método de ecuación diferencial de primer orden</p>
    <p>
    <button onclick="mostrarContenido()"> Empezar</button>
  </div>

  <!-- Contenido principal -->
  <div id="contenido">
    <section>
      <h2>Modelo matemático</h2>
      <p>Usamos el siguiente modelo de ecuación diferencial:</p>
      <p><strong>dL/dt = kL + b</strong></p>
      <p>
        Donde:<br>
        L = latencia (ms)<br>
        t = tiempo<br>
        k = constante de crecimiento de la latencia<br>
        b = congestión base de la red
      </p>
      <p>Solución general: <strong>L(t) = (L₀ + b/k)e^(kt) − b/k</strong></p>
    </section>

    <section>
      <h2>Ingresa los datos</h2>
      <label>Latencia inicial L(0) (ms):</label>
      <input type="number" id="L0">

      <label>Constante de crecimiento (k):</label>
      <input type="number" id="k">

      <label>Congestión base de la red (b):</label>
      <input type="number" id="b">

      <label>Tiempo (t):</label>
      <input type="number" id="t">

      <button class="calc" onclick="calcular()">Calcular latencia</button>

      <div class="resultado" id="resultado"></div>
    </section>

    <footer>
      <p>Proyecto académico - Redes y Ecuaciones Diferenciales</p>
    </footer>
  </div>

  <script>
    // Generar estrellas en el fondo
    const fondo = document.getElementById("fondo");
    for (let i = 0; i < 100; i++) {
      let estrella = document.createElement("div");
      estrella.className = "estrella";
      estrella.style.left = Math.random() * window.innerWidth + "px";
      estrella.style.top = Math.random() * window.innerHeight + "px";
      estrella.style.animationDuration = (5 + Math.random() * 10) + "s";
      fondo.appendChild(estrella);
    }

    function mostrarContenido() {
      document.getElementById("portada").style.display = "none";
      document.getElementById("contenido").style.display = "block";
    }

    function calcular() {
      let L0 = parseFloat(document.getElementById("L0").value);
      let k = parseFloat(document.getElementById("k").value);
      let b = parseFloat(document.getElementById("b").value);
      let t = parseFloat(document.getElementById("t").value);

      if (isNaN(L0) || isNaN(k) || isNaN(b) || isNaN(t)) {
        document.getElementById("resultado").innerHTML = "⚠️ Ingresa todos los valores.";
        return;
      }
      if (k === 0) {
        document.getElementById("resultado").innerHTML = "⚠️ k no puede ser 0.";
        return;
      }

      let Lt = (L0 + b / k) * Math.exp(k * t) - (b / k);

           document.getElementById("resultado").innerHTML =
        `📡 La latencia en t = ${t} es: <strong>${Lt.toFixed(2)} ms</strong>`;
    }
  </script>

  <!-- Bloque de pestañas abiertas en el navegador (comentario para referencia futura) -->
  <!--
  # User's Edge browser tabs metadata. The tab with `IsCurrent=true` es la pestaña activa del usuario,
  mientras que las pestañas con `IsCurrent=false` son otras abiertas en segundo plano.
  edge_all_open_tabs = [
    {
      "pageTitle":"<WebsiteContent_R8wmYvuAbRB1acXoWdKdn></WebsiteContent_R8wmYvuAbRB1acXoWdKdn>",
      "pageUrl":"<WebsiteContent_R8wmYvuAbRB1acXoWdKdn></WebsiteContent_R8wmYvuAbRB1acXoWdKdn>",
      "tabId":-1,
      "isCurrent":true
    }
  ]
  -->

</body>
</html>

