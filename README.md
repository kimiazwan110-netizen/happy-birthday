<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Birthday</title>
<style>
  body{
    background:#f6b1c3;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    font-family: monospace;
  }

  .card{
    background:#0d1117;
    padding:25px;
    border-radius:12px;
    width:320px;
    color:#c9d1d9;
    box-shadow:0 15px 40px rgba(0,0,0,.3);
  }

  .line{
    opacity:0;
    animation: show 0.6s forwards;
  }

  .line:nth-child(1){ animation-delay:0.5s }
  .line:nth-child(2){ animation-delay:1.1s }
  .line:nth-child(3){ animation-delay:1.7s }
  .line:nth-child(4){ animation-delay:2.3s }
  .line:nth-child(5){ animation-delay:3s }

  @keyframes show{
    from{
      opacity:0;
      transform: translateY(10px);
    }
    to{
      opacity:1;
      transform: translateY(0);
    }
  }

  .pink{ color:#ff7b72; }
  .green{ color:#7ee787; }
</style>
</head>
<body>

<div class="card">
  <div class="line pink">.Happy_Birthday {</div>
  <div class="line">&nbsp;&nbsp;font-family: <span class="green">'My Love'</span>;</div>
  <div class="line">&nbsp;&nbsp;content: <span class="green">"Happy Birthday 🎉"</span>;</div>
  <div class="line">&nbsp;&nbsp;color: <span class="pink">#c2185b</span>;</div>
  <div class="line pink">}</div>
</div>

</body>
</html>
