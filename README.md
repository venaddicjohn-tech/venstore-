<!DOCTYPE html>
<html lang="ms">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>VenStore - Diamond ML</title>
  <style>
    body {
      font-family: 'Arial', sans-serif;
      background: linear-gradient(135deg, #000000, #0a1f4c);
      color: #f8fafc;
      margin: 0;
    }
    header {
      padding: 30px;
      text-align: center;
      background: #000000;
      border-bottom: 2px solid #1e40af;
    }
    header h1 { margin: 0; font-size: 2em; color: #22c55e; }
    section { padding: 20px; max-width: 1000px; margin: auto; }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }
    .card {
      background: #0a1f4c;
      border-radius: 16px;
      padding: 20px;
      box-shadow: 0 10px 25px rgba(0,0,0,.5);
      transition: transform 0.3s;
    }
    .card:hover { transform: scale(1.05); }
    .card h3 { margin-top: 0; color: #22c55e; }
    button {
      width: 100%;
      padding: 12px;
      border-radius: 10px;
      border: none;
      background: #3b82f6;
      font-weight: bold;
      cursor: pointer;
      transition: background 0.3s;
    }
    button:hover { background: #2563eb; }
    form input {
      width: 100%;
      padding: 12px;
      margin-bottom: 12px;
      border-radius: 8px;
      border: none;
    }
    .qr-section { text-align: center; margin-top: 20px; }
    .qr-section img { width: 180px; height: 180px; }
    footer {
      text-align: center;
      padding: 16px;
      font-size: 14px;
      background: #000000;
      border-top: 2px solid #1e40af;
    }
  </style>
</head>
<body>

<header>
  <h1>VenStore</h1>
  <p>Top-Up Diamond ML | Pro Gaming Style</p>
</header>

<section>
  <h2>Pakej Diamond</h2>
  <div class="grid">
    <div class="card">
      <h3>86 Diamond</h3>
      <p>RM5</p>
      <button onclick="selectPack('86 Diamond - RM5')">Beli</button>
    </div>
    <div class="card">
      <h3>172 Diamond</h3>
      <p>RM10</p>
      <button onclick="selectPack('172 Diamond - RM10')">Beli</button>
    </div>
    <div class="card">
      <h3>257 Diamond</h3>
      <p>RM15</p>
      <button onclick="selectPack('257 Diamond - RM15')">Beli</button>
    </div>
  </div>
</section>

<section>
  <h2>Maklumat Pembeli</h2>
  <form onsubmit="sendWhatsApp(event)">
    <input type="text" id="userid" placeholder="ID Pemain" required />
    <input type="text" id="server" placeholder="Server (contoh: 1234)" required />
    <input type="text" id="pack" placeholder="Pakej Dipilih" readonly required />
    <button type="submit">Hantar ke WhatsApp</button>
  </form>
  <div class="qr-section">
    <p>Bayar melalui DuitNow:</p>
    <img src="https://via.placeholder.com/180" alt="QR DuitNow" />
  </div>
</section>

<section>
  <h2>Cara Top-Up</h2>
  <ol>
    <li>Pilih pakej diamond</li>
    <li>Isi ID & Server</li>
    <li>Hantar maklumat melalui WhatsApp atau scan QR DuitNow</li>
    <li>Buat bayaran & diamond terus masuk</li>
  </ol>
</section>

<footer>
  <p>© 2025 VenStore | Tidak berafiliasi dengan Moonton</p>
</footer>

<script>
  function selectPack(name) {
    document.getElementById('pack').value = name;
    window.scrollTo({ top: document.body.scrollHeight, behavior: 'smooth' });
  }

  function sendWhatsApp(e) {
    e.preventDefault();
    const id = document.getElementById('userid').value;
    const server = document.getElementById('server').value;
    const pack = document.getElementById('pack').value;

    const phone = '60123456789'; // GANTI dengan nombor WhatsApp anda
    const text = `Tempahan Diamond ML%0AID: ${id}%0AServer: ${server}%0APakej: ${pack}`;

    window.open(`https://wa.me/${phone}?text=${text}`, '_blank');
  }
</script>

</body>
</html>


