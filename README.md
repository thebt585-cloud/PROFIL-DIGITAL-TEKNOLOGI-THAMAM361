# PROFIL-DIGITAL-TEKNOLOGI-THAMAM361
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>THAMAM361 | Profil</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:'Poppins',sans-serif;
}

body{
  background:linear-gradient(135deg,#141E30,#243B55);
  color:#fff;
  display:flex;
  justify-content:center;
}

/* WRAPPER AGAR PAS DI HP */
.wrapper{
  width:100%;
  max-width:420px;
}

/* HEADER */
header{
  text-align:center;
  padding:32px 16px;
}

header img{
  width:110px;
  height:110px;
  border-radius:50%;
  border:4px solid #00e0ff;
  object-fit:cover;
  margin-bottom:10px;
}

header h1{
  font-size:20px;
}

header p{
  font-size:13px;
  color:#ccc;
}

/* CONTAINER */
.container{
  padding:16px;
}

/* CARD */
.card{
  background:rgba(255,255,255,0.08);
  border-radius:14px;
  padding:18px;
  margin-bottom:16px;
  backdrop-filter:blur(10px);
}

.card h2{
  color:#00e0ff;
  font-size:17px;
  margin-bottom:10px;
}

/* ABOUT */
.about p{
  font-size:14px;
  line-height:1.7;
}

/* SKILLS */
.skills{
  display:flex;
  flex-wrap:wrap;
  gap:8px;
}

.skills span{
  background:#00e0ff;
  color:#000;
  padding:6px 14px;
  border-radius:20px;
  font-size:12px;
  font-weight:600;
}

/* PROJECT */
.project h3{
  font-size:14px;
}

.project p{
  font-size:12px;
  color:#ddd;
}

/* CONTACT */
.contact a{
  display:flex;
  align-items:center;
  justify-content:center;
  gap:10px;
  text-decoration:none;
  background:#00e0ff;
  color:#000;
  padding:14px;
  border-radius:12px;
  margin-top:10px;
  font-weight:600;
  font-size:14px;
}

/* FOOTER */
footer{
  text-align:center;
  padding:14px;
  font-size:12px;
  color:#aaa;
}
</style>
</head>

<body>

<div class="wrapper">

<header>
  <img src="FOTO.jpeg" alt="Foto Profil">
  <h1>THAMAM361</h1>
  <p>Web Developer | Digital Creator | Freelancer</p>
</header>

<div class="container">

  <div class="card about">
    <h2>👤 Tentang Saya</h2>
    <p>
      Saya adalah digital creator yang fokus pada pembuatan website,
      produk digital, dan solusi online yang modern, responsif,
      dan mudah digunakan.
    </p>
  </div>

  <div class="card">
    <h2>🛠 Skill</h2>
    <div class="skills">
      <span>HTML</span>
      <span>CSS</span>
      <span>JavaScript</span>
      <span>UI/UX</span>
      <span>Web Design</span>
      <span>Produk Digital</span>
    </div>
  </div>

  <div class="card">
    <h2>📂 Project</h2>
    <div class="project">
      <h3>Website Jualan</h3>
      <p>Landing page + WhatsApp + pembayaran.</p>
    </div>
    <div class="project">
      <h3>Web Profil</h3>
      <p>Profil personal modern & mobile friendly.</p>
    </div>
  </div>

  <div class="card contact">
    <h2>📞 Kontak & Sosial</h2>

    <a href="https://wa.me/6285123622237"><i class="fab fa-whatsapp"></i> WhatsApp</a>
    <a href="https://instagram.com/thamam361"><i class="fab fa-instagram"></i> Instagram</a>
    <a href="https://tiktok.com/@thamam361"><i class="fab fa-tiktok"></i> TikTok</a>
    <a href="https://youtube.com/@thamam361"><i class="fab fa-youtube"></i> YouTube</a>
  </div>

</div>

<footer>
  © 2026 | THAMAM361 🚀
</footer>

</div>

</body>
</html>
