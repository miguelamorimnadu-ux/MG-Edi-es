<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MG EDIÇÕES</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;}
body{font-family:Arial;background:#0b0b0b;color:white;overflow-x:hidden;}

.fade-in{opacity:0;transform:translateY(40px);transition:1s;}
.fade-in.show{opacity:1;transform:translateY(0);}

header{
    text-align:center;
    padding:50px 20px;
    background:linear-gradient(90deg,#000,#111,#000);
    border-bottom:3px solid #00aaff;
}
header h1{font-size:45px;color:#00aaff;}
header p{color:#ccc;}

section{padding:60px 20px;max-width:1100px;margin:auto;}
h2{text-align:center;margin-bottom:40px;font-size:34px;color:#ff2d2d;}

.servicos{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:25px;
}
.card{
    background:#1a1a1a;
    padding:25px;
    border-radius:12px;
    text-align:center;
    transition:.4s;
    border:1px solid #222;
}
.card:hover{
    transform:scale(1.05) rotate(1deg);
    border-color:#00aaff;
    box-shadow:0 0 20px #00aaff55;
}
.card h3{color:#00aaff;margin-bottom:10px;}

.mensagem{
    text-align:center;
    margin-top:30px;
    font-size:22px;
    color:#ddd;
    background:#141414;
    padding:30px;
    border-radius:12px;
    border:1px solid #222;
}

/* BOTÕES SOCIAIS */
.redes{
    text-align:center;
    margin-top:40px;
}

.redes a{
    display:inline-block;
    margin:10px;
    padding:15px 30px;
    border-radius:30px;
    color:white;
    text-decoration:none;
    font-weight:bold;
    transition:.3s;
}

.insta{background:linear-gradient(45deg,#ff2d2d,#00aaff);}
.tiktok{background:black;border:2px solid #00aaff;}
.whatsapp{background:#25D366;}

.redes a:hover{transform:scale(1.1);}

footer{
    text-align:center;
    padding:20px;
    background:black;
    color:#888;
    border-top:2px solid #00aaff;
}
</style>
</head>

<body>

<header class="fade-in">
<h1>MG EDIÇÕES</h1>
<p>Fotografia • Edição Profissional • Logos • Uniformes</p>
</header>

<section class="fade-in">
<h2>Nossos Serviços</h2>
<div class="servicos">
<div class="card"><h3>📸 Fotografias</h3><p>Ensaios, esportes e eventos profissionais.</p></div>
<div class="card"><h3>🎨 Edição de Fotos</h3><p>Efeitos, correções e artes digitais.</p></div>
<div class="card"><h3>🛡️ Criação de Logos</h3><p>Identidade visual moderna.</p></div>
<div class="card"><h3>👕 Uniformes</h3><p>Design de uniformes esportivos.</p></div>
</div>

<div class="mensagem">
💬 <strong>Adoraríamos ajudar aqueles que querem nossa ajuda.</strong>
</div>

<div class="redes">
<a class="insta" href="https://instagram.com/mg.edicao" target="_blank">📷 Instagram</a>
<a class="tiktok" href="https://tiktok.com/@mg.edicao" target="_blank">🎵 TikTok</a>
<a class="whatsapp" href="https://wa.me/5511991565357" target="_blank">💬 WhatsApp</a>
</div>

</section>

<footer>© 2026 MG EDIÇÕES — Todos os direitos reservados</footer>

<script>
const elements=document.querySelectorAll('.fade-in');
window.addEventListener('scroll',()=>{
    elements.forEach(el=>{
        if(el.getBoundingClientRect().top<window.innerHeight-100){
            el.classList.add('show');
        }
    });
});
</script>

</body>
</html>
