<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🎯 Training Center</title>




<style>
@import url('https://fonts.googleapis.com/css2?family=Tajawal:wght@400;700;900&display=swap');




:root {
  --primary:#0d9488;
  --secondary:#14b8a6;
  --success:#10b981;
  --danger:#ef4444;
  --warning:#facc15;
  --bg:#1f2937;
  --card:#374151;
  --text:#f9fafb;
  --text-dim:#9ca3af;
}




* {
  margin:0;
  padding:0;
  box-sizing:border-box;
}




body {
  font-family:'Tajawal', sans-serif;
  background:var(--bg);
  color:var(--text);
  min-height:100vh;
}




.centered {
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
}




.card {
  background:var(--card);
  padding:40px;
  border-radius:20px;
  width:90%;
  max-width:450px;
  text-align:center;
}




input {
  width:100%;
  padding:15px;
  margin-top:20px;
  border-radius:12px;
  border:none;
  background:#111827;
  color:#fff;
  text-align:center;
}




button {
  margin-top:25px;
  padding:15px;
  width:100%;
  border:none;
  border-radius:12px;
  background:linear-gradient(135deg,var(--primary),var(--secondary));
  color:#fff;
  font-weight:bold;
  cursor:pointer;
}




#dashboard {
  display:none;
  max-width:1200px;
  margin:0 auto;
  padding:20px;
}




.header {
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:25px;
}




.info-grid {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:20px;
  margin-bottom:25px;
}




.info-card {
  background:rgba(55,65,81,.6);
  padding:20px;
  border-radius:16px;
  border:1px solid rgba(13,148,136,.2);
}




.phase-box {
  background: rgba(55,65,81,.6);
  border-radius: 16px;
  padding: 20px;
  margin-bottom: 20px;
  transition: all 0.3s ease; 
}


.phase-box:hover {
  background: rgba(55,65,81,0.9); 
  transform: scale(1.01);        
  box-shadow: 0 10px 20px rgba(0,0,0,0.3); 
}





.phase-top {
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:15px;
}




.phase-title {
  font-weight:900;
}




.progress-container {
  background:#111827;
  height:20px;
  border-radius:10px;
  overflow:hidden;
  margin-bottom:15px;
}




.progress-bar {
  height:100%;
  background:linear-gradient(90deg,var(--primary),var(--secondary));
  width:0%;
  transition:.8s;
  display:flex;
  align-items:center;
  justify-content:center;
  color:#fff;
  font-weight:bold;
}




.task-row {
  display:flex;
  align-items:center;
  padding:8px;
  margin-bottom:6px;
  background:#111827;
  border-radius:8px;
}




.task-icon {
  width:30px;
  text-align:center;
}




.task-completed {
  color:var(--success);
  font-weight:bold;
}




.task-pending {
  color:var(--text-dim);
}
  #status-alert{
  min-height:60px;
}




</style>
</head>




<body>




<!-- LOGIN -->
<div id="login-section" class="centered">
  <div class="card">
    <h2>🎯 Training Center</h2>
    <input id="nid-input" placeholder="Enter National ID">
    <button onclick="login()">View Progress ➡</button>
    <div id="loading" style="margin-top:10px;display:none;">⏳ Loading...</div>
  </div>
</div>




<!-- DASHBOARD -->
<div id="dashboard">
  <div class="header">
    <h3>Welcome, <span id="user-name">Trainee</span></h3>
    <button onclick="logout()">⚠ Logout</button>
  </div>




  <div class="info-grid">
    <div class="info-card">👤 Name: <span id="display-name"></span></div>
    <div class="info-card">🆔 ID: <span id="national-id"></span></div>
    <div class="info-card">📅 Join Date: <span id="join-date"></span></div>
    <div class="info-card">⏱️ Training Days: <span id="training-days"></span></div>
    <div class="info-card">📊 Status: <span id="status-badge"></span></div>
    <div id="status-alert" class="info-card"
         style="display:none;justify-content:center;align-items:center;font-weight:bold;">
    </div>
  </div>




  <div id="phases"></div>
</div>




<script>
/* ================= CONFIG ================= */
const API = "https://script.google.com/macros/s/AKfycbzMntKRkLtqyMHQOth-MgS_NPR5uGyPaKed70Nf6A0OC44Q5iE1UDCO-mgPGa1W0TCE/exec";
const PHASE_ICONS = { phase1:"🟡", phase2:"🟠", phase3:"🟢" };




