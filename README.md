# bonos
Bonos para clientes que se les entrega luego de haber participado en un evento de adquirir 2 productos en 44.900 pesos cop 
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>¡Tus Bonos!</title>
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(135deg, #f5f7fa, #e0e7ff);
      margin: 0;
      padding: 20px;
      text-align: center;
      color: #333;
    }
    .container {
      max-width: 500px;
      margin: auto;
      background: white;
      padding: 30px;
      border-radius: 16px;
      box-shadow: 0 6px 20px rgba(0,0,0,0.1);
    }
    h1 {
      color: #2c3e50;
      margin-bottom: 20px;
    }
    .btn-scan {
      background: #ff6b6b;
      color: white;
      border: none;
      padding: 14px 28px;
      font-size: 18px;
      border-radius: 12px;
      cursor: pointer;
      margin: 20px 0;
      transition: background 0.3s;
    }
    .btn-scan:hover {
      background: #e55a5a;
    }
    .bonos {
      margin-top: 30px;
      display: none;
    }
    .bono-item {
      background: #f9f9ff;
      padding: 15px;
      margin: 15px 0;
      border-left: 4px solid #4a6cf7;
      border-radius: 8px;
      text-align: left;
      font-weight: bold;
    }
    .codigo {
      background: #eef2ff;
      padding: 8px;
      border-radius: 6px;
      margin-top: 5px;
      font-family: monospace;
      letter-spacing: 2px;
      color: #2c5282;
    }
    .precio {
      font-size: 18px;
      font-weight: bold;
      color: #27ae60;
      margin: 15px 0;
    }

    /* Estilos para redes sociales */
    .redes {
      margin-top: 30px;
      padding-top: 20px;
      border-top: 1px solid #eee;
      color: #555;
    }
    .redes a {
      text-decoration: none;
      color: #4a6cf7;
      font-weight: bold;
      margin: 0 10px;
      display: inline-block;
    }
    .redes a:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>🎉 ¡Gracias por tu compra!</h1>
    <p>Has comprado 2 productos por <strong>$44.990 COP</strong></p>
    <p class="precio">¡Como agradecimiento, obtén estos bonos exclusivos!</p>

    <button class="btn-scan" onclick="generarBonos()">📱 Escanear Código o Activar Bonos</button>

    <div class="bonos" id="bonos">
      <div class="bono-item">
        <div>👕 30% de descuento en tiendas de ropa deportiva</div>
        <div class="codigo" id="bono1">Cargando...</div>
      </div>
      <div class="bono-item">
        <div>💄 30% de descuento en maquillaje</div>
        <div class="codigo" id="bono2">Cargando...</div>
      </div>
      <div class="bono-item">
        <div>💉 50% de descuento en tatuajes a domicilio</div>
        <div class="codigo" id="bono3">Cargando...</div>
      </div>
      <p style="margin-top: 20px; font-style: italic; color: #555;">
        *Válido hasta el 31 de diciembre de 2026. No canjeable por dinero en efectivo.
      </p>
    </div>

    <!-- Redes sociales -->
    <div class="redes">
      <p>¿Preguntas o comentarios? ¡Síguenos!</p>
      <a href="https://www.facebook.com/DavePena" target="_blank" rel="noopener">📘 Facebook: Dave Peña</a><br>
      <a href="https://www.instagram.com/dave_psierra/" target="_blank" rel="noopener">📸 Instagram: @dave_psierra</a>
    </div>
  </div>

  <script>
    function generarCodigo() {
      const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
      let codigo = 'BONO-';
      for (let i = 0; i < 5; i++) {
        codigo += chars.charAt(Math.floor(Math.random() * chars.length));
      }
      return codigo;
    }

    function generarBonos() {
      document.getElementById('bonos').style.display = 'block';
      document.getElementById('bono1').textContent = generarCodigo();
      document.getElementById('bono2').textContent = generarCodigo();
      document.getElementById('bono3').textContent = generarCodigo();
      
      // Evitar múltiples clics
      document.querySelector('.btn-scan').disabled = true;
      document.querySelector('.btn-scan').textContent = '✔️ Bonos ya generados';
    }
  </script>
</body>
</html>
