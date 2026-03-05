<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Department Policy</title>
  <style>
    :root{
      --bg:#0b1220;
      --card:#0f1a2f;
      --text:#e8eefc;
      --muted:#b8c4e6;
      --accent:#7aa2ff;
      --danger:#ff6b6b;
      --line:rgba(255,255,255,.14);
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      background: radial-gradient(1200px 600px at 20% 0%, rgba(122,162,255,.18), transparent 60%),
                  radial-gradient(1000px 500px at 90% 20%, rgba(255,107,107,.12), transparent 55%),
                  var(--bg);
      color:var(--text);
      line-height:1.55;
    }
    header{
      padding: 42px 18px 10px;
      text-align:center;
    }
    header h1{
      margin:0;
      font-size: clamp(28px, 3.5vw, 42px);
      letter-spacing:.4px;
    }
    header p{
      margin:10px auto 0;
      max-width: 820px;
      color:var(--muted);
    }
    .wrap{
      max-width: 960px;
      margin: 0 auto;
      padding: 18px 18px 56px;
    }
    .card{
      background: linear-gradient(180deg, rgba(255,255,255,.06), rgba(255,255,255,.03));
      border: 1px solid var(--line);
      border-radius: 16px;
      padding: 22px 20px;
      box-shadow: 0 10px 30px rgba(0,0,0,.25);
      backdrop-filter: blur(8px);
    }
    .row{
      display:grid;
      grid-template-columns: 1.25fr .75fr;
      gap: 16px;
    }
    @media (max-width: 820px){
      .row{grid-template-columns:1fr}
    }
    h2{
      margin:0 0 10px;
      font-size: 20px;
    }
    .subtitle{
      color:var(--muted);
      margin:0 0 14px;
    }
    .note{
      border-left: 4px solid var(--accent);
      padding: 12px 12px;
      background: rgba(122,162,255,.10);
      border-radius: 10px;
      color: var(--text);
      margin: 14px 0 18px;
    }
    ul{
      margin: 0;
      padding-left: 20px;
    }
    li{ margin: 8px 0; }
    .pill{
      display:inline-flex;
      align-items:center;
      gap:8px;
      padding: 8px 10px;
      border-radius: 999px;
      border: 1px solid var(--line);
      color: var(--muted);
      background: rgba(255,255,255,.03);
      font-size: 13px;
    }
    .divider{
      margin: 18px 0;
      border: 0;
      border-top: 1px dashed var(--line);
    }
    .warn{
      border-left: 4px solid var(--danger);
      padding: 12px 12px;
      background: rgba(255,107,107,.10);
      border-radius: 10px;
      margin-top: 14px;
    }
    footer{
      margin-top: 16px;
      color: var(--muted);
      font-size: 13px;
      text-align:center;
    }
    .titleline{
      display:flex;
      flex-wrap:wrap;
      justify-content:center;
      gap:10px;
      margin-top: 14px;
    }
    .brand{
      font-weight: 700;
      color: var(--text);
    }
    .small{
      font-size: 14px;
      color: var(--muted);
    }
  </style>
</head>
<body>
  <header>
    <h1>Department Policy</h1>
    <p><strong>Our initial policy | Departments</strong></p>

    <div class="titleline">
      <span class="pill">✅ Requirements</span>
      <span class="pill">🎙️ Voice Chat</span>
      <span class="pill">🔞 Age Rule</span>
    </div>
  </header>

  <main class="wrap">
    <section class="card">
      <div class="row">
        <div>
          <h2>Policy Overview</h2>
          <p class="subtitle">
            These are the requirements you need to follow while in our departments or on our server; if not, you will be excluded from our server.
          </p>

          <div class="note">
            <strong>Important:</strong> Discord voice chat is used for general communication and age verification.
          </div>

          <h2>Requirements</h2>
          <ul>
            <li>An <strong>ERLC</strong> account.</li>
            <li>A <strong>Discord</strong> account.</li>
            <li>Access to <strong>Discord voice chat</strong>.</li>
            <li>You must be <strong>13 or older</strong>. Any lower will result in a ban for <strong>"Underage"</strong>.</li>
          </ul>

          <hr class="divider" />

          <div class="warn">
            <strong>Voice Chat Requirement:</strong>
            If you can’t use Discord voice chat, you won’t be able to participate, as it’s used for general communication and age verification.
          </div>
        </div>

        <div>
          <h2>Server</h2>
          <p class="small">
            <span class="brand">UKWL | West London Roleplay</span>
          </p>

          <hr class="divider" />

          <h2>Quick Reminder</h2>
          <ul>
            <li>Meet all requirements before joining departments.</li>
            <li>Be ready to join voice chat when requested.</li>
            <li>Follow server rules to avoid removal.</li>
          </ul>
        </div>
      </div>
    </section>

    <footer>
      © <span id="year"></span> UKWL | West London Roleplay — Department Policy
    </footer>
  </main>

  <script>
    // Set current year in footer
    document.getElementById("year").textContent = new Date().getFullYear();
  </script>
</body>
</html>
