# Fiyatradar1
Tüm sektörler için fiyat karşılaştırma platformu


<!DOCTYPE html>

<html lang="tr">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>FiyatRadar | Akıllı Fiyat Karşılaştırma</title>

<style>

*{box-sizing:border-box}

body{margin:0;font-family:Arial,sans-serif;background:#f4f7fb;color:#17233b}

header{background:#102344;color:white;padding:22px 6%}

.logo{font-size:27px;font-weight:bold;color:#39d5ae}

.logo span{color:white}

nav{margin-top:15px;color:#d5e2f4;font-size:14px}

.hero{text-align:center;padding:65px 20px;background:linear-gradient(135deg,#102344,#176b86);color:white}

.hero h1{font-size:36px;margin:0 0 15px}

.hero p{color:#dceaf5;font-size:17px}

.search{display:flex;max-width:650px;margin:28px auto 0;background:white;padding:7px;border-radius:12px}

.search input{flex:1;min-width:0;border:0;padding:15px;font-size:16px;outline:none}

.search button{border:0;background:#10b994;color:white;padding:0 20px;border-radius:8px;font-weight:bold}

main{max-width:1050px;margin:35px auto;padding:0 18px}

h2{font-size:23px}

.categories{display:grid;grid-template-columns:repeat(3,1fr);gap:13px}

.category{background:white;padding:20px;border-radius:12px;text-align:center;box-shadow:0 3px 14px #14294b0b}

.category b{display:block;margin-top:9px}

.info{background:white;padding:25px;border-radius:14px;margin-top:30px;line-height:1.7}

footer{text-align:center;padding:28px;background:#102344;color:#cbd8e8;margin-top:45px}

@media(max-width:550px){.hero h1{font-size:28px}.categories{grid-template-columns:repeat(2,1fr)}}

</style>

</head>

<body>

<header>

<div class="logo">◉ Fiyat<span>Radar</span></div>

<nav>Alışveriş · Teknoloji · Yapı · Otomotiv · Gıda</nav>

</header>

<section class="hero">

<h1>Aradığın fiyat, Radarında!</h1>

<p>Ürünleri keşfet, fiyatları karşılaştır, avantajı yakala.</p>

<div class="search">

<input id="searchInput" placeholder="Hangi ürünü arıyorsun?">

<button onclick="searchProduct()">ARA</button>

</div>

</section>

<main>

<h2>Kategorileri keşfet</h2>

<div class="categories">

<div class="category">📱<b>Elektronik</b></div>

<div class="category">🏗️<b>İnşaat</b></div>

<div class="category">🚗<b>Otomotiv</b></div>

<div class="category">🏠<b>Ev ve Yaşam</b></div>

<div class="category">👕<b>Giyim</b></div>

<div class="category">🍎<b>Gıda</b></div>

<div class="category">⚙️<b>Sanayi</b></div>

<div class="category">💻<b>Bilgisayar</b></div>

<div class="category">📦<b>Diğer</b></div>

</div>

<div class="info">

<h2>FiyatRadar nasıl çalışır?</h2>

<p>FiyatRadar, farklı sektörlerdeki ürün ve hizmet fiyatlarını tek noktada karşılaştırmanı kolaylaştırmak için tasarlanıyor.</p>

<p>Amacımız: Daha bilinçli alışveriş, daha şeffaf fiyatlar.</p>

</div>

</main>

<footer>© 2026 FiyatRadar · Akıllı Fiyat Karşılaştırma Platformu</footer>

<script>

function searchProduct(){

const q=document.getElementById('searchInput').value.trim();

if(!q){alert('Lütfen bir ürün adı yazın.');return;}

alert('Arama özelliği hazırlanıyor: '+q);

}

</script>

</body>

</html>
