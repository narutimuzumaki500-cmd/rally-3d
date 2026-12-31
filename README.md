# rally-3d
Jogo 3D de corrida de rally com vários mapas e carros especiais.
<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Rally 3D</title>
<meta name="claude:search" content="Jogo 3D de corrida de rally com vários mapas: neve, deserto, floresta, cidade, noite estrelada, volta ao mundo, praia e vulcão. O jogador escolhe entre cinco carros com poderes especiais e disputa contra três rivais com toque ou teclado.">
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,600;1,800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--tinta:#10263f;--neve:#f3f8fc;--laranja:#ff7a12}
html,body{margin:0;height:100%;overflow:hidden;background:var(--tinta)}
body{font:600 18px 'Barlow Condensed',sans-serif;color:var(--neve);user-select:none;-webkit-user-select:none}
button{font:inherit;color:inherit;cursor:pointer}[hidden]{display:none!important}
canvas{position:fixed;inset:0;touch-action:none;filter:saturate(1.2) contrast(1.08) sepia(.08)}
#blur{position:fixed;inset:0;pointer-events:none;opacity:0;backdrop-filter:blur(5px);-webkit-backdrop-filter:blur(5px);mask-image:radial-gradient(ellipse at 50% 60%,#0000 35%,#000 85%);-webkit-mask-image:radial-gradient(ellipse at 50% 60%,#0000 35%,#000 85%)}
.hud{position:fixed;left:12px;right:12px;top:calc(env(safe-area-inset-top,0px) + 8px);display:flex;justify-content:space-between;font-size:28px;font-style:italic;font-weight:800;text-shadow:0 2px 4px #000;font-variant-numeric:tabular-nums}
#nota{position:fixed;top:calc(env(safe-area-inset-top,0px) + 54px);left:50%;transform:translateX(-50%);background:var(--tinta);padding:4px 16px;border-radius:99px;font-size:22px;white-space:nowrap}
.ctl{position:fixed;bottom:calc(env(safe-area-inset-bottom,0px) + 14px);display:flex;gap:8px}
.ctl button{width:70px;height:70px;border-radius:50%;border:3px solid var(--tinta);background:#f3f8fccc;color:var(--tinta);font-size:24px;font-weight:800;touch-action:none}
.ctl #poder{background:#ffd23f}.ctl button.on{background:var(--laranja)}
.menu .hud,.menu .ctl,.menu #nota{display:none}
#menu{position:fixed;inset:0;display:flex;flex-direction:column;justify-content:space-between;align-items:center}
h1{margin:calc(env(safe-area-inset-top,0px) + 14px) 0 0;font-size:54px;line-height:1;font-style:italic;font-weight:800;text-shadow:0 3px 0 var(--tinta),0 0 16px #000a}
.painel{box-sizing:border-box;width:min(480px,100%);max-height:66%;overflow-y:auto;background:#10263fee;border-radius:24px 24px 0 0;padding:12px 12px calc(env(safe-area-inset-bottom,0px) + 12px);display:flex;flex-direction:column;gap:10px;text-align:center}
.painel>*{flex:none}
#abas{display:flex;background:#0006;border-radius:99px;padding:4px}
#abas button{flex:1;border:0;background:none;border-radius:99px;padding:5px;font-size:20px}
#abas .on{background:var(--laranja);color:var(--tinta)}
#carros,#mapas{display:grid;grid-template-columns:repeat(5,1fr);gap:6px}
#mapas{grid-template-columns:repeat(4,1fr)}
#carros button,#mapas button{border:2px solid transparent;background:#ffffff14;border-radius:14px;padding:8px 2px;font-size:15px;line-height:1.1}
#carros button.on,#mapas button.on{border-color:var(--laranja);background:#ff7a1240}
#carros i{display:block;width:34px;height:20px;margin:0 auto 5px;border-radius:14px 14px 5px 5px;border-bottom:4px solid #000a}
#mapas i{display:block;font-style:normal;font-size:26px}
#ficha strong{font-size:26px;font-style:italic;color:#ffb066}
p{margin:0}
.st{display:grid;grid-template-columns:auto 1fr;gap:4px 8px;align-items:center;text-align:left;margin-top:6px;font-size:15px}
.st i{height:8px;background:#ffffff22;border-radius:9px}.st b{display:block;height:100%;background:var(--laranja);border-radius:9px}
#go{border:0;border-radius:99px;background:var(--laranja);color:var(--tinta);font-size:30px;font-style:italic;font-weight:800;padding:8px}
</style>
</head>
<body class="menu">
<div id="blur"></div>
<div class="hud"><span id="tempo">0.00</span><span id="prog">0%</span><span id="vel">0 km/h</span></div>
<div id="nota" hidden></div>
<div class="ctl" style="left:14px"><button data-k="l" aria-label="Esquerda">◀</button><button data-k="r" aria-label="Direita">▶</button></div>
<div class="ctl" style="right:14px"><button data-k="p" id="poder" aria-label="Poder">★</button><button data-k="b">Freio</button></div>
<div id="menu">
<h1 id="titulo">Rally 3D</h1>
<div class="painel">
<div id="abas"><button class="on">Carro</button><button>Mapa</button></div>
<div id="secCarro"><div id="carros"></div><div id="ficha"></div></div>
<div id="mapas" hidden></div>
<p id="info"></p>
<button id="go">Largar</button>
<p style="font-size:15px;opacity:.8">★ ou seta para cima usa o poder do carro</p>
</div>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=id=>document.getElementById(id),T=window.THREE;
let ren;try{ren=new T.WebGLRenderer({antialias:true})}catch(e){$('info').textContent='Não foi possível abrir o 3D. Recarregue a página ou tente outro navegador.';$('go').hidden=true;throw e}
document.body.prepend(ren.domElement);ren.setPixelRatio(Math.min(devicePixelRatio,1.5));ren.shadowMap.enabled=true;ren.shadowMap.type=T.PCFSoftShadowMap;
const scene=new T.Scene(),cam=new T.PerspectiveCamera(65,1,.5,900);
const tela=(w,a)=>{const c=document.createElement('canvas');c.width=w;c.height=a;return[c,c.getContext('2d')]};
const tex=c=>{const m=new T.CanvasTexture(c);m.wrapS=m.wrapT=T.RepeatWrapping;m.anisotropy=4;return m};
const hemi=new T.HemisphereLight('#cfe0ff','#7f8fb8',.4),sol=new T.DirectionalLight('#fff',1),farol=new T.SpotLight('#ffedb8',0,70,.6,.6),pm=new T.PMREMGenerator(ren);
sol.castShadow=true;sol.shadow.mapSize.set(1024,1024);sol.shadow.bias=-.001;sol.shadow.normalBias=.05;Object.assign(sol.shadow.camera,{left:-45,right:45,top:45,bottom:-45,far:160});
scene.fog=new T.Fog('#fff',80,340);scene.add(hemi,sol,sol.target,farol,farol.target);
function textura(base,rgb,sulco,linhas){const[c,g]=tela(256,256);g.fillStyle=base;g.fillRect(0,0,256,256);
 for(const n of[32,8,2])for(let a=0;a<256;a+=n)for(let b=0;b<256;b+=n){g.fillStyle=`rgba(${rgb},${Math.random()*.15})`;g.fillRect(a,b,n,n)}
 if(sulco)for(const u of[62,166]){g.fillStyle=sulco;g.fillRect(u,0,30,256);g.strokeStyle='#0003';g.lineWidth=6;for(let v=0;v<256;v+=16){g.beginPath();g.moveTo(u,v);g.lineTo(u+15,v+8);g.lineTo(u+30,v);g.stroke()}}
 if(linhas){g.fillStyle='#fff';g.fillRect(126,0,5,130);g.fillRect(10,0,4,256);g.fillRect(242,0,4,256)}
 return c}
function ceuDe(t){const[c,g]=tela(1024,512),gr=g.createLinearGradient(0,0,0,512);[0,.36,.49,.53].forEach((p,i)=>gr.addColorStop(p,t.ceu[i]));g.fillStyle=gr;g.fillRect(0,0,1024,512);
 if(t.estrelas){g.fillStyle='#fff';for(let i=0;i<1400;i++){const q=Math.random()**4*2+.6;g.fillRect(Math.random()*1024,Math.random()*250,q,q)}g.beginPath();g.arc(800,198,14,0,7);g.fill()}
 if(t.serra)for(let i=0;i<14;i++){const m=i*78,a=28+i*37%31;[1,.4].forEach((e,n)=>{if(!t.serra[n])return;g.fillStyle=t.serra[n];g.beginPath();g.moveTo(m-90*e,260-a*(1-e));g.lineTo(m,260-a);g.lineTo(m+90*e,260-a*(1-e));g.fill()})}
 const x=tex(c);x.mapping=T.EquirectangularReflectionMapping;return x}
function normais(c){const d=c.getContext('2d').getImageData(0,0,256,256).data,[n,g]=tela(256,256),o=g.createImageData(256,256),al=(a,b)=>d[((b&255)*256+(a&255))*4]/255;
 for(let b=0;b<256;b++)for(let a=0;a<256;a++){const i=(b*256+a)*4,dx=(al(a-1,b)-al(a+1,b))*3,dy=(al(a,b+1)-al(a,b-1))*3,l=Math.hypot(dx,dy,1);o.data.set([128+127*dx/l,128+127*dy/l,128+127/l,255],i)}
 g.putImageData(o,0,0);return n}
const [bc,bg]=tela(64,64),rg=bg.createRadialGradient(32,32,0,32,32,32);rg.addColorStop(0,'#fff');rg.addColorStop(1,'#fff0');bg.fillStyle=rg;bg.fillRect(0,0,64,64);const bola=tex(bc);
function size(){ren.setSize(innerWidth,innerHeight);cam.aspect=innerWidth/innerHeight;cam.fov=cam.aspect<1?75:60;cam.updateProjectionMatrix()}
addEventListener('resize',size);size();
const N=720,END=N-50,P=[];
const TEMAS={
neve:{ceu:['#5484c2','#c3b4d8','#ffd4a8','#d5e2ef'],serra:['#9d9cbd','#fff0e6'],nevoa:'#e3d2d0',sol:['#ffbe84',.95],amb:.4,chao:['#f4f8fd','110,140,185'],pista:['#e4ecf8','110,140,185','#b4c4da'],em:'#182c4a',obj:['pinoN'],dens:.7,cai:['#fff',4],po:'#fff',grip:3,lago:1},
deserto:{ceu:['#3f86c9','#9cc4e0','#ffd9a0','#e0a868'],serra:['#b5643c','#d98a55'],nevoa:'#eec99a',sol:['#fff0c8',1.15],amb:.4,chao:['#e2ad66','140,80,30'],pista:['#c98f55','110,60,20','#a87040'],obj:['cacto','pedraD','pedraD'],dens:.25,cai:['#f0c080',.6],po:'#e3b57a',grip:3.5},
floresta:{ceu:['#3b7fc4','#9fd0ee','#e4f4e8','#6a8a55'],serra:['#5c8a6a'],nevoa:'#bcd8c4',sol:['#fff3d0',.95],amb:.45,chao:['#5f9443','20,50,10'],pista:['#96704a','60,40,20','#6e4f33'],obj:['pinoV','copa','copa'],dens:.8,cai:['#d8c24a',1.2],po:'#a5855e',grip:4},
cidade:{ceu:['#6f7f99','#9aa8bc','#c9ced8','#777d88'],nevoa:'#aeb6c4',sol:['#e8ecff',.6],amb:.6,chao:['#9a9da3','50,50,60'],pista:['#4a4d55','20,20,25'],linhas:1,cidade:1,dens:0,cai:['#bcd6ff',22],po:'#9fa6b0',grip:6},
noite:{ceu:['#02030f','#0b1640','#2a3a72','#0a0f24'],serra:['#0e1430'],estrelas:1,nevoa:'#131d42',sol:['#8fa8ff',.35],amb:.25,chao:['#51648f','10,15,40'],pista:['#465274','10,15,40','#2f3856'],obj:['pinoE'],dens:.5,postes:14,farol:2,po:'#7f8fc0',grip:3.5},
praia:{ceu:['#1f7fd6','#7cc6f2','#e8f6ff','#2a9fc4'],nevoa:'#bfe6f5',sol:['#fff6d8',1.1],amb:.5,chao:['#f3d9a4','170,120,60'],pista:['#d9b879','140,100,50','#b9965c'],obj:['palma','palma','pedraP'],dens:.3,mar:1,po:'#f3d9a4',grip:3.8},
vulcao:{ceu:['#140508','#4a0f12','#e0531c','#1a0a0a'],serra:['#23100f','#ff7a1a'],nevoa:'#4a1c18',sol:['#ff9a60',.6],amb:.35,chao:['#3a2a2a','0,0,0'],pista:['#5a4a4a','10,0,0','#3a2c2c'],obj:['pedraV'],dens:.35,lava:1,cai:['#ff8a20',-2],po:'#6a5a58',grip:4}};
const MAPAS=[['Neve',['neve']],['Deserto',['deserto']],['Floresta',['floresta']],['Cidade',['cidade']],['Noite estrelada',['noite']],['Volta ao mundo',['floresta','deserto','neve','cidade','noite']],['Praia',['praia']],['Vulcão',['vulcao']]];
let mundo,zonas,qual=0,atual;
const tema=i=>TEMAS[zonas[Math.min(zonas.length-1,i*zonas.length/END|0)]],LA=i=>i>=300&&i<380&&tema(i).lago;
const ponto=(i,off,up)=>{const p=P[i];return[p.x-Math.cos(p.h)*off,p.y+up,p.z+Math.sin(p.h)*off]};
const mat=(c,o)=>new T.MeshStandardMaterial(Object.assign({color:c,flatShading:true,roughness:.85,metalness:0,envMapIntensity:.45},o));
const luz=c=>new T.MeshBasicMaterial({color:c,side:T.DoubleSide});
const gelo=mat('#8db6d4',{transparent:true,opacity:.62,roughness:.04,metalness:.5,envMapIntensity:1,side:T.DoubleSide}),agua=mat('#1e9fc4',{roughness:.12,metalness:.3,side:T.DoubleSide}),lava=luz('#ff6a10'),borda=mat('#fff',{vertexColors:true,side:T.DoubleSide});
function faixa(a,b,up,m,ok=()=>true,local){const v=[],uv=[],cor=[];
 for(let i=0;i<N-1;i++){if(!ok(i))continue;const c=new T.Color((i/2|0)%2?'#ff5a1f':'#10263f');
  for(const[j,o]of[[i,a],[i,b],[i+1,a],[i,b],[i+1,b],[i+1,a]]){const q=ponto(j,o,up);v.push(...q);cor.push(c.r,c.g,c.b);local?uv.push((o-a)/(b-a),j/2):uv.push(q[0]/14,q[2]/14)}}
 const g=new T.BufferGeometry();g.setAttribute('position',new T.Float32BufferAttribute(v,3));g.setAttribute('uv',new T.Float32BufferAttribute(uv,2));g.setAttribute('color',new T.Float32BufferAttribute(cor,3));g.computeVertexNormals();
 const me=new T.Mesh(g,m);me.receiveShadow=true;mundo.add(me)}
const cil=(a,b,a2,x,y,z)=>new T.CylinderGeometry(a,b,a2,8).translate(x,y,z),par=(g,c)=>[g,mat(c)];
const pino=(a,b)=>[par(new T.ConeGeometry(2.2,6,7).translate(0,4,0),a),par(new T.ConeGeometry(1.1,2.4,7).translate(0,6,0),b),par(cil(.35,.45,1.4,0,.6,0),'#4a3428')];
const pedra=c=>[par(new T.DodecahedronGeometry(1.4).scale(1.3,.8,1).translate(0,.6,0),c)];
function predio(a,c){const[cv,g]=tela(64,64);g.fillStyle=c;g.fillRect(0,0,64,64);for(let x=6;x<60;x+=14)for(let y=6;y<60;y+=14){g.fillStyle=Math.random()<.4?'#ffe28a':'#26344c';g.fillRect(x,y,8,9)}
 const m=tex(cv);m.repeat.set(2,a/8);return[[new T.BoxGeometry(8,a,8).translate(0,a/2,0),mat('#fff',{map:m})]]}
const E={pinoN:()=>pino('#1d4a46','#f3f8fc'),pinoV:()=>pino('#1f5c34','#2f7a40'),pinoE:()=>pino('#0f2c3a','#8fa6d0'),
copa:()=>[par(new T.IcosahedronGeometry(2.3,1).translate(0,4.2,0),'#3f8f3a'),par(cil(.3,.5,3,0,1.4,0),'#5a3d26')],
cacto:()=>[cil(.6,.7,5,0,2.5,0),cil(.35,.35,2.2,1.2,3.3,0),cil(.35,.35,1.7,-1.2,2.8,0),new T.BoxGeometry(2.4,.5,.5).translate(0,2.2,0)].map(g=>par(g,'#3d7a45')),
palma:()=>[par(cil(.25,.4,6,0,3,0),'#8a6238'),...[0,1,2].map(n=>par(new T.SphereGeometry(1,8,6).scale(3,.18,.6).rotateY(n*1.05).translate(0,6,0),'#2f9a4a'))],
pedraD:()=>pedra('#b06a3c'),pedraP:()=>pedra('#9a8f80'),pedraV:()=>pedra('#1c1212'),
poste:()=>[par(cil(.12,.15,6,0,3,0),'#39424f'),[new T.SphereGeometry(.45,10,8).translate(0,6.1,0),luz('#ffe6a0')]],
predio1:()=>predio(10,'#b5654a'),predio2:()=>predio(18,'#5d6b85'),predio3:()=>predio(28,'#8a8f99')};
function multi(geo,m,l){const me=new T.InstancedMesh(geo,m,l.length),o=new T.Object3D();l.forEach((a,j)=>{o.position.set(a[0],a[1],a[2]);o.scale.setScalar(a[3]);o.updateMatrix();me.setMatrixAt(j,o.matrix)});me.frustumCulled=false;me.castShadow=true;mundo.add(me);return me}
function ambiente(t){atual=t;t.tx=t.tx||ceuDe(t);t.env=t.env||pm.fromEquirectangular(t.tx).texture;
 scene.background=t.tx;scene.environment=t.env;scene.fog.color.set(t.nevoa);sol.color.set(t.sol[0]);sol.intensity=t.sol[1];hemi.intensity=t.amb;farol.intensity=t.farol||0;
 nuvens[0].visible=!!t.cai;if(t.cai)nuvens[0].material.color.set(t.cai[0]);nuvens[1].material.color.set(t.po);
 for(const c of frota)c.g.traverse(o=>{if(o.userData.neve)o.visible=!!t.lago})}
function monta(i){qual=i;zonas=MAPAS[i][1];
 if(mundo){scene.remove(mundo);mundo.traverse(o=>o.geometry&&o.geometry.dispose())}mundo=new T.Group();scene.add(mundo);
 let semente=123456+i*977,h=0,k=0,resta=0,x=0,z=0;const rnd=()=>(semente=semente*16807%2147483647)/2147483647;P.length=0;
 for(let j=0;j<N;j++){
  if(j>20&&j<END-10){if(resta--<=0){resta=12+rnd()*22|0;const q=rnd();k=q<.25?0:(rnd()<.5?-1:1)*(q<.7?.025:.055);if(Math.abs(h)>.9)k=-Math.sign(h)*(Math.abs(k)||.025)}if(Math.abs(h+k)>1.35)k=0}else k=0;
  h+=k;P.push({x,z,h,k,y:Math.min(1,j/40)*Math.min(1,Math.max(0,(Math.abs(j-340)-45)/30))*(4*Math.sin(j*.035)+2*Math.sin(j*.083))});x+=Math.sin(h)*4;z+=Math.cos(h)*4}
 for(const nome of zonas){const t=TEMAS[nome],ok=j=>tema(j)===t,seco=j=>ok(j)&&!LA(j);
  if(!t.mats){const a=textura(...t.chao),b=textura(...t.pista,...(t.pista.length<3?[0]:[]),t.linhas),tb=tex(b),em={emissive:t.em||'#000',side:T.DoubleSide};
   t.mats=[mat('#fff',Object.assign({map:tex(a),normalMap:tex(normais(a))},em)),mat('#fff',Object.assign({map:tb,normalMap:tex(normais(b))},t.lago?{roughnessMap:tb}:{},em))]}
  const[chao,pista]=t.mats;faixa(-60,-10,-.12,chao,ok);faixa(10,60,-.12,t.mar?agua:chao,ok);faixa(-10,10,-.12,chao,seco);faixa(-6,6,.02,pista,seco,true);
  if(t.lava)for(const q of[-1,1])faixa(q*10.5,q*14,-.06,lava,ok)}
 faixa(-10,10,0,gelo,LA);for(const q of[-1,1])faixa(q*6,q*6.7,.08,borda);
 const g={},sombra=[],poe=(n,j,off,esc,sb)=>{const q=ponto(j,off,0),min=Math.min(Math.abs(off)-.5,12)**2;if(P.every(p=>(p.x-q[0])**2+(p.z-q[2])**2>min)){(g[n]=g[n]||[]).push([...q,esc]);if(sb)sombra.push([...q,esc])}};
 for(let j=0;j<N;j++){const t=tema(j);for(const q of[-1,1]){
  if(t.cidade&&j%3===0)poe('predio'+(1+rnd()*3|0),j,q*19,1);
  if((t.cidade&&j%8===0)||(t.postes&&j%t.postes===0))poe('poste',j,q*9.8,1);
  if(rnd()<t.dens&&!(t.mar&&q>0))poe(t.obj[rnd()*t.obj.length|0],j,q*(t.lava?16:11)+q*rnd()*24,.7+rnd()*.9,true)}}
 for(const n in g)for(const[geo,m]of E[n]())multi(geo,m,g[n]);
 if(sombra.length){const me=multi(new T.PlaneGeometry(7,7).rotateX(-Math.PI/2).translate(0,-.05,0),new T.MeshBasicMaterial({map:bola,color:'#101c38',transparent:true,opacity:.5,depthWrite:false}),sombra);me.castShadow=false}
 for(const q of[-1,1,0]){const m=new T.Mesh(q?new T.BoxGeometry(.6,6,.6):new T.BoxGeometry(14.6,1.4,.6),mat(q?'#ff5a1f':'#10263f'));m.position.set(...ponto(END,q*7,q?3:6));m.rotation.y=P[END].h;mundo.add(m)}
 [...$('mapas').children].forEach((b,j)=>b.classList.toggle('on',j===i));$('titulo').textContent='Rally 3D';$('go').textContent='Largar';$('info').textContent=MAPAS[i][0];
 reset();ambiente(tema(6))}
MAPAS.forEach((m,i)=>{const b=document.createElement('button');b.innerHTML=`<i>${['❄️','🏜️','🌲','🏙️','🌌','🌎','🏖️','🌋'][i]}</i>${m[0]}`;b.onclick=()=>monta(i);$('mapas').append(b)});
const liso=(c,o)=>new T.MeshStandardMaterial(Object.assign({color:c,roughness:.45,metalness:.1,envMapIntensity:.6},o));
function redondo(w,a,d,r,tx=0,tz=0){const g=new T.BoxGeometry(w,a,d,12,12,12),p=g.attributes.position,n=g.attributes.normal,v=new T.Vector3(),c=new T.Vector3(),m=new T.Vector3(w/2-r,a/2-r,d/2-r),mi=m.clone().negate();
 for(let i=0;i<p.count;i++){v.fromBufferAttribute(p,i);c.copy(v).clamp(mi,m);v.sub(c).normalize();n.setXYZ(i,v.x,v.y,v.z);c.addScaledVector(v,r);const u=c.y/a+.5;p.setXYZ(i,c.x*(1-tx*u),c.y,c.z*(1-tz*u))}return g}
function lata(cor,janelas){const[c,g]=tela(128,128);g.fillStyle=cor;g.fillRect(0,0,128,128);g.lineJoin='round';g.lineWidth=14;
 for(const[x,y,w,a]of janelas){g.fillStyle=g.strokeStyle='#14233a';g.strokeRect(x,y,w,a);g.fillRect(x,y,w,a);g.fillStyle='#7ea3c6';g.fillRect(x+3,y+3,w*.35,6)}
 
 return liso('#ffffff',{map:tex(c),roughness:.35})}
const facho=new T.MeshBasicMaterial({color:'#ffdf9a',transparent:true,opacity:.13,blending:T.AdditiveBlending,depthWrite:false,side:T.DoubleSide});
const tubo=(l,r)=>new T.CylinderGeometry(r,r,l,8),bola3=(r,x,y,z)=>new T.SphereGeometry(r,14,10).scale(x,y,z);
function faz({cor,esc,roda=1,aero,alt=1}){const topo=1.17+1.1*alt;const g=new T.Group(),rodas=[],tinta=liso(cor,{roughness:.32}),preto=liso('#141a22'),prata=liso('#c9d3dd',{metalness:.7,roughness:.3}),branco=liso('#ffffff',{roughness:.9});
 const p=(geo,m,x,y,z,pai=g)=>{const o=new T.Mesh(geo,m);o.position.set(x,y,z);o.castShadow=true;pai.add(o);return o};
 const lisa=lata(cor,[]),lado=lata(cor,[[16,30,40,40],[72,30,40,40]]),frente=lata(cor,[[22,28,84,42]]);
 p(redondo(2.3,.95,4.1,.45),Array(6).fill(lisa),0,.98,0);
 p(redondo(2.14,1.1*alt,2.6,.45*alt,.14,.2),[lado,lado,tinta,tinta,frente,frente],0,1.17+.55*alt,-.45);
 const pneu=new T.TorusGeometry(.38,.2,10,22).rotateY(Math.PI/2),arcoR=new T.TorusGeometry(.66,.15,10,24,Math.PI).rotateY(Math.PI/2);
 for(const z of[1.35,-1.35])for(const x of[-1.12,1.12]){const w=new T.Group(),q=Math.sign(x);w.position.set(x,.58*roda,z);w.scale.setScalar(roda);const t=p(pneu,preto,0,0,0,w);p(bola3(.28,.5,1,1),prata,q*.14,0,0,t);p(new T.BoxGeometry(.05,.38,.08),preto,q*.29,0,0,t);g.add(w);rodas.push(w);p(arcoR,tinta,x,.58*roda,z).scale.setScalar(roda)}
 for(const z of[2.02,-2.02])p(redondo(2.36,.36,.42,.17),preto,0,.68,z);
 const luzes=[-1,1].map(q=>p(redondo(.3,.36,.16,.07),liso('#8a1220',{emissive:'#300408'}),q*.82,1.07,-2.04));
 for(const q of[-1,1]){p(bola3(.21,1,1,.5),liso('#fff6c8',{emissive:'#8a7a30'}),q*.72,1.08,2.02);p(redondo(.26,.22,.18,.08),tinta,q*1.16,1.55,.72);
  if(esc)p(tubo(3.1,.06).rotateX(Math.PI/2),prata,q*.36,topo+.15,-.5);g.add(new T.Mesh(new T.ConeGeometry(1.2,11,12,1,true).rotateX(-Math.PI/2).translate(q*.7,1,7.6),facho))}
 p(redondo(.76,.24,.08,.03),branco,0,1.07,-2.08);
 if(esc)for(const z of[-1.1,.2])p(tubo(1.8,.05).rotateZ(Math.PI/2),preto,0,topo+.06,z);
 if(esc)for(let z=-1.9;z<1;z+=.38)p(tubo(.72,.045).rotateZ(Math.PI/2),prata,0,topo+.15,z);
 p(tubo(.9,.015),preto,-.8,topo+.33,-1.1);
 const bandeira=esc&&p(new T.PlaneGeometry(.42,.5).translate(0,-.25,0),liso('#e0121f',{side:T.DoubleSide}),0,topo+.13,-2.06);
 for(let n=0;n<14;n++)p(bola3(.08+Math.random()*.08,1.4,.5,1.4),branco,Math.random()*1.4-.7,topo,Math.random()*1.7-1.35).userData.neve=1;
 for(let n=0;n<10;n++)p(bola3(.05+Math.random()*.05,1.5,.7,1),branco,Math.random()*2-1,.87,-2.06).userData.neve=1;
 if(aero){p(redondo(2.3,.12,.5,.05),tinta,0,1.85,-1.95);for(const q of[-.8,.8])p(redondo(.1,.45,.2,.04),preto,q,1.6,-1.95)}
 <!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Rally 3D</title>
<meta name="claude:search" content="Jogo 3D de corrida de rally com vários mapas: neve, deserto, floresta, cidade, noite estrelada, volta ao mundo, praia e vulcão. O jogador escolhe entre cinco carros com poderes especiais e disputa contra três rivais com toque ou teclado.">
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,600;1,800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--tinta:#10263f;--neve:#f3f8fc;--laranja:#ff7a12}
html,body{margin:0;height:100%;overflow:hidden;background:var(--tinta)}
body{font:600 18px 'Barlow Condensed',sans-serif;color:var(--neve);user-select:none;-webkit-user-select:none}
button{font:inherit;color:inherit;cursor:pointer}[hidden]{display:none!important}
canvas{position:fixed;inset:0;touch-action:none;filter:saturate(1.2) contrast(1.08) sepia(.08)}
#blur{position:fixed;inset:0;pointer-events:none;opacity:0;backdrop-filter:blur(5px);-webkit-backdrop-filter:blur(5px);mask-image:radial-gradient(ellipse at 50% 60%,#0000 35%,#000 85%);-webkit-mask-image:radial-gradient(ellipse at 50% 60%,#0000 35%,#000 85%)}
.hud{position:fixed;left:12px;right:12px;top:calc(env(safe-area-inset-top,0px) + 8px);display:flex;justify-content:space-between;font-size:28px;font-style:italic;font-weight:800;text-shadow:0 2px 4px #000;font-variant-numeric:tabular-nums}
#nota{position:fixed;top:calc(env(safe-area-inset-top,0px) + 54px);left:50%;transform:translateX(-50%);background:var(--tinta);padding:4px 16px;border-radius:99px;font-size:22px;white-space:nowrap}
.ctl{position:fixed;bottom:calc(env(safe-area-inset-bottom,0px) + 14px);display:flex;gap:8px}
.ctl button{width:70px;height:70px;border-radius:50%;border:3px solid var(--tinta);background:#f3f8fccc;color:var(--tinta);font-size:24px;font-weight:800;touch-action:none}
.ctl #poder{background:#ffd23f}.ctl button.on{background:var(--laranja)}
.menu .hud,.menu .ctl,.menu #nota{display:none}
#menu{position:fixed;inset:0;display:flex;flex-direction:column;justify-content:space-between;align-items:center}
h1{margin:calc(env(safe-area-inset-top,0px) + 14px) 0 0;font-size:54px;line-height:1;font-style:italic;font-weight:800;text-shadow:0 3px 0 var(--tinta),0 0 16px #000a}
.painel{box-sizing:border-box;width:min(480px,100%);max-height:66%;overflow-y:auto;background:#10263fee;border-radius:24px 24px 0 0;padding:12px 12px calc(env(safe-area-inset-bottom,0px) + 12px);display:flex;flex-direction:column;gap:10px;text-align:center}
.painel>*{flex:none}
#abas{display:flex;background:#0006;border-radius:99px;padding:4px}
#abas button{flex:1;border:0;background:none;border-radius:99px;padding:5px;font-size:20px}
#abas .on{background:var(--laranja);color:var(--tinta)}
#carros,#mapas{display:grid;grid-template-columns:repeat(5,1fr);gap:6px}
#mapas{grid-template-columns:repeat(4,1fr)}
#carros button,#mapas button{border:2px solid transparent;background:#ffffff14;border-radius:14px;padding:8px 2px;font-size:15px;line-height:1.1}
#carros button.on,#mapas button.on{border-color:var(--laranja);background:#ff7a1240}
#carros i{display:block;width:34px;height:20px;margin:0 auto 5px;border-radius:14px 14px 5px 5px;border-bottom:4px solid #000a}
#mapas i{display:block;font-style:normal;font-size:26px}
#ficha strong{font-size:26px;font-style:italic;color:#ffb066}
p{margin:0}
.st{display:grid;grid-template-columns:auto 1fr;gap:4px 8px;align-items:center;text-align:left;margin-top:6px;font-size:15px}
.st i{height:8px;background:#ffffff22;border-radius:9px}.st b{display:block;height:100%;background:var(--laranja);border-radius:9px}
#go{border:0;border-radius:99px;background:var(--laranja);color:var(--tinta);font-size:30px;font-style:italic;font-weight:800;padding:8px}
</style>
</head>
<body class="menu">
<div id="blur"></div>
<div class="hud"><span id="tempo">0.00</span><span id="prog">0%</span><span id="vel">0 km/h</span></div>
<div id="nota" hidden></div>
<div class="ctl" style="left:14px"><button data-k="l" aria-label="Esquerda">◀</button><button data-k="r" aria-label="Direita">▶</button></div>
<div class="ctl" style="right:14px"><button data-k="p" id="poder" aria-label="Poder">★</button><button data-k="b">Freio</button></div>
<div id="menu">
<h1 id="titulo">Rally 3D</h1>
<div class="painel">
<div id="abas"><button class="on">Carro</button><button>Mapa</button></div>
<div id="secCarro"><div id="carros"></div><div id="ficha"></div></div>
<div id="mapas" hidden></div>
<p id="info"></p>
<button id="go">Largar</button>
<p style="font-size:15px;opacity:.8">★ ou seta para cima usa o poder do carro</p>
</div>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=id=>document.getElementById(id),T=window.THREE;
let ren;try{ren=new T.WebGLRenderer({antialias:true})}catch(e){$('info').textContent='Não foi possível abrir o 3D. Recarregue a página ou tente outro navegador.';$('go').hidden=true;throw e}
document.body.prepend(ren.domElement);ren.setPixelRatio(Math.min(devicePixelRatio,1.5));ren.shadowMap.enabled=true;ren.shadowMap.type=T.PCFSoftShadowMap;
const scene=new T.Scene(),cam=new T.PerspectiveCamera(65,1,.5,900);
const tela=(w,a)=>{const c=document.createElement('canvas');c.width=w;c.height=a;return[c,c.getContext('2d')]};
const tex=c=>{const m=new T.CanvasTexture(c);m.wrapS=m.wrapT=T.RepeatWrapping;m.anisotropy=4;return m};
const hemi=new T.HemisphereLight('#cfe0ff','#7f8fb8',.4),sol=new T.DirectionalLight('#fff',1),farol=new T.SpotLight('#ffedb8',0,70,.6,.6),pm=new T.PMREMGenerator(ren);
sol.castShadow=true;sol.shadow.mapSize.set(1024,1024);sol.shadow.bias=-.001;sol.shadow.normalBias=.05;Object.assign(sol.shadow.camera,{left:-45,right:45,top:45,bottom:-45,far:160});
scene.fog=new T.Fog('#fff',80,340);scene.add(hemi,sol,sol.target,farol,farol.target);
function textura(base,rgb,sulco,linhas){const[c,g]=tela(256,256);g.fillStyle=base;g.fillRect(0,0,256,256);
 for(const n of[32,8,2])for(let a=0;a<256;a+=n)for(let b=0;b<256;b+=n){g.fillStyle=`rgba(${rgb},${Math.random()*.15})`;g.fillRect(a,b,n,n)}
 if(sulco)for(const u of[62,166]){g.fillStyle=sulco;g.fillRect(u,0,30,256);g.strokeStyle='#0003';g.lineWidth=6;for(let v=0;v<256;v+=16){g.beginPath();g.moveTo(u,v);g.lineTo(u+15,v+8);g.lineTo(u+30,v);g.stroke()}}
 if(linhas){g.fillStyle='#fff';g.fillRect(126,0,5,130);g.fillRect(10,0,4,256);g.fillRect(242,0,4,256)}
 return c}
function ceuDe(t){const[c,g]=tela(1024,512),gr=g.createLinearGradient(0,0,0,512);[0,.36,.49,.53].forEach((p,i)=>gr.addColorStop(p,t.ceu[i]));g.fillStyle=gr;g.fillRect(0,0,1024,512);
 if(t.estrelas){g.fillStyle='#fff';for(let i=0;i<1400;i++){const q=Math.random()**4*2+.6;g.fillRect(Math.random()*1024,Math.random()*250,q,q)}g.beginPath();g.arc(800,198,14,0,7);g.fill()}
 if(t.serra)for(let i=0;i<14;i++){const m=i*78,a=28+i*37%31;[1,.4].forEach((e,n)=>{if(!t.serra[n])return;g.fillStyle=t.serra[n];g.beginPath();g.moveTo(m-90*e,260-a*(1-e));g.lineTo(m,260-a);g.lineTo(m+90*e,260-a*(1-e));g.fill()})}
 const x=tex(c);x.mapping=T.EquirectangularReflectionMapping;return x}
function normais(c){const d=c.getContext('2d').getImageData(0,0,256,256).data,[n,g]=tela(256,256),o=g.createImageData(256,256),al=(a,b)=>d[((b&255)*256+(a&255))*4]/255;
 for(let b=0;b<256;b++)for(let a=0;a<256;a++){const i=(b*256+a)*4,dx=(al(a-1,b)-al(a+1,b))*3,dy=(al(a,b+1)-al(a,b-1))*3,l=Math.hypot(dx,dy,1);o.data.set([128+127*dx/l,128+127*dy/l,128+127/l,255],i)}
 g.putImageData(o,0,0);return n}
const [bc,bg]=tela(64,64),rg=bg.createRadialGradient(32,32,0,32,32,32);rg.addColorStop(0,'#fff');rg.addColorStop(1,'#fff0');bg.fillStyle=rg;bg.fillRect(0,0,64,64);const bola=tex(bc);
function size(){ren.setSize(innerWidth,innerHeight);cam.aspect=innerWidth/innerHeight;cam.fov=cam.aspect<1?75:60;cam.updateProjectionMatrix()}
addEventListener('resize',size);size();
const N=720,END=N-50,P=[];
const TEMAS={
neve:{ceu:['#5484c2','#c3b4d8','#ffd4a8','#d5e2ef'],serra:['#9d9cbd','#fff0e6'],nevoa:'#e3d2d0',sol:['#ffbe84',.95],amb:.4,chao:['#f4f8fd','110,140,185'],pista:['#e4ecf8','110,140,185','#b4c4da'],em:'#182c4a',obj:['pinoN'],dens:.7,cai:['#fff',4],po:'#fff',grip:3,lago:1},
deserto:{ceu:['#3f86c9','#9cc4e0','#ffd9a0','#e0a868'],serra:['#b5643c','#d98a55'],nevoa:'#eec99a',sol:['#fff0c8',1.15],amb:.4,chao:['#e2ad66','140,80,30'],pista:['#c98f55','110,60,20','#a87040'],obj:['cacto','pedraD','pedraD'],dens:.25,cai:['#f0c080',.6],po:'#e3b57a',grip:3.5},
floresta:{ceu:['#3b7fc4','#9fd0ee','#e4f4e8','#6a8a55'],serra:['#5c8a6a'],nevoa:'#bcd8c4',sol:['#fff3d0',.95],amb:.45,chao:['#5f9443','20,50,10'],pista:['#96704a','60,40,20','#6e4f33'],obj:['pinoV','copa','copa'],dens:.8,cai:['#d8c24a',1.2],po:'#a5855e',grip:4},
cidade:{ceu:['#6f7f99','#9aa8bc','#c9ced8','#777d88'],nevoa:'#aeb6c4',sol:['#e8ecff',.6],amb:.6,chao:['#9a9da3','50,50,60'],pista:['#4a4d55','20,20,25'],linhas:1,cidade:1,dens:0,cai:['#bcd6ff',22],po:'#9fa6b0',grip:6},
noite:{ceu:['#02030f','#0b1640','#2a3a72','#0a0f24'],serra:['#0e1430'],estrelas:1,nevoa:'#131d42',sol:['#8fa8ff',.35],amb:.25,chao:['#51648f','10,15,40'],pista:['#465274','10,15,40','#2f3856'],obj:['pinoE'],dens:.5,postes:14,farol:2,po:'#7f8fc0',grip:3.5},
praia:{ceu:['#1f7fd6','#7cc6f2','#e8f6ff','#2a9fc4'],nevoa:'#bfe6f5',sol:['#fff6d8',1.1],amb:.5,chao:['#f3d9a4','170,120,60'],pista:['#d9b879','140,100,50','#b9965c'],obj:['palma','palma','pedraP'],dens:.3,mar:1,po:'#f3d9a4',grip:3.8},
vulcao:{ceu:['#140508','#4a0f12','#e0531c','#1a0a0a'],serra:['#23100f','#ff7a1a'],nevoa:'#4a1c18',sol:['#ff9a60',.6],amb:.35,chao:['#3a2a2a','0,0,0'],pista:['#5a4a4a','10,0,0','#3a2c2c'],obj:['pedraV'],dens:.35,lava:1,cai:['#ff8a20',-2],po:'#6a5a58',grip:4}};
const MAPAS=[['Neve',['neve']],['Deserto',['deserto']],['Floresta',['floresta']],['Cidade',['cidade']],['Noite estrelada',['noite']],['Volta ao mundo',['floresta','deserto','neve','cidade','noite']],['Praia',['praia']],['Vulcão',['vulcao']]];
let mundo,zonas,qual=0,atual;
const tema=i=>TEMAS[zonas[Math.min(zonas.length-1,i*zonas.length/END|0)]],LA=i=>i>=300&&i<380&&tema(i).lago;
const ponto=(i,off,up)=>{const p=P[i];return[p.x-Math.cos(p.h)*off,p.y+up,p.z+Math.sin(p.h)*off]};
const mat=(c,o)=>new T.MeshStandardMaterial(Object.assign({color:c,flatShading:true,roughness:.85,metalness:0,envMapIntensity:.45},o));
const luz=c=>new T.MeshBasicMaterial({color:c,side:T.DoubleSide});
const gelo=mat('#8db6d4',{transparent:true,opacity:.62,roughness:.04,metalness:.5,envMapIntensity:1,side:T.DoubleSide}),agua=mat('#1e9fc4',{roughness:.12,metalness:.3,side:T.DoubleSide}),lava=luz('#ff6a10'),borda=mat('#fff',{vertexColors:true,side:T.DoubleSide});
function faixa(a,b,up,m,ok=()=>true,local){const v=[],uv=[],cor=[];
 for(let i=0;i<N-1;i++){if(!ok(i))continue;const c=new T.Color((i/2|0)%2?'#ff5a1f':'#10263f');
  for(const[j,o]of[[i,a],[i,b],[i+1,a],[i,b],[i+1,b],[i+1,a]]){const q=ponto(j,o,up);v.push(...q);cor.push(c.r,c.g,c.b);local?uv.push((o-a)/(b-a),j/2):uv.push(q[0]/14,q[2]/14)}}
 const g=new T.BufferGeometry();g.setAttribute('position',new T.Float32BufferAttribute(v,3));g.setAttribute('uv',new T.Float32BufferAttribute(uv,2));g.setAttribute('color',new T.Float32BufferAttribute(cor,3));g.computeVertexNormals();
 const me=new T.Mesh(g,m);me.receiveShadow=true;mundo.add(me)}
const cil=(a,b,a2,x,y,z)=>new T.CylinderGeometry(a,b,a2,8).translate(x,y,z),par=(g,c)=>[g,mat(c)];
const pino=(a,b)=>[par(new T.ConeGeometry(2.2,6,7).translate(0,4,0),a),par(new T.ConeGeometry(1.1,2.4,7).translate(0,6,0),b),par(cil(.35,.45,1.4,0,.6,0),'#4a3428')];
const pedra=c=>[par(new T.DodecahedronGeometry(1.4).scale(1.3,.8,1).translate(0,.6,0),c)];
function predio(a,c){const[cv,g]=tela(64,64);g.fillStyle=c;g.fillRect(0,0,64,64);for(let x=6;x<60;x+=14)for(let y=6;y<60;y+=14){g.fillStyle=Math.random()<.4?'#ffe28a':'#26344c';g.fillRect(x,y,8,9)}
 const m=tex(cv);m.repeat.set(2,a/8);return[[new T.BoxGeometry(8,a,8).translate(0,a/2,0),mat('#fff',{map:m})]]}
const E={pinoN:()=>pino('#1d4a46','#f3f8fc'),pinoV:()=>pino('#1f5c34','#2f7a40'),pinoE:()=>pino('#0f2c3a','#8fa6d0'),
copa:()=>[par(new T.IcosahedronGeometry(2.3,1).translate(0,4.2,0),'#3f8f3a'),par(cil(.3,.5,3,0,1.4,0),'#5a3d26')],
cacto:()=>[cil(.6,.7,5,0,2.5,0),cil(.35,.35,2.2,1.2,3.3,0),cil(.35,.35,1.7,-1.2,2.8,0),new T.BoxGeometry(2.4,.5,.5).translate(0,2.2,0)].map(g=>par(g,'#3d7a45')),
palma:()=>[par(cil(.25,.4,6,0,3,0),'#8a6238'),...[0,1,2].map(n=>par(new T.SphereGeometry(1,8,6).scale(3,.18,.6).rotateY(n*1.05).translate(0,6,0),'#2f9a4a'))],
pedraD:()=>pedra('#b06a3c'),pedraP:()=>pedra('#9a8f80'),pedraV:()=>pedra('#1c1212'),
poste:()=>[par(cil(.12,.15,6,0,3,0),'#39424f'),[new T.SphereGeometry(.45,10,8).translate(0,6.1,0),luz('#ffe6a0')]],
predio1:()=>predio(10,'#b5654a'),predio2:()=>predio(18,'#5d6b85'),predio3:()=>predio(28,'#8a8f99')};
function multi(geo,m,l){const me=new T.InstancedMesh(geo,m,l.length),o=new T.Object3D();l.forEach((a,j)=>{o.position.set(a[0],a[1],a[2]);o.scale.setScalar(a[3]);o.updateMatrix();me.setMatrixAt(j,o.matrix)});me.frustumCulled=false;me.castShadow=true;mundo.add(me);return me}
function ambiente(t){atual=t;t.tx=t.tx||ceuDe(t);t.env=t.env||pm.fromEquirectangular(t.tx).texture;
 scene.background=t.tx;scene.environment=t.env;scene.fog.color.set(t.nevoa);sol.color.set(t.sol[0]);sol.intensity=t.sol[1];hemi.intensity=t.amb;farol.intensity=t.farol||0;
 nuvens[0].visible=!!t.cai;if(t.cai)nuvens[0].material.color.set(t.cai[0]);nuvens[1].material.color.set(t.po);
 for(const c of frota)c.g.traverse(o=>{if(o.userData.neve)o.visible=!!t.lago})}
function monta(i){qual=i;zonas=MAPAS[i][1];
 if(mundo){scene.remove(mundo);mundo.traverse(o=>o.geometry&&o.geometry.dispose())}mundo=new T.Group();scene.add(mundo);
 let semente=123456+i*977,h=0,k=0,resta=0,x=0,z=0;const rnd=()=>(semente=semente*16807%2147483647)/2147483647;P.length=0;
 for(let j=0;j<N;j++){
  if(j>20&&j<END-10){if(resta--<=0){resta=12+rnd()*22|0;const q=rnd();k=q<.25?0:(rnd()<.5?-1:1)*(q<.7?.025:.055);if(Math.abs(h)>.9)k=-Math.sign(h)*(Math.abs(k)||.025)}if(Math.abs(h+k)>1.35)k=0}else k=0;
  h+=k;P.push({x,z,h,k,y:Math.min(1,j/40)*Math.min(1,Math.max(0,(Math.abs(j-340)-45)/30))*(4*Math.sin(j*.035)+2*Math.sin(j*.083))});x+=Math.sin(h)*4;z+=Math.cos(h)*4}
 for(const nome of zonas){const t=TEMAS[nome],ok=j=>tema(j)===t,seco=j=>ok(j)&&!LA(j);
  if(!t.mats){const a=textura(...t.chao),b=textura(...t.pista,...(t.pista.length<3?[0]:[]),t.linhas),tb=tex(b),em={emissive:t.em||'#000',side:T.DoubleSide};
   t.mats=[mat('#fff',Object.assign({map:tex(a),normalMap:tex(normais(a))},em)),mat('#fff',Object.assign({map:tb,normalMap:tex(normais(b))},t.lago?{roughnessMap:tb}:{},em))]}
  const[chao,pista]=t.mats;faixa(-60,-10,-.12,chao,ok);faixa(10,60,-.12,t.mar?agua:chao,ok);faixa(-10,10,-.12,chao,seco);faixa(-6,6,.02,pista,seco,true);
  if(t.lava)for(const q of[-1,1])faixa(q*10.5,q*14,-.06,lava,ok)}
 faixa(-10,10,0,gelo,LA);for(const q of[-1,1])faixa(q*6,q*6.7,.08,borda);
 const g={},sombra=[],poe=(n,j,off,esc,sb)=>{const q=ponto(j,off,0),min=Math.min(Math.abs(off)-.5,12)**2;if(P.every(p=>(p.x-q[0])**2+(p.z-q[2])**2>min)){(g[n]=g[n]||[]).push([...q,esc]);if(sb)sombra.push([...q,esc])}};
 for(let j=0;j<N;j++){const t=tema(j);for(const q of[-1,1]){
  if(t.cidade&&j%3===0)poe('predio'+(1+rnd()*3|0),j,q*19,1);
  if((t.cidade&&j%8===0)||(t.postes&&j%t.postes===0))poe('poste',j,q*9.8,1);
  if(rnd()<t.dens&&!(t.mar&&q>0))poe(t.obj[rnd()*t.obj.length|0],j,q*(t.lava?16:11)+q*rnd()*24,.7+rnd()*.9,true)}}
 for(const n in g)for(const[geo,m]of E[n]())multi(geo,m,g[n]);
 if(sombra.length){const me=multi(new T.PlaneGeometry(7,7).rotateX(-Math.PI/2).translate(0,-.05,0),new T.MeshBasicMaterial({map:bola,color:'#101c38',transparent:true,opacity:.5,depthWrite:false}),sombra);me.castShadow=false}
 for(const q of[-1,1,0]){const m=new T.Mesh(q?new T.BoxGeometry(.6,6,.6):new T.BoxGeometry(14.6,1.4,.6),mat(q?'#ff5a1f':'#10263f'));m.position.set(...ponto(END,q*7,q?3:6));m.rotation.y=P[END].h;mundo.add(m)}
 [...$('mapas').children].forEach((b,j)=>b.classList.toggle('on',j===i));$('titulo').textContent='Rally 3D';$('go').textContent='Largar';$('info').textContent=MAPAS[i][0];
 reset();ambiente(tema(6))}
MAPAS.forEach((m,i)=>{const b=document.createElement('button');b.innerHTML=`<i>${['❄️','🏜️','🌲','🏙️','🌌','🌎','🏖️','🌋'][i]}</i>${m[0]}`;b.onclick=()=>monta(i);$('mapas').append(b)});
const liso=(c,o)=>new T.MeshStandardMaterial(Object.assign({color:c,roughness:.45,metalness:.1,envMapIntensity:.6},o));
function redondo(w,a,d,r,tx=0,tz=0){const g=new T.BoxGeometry(w,a,d,12,12,12),p=g.attributes.position,n=g.attributes.normal,v=new T.Vector3(),c=new T.Vector3(),m=new T.Vector3(w/2-r,a/2-r,d/2-r),mi=m.clone().negate();
 for(let i=0;i<p.count;i++){v.fromBufferAttribute(p,i);c.copy(v).clamp(mi,m);v.sub(c).normalize();n.setXYZ(i,v.x,v.y,v.z);c.addScaledVector(v,r);const u=c.y/a+.5;p.setXYZ(i,c.x*(1-tx*u),c.y,c.z*(1-tz*u))}return g}
function lata(cor,janelas){const[c,g]=tela(128,128);g.fillStyle=cor;g.fillRect(0,0,128,128);g.lineJoin='round';g.lineWidth=14;
 for(const[x,y,w,a]of janelas){g.fillStyle=g.strokeStyle='#14233a';g.strokeRect(x,y,w,a);g.fillRect(x,y,w,a);g.fillStyle='#7ea3c6';g.fillRect(x+3,y+3,w*.35,6)}
 
 return liso('#ffffff',{map:tex(c),roughness:.35})}
const facho=new T.MeshBasicMaterial({color:'#ffdf9a',transparent:true,opacity:.13,blending:T.AdditiveBlending,depthWrite:false,side:T.DoubleSide});
const tubo=(l,r)=>new T.CylinderGeometry(r,r,l,8),bola3=(r,x,y,z)=>new T.SphereGeometry(r,14,10).scale(x,y,z);
function faz({cor,esc,roda=1,aero,alt=1}){const topo=1.17+1.1*alt;const g=new T.Group(),rodas=[],tinta=liso(cor,{roughness:.32}),preto=liso('#141a22'),prata=liso('#c9d3dd',{metalness:.7,roughness:.3}),branco=liso('#ffffff',{roughness:.9});
 const p=(geo,m,x,y,z,pai=g)=>{const o=new T.Mesh(geo,m);o.position.set(x,y,z);o.castShadow=true;pai.add(o);return o};
 const lisa=lata(cor,[]),lado=lata(cor,[[16,30,40,40],[72,30,40,40]]),frente=lata(cor,[[22,28,84,42]]);
 p(redondo(2.3,.95,4.1,.45),Array(6).fill(lisa),0,.98,0);
 p(redondo(2.14,1.1*alt,2.6,.45*alt,.14,.2),[lado,lado,tinta,tinta,frente,frente],0,1.17+.55*alt,-.45);
 const pneu=new T.TorusGeometry(.38,.2,10,22).rotateY(Math.PI/2),arcoR=new T.TorusGeometry(.66,.15,10,24,Math.PI).rotateY(Math.PI/2);
 for(const z of[1.35,-1.35])for(const x of[-1.12,1.12]){const w=new T.Group(),q=Math.sign(x);w.position.set(x,.58*roda,z);w.scale.setScalar(roda);const t=p(pneu,preto,0,0,0,w);p(bola3(.28,.5,1,1),prata,q*.14,0,0,t);p(new T.BoxGeometry(.05,.38,.08),preto,q*.29,0,0,t);g.add(w);rodas.push(w);p(arcoR,tinta,x,.58*roda,z).scale.setScalar(roda)}
 for(const z of[2.02,-2.02])p(redondo(2.36,.36,.42,.17),preto,0,.68,z);
 const luzes=[-1,1].map(q=>p(redondo(.3,.36,.16,.07),liso('#8a1220',{emissive:'#300408'}),q*.82,1.07,-2.04));
 for(const q of[-1,1]){p(bola3(.21,1,1,.5),liso('#fff6c8',{emissive:'#8a7a30'}),q*.72,1.08,2.02);p(redondo(.26,.22,.18,.08),tinta,q*1.16,1.55,.72);
  if(esc)p(tubo(3.1,.06).rotateX(Math.PI/2),prata,q*.36,topo+.15,-.5);g.add(new T.Mesh(new T.ConeGeometry(1.2,11,12,1,true).rotateX(-Math.PI/2).translate(q*.7,1,7.6),facho))}
 p(redondo(.76,.24,.08,.03),branco,0,1.07,-2.08);
 if(esc)for(const z of[-1.1,.2])p(tubo(1.8,.05).rotateZ(Math.PI/2),preto,0,topo+.06,z);
 if(esc)for(let z=-1.9;z<1;z+=.38)p(tubo(.72,.045).rotateZ(Math.PI/2),prata,0,topo+.15,z);
 p(tubo(.9,.015),preto,-.8,topo+.33,-1.1);
 const bandeira=esc&&p(new T.PlaneGeometry(.42,.5).translate(0,-.25,0),liso('#e0121f',{side:T.DoubleSide}),0,topo+.13,-2.06);
 for(let n=0;n<14;n++)p(bola3(.08+Math.random()*.08,1.4,.5,1.4),branco,Math.random()*1.4-.7,topo,Math.random()*1.7-1.35).userData.neve=1;
 for(let n=0;n<10;n++)p(bola3(.05+Math.random()*.05,1.5,.7,1),branco,Math.random()*2-1,.87,-2.06).userData.neve=1;
 if(aero){p(redondo(2.3,.12,.5,.05),tinta,0,1.85,-1.95);for(const q of[-.8,.8])p(redondo(.1,.45,.2,.04),preto,q,1.6,-1.95)}
 <!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Rally 3D</title>
<meta name="claude:search" content="Jogo 3D de corrida de rally com vários mapas: neve, deserto, floresta, cidade, noite estrelada, volta ao mundo, praia e vulcão. O jogador escolhe entre cinco carros com poderes especiais e disputa contra três rivais com toque ou teclado.">
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,600;1,800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--tinta:#10263f;--neve:#f3f8fc;--laranja:#ff7a12}
html,body{margin:0;height:100%;overflow:hidden;background:var(--tinta)}
body{font:600 18px 'Barlow Condensed',sans-serif;color:var(--neve);user-select:none;-webkit-user-select:none}
button{font:inherit;color:inherit;cursor:pointer}[hidden]{display:none!important}
canvas{position:fixed;inset:0;touch-action:none;filter:saturate(1.2) contrast(1.08) sepia(.08)}
#blur{position:fixed;inset:0;pointer-events:none;opacity:0;backdrop-filter:blur(5px);-webkit-backdrop-filter:blur(5px);mask-image:radial-gradient(ellipse at 50% 60%,#0000 35%,#000 85%);-webkit-mask-image:radial-gradient(ellipse at 50% 60%,#0000 35%,#000 85%)}
.hud{position:fixed;left:12px;right:12px;top:calc(env(safe-area-inset-top,0px) + 8px);display:flex;justify-content:space-between;font-size:28px;font-style:italic;font-weight:800;text-shadow:0 2px 4px #000;font-variant-numeric:tabular-nums}
#nota{position:fixed;top:calc(env(safe-area-inset-top,0px) + 54px);left:50%;transform:translateX(-50%);background:var(--tinta);padding:4px 16px;border-radius:99px;font-size:22px;white-space:nowrap}
.ctl{position:fixed;bottom:calc(env(safe-area-inset-bottom,0px) + 14px);display:flex;gap:8px}
.ctl button{width:70px;height:70px;border-radius:50%;border:3px solid var(--tinta);background:#f3f8fccc;color:var(--tinta);font-size:24px;font-weight:800;touch-action:none}
.ctl #poder{background:#ffd23f}.ctl button.on{background:var(--laranja)}
.menu .hud,.menu .ctl,.menu #nota{display:none}
#menu{position:fixed;inset:0;display:flex;flex-direction:column;justify-content:space-between;align-items:center}
h1{margin:calc(env(safe-area-inset-top,0px) + 14px) 0 0;font-size:54px;line-height:1;font-style:italic;font-weight:800;text-shadow:0 3px 0 var(--tinta),0 0 16px #000a}
.painel{box-sizing:border-box;width:min(480px,100%);max-height:66%;overflow-y:auto;background:#10263fee;border-radius:24px 24px 0 0;padding:12px 12px calc(env(safe-area-inset-bottom,0px) + 12px);display:flex;flex-direction:column;gap:10px;text-align:center}
.painel>*{flex:none}
#abas{display:flex;background:#0006;border-radius:99px;padding:4px}
#abas button{flex:1;border:0;background:none;border-radius:99px;padding:5px;font-size:20px}
#abas .on{background:var(--laranja);color:var(--tinta)}
#carros,#mapas{display:grid;grid-template-columns:repeat(5,1fr);gap:6px}
#mapas{grid-template-columns:repeat(4,1fr)}
#carros button,#mapas button{border:2px solid transparent;background:#ffffff14;border-radius:14px;padding:8px 2px;font-size:15px;line-height:1.1}
#carros button.on,#mapas button.on{border-color:var(--laranja);background:#ff7a1240}
#carros i{display:block;width:34px;height:20px;margin:0 auto 5px;border-radius:14px 14px 5px 5px;border-bottom:4px solid #000a}
#mapas i{display:block;font-style:normal;font-size:26px}
#ficha strong{font-size:26px;font-style:italic;color:#ffb066}
p{margin:0}
.st{display:grid;grid-template-columns:auto 1fr;gap:4px 8px;align-items:center;text-align:left;margin-top:6px;font-size:15px}
.st i{height:8px;background:#ffffff22;border-radius:9px}.st b{display:block;height:100%;background:var(--laranja);border-radius:9px}
#go{border:0;border-radius:99px;background:var(--laranja);color:var(--tinta);font-size:30px;font-style:italic;font-weight:800;padding:8px}
</style>
</head>
<body class="menu">
<div id="blur"></div>
<div class="hud"><span id="tempo">0.00</span><span id="prog">0%</span><span id="vel">0 km/h</span></div>
<div id="nota" hidden></div>
<div class="ctl" style="left:14px"><button data-k="l" aria-label="Esquerda">◀</button><button data-k="r" aria-label="Direita">▶</button></div>
<div class="ctl" style="right:14px"><button data-k="p" id="poder" aria-label="Poder">★</button><button data-k="b">Freio</button></div>
<div id="menu">
<h1 id="titulo">Rally 3D</h1>
<div class="painel">
<div id="abas"><button class="on">Carro</button><button>Mapa</button></div>
<div id="secCarro"><div id="carros"></div><div id="ficha"></div></div>
<div id="mapas" hidden></div>
<p id="info"></p>
<button id="go">Largar</button>
<p style="font-size:15px;opacity:.8">★ ou seta para cima usa o poder do carro</p>
</div>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=id=>document.getElementById(id),T=window.THREE;
let ren;try{ren=new T.WebGLRenderer({antialias:true})}catch(e){$('info').textContent='Não foi possível abrir o 3D. Recarregue a página ou tente outro navegador.';$('go').hidden=true;throw e}
document.body.prepend(ren.domElement);ren.setPixelRatio(Math.min(devicePixelRatio,1.5));ren.shadowMap.enabled=true;ren.shadowMap.type=T.PCFSoftShadowMap;
const scene=new T.Scene(),cam=new T.PerspectiveCamera(65,1,.5,900);
const tela=(w,a)=>{const c=document.createElement('canvas');c.width=w;c.height=a;return[c,c.getContext('2d')]};
const tex=c=>{const m=new T.CanvasTexture(c);m.wrapS=m.wrapT=T.RepeatWrapping;m.anisotropy=4;return m};
const hemi=new T.HemisphereLight('#cfe0ff','#7f8fb8',.4),sol=new T.DirectionalLight('#fff',1),farol=new T.SpotLight('#ffedb8',0,70,.6,.6),pm=new T.PMREMGenerator(ren);
sol.castShadow=true;sol.shadow.mapSize.set(1024,1024);sol.shadow.bias=-.001;sol.shadow.normalBias=.05;Object.assign(sol.shadow.camera,{left:-45,right:45,top:45,bottom:-45,far:160});
scene.fog=new T.Fog('#fff',80,340);scene.add(hemi,sol,sol.target,farol,farol.target);
function textura(base,rgb,sulco,linhas){const[c,g]=tela(256,256);g.fillStyle=base;g.fillRect(0,0,256,256);
 for(const n of[32,8,2])for(let a=0;a<256;a+=n)for(let b=0;b<256;b+=n){g.fillStyle=`rgba(${rgb},${Math.random()*.15})`;g.fillRect(a,b,n,n)}
 if(sulco)for(const u of[62,166]){g.fillStyle=sulco;g.fillRect(u,0,30,256);g.strokeStyle='#0003';g.lineWidth=6;for(let v=0;v<256;v+=16){g.beginPath();g.moveTo(u,v);g.lineTo(u+15,v+8);g.lineTo(u+30,v);g.stroke()}}
 if(linhas){g.fillStyle='#fff';g.fillRect(126,0,5,130);g.fillRect(10,0,4,256);g.fillRect(242,0,4,256)}
 return c}
function ceuDe(t){const[c,g]=tela(1024,512),gr=g.createLinearGradient(0,0,0,512);[0,.36,.49,.53].forEach((p,i)=>gr.addColorStop(p,t.ceu[i]));g.fillStyle=gr;g.fillRect(0,0,1024,512);
 if(t.estrelas){g.fillStyle='#fff';for(let i=0;i<1400;i++){const q=Math.random()**4*2+.6;g.fillRect(Math.random()*1024,Math.random()*250,q,q)}g.beginPath();g.arc(800,198,14,0,7);g.fill()}
 if(t.serra)for(let i=0;i<14;i++){const m=i*78,a=28+i*37%31;[1,.4].forEach((e,n)=>{if(!t.serra[n])return;g.fillStyle=t.serra[n];g.beginPath();g.moveTo(m-90*e,260-a*(1-e));g.lineTo(m,260-a);g.lineTo(m+90*e,260-a*(1-e));g.fill()})}
 const x=tex(c);x.mapping=T.EquirectangularReflectionMapping;return x}
function normais(c){const d=c.getContext('2d').getImageData(0,0,256,256).data,[n,g]=tela(256,256),o=g.createImageData(256,256),al=(a,b)=>d[((b&255)*256+(a&255))*4]/255;
 for(let b=0;b<256;b++)for(let a=0;a<256;a++){const i=(b*256+a)*4,dx=(al(a-1,b)-al(a+1,b))*3,dy=(al(a,b+1)-al(a,b-1))*3,l=Math.hypot(dx,dy,1);o.data.set([128+127*dx/l,128+127*dy/l,128+127/l,255],i)}
 g.putImageData(o,0,0);return n}
const [bc,bg]=tela(64,64),rg=bg.createRadialGradient(32,32,0,32,32,32);rg.addColorStop(0,'#fff');rg.addColorStop(1,'#fff0');bg.fillStyle=rg;bg.fillRect(0,0,64,64);const bola=tex(bc);
function size(){ren.setSize(innerWidth,innerHeight);cam.aspect=innerWidth/innerHeight;cam.fov=cam.aspect<1?75:60;cam.updateProjectionMatrix()}
addEventListener('resize',size);size();
const N=720,END=N-50,P=[];
const TEMAS={
neve:{ceu:['#5484c2','#c3b4d8','#ffd4a8','#d5e2ef'],serra:['#9d9cbd','#fff0e6'],nevoa:'#e3d2d0',sol:['#ffbe84',.95],amb:.4,chao:['#f4f8fd','110,140,185'],pista:['#e4ecf8','110,140,185','#b4c4da'],em:'#182c4a',obj:['pinoN'],dens:.7,cai:['#fff',4],po:'#fff',grip:3,lago:1},
deserto:{ceu:['#3f86c9','#9cc4e0','#ffd9a0','#e0a868'],serra:['#b5643c','#d98a55'],nevoa:'#eec99a',sol:['#fff0c8',1.15],amb:.4,chao:['#e2ad66','140,80,30'],pista:['#c98f55','110,60,20','#a87040'],obj:['cacto','pedraD','pedraD'],dens:.25,cai:['#f0c080',.6],po:'#e3b57a',grip:3.5},
floresta:{ceu:['#3b7fc4','#9fd0ee','#e4f4e8','#6a8a55'],serra:['#5c8a6a'],nevoa:'#bcd8c4',sol:['#fff3d0',.95],amb:.45,chao:['#5f9443','20,50,10'],pista:['#96704a','60,40,20','#6e4f33'],obj:['pinoV','copa','copa'],dens:.8,cai:['#d8c24a',1.2],po:'#a5855e',grip:4},
cidade:{ceu:['#6f7f99','#9aa8bc','#c9ced8','#777d88'],nevoa:'#aeb6c4',sol:['#e8ecff',.6],amb:.6,chao:['#9a9da3','50,50,60'],pista:['#4a4d55','20,20,25'],linhas:1,cidade:1,dens:0,cai:['#bcd6ff',22],po:'#9fa6b0',grip:6},
noite:{ceu:['#02030f','#0b1640','#2a3a72','#0a0f24'],serra:['#0e1430'],estrelas:1,nevoa:'#131d42',sol:['#8fa8ff',.35],amb:.25,chao:['#51648f','10,15,40'],pista:['#465274','10,15,40','#2f3856'],obj:['pinoE'],dens:.5,postes:14,farol:2,po:'#7f8fc0',grip:3.5},
praia:{ceu:['#1f7fd6','#7cc6f2','#e8f6ff','#2a9fc4'],nevoa:'#bfe6f5',sol:['#fff6d8',1.1],amb:.5,chao:['#f3d9a4','170,120,60'],pista:['#d9b879','140,100,50','#b9965c'],obj:['palma','palma','pedraP'],dens:.3,mar:1,po:'#f3d9a4',grip:3.8},
vulcao:{ceu:['#140508','#4a0f12','#e0531c','#1a0a0a'],serra:['#23100f','#ff7a1a'],nevoa:'#4a1c18',sol:['#ff9a60',.6],amb:.35,chao:['#3a2a2a','0,0,0'],pista:['#5a4a4a','10,0,0','#3a2c2c'],obj:['pedraV'],dens:.35,lava:1,cai:['#ff8a20',-2],po:'#6a5a58',grip:4}};
const MAPAS=[['Neve',['neve']],['Deserto',['deserto']],['Floresta',['floresta']],['Cidade',['cidade']],['Noite estrelada',['noite']],['Volta ao mundo',['floresta','deserto','neve','cidade','noite']],['Praia',['praia']],['Vulcão',['vulcao']]];
let mundo,zonas,qual=0,atual;
const tema=i=>TEMAS[zonas[Math.min(zonas.length-1,i*zonas.length/END|0)]],LA=i=>i>=300&&i<380&&tema(i).lago;
const ponto=(i,off,up)=>{const p=P[i];return[p.x-Math.cos(p.h)*off,p.y+up,p.z+Math.sin(p.h)*off]};
const mat=(c,o)=>new T.MeshStandardMaterial(Object.assign({color:c,flatShading:true,roughness:.85,metalness:0,envMapIntensity:.45},o));
const luz=c=>new T.MeshBasicMaterial({color:c,side:T.DoubleSide});
const gelo=mat('#8db6d4',{transparent:true,opacity:.62,roughness:.04,metalness:.5,envMapIntensity:1,side:T.DoubleSide}),agua=mat('#1e9fc4',{roughness:.12,metalness:.3,side:T.DoubleSide}),lava=luz('#ff6a10'),borda=mat('#fff',{vertexColors:true,side:T.DoubleSide});
function faixa(a,b,up,m,ok=()=>true,local){const v=[],uv=[],cor=[];
 for(let i=0;i<N-1;i++){if(!ok(i))continue;const c=new T.Color((i/2|0)%2?'#ff5a1f':'#10263f');
  for(const[j,o]of[[i,a],[i,b],[i+1,a],[i,b],[i+1,b],[i+1,a]]){const q=ponto(j,o,up);v.push(...q);cor.push(c.r,c.g,c.b);local?uv.push((o-a)/(b-a),j/2):uv.push(q[0]/14,q[2]/14)}}
 const g=new T.BufferGeometry();g.setAttribute('position',new T.Float32BufferAttribute(v,3));g.setAttribute('uv',new T.Float32BufferAttribute(uv,2));g.setAttribute('color',new T.Float32BufferAttribute(cor,3));g.computeVertexNormals();
 const me=new T.Mesh(g,m);me.receiveShadow=true;mundo.add(me)}
const cil=(a,b,a2,x,y,z)=>new T.CylinderGeometry(a,b,a2,8).translate(x,y,z),par=(g,c)=>[g,mat(c)];
const pino=(a,b)=>[par(new T.ConeGeometry(2.2,6,7).translate(0,4,0),a),par(new T.ConeGeometry(1.1,2.4,7).translate(0,6,0),b),par(cil(.35,.45,1.4,0,.6,0),'#4a3428')];
const pedra=c=>[par(new T.DodecahedronGeometry(1.4).scale(1.3,.8,1).translate(0,.6,0),c)];
function predio(a,c){const[cv,g]=tela(64,64);g.fillStyle=c;g.fillRect(0,0,64,64);for(let x=6;x<60;x+=14)for(let y=6;y<60;y+=14){g.fillStyle=Math.random()<.4?'#ffe28a':'#26344c';g.fillRect(x,y,8,9)}
 const m=tex(cv);m.repeat.set(2,a/8);return[[new T.BoxGeometry(8,a,8).translate(0,a/2,0),mat('#fff',{map:m})]]}
const E={pinoN:()=>pino('#1d4a46','#f3f8fc'),pinoV:()=>pino('#1f5c34','#2f7a40'),pinoE:()=>pino('#0f2c3a','#8fa6d0'),
copa:()=>[par(new T.IcosahedronGeometry(2.3,1).translate(0,4.2,0),'#3f8f3a'),par(cil(.3,.5,3,0,1.4,0),'#5a3d26')],
cacto:()=>[cil(.6,.7,5,0,2.5,0),cil(.35,.35,2.2,1.2,3.3,0),cil(.35,.35,1.7,-1.2,2.8,0),new T.BoxGeometry(2.4,.5,.5).translate(0,2.2,0)].map(g=>par(g,'#3d7a45')),
palma:()=>[par(cil(.25,.4,6,0,3,0),'#8a6238'),...[0,1,2].map(n=>par(new T.SphereGeometry(1,8,6).scale(3,.18,.6).rotateY(n*1.05).translate(0,6,0),'#2f9a4a'))],
pedraD:()=>pedra('#b06a3c'),pedraP:()=>pedra('#9a8f80'),pedraV:()=>pedra('#1c1212'),
poste:()=>[par(cil(.12,.15,6,0,3,0),'#39424f'),[new T.SphereGeometry(.45,10,8).translate(0,6.1,0),luz('#ffe6a0')]],
predio1:()=>predio(10,'#b5654a'),predio2:()=>predio(18,'#5d6b85'),predio3:()=>predio(28,'#8a8f99')};
function multi(geo,m,l){const me=new T.InstancedMesh(geo,m,l.length),o=new T.Object3D();l.forEach((a,j)=>{o.position.set(a[0],a[1],a[2]);o.scale.setScalar(a[3]);o.updateMatrix();me.setMatrixAt(j,o.matrix)});me.frustumCulled=false;me.castShadow=true;mundo.add(me);return me}
function ambiente(t){atual=t;t.tx=t.tx||ceuDe(t);t.env=t.env||pm.fromEquirectangular(t.tx).texture;
 scene.background=t.tx;scene.environment=t.env;scene.fog.color.set(t.nevoa);sol.color.set(t.sol[0]);sol.intensity=t.sol[1];hemi.intensity=t.amb;farol.intensity=t.farol||0;
 nuvens[0].visible=!!t.cai;if(t.cai)nuvens[0].material.color.set(t.cai[0]);nuvens[1].material.color.set(t.po);
 for(const c of frota)c.g.traverse(o=>{if(o.userData.neve)o.visible=!!t.lago})}
function monta(i){qual=i;zonas=MAPAS[i][1];
 if(mundo){scene.remove(mundo);mundo.traverse(o=>o.geometry&&o.geometry.dispose())}mundo=new T.Group();scene.add(mundo);
 let semente=123456+i*977,h=0,k=0,resta=0,x=0,z=0;const rnd=()=>(semente=semente*16807%2147483647)/2147483647;P.length=0;
 for(let j=0;j<N;j++){
  if(j>20&&j<END-10){if(resta--<=0){resta=12+rnd()*22|0;const q=rnd();k=q<.25?0:(rnd()<.5?-1:1)*(q<.7?.025:.055);if(Math.abs(h)>.9)k=-Math.sign(h)*(Math.abs(k)||.025)}if(Math.abs(h+k)>1.35)k=0}else k=0;
  h+=k;P.push({x,z,h,k,y:Math.min(1,j/40)*Math.min(1,Math.max(0,(Math.abs(j-340)-45)/30))*(4*Math.sin(j*.035)+2*Math.sin(j*.083))});x+=Math.sin(h)*4;z+=Math.cos(h)*4}
 for(const nome of zonas){const t=TEMAS[nome],ok=j=>tema(j)===t,seco=j=>ok(j)&&!LA(j);
  if(!t.mats){const a=textura(...t.chao),b=textura(...t.pista,...(t.pista.length<3?[0]:[]),t.linhas),tb=tex(b),em={emissive:t.em||'#000',side:T.DoubleSide};
   t.mats=[mat('#fff',Object.assign({map:tex(a),normalMap:tex(normais(a))},em)),mat('#fff',Object.assign({map:tb,normalMap:tex(normais(b))},t.lago?{roughnessMap:tb}:{},em))]}
  const[chao,pista]=t.mats;faixa(-60,-10,-.12,chao,ok);faixa(10,60,-.12,t.mar?agua:chao,ok);faixa(-10,10,-.12,chao,seco);faixa(-6,6,.02,pista,seco,true);
  if(t.lava)for(const q of[-1,1])faixa(q*10.5,q*14,-.06,lava,ok)}
 faixa(-10,10,0,gelo,LA);for(const q of[-1,1])faixa(q*6,q*6.7,.08,borda);
 const g={},sombra=[],poe=(n,j,off,esc,sb)=>{const q=ponto(j,off,0),min=Math.min(Math.abs(off)-.5,12)**2;if(P.every(p=>(p.x-q[0])**2+(p.z-q[2])**2>min)){(g[n]=g[n]||[]).push([...q,esc]);if(sb)sombra.push([...q,esc])}};
 for(let j=0;j<N;j++){const t=tema(j);for(const q of[-1,1]){
  if(t.cidade&&j%3===0)poe('predio'+(1+rnd()*3|0),j,q*19,1);
  if((t.cidade&&j%8===0)||(t.postes&&j%t.postes===0))poe('poste',j,q*9.8,1);
  if(rnd()<t.dens&&!(t.mar&&q>0))poe(t.obj[rnd()*t.obj.length|0],j,q*(t.lava?16:11)+q*rnd()*24,.7+rnd()*.9,true)}}
 for(const n in g)for(const[geo,m]of E[n]())multi(geo,m,g[n]);
 if(sombra.length){const me=multi(new T.PlaneGeometry(7,7).rotateX(-Math.PI/2).translate(0,-.05,0),new T.MeshBasicMaterial({map:bola,color:'#101c38',transparent:true,opacity:.5,depthWrite:false}),sombra);me.castShadow=false}
 for(const q of[-1,1,0]){const m=new T.Mesh(q?new T.BoxGeometry(.6,6,.6):new T.BoxGeometry(14.6,1.4,.6),mat(q?'#ff5a1f':'#10263f'));m.position.set(...ponto(END,q*7,q?3:6));m.rotation.y=P[END].h;mundo.add(m)}
 [...$('mapas').children].forEach((b,j)=>b.classList.toggle('on',j===i));$('titulo').textContent='Rally 3D';$('go').textContent='Largar';$('info').textContent=MAPAS[i][0];
 reset();ambiente(tema(6))}
MAPAS.forEach((m,i)=>{const b=document.createElement('button');b.innerHTML=`<i>${['❄️','🏜️','🌲','🏙️','🌌','🌎','🏖️','🌋'][i]}</i>${m[0]}`;b.onclick=()=>monta(i);$('mapas').append(b)});
const liso=(c,o)=>new T.MeshStandardMaterial(Object.assign({color:c,roughness:.45,metalness:.1,envMapIntensity:.6},o));
function redondo(w,a,d,r,tx=0,tz=0){const g=new T.BoxGeometry(w,a,d,12,12,12),p=g.attributes.position,n=g.attributes.normal,v=new T.Vector3(),c=new T.Vector3(),m=new T.Vector3(w/2-r,a/2-r,d/2-r),mi=m.clone().negate();
 for(let i=0;i<p.count;i++){v.fromBufferAttribute(p,i);c.copy(v).clamp(mi,m);v.sub(c).normalize();n.setXYZ(i,v.x,v.y,v.z);c.addScaledVector(v,r);const u=c.y/a+.5;p.setXYZ(i,c.x*(1-tx*u),c.y,c.z*(1-tz*u))}return g}
function lata(cor,janelas){const[c,g]=tela(128,128);g.fillStyle=cor;g.fillRect(0,0,128,128);g.lineJoin='round';g.lineWidth=14;
 for(const[x,y,w,a]of janelas){g.fillStyle=g.strokeStyle='#14233a';g.strokeRect(x,y,w,a);g.fillRect(x,y,w,a);g.fillStyle='#7ea3c6';g.fillRect(x+3,y+3,w*.35,6)}
 
 return liso('#ffffff',{map:tex(c),roughness:.35})}
const facho=new T.MeshBasicMaterial({color:'#ffdf9a',transparent:true,opacity:.13,blending:T.AdditiveBlending,depthWrite:false,side:T.DoubleSide});
const tubo=(l,r)=>new T.CylinderGeometry(r,r,l,8),bola3=(r,x,y,z)=>new T.SphereGeometry(r,14,10).scale(x,y,z);
function faz({cor,esc,roda=1,aero,alt=1}){const topo=1.17+1.1*alt;const g=new T.Group(),rodas=[],tinta=liso(cor,{roughness:.32}),preto=liso('#141a22'),prata=liso('#c9d3dd',{metalness:.7,roughness:.3}),branco=liso('#ffffff',{roughness:.9});
 const p=(geo,m,x,y,z,pai=g)=>{const o=new T.Mesh(geo,m);o.position.set(x,y,z);o.castShadow=true;pai.add(o);return o};
 const lisa=lata(cor,[]),lado=lata(cor,[[16,30,40,40],[72,30,40,40]]),frente=lata(cor,[[22,28,84,42]]);
 p(redondo(2.3,.95,4.1,.45),Array(6).fill(lisa),0,.98,0);
 p(redondo(2.14,1.1*alt,2.6,.45*alt,.14,.2),[lado,lado,tinta,tinta,frente,frente],0,1.17+.55*alt,-.45);
 const pneu=new T.TorusGeometry(.38,.2,10,22).rotateY(Math.PI/2),arcoR=new T.TorusGeometry(.66,.15,10,24,Math.PI).rotateY(Math.PI/2);
 for(const z of[1.35,-1.35])for(const x of[-1.12,1.12]){const w=new T.Group(),q=Math.sign(x);w.position.set(x,.58*roda,z);w.scale.setScalar(roda);const t=p(pneu,preto,0,0,0,w);p(bola3(.28,.5,1,1),prata,q*.14,0,0,t);p(new T.BoxGeometry(.05,.38,.08),preto,q*.29,0,0,t);g.add(w);rodas.push(w);p(arcoR,tinta,x,.58*roda,z).scale.setScalar(roda)}
 for(const z of[2.02,-2.02])p(redondo(2.36,.36,.42,.17),preto,0,.68,z);
 const luzes=[-1,1].map(q=>p(redondo(.3,.36,.16,.07),liso('#8a1220',{emissive:'#300408'}),q*.82,1.07,-2.04));
 for(const q of[-1,1]){p(bola3(.21,1,1,.5),liso('#fff6c8',{emissive:'#8a7a30'}),q*.72,1.08,2.02);p(redondo(.26,.22,.18,.08),tinta,q*1.16,1.55,.72);
  if(esc)p(tubo(3.1,.06).rotateX(Math.PI/2),prata,q*.36,topo+.15,-.5);g.add(new T.Mesh(new T.ConeGeometry(1.2,11,12,1,true).rotateX(-Math.PI/2).translate(q*.7,1,7.6),facho))}
 p(redondo(.76,.24,.08,.03),branco,0,1.07,-2.08);
 if(esc)for(const z of[-1.1,.2])p(tubo(1.8,.05).rotateZ(Math.PI/2),preto,0,topo+.06,z);
 if(esc)for(let z=-1.9;z<1;z+=.38)p(tubo(.72,.045).rotateZ(Math.PI/2),prata,0,topo+.15,z);
 p(tubo(.9,.015),preto,-.8,topo+.33,-1.1);
 const bandeira=esc&&p(new T.PlaneGeometry(.42,.5).translate(0,-.25,0),liso('#e0121f',{side:T.DoubleSide}),0,topo+.13,-2.06);
 for(let n=0;n<14;n++)p(bola3(.08+Math.random()*.08,1.4,.5,1.4),branco,Math.random()*1.4-.7,topo,Math.random()*1.7-1.35).userData.neve=1;
 for(let n=0;n<10;n++)p(bola3(.05+Math.random()*.05,1.5,.7,1),branco,Math.random()*2-1,.87,-2.06).userData.neve=1;
 if(aero){p(redondo(2.3,.12,.5,.05),tinta,0,1.85,-1.95);for(const q of[-.8,.8])p(redondo(.1,.45,.2,.04),preto,q,1.6,-1.95)}
 <!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Rally 3D</title>
<meta name="claude:search" content="Jogo 3D de corrida de rally com vários mapas: neve, deserto, floresta, cidade, noite estrelada, volta ao mundo, praia e vulcão. O jogador escolhe entre cinco carros com poderes especiais e disputa contra três rivais com toque ou teclado.">
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,600;1,800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--tinta:#10263f;--neve:#f3f8fc;--laranja:#ff7a12}
html,body{margin:0;height:100%;overflow:hidden;background:var(--tinta)}
body{font:600 18px 'Barlow Condensed',sans-serif;color:var(--neve);user-select:none;-webkit-user-select:none}
button{font:inherit;color:inherit;cursor:pointer}[hidden]{display:none!important}
canvas{position:fixed;inset:0;touch-action:none;filter:saturate(1.2) contrast(1.08) sepia(.08)}
#blur{position:fixed;inset:0;pointer-events:none;opacity:0;backdrop-filter:blur(5px);-webkit-backdrop-filter:blur(5px);mask-image:radial-gradient(ellipse at 50% 60%,#0000 35%,#000 85%);-webkit-mask-image:radial-gradient(ellipse at 50% 60%,#0000 35%,#000 85%)}
.hud{position:fixed;left:12px;right:12px;top:calc(env(safe-area-inset-top,0px) + 8px);display:flex;justify-content:space-between;font-size:28px;font-style:italic;font-weight:800;text-shadow:0 2px 4px #000;font-variant-numeric:tabular-nums}
#nota{position:fixed;top:calc(env(safe-area-inset-top,0px) + 54px);left:50%;transform:translateX(-50%);background:var(--tinta);padding:4px 16px;border-radius:99px;font-size:22px;white-space:nowrap}
.ctl{position:fixed;bottom:calc(env(safe-area-inset-bottom,0px) + 14px);display:flex;gap:8px}
.ctl button{width:70px;height:70px;border-radius:50%;border:3px solid var(--tinta);background:#f3f8fccc;color:var(--tinta);font-size:24px;font-weight:800;touch-action:none}
.ctl #poder{background:#ffd23f}.ctl button.on{background:var(--laranja)}
.menu .hud,.menu .ctl,.menu #nota{display:none}
#menu{position:fixed;inset:0;display:flex;flex-direction:column;justify-content:space-between;align-items:center}
h1{margin:calc(env(safe-area-inset-top,0px) + 14px) 0 0;font-size:54px;line-height:1;font-style:italic;font-weight:800;text-shadow:0 3px 0 var(--tinta),0 0 16px #000a}
.painel{box-sizing:border-box;width:min(480px,100%);max-height:66%;overflow-y:auto;background:#10263fee;border-radius:24px 24px 0 0;padding:12px 12px calc(env(safe-area-inset-bottom,0px) + 12px);display:flex;flex-direction:column;gap:10px;text-align:center}
.painel>*{flex:none}
#abas{display:flex;background:#0006;border-radius:99px;padding:4px}
#abas button{flex:1;border:0;background:none;border-radius:99px;padding:5px;font-size:20px}
#abas .on{background:var(--laranja);color:var(--tinta)}
#carros,#mapas{display:grid;grid-template-columns:repeat(5,1fr);gap:6px}
#mapas{grid-template-columns:repeat(4,1fr)}
#carros button,#mapas button{border:2px solid transparent;background:#ffffff14;border-radius:14px;padding:8px 2px;font-size:15px;line-height:1.1}
#carros button.on,#mapas button.on{border-color:var(--laranja);background:#ff7a1240}
#carros i{display:block;width:34px;height:20px;margin:0 auto 5px;border-radius:14px 14px 5px 5px;border-bottom:4px solid #000a}
#mapas i{display:block;font-style:normal;font-size:26px}
#ficha strong{font-size:26px;font-style:italic;color:#ffb066}
p{margin:0}
.st{display:grid;grid-template-columns:auto 1fr;gap:4px 8px;align-items:center;text-align:left;margin-top:6px;font-size:15px}
.st i{height:8px;background:#ffffff22;border-radius:9px}.st b{display:block;height:100%;background:var(--laranja);border-radius:9px}
#go{border:0;border-radius:99px;background:var(--laranja);color:var(--tinta);font-size:30px;font-style:italic;font-weight:800;padding:8px}
</style>
</head>
<body class="menu">
<div id="blur"></div>
<div class="hud"><span id="tempo">0.00</span><span id="prog">0%</span><span id="vel">0 km/h</span></div>
<div id="nota" hidden></div>
<div class="ctl" style="left:14px"><button data-k="l" aria-label="Esquerda">◀</button><button data-k="r" aria-label="Direita">▶</button></div>
<div class="ctl" style="right:14px"><button data-k="p" id="poder" aria-label="Poder">★</button><button data-k="b">Freio</button></div>
<div id="menu">
<h1 id="titulo">Rally 3D</h1>
<div class="painel">
<div id="abas"><button class="on">Carro</button><button>Mapa</button></div>
<div id="secCarro"><div id="carros"></div><div id="ficha"></div></div>
<div id="mapas" hidden></div>
<p id="info"></p>
<button id="go">Largar</button>
<p style="font-size:15px;opacity:.8">★ ou seta para cima usa o poder do carro</p>
</div>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=id=>document.getElementById(id),T=window.THREE;
let ren;try{ren=new T.WebGLRenderer({antialias:true})}catch(e){$('info').textContent='Não foi possível abrir o 3D. Recarregue a página ou tente outro navegador.';$('go').hidden=true;throw e}
document.body.prepend(ren.domElement);ren.setPixelRatio(Math.min(devicePixelRatio,1.5));ren.shadowMap.enabled=true;ren.shadowMap.type=T.PCFSoftShadowMap;
const scene=new T.Scene(),cam=new T.PerspectiveCamera(65,1,.5,900);
const tela=(w,a)=>{const c=document.createElement('canvas');c.width=w;c.height=a;return[c,c.getContext('2d')]};
const tex=c=>{const m=new T.CanvasTexture(c);m.wrapS=m.wrapT=T.RepeatWrapping;m.anisotropy=4;return m};
const hemi=new T.HemisphereLight('#cfe0ff','#7f8fb8',.4),sol=new T.DirectionalLight('#fff',1),farol=new T.SpotLight('#ffedb8',0,70,.6,.6),pm=new T.PMREMGenerator(ren);
sol.castShadow=true;sol.shadow.mapSize.set(1024,1024);sol.shadow.bias=-.001;sol.shadow.normalBias=.05;Object.assign(sol.shadow.camera,{left:-45,right:45,top:45,bottom:-45,far:160});
scene.fog=new T.Fog('#fff',80,340);scene.add(hemi,sol,sol.target,farol,farol.target);
function textura(base,rgb,sulco,linhas){const[c,g]=tela(256,256);g.fillStyle=base;g.fillRect(0,0,256,256);
 for(const n of[32,8,2])for(let a=0;a<256;a+=n)for(let b=0;b<256;b+=n){g.fillStyle=`rgba(${rgb},${Math.random()*.15})`;g.fillRect(a,b,n,n)}
 if(sulco)for(const u of[62,166]){g.fillStyle=sulco;g.fillRect(u,0,30,256);g.strokeStyle='#0003';g.lineWidth=6;for(let v=0;v<256;v+=16){g.beginPath();g.moveTo(u,v);g.lineTo(u+15,v+8);g.lineTo(u+30,v);g.stroke()}}
 if(linhas){g.fillStyle='#fff';g.fillRect(126,0,5,130);g.fillRect(10,0,4,256);g.fillRect(242,0,4,256)}
 return c}
function ceuDe(t){const[c,g]=tela(1024,512),gr=g.createLinearGradient(0,0,0,512);[0,.36,.49,.53].forEach((p,i)=>gr.addColorStop(p,t.ceu[i]));g.fillStyle=gr;g.fillRect(0,0,1024,512);
 if(t.estrelas){g.fillStyle='#fff';for(let i=0;i<1400;i++){const q=Math.random()**4*2+.6;g.fillRect(Math.random()*1024,Math.random()*250,q,q)}g.beginPath();g.arc(800,198,14,0,7);g.fill()}
 if(t.serra)for(let i=0;i<14;i++){const m=i*78,a=28+i*37%31;[1,.4].forEach((e,n)=>{if(!t.serra[n])return;g.fillStyle=t.serra[n];g.beginPath();g.moveTo(m-90*e,260-a*(1-e));g.lineTo(m,260-a);g.lineTo(m+90*e,260-a*(1-e));g.fill()})}
 const x=tex(c);x.mapping=T.EquirectangularReflectionMapping;return x}
function normais(c){const d=c.getContext('2d').getImageData(0,0,256,256).data,[n,g]=tela(256,256),o=g.createImageData(256,256),al=(a,b)=>d[((b&255)*256+(a&255))*4]/255;
 for(let b=0;b<256;b++)for(let a=0;a<256;a++){const i=(b*256+a)*4,dx=(al(a-1,b)-al(a+1,b))*3,dy=(al(a,b+1)-al(a,b-1))*3,l=Math.hypot(dx,dy,1);o.data.set([128+127*dx/l,128+127*dy/l,128+127/l,255],i)}
 g.putImageData(o,0,0);return n}
const [bc,bg]=tela(64,64),rg=bg.createRadialGradient(32,32,0,32,32,32);rg.addColorStop(0,'#fff');rg.addColorStop(1,'#fff0');bg.fillStyle=rg;bg.fillRect(0,0,64,64);const bola=tex(bc);
function size(){ren.setSize(innerWidth,innerHeight);cam.aspect=innerWidth/innerHeight;cam.fov=cam.aspect<1?75:60;cam.updateProjectionMatrix()}
addEventListener('resize',size);size();
const N=720,END=N-50,P=[];
const TEMAS={
neve:{ceu:['#5484c2','#c3b4d8','#ffd4a8','#d5e2ef'],serra:['#9d9cbd','#fff0e6'],nevoa:'#e3d2d0',sol:['#ffbe84',.95],amb:.4,chao:['#f4f8fd','110,140,185'],pista:['#e4ecf8','110,140,185','#b4c4da'],em:'#182c4a',obj:['pinoN'],dens:.7,cai:['#fff',4],po:'#fff',grip:3,lago:1},
deserto:{ceu:['#3f86c9','#9cc4e0','#ffd9a0','#e0a868'],serra:['#b5643c','#d98a55'],nevoa:'#eec99a',sol:['#fff0c8',1.15],amb:.4,chao:['#e2ad66','140,80,30'],pista:['#c98f55','110,60,20','#a87040'],obj:['cacto','pedraD','pedraD'],dens:.25,cai:['#f0c080',.6],po:'#e3b57a',grip:3.5},
floresta:{ceu:['#3b7fc4','#9fd0ee','#e4f4e8','#6a8a55'],serra:['#5c8a6a'],nevoa:'#bcd8c4',sol:['#fff3d0',.95],amb:.45,chao:['#5f9443','20,50,10'],pista:['#96704a','60,40,20','#6e4f33'],obj:['pinoV','copa','copa'],dens:.8,cai:['#d8c24a',1.2],po:'#a5855e',grip:4},
cidade:{ceu:['#6f7f99','#9aa8bc','#c9ced8','#777d88'],nevoa:'#aeb6c4',sol:['#e8ecff',.6],amb:.6,chao:['#9a9da3','50,50,60'],pista:['#4a4d55','20,20,25'],linhas:1,cidade:1,dens:0,cai:['#bcd6ff',22],po:'#9fa6b0',grip:6},
noite:{ceu:['#02030f','#0b1640','#2a3a72','#0a0f24'],serra:['#0e1430'],estrelas:1,nevoa:'#131d42',sol:['#8fa8ff',.35],amb:.25,chao:['#51648f','10,15,40'],pista:['#465274','10,15,40','#2f3856'],obj:['pinoE'],dens:.5,postes:14,farol:2,po:'#7f8fc0',grip:3.5},
praia:{ceu:['#1f7fd6','#7cc6f2','#e8f6ff','#2a9fc4'],nevoa:'#bfe6f5',sol:['#fff6d8',1.1],amb:.5,chao:['#f3d9a4','170,120,60'],pista:['#d9b879','140,100,50','#b9965c'],obj:['palma','palma','pedraP'],dens:.3,mar:1,po:'#f3d9a4',grip:3.8},
vulcao:{ceu:['#140508','#4a0f12','#e0531c','#1a0a0a'],serra:['#23100f','#ff7a1a'],nevoa:'#4a1c18',sol:['#ff9a60',.6],amb:.35,chao:['#3a2a2a','0,0,0'],pista:['#5a4a4a','10,0,0','#3a2c2c'],obj:['pedraV'],dens:.35,lava:1,cai:['#ff8a20',-2],po:'#6a5a58',grip:4}};
const MAPAS=[['Neve',['neve']],['Deserto',['deserto']],['Floresta',['floresta']],['Cidade',['cidade']],['Noite estrelada',['noite']],['Volta ao mundo',['floresta','deserto','neve','cidade','noite']],['Praia',['praia']],['Vulcão',['vulcao']]];
let mundo,zonas,qual=0,atual;
const tema=i=>TEMAS[zonas[Math.min(zonas.length-1,i*zonas.length/END|0)]],LA=i=>i>=300&&i<380&&tema(i).lago;
const ponto=(i,off,up)=>{const p=P[i];return[p.x-Math.cos(p.h)*off,p.y+up,p.z+Math.sin(p.h)*off]};
const mat=(c,o)=>new T.MeshStandardMaterial(Object.assign({color:c,flatShading:true,roughness:.85,metalness:0,envMapIntensity:.45},o));
const luz=c=>new T.MeshBasicMaterial({color:c,side:T.DoubleSide});
const gelo=mat('#8db6d4',{transparent:true,opacity:.62,roughness:.04,metalness:.5,envMapIntensity:1,side:T.DoubleSide}),agua=mat('#1e9fc4',{roughness:.12,metalness:.3,side:T.DoubleSide}),lava=luz('#ff6a10'),borda=mat('#fff',{vertexColors:true,side:T.DoubleSide});
function faixa(a,b,up,m,ok=()=>true,local){const v=[],uv=[],cor=[];
 for(let i=0;i<N-1;i++){if(!ok(i))continue;const c=new T.Color((i/2|0)%2?'#ff5a1f':'#10263f');
  for(const[j,o]of[[i,a],[i,b],[i+1,a],[i,b],[i+1,b],[i+1,a]]){const q=ponto(j,o,up);v.push(...q);cor.push(c.r,c.g,c.b);local?uv.push((o-a)/(b-a),j/2):uv.push(q[0]/14,q[2]/14)}}
 const g=new T.BufferGeometry();g.setAttribute('position',new T.Float32BufferAttribute(v,3));g.setAttribute('uv',new T.Float32BufferAttribute(uv,2));g.setAttribute('color',new T.Float32BufferAttribute(cor,3));g.computeVertexNormals();
 const me=new T.Mesh(g,m);me.receiveShadow=true;mundo.add(me)}
const cil=(a,b,a2,x,y,z)=>new T.CylinderGeometry(a,b,a2,8).translate(x,y,z),par=(g,c)=>[g,mat(c)];
const pino=(a,b)=>[par(new T.ConeGeometry(2.2,6,7).translate(0,4,0),a),par(new T.ConeGeometry(1.1,2.4,7).translate(0,6,0),b),par(cil(.35,.45,1.4,0,.6,0),'#4a3428')];
const pedra=c=>[par(new T.DodecahedronGeometry(1.4).scale(1.3,.8,1).translate(0,.6,0),c)];
function predio(a,c){const[cv,g]=tela(64,64);g.fillStyle=c;g.fillRect(0,0,64,64);for(let x=6;x<60;x+=14)for(let y=6;y<60;y+=14){g.fillStyle=Math.random()<.4?'#ffe28a':'#26344c';g.fillRect(x,y,8,9)}
 const m=tex(cv);m.repeat.set(2,a/8);return[[new T.BoxGeometry(8,a,8).translate(0,a/2,0),mat('#fff',{map:m})]]}
const E={pinoN:()=>pino('#1d4a46','#f3f8fc'),pinoV:()=>pino('#1f5c34','#2f7a40'),pinoE:()=>pino('#0f2c3a','#8fa6d0'),
copa:()=>[par(new T.IcosahedronGeometry(2.3,1).translate(0,4.2,0),'#3f8f3a'),par(cil(.3,.5,3,0,1.4,0),'#5a3d26')],
cacto:()=>[cil(.6,.7,5,0,2.5,0),cil(.35,.35,2.2,1.2,3.3,0),cil(.35,.35,1.7,-1.2,2.8,0),new T.BoxGeometry(2.4,.5,.5).translate(0,2.2,0)].map(g=>par(g,'#3d7a45')),
palma:()=>[par(cil(.25,.4,6,0,3,0),'#8a6238'),...[0,1,2].map(n=>par(new T.SphereGeometry(1,8,6).scale(3,.18,.6).rotateY(n*1.05).translate(0,6,0),'#2f9a4a'))],
pedraD:()=>pedra('#b06a3c'),pedraP:()=>pedra('#9a8f80'),pedraV:()=>pedra('#1c1212'),
poste:()=>[par(cil(.12,.15,6,0,3,0),'#39424f'),[new T.SphereGeometry(.45,10,8).translate(0,6.1,0),luz('#ffe6a0')]],
predio1:()=>predio(10,'#b5654a'),predio2:()=>predio(18,'#5d6b85'),predio3:()=>predio(28,'#8a8f99')};
function multi(geo,m,l){const me=new T.InstancedMesh(geo,m,l.length),o=new T.Object3D();l.forEach((a,j)=>{o.position.set(a[0],a[1],a[2]);o.scale.setScalar(a[3]);o.updateMatrix();me.setMatrixAt(j,o.matrix)});me.frustumCulled=false;me.castShadow=true;mundo.add(me);return me}
function ambiente(t){atual=t;t.tx=t.tx||ceuDe(t);t.env=t.env||pm.fromEquirectangular(t.tx).texture;
 scene.background=t.tx;scene.environment=t.env;scene.fog.color.set(t.nevoa);sol.color.set(t.sol[0]);sol.intensity=t.sol[1];hemi.intensity=t.amb;farol.intensity=t.farol||0;
 nuvens[0].visible=!!t.cai;if(t.cai)nuvens[0].material.color.set(t.cai[0]);nuvens[1].material.color.set(t.po);
 for(const c of frota)c.g.traverse(o=>{if(o.userData.neve)o.visible=!!t.lago})}
function monta(i){qual=i;zonas=MAPAS[i][1];
 if(mundo){scene.remove(mundo);mundo.traverse(o=>o.geometry&&o.geometry.dispose())}mundo=new T.Group();scene.add(mundo);
 let semente=123456+i*977,h=0,k=0,resta=0,x=0,z=0;const rnd=()=>(semente=semente*16807%2147483647)/2147483647;P.length=0;
 for(let j=0;j<N;j++){
  if(j>20&&j<END-10){if(resta--<=0){resta=12+rnd()*22|0;const q=rnd();k=q<.25?0:(rnd()<.5?-1:1)*(q<.7?.025:.055);if(Math.abs(h)>.9)k=-Math.sign(h)*(Math.abs(k)||.025)}if(Math.abs(h+k)>1.35)k=0}else k=0;
  h+=k;P.push({x,z,h,k,y:Math.min(1,j/40)*Math.min(1,Math.max(0,(Math.abs(j-340)-45)/30))*(4*Math.sin(j*.035)+2*Math.sin(j*.083))});x+=Math.sin(h)*4;z+=Math.cos(h)*4}
 for(const nome of zonas){const t=TEMAS[nome],ok=j=>tema(j)===t,seco=j=>ok(j)&&!LA(j);
  if(!t.mats){const a=textura(...t.chao),b=textura(...t.pista,...(t.pista.length<3?[0]:[]),t.linhas),tb=tex(b),em={emissive:t.em||'#000',side:T.DoubleSide};
   t.mats=[mat('#fff',Object.assign({map:tex(a),normalMap:tex(normais(a))},em)),mat('#fff',Object.assign({map:tb,normalMap:tex(normais(b))},t.lago?{roughnessMap:tb}:{},em))]}
  const[chao,pista]=t.mats;faixa(-60,-10,-.12,chao,ok);faixa(10,60,-.12,t.mar?agua:chao,ok);faixa(-10,10,-.12,chao,seco);faixa(-6,6,.02,pista,seco,true);
  if(t.lava)for(const q of[-1,1])faixa(q*10.5,q*14,-.06,lava,ok)}
 faixa(-10,10,0,gelo,LA);for(const q of[-1,1])faixa(q*6,q*6.7,.08,borda);
 const g={},sombra=[],poe=(n,j,off,esc,sb)=>{const q=ponto(j,off,0),min=Math.min(Math.abs(off)-.5,12)**2;if(P.every(p=>(p.x-q[0])**2+(p.z-q[2])**2>min)){(g[n]=g[n]||[]).push([...q,esc]);if(sb)sombra.push([...q,esc])}};
 for(let j=0;j<N;j++){const t=tema(j);for(const q of[-1,1]){
  if(t.cidade&&j%3===0)poe('predio'+(1+rnd()*3|0),j,q*19,1);
  if((t.cidade&&j%8===0)||(t.postes&&j%t.postes===0))poe('poste',j,q*9.8,1);
  if(rnd()<t.dens&&!(t.mar&&q>0))poe(t.obj[rnd()*t.obj.length|0],j,q*(t.lava?16:11)+q*rnd()*24,.7+rnd()*.9,true)}}
 for(const n in g)for(const[geo,m]of E[n]())multi(geo,m,g[n]);
 if(sombra.length){const me=multi(new T.PlaneGeometry(7,7).rotateX(-Math.PI/2).translate(0,-.05,0),new T.MeshBasicMaterial({map:bola,color:'#101c38',transparent:true,opacity:.5,depthWrite:false}),sombra);me.castShadow=false}
 for(const q of[-1,1,0]){const m=new T.Mesh(q?new T.BoxGeometry(.6,6,.6):new T.BoxGeometry(14.6,1.4,.6),mat(q?'#ff5a1f':'#10263f'));m.position.set(...ponto(END,q*7,q?3:6));m.rotation.y=P[END].h;mundo.add(m)}
 [...$('mapas').children].forEach((b,j)=>b.classList.toggle('on',j===i));$('titulo').textContent='Rally 3D';$('go').textContent='Largar';$('info').textContent=MAPAS[i][0];
 reset();ambiente(tema(6))}
MAPAS.forEach((m,i)=>{const b=document.createElement('button');b.innerHTML=`<i>${['❄️','🏜️','🌲','🏙️','🌌','🌎','🏖️','🌋'][i]}</i>${m[0]}`;b.onclick=()=>monta(i);$('mapas').append(b)});
const liso=(c,o)=>new T.MeshStandardMaterial(Object.assign({color:c,roughness:.45,metalness:.1,envMapIntensity:.6},o));
function redondo(w,a,d,r,tx=0,tz=0){const g=new T.BoxGeometry(w,a,d,12,12,12),p=g.attributes.position,n=g.attributes.normal,v=new T.Vector3(),c=new T.Vector3(),m=new T.Vector3(w/2-r,a/2-r,d/2-r),mi=m.clone().negate();
 for(let i=0;i<p.count;i++){v.fromBufferAttribute(p,i);c.copy(v).clamp(mi,m);v.sub(c).normalize();n.setXYZ(i,v.x,v.y,v.z);c.addScaledVector(v,r);const u=c.y/a+.5;p.setXYZ(i,c.x*(1-tx*u),c.y,c.z*(1-tz*u))}return g}
function lata(cor,janelas){const[c,g]=tela(128,128);g.fillStyle=cor;g.fillRect(0,0,128,128);g.lineJoin='round';g.lineWidth=14;
 for(const[x,y,w,a]of janelas){g.fillStyle=g.strokeStyle='#14233a';g.strokeRect(x,y,w,a);g.fillRect(x,y,w,a);g.fillStyle='#7ea3c6';g.fillRect(x+3,y+3,w*.35,6)}
 
 return liso('#ffffff',{map:tex(c),roughness:.35})}
const facho=new T.MeshBasicMaterial({color:'#ffdf9a',transparent:true,opacity:.13,blending:T.AdditiveBlending,depthWrite:false,side:T.DoubleSide});
const tubo=(l,r)=>new T.CylinderGeometry(r,r,l,8),bola3=(r,x,y,z)=>new T.SphereGeometry(r,14,10).scale(x,y,z);
function faz({cor,esc,roda=1,aero,alt=1}){const topo=1.17+1.1*alt;const g=new T.Group(),rodas=[],tinta=liso(cor,{roughness:.32}),preto=liso('#141a22'),prata=liso('#c9d3dd',{metalness:.7,roughness:.3}),branco=liso('#ffffff',{roughness:.9});
 const p=(geo,m,x,y,z,pai=g)=>{const o=new T.Mesh(geo,m);o.position.set(x,y,z);o.castShadow=true;pai.add(o);return o};
 const lisa=lata(cor,[]),lado=lata(cor,[[16,30,40,40],[72,30,40,40]]),frente=lata(cor,[[22,28,84,42]]);
 p(redondo(2.3,.95,4.1,.45),Array(6).fill(lisa),0,.98,0);
 p(redondo(2.14,1.1*alt,2.6,.45*alt,.14,.2),[lado,lado,tinta,tinta,frente,frente],0,1.17+.55*alt,-.45);
 const pneu=new T.TorusGeometry(.38,.2,10,22).rotateY(Math.PI/2),arcoR=new T.TorusGeometry(.66,.15,10,24,Math.PI).rotateY(Math.PI/2);
 for(const z of[1.35,-1.35])for(const x of[-1.12,1.12]){const w=new T.Group(),q=Math.sign(x);w.position.set(x,.58*roda,z);w.scale.setScalar(roda);const t=p(pneu,preto,0,0,0,w);p(bola3(.28,.5,1,1),prata,q*.14,0,0,t);p(new T.BoxGeometry(.05,.38,.08),preto,q*.29,0,0,t);g.add(w);rodas.push(w);p(arcoR,tinta,x,.58*roda,z).scale.setScalar(roda)}
 for(const z of[2.02,-2.02])p(redondo(2.36,.36,.42,.17),preto,0,.68,z);
 const luzes=[-1,1].map(q=>p(redondo(.3,.36,.16,.07),liso('#8a1220',{emissive:'#300408'}),q*.82,1.07,-2.04));
 for(const q of[-1,1]){p(bola3(.21,1,1,.5),liso('#fff6c8',{emissive:'#8a7a30'}),q*.72,1.08,2.02);p(redondo(.26,.22,.18,.08),tinta,q*1.16,1.55,.72);
  if(esc)p(tubo(3.1,.06).rotateX(Math.PI/2),prata,q*.36,topo+.15,-.5);g.add(new T.Mesh(new T.ConeGeometry(1.2,11,12,1,true).rotateX(-Math.PI/2).translate(q*.7,1,7.6),facho))}
 p(redondo(.76,.24,.08,.03),branco,0,1.07,-2.08);
 if(esc)for(const z of[-1.1,.2])p(tubo(1.8,.05).rotateZ(Math.PI/2),preto,0,topo+.06,z);
 if(esc)for(let z=-1.9;z<1;z+=.38)p(tubo(.72,.045).rotateZ(Math.PI/2),prata,0,topo+.15,z);
 p(tubo(.9,.015),preto,-.8,topo+.33,-1.1);
 const bandeira=esc&&p(new T.PlaneGeometry(.42,.5).translate(0,-.25,0),liso('#e0121f',{side:T.DoubleSide}),0,topo+.13,-2.06);
 for(let n=0;n<14;n++)p(bola3(.08+Math.random()*.08,1.4,.5,1.4),branco,Math.random()*1.4-.7,topo,Math.random()*1.7-1.35).userData.neve=1;
 for(let n=0;n<10;n++)p(bola3(.05+Math.random()*.05,1.5,.7,1),branco,Math.random()*2-1,.87,-2.06).userData.neve=1;
 if(aero){p(redondo(2.3,.12,.5,.05),tinta,0,1.85,-1.95);for(const q of[-.8,.8])p(redondo(.1,.45,.2,.04),preto,q,1.6,-1.95)}
 <!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Rally 3D</title>
<meta name="claude:search" content="Jogo 3D de corrida de rally com vários mapas: neve, deserto, floresta, cidade, noite estrelada, volta ao mundo, praia e vulcão. O jogador escolhe entre cinco carros com poderes especiais e disputa contra três rivais com toque ou teclado.">
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,600;1,800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--tinta:#10263f;--neve:#f3f8fc;--laranja:#ff7a12}
html,body{margin:0;height:100%;overflow:hidden;background:var(--tinta)}
body{font:600 18px 'Barlow Condensed',sans-serif;color:var(--neve);user-select:none;-webkit-user-select:none}
button{font:inherit;color:inherit;cursor:pointer}[hidden]{display:none!important}
canvas{position:fixed;inset:0;touch-action:none;filter:saturate(1.2) contrast(1.08) sepia(.08)}
#blur{position:fixed;inset:0;pointer-events:none;opacity:0;backdrop-filter:blur(5px);-webkit-backdrop-filter:blur(5px);mask-image:radial-gradient(ellipse at 50% 60%,#0000 35%,#000 85%);-webkit-mask-image:radial-gradient(ellipse at 50% 60%,#0000 35%,#000 85%)}
.hud{position:fixed;left:12px;right:12px;top:calc(env(safe-area-inset-top,0px) + 8px);display:flex;justify-content:space-between;font-size:28px;font-style:italic;font-weight:800;text-shadow:0 2px 4px #000;font-variant-numeric:tabular-nums}
#nota{position:fixed;top:calc(env(safe-area-inset-top,0px) + 54px);left:50%;transform:translateX(-50%);background:var(--tinta);padding:4px 16px;border-radius:99px;font-size:22px;white-space:nowrap}
.ctl{position:fixed;bottom:calc(env(safe-area-inset-bottom,0px) + 14px);display:flex;gap:8px}
.ctl button{width:70px;height:70px;border-radius:50%;border:3px solid var(--tinta);background:#f3f8fccc;color:var(--tinta);font-size:24px;font-weight:800;touch-action:none}
.ctl #poder{background:#ffd23f}.ctl button.on{background:var(--laranja)}
.menu .hud,.menu .ctl,.menu #nota{display:none}
#menu{position:fixed;inset:0;display:flex;flex-direction:column;justify-content:space-between;align-items:center}
h1{margin:calc(env(safe-area-inset-top,0px) + 14px) 0 0;font-size:54px;line-height:1;font-style:italic;font-weight:800;text-shadow:0 3px 0 var(--tinta),0 0 16px #000a}
.painel{box-sizing:border-box;width:min(480px,100%);max-height:66%;overflow-y:auto;background:#10263fee;border-radius:24px 24px 0 0;padding:12px 12px calc(env(safe-area-inset-bottom,0px) + 12px);display:flex;flex-direction:column;gap:10px;text-align:center}
.painel>*{flex:none}
#abas{display:flex;background:#0006;border-radius:99px;padding:4px}
#abas button{flex:1;border:0;background:none;border-radius:99px;padding:5px;font-size:20px}
#abas .on{background:var(--laranja);color:var(--tinta)}
#carros,#mapas{display:grid;grid-template-columns:repeat(5,1fr);gap:6px}
#mapas{grid-template-columns:repeat(4,1fr)}
#carros button,#mapas button{border:2px solid transparent;background:#ffffff14;border-radius:14px;padding:8px 2px;font-size:15px;line-height:1.1}
#carros button.on,#mapas button.on{border-color:var(--laranja);background:#ff7a1240}
#carros i{display:block;width:34px;height:20px;margin:0 auto 5px;border-radius:14px 14px 5px 5px;border-bottom:4px solid #000a}
#mapas i{display:block;font-style:normal;font-size:26px}
#ficha strong{font-size:26px;font-style:italic;color:#ffb066}
p{margin:0}
.st{display:grid;grid-template-columns:auto 1fr;gap:4px 8px;align-items:center;text-align:left;margin-top:6px;font-size:15px}
.st i{height:8px;background:#ffffff22;border-radius:9px}.st b{display:block;height:100%;background:var(--laranja);border-radius:9px}
#go{border:0;border-radius:99px;background:var(--laranja);color:var(--tinta);font-size:30px;font-style:italic;font-weight:800;padding:8px}
</style>
</head>
<body class="menu">
<div id="blur"></div>
<div class="hud"><span id="tempo">0.00</span><span id="prog">0%</span><span id="vel">0 km/h</span></div>
<div id="nota" hidden></div>
<div class="ctl" style="left:14px"><button data-k="l" aria-label="Esquerda">◀</button><button data-k="r" aria-label="Direita">▶</button></div>
<div class="ctl" style="right:14px"><button data-k="p" id="poder" aria-label="Poder">★</button><button data-k="b">Freio</button></div>
<div id="menu">
<h1 id="titulo">Rally 3D</h1>
<div class="painel">
<div id="abas"><button class="on">Carro</button><button>Mapa</button></div>
<div id="secCarro"><div id="carros"></div><div id="ficha"></div></div>
<div id="mapas" hidden></div>
<p id="info"></p>
<button id="go">Largar</button>
<p style="font-size:15px;opacity:.8">★ ou seta para cima usa o poder do carro</p>
</div>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=id=>document.getElementById(id),T=window.THREE;
let ren;try{ren=new T.WebGLRenderer({antialias:true})}catch(e){$('info').textContent='Não foi possível abrir o 3D. Recarregue a página ou tente outro navegador.';$('go').hidden=true;throw e}
document.body.prepend(ren.domElement);ren.setPixelRatio(Math.min(devicePixelRatio,1.5));ren.shadowMap.enabled=true;ren.shadowMap.type=T.PCFSoftShadowMap;
const scene=new T.Scene(),cam=new T.PerspectiveCamera(65,1,.5,900);
const tela=(w,a)=>{const c=document.createElement('canvas');c.width=w;c.height=a;return[c,c.getContext('2d')]};
const tex=c=>{const m=new T.CanvasTexture(c);m.wrapS=m.wrapT=T.RepeatWrapping;m.anisotropy=4;return m};
const hemi=new T.HemisphereLight('#cfe0ff','#7f8fb8',.4),sol=new T.DirectionalLight('#fff',1),farol=new T.SpotLight('#ffedb8',0,70,.6,.6),pm=new T.PMREMGenerator(ren);
sol.castShadow=true;sol.shadow.mapSize.set(1024,1024);sol.shadow.bias=-.001;sol.shadow.normalBias=.05;Object.assign(sol.shadow.camera,{left:-45,right:45,top:45,bottom:-45,far:160});
scene.fog=new T.Fog('#fff',80,340);scene.add(hemi,sol,sol.target,farol,farol.target);
function textura(base,rgb,sulco,linhas){const[c,g]=tela(256,256);g.fillStyle=base;g.fillRect(0,0,256,256);
 for(const n of[32,8,2])for(let a=0;a<256;a+=n)for(let b=0;b<256;b+=n){g.fillStyle=`rgba(${rgb},${Math.random()*.15})`;g.fillRect(a,b,n,n)}
 if(sulco)for(const u of[62,166]){g.fillStyle=sulco;g.fillRect(u,0,30,256);g.strokeStyle='#0003';g.lineWidth=6;for(let v=0;v<256;v+=16){g.beginPath();g.moveTo(u,v);g.lineTo(u+15,v+8);g.lineTo(u+30,v);g.stroke()}}
 if(linhas){g.fillStyle='#fff';g.fillRect(126,0,5,130);g.fillRect(10,0,4,256);g.fillRect(242,0,4,256)}
 return c}
function ceuDe(t){const[c,g]=tela(1024,512),gr=g.createLinearGradient(0,0,0,512);[0,.36,.49,.53].forEach((p,i)=>gr.addColorStop(p,t.ceu[i]));g.fillStyle=gr;g.fillRect(0,0,1024,512);
 if(t.estrelas){g.fillStyle='#fff';for(let i=0;i<1400;i++){const q=Math.random()**4*2+.6;g.fillRect(Math.random()*1024,Math.random()*250,q,q)}g.beginPath();g.arc(800,198,14,0,7);g.fill()}
 if(t.serra)for(let i=0;i<14;i++){const m=i*78,a=28+i*37%31;[1,.4].forEach((e,n)=>{if(!t.serra[n])return;g.fillStyle=t.serra[n];g.beginPath();g.moveTo(m-90*e,260-a*(1-e));g.lineTo(m,260-a);g.lineTo(m+90*e,260-a*(1-e));g.fill()})}
 const x=tex(c);x.mapping=T.EquirectangularReflectionMapping;return x}
function normais(c){const d=c.getContext('2d').getImageData(0,0,256,256).data,[n,g]=tela(256,256),o=g.createImageData(256,256),al=(a,b)=>d[((b&255)*256+(a&255))*4]/255;
 for(let b=0;b<256;b++)for(let a=0;a<256;a++){const i=(b*256+a)*4,dx=(al(a-1,b)-al(a+1,b))*3,dy=(al(a,b+1)-al(a,b-1))*3,l=Math.hypot(dx,dy,1);o.data.set([128+127*dx/l,128+127*dy/l,128+127/l,255],i)}
 g.putImageData(o,0,0);return n}
const [bc,bg]=tela(64,64),rg=bg.createRadialGradient(32,32,0,32,32,32);rg.addColorStop(0,'#fff');rg.addColorStop(1,'#fff0');bg.fillStyle=rg;bg.fillRect(0,0,64,64);const bola=tex(bc);
function size(){ren.setSize(innerWidth,innerHeight);cam.aspect=innerWidth/innerHeight;cam.fov=cam.aspect<1?75:60;cam.updateProjectionMatrix()}
addEventListener('resize',size);size();
const N=720,END=N-50,P=[];
const TEMAS={
neve:{ceu:['#5484c2','#c3b4d8','#ffd4a8','#d5e2ef'],serra:['#9d9cbd','#fff0e6'],nevoa:'#e3d2d0',sol:['#ffbe84',.95],amb:.4,chao:['#f4f8fd','110,140,185'],pista:['#e4ecf8','110,140,185','#b4c4da'],em:'#182c4a',obj:['pinoN'],dens:.7,cai:['#fff',4],po:'#fff',grip:3,lago:1},
deserto:{ceu:['#3f86c9','#9cc4e0','#ffd9a0','#e0a868'],serra:['#b5643c','#d98a55'],nevoa:'#eec99a',sol:['#fff0c8',1.15],amb:.4,chao:['#e2ad66','140,80,30'],pista:['#c98f55','110,60,20','#a87040'],obj:['cacto','pedraD','pedraD'],dens:.25,cai:['#f0c080',.6],po:'#e3b57a',grip:3.5},
floresta:{ceu:['#3b7fc4','#9fd0ee','#e4f4e8','#6a8a55'],serra:['#5c8a6a'],nevoa:'#bcd8c4',sol:['#fff3d0',.95],amb:.45,chao:['#5f9443','20,50,10'],pista:['#96704a','60,40,20','#6e4f33'],obj:['pinoV','copa','copa'],dens:.8,cai:['#d8c24a',1.2],po:'#a5855e',grip:4},
cidade:{ceu:['#6f7f99','#9aa8bc','#c9ced8','#777d88'],nevoa:'#aeb6c4',sol:['#e8ecff',.6],amb:.6,chao:['#9a9da3','50,50,60'],pista:['#4a4d55','20,20,25'],linhas:1,cidade:1,dens:0,cai:['#bcd6ff',22],po:'#9fa6b0',grip:6},
noite:{ceu:['#02030f','#0b1640','#2a3a72','#0a0f24'],serra:['#0e1430'],estrelas:1,nevoa:'#131d42',sol:['#8fa8ff',.35],amb:.25,chao:['#51648f','10,15,40'],pista:['#465274','10,15,40','#2f3856'],obj:['pinoE'],dens:.5,postes:14,farol:2,po:'#7f8fc0',grip:3.5},
praia:{ceu:['#1f7fd6','#7cc6f2','#e8f6ff','#2a9fc4'],nevoa:'#bfe6f5',sol:['#fff6d8',1.1],amb:.5,chao:['#f3d9a4','170,120,60'],pista:['#d9b879','140,100,50','#b9965c'],obj:['palma','palma','pedraP'],dens:.3,mar:1,po:'#f3d9a4',grip:3.8},
vulcao:{ceu:['#140508','#4a0f12','#e0531c','#1a0a0a'],serra:['#23100f','#ff7a1a'],nevoa:'#4a1c18',sol:['#ff9a60',.6],amb:.35,chao:['#3a2a2a','0,0,0'],pista:['#5a4a4a','10,0,0','#3a2c2c'],obj:['pedraV'],dens:.35,lava:1,cai:['#ff8a20',-2],po:'#6a5a58',grip:4}};
const MAPAS=[['Neve',['neve']],['Deserto',['deserto']],['Floresta',['floresta']],['Cidade',['cidade']],['Noite estrelada',['noite']],['Volta ao mundo',['floresta','deserto','neve','cidade','noite']],['Praia',['praia']],['Vulcão',['vulcao']]];
let mundo,zonas,qual=0,atual;
const tema=i=>TEMAS[zonas[Math.min(zonas.length-1,i*zonas.length/END|0)]],LA=i=>i>=300&&i<380&&tema(i).lago;
const ponto=(i,off,up)=>{const p=P[i];return[p.x-Math.cos(p.h)*off,p.y+up,p.z+Math.sin(p.h)*off]};
const mat=(c,o)=>new T.MeshStandardMaterial(Object.assign({color:c,flatShading:true,roughness:.85,metalness:0,envMapIntensity:.45},o));
const luz=c=>new T.MeshBasicMaterial({color:c,side:T.DoubleSide});
const gelo=mat('#8db6d4',{transparent:true,opacity:.62,roughness:.04,metalness:.5,envMapIntensity:1,side:T.DoubleSide}),agua=mat('#1e9fc4',{roughness:.12,metalness:.3,side:T.DoubleSide}),lava=luz('#ff6a10'),borda=mat('#fff',{vertexColors:true,side:T.DoubleSide});
function faixa(a,b,up,m,ok=()=>true,local){const v=[],uv=[],cor=[];
 for(let i=0;i<N-1;i++){if(!ok(i))continue;const c=new T.Color((i/2|0)%2?'#ff5a1f':'#10263f');
  for(const[j,o]of[[i,a],[i,b],[i+1,a],[i,b],[i+1,b],[i+1,a]]){const q=ponto(j,o,up);v.push(...q);cor.push(c.r,c.g,c.b);local?uv.push((o-a)/(b-a),j/2):uv.push(q[0]/14,q[2]/14)}}
 const g=new T.BufferGeometry();g.setAttribute('position',new T.Float32BufferAttribute(v,3));g.setAttribute('uv',new T.Float32BufferAttribute(uv,2));g.setAttribute('color',new T.Float32BufferAttribute(cor,3));g.computeVertexNormals();
 const me=new T.Mesh(g,m);me.receiveShadow=true;mundo.add(me)}
const cil=(a,b,a2,x,y,z)=>new T.CylinderGeometry(a,b,a2,8).translate(x,y,z),par=(g,c)=>[g,mat(c)];
const pino=(a,b)=>[par(new T.ConeGeometry(2.2,6,7).translate(0,4,0),a),par(new T.ConeGeometry(1.1,2.4,7).translate(0,6,0),b),par(cil(.35,.45,1.4,0,.6,0),'#4a3428')];
const pedra=c=>[par(new T.DodecahedronGeometry(1.4).scale(1.3,.8,1).translate(0,.6,0),c)];
function predio(a,c){const[cv,g]=tela(64,64);g.fillStyle=c;g.fillRect(0,0,64,64);for(let x=6;x<60;x+=14)for(let y=6;y<60;y+=14){g.fillStyle=Math.random()<.4?'#ffe28a':'#26344c';g.fillRect(x,y,8,9)}
 const m=tex(cv);m.repeat.set(2,a/8);return[[new T.BoxGeometry(8,a,8).translate(0,a/2,0),mat('#fff',{map:m})]]}
const E={pinoN:()=>pino('#1d4a46','#f3f8fc'),pinoV:()=>pino('#1f5c34','#2f7a40'),pinoE:()=>pino('#0f2c3a','#8fa6d0'),
copa:()=>[par(new T.IcosahedronGeometry(2.3,1).translate(0,4.2,0),'#3f8f3a'),par(cil(.3,.5,3,0,1.4,0),'#5a3d26')],
cacto:()=>[cil(.6,.7,5,0,2.5,0),cil(.35,.35,2.2,1.2,3.3,0),cil(.35,.35,1.7,-1.2,2.8,0),new T.BoxGeometry(2.4,.5,.5).translate(0,2.2,0)].map(g=>par(g,'#3d7a45')),
palma:()=>[par(cil(.25,.4,6,0,3,0),'#8a6238'),...[0,1,2].map(n=>par(new T.SphereGeometry(1,8,6).scale(3,.18,.6).rotateY(n*1.05).translate(0,6,0),'#2f9a4a'))],
pedraD:()=>pedra('#b06a3c'),pedraP:()=>pedra('#9a8f80'),pedraV:()=>pedra('#1c1212'),
poste:()=>[par(cil(.12,.15,6,0,3,0),'#39424f'),[new T.SphereGeometry(.45,10,8).translate(0,6.1,0),luz('#ffe6a0')]],
predio1:()=>predio(10,'#b5654a'),predio2:()=>predio(18,'#5d6b85'),predio3:()=>predio(28,'#8a8f99')};
function multi(geo,m,l){const me=new T.InstancedMesh(geo,m,l.length),o=new T.Object3D();l.forEach((a,j)=>{o.position.set(a[0],a[1],a[2]);o.scale.setScalar(a[3]);o.updateMatrix();me.setMatrixAt(j,o.matrix)});me.frustumCulled=false;me.castShadow=true;mundo.add(me);return me}
function ambiente(t){atual=t;t.tx=t.tx||ceuDe(t);t.env=t.env||pm.fromEquirectangular(t.tx).texture;
 scene.background=t.tx;scene.environment=t.env;scene.fog.color.set(t.nevoa);sol.color.set(t.sol[0]);sol.intensity=t.sol[1];hemi.intensity=t.amb;farol.intensity=t.farol||0;
 nuvens[0].visible=!!t.cai;if(t.cai)nuvens[0].material.color.set(t.cai[0]);nuvens[1].material.color.set(t.po);
 for(const c of frota)c.g.traverse(o=>{if(o.userData.neve)o.visible=!!t.lago})}
function monta(i){qual=i;zonas=MAPAS[i][1];
 if(mundo){scene.remove(mundo);mundo.traverse(o=>o.geometry&&o.geometry.dispose())}mundo=new T.Group();scene.add(mundo);
 let semente=123456+i*977,h=0,k=0,resta=0,x=0,z=0;const rnd=()=>(semente=semente*16807%2147483647)/2147483647;P.length=0;
 for(let j=0;j<N;j++){
  if(j>20&&j<END-10){if(resta--<=0){resta=12+rnd()*22|0;const q=rnd();k=q<.25?0:(rnd()<.5?-1:1)*(q<.7?.025:.055);if(Math.abs(h)>.9)k=-Math.sign(h)*(Math.abs(k)||.025)}if(Math.abs(h+k)>1.35)k=0}else k=0;
  h+=k;P.push({x,z,h,k,y:Math.min(1,j/40)*Math.min(1,Math.max(0,(Math.abs(j-340)-45)/30))*(4*Math.sin(j*.035)+2*Math.sin(j*.083))});x+=Math.sin(h)*4;z+=Math.cos(h)*4}
 for(const nome of zonas){const t=TEMAS[nome],ok=j=>tema(j)===t,seco=j=>ok(j)&&!LA(j);
  if(!t.mats){const a=textura(...t.chao),b=textura(...t.pista,...(t.pista.length<3?[0]:[]),t.linhas),tb=tex(b),em={emissive:t.em||'#000',side:T.DoubleSide};
   t.mats=[mat('#fff',Object.assign({map:tex(a),normalMap:tex(normais(a))},em)),mat('#fff',Object.assign({map:tb,normalMap:tex(normais(b))},t.lago?{roughnessMap:tb}:{},em))]}
  const[chao,pista]=t.mats;faixa(-60,-10,-.12,chao,ok);faixa(10,60,-.12,t.mar?agua:chao,ok);faixa(-10,10,-.12,chao,seco);faixa(-6,6,.02,pista,seco,true);
  if(t.lava)for(const q of[-1,1])faixa(q*10.5,q*14,-.06,lava,ok)}
 faixa(-10,10,0,gelo,LA);for(const q of[-1,1])faixa(q*6,q*6.7,.08,borda);
 const g={},sombra=[],poe=(n,j,off,esc,sb)=>{const q=ponto(j,off,0),min=Math.min(Math.abs(off)-.5,12)**2;if(P.every(p=>(p.x-q[0])**2+(p.z-q[2])**2>min)){(g[n]=g[n]||[]).push([...q,esc]);if(sb)sombra.push([...q,esc])}};
 for(let j=0;j<N;j++){const t=tema(j);for(const q of[-1,1]){
  if(t.cidade&&j%3===0)poe('predio'+(1+rnd()*3|0),j,q*19,1);
  if((t.cidade&&j%8===0)||(t.postes&&j%t.postes===0))poe('poste',j,q*9.8,1);
  if(rnd()<t.dens&&!(t.mar&&q>0))poe(t.obj[rnd()*t.obj.length|0],j,q*(t.lava?16:11)+q*rnd()*24,.7+rnd()*.9,true)}}
 for(const n in g)for(const[geo,m]of E[n]())multi(geo,m,g[n]);
 if(sombra.length){const me=multi(new T.PlaneGeometry(7,7).rotateX(-Math.PI/2).translate(0,-.05,0),new T.MeshBasicMaterial({map:bola,color:'#101c38',transparent:true,opacity:.5,depthWrite:false}),sombra);me.castShadow=false}
 for(const q of[-1,1,0]){const m=new T.Mesh(q?new T.BoxGeometry(.6,6,.6):new T.BoxGeometry(14.6,1.4,.6),mat(q?'#ff5a1f':'#10263f'));m.position.set(...ponto(END,q*7,q?3:6));m.rotation.y=P[END].h;mundo.add(m)}
 [...$('mapas').children].forEach((b,j)=>b.classList.toggle('on',j===i));$('titulo').textContent='Rally 3D';$('go').textContent='Largar';$('info').textContent=MAPAS[i][0];
 reset();ambiente(tema(6))}
MAPAS.forEach((m,i)=>{const b=document.createElement('button');b.innerHTML=`<i>${['❄️','🏜️','🌲','🏙️','🌌','🌎','🏖️','🌋'][i]}</i>${m[0]}`;b.onclick=()=>monta(i);$('mapas').append(b)});
const liso=(c,o)=>new T.MeshStandardMaterial(Object.assign({color:c,roughness:.45,metalness:.1,envMapIntensity:.6},o));
function redondo(w,a,d,r,tx=0,tz=0){const g=new T.BoxGeometry(w,a,d,12,12,12),p=g.attributes.position,n=g.attributes.normal,v=new T.Vector3(),c=new T.Vector3(),m=new T.Vector3(w/2-r,a/2-r,d/2-r),mi=m.clone().negate();
 for(let i=0;i<p.count;i++){v.fromBufferAttribute(p,i);c.copy(v).clamp(mi,m);v.sub(c).normalize();n.setXYZ(i,v.x,v.y,v.z);c.addScaledVector(v,r);const u=c.y/a+.5;p.setXYZ(i,c.x*(1-tx*u),c.y,c.z*(1-tz*u))}return g}
function lata(cor,janelas){const[c,g]=tela(128,128);g.fillStyle=cor;g.fillRect(0,0,128,128);g.lineJoin='round';g.lineWidth=14;
 for(const[x,y,w,a]of janelas){g.fillStyle=g.strokeStyle='#14233a';g.strokeRect(x,y,w,a);g.fillRect(x,y,w,a);g.fillStyle='#7ea3c6';g.fillRect(x+3,y+3,w*.35,6)}
 
 return liso('#ffffff',{map:tex(c),roughness:.35})}
const facho=new T.MeshBasicMaterial({color:'#ffdf9a',transparent:true,opacity:.13,blending:T.AdditiveBlending,depthWrite:false,side:T.DoubleSide});
const tubo=(l,r)=>new T.CylinderGeometry(r,r,l,8),bola3=(r,x,y,z)=>new T.SphereGeometry(r,14,10).scale(x,y,z);
function faz({cor,esc,roda=1,aero,alt=1}){const topo=1.17+1.1*alt;const g=new T.Group(),rodas=[],tinta=liso(cor,{roughness:.32}),preto=liso('#141a22'),prata=liso('#c9d3dd',{metalness:.7,roughness:.3}),branco=liso('#ffffff',{roughness:.9});
 const p=(geo,m,x,y,z,pai=g)=>{const o=new T.Mesh(geo,m);o.position.set(x,y,z);o.castShadow=true;pai.add(o);return o};
 const lisa=lata(cor,[]),lado=lata(cor,[[16,30,40,40],[72,30,40,40]]),frente=lata(cor,[[22,28,84,42]]);
 p(redondo(2.3,.95,4.1,.45),Array(6).fill(lisa),0,.98,0);
 p(redondo(2.14,1.1*alt,2.6,.45*alt,.14,.2),[lado,lado,tinta,tinta,frente,frente],0,1.17+.55*alt,-.45);
 const pneu=new T.TorusGeometry(.38,.2,10,22).rotateY(Math.PI/2),arcoR=new T.TorusGeometry(.66,.15,10,24,Math.PI).rotateY(Math.PI/2);
 for(const z of[1.35,-1.35])for(const x of[-1.12,1.12]){const w=new T.Group(),q=Math.sign(x);w.position.set(x,.58*roda,z);w.scale.setScalar(roda);const t=p(pneu,preto,0,0,0,w);p(bola3(.28,.5,1,1),prata,q*.14,0,0,t);p(new T.BoxGeometry(.05,.38,.08),preto,q*.29,0,0,t);g.add(w);rodas.push(w);p(arcoR,tinta,x,.58*roda,z).scale.setScalar(roda)}
 for(const z of[2.02,-2.02])p(redondo(2.36,.36,.42,.17),preto,0,.68,z);
 const luzes=[-1,1].map(q=>p(redondo(.3,.36,.16,.07),liso('#8a1220',{emissive:'#300408'}),q*.82,1.07,-2.04));
 for(const q of[-1,1]){p(bola3(.21,1,1,.5),liso('#fff6c8',{emissive:'#8a7a30'}),q*.72,1.08,2.02);p(redondo(.26,.22,.18,.08),tinta,q*1.16,1.55,.72);
  if(esc)p(tubo(3.1,.06).rotateX(Math.PI/2),prata,q*.36,topo+.15,-.5);g.add(new T.Mesh(new T.ConeGeometry(1.2,11,12,1,true).rotateX(-Math.PI/2).translate(q*.7,1,7.6),facho))}
 p(redondo(.76,.24,.08,.03),branco,0,1.07,-2.08);
 if(esc)for(const z of[-1.1,.2])p(tubo(1.8,.05).rotateZ(Math.PI/2),preto,0,topo+.06,z);
 if(esc)for(let z=-1.9;z<1;z+=.38)p(tubo(.72,.045).rotateZ(Math.PI/2),prata,0,topo+.15,z);
 p(tubo(.9,.015),preto,-.8,topo+.33,-1.1);
 const bandeira=esc&&p(new T.PlaneGeometry(.42,.5).translate(0,-.25,0),liso('#e0121f',{side:T.DoubleSide}),0,topo+.13,-2.06);
 for(let n=0;n<14;n++)p(bola3(.08+Math.random()*.08,1.4,.5,1.4),branco,Math.random()*1.4-.7,topo,Math.random()*1.7-1.35).userData.neve=1;
 for(let n=0;n<10;n++)p(bola3(.05+Math.random()*.05,1.5,.7,1),branco,Math.random()*2-1,.87,-2.06).userData.neve=1;
 if(aero){p(redondo(2.3,.12,.5,.05),tinta,0,1.85,-1.95);for(const q of[-.8,.8])p(redondo(.1,.45,.2,.04),preto,q,1.6,-1.95)}
 <!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Rally 3D</title>
<meta name="claude:search" content="Jogo 3D de corrida de rally com vários mapas: neve, deserto, floresta, cidade, noite estrelada, volta ao mundo, praia e vulcão. O jogador escolhe entre cinco carros com poderes especiais e disputa contra três rivais com toque ou teclado.">
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,600;1,800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--tinta:#10263f;--neve:#f3f8fc;--laranja:#ff7a12}
html,body{margin:0;height:100%;overflow:hidden;background:var(--tinta)}
body{font:600 18px 'Barlow Condensed',sans-serif;color:var(--neve);user-select:none;-webkit-user-select:none}
button{font:inherit;color:inherit;cursor:pointer}[hidden]{display:none!important}
canvas{position:fixed;inset:0;touch-action:none;filter:saturate(1.2) contrast(1.08) sepia(.08)}
#blur{position:fixed;inset:0;pointer-events:none;opacity:0;backdrop-filter:blur(5px);-webkit-backdrop-filter:blur(5px);mask-image:radial-gradient(ellipse at 50% 60%,#0000 35%,#000 85%);-webkit-mask-image:radial-gradient(ellipse at 50% 60%,#0000 35%,#000 85%)}
.hud{position:fixed;left:12px;right:12px;top:calc(env(safe-area-inset-top,0px) + 8px);display:flex;justify-content:space-between;font-size:28px;font-style:italic;font-weight:800;text-shadow:0 2px 4px #000;font-variant-numeric:tabular-nums}
#nota{position:fixed;top:calc(env(safe-area-inset-top,0px) + 54px);left:50%;transform:translateX(-50%);background:var(--tinta);padding:4px 16px;border-radius:99px;font-size:22px;white-space:nowrap}
.ctl{position:fixed;bottom:calc(env(safe-area-inset-bottom,0px) + 14px);display:flex;gap:8px}
.ctl button{width:70px;height:70px;border-radius:50%;border:3px solid var(--tinta);background:#f3f8fccc;color:var(--tinta);font-size:24px;font-weight:800;touch-action:none}
.ctl #poder{background:#ffd23f}.ctl button.on{background:var(--laranja)}
.menu .hud,.menu .ctl,.menu #nota{display:none}
#menu{position:fixed;inset:0;display:flex;flex-direction:column;justify-content:space-between;align-items:center}
h1{margin:calc(env(safe-area-inset-top,0px) + 14px) 0 0;font-size:54px;line-height:1;font-style:italic;font-weight:800;text-shadow:0 3px 0 var(--tinta),0 0 16px #000a}
.painel{box-sizing:border-box;width:min(480px,100%);max-height:66%;overflow-y:auto;background:#10263fee;border-radius:24px 24px 0 0;padding:12px 12px calc(env(safe-area-inset-bottom,0px) + 12px);display:flex;flex-direction:column;gap:10px;text-align:center}
.painel>*{flex:none}
#abas{display:flex;background:#0006;border-radius:99px;padding:4px}
#abas button{flex:1;border:0;background:none;border-radius:99px;padding:5px;font-size:20px}
#abas .on{background:var(--laranja);color:var(--tinta)}
#carros,#mapas{display:grid;grid-template-columns:repeat(5,1fr);gap:6px}
#mapas{grid-template-columns:repeat(4,1fr)}
#carros button,#mapas button{border:2px solid transparent;background:#ffffff14;border-radius:14px;padding:8px 2px;font-size:15px;line-height:1.1}
#carros button.on,#mapas button.on{border-color:var(--laranja);background:#ff7a1240}
#carros i{display:block;width:34px;height:20px;margin:0 auto 5px;border-radius:14px 14px 5px 5px;border-bottom:4px solid #000a}
#mapas i{display:block;font-style:normal;font-size:26px}
#ficha strong{font-size:26px;font-style:italic;color:#ffb066}
p{margin:0}
.st{display:grid;grid-template-columns:auto 1fr;gap:4px 8px;align-items:center;text-align:left;margin-top:6px;font-size:15px}
.st i{height:8px;background:#ffffff22;border-radius:9px}.st b{display:block;height:100%;background:var(--laranja);border-radius:9px}
#go{border:0;border-radius:99px;background:var(--laranja);color:var(--tinta);font-size:30px;font-style:italic;font-weight:800;padding:8px}
</style>
</head>
<body class="menu">
<div id="blur"></div>
<div class="hud"><span id="tempo">0.00</span><span id="prog">0%</span><span id="vel">0 km/h</span></div>
<div id="nota" hidden></div>
<div class="ctl" style="left:14px"><button data-k="l" aria-label="Esquerda">◀</button><button data-k="r" aria-label="Direita">▶</button></div>
<div class="ctl" style="right:14px"><button data-k="p" id="poder" aria-label="Poder">★</button><button data-k="b">Freio</button></div>
<div id="menu">
<h1 id="titulo">Rally 3D</h1>
<div class="painel">
<div id="abas"><button class="on">Carro</button><button>Mapa</button></div>
<div id="secCarro"><div id="carros"></div><div id="ficha"></div></div>
<div id="mapas" hidden></div>
<p id="info"></p>
<button id="go">Largar</button>
<p style="font-size:15px;opacity:.8">★ ou seta para cima usa o poder do carro</p>
</div>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=id=>document.getElementById(id),T=window.THREE;
let ren;try{ren=new T.WebGLRenderer({antialias:true})}catch(e){$('info').textContent='Não foi possível abrir o 3D. Recarregue a página ou tente outro navegador.';$('go').hidden=true;throw e}
document.body.prepend(ren.domElement);ren.setPixelRatio(Math.min(devicePixelRatio,1.5));ren.shadowMap.enabled=true;ren.shadowMap.type=T.PCFSoftShadowMap;
const scene=new T.Scene(),cam=new T.PerspectiveCamera(65,1,.5,900);
const tela=(w,a)=>{const c=document.createElement('canvas');c.width=w;c.height=a;return[c,c.getContext('2d')]};
const tex=c=>{const m=new T.CanvasTexture(c);m.wrapS=m.wrapT=T.RepeatWrapping;m.anisotropy=4;return m};
const hemi=new T.HemisphereLight('#cfe0ff','#7f8fb8',.4),sol=new T.DirectionalLight('#fff',1),farol=new T.SpotLight('#ffedb8',0,70,.6,.6),pm=new T.PMREMGenerator(ren);
sol.castShadow=true;sol.shadow.mapSize.set(1024,1024);sol.shadow.bias=-.001;sol.shadow.normalBias=.05;Object.assign(sol.shadow.camera,{left:-45,right:45,top:45,bottom:-45,far:160});
scene.fog=new T.Fog('#fff',80,340);scene.add(hemi,sol,sol.target,farol,farol.target);
function textura(base,rgb,sulco,linhas){const[c,g]=tela(256,256);g.fillStyle=base;g.fillRect(0,0,256,256);
 for(const n of[32,8,2])for(let a=0;a<256;a+=n)for(let b=0;b<256;b+=n){g.fillStyle=`rgba(${rgb},${Math.random()*.15})`;g.fillRect(a,b,n,n)}
 if(sulco)for(const u of[62,166]){g.fillStyle=sulco;g.fillRect(u,0,30,256);g.strokeStyle='#0003';g.lineWidth=6;for(let v=0;v<256;v+=16){g.beginPath();g.moveTo(u,v);g.lineTo(u+15,v+8);g.lineTo(u+30,v);g.stroke()}}
 if(linhas){g.fillStyle='#fff';g.fillRect(126,0,5,130);g.fillRect(10,0,4,256);g.fillRect(242,0,4,256)}
 return c}
function ceuDe(t){const[c,g]=tela(1024,512),gr=g.createLinearGradient(0,0,0,512);[0,.36,.49,.53].forEach((p,i)=>gr.addColorStop(p,t.ceu[i]));g.fillStyle=gr;g.fillRect(0,0,1024,512);
 if(t.estrelas){g.fillStyle='#fff';for(let i=0;i<1400;i++){const q=Math.random()**4*2+.6;g.fillRect(Math.random()*1024,Math.random()*250,q,q)}g.beginPath();g.arc(800,198,14,0,7);g.fill()}
 if(t.serra)for(let i=0;i<14;i++){const m=i*78,a=28+i*37%31;[1,.4].forEach((e,n)=>{if(!t.serra[n])return;g.fillStyle=t.serra[n];g.beginPath();g.moveTo(m-90*e,260-a*(1-e));g.lineTo(m,260-a);g.lineTo(m+90*e,260-a*(1-e));g.fill()})}
 const x=tex(c);x.mapping=T.EquirectangularReflectionMapping;return x}
function normais(c){const d=c.getContext('2d').getImageData(0,0,256,256).data,[n,g]=tela(256,256),o=g.createImageData(256,256),al=(a,b)=>d[((b&255)*256+(a&255))*4]/255;
 for(let b=0;b<256;b++)for(let a=0;a<256;a++){const i=(b*256+a)*4,dx=(al(a-1,b)-al(a+1,b))*3,dy=(al(a,b+1)-al(a,b-1))*3,l=Math.hypot(dx,dy,1);o.data.set([128+127*dx/l,128+127*dy/l,128+127/l,255],i)}
 g.putImageData(o,0,0);return n}
const [bc,bg]=tela(64,64),rg=bg.createRadialGradient(32,32,0,32,32,32);rg.addColorStop(0,'#fff');rg.addColorStop(1,'#fff0');bg.fillStyle=rg;bg.fillRect(0,0,64,64);const bola=tex(bc);
function size(){ren.setSize(innerWidth,innerHeight);cam.aspect=innerWidth/innerHeight;cam.fov=cam.aspect<1?75:60;cam.updateProjectionMatrix()}
addEventListener('resize',size);size();
const N=720,END=N-50,P=[];
const TEMAS={
neve:{ceu:['#5484c2','#c3b4d8','#ffd4a8','#d5e2ef'],serra:['#9d9cbd','#fff0e6'],nevoa:'#e3d2d0',sol:['#ffbe84',.95],amb:.4,chao:['#f4f8fd','110,140,185'],pista:['#e4ecf8','110,140,185','#b4c4da'],em:'#182c4a',obj:['pinoN'],dens:.7,cai:['#fff',4],po:'#fff',grip:3,lago:1},
deserto:{ceu:['#3f86c9','#9cc4e0','#ffd9a0','#e0a868'],serra:['#b5643c','#d98a55'],nevoa:'#eec99a',sol:['#fff0c8',1.15],amb:.4,chao:['#e2ad66','140,80,30'],pista:['#c98f55','110,60,20','#a87040'],obj:['cacto','pedraD','pedraD'],dens:.25,cai:['#f0c080',.6],po:'#e3b57a',grip:3.5},
floresta:{ceu:['#3b7fc4','#9fd0ee','#e4f4e8','#6a8a55'],serra:['#5c8a6a'],nevoa:'#bcd8c4',sol:['#fff3d0',.95],amb:.45,chao:['#5f9443','20,50,10'],pista:['#96704a','60,40,20','#6e4f33'],obj:['pinoV','copa','copa'],dens:.8,cai:['#d8c24a',1.2],po:'#a5855e',grip:4},
cidade:{ceu:['#6f7f99','#9aa8bc','#c9ced8','#777d88'],nevoa:'#aeb6c4',sol:['#e8ecff',.6],amb:.6,chao:['#9a9da3','50,50,60'],pista:['#4a4d55','20,20,25'],linhas:1,cidade:1,dens:0,cai:['#bcd6ff',22],po:'#9fa6b0',grip:6},
noite:{ceu:['#02030f','#0b1640','#2a3a72','#0a0f24'],serra:['#0e1430'],estrelas:1,nevoa:'#131d42',sol:['#8fa8ff',.35],amb:.25,chao:['#51648f','10,15,40'],pista:['#465274','10,15,40','#2f3856'],obj:['pinoE'],dens:.5,postes:14,farol:2,po:'#7f8fc0',grip:3.5},
praia:{ceu:['#1f7fd6','#7cc6f2','#e8f6ff','#2a9fc4'],nevoa:'#bfe6f5',sol:['#fff6d8',1.1],amb:.5,chao:['#f3d9a4','170,120,60'],pista:['#d9b879','140,100,50','#b9965c'],obj:['palma','palma','pedraP'],dens:.3,mar:1,po:'#f3d9a4',grip:3.8},
vulcao:{ceu:['#140508','#4a0f12','#e0531c','#1a0a0a'],serra:['#23100f','#ff7a1a'],nevoa:'#4a1c18',sol:['#ff9a60',.6],amb:.35,chao:['#3a2a2a','0,0,0'],pista:['#5a4a4a','10,0,0','#3a2c2c'],obj:['pedraV'],dens:.35,lava:1,cai:['#ff8a20',-2],po:'#6a5a58',grip:4}};
const MAPAS=[['Neve',['neve']],['Deserto',['deserto']],['Floresta',['floresta']],['Cidade',['cidade']],['Noite estrelada',['noite']],['Volta ao mundo',['floresta','deserto','neve','cidade','noite']],['Praia',['praia']],['Vulcão',['vulcao']]];
let mundo,zonas,qual=0,atual;
const tema=i=>TEMAS[zonas[Math.min(zonas.length-1,i*zonas.length/END|0)]],LA=i=>i>=300&&i<380&&tema(i).lago;
const ponto=(i,off,up)=>{const p=P[i];return[p.x-Math.cos(p.h)*off,p.y+up,p.z+Math.sin(p.h)*off]};
const mat=(c,o)=>new T.MeshStandardMaterial(Object.assign({color:c,flatShading:true,roughness:.85,metalness:0,envMapIntensity:.45},o));
const luz=c=>new T.MeshBasicMaterial({color:c,side:T.DoubleSide});
const gelo=mat('#8db6d4',{transparent:true,opacity:.62,roughness:.04,metalness:.5,envMapIntensity:1,side:T.DoubleSide}),agua=mat('#1e9fc4',{roughness:.12,metalness:.3,side:T.DoubleSide}),lava=luz('#ff6a10'),borda=mat('#fff',{vertexColors:true,side:T.DoubleSide});
function faixa(a,b,up,m,ok=()=>true,local){const v=[],uv=[],cor=[];
 for(let i=0;i<N-1;i++){if(!ok(i))continue;const c=new T.Color((i/2|0)%2?'#ff5a1f':'#10263f');
  for(const[j,o]of[[i,a],[i,b],[i+1,a],[i,b],[i+1,b],[i+1,a]]){const q=ponto(j,o,up);v.push(...q);cor.push(c.r,c.g,c.b);local?uv.push((o-a)/(b-a),j/2):uv.push(q[0]/14,q[2]/14)}}
 const g=new T.BufferGeometry();g.setAttribute('position',new T.Float32BufferAttribute(v,3));g.setAttribute('uv',new T.Float32BufferAttribute(uv,2));g.setAttribute('color',new T.Float32BufferAttribute(cor,3));g.computeVertexNormals();
 const me=new T.Mesh(g,m);me.receiveShadow=true;mundo.add(me)}
const cil=(a,b,a2,x,y,z)=>new T.CylinderGeometry(a,b,a2,8).translate(x,y,z),par=(g,c)=>[g,mat(c)];
const pino=(a,b)=>[par(new T.ConeGeometry(2.2,6,7).translate(0,4,0),a),par(new T.ConeGeometry(1.1,2.4,7).translate(0,6,0),b),par(cil(.35,.45,1.4,0,.6,0),'#4a3428')];
const pedra=c=>[par(new T.DodecahedronGeometry(1.4).scale(1.3,.8,1).translate(0,.6,0),c)];
function predio(a,c){const[cv,g]=tela(64,64);g.fillStyle=c;g.fillRect(0,0,64,64);for(let x=6;x<60;x+=14)for(let y=6;y<60;y+=14){g.fillStyle=Math.random()<.4?'#ffe28a':'#26344c';g.fillRect(x,y,8,9)}
 const m=tex(cv);m.repeat.set(2,a/8);return[[new T.BoxGeometry(8,a,8).translate(0,a/2,0),mat('#fff',{map:m})]]}
const E={pinoN:()=>pino('#1d4a46','#f3f8fc'),pinoV:()=>pino('#1f5c34','#2f7a40'),pinoE:()=>pino('#0f2c3a','#8fa6d0'),
copa:()=>[par(new T.IcosahedronGeometry(2.3,1).translate(0,4.2,0),'#3f8f3a'),par(cil(.3,.5,3,0,1.4,0),'#5a3d26')],
cacto:()=>[cil(.6,.7,5,0,2.5,0),cil(.35,.35,2.2,1.2,3.3,0),cil(.35,.35,1.7,-1.2,2.8,0),new T.BoxGeometry(2.4,.5,.5).translate(0,2.2,0)].map(g=>par(g,'#3d7a45')),
palma:()=>[par(cil(.25,.4,6,0,3,0),'#8a6238'),...[0,1,2].map(n=>par(new T.SphereGeometry(1,8,6).scale(3,.18,.6).rotateY(n*1.05).translate(0,6,0),'#2f9a4a'))],
pedraD:()=>pedra('#b06a3c'),pedraP:()=>pedra('#9a8f80'),pedraV:()=>pedra('#1c1212'),
poste:()=>[par(cil(.12,.15,6,0,3,0),'#39424f'),[new T.SphereGeometry(.45,10,8).translate(0,6.1,0),luz('#ffe6a0')]],
predio1:()=>predio(10,'#b5654a'),predio2:()=>predio(18,'#5d6b85'),predio3:()=>predio(28,'#8a8f99')};
function multi(geo,m,l){const me=new T.InstancedMesh(geo,m,l.length),o=new T.Object3D();l.forEach((a,j)=>{o.position.set(a[0],a[1],a[2]);o.scale.setScalar(a[3]);o.updateMatrix();me.setMatrixAt(j,o.matrix)});me.frustumCulled=false;me.castShadow=true;mundo.add(me);return me}
function ambiente(t){atual=t;t.tx=t.tx||ceuDe(t);t.env=t.env||pm.fromEquirectangular(t.tx).texture;
 scene.background=t.tx;scene.environment=t.env;scene.fog.color.set(t.nevoa);sol.color.set(t.sol[0]);sol.intensity=t.sol[1];hemi.intensity=t.amb;farol.intensity=t.farol||0;
 nuvens[0].visible=!!t.cai;if(t.cai)nuvens[0].material.color.set(t.cai[0]);nuvens[1].material.color.set(t.po);
 for(const c of frota)c.g.traverse(o=>{if(o.userData.neve)o.visible=!!t.lago})}
function monta(i){qual=i;zonas=MAPAS[i][1];
 if(mundo){scene.remove(mundo);mundo.traverse(o=>o.geometry&&o.geometry.dispose())}mundo=new T.Group();scene.add(mundo);
 let semente=123456+i*977,h=0,k=0,resta=0,x=0,z=0;const rnd=()=>(semente=semente*16807%2147483647)/2147483647;P.length=0;
 for(let j=0;j<N;j++){
  if(j>20&&j<END-10){if(resta--<=0){resta=12+rnd()*22|0;const q=rnd();k=q<.25?0:(rnd()<.5?-1:1)*(q<.7?.025:.055);if(Math.abs(h)>.9)k=-Math.sign(h)*(Math.abs(k)||.025)}if(Math.abs(h+k)>1.35)k=0}else k=0;
  h+=k;P.push({x,z,h,k,y:Math.min(1,j/40)*Math.min(1,Math.max(0,(Math.abs(j-340)-45)/30))*(4*Math.sin(j*.035)+2*Math.sin(j*.083))});x+=Math.sin(h)*4;z+=Math.cos(h)*4}
 for(const nome of zonas){const t=TEMAS[nome],ok=j=>tema(j)===t,seco=j=>ok(j)&&!LA(j);
  if(!t.mats){const a=textura(...t.chao),b=textura(...t.pista,...(t.pista.length<3?[0]:[]),t.linhas),tb=tex(b),em={emissive:t.em||'#000',side:T.DoubleSide};
   t.mats=[mat('#fff',Object.assign({map:tex(a),normalMap:tex(normais(a))},em)),mat('#fff',Object.assign({map:tb,normalMap:tex(normais(b))},t.lago?{roughnessMap:tb}:{},em))]}
  const[chao,pista]=t.mats;faixa(-60,-10,-.12,chao,ok);faixa(10,60,-.12,t.mar?agua:chao,ok);faixa(-10,10,-.12,chao,seco);faixa(-6,6,.02,pista,seco,true);
  if(t.lava)for(const q of[-1,1])faixa(q*10.5,q*14,-.06,lava,ok)}
 faixa(-10,10,0,gelo,LA);for(const q of[-1,1])faixa(q*6,q*6.7,.08,borda);
 const g={},sombra=[],poe=(n,j,off,esc,sb)=>{const q=ponto(j,off,0),min=Math.min(Math.abs(off)-.5,12)**2;if(P.every(p=>(p.x-q[0])**2+(p.z-q[2])**2>min)){(g[n]=g[n]||[]).push([...q,esc]);if(sb)sombra.push([...q,esc])}};
 for(let j=0;j<N;j++){const t=tema(j);for(const q of[-1,1]){
  if(t.cidade&&j%3===0)poe('predio'+(1+rnd()*3|0),j,q*19,1);
  if((t.cidade&&j%8===0)||(t.postes&&j%t.postes===0))poe('poste',j,q*9.8,1);
  if(rnd()<t.dens&&!(t.mar&&q>0))poe(t.obj[rnd()*t.obj.length|0],j,q*(t.lava?16:11)+q*rnd()*24,.7+rnd()*.9,true)}}
 for(const n in g)for(const[geo,m]of E[n]())multi(geo,m,g[n]);
 if(sombra.length){const me=multi(new T.PlaneGeometry(7,7).rotateX(-Math.PI/2).translate(0,-.05,0),new T.MeshBasicMaterial({map:bola,color:'#101c38',transparent:true,opacity:.5,depthWrite:false}),sombra);me.castShadow=false}
 for(const q of[-1,1,0]){const m=new T.Mesh(q?new T.BoxGeometry(.6,6,.6):new T.BoxGeometry(14.6,1.4,.6),mat(q?'#ff5a1f':'#10263f'));m.position.set(...ponto(END,q*7,q?3:6));m.rotation.y=P[END].h;mundo.add(m)}
 [...$('mapas').children].forEach((b,j)=>b.classList.toggle('on',j===i));$('titulo').textContent='Rally 3D';$('go').textContent='Largar';$('info').textContent=MAPAS[i][0];
 reset();ambiente(tema(6))}
MAPAS.forEach((m,i)=>{const b=document.createElement('button');b.innerHTML=`<i>${['❄️','🏜️','🌲','🏙️','🌌','🌎','🏖️','🌋'][i]}</i>${m[0]}`;b.onclick=()=>monta(i);$('mapas').append(b)});
const liso=(c,o)=>new T.MeshStandardMaterial(Object.assign({color:c,roughness:.45,metalness:.1,envMapIntensity:.6},o));
function redondo(w,a,d,r,tx=0,tz=0){const g=new T.BoxGeometry(w,a,d,12,12,12),p=g.attributes.position,n=g.attributes.normal,v=new T.Vector3(),c=new T.Vector3(),m=new T.Vector3(w/2-r,a/2-r,d/2-r),mi=m.clone().negate();
 for(let i=0;i<p.count;i++){v.fromBufferAttribute(p,i);c.copy(v).clamp(mi,m);v.sub(c).normalize();n.setXYZ(i,v.x,v.y,v.z);c.addScaledVector(v,r);const u=c.y/a+.5;p.setXYZ(i,c.x*(1-tx*u),c.y,c.z*(1-tz*u))}return g}
function lata(cor,janelas){const[c,g]=tela(128,128);g.fillStyle=cor;g.fillRect(0,0,128,128);g.lineJoin='round';g.lineWidth=14;
 for(const[x,y,w,a]of janelas){g.fillStyle=g.strokeStyle='#14233a';g.strokeRect(x,y,w,a);g.fillRect(x,y,w,a);g.fillStyle='#7ea3c6';g.fillRect(x+3,y+3,w*.35,6)}
 
 return liso('#ffffff',{map:tex(c),roughness:.35})}
const facho=new T.MeshBasicMaterial({color:'#ffdf9a',transparent:true,opacity:.13,blending:T.AdditiveBlending,depthWrite:false,side:T.DoubleSide});
const tubo=(l,r)=>new T.CylinderGeometry(r,r,l,8),bola3=(r,x,y,z)=>new T.SphereGeometry(r,14,10).scale(x,y,z);
function faz({cor,esc,roda=1,aero,alt=1}){const topo=1.17+1.1*alt;const g=new T.Group(),rodas=[],tinta=liso(cor,{roughness:.32}),preto=liso('#141a22'),prata=liso('#c9d3dd',{metalness:.7,roughness:.3}),branco=liso('#ffffff',{roughness:.9});
 const p=(geo,m,x,y,z,pai=g)=>{const o=new T.Mesh(geo,m);o.position.set(x,y,z);o.castShadow=true;pai.add(o);return o};
 const lisa=lata(cor,[]),lado=lata(cor,[[16,30,40,40],[72,30,40,40]]),frente=lata(cor,[[22,28,84,42]]);
 p(redondo(2.3,.95,4.1,.45),Array(6).fill(lisa),0,.98,0);
 p(redondo(2.14,1.1*alt,2.6,.45*alt,.14,.2),[lado,lado,tinta,tinta,frente,frente],0,1.17+.55*alt,-.45);
 const pneu=new T.TorusGeometry(.38,.2,10,22).rotateY(Math.PI/2),arcoR=new T.TorusGeometry(.66,.15,10,24,Math.PI).rotateY(Math.PI/2);
 for(const z of[1.35,-1.35])for(const x of[-1.12,1.12]){const w=new T.Group(),q=Math.sign(x);w.position.set(x,.58*roda,z);w.scale.setScalar(roda);const t=p(pneu,preto,0,0,0,w);p(bola3(.28,.5,1,1),prata,q*.14,0,0,t);p(new T.BoxGeometry(.05,.38,.08),preto,q*.29,0,0,t);g.add(w);rodas.push(w);p(arcoR,tinta,x,.58*roda,z).scale.setScalar(roda)}
 for(const z of[2.02,-2.02])p(redondo(2.36,.36,.42,.17),preto,0,.68,z);
 const luzes=[-1,1].map(q=>p(redondo(.3,.36,.16,.07),liso('#8a1220',{emissive:'#300408'}),q*.82,1.07,-2.04));
 for(const q of[-1,1]){p(bola3(.21,1,1,.5),liso('#fff6c8',{emissive:'#8a7a30'}),q*.72,1.08,2.02);p(redondo(.26,.22,.18,.08),tinta,q*1.16,1.55,.72);
  if(esc)p(tubo(3.1,.06).rotateX(Math.PI/2),prata,q*.36,topo+.15,-.5);g.add(new T.Mesh(new T.ConeGeometry(1.2,11,12,1,true).rotateX(-Math.PI/2).translate(q*.7,1,7.6),facho))}
 p(redondo(.76,.24,.08,.03),branco,0,1.07,-2.08);
 if(esc)for(const z of[-1.1,.2])p(tubo(1.8,.05).rotateZ(Math.PI/2),preto,0,topo+.06,z);
 if(esc)for(let z=-1.9;z<1;z+=.38)p(tubo(.72,.045).rotateZ(Math.PI/2),prata,0,topo+.15,z);
 p(tubo(.9,.015),preto,-.8,topo+.33,-1.1);
 const bandeira=esc&&p(new T.PlaneGeometry(.42,.5).translate(0,-.25,0),liso('#e0121f',{side:T.DoubleSide}),0,topo+.13,-2.06);
 for(let n=0;n<14;n++)p(bola3(.08+Math.random()*.08,1.4,.5,1.4),branco,Math.random()*1.4-.7,topo,Math.random()*1.7-1.35).userData.neve=1;
 for(let n=0;n<10;n++)p(bola3(.05+Math.random()*.05,1.5,.7,1),branco,Math.random()*2-1,.87,-2.06).userData.neve=1;
 if(aero){p(redondo(2.3,.12,.5,.05),tinta,0,1.85,-1.95);for(const q of[-.8,.8])p(redondo(.1,.45,.2,.04),preto,q,1.6,-1.95)}
 <!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Rally 3D</title>
<meta name="claude:search" content="Jogo 3D de corrida de rally com vários mapas: neve, deserto, floresta, cidade, noite estrelada, volta ao mundo, praia e vulcão. O jogador escolhe entre cinco carros com poderes especiais e disputa contra três rivais com toque ou teclado.">
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,600;1,800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--tinta:#10263f;--neve:#f3f8fc;--laranja:#ff7a12}
html,body{margin:0;height:100%;overflow:hidden;background:var(--tinta)}
body{font:600 18px 'Barlow Condensed',sans-serif;color:var(--neve);user-select:none;-webkit-user-select:none}
button{font:inherit;color:inherit;cursor:pointer}[hidden]{display:none!important}
canvas{position:fixed;inset:0;touch-action:none;filter:saturate(1.2) contrast(1.08) sepia(.08)}
#blur{position:fixed;inset:0;pointer-events:none;opacity:0;backdrop-filter:blur(5px);-webkit-backdrop-filter:blur(5px);mask-image:radial-gradient(ellipse at 50% 60%,#0000 35%,#000 85%);-webkit-mask-image:radial-gradient(ellipse at 50% 60%,#0000 35%,#000 85%)}
.hud{position:fixed;left:12px;right:12px;top:calc(env(safe-area-inset-top,0px) + 8px);display:flex;justify-content:space-between;font-size:28px;font-style:italic;font-weight:800;text-shadow:0 2px 4px #000;font-variant-numeric:tabular-nums}
#nota{position:fixed;top:calc(env(safe-area-inset-top,0px) + 54px);left:50%;transform:translateX(-50%);background:var(--tinta);padding:4px 16px;border-radius:99px;font-size:22px;white-space:nowrap}
.ctl{position:fixed;bottom:calc(env(safe-area-inset-bottom,0px) + 14px);display:flex;gap:8px}
.ctl button{width:70px;height:70px;border-radius:50%;border:3px solid var(--tinta);background:#f3f8fccc;color:var(--tinta);font-size:24px;font-weight:800;touch-action:none}
.ctl #poder{background:#ffd23f}.ctl button.on{background:var(--laranja)}
.menu .hud,.menu .ctl,.menu #nota{display:none}
#menu{position:fixed;inset:0;display:flex;flex-direction:column;justify-content:space-between;align-items:center}
h1{margin:calc(env(safe-area-inset-top,0px) + 14px) 0 0;font-size:54px;line-height:1;font-style:italic;font-weight:800;text-shadow:0 3px 0 var(--tinta),0 0 16px #000a}
.painel{box-sizing:border-box;width:min(480px,100%);max-height:66%;overflow-y:auto;background:#10263fee;border-radius:24px 24px 0 0;padding:12px 12px calc(env(safe-area-inset-bottom,0px) + 12px);display:flex;flex-direction:column;gap:10px;text-align:center}
.painel>*{flex:none}
#abas{display:flex;background:#0006;border-radius:99px;padding:4px}
#abas button{flex:1;border:0;background:none;border-radius:99px;padding:5px;font-size:20px}
#abas .on{background:var(--laranja);color:var(--tinta)}
#carros,#mapas{display:grid;grid-template-columns:repeat(5,1fr);gap:6px}
#mapas{grid-template-columns:repeat(4,1fr)}
#carros button,#mapas button{border:2px solid transparent;background:#ffffff14;border-radius:14px;padding:8px 2px;font-size:15px;line-height:1.1}
#carros button.on,#mapas button.on{border-color:var(--laranja);background:#ff7a1240}
#carros i{display:block;width:34px;height:20px;margin:0 auto 5px;border-radius:14px 14px 5px 5px;border-bottom:4px solid #000a}
#mapas i{display:block;font-style:normal;font-size:26px}
#ficha strong{font-size:26px;font-style:italic;color:#ffb066}
p{margin:0}
.st{display:grid;grid-template-columns:auto 1fr;gap:4px 8px;align-items:center;text-align:left;margin-top:6px;font-size:15px}
.st i{height:8px;background:#ffffff22;border-radius:9px}.st b{display:block;height:100%;background:var(--laranja);border-radius:9px}
#go{border:0;border-radius:99px;background:var(--laranja);color:var(--tinta);font-size:30px;font-style:italic;font-weight:800;padding:8px}
</style>
</head>
<body class="menu">
<div id="blur"></div>
<div class="hud"><span id="tempo">0.00</span><span id="prog">0%</span><span id="vel">0 km/h</span></div>
<div id="nota" hidden></div>
<div class="ctl" style="left:14px"><button data-k="l" aria-label="Esquerda">◀</button><button data-k="r" aria-label="Direita">▶</button></div>
<div class="ctl" style="right:14px"><button data-k="p" id="poder" aria-label="Poder">★</button><button data-k="b">Freio</button></div>
<div id="menu">
<h1 id="titulo">Rally 3D</h1>
<div class="painel">
<div id="abas"><button class="on">Carro</button><button>Mapa</button></div>
<div id="secCarro"><div id="carros"></div><div id="ficha"></div></div>
<div id="mapas" hidden></div>
<p id="info"></p>
<button id="go">Largar</button>
<p style="font-size:15px;opacity:.8">★ ou seta para cima usa o poder do carro</p>
</div>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=id=>document.getElementById(id),T=window.THREE;
let ren;try{ren=new T.WebGLRenderer({antialias:true})}catch(e){$('info').textContent='Não foi possível abrir o 3D. Recarregue a página ou tente outro navegador.';$('go').hidden=true;throw e}
document.body.prepend(ren.domElement);ren.setPixelRatio(Math.min(devicePixelRatio,1.5));ren.shadowMap.enabled=true;ren.shadowMap.type=T.PCFSoftShadowMap;
const scene=new T.Scene(),cam=new T.PerspectiveCamera(65,1,.5,900);
const tela=(w,a)=>{const c=document.createElement('canvas');c.width=w;c.height=a;return[c,c.getContext('2d')]};
const tex=c=>{const m=new T.CanvasTexture(c);m.wrapS=m.wrapT=T.RepeatWrapping;m.anisotropy=4;return m};
const hemi=new T.HemisphereLight('#cfe0ff','#7f8fb8',.4),sol=new T.DirectionalLight('#fff',1),farol=new T.SpotLight('#ffedb8',0,70,.6,.6),pm=new T.PMREMGenerator(ren);
sol.castShadow=true;sol.shadow.mapSize.set(1024,1024);sol.shadow.bias=-.001;sol.shadow.normalBias=.05;Object.assign(sol.shadow.camera,{left:-45,right:45,top:45,bottom:-45,far:160});
scene.fog=new T.Fog('#fff',80,340);scene.add(hemi,sol,sol.target,farol,farol.target);
function textura(base,rgb,sulco,linhas){const[c,g]=tela(256,256);g.fillStyle=base;g.fillRect(0,0,256,256);
 for(const n of[32,8,2])for(let a=0;a<256;a+=n)for(let b=0;b<256;b+=n){g.fillStyle=`rgba(${rgb},${Math.random()*.15})`;g.fillRect(a,b,n,n)}
 if(sulco)for(const u of[62,166]){g.fillStyle=sulco;g.fillRect(u,0,30,256);g.strokeStyle='#0003';g.lineWidth=6;for(let v=0;v<256;v+=16){g.beginPath();g.moveTo(u,v);g.lineTo(u+15,v+8);g.lineTo(u+30,v);g.stroke()}}
 if(linhas){g.fillStyle='#fff';g.fillRect(126,0,5,130);g.fillRect(10,0,4,256);g.fillRect(242,0,4,256)}
 return c}
function ceuDe(t){const[c,g]=tela(1024,512),gr=g.createLinearGradient(0,0,0,512);[0,.36,.49,.53].forEach((p,i)=>gr.addColorStop(p,t.ceu[i]));g.fillStyle=gr;g.fillRect(0,0,1024,512);
 if(t.estrelas){g.fillStyle='#fff';for(let i=0;i<1400;i++){const q=Math.random()**4*2+.6;g.fillRect(Math.random()*1024,Math.random()*250,q,q)}g.beginPath();g.arc(800,198,14,0,7);g.fill()}
 if(t.serra)for(let i=0;i<14;i++){const m=i*78,a=28+i*37%31;[1,.4].forEach((e,n)=>{if(!t.serra[n])return;g.fillStyle=t.serra[n];g.beginPath();g.moveTo(m-90*e,260-a*(1-e));g.lineTo(m,260-a);g.lineTo(m+90*e,260-a*(1-e));g.fill()})}
 const x=tex(c);x.mapping=T.EquirectangularReflectionMapping;return x}
function normais(c){const d=c.getContext('2d').getImageData(0,0,256,256).data,[n,g]=tela(256,256),o=g.createImageData(256,256),al=(a,b)=>d[((b&255)*256+(a&255))*4]/255;
 for(let b=0;b<256;b++)for(let a=0;a<256;a++){const i=(b*256+a)*4,dx=(al(a-1,b)-al(a+1,b))*3,dy=(al(a,b+1)-al(a,b-1))*3,l=Math.hypot(dx,dy,1);o.data.set([128+127*dx/l,128+127*dy/l,128+127/l,255],i)}
 g.putImageData(o,0,0);return n}
const [bc,bg]=tela(64,64),rg=bg.createRadialGradient(32,32,0,32,32,32);rg.addColorStop(0,'#fff');rg.addColorStop(1,'#fff0');bg.fillStyle=rg;bg.fillRect(0,0,64,64);const bola=tex(bc);
function size(){ren.setSize(innerWidth,innerHeight);cam.aspect=innerWidth/innerHeight;cam.fov=cam.aspect<1?75:60;cam.updateProjectionMatrix()}
addEventListener('resize',size);size();
const N=720,END=N-50,P=[];
const TEMAS={
neve:{ceu:['#5484c2','#c3b4d8','#ffd4a8','#d5e2ef'],serra:['#9d9cbd','#fff0e6'],nevoa:'#e3d2d0',sol:['#ffbe84',.95],amb:.4,chao:['#f4f8fd','110,140,185'],pista:['#e4ecf8','110,140,185','#b4c4da'],em:'#182c4a',obj:['pinoN'],dens:.7,cai:['#fff',4],po:'#fff',grip:3,lago:1},
deserto:{ceu:['#3f86c9','#9cc4e0','#ffd9a0','#e0a868'],serra:['#b5643c','#d98a55'],nevoa:'#eec99a',sol:['#fff0c8',1.15],amb:.4,chao:['#e2ad66','140,80,30'],pista:['#c98f55','110,60,20','#a87040'],obj:['cacto','pedraD','pedraD'],dens:.25,cai:['#f0c080',.6],po:'#e3b57a',grip:3.5},
floresta:{ceu:['#3b7fc4','#9fd0ee','#e4f4e8','#6a8a55'],serra:['#5c8a6a'],nevoa:'#bcd8c4',sol:['#fff3d0',.95],amb:.45,chao:['#5f9443','20,50,10'],pista:['#96704a','60,40,20','#6e4f33'],obj:['pinoV','copa','copa'],dens:.8,cai:['#d8c24a',1.2],po:'#a5855e',grip:4},
cidade:{ceu:['#6f7f99','#9aa8bc','#c9ced8','#777d88'],nevoa:'#aeb6c4',sol:['#e8ecff',.6],amb:.6,chao:['#9a9da3','50,50,60'],pista:['#4a4d55','20,20,25'],linhas:1,cidade:1,dens:0,cai:['#bcd6ff',22],po:'#9fa6b0',grip:6},
noite:{ceu:['#02030f','#0b1640','#2a3a72','#0a0f24'],serra:['#0e1430'],estrelas:1,nevoa:'#131d42',sol:['#8fa8ff',.35],amb:.25,chao:['#51648f','10,15,40'],pista:['#465274','10,15,40','#2f3856'],obj:['pinoE'],dens:.5,postes:14,farol:2,po:'#7f8fc0',grip:3.5},
praia:{ceu:['#1f7fd6','#7cc6f2','#e8f6ff','#2a9fc4'],nevoa:'#bfe6f5',sol:['#fff6d8',1.1],amb:.5,chao:['#f3d9a4','170,120,60'],pista:['#d9b879','140,100,50','#b9965c'],obj:['palma','palma','pedraP'],dens:.3,mar:1,po:'#f3d9a4',grip:3.8},
vulcao:{ceu:['#140508','#4a0f12','#e0531c','#1a0a0a'],serra:['#23100f','#ff7a1a'],nevoa:'#4a1c18',sol:['#ff9a60',.6],amb:.35,chao:['#3a2a2a','0,0,0'],pista:['#5a4a4a','10,0,0','#3a2c2c'],obj:['pedraV'],dens:.35,lava:1,cai:['#ff8a20',-2],po:'#6a5a58',grip:4}};
const MAPAS=[['Neve',['neve']],['Deserto',['deserto']],['Floresta',['floresta']],['Cidade',['cidade']],['Noite estrelada',['noite']],['Volta ao mundo',['floresta','deserto','neve','cidade','noite']],['Praia',['praia']],['Vulcão',['vulcao']]];
let mundo,zonas,qual=0,atual;
const tema=i=>TEMAS[zonas[Math.min(zonas.length-1,i*zonas.length/END|0)]],LA=i=>i>=300&&i<380&&tema(i).lago;
const ponto=(i,off,up)=>{const p=P[i];return[p.x-Math.cos(p.h)*off,p.y+up,p.z+Math.sin(p.h)*off]};
const mat=(c,o)=>new T.MeshStandardMaterial(Object.assign({color:c,flatShading:true,roughness:.85,metalness:0,envMapIntensity:.45},o));
const luz=c=>new T.MeshBasicMaterial({color:c,side:T.DoubleSide});
const gelo=mat('#8db6d4',{transparent:true,opacity:.62,roughness:.04,metalness:.5,envMapIntensity:1,side:T.DoubleSide}),agua=mat('#1e9fc4',{roughness:.12,metalness:.3,side:T.DoubleSide}),lava=luz('#ff6a10'),borda=mat('#fff',{vertexColors:true,side:T.DoubleSide});
function faixa(a,b,up,m,ok=()=>true,local){const v=[],uv=[],cor=[];
 for(let i=0;i<N-1;i++){if(!ok(i))continue;const c=new T.Color((i/2|0)%2?'#ff5a1f':'#10263f');
  for(const[j,o]of[[i,a],[i,b],[i+1,a],[i,b],[i+1,b],[i+1,a]]){const q=ponto(j,o,up);v.push(...q);cor.push(c.r,c.g,c.b);local?uv.push((o-a)/(b-a),j/2):uv.push(q[0]/14,q[2]/14)}}
 const g=new T.BufferGeometry();g.setAttribute('position',new T.Float32BufferAttribute(v,3));g.setAttribute('uv',new T.Float32BufferAttribute(uv,2));g.setAttribute('color',new T.Float32BufferAttribute(cor,3));g.computeVertexNormals();
 const me=new T.Mesh(g,m);me.receiveShadow=true;mundo.add(me)}
const cil=(a,b,a2,x,y,z)=>new T.CylinderGeometry(a,b,a2,8).translate(x,y,z),par=(g,c)=>[g,mat(c)];
const pino=(a,b)=>[par(new T.ConeGeometry(2.2,6,7).translate(0,4,0),a),par(new T.ConeGeometry(1.1,2.4,7).translate(0,6,0),b),par(cil(.35,.45,1.4,0,.6,0),'#4a3428')];
const pedra=c=>[par(new T.DodecahedronGeometry(1.4).scale(1.3,.8,1).translate(0,.6,0),c)];
function predio(a,c){const[cv,g]=tela(64,64);g.fillStyle=c;g.fillRect(0,0,64,64);for(let x=6;x<60;x+=14)for(let y=6;y<60;y+=14){g.fillStyle=Math.random()<.4?'#ffe28a':'#26344c';g.fillRect(x,y,8,9)}
 const m=tex(cv);m.repeat.set(2,a/8);return[[new T.BoxGeometry(8,a,8).translate(0,a/2,0),mat('#fff',{map:m})]]}
const E={pinoN:()=>pino('#1d4a46','#f3f8fc'),pinoV:()=>pino('#1f5c34','#2f7a40'),pinoE:()=>pino('#0f2c3a','#8fa6d0'),
copa:()=>[par(new T.IcosahedronGeometry(2.3,1).translate(0,4.2,0),'#3f8f3a'),par(cil(.3,.5,3,0,1.4,0),'#5a3d26')],
cacto:()=>[cil(.6,.7,5,0,2.5,0),cil(.35,.35,2.2,1.2,3.3,0),cil(.35,.35,1.7,-1.2,2.8,0),new T.BoxGeometry(2.4,.5,.5).translate(0,2.2,0)].map(g=>par(g,'#3d7a45')),
palma:()=>[par(cil(.25,.4,6,0,3,0),'#8a6238'),...[0,1,2].map(n=>par(new T.SphereGeometry(1,8,6).scale(3,.18,.6).rotateY(n*1.05).translate(0,6,0),'#2f9a4a'))],
pedraD:()=>pedra('#b06a3c'),pedraP:()=>pedra('#9a8f80'),pedraV:()=>pedra('#1c1212'),
poste:()=>[par(cil(.12,.15,6,0,3,0),'#39424f'),[new T.SphereGeometry(.45,10,8).translate(0,6.1,0),luz('#ffe6a0')]],
predio1:()=>predio(10,'#b5654a'),predio2:()=>predio(18,'#5d6b85'),predio3:()=>predio(28,'#8a8f99')};
function multi(geo,m,l){const me=new T.InstancedMesh(geo,m,l.length),o=new T.Object3D();l.forEach((a,j)=>{o.position.set(a[0],a[1],a[2]);o.scale.setScalar(a[3]);o.updateMatrix();me.setMatrixAt(j,o.matrix)});me.frustumCulled=false;me.castShadow=true;mundo.add(me);return me}
function ambiente(t){atual=t;t.tx=t.tx||ceuDe(t);t.env=t.env||pm.fromEquirectangular(t.tx).texture;
 scene.background=t.tx;scene.environment=t.env;scene.fog.color.set(t.nevoa);sol.color.set(t.sol[0]);sol.intensity=t.sol[1];hemi.intensity=t.amb;farol.intensity=t.farol||0;
 nuvens[0].visible=!!t.cai;if(t.cai)nuvens[0].material.color.set(t.cai[0]);nuvens[1].material.color.set(t.po);
 for(const c of frota)c.g.traverse(o=>{if(o.userData.neve)o.visible=!!t.lago})}
function monta(i){qual=i;zonas=MAPAS[i][1];
 if(mundo){scene.remove(mundo);mundo.traverse(o=>o.geometry&&o.geometry.dispose())}mundo=new T.Group();scene.add(mundo);
 let semente=123456+i*977,h=0,k=0,resta=0,x=0,z=0;const rnd=()=>(semente=semente*16807%2147483647)/2147483647;P.length=0;
 for(let j=0;j<N;j++){
  if(j>20&&j<END-10){if(resta--<=0){resta=12+rnd()*22|0;const q=rnd();k=q<.25?0:(rnd()<.5?-1:1)*(q<.7?.025:.055);if(Math.abs(h)>.9)k=-Math.sign(h)*(Math.abs(k)||.025)}if(Math.abs(h+k)>1.35)k=0}else k=0;
  h+=k;P.push({x,z,h,k,y:Math.min(1,j/40)*Math.min(1,Math.max(0,(Math.abs(j-340)-45)/30))*(4*Math.sin(j*.035)+2*Math.sin(j*.083))});x+=Math.sin(h)*4;z+=Math.cos(h)*4}
 for(const nome of zonas){const t=TEMAS[nome],ok=j=>tema(j)===t,seco=j=>ok(j)&&!LA(j);
  if(!t.mats){const a=textura(...t.chao),b=textura(...t.pista,...(t.pista.length<3?[0]:[]),t.linhas),tb=tex(b),em={emissive:t.em||'#000',side:T.DoubleSide};
   t.mats=[mat('#fff',Object.assign({map:tex(a),normalMap:tex(normais(a))},em)),mat('#fff',Object.assign({map:tb,normalMap:tex(normais(b))},t.lago?{roughnessMap:tb}:{},em))]}
  const[chao,pista]=t.mats;faixa(-60,-10,-.12,chao,ok);faixa(10,60,-.12,t.mar?agua:chao,ok);faixa(-10,10,-.12,chao,seco);faixa(-6,6,.02,pista,seco,true);
  if(t.lava)for(const q of[-1,1])faixa(q*10.5,q*14,-.06,lava,ok)}
 faixa(-10,10,0,gelo,LA);for(const q of[-1,1])faixa(q*6,q*6.7,.08,borda);
 const g={},sombra=[],poe=(n,j,off,esc,sb)=>{const q=ponto(j,off,0),min=Math.min(Math.abs(off)-.5,12)**2;if(P.every(p=>(p.x-q[0])**2+(p.z-q[2])**2>min)){(g[n]=g[n]||[]).push([...q,esc]);if(sb)sombra.push([...q,esc])}};
 for(let j=0;j<N;j++){const t=tema(j);for(const q of[-1,1]){
  if(t.cidade&&j%3===0)poe('predio'+(1+rnd()*3|0),j,q*19,1);
  if((t.cidade&&j%8===0)||(t.postes&&j%t.postes===0))poe('poste',j,q*9.8,1);
  if(rnd()<t.dens&&!(t.mar&&q>0))poe(t.obj[rnd()*t.obj.length|0],j,q*(t.lava?16:11)+q*rnd()*24,.7+rnd()*.9,true)}}
 for(const n in g)for(const[geo,m]of E[n]())multi(geo,m,g[n]);
 if(sombra.length){const me=multi(new T.PlaneGeometry(7,7).rotateX(-Math.PI/2).translate(0,-.05,0),new T.MeshBasicMaterial({map:bola,color:'#101c38',transparent:true,opacity:.5,depthWrite:false}),sombra);me.castShadow=false}
 for(const q of[-1,1,0]){const m=new T.Mesh(q?new T.BoxGeometry(.6,6,.6):new T.BoxGeometry(14.6,1.4,.6),mat(q?'#ff5a1f':'#10263f'));m.position.set(...ponto(END,q*7,q?3:6));m.rotation.y=P[END].h;mundo.add(m)}
 [...$('mapas').children].forEach((b,j)=>b.classList.toggle('on',j===i));$('titulo').textContent='Rally 3D';$('go').textContent='Largar';$('info').textContent=MAPAS[i][0];
 reset();ambiente(tema(6))}
MAPAS.forEach((m,i)=>{const b=document.createElement('button');b.innerHTML=`<i>${['❄️','🏜️','🌲','🏙️','🌌','🌎','🏖️','🌋'][i]}</i>${m[0]}`;b.onclick=()=>monta(i);$('mapas').append(b)});
const liso=(c,o)=>new T.MeshStandardMaterial(Object.assign({color:c,roughness:.45,metalness:.1,envMapIntensity:.6},o));
function redondo(w,a,d,r,tx=0,tz=0){const g=new T.BoxGeometry(w,a,d,12,12,12),p=g.attributes.position,n=g.attributes.normal,v=new T.Vector3(),c=new T.Vector3(),m=new T.Vector3(w/2-r,a/2-r,d/2-r),mi=m.clone().negate();
 for(let i=0;i<p.count;i++){v.fromBufferAttribute(p,i);c.copy(v).clamp(mi,m);v.sub(c).normalize();n.setXYZ(i,v.x,v.y,v.z);c.addScaledVector(v,r);const u=c.y/a+.5;p.setXYZ(i,c.x*(1-tx*u),c.y,c.z*(1-tz*u))}return g}
function lata(cor,janelas){const[c,g]=tela(128,128);g.fillStyle=cor;g.fillRect(0,0,128,128);g.lineJoin='round';g.lineWidth=14;
 for(const[x,y,w,a]of janelas){g.fillStyle=g.strokeStyle='#14233a';g.strokeRect(x,y,w,a);g.fillRect(x,y,w,a);g.fillStyle='#7ea3c6';g.fillRect(x+3,y+3,w*.35,6)}
 
 return liso('#ffffff',{map:tex(c),roughness:.35})}
const facho=new T.MeshBasicMaterial({color:'#ffdf9a',transparent:true,opacity:.13,blending:T.AdditiveBlending,depthWrite:false,side:T.DoubleSide});
const tubo=(l,r)=>new T.CylinderGeometry(r,r,l,8),bola3=(r,x,y,z)=>new T.SphereGeometry(r,14,10).scale(x,y,z);
function faz({cor,esc,roda=1,aero,alt=1}){const topo=1.17+1.1*alt;const g=new T.Group(),rodas=[],tinta=liso(cor,{roughness:.32}),preto=liso('#141a22'),prata=liso('#c9d3dd',{metalness:.7,roughness:.3}),branco=liso('#ffffff',{roughness:.9});
 const p=(geo,m,x,y,z,pai=g)=>{const o=new T.Mesh(geo,m);o.position.set(x,y,z);o.castShadow=true;pai.add(o);return o};
 const lisa=lata(cor,[]),lado=lata(cor,[[16,30,40,40],[72,30,40,40]]),frente=lata(cor,[[22,28,84,42]]);
 p(redondo(2.3,.95,4.1,.45),Array(6).fill(lisa),0,.98,0);
 p(redondo(2.14,1.1*alt,2.6,.45*alt,.14,.2),[lado,lado,tinta,tinta,frente,frente],0,1.17+.55*alt,-.45);
 const pneu=new T.TorusGeometry(.38,.2,10,22).rotateY(Math.PI/2),arcoR=new T.TorusGeometry(.66,.15,10,24,Math.PI).rotateY(Math.PI/2);
 for(const z of[1.35,-1.35])for(const x of[-1.12,1.12]){const w=new T.Group(),q=Math.sign(x);w.position.set(x,.58*roda,z);w.scale.setScalar(roda);const t=p(pneu,preto,0,0,0,w);p(bola3(.28,.5,1,1),prata,q*.14,0,0,t);p(new T.BoxGeometry(.05,.38,.08),preto,q*.29,0,0,t);g.add(w);rodas.push(w);p(arcoR,tinta,x,.58*roda,z).scale.setScalar(roda)}
 for(const z of[2.02,-2.02])p(redondo(2.36,.36,.42,.17),preto,0,.68,z);
 const luzes=[-1,1].map(q=>p(redondo(.3,.36,.16,.07),liso('#8a1220',{emissive:'#300408'}),q*.82,1.07,-2.04));
 for(const q of[-1,1]){p(bola3(.21,1,1,.5),liso('#fff6c8',{emissive:'#8a7a30'}),q*.72,1.08,2.02);p(redondo(.26,.22,.18,.08),tinta,q*1.16,1.55,.72);
  if(esc)p(tubo(3.1,.06).rotateX(Math.PI/2),prata,q*.36,topo+.15,-.5);g.add(new T.Mesh(new T.ConeGeometry(1.2,11,12,1,true).rotateX(-Math.PI/2).translate(q*.7,1,7.6),facho))}
 p(redondo(.76,.24,.08,.03),branco,0,1.07,-2.08);
 if(esc)for(const z of[-1.1,.2])p(tubo(1.8,.05).rotateZ(Math.PI/2),preto,0,topo+.06,z);
 if(esc)for(let z=-1.9;z<1;z+=.38)p(tubo(.72,.045).rotateZ(Math.PI/2),prata,0,topo+.15,z);
 p(tubo(.9,.015),preto,-.8,topo+.33,-1.1);
 const bandeira=esc&&p(new T.PlaneGeometry(.42,.5).translate(0,-.25,0),liso('#e0121f',{side:T.DoubleSide}),0,topo+.13,-2.06);
 for(let n=0;n<14;n++)p(bola3(.08+Math.random()*.08,1.4,.5,1.4),branco,Math.random()*1.4-.7,topo,Math.random()*1.7-1.35).userData.neve=1;
 for(let n=0;n<10;n++)p(bola3(.05+Math.random()*.05,1.5,.7,1),branco,Math.random()*2-1,.87,-2.06).userData.neve=1;
 if(aero){p(redondo(2.3,.12,.5,.05),tinta,0,1.85,-1.95);for(const q of[-.8,.8])p(redondo(.1,.45,.2,.04),preto,q,1.6,-1.95)}
 <!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Rally 3D</title>
<meta name="claude:search" content="Jogo 3D de corrida de rally com vários mapas: neve, deserto, floresta, cidade, noite estrelada, volta ao mundo, praia e vulcão. O jogador escolhe entre cinco carros com poderes especiais e disputa contra três rivais com toque ou teclado.">
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,600;1,800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--tinta:#10263f;--neve:#f3f8fc;--laranja:#ff7a12}
html,body{margin:0;height:100%;overflow:hidden;background:var(--tinta)}
body{font:600 18px 'Barlow Condensed',sans-serif;color:var(--neve);user-select:none;-webkit-user-select:none}
button{font:inherit;color:inherit;cursor:pointer}[hidden]{display:none!important}
canvas{position:fixed;inset:0;touch-action:none;filter:saturate(1.2) contrast(1.08) sepia(.08)}
#blur{position:fixed;inset:0;pointer-events:none;opacity:0;backdrop-filter:blur(5px);-webkit-backdrop-filter:blur(5px);mask-image:radial-gradient(ellipse at 50% 60%,#0000 35%,#000 85%);-webkit-mask-image:radial-gradient(ellipse at 50% 60%,#0000 35%,#000 85%)}
.hud{position:fixed;left:12px;right:12px;top:calc(env(safe-area-inset-top,0px) + 8px);display:flex;justify-content:space-between;font-size:28px;font-style:italic;font-weight:800;text-shadow:0 2px 4px #000;font-variant-numeric:tabular-nums}
#nota{position:fixed;top:calc(env(safe-area-inset-top,0px) + 54px);left:50%;transform:translateX(-50%);background:var(--tinta);padding:4px 16px;border-radius:99px;font-size:22px;white-space:nowrap}
.ctl{position:fixed;bottom:calc(env(safe-area-inset-bottom,0px) + 14px);display:flex;gap:8px}
.ctl button{width:70px;height:70px;border-radius:50%;border:3px solid var(--tinta);background:#f3f8fccc;color:var(--tinta);font-size:24px;font-weight:800;touch-action:none}
.ctl #poder{background:#ffd23f}.ctl button.on{background:var(--laranja)}
.menu .hud,.menu .ctl,.menu #nota{display:none}
#menu{position:fixed;inset:0;display:flex;flex-direction:column;justify-content:space-between;align-items:center}
h1{margin:calc(env(safe-area-inset-top,0px) + 14px) 0 0;font-size:54px;line-height:1;font-style:italic;font-weight:800;text-shadow:0 3px 0 var(--tinta),0 0 16px #000a}
.painel{box-sizing:border-box;width:min(480px,100%);max-height:66%;overflow-y:auto;background:#10263fee;border-radius:24px 24px 0 0;padding:12px 12px calc(env(safe-area-inset-bottom,0px) + 12px);display:flex;flex-direction:column;gap:10px;text-align:center}
.painel>*{flex:none}
#abas{display:flex;background:#0006;border-radius:99px;padding:4px}
#abas button{flex:1;border:0;background:none;border-radius:99px;padding:5px;font-size:20px}
#abas .on{background:var(--laranja);color:var(--tinta)}
#carros,#mapas{display:grid;grid-template-columns:repeat(5,1fr);gap:6px}
#mapas{grid-template-columns:repeat(4,1fr)}
#carros button,#mapas button{border:2px solid transparent;background:#ffffff14;border-radius:14px;padding:8px 2px;font-size:15px;line-height:1.1}
#carros button.on,#mapas button.on{border-color:var(--laranja);background:#ff7a1240}
#carros i{display:block;width:34px;height:20px;margin:0 auto 5px;border-radius:14px 14px 5px 5px;border-bottom:4px solid #000a}
#mapas i{display:block;font-style:normal;font-size:26px}
#ficha strong{font-size:26px;font-style:italic;color:#ffb066}
p{margin:0}
.st{display:grid;grid-template-columns:auto 1fr;gap:4px 8px;align-items:center;text-align:left;margin-top:6px;font-size:15px}
.st i{height:8px;background:#ffffff22;border-radius:9px}.st b{display:block;height:100%;background:var(--laranja);border-radius:9px}
#go{border:0;border-radius:99px;background:var(--laranja);color:var(--tinta);font-size:30px;font-style:italic;font-weight:800;padding:8px}
</style>
</head>
<body class="menu">
<div id="blur"></div>
<div class="hud"><span id="tempo">0.00</span><span id="prog">0%</span><span id="vel">0 km/h</span></div>
<div id="nota" hidden></div>
<div class="ctl" style="left:14px"><button data-k="l" aria-label="Esquerda">◀</button><button data-k="r" aria-label="Direita">▶</button></div>
<div class="ctl" style="right:14px"><button data-k="p" id="poder" aria-label="Poder">★</button><button data-k="b">Freio</button></div>
<div id="menu">
<h1 id="titulo">Rally 3D</h1>
<div class="painel">
<div id="abas"><button class="on">Carro</button><button>Mapa</button></div>
<div id="secCarro"><div id="carros"></div><div id="ficha"></div></div>
<div id="mapas" hidden></div>
<p id="info"></p>
<button id="go">Largar</button>
<p style="font-size:15px;opacity:.8">★ ou seta para cima usa o poder do carro</p>
</div>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=id=>document.getElementById(id),T=window.THREE;
let ren;try{ren=new T.WebGLRenderer({antialias:true})}catch(e){$('info').textContent='Não foi possível abrir o 3D. Recarregue a página ou tente outro navegador.';$('go').hidden=true;throw e}
document.body.prepend(ren.domElement);ren.setPixelRatio(Math.min(devicePixelRatio,1.5));ren.shadowMap.enabled=true;ren.shadowMap.type=T.PCFSoftShadowMap;
const scene=new T.Scene(),cam=new T.PerspectiveCamera(65,1,.5,900);
const tela=(w,a)=>{const c=document.createElement('canvas');c.width=w;c.height=a;return[c,c.getContext('2d')]};
const tex=c=>{const m=new T.CanvasTexture(c);m.wrapS=m.wrapT=T.RepeatWrapping;m.anisotropy=4;return m};
const hemi=new T.HemisphereLight('#cfe0ff','#7f8fb8',.4),sol=new T.DirectionalLight('#fff',1),farol=new T.SpotLight('#ffedb8',0,70,.6,.6),pm=new T.PMREMGenerator(ren);
sol.castShadow=true;sol.shadow.mapSize.set(1024,1024);sol.shadow.bias=-.001;sol.shadow.normalBias=.05;Object.assign(sol.shadow.camera,{left:-45,right:45,top:45,bottom:-45,far:160});
scene.fog=new T.Fog('#fff',80,340);scene.add(hemi,sol,sol.target,farol,farol.target);
function textura(base,rgb,sulco,linhas){const[c,g]=tela(256,256);g.fillStyle=base;g.fillRect(0,0,256,256);
 for(const n of[32,8,2])for(let a=0;a<256;a+=n)for(let b=0;b<256;b+=n){g.fillStyle=`rgba(${rgb},${Math.random()*.15})`;g.fillRect(a,b,n,n)}
 if(sulco)for(const u of[62,166]){g.fillStyle=sulco;g.fillRect(u,0,30,256);g.strokeStyle='#0003';g.lineWidth=6;for(let v=0;v<256;v+=16){g.beginPath();g.moveTo(u,v);g.lineTo(u+15,v+8);g.lineTo(u+30,v);g.stroke()}}
 if(linhas){g.fillStyle='#fff';g.fillRect(126,0,5,130);g.fillRect(10,0,4,256);g.fillRect(242,0,4,256)}
 return c}
function ceuDe(t){const[c,g]=tela(1024,512),gr=g.createLinearGradient(0,0,0,512);[0,.36,.49,.53].forEach((p,i)=>gr.addColorStop(p,t.ceu[i]));g.fillStyle=gr;g.fillRect(0,0,1024,512);
 if(t.estrelas){g.fillStyle='#fff';for(let i=0;i<1400;i++){const q=Math.random()**4*2+.6;g.fillRect(Math.random()*1024,Math.random()*250,q,q)}g.beginPath();g.arc(800,198,14,0,7);g.fill()}
 if(t.serra)for(let i=0;i<14;i++){const m=i*78,a=28+i*37%31;[1,.4].forEach((e,n)=>{if(!t.serra[n])return;g.fillStyle=t.serra[n];g.beginPath();g.moveTo(m-90*e,260-a*(1-e));g.lineTo(m,260-a);g.lineTo(m+90*e,260-a*(1-e));g.fill()})}
 const x=tex(c);x.mapping=T.EquirectangularReflectionMapping;return x}
function normais(c){const d=c.getContext('2d').getImageData(0,0,256,256).data,[n,g]=tela(256,256),o=g.createImageData(256,256),al=(a,b)=>d[((b&255)*256+(a&255))*4]/255;
 for(let b=0;b<256;b++)for(let a=0;a<256;a++){const i=(b*256+a)*4,dx=(al(a-1,b)-al(a+1,b))*3,dy=(al(a,b+1)-al(a,b-1))*3,l=Math.hypot(dx,dy,1);o.data.set([128+127*dx/l,128+127*dy/l,128+127/l,255],i)}
 g.putImageData(o,0,0);return n}
const [bc,bg]=tela(64,64),rg=bg.createRadialGradient(32,32,0,32,32,32);rg.addColorStop(0,'#fff');rg.addColorStop(1,'#fff0');bg.fillStyle=rg;bg.fillRect(0,0,64,64);const bola=tex(bc);
function size(){ren.setSize(innerWidth,innerHeight);cam.aspect=innerWidth/innerHeight;cam.fov=cam.aspect<1?75:60;cam.updateProjectionMatrix()}
addEventListener('resize',size);size();
const N=720,END=N-50,P=[];
const TEMAS={
neve:{ceu:['#5484c2','#c3b4d8','#ffd4a8','#d5e2ef'],serra:['#9d9cbd','#fff0e6'],nevoa:'#e3d2d0',sol:['#ffbe84',.95],amb:.4,chao:['#f4f8fd','110,140,185'],pista:['#e4ecf8','110,140,185','#b4c4da'],em:'#182c4a',obj:['pinoN'],dens:.7,cai:['#fff',4],po:'#fff',grip:3,lago:1},
deserto:{ceu:['#3f86c9','#9cc4e0','#ffd9a0','#e0a868'],serra:['#b5643c','#d98a55'],nevoa:'#eec99a',sol:['#fff0c8',1.15],amb:.4,chao:['#e2ad66','140,80,30'],pista:['#c98f55','110,60,20','#a87040'],obj:['cacto','pedraD','pedraD'],dens:.25,cai:['#f0c080',.6],po:'#e3b57a',grip:3.5},
floresta:{ceu:['#3b7fc4','#9fd0ee','#e4f4e8','#6a8a55'],serra:['#5c8a6a'],nevoa:'#bcd8c4',sol:['#fff3d0',.95],amb:.45,chao:['#5f9443','20,50,10'],pista:['#96704a','60,40,20','#6e4f33'],obj:['pinoV','copa','copa'],dens:.8,cai:['#d8c24a',1.2],po:'#a5855e',grip:4},
cidade:{ceu:['#6f7f99','#9aa8bc','#c9ced8','#777d88'],nevoa:'#aeb6c4',sol:['#e8ecff',.6],amb:.6,chao:['#9a9da3','50,50,60'],pista:['#4a4d55','20,20,25'],linhas:1,cidade:1,dens:0,cai:['#bcd6ff',22],po:'#9fa6b0',grip:6},
noite:{ceu:['#02030f','#0b1640','#2a3a72','#0a0f24'],serra:['#0e1430'],estrelas:1,nevoa:'#131d42',sol:['#8fa8ff',.35],amb:.25,chao:['#51648f','10,15,40'],pista:['#465274','10,15,40','#2f3856'],obj:['pinoE'],dens:.5,postes:14,farol:2,po:'#7f8fc0',grip:3.5},
praia:{ceu:['#1f7fd6','#7cc6f2','#e8f6ff','#2a9fc4'],nevoa:'#bfe6f5',sol:['#fff6d8',1.1],amb:.5,chao:['#f3d9a4','170,120,60'],pista:['#d9b879','140,100,50','#b9965c'],obj:['palma','palma','pedraP'],dens:.3,mar:1,po:'#f3d9a4',grip:3.8},
vulcao:{ceu:['#140508','#4a0f12','#e0531c','#1a0a0a'],serra:['#23100f','#ff7a1a'],nevoa:'#4a1c18',sol:['#ff9a60',.6],amb:.35,chao:['#3a2a2a','0,0,0'],pista:['#5a4a4a','10,0,0','#3a2c2c'],obj:['pedraV'],dens:.35,lava:1,cai:['#ff8a20',-2],po:'#6a5a58',grip:4}};
const MAPAS=[['Neve',['neve']],['Deserto',['deserto']],['Floresta',['floresta']],['Cidade',['cidade']],['Noite estrelada',['noite']],['Volta ao mundo',['floresta','deserto','neve','cidade','noite']],['Praia',['praia']],['Vulcão',['vulcao']]];
let mundo,zonas,qual=0,atual;
const tema=i=>TEMAS[zonas[Math.min(zonas.length-1,i*zonas.length/END|0)]],LA=i=>i>=300&&i<380&&tema(i).lago;
const ponto=(i,off,up)=>{const p=P[i];return[p.x-Math.cos(p.h)*off,p.y+up,p.z+Math.sin(p.h)*off]};
const mat=(c,o)=>new T.MeshStandardMaterial(Object.assign({color:c,flatShading:true,roughness:.85,metalness:0,envMapIntensity:.45},o));
const luz=c=>new T.MeshBasicMaterial({color:c,side:T.DoubleSide});
const gelo=mat('#8db6d4',{transparent:true,opacity:.62,roughness:.04,metalness:.5,envMapIntensity:1,side:T.DoubleSide}),agua=mat('#1e9fc4',{roughness:.12,metalness:.3,side:T.DoubleSide}),lava=luz('#ff6a10'),borda=mat('#fff',{vertexColors:true,side:T.DoubleSide});
function faixa(a,b,up,m,ok=()=>true,local){const v=[],uv=[],cor=[];
 for(let i=0;i<N-1;i++){if(!ok(i))continue;const c=new T.Color((i/2|0)%2?'#ff5a1f':'#10263f');
  for(const[j,o]of[[i,a],[i,b],[i+1,a],[i,b],[i+1,b],[i+1,a]]){const q=ponto(j,o,up);v.push(...q);cor.push(c.r,c.g,c.b);local?uv.push((o-a)/(b-a),j/2):uv.push(q[0]/14,q[2]/14)}}
 const g=new T.BufferGeometry();g.setAttribute('position',new T.Float32BufferAttribute(v,3));g.setAttribute('uv',new T.Float32BufferAttribute(uv,2));g.setAttribute('color',new T.Float32BufferAttribute(cor,3));g.computeVertexNormals();
 const me=new T.Mesh(g,m);me.receiveShadow=true;mundo.add(me)}
const cil=(a,b,a2,x,y,z)=>new T.CylinderGeometry(a,b,a2,8).translate(x,y,z),par=(g,c)=>[g,mat(c)];
const pino=(a,b)=>[par(new T.ConeGeometry(2.2,6,7).translate(0,4,0),a),par(new T.ConeGeometry(1.1,2.4,7).translate(0,6,0),b),par(cil(.35,.45,1.4,0,.6,0),'#4a3428')];
const pedra=c=>[par(new T.DodecahedronGeometry(1.4).scale(1.3,.8,1).translate(0,.6,0),c)];
function predio(a,c){const[cv,g]=tela(64,64);g.fillStyle=c;g.fillRect(0,0,64,64);for(let x=6;x<60;x+=14)for(let y=6;y<60;y+=14){g.fillStyle=Math.random()<.4?'#ffe28a':'#26344c';g.fillRect(x,y,8,9)}
 const m=tex(cv);m.repeat.set(2,a/8);return[[new T.BoxGeometry(8,a,8).translate(0,a/2,0),mat('#fff',{map:m})]]}
const E={pinoN:()=>pino('#1d4a46','#f3f8fc'),pinoV:()=>pino('#1f5c34','#2f7a40'),pinoE:()=>pino('#0f2c3a','#8fa6d0'),
copa:()=>[par(new T.IcosahedronGeometry(2.3,1).translate(0,4.2,0),'#3f8f3a'),par(cil(.3,.5,3,0,1.4,0),'#5a3d26')],
cacto:()=>[cil(.6,.7,5,0,2.5,0),cil(.35,.35,2.2,1.2,3.3,0),cil(.35,.35,1.7,-1.2,2.8,0),new T.BoxGeometry(2.4,.5,.5).translate(0,2.2,0)].map(g=>par(g,'#3d7a45')),
palma:()=>[par(cil(.25,.4,6,0,3,0),'#8a6238'),...[0,1,2].map(n=>par(new T.SphereGeometry(1,8,6).scale(3,.18,.6).rotateY(n*1.05).translate(0,6,0),'#2f9a4a'))],
pedraD:()=>pedra('#b06a3c'),pedraP:()=>pedra('#9a8f80'),pedraV:()=>pedra('#1c1212'),
poste:()=>[par(cil(.12,.15,6,0,3,0),'#39424f'),[new T.SphereGeometry(.45,10,8).translate(0,6.1,0),luz('#ffe6a0')]],
predio1:()=>predio(10,'#b5654a'),predio2:()=>predio(18,'#5d6b85'),predio3:()=>predio(28,'#8a8f99')};
function multi(geo,m,l){const me=new T.InstancedMesh(geo,m,l.length),o=new T.Object3D();l.forEach((a,j)=>{o.position.set(a[0],a[1],a[2]);o.scale.setScalar(a[3]);o.updateMatrix();me.setMatrixAt(j,o.matrix)});me.frustumCulled=false;me.castShadow=true;mundo.add(me);return me}
function ambiente(t){atual=t;t.tx=t.tx||ceuDe(t);t.env=t.env||pm.fromEquirectangular(t.tx).texture;
 scene.background=t.tx;scene.environment=t.env;scene.fog.color.set(t.nevoa);sol.color.set(t.sol[0]);sol.intensity=t.sol[1];hemi.intensity=t.amb;farol.intensity=t.farol||0;
 nuvens[0].visible=!!t.cai;if(t.cai)nuvens[0].material.color.set(t.cai[0]);nuvens[1].material.color.set(t.po);
 for(const c of frota)c.g.traverse(o=>{if(o.userData.neve)o.visible=!!t.lago})}
function monta(i){qual=i;zonas=MAPAS[i][1];
 if(mundo){scene.remove(mundo);mundo.traverse(o=>o.geometry&&o.geometry.dispose())}mundo=new T.Group();scene.add(mundo);
 let semente=123456+i*977,h=0,k=0,resta=0,x=0,z=0;const rnd=()=>(semente=semente*16807%2147483647)/2147483647;P.length=0;
 for(let j=0;j<N;j++){
  if(j>20&&j<END-10){if(resta--<=0){resta=12+rnd()*22|0;const q=rnd();k=q<.25?0:(rnd()<.5?-1:1)*(q<.7?.025:.055);if(Math.abs(h)>.9)k=-Math.sign(h)*(Math.abs(k)||.025)}if(Math.abs(h+k)>1.35)k=0}else k=0;
  h+=k;P.push({x,z,h,k,y:Math.min(1,j/40)*Math.min(1,Math.max(0,(Math.abs(j-340)-45)/30))*(4*Math.sin(j*.035)+2*Math.sin(j*.083))});x+=Math.sin(h)*4;z+=Math.cos(h)*4}
 for(const nome of zonas){const t=TEMAS[nome],ok=j=>tema(j)===t,seco=j=>ok(j)&&!LA(j);
  if(!t.mats){const a=textura(...t.chao),b=textura(...t.pista,...(t.pista.length<3?[0]:[]),t.linhas),tb=tex(b),em={emissive:t.em||'#000',side:T.DoubleSide};
   t.mats=[mat('#fff',Object.assign({map:tex(a),normalMap:tex(normais(a))},em)),mat('#fff',Object.assign({map:tb,normalMap:tex(normais(b))},t.lago?{roughnessMap:tb}:{},em))]}
  const[chao,pista]=t.mats;faixa(-60,-10,-.12,chao,ok);faixa(10,60,-.12,t.mar?agua:chao,ok);faixa(-10,10,-.12,chao,seco);faixa(-6,6,.02,pista,seco,true);
  if(t.lava)for(const q of[-1,1])faixa(q*10.5,q*14,-.06,lava,ok)}
 faixa(-10,10,0,gelo,LA);for(const q of[-1,1])faixa(q*6,q*6.7,.08,borda);
 const g={},sombra=[],poe=(n,j,off,esc,sb)=>{const q=ponto(j,off,0),min=Math.min(Math.abs(off)-.5,12)**2;if(P.every(p=>(p.x-q[0])**2+(p.z-q[2])**2>min)){(g[n]=g[n]||[]).push([...q,esc]);if(sb)sombra.push([...q,esc])}};
 for(let j=0;j<N;j++){const t=tema(j);for(const q of[-1,1]){
  if(t.cidade&&j%3===0)poe('predio'+(1+rnd()*3|0),j,q*19,1);
  if((t.cidade&&j%8===0)||(t.postes&&j%t.postes===0))poe('poste',j,q*9.8,1);
  if(rnd()<t.dens&&!(t.mar&&q>0))poe(t.obj[rnd()*t.obj.length|0],j,q*(t.lava?16:11)+q*rnd()*24,.7+rnd()*.9,true)}}
 for(const n in g)for(const[geo,m]of E[n]())multi(geo,m,g[n]);
 if(sombra.length){const me=multi(new T.PlaneGeometry(7,7).rotateX(-Math.PI/2).translate(0,-.05,0),new T.MeshBasicMaterial({map:bola,color:'#101c38',transparent:true,opacity:.5,depthWrite:false}),sombra);me.castShadow=false}
 for(const q of[-1,1,0]){const m=new T.Mesh(q?new T.BoxGeometry(.6,6,.6):new T.BoxGeometry(14.6,1.4,.6),mat(q?'#ff5a1f':'#10263f'));m.position.set(...ponto(END,q*7,q?3:6));m.rotation.y=P[END].h;mundo.add(m)}
 [...$('mapas').children].forEach((b,j)=>b.classList.toggle('on',j===i));$('titulo').textContent='Rally 3D';$('go').textContent='Largar';$('info').textContent=MAPAS[i][0];
 reset();ambiente(tema(6))}
MAPAS.forEach((m,i)=>{const b=document.createElement('button');b.innerHTML=`<i>${['❄️','🏜️','🌲','🏙️','🌌','🌎','🏖️','🌋'][i]}</i>${m[0]}`;b.onclick=()=>monta(i);$('mapas').append(b)});
const liso=(c,o)=>new T.MeshStandardMaterial(Object.assign({color:c,roughness:.45,metalness:.1,envMapIntensity:.6},o));
function redondo(w,a,d,r,tx=0,tz=0){const g=new T.BoxGeometry(w,a,d,12,12,12),p=g.attributes.position,n=g.attributes.normal,v=new T.Vector3(),c=new T.Vector3(),m=new T.Vector3(w/2-r,a/2-r,d/2-r),mi=m.clone().negate();
 for(let i=0;i<p.count;i++){v.fromBufferAttribute(p,i);c.copy(v).clamp(mi,m);v.sub(c).normalize();n.setXYZ(i,v.x,v.y,v.z);c.addScaledVector(v,r);const u=c.y/a+.5;p.setXYZ(i,c.x*(1-tx*u),c.y,c.z*(1-tz*u))}return g}
function lata(cor,janelas){const[c,g]=tela(128,128);g.fillStyle=cor;g.fillRect(0,0,128,128);g.lineJoin='round';g.lineWidth=14;
 for(const[x,y,w,a]of janelas){g.fillStyle=g.strokeStyle='#14233a';g.strokeRect(x,y,w,a);g.fillRect(x,y,w,a);g.fillStyle='#7ea3c6';g.fillRect(x+3,y+3,w*.35,6)}
 
 return liso('#ffffff',{map:tex(c),roughness:.35})}
const facho=new T.MeshBasicMaterial({color:'#ffdf9a',transparent:true,opacity:.13,blending:T.AdditiveBlending,depthWrite:false,side:T.DoubleSide});
const tubo=(l,r)=>new T.CylinderGeometry(r,r,l,8),bola3=(r,x,y,z)=>new T.SphereGeometry(r,14,10).scale(x,y,z);
function faz({cor,esc,roda=1,aero,alt=1}){const topo=1.17+1.1*alt;const g=new T.Group(),rodas=[],tinta=liso(cor,{roughness:.32}),preto=liso('#141a22'),prata=liso('#c9d3dd',{metalness:.7,roughness:.3}),branco=liso('#ffffff',{roughness:.9});
 const p=(geo,m,x,y,z,pai=g)=>{const o=new T.Mesh(geo,m);o.position.set(x,y,z);o.castShadow=true;pai.add(o);return o};
 const lisa=lata(cor,[]),lado=lata(cor,[[16,30,40,40],[72,30,40,40]]),frente=lata(cor,[[22,28,84,42]]);
 p(redondo(2.3,.95,4.1,.45),Array(6).fill(lisa),0,.98,0);
 p(redondo(2.14,1.1*alt,2.6,.45*alt,.14,.2),[lado,lado,tinta,tinta,frente,frente],0,1.17+.55*alt,-.45);
 const pneu=new T.TorusGeometry(.38,.2,10,22).rotateY(Math.PI/2),arcoR=new T.TorusGeometry(.66,.15,10,24,Math.PI).rotateY(Math.PI/2);
 for(const z of[1.35,-1.35])for(const x of[-1.12,1.12]){const w=new T.Group(),q=Math.sign(x);w.position.set(x,.58*roda,z);w.scale.setScalar(roda);const t=p(pneu,preto,0,0,0,w);p(bola3(.28,.5,1,1),prata,q*.14,0,0,t);p(new T.BoxGeometry(.05,.38,.08),preto,q*.29,0,0,t);g.add(w);rodas.push(w);p(arcoR,tinta,x,.58*roda,z).scale.setScalar(roda)}
 for(const z of[2.02,-2.02])p(redondo(2.36,.36,.42,.17),preto,0,.68,z);
 const luzes=[-1,1].map(q=>p(redondo(.3,.36,.16,.07),liso('#8a1220',{emissive:'#300408'}),q*.82,1.07,-2.04));
 for(const q of[-1,1]){p(bola3(.21,1,1,.5),liso('#fff6c8',{emissive:'#8a7a30'}),q*.72,1.08,2.02);p(redondo(.26,.22,.18,.08),tinta,q*1.16,1.55,.72);
  if(esc)p(tubo(3.1,.06).rotateX(Math.PI/2),prata,q*.36,topo+.15,-.5);g.add(new T.Mesh(new T.ConeGeometry(1.2,11,12,1,true).rotateX(-Math.PI/2).translate(q*.7,1,7.6),facho))}
 p(redondo(.76,.24,.08,.03),branco,0,1.07,-2.08);
 if(esc)for(const z of[-1.1,.2])p(tubo(1.8,.05).rotateZ(Math.PI/2),preto,0,topo+.06,z);
 if(esc)for(let z=-1.9;z<1;z+=.38)p(tubo(.72,.045).rotateZ(Math.PI/2),prata,0,topo+.15,z);
 p(tubo(.9,.015),preto,-.8,topo+.33,-1.1);
 const bandeira=esc&&p(new T.PlaneGeometry(.42,.5).translate(0,-.25,0),liso('#e0121f',{side:T.DoubleSide}),0,topo+.13,-2.06);
 for(let n=0;n<14;n++)p(bola3(.08+Math.random()*.08,1.4,.5,1.4),branco,Math.random()*1.4-.7,topo,Math.random()*1.7-1.35).userData.neve=1;
 for(let n=0;n<10;n++)p(bola3(.05+Math.random()*.05,1.5,.7,1),branco,Math.random()*2-1,.87,-2.06).userData.neve=1;
 if(aero){p(redondo(2.3,.12,.5,.05),tinta,0,1.85,-1.95);for(const q of[-.8,.8])p(redondo(.1,.45,.2,.04),preto,q,1.6,-1.95)}
 
