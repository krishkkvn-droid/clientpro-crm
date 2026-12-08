writing{variant="standard" title="ClientPro CRM – First Version" id="62841"}

<!DOCTYPE html><html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101827">
<title>ClientPro CRM</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#101827;color:#fff}
header{padding:22px;background:#172438;border-bottom:1px solid #34445b}
header h2{margin:0;color:#e8bd63}
header p{color:#aab5c5;margin-bottom:0}
main{padding:16px;max-width:900px;margin:auto}
.cards{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
.card{background:#1c2b40;padding:18px;border-radius:14px;border:1px solid #34445b}
.card small{color:#aab5c5}
.card h2{color:#e8bd63;margin:12px 0 0}
button{border:0;border-radius:9px;padding:12px;background:#d9ae57;color:#172438;font-weight:bold;cursor:pointer}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin:20px 0}
input,select,textarea{width:100%;padding:12px;margin:7px 0 14px;border:1px solid #43536a;border-radius:8px;background:#1c2b40;color:white}
label{color:#e8bd63}
.section{background:#172438;padding:18px;border-radius:14px;margin:18px 0}
.client{background:#1c2b40;padding:14px;margin:12px 0;border-radius:10px}
.client h3{color:#e8bd63;margin-top:0}
.client button{margin:5px 3px}
.hidden{display:none}
h3{color:#e8bd63}
.secondary{background:#34445b;color:white}
@media(min-width:650px){.cards{grid-template-columns:repeat(4,1fr)}}
</style>
</head>
<body>
<header>
<h2>CLIENTPRO CRM</h2>
<p>Smart Client & Follow-up Management</p>
</header><main>
<h3>Dashboard</h3>
<div class="cards">
<div class="card"><small>Total Clients</small><h2 id="total">0</h2></div>
<div class="card"><small>Interested</small><h2 id="interested">0</h2></div>
<div class="card"><small>Follow-ups Today</small><h2 id="today">0</h2></div>
<div class="card"><small>Converted</small><h2 id="converted">0</h2></div>
</div><div class="actions">
<button onclick="show('form')">+ Add Client</button>
<button onclick="show('list')">View Clients</button>
<button onclick="exportData()">Export Excel</button>
</div><div class="section hidden" id="form">
<h3>Add / Edit Client</h3>
<input type="hidden" id="editId">
<label>Client Name</label>
<input id="name" placeholder="Enter client name">
<label>Mobile Number</label>
<input id="mobile" type="tel" placeholder="Enter mobile number">
<label>Location</label>
<input id="location" placeholder="Enter location">
<label>Interested In</label>
<select id="product">
<option>SIP</option><option>Mutual Funds</option>
<option>Other Investments</option>
</select>
<label>Investment Budget (₹)</label>
<input id="budget" type="number" placeholder="Expected investment">
<label>Status</label>
<select id="status">
<option>New</option><option>Interested</option>
<option>Converted</option><option>Lost</option>
</select>
<label>Next Follow-up Date</label>
<input id="date" type="date">
<label>Discussion Notes</label>
<textarea id="notes" placeholder="Enter discussion notes"></textarea>
<button onclick="saveClient()">Save Client</button>
<button class="secondary" onclick="show('list')">Cancel</button>
</div><div class="section hidden" id="list">
<h3>Client Directory</h3>
<input id="search" placeholder="Search client..." oninput="render()">
<div id="clients"></div>
</div><div class="section">
<h3>Today's & Pending Follow-ups</h3>
<div id="reminders"></div>
</div>
</main><script>
let data=JSON.parse(localStorage.getItem('clientpro')||'[]');
const $=id=>document.getElementById(id);
function persist(){localStorage.setItem('clientpro',JSON.stringify(data));}
function show(id){$('form').classList.add('hidden');$('list').classList.add('hidden');$(id).classList.remove('hidden');if(id==='list')render();}
function saveClient(){
let name=$('name').value.trim(),mobile=$('mobile').value.trim();
if(!name||!mobile){alert('Enter client name and mobile number');return;}
let obj={id:$('editId').value||Date.now(),name,mobile,location:$('location').value,product:$('product').value,budget:$('budget').value,status:$('status').value,date:$('date').value,notes:$('notes').value};
let index=data.findIndex(x=>String(x.id)===String(obj.id));
if(index>=0)data[index]=obj;else data.push(obj);
persist();clearForm();update();show('list');
}
function clearForm(){['editId','name','mobile','location','budget','date','notes'].forEach(x=>$(x).value='');}
function editClient(id){
let c=data.find(x=>String(x.id)===String(id));if(!c)return;
show('form');
Object.keys(c).forEach(k=>{let el=$(k);if(el)el.value=c[k]??'';});
}
function deleteClient(id){
if(confirm('Delete this client?')){data=data.filter(x=>String(x.id)!==String(id));persist();update();render();}
}
function render(){
let q=$('search').value.toLowerCase();
$('clients').innerHTML=data.filter(c=>(c.name+' '+c.mobile).toLowerCase().includes(q)).map(c=>`
<div class="client">
<h3>${escapeHTML(c.name)}</h3>
<p>Mobile: ${escapeHTML(c.mobile)}</p>
<p>Location: ${escapeHTML(c.location)}</p>
<p>Product: ${escapeHTML(c.product)} | Status: ${escapeHTML(c.status)}</p>
<p>Budget: ₹${escapeHTML(c.budget)}</p>
<p>Follow-up: ${escapeHTML(c.date)}</p>
<p>Notes: ${escapeHTML(c.notes)}</p>
<button onclick="editClient('${c.id}')">Edit</button>
<button class="secondary" onclick="deleteClient('${c.id}')">Delete</button>
</div>`).join('')||'<p>No clients found.</p>';
}
function escapeHTML(v){return String(v??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
function update(){
let today=new Date().toLocaleDateString('en-CA');
$('total').textContent=data.length;
$('interested').textContent=data.filter(c=>c.status==='Interested').length;
$('converted').textContent=data.filter(c=>c.status==='Converted').length;
$('today').textContent=data.filter(c=>c.date===today).length;
$('reminders').innerHTML=data.filter(c=>c.date&&c.date<=today&&c.status!=='Converted'&&c.status!=='Lost').map(c=><div class="client"><b>${escapeHTML(c.name)}</b><p>${escapeHTML(c.mobile)}</p><p>Due: ${escapeHTML(c.date)}</p><button onclick="editClient('${c.id}')">Update</button></div>).join('')||'<p>No pending follow-ups.</p>';
}
function exportData(){
let rows=[['Name','Mobile','Location','Product','Budget','Status','Follow-up','Notes'],...data.map(c=>[c.name,c.mobile,c.location,c.product,c.budget,c.status,c.date,c.notes])];
let csv='\ufeff'+rows.map(r=>r.map(v=>'"'+String(v??'').replace(/"/g,'""')+'"').join(',')).join('\n');
let a=document.createElement('a');a.href=URL.createObjectURL(new Blob([csv],{type:'text/csv;charset=utf-8'}));a.download='ClientPro_Clients.csv';a.click();URL.revokeObjectURL(a.href);
}
update();
</script></body>
</html>writing{variant="standard" title="ClientPro CRM – First Version" id="62841"}
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101827">
<title>ClientPro CRM</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#101827;color:#fff}
header{padding:22px;background:#172438;border-bottom:1px solid #34445b}
header h2{margin:0;color:#e8bd63}
header p{color:#aab5c5;margin-bottom:0}
main{padding:16px;max-width:900px;margin:auto}
.cards{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
.card{background:#1c2b40;padding:18px;border-radius:14px;border:1px solid #34445b}
.card small{color:#aab5c5}
.card h2{color:#e8bd63;margin:12px 0 0}
button{border:0;border-radius:9px;padding:12px;background:#d9ae57;color:#172438;font-weight:bold;cursor:pointer}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin:20px 0}
input,select,textarea{width:100%;padding:12px;margin:7px 0 14px;border:1px solid #43536a;border-radius:8px;background:#1c2b40;color:white}
label{color:#e8bd63}
.section{background:#172438;padding:18px;border-radius:14px;margin:18px 0}
.client{background:#1c2b40;padding:14px;margin:12px 0;border-radius:10px}
.client h3{color:#e8bd63;margin-top:0}
.client button{margin:5px 3px}
.hidden{display:none}
h3{color:#e8bd63}
.secondary{background:#34445b;color:white}
@media(min-width:650px){.cards{grid-template-columns:repeat(4,1fr)}}
</style>
</head>
<body>
<header>
<h2>CLIENTPRO CRM</h2>
<p>Smart Client & Follow-up Management</p>
</header>

<main>
<h3>Dashboard</h3>
<div class="cards">
<div class="card"><small>Total Clients</small><h2 id="total">0</h2></div>
<div class="card"><small>Interested</small><h2 id="interested">0</h2></div>
<div class="card"><small>Follow-ups Today</small><h2 id="today">0</h2></div>
<div class="card"><small>Converted</small><h2 id="converted">0</h2></div>
</div>

<div class="actions">
<button onclick="show('form')">+ Add Client</button>
<button onclick="show('list')">View Clients</button>
<button onclick="exportData()">Export Excel</button>
</div>

<div class="section hidden" id="form">
<h3>Add / Edit Client</h3>
<input type="hidden" id="editId">
<label>Client Name</label>
<input id="name" placeholder="Enter client name">
<label>Mobile Number</label>
<input id="mobile" type="tel" placeholder="Enter mobile number">
<label>Location</label>
<input id="location" placeholder="Enter location">
<label>Interested In</label>
<select id="product">
<option>SIP</option><option>Mutual Funds</option>
<option>Other Investments</option>
</select>
<label>Investment Budget (₹)</label>
<input id="budget" type="number" placeholder="Expected investment">
<label>Status</label>
<select id="status">
<option>New</option><option>Interested</option>
<option>Converted</option><option>Lost</option>
</select>
<label>Next Follow-up Date</label>
<input id="date" type="date">
<label>Discussion Notes</label>
<textarea id="notes" placeholder="Enter discussion notes"></textarea>
<button onclick="saveClient()">Save Client</button>
<button class="secondary" onclick="show('list')">Cancel</button>
</div>

<div class="section hidden" id="list">
<h3>Client Directory</h3>
<input id="search" placeholder="Search client..." oninput="render()">
<div id="clients"></div>
</div>

<div class="section">
<h3>Today's & Pending Follow-ups</h3>
<div id="reminders"></div>
</div>
</main>

<script>
let data=JSON.parse(localStorage.getItem('clientpro')||'[]');
const $=id=>document.getElementById(id);
function persist(){localStorage.setItem('clientpro',JSON.stringify(data));}
function show(id){$('form').classList.add('hidden');$('list').classList.add('hidden');$(id).classList.remove('hidden');if(id==='list')render();}
function saveClient(){
let name=$('name').value.trim(),mobile=$('mobile').value.trim();
if(!name||!mobile){alert('Enter client name and mobile number');return;}
let obj={id:$('editId').value||Date.now(),name,mobile,location:$('location').value,product:$('product').value,budget:$('budget').value,status:$('status').value,date:$('date').value,notes:$('notes').value};
let index=data.findIndex(x=>String(x.id)===String(obj.id));
if(index>=0)data[index]=obj;else data.push(obj);
persist();clearForm();update();show('list');
}
function clearForm(){['editId','name','mobile','location','budget','date','notes'].forEach(x=>$(x).value='');}
function editClient(id){
let c=data.find(x=>String(x.id)===String(id));if(!c)return;
show('form');
Object.keys(c).forEach(k=>{let el=$(k);if(el)el.value=c[k]??'';});
}
function deleteClient(id){
if(confirm('Delete this client?')){data=data.filter(x=>String(x.id)!==String(id));persist();update();render();}
}
function render(){
let q=$('search').value.toLowerCase();
$('clients').innerHTML=data.filter(c=>(c.name+' '+c.mobile).toLowerCase().includes(q)).map(c=>`
<div class="client">
<h3>${escapeHTML(c.name)}</h3>
<p>Mobile: ${escapeHTML(c.mobile)}</p>
<p>Location: ${escapeHTML(c.location)}</p>
<p>Product: ${escapeHTML(c.product)} | Status: ${escapeHTML(c.status)}</p>
<p>Budget: ₹${escapeHTML(c.budget)}</p>
<p>Follow-up: ${escapeHTML(c.date)}</p>
<p>Notes: ${escapeHTML(c.notes)}</p>
<button onclick="editClient('${c.id}')">Edit</button>
<button class="secondary" onclick="deleteClient('${c.id}')">Delete</button>
</div>`).join('')||'<p>No clients found.</p>';
}
function escapeHTML(v){return String(v??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
function update(){
let today=new Date().toLocaleDateString('en-CA');
$('total').textContent=data.length;
$('interested').textContent=data.filter(c=>c.status==='Interested').length;
$('converted').textContent=data.filter(c=>c.status==='Converted').length;
$('today').textContent=data.filter(c=>c.date===today).length;
$('reminders').innerHTML=data.filter(c=>c.date&&c.date<=today&&c.status!=='Converted'&&c.status!=='Lost').map(c=><div class="client"><b>${escapeHTML(c.name)}</b><p>${escapeHTML(c.mobile)}</p><p>Due: ${escapeHTML(c.date)}</p><button onclick="editClient('${c.id}')">Update</button></div>).join('')||'<p>No pending follow-ups.</p>';
}
function exportData(){
let rows=[['Name','Mobile','Location','Product','Budget','Status','Follow-up','Notes'],...data.map(c=>
[c.name,c.mobile,c.location,c.product,c.budget,c.status,c.date,c.notes])];
let csv='\ufeff'+rows.map(r=>r.map(v=>'"'+String(v??'').replace(/"/g,'""')+'"').join(',')).join('\n');
let a=document.createElement('a');a.href=URL.createObjectURL(new Blob([csv],{type:'text/csv;charset=utf-8'}));a.download='ClientPro_Clients.csv';a.click();URL.revokeObjectURL(a.href);
}
update();
</script>
</body>
</html>
