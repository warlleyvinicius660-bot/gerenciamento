<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#14211b">
<title>MyMoney - Controle Financeiro</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
:root{
  --bg:#f1f4ef;--surface:#fff;--ink:#14211b;--muted:#68766e;--line:#dfe5df;
  --accent:#1f6f50;--accent-ink:#fff;--in:#1f8a5f;--out:#c8443a;--soft:#e8efe9;
  color-scheme:light;
}
@media(prefers-color-scheme:dark){:root{
  --bg:#0e1511;--surface:#16201a;--ink:#e9f0ea;--muted:#93a399;--line:#26342b;
  --accent:#4cc38a;--accent-ink:#0e1511;--in:#4cc38a;--out:#f0766b;--soft:#1d2a22;
  color-scheme:dark;
}}
*{margin:0;padding:0;box-sizing:border-box}
body{font:15px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;background:var(--bg);color:var(--ink);min-height:100vh}
.num{font-variant-numeric:tabular-nums}
header{display:flex;justify-content:space-between;align-items:center;padding:16px max(5%,16px);border-bottom:1px solid var(--line)}
header h1{font-size:20px;letter-spacing:-.02em}
header h1 b{color:var(--accent)}
.who{display:flex;gap:12px;align-items:center;color:var(--muted);font-size:14px}
main{max-width:1000px;margin:auto;padding:24px 16px 40px}
[hidden]{display:none!important}
button,input,select{font:inherit;color:inherit}
input,select{width:100%;padding:11px 12px;border:1px solid var(--line);border-radius:8px;background:var(--surface)}
input:focus-visible,select:focus-visible,button:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
button{cursor:pointer;border:0;border-radius:8px;padding:11px 16px;font-weight:600;background:var(--accent);color:var(--accent-ink)}
button:hover{opacity:.9}button:disabled{opacity:.5;cursor:wait}
.ghost{background:transparent;color:var(--ink);border:1px solid var(--line)}
.link{background:none;color:var(--accent);padding:6px 0}
.panel{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:20px;margin-bottom:16px}
.panel h2{font-size:16px;margin-bottom:14px}
form{display:grid;gap:10px}
.auth{max-width:400px;margin:48px auto}
.auth h2{font-size:22px}.auth p{color:var(--muted);margin:6px 0 14px}
.msg{font-size:13px;color:var(--muted);min-height:18px;margin-top:8px}
/* resumo */
.top{display:flex;justify-content:space-between;align-items:flex-end;gap:16px;flex-wrap:wrap;margin-bottom:16px}
.hello{color:var(--muted)}
.months{display:flex;align-items:center;gap:6px}
.months button{padding:8px 12px}.months input{width:auto}
.hero{padding:26px 22px}
.hero small{color:var(--muted)}
.hero .big{font-size:clamp(34px,8vw,52px);font-weight:700;letter-spacing:-.03em;line-height:1.1;margin:4px 0 14px}
.split{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.split div{padding:12px 14px;border-radius:10px;background:var(--soft)}
.split small{display:block;color:var(--muted)}
.split strong{font-size:20px}
.pos{color:var(--in)}.neg{color:var(--out)}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.grid .panel{margin:0}
.cats{display:grid;gap:12px}
.cat .row{display:flex;justify-content:space-between;font-size:14px;margin-bottom:4px}
.bar{height:8px;background:var(--soft);border-radius:8px;overflow:hidden}
.bar i{display:block;height:100%;background:var(--out);border-radius:8px}
.seg{display:grid;grid-template-columns:1fr 1fr;gap:6px}
.seg button{background:var(--soft);color:var(--muted)}
.seg button[aria-pressed=true]{background:var(--accent);color:var(--accent-ink)}
.progress{height:12px;background:var(--soft);border-radius:12px;overflow:hidden;margin:14px 0 8px}
#bar{height:100%;width:0;background:var(--accent);transition:width .4s}
.filters{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:8px}
.filters input{flex:1;min-width:140px}.filters select{width:auto}
.wrap{overflow-x:auto}
table{width:100%;border-collapse:collapse;min-width:520px}
th,td{padding:11px 8px;border-bottom:1px solid var(--line);text-align:left;font-size:14px}
th{color:var(--muted);font-weight:500;font-size:13px}
td.v{text-align:right;white-space:nowrap;font-weight:600}
th:last-child,td:last-child{text-align:right}
.del{background:none;color:var(--muted);padding:6px 10px;font-weight:500}
.del:hover{color:var(--out)}
.empty{color:var(--muted);text-align:center;padding:24px 8px}
#toast{position:fixed;left:50%;bottom:20px;transform:translateX(-50%);background:var(--ink);color:var(--bg);padding:10px 16px;border-radius:10px;font-size:14px;max-width:90vw;z-index:9}
#toast.err{background:var(--out);color:#fff}
@media(max-width:700px){.grid{grid-template-columns:1fr}.grid .panel{margin-bottom:16px}}
@media(prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<header>
  <h1>My<b>Money</b></h1>
  <div class="who" id="who" hidden><span id="userName"></span><button class="ghost" id="logout">Sair</button></div>
</header>

<main>
<!-- LOGIN -->
<section id="auth" class="panel auth">
  <h2 id="authTitle">Entrar na sua conta</h2>
  <p>Controle seu dinheiro de qualquer lugar.</p>
  <form id="authForm">
    <input id="name" placeholder="Seu nome" maxlength="60" autocomplete="name" hidden>
    <input id="email" type="email" placeholder="E-mail" autocomplete="email" required>
    <input id="password" type="password" placeholder="Senha (mínimo 8 caracteres)" minlength="8" autocomplete="current-password" required>
    <button id="authButton" type="submit">Entrar</button>
  </form>
  <p class="msg" id="authMessage" role="status"></p>
  <button class="link" id="toggleAuth" type="button">Não tem conta? Cadastre-se</button>
</section>

<!-- APP -->
<section id="app" hidden>
  <div class="top">
    <div><h2 id="hello">Olá!</h2><p class="hello">Resumo do mês</p></div>
    <div class="months">
      <button class="ghost" id="prev" aria-label="Mês anterior">‹</button>
      <input type="month" id="month" aria-label="Mês">
      <button class="ghost" id="next" aria-label="Próximo mês">›</button>
    </div>
  </div>

  <section class="panel hero">
    <small>Saldo do mês</small>
    <div class="big num" id="balance">R$ 0,00</div>
    <div class="split">
      <div><small>Entradas</small><strong class="pos num" id="income">R$ 0,00</strong></div>
      <div><small>Despesas</small><strong class="neg num" id="expenses">R$ 0,00</strong></div>
    </div>
  </section>

  <div class="grid" style="margin-bottom:16px">
    <section class="panel">
      <h2>Nova movimentação</h2>
      <form id="tForm">
        <div class="seg" role="group" aria-label="Tipo">
          <button type="button" data-type="saida" aria-pressed="true">Gasto</button>
          <button type="button" data-type="entrada" aria-pressed="false">Recebimento</button>
        </div>
        <input id="description" placeholder="Descrição" maxlength="80" required>
        <input id="amount" type="number" inputmode="decimal" placeholder="Valor (R$)" min="0.01" max="999999999" step="0.01" required>
        <select id="category" aria-label="Categoria"></select>
        <input id="date" type="date" required>
        <button type="submit">Salvar movimentação</button>
      </form>
      <p class="msg" id="tMsg" role="status"></p>
    </section>

    <section class="panel">
      <h2>Gastos por categoria</h2>
      <div class="cats" id="cats"></div>
    </section>
  </div>

  <section class="panel">
    <h2>Minha meta</h2>
    <form id="gForm" class="split">
      <input id="goalName" placeholder="Nome da meta" maxlength="60" required style="grid-column:1/-1">
      <input id="goalTarget" type="number" inputmode="decimal" placeholder="Valor desejado" min="0.01" max="999999999" step="0.01" required>
      <input id="goalSaved" type="number" inputmode="decimal" placeholder="Quanto já guardou?" min="0" max="999999999" step="0.01" required>
      <button type="submit" style="grid-column:1/-1">Salvar meta</button>
    </form>
    <div class="progress"><div id="bar"></div></div>
    <p id="goalStatus" class="num">Nenhuma meta cadastrada.</p>
    <p class="msg" id="gMsg" role="status"></p>
  </section>

  <section class="panel">
    <div class="top" style="margin-bottom:8px">
      <h2 style="margin:0">Histórico</h2>
      <button class="ghost" id="csv" type="button">Baixar CSV</button>
    </div>
    <div class="filters">
      <input id="search" type="search" placeholder="Buscar descrição" aria-label="Buscar">
      <select id="typeFilter" aria-label="Filtrar por tipo">
        <option value="">Todos</option><option value="entrada">Entradas</option><option value="saida">Despesas</option>
      </select>
    </div>
    <div class="wrap">
      <table>
        <thead><tr><th>Descrição</th><th>Categoria</th><th>Data</th><th style="text-align:right">Valor</th><th></th></tr></thead>
        <tbody id="history"></tbody>
      </table>
    </div>
  </section>
</section>
</main>
<div id="toast" hidden role="status"></div>

<script>
/*
  SQL no Supabase (uma vez), para cada usuário ver só os próprios dados:
  create table transactions(id bigint generated always as identity primary key,
    user_id uuid not null default auth.uid() references auth.users, type text, description text,
    amount numeric, category text, date date);
  create table goals(user_id uuid primary key default auth.uid() references auth.users,
    name text, target numeric, saved numeric, updated_at timestamptz);
  alter table transactions enable row level security; alter table goals enable row level security;
  create policy own on transactions for all using (user_id=auth.uid()) with check (user_id=auth.uid());
  create policy own on goals for all using (user_id=auth.uid()) with check (user_id=auth.uid());
*/
const SUPABASE_URL = "COLOQUE_A_URL_DO_SEU_PROJETO";
const SUPABASE_KEY = "COLOQUE_SUA_CHAVE_ANON_PUBLIC";

const $ = id => document.getElementById(id);
const CATS = {
  entrada: ["Salário","Trabalho","Investimentos","Outros"],
  saida: ["Alimentação","Moradia","Transporte","Saúde","Educação","Lazer","Compras","Contas","Outros"]
};
const ok = SUPABASE_URL.startsWith("https://") && SUPABASE_KEY.length > 20 &&
  !SUPABASE_URL.includes("COLOQUE_") && !SUPABASE_KEY.includes("COLOQUE_");
const db = ok && window.supabase ? window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY) : null;
const local = !db;   // sem Supabase: modo local, dados salvos no navegador
const mem = {};
const store = {
  get(k) { try { return localStorage.getItem(k); } catch (e) { return mem[k] ?? null; } },
  set(k, v) { try { localStorage.setItem(k, v); } catch (e) { mem[k] = v; } }
};

let user = null, moves = [], goal = null, signup = false, tipo = "saida", lastId = null;

const brl = v => Number(v).toLocaleString("pt-BR", {style:"currency", currency:"BRL"});
const iso = d => d.getFullYear() + "-" + String(d.getMonth()+1).padStart(2,"0");
const say = (id, t) => $(id).textContent = t;
let tt;
function toast(t, err) {
  const el = $("toast");
  el.textContent = t; el.className = err ? "err" : ""; el.hidden = false;
  clearTimeout(tt); tt = setTimeout(() => el.hidden = true, 3200);
}

const now = new Date();
$("month").value = iso(now);
$("date").value = iso(now) + "-" + String(now.getDate()).padStart(2,"0");

/* ---------- categorias e tipo ---------- */
function fillCats() {
  $("category").replaceChildren(...CATS[tipo].map(c => new Option(c, c)));
}
document.querySelectorAll(".seg button").forEach(b => b.onclick = () => {
  tipo = b.dataset.type;
  document.querySelectorAll(".seg button").forEach(x => x.setAttribute("aria-pressed", x === b));
  fillCats();
});
fillCats();

/* ---------- login ---------- */
$("toggleAuth").onclick = () => {
  signup = !signup;
  $("name").hidden = !signup;
  $("name").required = signup;
  $("password").autocomplete = signup ? "new-password" : "current-password";
  $("authTitle").textContent = signup ? "Criar sua conta" : "Entrar na sua conta";
  $("authButton").textContent = signup ? "Cadastrar" : "Entrar";
  $("toggleAuth").textContent = signup ? "Já tem conta? Entrar" : "Não tem conta? Cadastre-se";
  say("authMessage", "");
};

function erroAuth(err) {
  const m = (err.message || "").toLowerCase();
  if (m.includes("invalid login")) return "E-mail ou senha incorretos.";
  if (m.includes("email not confirmed")) return "Confirme seu e-mail antes de entrar (veja a caixa de entrada e o spam).";
  if (m.includes("rate limit") || err.status === 429) return "Limite de e-mails do Supabase atingido. Aguarde cerca de 1 hora ou desative a confirmação de e-mail no painel.";
  if (m.includes("signups not allowed")) return "Cadastros estão desativados no painel do Supabase.";
  if (m.includes("invalid api key") || m.includes("apikey")) return "Chave do Supabase inválida. Confira a chave anon/public no código.";
  if (m.includes("failed to fetch")) return "Não consegui conectar ao Supabase. Confira a URL no código e sua internet.";
  if (m.includes("password")) return "Senha recusada: " + err.message;
  return err.message;
}

$("authForm").onsubmit = async e => {
  e.preventDefault();
  if (local) return entrarLocal();
  if (!ok) return say("authMessage", "Configure a URL e a chave do Supabase no código.");
  const email = $("email").value.trim(), password = $("password").value;
  $("authButton").disabled = true;
  try {
    if (signup) {
      const { data, error } = await db.auth.signUp({
        email, password, options: { data: { full_name: $("name").value.trim() } }
      });
      if (error) throw error;
      if (data.user && data.user.identities && data.user.identities.length === 0)
        say("authMessage", "Este e-mail já está cadastrado. Clique em \"Já tem conta? Entrar\".");
      else
        say("authMessage", data.session ? "Conta criada!" : "Cadastro feito! Abra o link enviado para o seu e-mail para ativar a conta.");
    } else {
      const { error } = await db.auth.signInWithPassword({ email, password });
      if (error) throw error;
    }
  } catch (err) {
    console.error(err);
    say("authMessage", erroAuth(err));
  } finally { $("authButton").disabled = false; }
};

$("logout").onclick = async () => {
  if (!confirm("Deseja sair da sua conta?")) return;
  const { error } = await db.auth.signOut();
  if (error) toast(error.message, true);
};

/* ---------- sessão ---------- */
async function sessao(session) {
  const u = session?.user || null;
  if ((u?.id || null) === lastId) return;   // evita recarregar em eventos repetidos
  lastId = u?.id || null; user = u;
  $("auth").hidden = !!u; $("app").hidden = !u; $("who").hidden = !u;
  if (!u) { moves = []; goal = null; $("authForm").reset(); return; }
  const nome = u.user_metadata?.full_name || u.email;
  $("userName").textContent = nome;
  $("hello").textContent = "Olá, " + nome.split(" ")[0] + "!";
  await carregar(true);
}
if (!local) {
  db.auth.onAuthStateChange((ev, s) => {
    if (["SIGNED_IN","INITIAL_SESSION","SIGNED_OUT"].includes(ev)) setTimeout(() => sessao(s), 0);
  });
} else {
  const salvo = store.get("mm_name");
  if (salvo) iniciarLocal(salvo);
  else {
    // primeira vez: pede só o nome
    $("authTitle").textContent = "Qual é o seu nome?";
    $("name").hidden = false; $("name").required = true;
    $("email").hidden = true; $("email").required = false;
    $("password").hidden = true; $("password").required = false;
    $("authButton").textContent = "Continuar";
    $("toggleAuth").hidden = true;
    $("name").focus();
  }
}

function iniciarLocal(nome) {
  return sessao({ user: { id: "local", email: nome, user_metadata: { full_name: nome } } }).then(() => {
    $("logout").hidden = true;
    document.querySelector(".hello").textContent = "Modo local: os dados ficam salvos só neste navegador.";
    if (ok) toast("Não consegui carregar o Supabase. Usando o modo local.", true);
  });
}

function entrarLocal() {
  const nome = $("name").value.trim();
  if (!nome) return say("authMessage", "Digite seu nome.");
  store.set("mm_name", nome);
  iniciarLocal(nome);
}

/* ---------- dados ---------- */
async function carregar(preencherMeta) {
  if (local) {
    moves = JSON.parse(store.get("mm_moves") || "[]")
      .sort((a, b) => b.date.localeCompare(a.date) || b.id - a.id);
    goal = JSON.parse(store.get("mm_goal") || "null");
    render();
    if (preencherMeta && goal) {
      $("goalName").value = goal.name; $("goalTarget").value = goal.target; $("goalSaved").value = goal.saved;
    }
    return;
  }
  try {
    const [m, g] = await Promise.all([
      db.from("transactions").select("*").order("date", {ascending:false}).order("id", {ascending:false}),
      db.from("goals").select("*").maybeSingle()
    ]);
    if (m.error) throw m.error;
    if (g.error) throw g.error;
    moves = m.data || []; goal = g.data || null;
    render();
    if (preencherMeta && goal) {
      $("goalName").value = goal.name; $("goalTarget").value = goal.target; $("goalSaved").value = goal.saved;
    }
  } catch (err) { toast("Erro ao carregar: " + err.message, true); }
}

const doMes = () => moves.filter(m => m.date.slice(0,7) === $("month").value);
const soma = l => l.reduce((s, m) => s + Number(m.amount), 0);

function render() {
  const lista = doMes();
  const ent = soma(lista.filter(m => m.type === "entrada"));
  const sai = soma(lista.filter(m => m.type === "saida"));
  $("income").textContent = brl(ent);
  $("expenses").textContent = brl(sai);
  $("balance").textContent = brl(ent - sai);
  $("balance").className = "big num " + (ent - sai >= 0 ? "pos" : "neg");
  renderCats(lista.filter(m => m.type === "saida"), sai);
  renderHistory(lista);
  renderGoal();
}

function renderCats(saidas, total) {
  const box = $("cats");
  if (!saidas.length) { box.innerHTML = '<p class="empty">Sem gastos neste mês.</p>'; return; }
  const por = {};
  saidas.forEach(m => por[m.category] = (por[m.category] || 0) + Number(m.amount));
  box.replaceChildren(...Object.entries(por).sort((a,b) => b[1]-a[1]).map(([c, v]) => {
    const d = document.createElement("div"); d.className = "cat";
    const row = document.createElement("div"); row.className = "row";
    const a = document.createElement("span"); a.textContent = c;
    const b = document.createElement("span"); b.className = "num";
    b.textContent = brl(v) + " · " + Math.round(v / total * 100) + "%";
    row.append(a, b);
    const bar = document.createElement("div"); bar.className = "bar";
    const i = document.createElement("i"); i.style.width = (v / total * 100) + "%";
    bar.appendChild(i); d.append(row, bar);
    return d;
  }));
}

function renderHistory(base) {
  const q = $("search").value.trim().toLowerCase(), t = $("typeFilter").value;
  const lista = base.filter(m => (!t || m.type === t) && (!q || m.description.toLowerCase().includes(q)));
  const tb = $("history");
  tb.replaceChildren();
  if (!lista.length) {
    const tr = tb.insertRow(), td = tr.insertCell();
    td.colSpan = 5; td.className = "empty";
    td.textContent = base.length ? "Nada encontrado com esses filtros." : "Nenhuma movimentação neste mês. Adicione a primeira acima.";
    return;
  }
  lista.forEach(m => {
    const tr = tb.insertRow();
    tr.insertCell().textContent = m.description;
    tr.insertCell().textContent = m.category;
    tr.insertCell().textContent = m.date.split("-").reverse().join("/");
    const v = tr.insertCell();
    v.className = "v num " + (m.type === "entrada" ? "pos" : "neg");
    v.textContent = (m.type === "entrada" ? "+ " : "− ") + brl(m.amount);
    const b = document.createElement("button");
    b.className = "del"; b.textContent = "Excluir";
    b.setAttribute("aria-label", "Excluir " + m.description);
    b.onclick = async () => {
      if (!confirm("Excluir esta movimentação?")) return;
      if (local) {
        store.set("mm_moves", JSON.stringify(moves.filter(x => x.id !== m.id)));
        toast("Movimentação excluída."); return carregar();
      }
      const { error } = await db.from("transactions").delete().eq("id", m.id);
      if (error) return toast("Erro: " + error.message, true);
      toast("Movimentação excluída."); carregar();
    };
    tr.insertCell().appendChild(b);
  });
}

function renderGoal() {
  if (!goal) { $("goalStatus").textContent = "Nenhuma meta cadastrada."; $("bar").style.width = "0%"; return; }
  const p = Math.min(Number(goal.saved) / Number(goal.target) * 100, 100);
  $("bar").style.width = p + "%";
  const falta = Math.max(Number(goal.target) - Number(goal.saved), 0);
  $("goalStatus").textContent = goal.name + ": " + brl(goal.saved) + " de " + brl(goal.target) +
    " (" + p.toFixed(1) + "%)" + (falta ? " · faltam " + brl(falta) : " · meta atingida!");
}

/* ---------- ações ---------- */
$("tForm").onsubmit = async e => {
  e.preventDefault();
  if (!user) return;
  const amount = Number($("amount").value), description = $("description").value.trim(), date = $("date").value;
  if (!description || !date || !(amount > 0)) return say("tMsg", "Confira os dados.");
  const btn = e.submitter; btn.disabled = true;
  try {
    if (local) {
      moves.push({ id: Date.now(), type: tipo, description, amount, category: $("category").value, date });
      store.set("mm_moves", JSON.stringify(moves));
    } else {
      const { error } = await db.from("transactions").insert({
        user_id: user.id, type: tipo, description, amount, category: $("category").value, date
      });
      if (error) throw error;
    }
    $("description").value = ""; $("amount").value = "";
    say("tMsg", ""); toast("Movimentação salva.");
    if (date.slice(0,7) !== $("month").value) $("month").value = date.slice(0,7);
    await carregar();
    $("description").focus();
  } catch (err) { say("tMsg", "Erro: " + err.message); }
  finally { btn.disabled = false; }
};

$("gForm").onsubmit = async e => {
  e.preventDefault();
  if (!user) return;
  const name = $("goalName").value.trim(), target = Number($("goalTarget").value), saved = Number($("goalSaved").value);
  if (!name || !(target > 0) || !(saved >= 0) || saved > target) return say("gMsg", "O valor guardado não pode passar do valor desejado.");
  if (local) {
    store.set("mm_goal", JSON.stringify({ name, target, saved }));
  } else {
    const { error } = await db.from("goals").upsert(
      { user_id: user.id, name, target, saved, updated_at: new Date().toISOString() },
      { onConflict: "user_id" }
    );
    if (error) return say("gMsg", "Erro: " + error.message);
  }
  say("gMsg", ""); toast("Meta salva."); carregar();
};

function mudaMes(n) {
  const [y, m] = $("month").value.split("-").map(Number);
  $("month").value = iso(new Date(y, m - 1 + n, 1));
  render();
}
$("prev").onclick = () => mudaMes(-1);
$("next").onclick = () => mudaMes(1);
$("month").onchange = () => $("month").value ? render() : ($("month").value = iso(new Date()), render());
$("search").oninput = $("typeFilter").onchange = () => renderHistory(doMes());

$("csv").onclick = () => {
  const lista = doMes();
  if (!lista.length) return toast("Nada para exportar neste mês.", true);
  const esc = s => '"' + String(s).replace(/"/g, '""') + '"';
  const linhas = [["Data","Tipo","Descrição","Categoria","Valor"].join(";")].concat(
    lista.map(m => [m.date, m.type, esc(m.description), m.category, String(m.amount).replace(".", ",")].join(";"))
  );
  const a = document.createElement("a");
  a.href = URL.createObjectURL(new Blob(["\ufeff" + linhas.join("\n")], {type:"text/csv;charset=utf-8"}));
  a.download = "mymoney-" + $("month").value + ".csv";
  a.click(); URL.revokeObjectURL(a.href);
};

/* Botões dos formulários funcionam por clique/Enter, mesmo onde o envio nativo é bloqueado */
document.querySelectorAll("form").forEach(f => {
  const b = f.querySelector("button[type=submit]");
  b.type = "button";
  const go = () => {
    if (!f.reportValidity()) return;
    const ev = new Event("submit", { cancelable: true });
    ev.submitter = b;
    f.dispatchEvent(ev);
  };
  b.addEventListener("click", go);
  f.addEventListener("keydown", e => {
    if (e.key === "Enter" && e.target.tagName === "INPUT") { e.preventDefault(); go(); }
  });
});
</script>
</body>
</html>
