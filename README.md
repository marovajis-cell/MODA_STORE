# MODA_STORE
from pathlib import Path

html = r'''<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Moda Store | Prototipo</title>
<style>
:root{--ink:#20243a;--muted:#697086;--accent:#7c3aed;--soft:#f4f1fb;--line:#e7e3ef}
*{box-sizing:border-box}body{margin:0;font-family:Arial,Helvetica,sans-serif;background:#f7f7fb;color:var(--ink)}
header{background:#211b35;color:white;padding:22px max(5%,calc((100% - 1100px)/2));display:flex;justify-content:space-between;align-items:center;gap:15px;flex-wrap:wrap}
header h1{margin:0;font-size:25px}header p{margin:5px 0 0;color:#d8d0ed;font-size:13px}
main{max-width:1100px;margin:28px auto;padding:0 18px}
.welcome{display:flex;justify-content:space-between;align-items:center;gap:15px;flex-wrap:wrap;margin-bottom:20px}
.welcome h2{margin:0 0 5px}.welcome p{margin:0;color:var(--muted)}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:14px;margin:20px 0}
.stat,.panel{background:white;border:1px solid var(--line);border-radius:14px;padding:18px;box-shadow:0 3px 12px #211b3508}
.stat span{color:var(--muted);font-size:13px}.stat strong{display:block;font-size:26px;margin-top:8px}
.panel h3{margin:0 0 15px}
.toolbar{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:15px}
input,select{padding:11px 12px;border:1px solid var(--line);border-radius:9px;font-size:14px;min-width:180px;flex:1}
button{border:0;border-radius:9px;padding:11px 15px;background:var(--accent);color:white;font-weight:bold;cursor:pointer}
button.secondary{background:var(--soft);color:var(--accent)}
table{width:100%;border-collapse:collapse;font-size:14px}th,td{text-align:left;padding:12px 9px;border-bottom:1px solid var(--line)}th{color:var(--muted);font-weight:600}
.pill{background:#eee8ff;color:#5b21b6;border-radius:30px;padding:5px 9px;font-size:12px}
footer{text-align:center;color:var(--muted);font-size:12px;padding:25px}
@media(max-width:600px){table{font-size:12px}th,td{padding:9px 5px}.hide-mobile{display:none}}
</style>
</head>
<body>
<header>
 <div><h1>Moda Store</h1><p>Sistema de gestión de tienda de ropa</p></div>
 <span class="pill">Panel de administración</span>
</header>
<main>
 <section class="welcome">
  <div><h2>Resumen general</h2><p>Consulta tus productos e inventario en un solo lugar.</p></div>
  <button onclick="addProduct()">+ Agregar producto</button>
 </section>
 <section class="stats">
  <div class="stat"><span>Productos registrados</span><strong id="totalProducts">4</strong></div>
  <div class="stat"><span>Unidades en inventario</span><strong id="totalStock">39</strong></div>
  <div class="stat"><span>Productos con pocas unidades</span><strong id="lowStock">1</strong></div>
 </section>
 <section class="panel">
  <h3>Inventario de productos</h3>
  <div class="toolbar">
   <input id="search" placeholder="Buscar por nombre o categoría..." oninput="render()">
   <select id="category" onchange="render()"><option value="">Todas las categorías</option><option>Camisas</option><option>Pantalones</option><option>Vestidos</option><option>Accesorios</option></select>
  </div>
  <div style="overflow-x:auto">
   <table><thead><tr><th>Producto</th><th>Categoría</th><th class="hide-mobile">Talla</th><th>Precio</th><th>Unidades</th><th>Estado</th></tr></thead><tbody id="products"></tbody></table>
  </div>
 </section>
 <p style="color:#697086;font-size:12px;margin-top:12px">Prototipo académico: los datos de ejemplo se muestran únicamente para demostrar la interfaz. No procesa pagos ni guarda información en un servidor.</p>
</main>
<footer>Moda Store · Prototipo de Ingeniería de Software II</footer>
<script>
let items=[
 {name:"Camiseta básica",cat:"Camisas",size:"S / M / L",price:35000,qty:15},
 {name:"Jean clásico",cat:"Pantalones",size:"28 -  zap  36",price:85000,qty:8},
 {name:"Vestido casual",cat:"Vestidos",size:"S / M",price:95000,qty:2},
 {name:"Gorra urbana",cat:"Accesorios",size:"Única",price:30000,qty:14}
];
function money(n){return "$"+n.toLocaleString("es-CO")}
function render(){
 const q=document.getElementById("search").value.toLowerCase();
 const c=document.getElementById("category").value;
 const shown=items.filter(x=>(x.name.toLowerCase().includes(q)||x.cat.toLowerCase().includes(q))&&(!c||x.cat===c));
 document.getElementById("products").innerHTML=shown.map(x=>`<tr><td>${x.name}</td><td>${x.cat}</td><td class="hide-mobile">${x.size}</td><td>${money(x.price)}</td><td>${x.qty}</td><td><span class="pill">${x.qty<=3?"Stock bajo":"Disponible"}</span></td></tr>`).join("")||'<tr><td colspan="6">No se encontraron productos.</td></tr>';
 document.getElementById("totalProducts").textContent=items.length;
 document.getElementById("totalStock").textContent=items.reduce((a,x)=>a+x.qty,0);
 document.getElementById("lowStock").textContent=items.filter(x=>x.qty<=3).length;
}
function addProduct(){
 const name=prompt("Nombre del producto:");
 if(!name||!name.trim())return;
 const cat=prompt("Categoría (Camisas, Pantalones, Vestidos o Accesorios):","Camisas")||"Camisas";
 const price=Number(prompt("Precio en pesos colombianos:","40000"));
 const qty=Number(prompt("Cantidad disponible:","5"));
 if(!Number.isFinite(price)||price<0||!Number.isInteger(qty)||qty<0){alert("Ingresa un precio y una cantidad válidos.");return}
 items.push({name:name.trim(),cat:cat.trim(),size:"Por definir",price,qty});render();
}
render();
</script>
</body>
</html>'''
path = Path("/mnt/data/moda_store_prototipo.html")
path.write_text(html, encoding="utf-8")
print(f"Archivo creado: {path}")
