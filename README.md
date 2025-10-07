
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Galaxia del Amor</title>
<style>
body,html{
  margin:0;
  height:100%;
  background:#000;
  overflow:hidden;
  font-family:Georgia, serif; /* ✅ FUENTE POR DEFECTO */
}
canvas{display:block}

.player{
  position:fixed;
  bottom:70px; /* ✅ Subido para dejar espacio a los créditos */
  left:50%;
  transform:translateX(-50%);
  width:90%;
  max-width:600px;
  display:flex;
  align-items:center;
  gap:10px;
  padding:10px;
  border:2px solid #f60;
  border-radius:999px;
  background:rgba(0,0,0,0.3);
  box-shadow:0 0 15px #f60, 0 0 30px #f30;
  z-index:1000;
  color:#fff;
  font-size:14px;
  font-family:Georgia, serif;
}

.player button{
  background:0 0;
  border:none;
  color:#fff;
  font-size:22px;
  cursor:pointer;
  filter:drop-shadow(0 0 6px #ff6600);
  transition:transform .2s;
  font-family:Georgia, serif;
}
.player button:hover{
  transform:scale(1.2);
  filter:drop-shadow(0 0 10px #ff3300);
}

.progress{
  flex-grow:1;
  height:14px;
  background:rgba(255,255,255,.12);
  border-radius:999px;
  overflow:hidden;
  cursor:pointer;
  position:relative;
}
.progress-bar{
  height:100%;
  width:0%;
  background:linear-gradient(270deg,#f60,#f30,#f09,#f60);
  background-size:400% 400%;
  border-radius:999px;
  box-shadow:0 0 10px #f60;
  animation:flowing 6s ease infinite;
}
@keyframes flowing{
  0%{background-position:0 50%}
  50%{background-position:100% 50%}
  100%{background-position:0 50%}
}
.time{
  min-width:74px;
  text-align:right;
  font-size:12px;
  color:#fff;
  text-shadow:0 0 5px #f60;
  font-family:Georgia, serif;
}

/* Menú hamburguesa */
.menu-btn{
  position:fixed;
  top:15px;
  left:15px;
  z-index:2000;
  background:rgba(0,0,0,0.5);
  color:#fff;
  border:none;
  width:40px;
  height:40px;
  border-radius:50%;
  font-size:20px;
  cursor:pointer;
  outline:none;
  font-family:Georgia, serif;
}
.menu{
  position:fixed;
  top:0;
  left:0;
  width:280px;
  height:100vh;
  background:rgba(10,5,20,0.95);
  color:#fff;
  padding:20px;
  transform:translateX(-100%);
  transition:transform 0.3s ease;
  z-index:1500;
  overflow-y:auto;
  font-family:Georgia, serif;
}
.menu.active{transform:translateX(0)}
.menu h3{margin-top:0;color:#ff66aa}
.menu label{display:block;margin:12px 0}
.menu select, .menu button{
  width:100%;
  padding:8px;
  margin-top:5px;
  background:#222;
  color:#fff;
  border:1px solid #555;
  font-family:Georgia, serif;
}
.close-menu{
  position:absolute;
  top:15px;
  right:15px;
  background:transparent;
  border:none;
  color:#ff66aa;
  font-size:24px;
  cursor:pointer;
  font-family:Georgia, serif;
}

/* ✅ CRÉDITOS BIEN VISIBLES EN LA BASE */
.credits{
  position:fixed;
  bottom:10px;
  left:50%;
  transform:translateX(-50%);
  color:#ff66aa;
  font-size:16px;
  text-shadow:0 0 10px #ff3366, 0 0 20px #ff66aa;
  z-index:999;
  font-family:Georgia, serif;
  letter-spacing:1px;
  font-weight:bold;
  text-align:center;
  width:100%;
}
</style>
</head>
<body>
<canvas id="c"></canvas>

<!-- Menú hamburguesa -->
<button class="menu-btn" id="menuBtn">☰</button>
<div class="menu" id="menu">
  <button class="close-menu" id="closeMenu">×</button>
  <h3>⚙️ Configuración</h3>
  
  <label>
    Color de palabras flotantes:
    <select id="wordColorSelector">
      <option value="#ff66ff">#ff66ff (Rosa)</option>
      <option value="#66ccff">#66ccff (Azul)</option>
      <option value="#ffd36b">#ffd36b (Dorado)</option>
      <option value="#ff9966">#ff9966 (Coral)</option>
      <option value="#8df59a">#8df59a (Verde)</option>
      <option value="#ffa0f8">#ffa0f8 (Lavanda)</option>
      <option value="#c6a7ff">#c6a7ff (Violeta)</option>
      <option value="#ff4444">#ff4444 (Rojo)</option>
    </select>
  </label>

  <label>
    Color del brillo central (glow):
    <select id="glowColorSelector">
      <option value="255,160,0|255,60,0">Naranja</option>
      <option value="255,100,200|255,0,150">Rosa</option>
      <option value="100,200,255|0,100,255">Azul</option>
      <option value="200,255,100|100,255,0">Verde</option>
    </select>
  </label>

  <h3>👨‍💻Dominio</h3>
  <p>Este proyecto fue Desarrollado por <strong>AnthZz Berrocal</strong> (➪𝐁𝐞𝐫𝐌𝐚𝐭𝐌𝐨𝐝𝐬𖤍).</p>
  <p>Galaxia V1.5</p>
  <p>✨F.A.M.A.✨</p>
</div>

<!-- ✅ CRÉDITOS EN LA BASE -->
<div class="credits">By: AnthZz Berrocal BerMatMods</div>

<!-- Reproductor -->
<div class="player">
  <button id="play">▶️</button>
  <div class="progress" id="progress"><div class="progress-bar" id="progress-bar"></div></div>
  <div class="time" id="time">0:00 / 0:00</div>
</div>

<audio id="audio" loop>
  <source src="https://www.dropbox.com/scl/fi/qfv28rqu6b36jwusao4x4/Love.MP3?rlkey=ptjd053374f028aa4jfcfrfxn&st=1j0j51eo&raw=1" type="audio/mpeg">
</audio>

<script src="https://cdn.jsdelivr.net/npm/three@0.148.0/build/three.min.js"></script>
<script>
const audio = document.getElementById("audio");
const playBtn = document.getElementById("play");
const progress = document.getElementById("progress");
const progressBar = document.getElementById("progress-bar");
const timeDisplay = document.getElementById("time");
const menuBtn = document.getElementById("menuBtn");
const menu = document.getElementById("menu");
const closeMenu = document.getElementById("closeMenu");

let isPlaying = false;

function formatTime(e) {
  if (!isFinite(e)) return "0:00";
  return Math.floor(e / 60) + ":" + Math.floor(e % 60).toString().padStart(2, "0");
}

playBtn.addEventListener("click", async () => {
  if (isPlaying) {
    audio.pause();
    playBtn.textContent = "▶️";
  } else {
    await audio.play();
    playBtn.textContent = "⏸️";
  }
  isPlaying = !isPlaying;
});

audio.addEventListener("timeupdate", () => {
  const percent = (audio.currentTime / audio.duration) * 100;
  progressBar.style.width = (isFinite(percent) ? percent : 0) + "%";
  timeDisplay.textContent = formatTime(audio.currentTime) + " / " + formatTime(audio.duration);
});

progress.addEventListener("click", (e) => {
  const rect = progress.getBoundingClientRect();
  const clickX = e.clientX - rect.left;
  const ratio = clickX / rect.width;
  if (isFinite(audio.duration)) audio.currentTime = ratio * audio.duration;
});

menuBtn.addEventListener("click", () => menu.classList.add("active"));
closeMenu.addEventListener("click", () => menu.classList.remove("active"));

// THREE.JS
const canvas = document.getElementById("c");
const renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
renderer.setSize(window.innerWidth, window.innerHeight);

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 5000);

// Fondo
const loader = new THREE.TextureLoader();
const nebulaTex = loader.load("https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/textures/cube/space/px.jpg");
scene.background = nebulaTex;

// Estrellas
(function(e = 2000, t = 3000) {
  const n = new THREE.BufferGeometry();
  const a = new Float32Array(3 * e);
  for (let i = 0; i < e; i++) {
    const radius = t * (0.3 + 0.7 * Math.random());
    const theta = Math.random() * Math.PI * 2;
    const phi = Math.acos(2 * Math.random() - 1);
    a[3 * i + 0] = radius * Math.sin(phi) * Math.cos(theta);
    a[3 * i + 1] = radius * Math.cos(phi);
    a[3 * i + 2] = radius * Math.sin(phi) * Math.sin(theta);
  }
  n.setAttribute("position", new THREE.BufferAttribute(a, 3));
  scene.add(new THREE.Points(n, new THREE.PointsMaterial({ size: 1.5, color: 0xffffff, depthWrite: false })));
})();

// ✅ NÚCLEO CON TU FOTO — SIN CAMBIOS, TAL CUAL
const coreGeo = new THREE.SphereGeometry(40, 64, 64);
const coreTexture = loader.load("https://i.postimg.cc/fbh8Ph2R/1756434414.png");
coreTexture.colorSpace = THREE.SRGBColorSpace;
// Usamos MeshBasicMaterial SIN opacidad ni transparencia adicional
const coreMat = new THREE.MeshBasicMaterial({ map: coreTexture });
const core = new THREE.Mesh(coreGeo, coreMat);
scene.add(core);

// Sprite central "TE AMO ❤️"
function makeCenterTextTexture(text) {
  const canvas = document.createElement("canvas");
  canvas.width = 512; canvas.height = 512;
  const ctx = canvas.getContext("2d");
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  ctx.font = "bold 80px Georgia";
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";
  ctx.fillStyle = "#ff0033";
  ctx.shadowColor = "#ff66aa";
  ctx.shadowBlur = 50;
  ctx.fillText(text, canvas.width / 2, canvas.height / 2);
  return new THREE.CanvasTexture(canvas);
}

const centerTex = makeCenterTextTexture("TE AMO ❤️");
const centerMat = new THREE.SpriteMaterial({ map: centerTex, transparent: true });
const centerSprite = new THREE.Sprite(centerMat);
centerSprite.scale.set(60, 60, 1);
centerSprite.position.set(0, 0, 0);
centerSprite.renderOrder = 999;
scene.add(centerSprite);

// Glow (brillo central, NO el núcleo)
let glowMaterial;
function updateGlow(inner = "255,160,0", outer = "255,60,0") {
  const size = 768;
  const canvas = document.createElement("canvas");
  canvas.width = canvas.height = size;
  const ctx = canvas.getContext("2d");
  const grad = ctx.createRadialGradient(size/2, size/2, 0.05*size, size/2, size/2, 0.5*size);
  grad.addColorStop(0, `rgba(${inner},0.9)`);
  grad.addColorStop(0.5, `rgba(${outer},0.5)`);
  grad.addColorStop(1, "rgba(0,0,0,0)");
  ctx.fillStyle = grad;
  ctx.fillRect(0, 0, size, size);
  const tex = new THREE.CanvasTexture(canvas);
  if (glowMaterial) glowMaterial.map = tex;
  else glowMaterial = new THREE.SpriteMaterial({ map: tex, transparent: true, depthWrite: false });
}
updateGlow();

const glow = new THREE.Sprite(glowMaterial);
glow.scale.set(500, 500, 1);
scene.add(glow);

// Anillos
function ringTexture(size = 768) {
  const canvas = document.createElement("canvas");
  canvas.width = canvas.height = size;
  const ctx = canvas.getContext("2d");
  ctx.translate(size/2, size/2);
  const inner = 0.34 * size;
  const outer = 0.49 * size;
  const grad = ctx.createRadialGradient(0,0,0.3*inner, 0,0,outer);
  grad.addColorStop(0, "rgba(255,255,200,1)");
  grad.addColorStop(0.3, "rgba(255,160,60,0.9)");
  grad.addColorStop(0.65, "rgba(255,80,0,0.6)");
  grad.addColorStop(1, "rgba(0,0,0,0)");
  ctx.fillStyle = grad;
  ctx.beginPath();
  ctx.arc(0,0,outer,0,Math.PI*2);
  ctx.arc(0,0,inner,0,Math.PI*2,true);
  ctx.closePath();
  ctx.fill();
  return new THREE.CanvasTexture(canvas);
}

const ring1 = new THREE.Mesh(new THREE.RingGeometry(60, 80, 128), new THREE.MeshBasicMaterial({ map: ringTexture(), transparent: true, side: THREE.DoubleSide }));
const ring2 = new THREE.Mesh(new THREE.RingGeometry(85, 100, 128), new THREE.MeshBasicMaterial({ map: ringTexture(), transparent: true, side: THREE.DoubleSide, opacity: 0.6 }));
ring1.rotation.x = ring2.rotation.x = Math.PI / 2;
scene.add(ring1, ring2);

// Palabras flotantes
const baseWords = [
  "💖 Mi amor","🌞 Mi sol","🌎 Mi mundo","✨ Brillas","❤️ Te amo","🌌 Universo","👑 Reina","🌠 Estrella",
  "💫 Mi cielo","🔥 Siempre tú","🎶 Tu risa","🦋 Libertad","💎 Eres todo","🙏 Gracias","💕 Cariño",
  "🌹 Amor eterno","🤗 Abrazos","🌸 Esperanza","🌈 Alegría","🌟 Contigo","🧸 Ternura","🎁 Mi razón",
  "🌙 Mi destino","💌 Recuerdos","🕊️ Mi paz","🪐 Mi universo","🌊 Mi calma","💡 Mi luz","🍒 Dulzura",
  "🥰 Mi vida","🎇 Felicidad","🌻 Alegría","🌺 Mi flor","💜 Eternidad","🌟 Sueños","✨ Magia","🎵 Canción",
  "🔥 Pasión","⭐ Mi estrella","🌴 Mi paraíso","🌄 Amanecer","🌃 Noche contigo","🎉 Mi fiesta","💫 Inspiración",
  "🌷 Siempre juntos","🎀 Mi ternura","🍀 Mi fortuna","🪞 Mi reflejo"
];
let WORDS = [];
for (let i = 0; i < 6; i++) WORDS.push(...baseWords);

const textGroup = new THREE.Group();
scene.add(textGroup);

function makeTextTexture(text, shadowColor) {
  const canvas = document.createElement("canvas");
  canvas.width = 512; canvas.height = 128;
  const ctx = canvas.getContext("2d");
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  ctx.font = "bold 60px Georgia";
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";
  ctx.fillStyle = "#fff";
  ctx.shadowColor = shadowColor;
  ctx.shadowBlur = 30;
  ctx.fillText(text, canvas.width / 2, canvas.height / 2);
  return new THREE.CanvasTexture(canvas);
}

let currentWordColor = "#ff66ff";
const wordColorSelector = document.getElementById("wordColorSelector");
wordColorSelector.addEventListener("change", (e) => {
  currentWordColor = e.target.value;
  textGroup.clear();
  for (let i = 0; i < WORDS.length; i++) {
    const tex = makeTextTexture(WORDS[i], currentWordColor);
    const mat = new THREE.SpriteMaterial({ map: tex, transparent: true });
    const sprite = new THREE.Sprite(mat);
    sprite.scale.set(50, 16, 1);
    const phi = Math.acos(2 * Math.random() - 1);
    const theta = Math.random() * Math.PI * 2;
    const radius = 150 + 120 * Math.random();
    sprite.position.set(
      radius * Math.sin(phi) * Math.cos(theta),
      radius * Math.cos(phi),
      radius * Math.sin(phi) * Math.sin(theta)
    );
    sprite.userData = { phi, theta, radius, speed: 0.001 + 0.001 * Math.random() };
    textGroup.add(sprite);
  }
});

// Inicializar palabras
for (let i = 0; i < WORDS.length; i++) {
  const tex = makeTextTexture(WORDS[i], currentWordColor);
  const mat = new THREE.SpriteMaterial({ map: tex, transparent: true });
  const sprite = new THREE.Sprite(mat);
  sprite.scale.set(50, 16, 1);
  const phi = Math.acos(2 * Math.random() - 1);
  const theta = Math.random() * Math.PI * 2;
  const radius = 150 + 120 * Math.random();
  sprite.position.set(
    radius * Math.sin(phi) * Math.cos(theta),
    radius * Math.cos(phi),
    radius * Math.sin(phi) * Math.sin(theta)
  );
  sprite.userData = { phi, theta, radius, speed: 0.001 + 0.001 * Math.random() };
  textGroup.add(sprite);
}

// Configuración del brillo (glow)
const glowColorSelector = document.getElementById("glowColorSelector");
glowColorSelector.addEventListener("change", (e) => {
  const [inner, outer] = e.target.value.split('|');
  updateGlow(inner, outer);
  glow.material.map = glowMaterial.map;
  glow.material.needsUpdate = true;
});

// Controles de cámara
let dragging = false;
let lastX = 0, lastY = 0;
let autoRotate = true;
let rotX = 0.2, rotY = 0;
let targetDist = 300, currentDist = 300;

function onDown(e) {
  dragging = true;
  autoRotate = false;
  const touch = e.touches ? e.touches[0] : e;
  lastX = touch.clientX;
  lastY = touch.clientY;
}

function onMove(e) {
  if (!dragging) return;
  const touch = e.touches ? e.touches[0] : e;
  const deltaX = touch.clientX - lastX;
  const deltaY = touch.clientY - lastY;
  rotY -= deltaX * 0.01;
  rotX = Math.max(-1.2, Math.min(1.2, rotX - deltaY * 0.01));
  lastX = touch.clientX;
  lastY = touch.clientY;
}

function onUp() {
  dragging = false;
  setTimeout(() => { autoRotate = true; }, 3000);
}

window.addEventListener("mousedown", onDown);
window.addEventListener("mousemove", onMove);
window.addEventListener("mouseup", onUp);
window.addEventListener("touchstart", onDown, { passive: true });
window.addEventListener("touchmove", onMove, { passive: false });
window.addEventListener("touchend", onUp, { passive: true });

window.addEventListener("wheel", (e) => {
  targetDist += 0.25 * e.deltaY;
  targetDist = Math.max(160, Math.min(600, targetDist));
  autoRotate = false;
  setTimeout(() => { autoRotate = true; }, 3000);
}, { passive: true });

let pinchStart = 0;
window.addEventListener("touchmove", (e) => {
  if (e.touches && e.touches.length === 2) {
    e.preventDefault();
    const dx = e.touches[0].clientX - e.touches[1].clientX;
    const dy = e.touches[0].clientY - e.touches[1].clientY;
    const dist = Math.hypot(dx, dy);
    if (pinchStart) {
      targetDist += (pinchStart - dist) * 0.5;
      targetDist = Math.max(160, Math.min(600, targetDist));
      autoRotate = false;
      setTimeout(() => { autoRotate = true; }, 3000);
    }
    pinchStart = dist;
  }
}, { passive: false });

window.addEventListener("touchend", () => { pinchStart = 0; }, { passive: true });

// Animación
let t = 0;
function tick() {
  requestAnimationFrame(tick);
  t += 0.01;

  if (autoRotate) {
    rotY += 0.002;
    rotX = 0.2 + 0.1 * Math.sin(t * 0.3);
  }

  ring1.rotation.z += 0.002;
  ring2.rotation.z -= 0.0015;

  const glowScale = 500 * (1 + 0.03 * Math.sin(0.4 * t));
  glow.scale.set(glowScale, glowScale, 1);

  const coreScale = 1 + 0.05 * Math.sin(3 * t);
  core.scale.set(coreScale, coreScale, coreScale); // Solo escala, sin tocar textura

  textGroup.children.forEach(sprite => {
    sprite.material.opacity = 0.8 + 0.2 * Math.sin(2 * t + sprite.userData.radius * 0.01);
    sprite.userData.theta += sprite.userData.speed;
    const { phi, theta, radius } = sprite.userData;
    sprite.position.x = radius * Math.sin(phi) * Math.cos(theta);
    sprite.position.z = radius * Math.sin(phi) * Math.sin(theta);
  });

  currentDist += 0.06 * (targetDist - currentDist);
  const cosX = Math.cos(rotX);
  const sinX = Math.sin(rotX);
  const cosY = Math.cos(rotY);
  const sinY = Math.sin(rotY);
  camera.position.set(currentDist * sinY * cosX, currentDist * sinX, currentDist * cosY * cosX);
  camera.lookAt(0, 0, 0);

  renderer.render(scene, camera);
}

tick();

window.addEventListener("resize", () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});
</script>
</body>
</html>
