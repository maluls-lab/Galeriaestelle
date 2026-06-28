<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Galeria</title>

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

body{
  font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
  background:#fff;
  color:#111;
}

.topo{
  position:sticky;
  top:0;
  background:white;
  z-index:10;
  padding:18px 16px 10px;
  border-bottom:1px solid #eee;
}

.voltar{
  color:#007aff;
  text-decoration:none;
  font-size:17px;
}

h1{
  margin-top:10px;
  font-size:34px;
}

.subtitulo{
  color:#777;
  font-size:15px;
  margin-top:4px;
}

.galeria{
  padding:10px;
  display:grid;
  grid-template-columns:repeat(3, 1fr);
  gap:3px;
}

.foto{
  width:100%;
  aspect-ratio:1/1;
  object-fit:cover;
  cursor:pointer;
}

/* Tela cheia */
.lightbox{
  display:none;
  position:fixed;
  inset:0;
  background:#000;
  z-index:999;
  align-items:center;
  justify-content:center;
  flex-direction:column;
}

.lightbox img{
  max-width:100%;
  max-height:82vh;
  object-fit:contain;
}

.fechar{
  position:absolute;
  top:18px;
  right:20px;
  color:white;
  font-size:32px;
  cursor:pointer;
}

.info{
  color:white;
  padding:15px;
  font-size:15px;
  text-align:center;
}

.botoes{
  position:absolute;
  bottom:20px;
  width:100%;
  display:flex;
  justify-content:space-around;
  color:white;
  font-size:24px;
}
</style>
</head>

<body>

<div class="topo">
  <a class="voltar" href="COLE_AQUI_O_LINK_PARA_VOLTAR">← Voltar</a>
  <h1>Fotos</h1>
  <div class="subtitulo">Todas as fotos</div>
</div>

<div class="galeria">

  <!-- Troque os links abaixo pelas imagens da sua personagem -->
  <img class="foto" src="https://picsum.photos/id/1011/500/500" onclick="abrir(this.src, '27 de junho')">
  <img class="foto" src="https://picsum.photos/id/1027/500/500" onclick="abrir(this.src, '26 de junho')">
  <img class="foto" src="https://picsum.photos/id/1035/500/500" onclick="abrir(this.src, '25 de junho')">

  <img class="foto" src="https://picsum.photos/id/1043/500/500" onclick="abrir(this.src, '20 de junho')">
  <img class="foto" src="https://picsum.photos/id/1050/500/500" onclick="abrir(this.src, '18 de junho')">
  <img class="foto" src="https://picsum.photos/id/1062/500/500" onclick="abrir(this.src, '15 de junho')">

  <img class="foto" src="https://picsum.photos/id/1074/500/500" onclick="abrir(this.src, '10 de junho')">
  <img class="foto" src="https://picsum.photos/id/1084/500/500" onclick="abrir(this.src, '8 de junho')">
  <img class="foto" src="https://picsum.photos/id/1080/500/500" onclick="abrir(this.src, '5 de junho')">

  <img class="foto" src="https://picsum.photos/id/1069/500/500" onclick="abrir(this.src, '1 de junho')">
  <img class="foto" src="https://picsum.photos/id/1005/500/500" onclick="abrir(this.src, '30 de maio')">
  <img class="foto" src="https://picsum.photos/id/1015/500/500" onclick="abrir(this.src, '28 de maio')">

</div>

<div class="lightbox" id="lightbox">
  <span class="fechar" onclick="fechar()">×</span>
  <img id="imagemAberta">
  <div class="info" id="dataFoto"></div>

  <div class="botoes">
    <span>♡</span>
    <span>↗</span>
    <span>🗑</span>
  </div>
</div>

<script>
function abrir(src, data){
  document.getElementById("imagemAberta").src = src;
  document.getElementById("dataFoto").innerText = data;
  document.getElementById("lightbox").style.display = "flex";
}

function fechar(){
  document.getElementById("lightbox").style.display = "none";
}
</script>

</body>
</html>