/* ================= LOGIN ================= */
function login() {
  const id = document.getElementById("nid-input").value.trim();
  if (!id) return alert("Enter ID");




  document.getElementById("loading").style.display = "block";




  fetch(API, {
    method:"POST",
    headers:{ "Content-Type":"text/plain" },
    body: JSON.stringify({ action:"load", nationalId:id })
  })
  .then(r => r.json())
  .then(res => {
    document.getElementById("loading").style.display = "none";
    if (res.status === "success") displayDashboard(res.data);
    else alert("ID not found");
  });
}




/* ================= DASHBOARD ================= */
function displayDashboard(data) {
  document.getElementById("login-section").style.display = "none";
  document.getElementById("dashboard").style.display = "block";




  document.getElementById("user-name").innerText = data.name;
  document.getElementById("display-name").innerText = data.name;
  document.getElementById("national-id").innerText = data.nationalId;
  document.getElementById("join-date").innerText = data.joinDate;
  document.getElementById("training-days").innerText = data.trainingDays;
  document.getElementById("status-badge").innerText = data.state || "-";




  renderAlert(data.state);
  renderPhases(data);
}




/* ================= ALERT ================= */
function renderAlert(state) {
  const alertBox = document.getElementById("status-alert");
  if (!alertBox) return;




  if (!state || !state.toString().trim()) {
    alertBox.style.display = "none";
    return;
  }




  const s = state.toString().trim().toLowerCase();
  alertBox.style.display = "flex";




  switch (s) {
    case "pass":
      alertBox.innerText = "✅ Passed - Congratulations!";
      alertBox.style.background = "rgba(16,185,129,.3)";
      alertBox.style.color = "#10b981";
      break;




    case "faild":
      alertBox.innerText = "❌ Failed - Contact Admin";
      alertBox.style.background = "rgba(239,68,68,.3)";
      alertBox.style.color = "#ef4444";
      break;




    case "drop out":
      alertBox.innerText = "🚪 Drop Out - Training Stopped";
      alertBox.style.background = "rgba(0,0,0,.0)";
      alertBox.style.color = "#9ca3af";
      break;




    case "p":
      alertBox.innerText = "Ready For Prodaction🔥";
      alertBox.style.background = "rgba(59, 130, 246, 0.3)";
      alertBox.style.color = "#3b82f6";
      break;


 case "pending":
      alertBox.innerText = "Pending - Keep going ⏳!";
      alertBox.style.background = "rgba(255, 255, 0, 0.3)";
      alertBox.style.color = "#FFFF00";
      break;
      
    default:
      alertBox.innerText = state;
      alertBox.style.background = "rgba(59,130,246,.3)";
      alertBox.style.color = "#3b82f6";
  }
}


/* ================= PHASES ================= */
function renderPhases(data) {
  const container = document.getElementById("phases");
  container.innerHTML = "";




  ["phase1","phase2","phase3"].forEach(p => {
    container.appendChild(
      createPhase(p, data.phases[p], data.trainers[p], PHASE_ICONS[p])
    );
  });
}




function createPhase(key, tasks, trainer, icon) {
  const box = document.createElement("div");
  box.className = "phase-box";




  const done = tasks.filter(t => t.done).length;
  const percent = tasks.length ? Math.round(done / tasks.length * 100) : 0;




  box.innerHTML = `
    <div class="phase-top">
      <span class="phase-title">${icon} ${key.toUpperCase()}</span>
      👨🏻‍💻 ${trainer || "Not Assigned"}
    </div>
    <div class="progress-container">
      <div class="progress-bar" style="width:${percent}%">${percent}%</div>
    </div>
  `;




  tasks.forEach(t => {
    const row = document.createElement("div");
    row.className = "task-row";
    row.innerHTML = `
      <div class="task-icon">${t.done ? "✅" : "⏳"}</div>
      <div class="${t.done ? "task-completed" : "task-pending"}">${t.name}</div>
    `;
    box.appendChild(row);
  });




  return box;
}




/* ================= LOGOUT ================= */
function logout() {
  document.getElementById("dashboard").style.display = "none";
  document.getElementById("login-section").style.display = "flex";
  document.getElementById("nid-input").value = "";
  document.getElementById("phases").innerHTML = "";
  document.getElementById("status-badge").innerText = "";
  document.getElementById("status-alert").style.display = "none";
}




/* ================= SIGNATURE GUARD ================= */
  
</script>


  </footer>
 <div style="opacity:.4;font-size:16px;text-align:center;margin:10px 0;user-select:none;"<h> Powered Py SV_Eslam Salah © 2025 </h</div>
</div>
 <div style="opacity:.4;font-size:16px;text-align:center;margin:10px 0;user-select:none;"<h> ENG_Mostafa Helal - AbdelRahman Omar </h</div>
  </footer>
</body>
</html>
