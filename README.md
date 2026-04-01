[finanzas-personales (1).html](https://github.com/user-attachments/files/26393956/finanzas-personales.1.html)
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MisFinanzas</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;500;600;700;800&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #f8f6ff;
  --white: #ffffff;
  --surface2: #f3f0ff;
  --surface3: #ebe7ff;
  --border: #e8e2ff;
  --border2: #d5ccff;
  --text: #3b3358;
  --muted: #8b82ad;
  --dim: #b0a8cc;
  --income-color: #3dba8f;
  --income-bg: #edfaf4;
  --income-border: #b6edda;
  --expense-color: #d96882;
  --expense-bg: #fff0f3;
  --expense-border: #fbc4ce;
  --balance-color: #7b78e8;
  --accent: #7b78e8;
  --accent-bg: #efeefd;
  --accent-border: #cac8f8;
  --shadow: 0 2px 16px rgba(123,120,232,0.08);
  --shadow-md: 0 4px 28px rgba(123,120,232,0.14);
}
*{box-sizing:border-box;margin:0;padding:0;}
body{font-family:'Lato',sans-serif;background:var(--bg);color:var(--text);min-height:100vh;}

/* AUTH */
.auth-screen{min-height:100vh;display:flex;align-items:center;justify-content:center;background:linear-gradient(135deg,#f3f0ff 0%,#fce4ec 50%,#e8f5e9 100%);padding:1rem;}
.auth-card{background:var(--white);border-radius:24px;padding:2.5rem 2rem;width:100%;max-width:420px;box-shadow:var(--shadow-md);border:1px solid var(--border);}
.auth-logo{text-align:center;margin-bottom:1.75rem;}
.auth-logo-text{font-family:'Nunito',sans-serif;font-weight:800;font-size:2rem;letter-spacing:-1px;color:var(--accent);}
.auth-logo-text span{color:#f48fb1;}
.auth-logo-sub{font-size:0.82rem;color:var(--muted);margin-top:3px;}
.auth-tabs{display:grid;grid-template-columns:1fr 1fr;background:var(--surface2);border-radius:12px;padding:4px;gap:4px;margin-bottom:1.5rem;}
.auth-tab{padding:9px;border:none;border-radius:9px;background:transparent;font-family:'Nunito',sans-serif;font-size:0.85rem;font-weight:700;cursor:pointer;color:var(--muted);transition:all .15s;}
.auth-tab.active{background:var(--white);color:var(--accent);box-shadow:0 1px 8px rgba(123,120,232,0.12);}
.auth-form{display:flex;flex-direction:column;gap:.85rem;}
.auth-form-group{display:flex;flex-direction:column;gap:5px;}
.auth-label{font-size:.72rem;font-weight:700;letter-spacing:.05em;text-transform:uppercase;color:var(--muted);}
.auth-input{padding:11px 14px;border-radius:12px;border:1.5px solid var(--border);background:var(--surface2);color:var(--text);font-family:'Lato',sans-serif;font-size:.9rem;outline:none;transition:border-color .15s,background .15s;}
.auth-input:focus{border-color:var(--accent);background:var(--white);}
.auth-btn{padding:13px;border:none;border-radius:12px;background:linear-gradient(135deg,var(--accent) 0%,#a78bfa 100%);color:white;font-family:'Nunito',sans-serif;font-weight:800;font-size:.95rem;cursor:pointer;transition:opacity .15s,transform .1s;margin-top:4px;box-shadow:0 4px 14px rgba(123,120,232,.3);}
.auth-btn:hover{opacity:.92;}
.auth-btn:active{transform:scale(.99);}
.auth-error{background:var(--expense-bg);border:1px solid var(--expense-border);color:var(--expense-color);border-radius:10px;padding:9px 12px;font-size:.82rem;display:none;}
.auth-success{background:var(--income-bg);border:1px solid var(--income-border);color:var(--income-color);border-radius:10px;padding:9px 12px;font-size:.82rem;display:none;}

/* HEADER */
.app-header{background:var(--white);border-bottom:1px solid var(--border);padding:0 2rem;display:flex;align-items:center;justify-content:space-between;height:64px;position:sticky;top:0;z-index:100;box-shadow:0 1px 12px rgba(123,120,232,.06);}
.app-logo{font-family:'Nunito',sans-serif;font-weight:800;font-size:1.3rem;letter-spacing:-.5px;color:var(--accent);}
.app-logo span{color:#f48fb1;}
.header-right{display:flex;align-items:center;gap:10px;}
.user-chip{display:flex;align-items:center;gap:8px;background:var(--accent-bg);border:1px solid var(--accent-border);border-radius:20px;padding:5px 12px 5px 5px;}
.user-avatar{width:28px;height:28px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:'Nunito',sans-serif;font-weight:800;font-size:.72rem;color:white;background:linear-gradient(135deg,var(--accent),#a78bfa);flex-shrink:0;}
.user-name-chip{font-size:.8rem;font-weight:700;color:var(--accent);}
.logout-btn{padding:5px 12px;border-radius:8px;border:1px solid var(--border2);background:var(--white);color:var(--muted);font-size:.78rem;font-weight:600;cursor:pointer;font-family:'Lato',sans-serif;transition:all .15s;}
.logout-btn:hover{background:var(--expense-bg);color:var(--expense-color);border-color:var(--expense-border);}
.nav-tabs{display:flex;gap:2px;}
.nav-tab{padding:6px 15px;border-radius:8px;border:none;background:transparent;color:var(--muted);font-family:'Nunito',sans-serif;font-size:.82rem;font-weight:700;cursor:pointer;transition:all .15s;}
.nav-tab:hover{background:var(--surface2);color:var(--text);}
.nav-tab.active{background:var(--accent-bg);color:var(--accent);}
.period-switcher{display:flex;gap:3px;background:var(--surface2);border-radius:10px;padding:3px;}
.period-btn{padding:5px 11px;border-radius:8px;border:none;background:transparent;color:var(--muted);font-size:.75rem;font-weight:700;cursor:pointer;font-family:'Nunito',sans-serif;transition:all .15s;}
.period-btn.active{background:var(--white);color:var(--accent);box-shadow:0 1px 6px rgba(123,120,232,.12);}

/* LAYOUT */
.app-body{max-width:1300px;margin:0 auto;padding:2rem;}
.tab-panel{display:none;}
.tab-panel.active{display:block;}

/* WELCOME */
.welcome-banner{background:linear-gradient(135deg,var(--accent-bg) 0%,#fce4ec 100%);border:1px solid var(--accent-border);border-radius:18px;padding:1.25rem 1.5rem;margin-bottom:1.5rem;display:flex;align-items:center;gap:1rem;}
.welcome-avatar{width:46px;height:46px;border-radius:50%;background:linear-gradient(135deg,var(--accent),#a78bfa);display:flex;align-items:center;justify-content:center;font-family:'Nunito',sans-serif;font-weight:800;font-size:1.1rem;color:white;flex-shrink:0;}
.welcome-text{flex:1;}
.welcome-title{font-family:'Nunito',sans-serif;font-weight:800;font-size:1rem;color:var(--accent);}
.welcome-sub{font-size:.78rem;color:var(--muted);margin-top:2px;}

/* SUMMARY */
.summary-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-bottom:1.75rem;}
.summary-card{background:var(--white);border:1px solid var(--border);border-radius:18px;padding:1.25rem 1.5rem;box-shadow:var(--shadow);position:relative;overflow:hidden;}
.summary-card::before{content:'';position:absolute;top:0;left:0;right:0;height:3px;}
.summary-card.income::before{background:var(--income-color);}
.summary-card.expense::before{background:var(--expense-color);}
.summary-card.balance::before{background:var(--balance-color);}
.card-label{font-size:.72rem;font-weight:700;letter-spacing:.07em;text-transform:uppercase;color:var(--muted);margin-bottom:.5rem;}
.card-amount{font-family:'Nunito',sans-serif;font-weight:800;font-size:1.85rem;letter-spacing:-1px;line-height:1;}
.card-amount.income{color:var(--income-color);}
.card-amount.expense{color:var(--expense-color);}
.card-amount.balance{color:var(--balance-color);}
.card-sub{font-size:.72rem;color:var(--dim);margin-top:.4rem;}
.card-icon{position:absolute;top:1.25rem;right:1.25rem;font-size:1.4rem;opacity:.3;}

/* GRID */
.main-grid{display:grid;grid-template-columns:1fr 360px;gap:1.25rem;align-items:start;}

/* CARDS */
.chart-card{background:var(--white);border:1px solid var(--border);border-radius:18px;padding:1.5rem;margin-bottom:1.25rem;box-shadow:var(--shadow);}
.chart-title{font-family:'Nunito',sans-serif;font-weight:700;font-size:.88rem;color:var(--text);margin-bottom:1.25rem;display:flex;justify-content:space-between;align-items:center;}
.chart-title span{font-size:.73rem;color:var(--muted);font-family:'Lato',sans-serif;font-weight:400;}
.chart-wrap{position:relative;width:100%;}

/* CAT BARS */
.cat-bar-row{margin-bottom:.9rem;}
.cat-bar-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:6px;}
.cat-bar-name{display:flex;align-items:center;gap:8px;font-size:.82rem;color:var(--text);font-weight:500;}
.cat-dot{width:8px;height:8px;border-radius:50%;flex-shrink:0;}
.cat-bar-amount{font-size:.8rem;font-weight:700;color:var(--muted);}
.cat-bar-track{height:6px;background:var(--surface2);border-radius:999px;overflow:hidden;}
.cat-bar-fill{height:100%;border-radius:999px;transition:width .5s ease;}

/* FORM */
.form-card{background:var(--white);border:1px solid var(--border);border-radius:18px;padding:1.5rem;position:sticky;top:80px;box-shadow:var(--shadow);}
.form-title{font-family:'Nunito',sans-serif;font-weight:800;font-size:1rem;margin-bottom:1.25rem;color:var(--text);}
.type-toggle{display:grid;grid-template-columns:1fr 1fr;background:var(--surface2);border-radius:12px;padding:4px;gap:4px;margin-bottom:1rem;}
.type-btn{padding:8px;border:1.5px solid transparent;border-radius:9px;background:transparent;font-family:'Nunito',sans-serif;font-size:.82rem;font-weight:700;cursor:pointer;transition:all .15s;color:var(--muted);}
.type-btn.expense.active{background:var(--expense-bg);color:var(--expense-color);border-color:var(--expense-border);}
.type-btn.income.active{background:var(--income-bg);color:var(--income-color);border-color:var(--income-border);}
.type-btn:not(.active):hover{background:var(--white);color:var(--text);}
.form-group{margin-bottom:.85rem;}
.form-label{display:block;font-size:.72rem;font-weight:700;color:var(--muted);margin-bottom:5px;letter-spacing:.05em;text-transform:uppercase;}
.form-input,.form-select{width:100%;background:var(--surface2);border:1.5px solid var(--border);border-radius:10px;padding:10px 12px;color:var(--text);font-family:'Lato',sans-serif;font-size:.88rem;outline:none;transition:border-color .15s;-webkit-appearance:none;}
.form-input:focus,.form-select:focus{border-color:var(--accent);background:var(--white);}
.color-row{display:flex;gap:7px;flex-wrap:wrap;}
.color-swatch{width:24px;height:24px;border-radius:50%;border:2.5px solid transparent;cursor:pointer;transition:transform .15s;}
.color-swatch:hover{transform:scale(1.2);}
.color-swatch.selected{border-color:var(--text);}
.submit-btn{width:100%;padding:12px;border:none;border-radius:12px;background:linear-gradient(135deg,var(--accent) 0%,#a78bfa 100%);color:white;font-family:'Nunito',sans-serif;font-weight:800;font-size:.9rem;cursor:pointer;transition:opacity .15s,transform .1s;margin-top:4px;box-shadow:0 3px 12px rgba(123,120,232,.25);}
.submit-btn:hover{opacity:.9;}
.submit-btn:active{transform:scale(.99);}

/* TXNS */
.txn-list{display:flex;flex-direction:column;gap:0;}
.txn-item{display:flex;align-items:center;gap:12px;padding:11px 0;border-bottom:1px solid var(--border);}
.txn-item:last-child{border-bottom:none;}
.txn-icon{width:38px;height:38px;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:1rem;flex-shrink:0;}
.txn-info{flex:1;min-width:0;}
.txn-name{font-size:.84rem;font-weight:600;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;color:var(--text);}
.txn-meta{font-size:.7rem;color:var(--dim);margin-top:1px;}
.txn-tag{font-size:.67rem;padding:2px 8px;border-radius:6px;font-weight:700;flex-shrink:0;font-family:'Nunito',sans-serif;}
.txn-amount{font-family:'Nunito',sans-serif;font-weight:800;font-size:.9rem;text-align:right;flex-shrink:0;}
.txn-amount.income{color:var(--income-color);}
.txn-amount.expense{color:var(--expense-color);}
.txn-del{background:none;border:none;color:var(--dim);cursor:pointer;font-size:.72rem;padding:4px 6px;border-radius:6px;opacity:0;transition:opacity .15s;flex-shrink:0;}
.txn-item:hover .txn-del{opacity:1;}
.txn-del:hover{color:var(--expense-color);background:var(--expense-bg);}

/* MISC */
.section-header{display:flex;align-items:center;justify-content:space-between;margin-bottom:1rem;}
.section-title{font-family:'Nunito',sans-serif;font-weight:800;font-size:.9rem;color:var(--text);}
.badge{background:var(--surface2);color:var(--muted);font-size:.7rem;padding:2px 9px;border-radius:20px;font-weight:700;font-family:'Nunito',sans-serif;}
.filter-bar{display:flex;gap:8px;margin-bottom:1rem;flex-wrap:wrap;}
.filter-chip{padding:5px 13px;border-radius:20px;border:1px solid var(--border2);background:var(--white);color:var(--muted);font-size:.75rem;font-weight:700;cursor:pointer;font-family:'Nunito',sans-serif;transition:all .15s;box-shadow:var(--shadow);}
.filter-chip.active{border-color:var(--accent);color:var(--accent);background:var(--accent-bg);}
.filter-chip:hover:not(.active){color:var(--text);}
.empty-state{text-align:center;padding:2rem 1rem;color:var(--dim);font-size:.84rem;}
.empty-state-emoji{font-size:2rem;margin-bottom:.5rem;}
.reports-grid{display:grid;grid-template-columns:1fr 1fr;gap:1.25rem;margin-bottom:1.25rem;}
.donut-legend{display:flex;flex-wrap:wrap;gap:8px 14px;margin-top:1rem;}
.donut-leg-item{display:flex;align-items:center;gap:6px;font-size:.73rem;color:var(--muted);}
.donut-leg-dot{width:8px;height:8px;border-radius:2px;flex-shrink:0;}
.cat-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:1rem;}
.cat-mgmt-card{background:var(--white);border:1px solid var(--border);border-radius:14px;padding:1rem 1.25rem;display:flex;align-items:center;gap:12px;box-shadow:var(--shadow);}
.cat-mgmt-icon{width:38px;height:38px;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:1rem;flex-shrink:0;}
.cat-mgmt-info{flex:1;}
.cat-mgmt-name{font-size:.84rem;font-weight:700;color:var(--text);}
.cat-mgmt-type{font-size:.7rem;color:var(--dim);margin-top:2px;}

@media(max-width:900px){
  .main-grid{grid-template-columns:1fr;}
  .summary-grid{grid-template-columns:1fr;}
  .reports-grid{grid-template-columns:1fr;}
  .app-header{flex-wrap:wrap;height:auto;padding:.75rem 1rem;gap:.5rem;}
  .nav-tabs{order:3;width:100%;}
  .header-right{flex-wrap:wrap;}
  .app-body{padding:1rem;}
}
</style>
</head>
<body>

<!-- AUTH -->
<div id="auth-screen" class="auth-screen">
  <div class="auth-card">
    <div class="auth-logo">
      <div class="auth-logo-text">mis<span>finanzas</span></div>
      <div class="auth-logo-sub">Controla tus ingresos y gastos personales 🌸</div>
    </div>
    <div class="auth-tabs">
      <button class="auth-tab active" id="tab-login-btn" onclick="showAuthTab('login')">Iniciar sesión</button>
      <button class="auth-tab" id="tab-register-btn" onclick="showAuthTab('register')">Registrarse</button>
    </div>
    <div id="login-form">
      <div class="auth-form">
        <div id="login-error" class="auth-error"></div>
        <div class="auth-form-group">
          <label class="auth-label">Usuario</label>
          <input class="auth-input" id="login-user" placeholder="tu_usuario" autocomplete="username">
        </div>
        <div class="auth-form-group">
          <label class="auth-label">Contraseña</label>
          <input type="password" class="auth-input" id="login-pass" placeholder="••••••••" autocomplete="current-password">
        </div>
        <button class="auth-btn" onclick="doLogin()">Entrar a mi cuenta ✨</button>
      </div>
    </div>
    <div id="register-form" style="display:none">
      <div class="auth-form">
        <div id="register-error" class="auth-error"></div>
        <div id="register-success" class="auth-success"></div>
        <div class="auth-form-group">
          <label class="auth-label">Nombre completo</label>
          <input class="auth-input" id="reg-name" placeholder="ej. María García">
        </div>
        <div class="auth-form-group">
          <label class="auth-label">Nombre de usuario</label>
          <input class="auth-input" id="reg-user" placeholder="ej. maria123 (sin espacios)" autocomplete="username">
        </div>
        <div class="auth-form-group">
          <label class="auth-label">Contraseña</label>
          <input type="password" class="auth-input" id="reg-pass" placeholder="mínimo 4 caracteres" autocomplete="new-password">
        </div>
        <div class="auth-form-group">
          <label class="auth-label">Confirmar contraseña</label>
          <input type="password" class="auth-input" id="reg-pass2" placeholder="repite tu contraseña" autocomplete="new-password">
        </div>
        <button class="auth-btn" onclick="doRegister()">Crear mi cuenta 🎉</button>
      </div>
    </div>
  </div>
</div>

<!-- APP -->
<div id="app" style="display:none">
  <header class="app-header">
    <div class="app-logo">mis<span>finanzas</span></div>
    <nav class="nav-tabs">
      <button class="nav-tab active" onclick="switchTab('dashboard',this)">Dashboard</button>
      <button class="nav-tab" onclick="switchTab('transactions',this)">Transacciones</button>
      <button class="nav-tab" onclick="switchTab('reports',this)">Reportes</button>
      <button class="nav-tab" onclick="switchTab('categories',this)">Categorías</button>
    </nav>
    <div class="header-right">
      <div class="period-switcher">
        <button class="period-btn active" onclick="setPeriod('week',this)">Semana</button>
        <button class="period-btn" onclick="setPeriod('month',this)">Mes</button>
        <button class="period-btn" onclick="setPeriod('all',this)">Todo</button>
      </div>
      <div class="user-chip">
        <div class="user-avatar" id="header-avatar"></div>
        <span class="user-name-chip" id="header-name"></span>
      </div>
      <button class="logout-btn" onclick="doLogout()">Salir</button>
    </div>
  </header>

  <div class="app-body">

    <!-- DASHBOARD -->
    <div class="tab-panel active" id="tab-dashboard">
      <div class="welcome-banner">
        <div class="welcome-avatar" id="welcome-avatar"></div>
        <div class="welcome-text">
          <div class="welcome-title" id="welcome-title">¡Hola!</div>
          <div class="welcome-sub" id="welcome-sub">Aquí tienes el resumen de tus finanzas</div>
        </div>
      </div>
      <div class="summary-grid">
        <div class="summary-card income"><div class="card-icon">💚</div><div class="card-label">Ingresos</div><div class="card-amount income" id="total-income">$0</div><div class="card-sub" id="income-count">0 transacciones</div></div>
        <div class="summary-card expense"><div class="card-icon">🌸</div><div class="card-label">Gastos</div><div class="card-amount expense" id="total-expense">$0</div><div class="card-sub" id="expense-count">0 transacciones</div></div>
        <div class="summary-card balance"><div class="card-icon">✨</div><div class="card-label">Balance</div><div class="card-amount balance" id="total-balance">$0</div><div class="card-sub" id="balance-sub">Periodo actual</div></div>
      </div>
      <div class="main-grid">
        <div>
          <div class="chart-card">
            <div class="chart-title">Flujo de dinero <span id="chart-period-label">esta semana</span></div>
            <div class="chart-wrap" style="height:220px"><canvas id="flowChart"></canvas></div>
          </div>
          <div class="chart-card">
            <div class="chart-title">Gastos por categoría <span>top categorías</span></div>
            <div id="category-bars"></div>
          </div>
          <div class="chart-card">
            <div class="section-header"><div class="section-title">Transacciones recientes</div><span class="badge" id="txn-badge">0</span></div>
            <div class="txn-list" id="recent-txns"></div>
          </div>
        </div>
        <div>
          <div class="form-card">
            <div class="form-title">+ Nueva transacción</div>
            <div class="type-toggle">
              <button class="type-btn expense active" id="btn-expense" onclick="setType('expense')">💸 Gasto</button>
              <button class="type-btn income" id="btn-income" onclick="setType('income')">💰 Ingreso</button>
            </div>
            <div class="form-group"><label class="form-label">Descripción</label><input class="form-input" id="f-desc" placeholder="ej. Mercado semanal"></div>
            <div class="form-group"><label class="form-label">Monto</label><input type="number" class="form-input" id="f-amount" placeholder="0.00" min="0" step="0.01"></div>
            <div class="form-group"><label class="form-label">Categoría</label><select class="form-select" id="f-category"></select></div>
            <div class="form-group"><label class="form-label">Etiqueta</label><input class="form-input" id="f-tag" placeholder="ej. Fijo mensual"></div>
            <div class="form-group"><label class="form-label">Color</label><div class="color-row" id="color-picker"></div></div>
            <div class="form-group"><label class="form-label">Fecha</label><input type="date" class="form-input" id="f-date"></div>
            <button class="submit-btn" onclick="addTransaction()">Agregar transacción</button>
          </div>
        </div>
      </div>
    </div>

    <!-- TRANSACTIONS -->
    <div class="tab-panel" id="tab-transactions">
      <div class="section-header"><div class="section-title">Todas las transacciones</div><span class="badge" id="all-txn-badge">0</span></div>
      <div class="filter-bar">
        <button class="filter-chip active" onclick="filterTxns('all',this)">Todas</button>
        <button class="filter-chip" onclick="filterTxns('income',this)">Ingresos</button>
        <button class="filter-chip" onclick="filterTxns('expense',this)">Gastos</button>
      </div>
      <div class="chart-card"><div class="txn-list" id="all-txns"></div></div>
    </div>

    <!-- REPORTS -->
    <div class="tab-panel" id="tab-reports">
      <div class="reports-grid">
        <div class="chart-card"><div class="chart-title">Gastos por categoría</div><div class="chart-wrap" style="height:240px"><canvas id="donutChart"></canvas></div><div class="donut-legend" id="donut-legend"></div></div>
        <div class="chart-card"><div class="chart-title">Ingresos vs Gastos (mensual)</div><div class="chart-wrap" style="height:240px"><canvas id="monthChart"></canvas></div></div>
      </div>
      <div class="chart-card"><div class="chart-title">Evolución del balance</div><div class="chart-wrap" style="height:200px"><canvas id="balanceChart"></canvas></div></div>
    </div>

    <!-- CATEGORIES -->
    <div class="tab-panel" id="tab-categories">
      <div class="section-header"><div class="section-title">Gestión de categorías</div><button class="filter-chip" onclick="showAddCatForm()">+ Nueva categoría</button></div>
      <div id="add-cat-form" style="display:none;margin-bottom:1.25rem;">
        <div class="chart-card" style="max-width:400px">
          <div class="form-title" style="margin-bottom:1rem">Nueva categoría</div>
          <div class="form-group"><label class="form-label">Nombre</label><input class="form-input" id="cat-name" placeholder="ej. Restaurantes"></div>
          <div class="form-group"><label class="form-label">Tipo</label><select class="form-select" id="cat-type"><option value="expense">Gasto</option><option value="income">Ingreso</option></select></div>
          <div class="form-group"><label class="form-label">Emoji</label><input class="form-input" id="cat-emoji" placeholder="ej. 🍕" maxlength="2"></div>
          <div class="form-group"><label class="form-label">Color</label><div class="color-row" id="cat-color-picker"></div></div>
          <button class="submit-btn" onclick="addCategory()">Guardar categoría</button>
        </div>
      </div>
      <div class="cat-grid" id="cat-grid"></div>
    </div>
  </div>
</div>

<script>
const COLORS=['#b39ddb','#80cbc4','#f48fb1','#ffb99a','#81d4fa','#ffe082','#a5d6a7','#ef9a9a','#ce93d8','#80deea'];
const DEFAULT_CATS=[
  {id:'c1',name:'Internet',type:'expense',emoji:'📡',color:'#81d4fa'},
  {id:'c2',name:'Mercado',type:'expense',emoji:'🛒',color:'#a5d6a7'},
  {id:'c3',name:'Transporte',type:'expense',emoji:'🚌',color:'#ffb99a'},
  {id:'c4',name:'Servicios',type:'expense',emoji:'💡',color:'#ffe082'},
  {id:'c5',name:'Salud',type:'expense',emoji:'🏥',color:'#ef9a9a'},
  {id:'c6',name:'Ocio',type:'expense',emoji:'🎮',color:'#b39ddb'},
  {id:'c7',name:'Ropa',type:'expense',emoji:'👗',color:'#ce93d8'},
  {id:'c8',name:'Alimentación',type:'expense',emoji:'🍽️',color:'#f48fb1'},
  {id:'c9',name:'Salario',type:'income',emoji:'💼',color:'#80cbc4'},
  {id:'c10',name:'Freelance',type:'income',emoji:'💻',color:'#81d4fa'},
  {id:'c11',name:'Otro ingreso',type:'income',emoji:'💰',color:'#a5d6a7'},
];

let currentUser=null;
let state={transactions:[],categories:[],currentType:'expense',selectedColor:'#ef9a9a',catSelectedColor:'#b39ddb',period:'week',txnFilter:'all'};
let flowCI,donutCI,monthCI,balanceCI;

function getUsers(){try{return JSON.parse(localStorage.getItem('mf_users')||'{}')}catch{return{}}}
function saveUsers(u){localStorage.setItem('mf_users',JSON.stringify(u))}
function getUserData(u){try{return JSON.parse(localStorage.getItem('mf_data_'+u)||'null')}catch{return null}}
function saveUserData(u,d){localStorage.setItem('mf_data_'+u,JSON.stringify(d))}

function showAuthTab(tab){
  document.getElementById('login-form').style.display=tab==='login'?'block':'none';
  document.getElementById('register-form').style.display=tab==='register'?'block':'none';
  document.getElementById('tab-login-btn').classList.toggle('active',tab==='login');
  document.getElementById('tab-register-btn').classList.toggle('active',tab==='register');
  ['login-error','register-error','register-success'].forEach(id=>document.getElementById(id).style.display='none');
}

function doLogin(){
  const username=document.getElementById('login-user').value.trim().toLowerCase();
  const password=document.getElementById('login-pass').value;
  const err=document.getElementById('login-error');
  if(!username||!password){showErr(err,'Completa todos los campos.');return;}
  const users=getUsers();
  if(!users[username]){showErr(err,'Usuario no encontrado. ¿Ya tienes cuenta?');return;}
  if(users[username].password!==btoa(password)){showErr(err,'Contraseña incorrecta.');return;}
  err.style.display='none';
  loginUser(username,users[username].name);
}

function doRegister(){
  const name=document.getElementById('reg-name').value.trim();
  const username=document.getElementById('reg-user').value.trim().toLowerCase();
  const pass=document.getElementById('reg-pass').value;
  const pass2=document.getElementById('reg-pass2').value;
  const err=document.getElementById('register-error');
  const ok=document.getElementById('register-success');
  err.style.display='none';ok.style.display='none';
  if(!name||!username||!pass||!pass2){showErr(err,'Completa todos los campos.');return;}
  if(!/^[a-z0-9_]{3,20}$/.test(username)){showErr(err,'El usuario solo puede tener letras minúsculas, números y _ (3-20 caracteres).');return;}
  if(pass.length<4){showErr(err,'La contraseña debe tener al menos 4 caracteres.');return;}
  if(pass!==pass2){showErr(err,'Las contraseñas no coinciden.');return;}
  const users=getUsers();
  if(users[username]){showErr(err,'Ese nombre de usuario ya está en uso.');return;}
  users[username]={name,password:btoa(pass),createdAt:new Date().toISOString()};
  saveUsers(users);
  ok.textContent='¡Cuenta creada exitosamente! Ya puedes iniciar sesión 🎉';
  ok.style.display='block';
  ['reg-name','reg-user','reg-pass','reg-pass2'].forEach(id=>document.getElementById(id).value='');
  setTimeout(()=>showAuthTab('login'),2000);
}

function showErr(el,msg){el.textContent=msg;el.style.display='block';}

function loginUser(username,name){
  currentUser={username,name};
  localStorage.setItem('mf_session',JSON.stringify({username,name}));
  const saved=getUserData(username);
  state.transactions=saved?.transactions||[];
  state.categories=saved?.categories||JSON.parse(JSON.stringify(DEFAULT_CATS));
  const initials=name.split(' ').map(w=>w[0]).join('').toUpperCase().slice(0,2);
  document.getElementById('header-avatar').textContent=initials;
  document.getElementById('header-name').textContent=name.split(' ')[0];
  document.getElementById('welcome-avatar').textContent=initials;
  document.getElementById('welcome-title').textContent='¡Hola, '+name.split(' ')[0]+'! 👋';
  document.getElementById('welcome-sub').textContent='Aquí tienes el resumen de tus finanzas — '+new Date().toLocaleDateString('es-ES',{weekday:'long',day:'numeric',month:'long'});
  document.getElementById('auth-screen').style.display='none';
  document.getElementById('app').style.display='block';
  document.getElementById('f-date').value=todayStr();
  buildColorPicker('color-picker','selectedColor');
  buildColorPicker('cat-color-picker','catSelectedColor');
  populateCategorySelect();
  renderAll();
  initCharts();
}

function doLogout(){
  save();currentUser=null;localStorage.removeItem('mf_session');
  state={transactions:[],categories:[],currentType:'expense',selectedColor:'#ef9a9a',catSelectedColor:'#b39ddb',period:'week',txnFilter:'all'};
  document.getElementById('app').style.display='none';
  document.getElementById('auth-screen').style.display='flex';
  document.getElementById('login-user').value='';
  document.getElementById('login-pass').value='';
  [flowCI,donutCI,monthCI,balanceCI].forEach(c=>{if(c)c.destroy();});
  flowCI=donutCI=monthCI=balanceCI=null;
  document.querySelectorAll('.tab-panel').forEach(p=>p.classList.remove('active'));
  document.getElementById('tab-dashboard').classList.add('active');
  document.querySelectorAll('.nav-tab').forEach((b,i)=>b.classList.toggle('active',i===0));
  document.querySelectorAll('.period-btn').forEach((b,i)=>b.classList.toggle('active',i===0));
  document.getElementById('chart-period-label').textContent='esta semana';
}

function save(){if(!currentUser)return;saveUserData(currentUser.username,{transactions:state.transactions,categories:state.categories});}
function todayStr(){return new Date().toISOString().split('T')[0];}

function buildColorPicker(cid,sk){
  const el=document.getElementById(cid);el.innerHTML='';
  COLORS.forEach(c=>{
    const s=document.createElement('div');
    s.className='color-swatch'+(state[sk]===c?' selected':'');
    s.style.background=c;
    s.onclick=()=>{state[sk]=c;el.querySelectorAll('.color-swatch').forEach(x=>x.classList.remove('selected'));s.classList.add('selected');};
    el.appendChild(s);
  });
}

function setType(t){
  state.currentType=t;
  document.getElementById('btn-expense').className='type-btn expense'+(t==='expense'?' active':'');
  document.getElementById('btn-income').className='type-btn income'+(t==='income'?' active':'');
  state.selectedColor=t==='expense'?'#ef9a9a':'#80cbc4';
  buildColorPicker('color-picker','selectedColor');
  populateCategorySelect();
}

function populateCategorySelect(){
  const sel=document.getElementById('f-category');
  sel.innerHTML=state.categories.filter(c=>c.type===state.currentType).map(c=>`<option value="${c.id}">${c.emoji} ${c.name}</option>`).join('');
}

function addTransaction(){
  const desc=document.getElementById('f-desc').value.trim();
  const amount=parseFloat(document.getElementById('f-amount').value);
  const catId=document.getElementById('f-category').value;
  const tag=document.getElementById('f-tag').value.trim();
  const date=document.getElementById('f-date').value;
  if(!desc||!amount||amount<=0||!catId||!date){alert('Completa descripción, monto, categoría y fecha.');return;}
  state.transactions.push({id:Date.now().toString(),type:state.currentType,desc,amount,catId,tag,color:state.selectedColor,date});
  save();
  document.getElementById('f-desc').value='';
  document.getElementById('f-amount').value='';
  document.getElementById('f-tag').value='';
  document.getElementById('f-date').value=todayStr();
  renderAll();updateCharts();
}

function setPeriod(p,btn){
  state.period=p;
  document.querySelectorAll('.period-btn').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
  const labels={week:'esta semana',month:'este mes',all:'todo el tiempo'};
  document.getElementById('chart-period-label').textContent=labels[p];
  renderAll();updateCharts();
}

function getFilteredTxns(){
  const now=new Date();
  return state.transactions.filter(t=>{
    const d=new Date(t.date+'T00:00:00');
    if(state.period==='week'){const ws=new Date(now);ws.setDate(now.getDate()-now.getDay());ws.setHours(0,0,0,0);return d>=ws;}
    if(state.period==='month')return d.getMonth()===now.getMonth()&&d.getFullYear()===now.getFullYear();
    return true;
  }).sort((a,b)=>b.date.localeCompare(a.date));
}

function renderAll(){renderSummary();renderRecentTxns();renderCategoryBars();renderAllTxns();renderCatGrid();}
function fmtMoney(n){return '$'+Math.round(n).toLocaleString('es-CO');}
function getCatById(id){return state.categories.find(c=>c.id===id)||{name:'Sin cat.',emoji:'•',color:'#b39ddb'};}

function txnHTML(t){
  const cat=getCatById(t.catId);
  const sign=t.type==='income'?'+':'-';
  const tagHTML=t.tag?`<span class="txn-tag" style="background:${t.color}33;color:${t.color}">${t.tag}</span>`:'';
  return `<div class="txn-item">
    <div class="txn-icon" style="background:${cat.color}30">${cat.emoji}</div>
    <div class="txn-info"><div class="txn-name">${t.desc}</div><div class="txn-meta">${cat.name} · ${t.date}</div></div>
    ${tagHTML}
    <div class="txn-amount ${t.type}">${sign}${fmtMoney(t.amount)}</div>
    <button class="txn-del" onclick="deleteTxn('${t.id}')" title="Eliminar">✕</button>
  </div>`;
}

function renderSummary(){
  const txns=getFilteredTxns();
  const income=txns.filter(t=>t.type==='income').reduce((s,t)=>s+t.amount,0);
  const expense=txns.filter(t=>t.type==='expense').reduce((s,t)=>s+t.amount,0);
  const balance=income-expense;
  document.getElementById('total-income').textContent=fmtMoney(income);
  document.getElementById('total-expense').textContent=fmtMoney(expense);
  document.getElementById('total-balance').textContent=fmtMoney(balance);
  document.getElementById('income-count').textContent=txns.filter(t=>t.type==='income').length+' transacciones';
  document.getElementById('expense-count').textContent=txns.filter(t=>t.type==='expense').length+' transacciones';
  document.getElementById('balance-sub').textContent=balance>=0?'Superávit 🎉':'Déficit ⚠️';
  document.getElementById('txn-badge').textContent=txns.length;
  document.getElementById('all-txn-badge').textContent=state.transactions.length;
}

function renderRecentTxns(){
  const txns=getFilteredTxns().slice(0,8);
  const el=document.getElementById('recent-txns');
  el.innerHTML=txns.length?txns.map(txnHTML).join(''):'<div class="empty-state"><div class="empty-state-emoji">🌱</div>No hay transacciones en este período</div>';
}

function renderCategoryBars(){
  const txns=getFilteredTxns().filter(t=>t.type==='expense');
  const catMap={};
  txns.forEach(t=>{catMap[t.catId]=(catMap[t.catId]||0)+t.amount;});
  const sorted=Object.entries(catMap).sort((a,b)=>b[1]-a[1]).slice(0,6);
  const maxVal=sorted[0]?.[1]||1;
  const el=document.getElementById('category-bars');
  if(!sorted.length){el.innerHTML='<div class="empty-state"><div class="empty-state-emoji">🌿</div>Sin datos de gastos aún</div>';return;}
  el.innerHTML=sorted.map(([catId,amount])=>{
    const cat=getCatById(catId);
    const pct=(amount/maxVal*100).toFixed(1);
    return `<div class="cat-bar-row"><div class="cat-bar-header"><div class="cat-bar-name"><span class="cat-dot" style="background:${cat.color}"></span>${cat.emoji} ${cat.name}</div><div class="cat-bar-amount">${fmtMoney(amount)}</div></div><div class="cat-bar-track"><div class="cat-bar-fill" style="width:${pct}%;background:${cat.color}"></div></div></div>`;
  }).join('');
}

function renderAllTxns(){
  let txns=[...state.transactions].sort((a,b)=>b.date.localeCompare(a.date));
  if(state.txnFilter!=='all')txns=txns.filter(t=>t.type===state.txnFilter);
  const el=document.getElementById('all-txns');
  el.innerHTML=txns.length?txns.map(txnHTML).join(''):'<div class="empty-state"><div class="empty-state-emoji">📋</div>No hay transacciones aún</div>';
}

function filterTxns(f,btn){
  state.txnFilter=f;
  document.querySelectorAll('.filter-chip').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
  renderAllTxns();
}

function deleteTxn(id){
  if(!confirm('¿Eliminar esta transacción?'))return;
  state.transactions=state.transactions.filter(t=>t.id!==id);
  save();renderAll();updateCharts();
}

function renderCatGrid(){
  document.getElementById('cat-grid').innerHTML=state.categories.map(c=>`<div class="cat-mgmt-card">
    <div class="cat-mgmt-icon" style="background:${c.color}30">${c.emoji}</div>
    <div class="cat-mgmt-info"><div class="cat-mgmt-name">${c.name}</div><div class="cat-mgmt-type">${c.type==='expense'?'💸 Gasto':'💰 Ingreso'}</div></div>
    <button class="txn-del" style="opacity:1" onclick="deleteCat('${c.id}')" title="Eliminar">✕</button>
  </div>`).join('');
}

function showAddCatForm(){
  const f=document.getElementById('add-cat-form');
  f.style.display=f.style.display==='none'?'block':'none';
}

function addCategory(){
  const name=document.getElementById('cat-name').value.trim();
  const type=document.getElementById('cat-type').value;
  const emoji=document.getElementById('cat-emoji').value.trim()||'📌';
  if(!name){alert('Ingresa un nombre.');return;}
  state.categories.push({id:'c'+Date.now(),name,type,emoji,color:state.catSelectedColor});
  save();renderAll();populateCategorySelect();
  document.getElementById('cat-name').value='';
  document.getElementById('cat-emoji').value='';
  document.getElementById('add-cat-form').style.display='none';
}

function deleteCat(id){
  if(!confirm('¿Eliminar esta categoría?'))return;
  state.categories=state.categories.filter(c=>c.id!==id);
  save();renderAll();populateCategorySelect();
}

function switchTab(t,btn){
  document.querySelectorAll('.tab-panel').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav-tab').forEach(b=>b.classList.remove('active'));
  document.getElementById('tab-'+t).classList.add('active');
  btn.classList.add('active');
  if(t==='reports')updateCharts();
}

function getFlowData(){
  const days=state.period==='week'?7:state.period==='month'?30:14;
  const labels=[],incomes=[],expenses=[];
  for(let i=days-1;i>=0;i--){
    const d=new Date();d.setDate(d.getDate()-i);
    const str=d.toISOString().split('T')[0];
    labels.push(d.toLocaleDateString('es-ES',{day:'2-digit',month:'short'}));
    const dt=state.transactions.filter(t=>t.date===str);
    incomes.push(dt.filter(t=>t.type==='income').reduce((s,t)=>s+t.amount,0));
    expenses.push(dt.filter(t=>t.type==='expense').reduce((s,t)=>s+t.amount,0));
  }
  return{labels,incomes,expenses};
}

function initCharts(){
  const{labels,incomes,expenses}=getFlowData();
  const cd={responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}}};
  const gc='rgba(123,120,232,0.07)',tc='#b0a8cc';

  flowCI=new Chart(document.getElementById('flowChart'),{type:'bar',data:{labels,datasets:[
    {label:'Ingresos',data:incomes,backgroundColor:'rgba(128,203,196,0.7)',borderRadius:5,borderSkipped:false},
    {label:'Gastos',data:expenses,backgroundColor:'rgba(244,143,177,0.7)',borderRadius:5,borderSkipped:false},
  ]},options:{...cd,scales:{
    x:{ticks:{color:tc,font:{size:10}},grid:{color:gc},border:{display:false}},
    y:{ticks:{color:tc,font:{size:10},callback:v=>v>=1000?'$'+(v/1000).toFixed(0)+'k':'$'+v},grid:{color:gc},border:{display:false}}
  }}});

  donutCI=new Chart(document.getElementById('donutChart'),{type:'doughnut',data:{labels:[],datasets:[{data:[],backgroundColor:[],borderWidth:2,borderColor:'#ffffff',hoverOffset:6}]},
    options:{...cd,cutout:'66%',plugins:{legend:{display:false},tooltip:{callbacks:{label:ctx=>' $'+ctx.raw.toLocaleString('es-CO')}}}}});

  monthCI=new Chart(document.getElementById('monthChart'),{type:'bar',data:{labels:[],datasets:[
    {label:'Ingresos',data:[],backgroundColor:'rgba(128,203,196,0.7)',borderRadius:5,borderSkipped:false},
    {label:'Gastos',data:[],backgroundColor:'rgba(244,143,177,0.7)',borderRadius:5,borderSkipped:false},
  ]},options:{...cd,scales:{
    x:{ticks:{color:tc,font:{size:10}},grid:{color:gc},border:{display:false}},
    y:{ticks:{color:tc,font:{size:10},callback:v=>v>=1000?'$'+(v/1000).toFixed(0)+'k':'$'+v},grid:{color:gc},border:{display:false}}
  }}});

  balanceCI=new Chart(document.getElementById('balanceChart'),{type:'line',data:{labels:[],datasets:[{
    label:'Balance',data:[],borderColor:'#b39ddb',backgroundColor:'rgba(179,157,219,0.1)',
    borderWidth:2.5,pointRadius:4,pointBackgroundColor:'#b39ddb',fill:true,tension:0.4
  }]},options:{...cd,scales:{
    x:{ticks:{color:tc,font:{size:10}},grid:{color:gc},border:{display:false}},
    y:{ticks:{color:tc,font:{size:10},callback:v=>v>=1000?'$'+(v/1000).toFixed(0)+'k':'$'+v},grid:{color:gc},border:{display:false}}
  }}});
  updateCharts();
}

function updateCharts(){
  if(!flowCI)return;
  const{labels,incomes,expenses}=getFlowData();
  flowCI.data.labels=labels;flowCI.data.datasets[0].data=incomes;flowCI.data.datasets[1].data=expenses;flowCI.update();

  const cem={};
  state.transactions.filter(t=>t.type==='expense').forEach(t=>{cem[t.catId]=(cem[t.catId]||0)+t.amount;});
  const sorted=Object.entries(cem).sort((a,b)=>b[1]-a[1]).slice(0,8);
  const dL=sorted.map(([id])=>{const c=getCatById(id);return c.emoji+' '+c.name;});
  const dD=sorted.map(([,v])=>v);
  const dC=sorted.map(([id])=>getCatById(id).color);
  donutCI.data.labels=dL;donutCI.data.datasets[0].data=dD;donutCI.data.datasets[0].backgroundColor=dC;donutCI.update();
  const tot=dD.reduce((s,v)=>s+v,0)||1;
  document.getElementById('donut-legend').innerHTML=dL.map((l,i)=>`<div class="donut-leg-item"><span class="donut-leg-dot" style="background:${dC[i]}"></span>${l} (${Math.round(dD[i]/tot*100)}%)</div>`).join('');

  const ml=[],mi=[],me=[];
  for(let i=5;i>=0;i--){
    const d=new Date();d.setMonth(d.getMonth()-i);
    const mo=d.getMonth(),yr=d.getFullYear();
    ml.push(d.toLocaleDateString('es-ES',{month:'short',year:'2-digit'}));
    const tx=state.transactions.filter(t=>{const td=new Date(t.date+'T00:00:00');return td.getMonth()===mo&&td.getFullYear()===yr;});
    mi.push(tx.filter(t=>t.type==='income').reduce((s,t)=>s+t.amount,0));
    me.push(tx.filter(t=>t.type==='expense').reduce((s,t)=>s+t.amount,0));
  }
  monthCI.data.labels=ml;monthCI.data.datasets[0].data=mi;monthCI.data.datasets[1].data=me;monthCI.update();

  const bl=[],bd=[];let rb=0;
  const as=[...state.transactions].sort((a,b)=>a.date.localeCompare(b.date));
  for(let i=29;i>=0;i--){
    const d=new Date();d.setDate(d.getDate()-i);
    const str=d.toISOString().split('T')[0];
    as.filter(t=>t.date===str).forEach(t=>{rb+=(t.type==='income'?1:-1)*t.amount;});
    if(i%5===0||i===0){bl.push(d.toLocaleDateString('es-ES',{day:'2-digit',month:'short'}));bd.push(rb);}
  }
  balanceCI.data.labels=bl;balanceCI.data.datasets[0].data=bd;balanceCI.update();
}

// Restaurar sesión al cargar la página
(function(){
  try{
    const s=localStorage.getItem('mf_session');
    if(s){const{username,name}=JSON.parse(s);loginUser(username,name);}
  }catch(e){}
})();

document.addEventListener('keydown',e=>{
  if(e.key!=='Enter')return;
  const as=document.getElementById('auth-screen');
  if(as.style.display==='none')return;
  if(document.getElementById('login-form').style.display!=='none')doLogin();
  else if(document.getElementById('register-form').style.display!=='none')doRegister();
});
</script>
</body>
</html>
