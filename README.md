<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ver ofertas</title>

  <!-- TikTok Pixel Code Start -->
  <script>
    !function (w, d, t) {
      w.TiktokAnalyticsObject = t;
      var ttq = w[t] = w[t] || [];
      ttq.methods = ["page", "track", "identify", "instances", "debug", "on", "off", "once", "ready", "alias", "group", "enableCookie", "disableCookie"];
      ttq.setAndDefer = function (t, e) {
        t[e] = function () {
          t.push([e].concat(Array.prototype.slice.call(arguments, 0)))
        }
      };
      for (var i = 0; i < ttq.methods.length; i++) ttq.setAndDefer(ttq, ttq.methods[i]);
      ttq.instance = function (t) {
        for (var e = ttq._i[t] || [], n = 0; n < ttq.methods.length; n++) ttq.setAndDefer(e, ttq.methods[n]);
        return e
      };
      ttq.load = function (e, n) {
        var i = "https://analytics.tiktok.com/i18n/pixel/events.js";
        ttq._i = ttq._i || {};
        ttq._i[e] = [];
        ttq._i[e]._u = i;
        ttq._t = ttq._t || {};
        ttq._t[e] = +new Date;
        ttq._o = ttq._o || {};
        ttq._o[e] = n || {};
        var o = document.createElement("script");
        o.type = "text/javascript";
        o.async = !0;
        o.src = i + "?sdkid=" + e + "&lib=" + t;
        var a = document.getElementsByTagName("script")[0];
        a.parentNode.insertBefore(o, a)
      };

      ttq.load('D5NE7M3C77UALNU7JGP0'); /* Pixel ID configurado */
      ttq.page();
    }(window, document, 'ttq');
  </script>
  <!-- TikTok Pixel Code End -->

  <style>
    body{
      margin:0;
      font-family: Arial, Helvetica, sans-serif;
      background:#ffffff;
      color:#111;
      display:flex;
      align-items:center;
      justify-content:center;
      height:100vh;
      text-align:center;
      padding:20px;
    }
    .box{
      max-width:520px;
    }
    h1{
      font-size:22px;
      margin:0 0 10px;
    }
    p{
      font-size:15px;
      opacity:.85;
      margin:0 0 18px;
    }
    a.btn{
      display:inline-block;
      padding:14px 18px;
      border-radius:12px;
      text-decoration:none;
      background:#000;
      color:#fff;
      font-weight:700;
    }
    .small{
      margin-top:14px;
      font-size:12px;
      opacity:.6;
    }
  </style>
</head>

<body>
  <div class="box">
    <h1>Carregando ofertas…</h1>
    <p>Você será redirecionado automaticamente para a vitrine.</p>

    <a class="btn" id="manualBtn" href="#">Clique aqui se não redirecionar</a>

    <div class="small">Aguarde 1 segundo…</div>
  </div>

  <script>
    // Link da vitrine Shopee configurado
    const destino = "https://collshp.com/bellaglowvibestore";

    // botão manual
    document.getElementById("manualBtn").href = destino;

    // dispara evento no pixel antes de ir
    function redirecionar() {
      try {
        if (window.ttq) {
          ttq.track('ViewContent', {
            content_name: 'Vitrine Shopee',
            content_type: 'affiliate_store'
          });
        }
      } catch (e) {}

      // redirecionamento rápido
      window.location.replace(destino);
    }

    // espera mínima para o pixel carregar e registrar
    setTimeout(redirecionar, 800);
  </script>
</body>
</html>
