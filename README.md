<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Шахматы</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#262522;color:#bababa;font-family:system-ui,Arial,sans-serif;min-height:100vh;display:flex;justify-content:center;padding:16px}
.wrap{display:flex;gap:20px;flex-wrap:wrap;justify-content:center;align-items:flex-start;max-width:960px;width:100%}
.board-wrap{position:relative;width:min(92vw,560px);aspect-ratio:1}
.board{display:grid;grid-template-columns:repeat(8,1fr);grid-template-rows:repeat(8,1fr);width:100%;height:100%;border-radius:4px;overflow:hidden;box-shadow:0 4px 16px rgba(0,0,0,.4)}
.sq{min-width:0;min-height:0;position:relative;display:flex;align-items:center;justify-content:center;cursor:pointer;user-select:none}
.light{background:#eeeed2}.dark{background:#769656}
.last.light{background:#f6f669}.last.dark{background:#baca2b}
.sel{background:#f6f669!important}
.check{background:radial-gradient(circle,#ff5c5c 0%,#d32f2f 65%,transparent 100%)!important}
.piece{font-size:min(11vw,58px);line-height:1;z-index:1}
.piece.w{color:#fff;text-shadow:0 0 2px #000,1px 1px 0 #000}
.piece.b{color:#000}
.dot{position:absolute;width:28%;height:28%;border-radius:50%;background:rgba(0,0,0,.2)}
.cap::after{content:"";position:absolute;inset:0;border:6px solid rgba(0,0,0,.2);box-sizing:border-box}
.lbl{position:absolute;font-size:11px;font-weight:bold;pointer-events:none}
.lbl.r{left:3px;top:2px}.lbl.f{right:3px;bottom:2px}
.light .lbl{color:#769656}.dark .lbl{color:#eeeed2}
.promo{position:absolute;inset:0;background:rgba(0,0,0,.55);display:none;align-items:center;justify-content:center;gap:8px;z-index:5;border-radius:4px}
.promo button{width:22%;aspect-ratio:1;font-size:min(12vw,64px);border:none;border-radius:6px;background:#eeeed2;cursor:pointer;line-height:1}
.promo button.w{color:#fff;text-shadow:0 0 2px #000,1px 1px 0 #000;background:#769656}
.promo button.b{color:#000}
.panel{width:280px;background:#312e2b;border-radius:8px;padding:16px;display:flex;flex-direction:column;gap:12px}
.status{font-size:18px;color:#fff;font-weight:600;min-height:26px}
.players{display:flex;justify-content:space-between;align-items:center;font-size:14px}
.btns{display:flex;gap:8px}
.btns button,.online button,.rbtns button,.replay .wide{flex:1;padding:10px;border:none;border-radius:6px;background:#4b4847;color:#fff;cursor:pointer;font-size:14px}
.btns button:hover,.online button:hover,.rbtns button:hover,.replay .wide:hover{background:#5c5957}
.mode{width:100%;padding:10px;border:none;border-radius:6px;background:#262522;color:#fff;font-size:14px}
.online{display:none;flex-direction:column;gap:8px}
.online .row{display:flex;gap:8px}
.online input{flex:1;padding:10px;border:none;border-radius:6px;background:#262522;color:#fff;font-size:16px;text-transform:uppercase;letter-spacing:2px}
.online .wide{width:100%}
.roomInfo{font-size:13px;color:#ddd;min-height:18px}
.clock{font-size:20px;font-weight:700;font-family:monospace;padding:6px 12px;border-radius:6px;background:#262522;color:#ddd}
.clock.on{background:#e8e8c8;color:#111}
.clock.low{color:#ff6b6b}
.log{height:200px;overflow-y:auto;background:#262522;border-radius:6px;padding:8px;font-size:14px;font-family:monospace}
.log div{padding:2px 0}
.log .n{color:#777;display:inline-block;width:34px}
.mv{cursor:pointer;padding:2px 4px;border-radius:4px}
.mv:hover{background:#3a3835}
.mv.cur{background:#4b4847;color:#fff}
.replay{background:#262522;border-radius:6px;padding:8px;display:flex;flex-direction:column;gap:8px}
.rtitle{font-size:14px;color:#ddd;min-height:18px}
.rbtns{display:flex;gap:6px}
.rbtns button{font-size:16px}

/* overlays */
.overlay{position:fixed;inset:0;background:rgba(0,0,0,.7);display:none;align-items:center;justify-content:center;z-index:20;padding:16px}
.card{background:#312e2b;border-radius:10px;padding:24px;display:flex;flex-direction:column;gap:10px;width:min(90vw,320px)}
.card h2{margin:0 0 6px;color:#fff;text-align:center}
#endSub{text-align:center;color:#ddd;font-size:15px;margin-bottom:6px}
.mb{padding:12px;border:none;border-radius:6px;background:#4b4847;color:#fff;font-size:15px;cursor:pointer}
.mb:hover{background:#5c5957}

/* main menu */
#menu{background:radial-gradient(circle at 50% 0%,#5b5651 0%,#2b2927 45%,#1a1918 100%);backdrop-filter:blur(3px)}
.menu-card{width:min(94vw,540px);background:#312e2b;border-radius:18px;padding:26px 26px 22px;box-shadow:0 24px 70px rgba(0,0,0,.6);display:flex;flex-direction:column;gap:20px;border:1px solid rgba(255,255,255,.05)}
.menu-head{text-align:center}
.menu-head .logo{font-size:60px;line-height:1;color:#eeeed2;text-shadow:0 4px 14px rgba(0,0,0,.5)}
.menu-head h1{margin:6px 0 2px;color:#fff;font-size:28px;letter-spacing:.5px}
.menu-head p{margin:0;color:#8f8c88;font-size:14px}
.sec-title{font-size:11px;letter-spacing:1.6px;text-transform:uppercase;color:#8f8c88;margin-bottom:10px}
.tiles{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:10px}
.tile{background:#262522;border:2px solid transparent;border-radius:14px;padding:16px 10px;cursor:pointer;text-align:center;color:#fff;transition:transform .15s,border-color .15s,background .15s;box-shadow:0 4px 0 #1b1a18}
.tile:hover{transform:translateY(-2px);border-color:#769656;background:#2f2c29}
.tile:active{transform:translateY(2px);box-shadow:0 1px 0 #1b1a18}
.tile .ic{font-size:30px;line-height:1.1}
.tile .t{font-weight:600;font-size:15px;margin-top:8px}
.tile .s{font-size:12px;color:#8f8c88;margin-top:3px}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{padding:8px 13px;border-radius:20px;background:#262522;color:#ccc;border:2px solid transparent;cursor:pointer;font-size:13px}
.chip:hover{border-color:#769656}
.chip.on{background:#769656;color:#fff;border-color:#769656}
.menu-foot{display:flex;gap:10px}
.menu-foot button{flex:1;padding:13px;border:none;border-radius:10px;cursor:pointer;font-size:15px;font-weight:600;color:#fff;background:#4b4847;box-shadow:0 3px 0 #2d2b29}
.menu-foot button:hover{filter:brightness(1.1)}
.menu-foot button.primary{background:#769656;box-shadow:0 3px 0 #4f6638}
.menu-foot button.danger{background:#7a4444;box-shadow:0 3px 0 #4f2c2c}
/* ---------- theme & layout ---------- */
:root{--lt:#eeeed2;--dk:#769656;--wc:#ffffff;--wsh:0 0 2px #000,1px 1px 0 #000;--bc:#1a1a1a;--bsh:0 0 1px #ccc}
*{-webkit-tap-highlight-color:transparent}
body{background:radial-gradient(circle at 50% -10%,#3d3a36,#1f1d1b 70%);touch-action:manipulation}
.wrap{gap:clamp(12px,2vw,28px);padding:8px}
.board-wrap{width:min(94vw,calc(100vh - 32px),640px)}
.board{border-radius:10px;box-shadow:0 0 0 6px #2b2723,0 14px 36px rgba(0,0,0,.55)}
.light{background:var(--lt)}
.dark{background:var(--dk)}
.light .lbl{color:var(--dk)}
.dark .lbl{color:var(--lt)}
.piece.w{color:var(--wc);text-shadow:var(--wsh)}
.piece.b{color:var(--bc);text-shadow:var(--bsh)}
.promo button{background:var(--lt)}
.promo button.w{background:var(--dk)}
.panel{width:min(94vw,320px);background:linear-gradient(170deg,#3a3633,#2a2724);border:1px solid rgba(255,255,255,.06);border-radius:14px;box-shadow:0 12px 30px rgba(0,0,0,.4);padding:18px;gap:14px}
.status{font-size:19px}
.clock{font-size:clamp(18px,2.2vw,24px);border-radius:10px;padding:8px 14px;background:#1f1d1b;min-width:110px;text-align:center}
.clock.on{background:#f0f0d0;color:#111;box-shadow:0 0 0 3px rgba(246,246,105,.5)}
.btns button,.online button,.rbtns button,.replay .wide{border-radius:10px;font-size:clamp(13px,1.6vw,16px);padding:12px 8px;min-height:44px}
.mode{border-radius:10px;padding:12px;min-height:44px}
.log{border-radius:10px;background:#1f1d1b}
.replay{background:#1f1d1b;border-radius:10px}
.sq.kcur{outline:4px solid #5aa9ff;outline-offset:-4px;z-index:2}
button:focus-visible,select:focus-visible,input:focus-visible,.tile:focus-visible,.chip:focus-visible,.pchip:focus-visible,.sw:focus-visible{outline:3px solid #f6f669;outline-offset:2px}
#menu{overflow-y:auto;align-items:flex-start}
.menu-card{width:min(94vw,540px);margin:auto}
.swatches{display:flex;gap:10px;flex-wrap:wrap}
.sw{width:64px;height:46px;border-radius:10px;border:3px solid transparent;padding:0;overflow:hidden;cursor:pointer;display:flex;background:none}
.sw span{flex:1}
.sw.on{border-color:#f6f669}
.pchip{padding:9px 14px;border-radius:20px;background:#262522;color:#ccc;border:2px solid transparent;cursor:pointer;font-size:13px}
.pchip:hover{border-color:#769656}
.pchip.on{background:#769656;color:#fff;border-color:#769656}
.menu-foot button{min-height:48px}
@media (max-width:700px){
  .wrap{flex-direction:column;align-items:center}
  .board-wrap{width:min(94vw,520px)}
  .panel{width:min(94vw,520px)}
}
@media (min-width:1100px){
  body{padding:24px}
  .panel{width:360px;padding:22px;gap:16px}
  .btns button,.rbtns button{font-size:18px;min-height:56px}
  .mode{font-size:18px;min-height:56px}
  .status{font-size:22px}
  .clock{font-size:28px}
  .log{font-size:17px;height:260px}
  .rtitle{font-size:16px}
  .menu-card{width:min(90vw,640px);padding:34px}
  .tile{padding:22px 14px}
  .tile .t{font-size:18px}
}
/* board always fills its frame, so it can't collapse to zero height */
.board{position:absolute;inset:0;width:100%;height:100%}
/* whole screen turned on its side by 90 degrees (toggle in the menu) */
html.sideways{position:fixed;top:0;left:0;width:100vh;height:100vw;overflow:hidden;transform-origin:top left;transform:translateX(100vw) rotate(90deg)}
html.sideways body{height:100%;min-height:0;overflow-y:auto;box-sizing:border-box}
</style>
</head>
<body>
<div class="wrap">
  <div class="board-wrap">
    <div class="board" id="board"></div>
    <div class="promo" id="promo"></div>
  </div>
  <div class="panel">
    <select class="mode" id="mode">
      <option value="local:0,0">1 на 1 — без таймера</option>
      <option value="local:180000,2000">1 на 1 — блиц 3+2</option>
      <option value="local:600000,0">1 на 1 — рапид 10 мин</option>
      <option value="bot:1">Бот — лёгкий</option>
      <option value="bot:2">Бот — средний</option>
      <option value="bot:3">Бот — сильный</option>
      <option value="online:0">Онлайн</option>
    </select>
    <div class="online" id="onlineBox">
      <div class="row"><input id="code" maxlength="5" placeholder="Код"><button id="join">Войти</button></div>
      <button id="create" class="wide">Создать комнату</button>
      <div class="roomInfo" id="roomInfo"></div>
    </div>
    <div class="players"><span class="clock" id="cb">—</span><span id="turnTag"></span></div>
    <div class="status" id="status"></div>
    <div class="players"><span class="clock" id="cw">—</span></div>
    <div class="btns">
      <button id="undo">↶ Назад</button>
      <button id="flip">⟳ Перевернуть</button>
      <button id="new">＋ Новая</button>
      <button id="menuBtn">☰ Меню</button>
    </div>
    <div class="log" id="log"></div>
    <div class="replay">
      <div class="rtitle" id="rtitle"></div>
      <div class="rbtns">
        <button id="r0">⏮</button><button id="r1">◀</button><button id="r2">▶</button><button id="r3">⏭</button>
      </div>
      <button id="rexit" class="wide" style="display:none">Вернуться к партии</button>
    </div>
  </div>
</div>

<div class="overlay" id="menu">
  <div class="menu-card">
    <div class="menu-head">
      <div class="logo">♞</div>
      <h1>Шахматы</h1>
      <p>Выберите режим игры</p>
    </div>
    <div>
      <div class="sec-title">Против бота</div>
      <div class="tiles">
        <div class="tile" data-bot="1"><div class="ic">🐣</div><div class="t">Лёгкий</div><div class="s">Для новичков</div></div>
        <div class="tile" data-bot="2"><div class="ic">🙂</div><div class="t">Средний</div><div class="s">Берёт фигуры</div></div>
        <div class="tile" data-bot="3"><div class="ic">🧠</div><div class="t">Сильный</div><div class="s">Думает на 2 хода</div></div>
      </div>
    </div>
    <div>
      <div class="sec-title">Играть за (против бота)</div>
      <div class="chips">
        <button class="pchip on" data-col="w">⚪ Белые</button>
        <button class="pchip" data-col="b">⚫ Чёрные</button>
      </div>
    </div>
    <div>
      <div class="sec-title">Игроки</div>
      <div class="tiles">
        <div class="tile" id="tLocal"><div class="ic">👥</div><div class="t">1 на 1</div><div class="s">На одном устройстве</div></div>
        <div class="tile" id="tOnline"><div class="ic">🌐</div><div class="t">Онлайн</div><div class="s">По коду комнаты</div></div>
      </div>
    </div>
    <div>
      <div class="sec-title">Контроль времени</div>
      <div class="chips" id="chips">
        <button class="chip on" data-tc="0,0">Без таймера</button>
        <button class="chip" data-tc="60000,0">Пуля 1 мин</button>
        <button class="chip" data-tc="180000,2000">Блиц 3+2</button>
        <button class="chip" data-tc="300000,0">Блиц 5 мин</button>
        <button class="chip" data-tc="600000,0">Рапид 10 мин</button>
      </div>
    </div>
    <div>
      <div class="sec-title">Доска</div>
      <div class="swatches">
        <button class="sw" data-board="green" aria-label="Зелёная доска"><span style="background:#eeeed2"></span><span style="background:#769656"></span></button>
        <button class="sw" data-board="wood" aria-label="Деревянная доска"><span style="background:#f0d9b5"></span><span style="background:#b58863"></span></button>
        <button class="sw" data-board="ocean" aria-label="Океан"><span style="background:#dee3e6"></span><span style="background:#8ca2ad"></span></button>
        <button class="sw" data-board="night" aria-label="Ночь"><span style="background:#8f9bb3"></span><span style="background:#2e3440"></span></button>
      </div>
      <div class="sec-title" style="margin-top:16px">Фигуры</div>
      <div class="chips">
        <button class="pchip" data-pset="classic">Классика</button>
        <button class="pchip" data-pset="wood">Дерево</button>
        <button class="pchip" data-pset="neon">Неон</button>
        <button class="pchip" data-pset="marble">Мрамор</button>
      </div>
    </div>
    <div class="menu-foot">
      <button id="flipScreen" class="danger" style="background:#4b4847;box-shadow:0 3px 0 #2d2b29">⟲ Обычный экран</button>
      <button id="menuContinue" class="primary">Продолжить</button>
      <button id="menuExit" class="danger">Выход из игры</button>
    </div>
  </div>
</div>

<div class="overlay" id="endModal">
  <div class="card">
    <h2 id="endTitle"></h2>
    <div id="endSub"></div>
    <button class="mb" id="eReplay">Смотреть запись</button>
    <button class="mb" id="eNew">Новая партия</button>
    <button class="mb" id="eMenu">В главное меню</button>
  </div>
</div>

<script>
const GL={K:'♚',Q:'♛',R:'♜',B:'♝',N:'♞',P:'♟'};
const VAL={P:100,N:320,B:330,R:500,Q:900,K:0};
const FILES='abcdefgh';
const KN=[[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]];
const KG=[[-1,-1],[-1,0],[-1,1],[0,-1],[0,1],[1,-1],[1,0],[1,1]];
const ORTH=[[-1,0],[1,0],[0,-1],[0,1]], DIAG=[[-1,-1],[-1,1],[1,-1],[1,1]];
const inb=(r,c)=>r>=0&&r<8&&c>=0&&c<8;
const opp=c=>c==='w'?'b':'w';
const sqName=i=>FILES[i&7]+(8-(i>>3));
const $=id=>document.getElementById(id);

function initial(){
  const b=new Array(64).fill(null);
  const order='RNBQKBNR';
  for(let c=0;c<8;c++){
    b[c]='b'+order[c]; b[8+c]='bP';
    b[48+c]='wP'; b[56+c]='w'+order[c];
  }
  return {board:b,turn:'w',castle:{wK:true,wQ:true,bK:true,bQ:true},ep:-1};
}

// ---------- rules ----------
function slideHit(b,r,c,dr,dc,by,t){
  let rr=r+dr,cc=c+dc;
  while(inb(rr,cc)){
    const p=b[rr*8+cc];
    if(p) return p===by+t||p===by+'Q';
    rr+=dr;cc+=dc;
  }
  return false;
}
function attacked(b,i,by){
  const r=i>>3,c=i&7;
  const pr=by==='w'?r+1:r-1;
  for(const dc of[-1,1]) if(inb(pr,c+dc)&&b[pr*8+c+dc]===by+'P') return true;
  for(const[dr,dc]of KN){const rr=r+dr,cc=c+dc; if(inb(rr,cc)&&b[rr*8+cc]===by+'N')return true;}
  for(const[dr,dc]of KG){const rr=r+dr,cc=c+dc; if(inb(rr,cc)&&b[rr*8+cc]===by+'K')return true;}
  for(const[dr,dc]of ORTH) if(slideHit(b,r,c,dr,dc,by,'R')) return true;
  for(const[dr,dc]of DIAG) if(slideHit(b,r,c,dr,dc,by,'B')) return true;
  return false;
}
function pseudo(s,color){
  const b=s.board,out=[],en=opp(color);
  for(let i=0;i<64;i++){
    const p=b[i];
    if(!p||p[0]!==color) continue;
    const t=p[1],r=i>>3,c=i&7;
    if(t==='P'){
      const f=color==='w'?-1:1, start=color==='w'?6:1, lastRow=color==='w'?0:7;
      const push=(to,extra)=>{
        if(to>>3===lastRow){for(const pr of['Q','R','B','N'])out.push({from:i,to,promo:pr,...extra});}
        else out.push({from:i,to,...extra});
      };
      const rr=r+f;
      if(inb(rr,c)&&!b[rr*8+c]){
        push(rr*8+c,{});
        if(r===start&&!b[(r+2*f)*8+c]) out.push({from:i,to:(r+2*f)*8+c,double:true});
      }
      for(const dc of[-1,1]){
        const cc=c+dc;
        if(!inb(rr,cc)) continue;
        const tgt=b[rr*8+cc];
        if(tgt&&tgt[0]===en) push(rr*8+cc,{});
        else if(rr*8+cc===s.ep) out.push({from:i,to:rr*8+cc,ep:true});
      }
    } else if(t==='N'||t==='K'){
      for(const[dr,dc]of(t==='N'?KN:KG)){
        const rr=r+dr,cc=c+dc;
        if(!inb(rr,cc)) continue;
        const tgt=b[rr*8+cc];
        if(!tgt||tgt[0]===en) out.push({from:i,to:rr*8+cc});
      }
      if(t==='K'){
        const k=color==='w'?60:4;
        if(i===k&&!attacked(b,i,en)){
          if(s.castle[color+'K']&&!b[k+1]&&!b[k+2]&&b[k+3]===color+'R'&&!attacked(b,k+1,en)&&!attacked(b,k+2,en))
            out.push({from:i,to:k+2,castle:true});
          if(s.castle[color+'Q']&&!b[k-1]&&!b[k-2]&&!b[k-3]&&b[k-4]===color+'R'&&!attacked(b,k-1,en)&&!attacked(b,k-2,en))
            out.push({from:i,to:k-2,castle:true});
        }
      }
    } else {
      const dirs=t==='R'?ORTH:t==='B'?DIAG:[...ORTH,...DIAG];
      for(const[dr,dc]of dirs){
        let rr=r+dr,cc=c+dc;
        while(inb(rr,cc)){
          const tgt=b[rr*8+cc];
          if(!tgt) out.push({from:i,to:rr*8+cc});
          else{ if(tgt[0]===en) out.push({from:i,to:rr*8+cc}); break; }
          rr+=dr;cc+=dc;
        }
      }
    }
  }
  return out;
}
function makeMove(s,m){
  const ns={board:s.board.slice(),turn:opp(s.turn),castle:{...s.castle},ep:-1};
  const b=ns.board,p=b[m.from],color=p[0],t=p[1];
  b[m.to]=p; b[m.from]=null;
  if(m.promo) b[m.to]=color+m.promo;
  if(m.ep) b[m.to+(color==='w'?8:-8)]=null;
  if(m.castle){
    if(m.to>m.from){b[m.to-1]=b[m.to+1];b[m.to+1]=null;}
    else{b[m.to+1]=b[m.to-2];b[m.to-2]=null;}
  }
  if(m.double) ns.ep=(m.from+m.to)/2;
  if(t==='K'){ns.castle[color+'K']=false;ns.castle[color+'Q']=false;}
  const rookSq={0:'bQ',7:'bK',56:'wQ',63:'wK'};
  if(t==='R'&&rookSq[m.from]) ns.castle[rookSq[m.from]]=false;
  if(rookSq[m.to]) ns.castle[rookSq[m.to]]=false;
  return ns;
}
function legalMoves(s){
  return pseudo(s,s.turn).filter(m=>{
    const n=makeMove(s,m);
    return !attacked(n.board,n.board.indexOf(s.turn+'K'),opp(s.turn));
  });
}
function inCheck(s){
  return attacked(s.board,s.board.indexOf(s.turn+'K'),opp(s.turn));
}

// ---------- bot ----------
function material(b,color){
  let v=0;
  for(const p of b){
    if(!p) continue;
    v+=(p[0]===color?1:-1)*VAL[p[1]];
  }
  return v;
}
function botPick(s,level){
  const ms=legalMoves(s);
  if(!ms.length) return null;
  const rnd=a=>a[Math.floor(Math.random()*a.length)];
  if(level===1){
    const caps=ms.filter(m=>s.board[m.to]);
    return (caps.length&&Math.random()<0.5)?rnd(caps):rnd(ms);
  }
  if(level===2){
    let best=-Infinity,pick=null;
    for(const m of ms){
      const n=makeMove(s,m);
      let sc=(s.board[m.to]?VAL[s.board[m.to][1]]:0)+(m.promo?800:0);
      if(!legalMoves(n).length) sc=inCheck(n)?1e6:0;
      sc+=Math.random()*20;
      if(sc>best){best=sc;pick=m;}
    }
    return pick;
  }
  let best=-Infinity,pick=null;
  for(const m of ms){
    const n=makeMove(s,m);
    const replies=legalMoves(n);
    let score;
    if(!replies.length){
      score=inCheck(n)?1e6:0;
    } else {
      score=Infinity;
      for(const r of replies){
        const q=makeMove(n,r);
        let ev;
        if(!legalMoves(q).length) ev=inCheck(q)?1e6:0;
        else ev=material(q.board,s.turn);
        if(ev<score) score=ev;
        if(score<=-1e5) break;
      }
    }
    score+=Math.random()*10;
    if(score>best){best=score;pick=m;}
  }
  return pick;
}

// ---------- state ----------
let S=initial(), moves=[], hist=[], last=null, sel=null, log=[], moveList=[], flipped=false;
let mode={kind:'local'}, clk={w:0,b:0}, inc=0, timed=false, started=false, flagged=null, lastTick=Date.now();
let botBusy=false, myColor=null;
let replayIdx=null, liveS=null, liveLast=null;
let endShown=false;
let tcChoice='0,0';
let humanColor='w';
let pendingAnim=null;
let db=null, uid=null, roomCode=null, room=null, unsub=null;

function refresh(){ moves=legalMoves(S); }
function targets(){ return sel===null?[]:moves.filter(m=>m.from===sel); }
function gameOver(){ return !!flagged||moves.length===0; }

function canMove(){
  if(replayIdx!==null||gameOver()) return false;
  if(mode.kind==='local') return true;
  if(mode.kind==='bot') return S.turn===humanColor&&!botBusy;
  return !!room&&!!room.black&&myColor===S.turn;
}

function play(m){
  exitReplay();
  const prev={s:S,last,log:log.slice(),moves:moveList.slice()};
  const mover=S.turn;
  if(timed&&started) clk[mover]+=inc;
  started=true;
  lastTick=Date.now();
  const san=sqName(m.from)+'–'+sqName(m.to)+(m.promo?'='+m.promo:'');
  if(mode.kind!=='online') hist.push(prev);
  pendingAnim={from:m.from,to:m.to};
  S=makeMove(S,m);
  last=[m.from,m.to];
  log.push(san);
  moveList.push(m);
  sel=null;
  refresh();
  render();
  if(mode.kind==='online') pushRoom();
  if(mode.kind==='bot') scheduleBot();
}

function scheduleBot(){
  if(S.turn===humanColor||moves.length===0) return;
  botBusy=true;
  updateInfo();
  setTimeout(()=>{
    botBusy=false;
    const m=botPick(S,mode.level);
    if(m) play(m);
    else updateInfo();
  },400);
}

function undo(){
  if(mode.kind==='online'||timed||botBusy||replayIdx!==null) return;
  const steps=mode.kind==='bot'?2:1;
  for(let i=0;i<steps&&hist.length;i++){
    const h=hist.pop();
    S=h.s; last=h.last; log=h.log; moveList=h.moves;
  }
  sel=null;
  refresh(); render();
}

// ---------- replay ----------
function replayGo(k){
  if(botBusy) return;
  k=Math.max(0,Math.min(k,moveList.length));
  if(k===moveList.length){exitReplay();return;}
  if(replayIdx===null){liveS=S;liveLast=last;}
  replayIdx=k;
  let st=initial();
  for(let i=0;i<k;i++) st=makeMove(st,moveList[i]);
  S=st;
  last=k>0?[moveList[k-1].from,moveList[k-1].to]:null;
  sel=null;
  refresh(); render();
}
function exitReplay(){
  if(replayIdx===null) return;
  replayIdx=null;
  S=liveS; last=liveLast; sel=null;
  refresh(); render();
}
function currentPos(){ return replayIdx===null?moveList.length:replayIdx; }

function showPromo(ms){
  const box=$('promo');
  box.innerHTML='';
  for(const pr of['Q','R','B','N']){
    const btn=document.createElement('button');
    btn.className=S.turn;
    btn.textContent=GL[pr];
    btn.onclick=()=>{box.style.display='none';play(ms.find(m=>m.promo===pr));};
    box.appendChild(btn);
  }
  box.style.display='flex';
}

// ---------- online (shared rooms via db capability) ----------
async function ensureDb(){
  if(!db){
    db=(await window.claude?.use('db'))??null;
    const u=(await window.claude?.use('user'))??null;
    uid=u?await u.id():null;
  }
  if(!db||!uid){roomMsg('Онлайн недоступен: войдите в аккаунт, чтобы играть по сети.');return false;}
  return true;
}
function roomMsg(t){ $('roomInfo').textContent=t; }

function leaveRoom(){
  if(unsub){unsub();unsub=null;}
  roomCode=null; room=null; myColor=null;
  roomMsg('');
}

async function createRoom(){
  if(!(await ensureDb())) return;
  const code=Math.random().toString(36).slice(2,7).toUpperCase().padEnd(5,'X');
  const init=initial();
  await db.doc('rooms/'+code).set({white:uid,black:null,board:init.board,turn:'w',castle:init.castle,ep:-1,last:null,log:[],moves:[]});
  roomCode=code;
  $('code').value=code;
  subscribe(code);
}

async function joinRoom(code){
  code=(code||'').trim().toUpperCase();
  if(!code) return roomMsg('Введите код комнаты');
  if(!(await ensureDb())) return;
  const ref=db.doc('rooms/'+code);
  const snap=await ref.get();
  if(!snap.exists) return roomMsg('Комната не найдена');
  const d=snap.data();
  if(d.white!==uid&&d.black&&d.black!==uid) return roomMsg('Комната уже занята');
  if(d.white!==uid&&!d.black) await ref.update({black:uid});
  roomCode=code;
  subscribe(code);
}

function subscribe(code){
  if(unsub) unsub();
  unsub=db.doc('rooms/'+code).onSnapshot(snap=>{
    if(snap.exists) applyRoom(snap.data());
  },()=>roomMsg('Нет связи с сервером, пробуем снова...'));
}

function applyRoom(d){
  exitReplay();
  room=d;
  myColor=d.white===uid?'w':(d.black===uid?'b':null);
  if(myColor==='b') flipped=true;
  if(myColor==='w') flipped=false;
  const nl=d.last||null;
  if(nl&&(!last||last[0]!==nl[0]||last[1]!==nl[1])) pendingAnim={from:nl[0],to:nl[1]};
  S={board:d.board,turn:d.turn,castle:d.castle,ep:d.ep};
  last=nl;
  log=d.log||[];
  moveList=d.moves||[];
  sel=null;
  refresh(); render();
  if(!d.black) roomMsg('Комната '+roomCode+': ждём соперника. Отправьте ему код.');
  else roomMsg(myColor?('Вы играете за '+(myColor==='w'?'белых':'чёрных')):'Вы наблюдаете');
}

function pushRoom(){
  if(!roomCode||!db) return;
  db.doc('rooms/'+roomCode).update({board:S.board,turn:S.turn,castle:S.castle,ep:S.ep,last,log,moves:moveList}).catch(()=>{});
}

// ---------- UI ----------
function render(){
  const el=$('board');
  let oldRect=null;
  if(pendingAnim){
    const oldEl=el.querySelector('[data-i="'+pendingAnim.from+'"] .piece');
    if(oldEl) oldRect=oldEl.getBoundingClientRect();
  }
  el.innerHTML='';
  const kingSq=inCheck(S)?S.board.indexOf(S.turn+'K'):-1;
  const tg=targets();
  for(let v=0;v<64;v++){
    const i=flipped?63-v:v, r=i>>3, c=i&7;
    const d=document.createElement('div');
    d.className='sq '+((r+c)%2===0?'light':'dark');
    d.dataset.i=i;
    if(last&&last.includes(i)) d.classList.add('last');
    if(sel===i) d.classList.add('sel');
    if(i===kingSq) d.classList.add('check');
    if(kbOn&&i===kc) d.classList.add('kcur');
    const p=S.board[i];
    if(p){
      const sp=document.createElement('span');
      sp.className='piece '+p[0];
      sp.textContent=GL[p[1]];
      d.appendChild(sp);
    }
    if(tg.find(m=>m.to===i)){
      if(p) d.classList.add('cap');
      else{const dot=document.createElement('div');dot.className='dot';d.appendChild(dot);}
    }
    if(v%8===0){const l=document.createElement('span');l.className='lbl r';l.textContent=8-r;d.appendChild(l);}
    if(v>=56){const l=document.createElement('span');l.className='lbl f';l.textContent=FILES[c];d.appendChild(l);}
    el.appendChild(d);
  }
  if(pendingAnim&&oldRect){
    const newEl=el.querySelector('[data-i="'+pendingAnim.to+'"] .piece');
    if(newEl){
      const nr=newEl.getBoundingClientRect();
      const dx=oldRect.left-nr.left, dy=oldRect.top-nr.top;
      newEl.style.transition='none';
      newEl.style.transform='translate('+dx+'px,'+dy+'px)';
      void newEl.offsetWidth;
      newEl.style.transition='transform .35s ease-in-out';
      newEl.style.transform='';
    }
  }
  pendingAnim=null;
  updateInfo();
}

function updateInfo(){
  const turnName=S.turn==='w'?'Ход белых':'Ход чёрных';
  $('turnTag').textContent=mode.kind==='bot'?(S.turn===humanColor?'Вы ('+(humanColor==='w'?'белые':'чёрные')+')':'Бот ('+(humanColor==='w'?'чёрные':'белые')+')'):turnName;
  let text;
  if(replayIdx!==null){
    text='Просмотр: ход '+replayIdx+' из '+moveList.length;
  } else if(gameOver()){
    text=resultInfo().title;
  } else if(mode.kind==='online'&&!(room&&room.black)){
    text='Ждём соперника...';
  } else if(botBusy){
    text='Бот думает...';
  } else {
    text=(inCheck(S)?'Шах! ':'')+turnName;
  }
  $('status').textContent=text;
  renderClocks();

  const lg=$('log');
  lg.innerHTML='';
  const pos=currentPos();
  for(let i=0;i<log.length;i+=2){
    const row=document.createElement('div');
    const n=document.createElement('span');
    n.className='n';
    n.textContent=(i/2+1)+'.';
    row.appendChild(n);
    for(let j=i;j<Math.min(i+2,log.length);j++){
      const mv=document.createElement('span');
      mv.className='mv'+(pos===j+1?' cur':'');
      mv.dataset.k=j+1;
      mv.textContent=log[j]+'  ';
      row.appendChild(mv);
    }
    lg.appendChild(row);
  }
  if(replayIdx===null) lg.scrollTop=lg.scrollHeight;

  const over=gameOver();
  if(over&&!endShown){endShown=true;showEnd();}
  $('rtitle').textContent=over?'Партия окончена. Посмотрите запись:':'Запись партии:';
  $('rexit').style.display=replayIdx!==null?'block':'none';
}

function resultInfo(){
  const me=mode.kind==='bot'?humanColor:(mode.kind==='online'?myColor:null);
  let winner=null, draw=false, reason='';
  if(flagged){ winner=opp(flagged); reason='time'; }
  else if(moves.length===0){
    if(inCheck(S)){ winner=opp(S.turn); reason='mate'; }
    else { draw=true; }
  }
  if(draw) return {title:'Пат — ничья', sub:'Ни один из игроков не может сделать ход.'};
  const wName=winner==='w'?'белые':'чёрные';
  const how=reason==='mate'?'Мат':'Время вышло';
  if(me) return {title:winner===me?'Вы выиграли!':'Вы проиграли', sub:how+'. Победили '+wName+'.'};
  return {title:(reason==='mate'?'Мат! ':'Время вышло! ')+'Победили '+wName, sub:''};
}
function showEnd(){
  const r=resultInfo();
  $('endTitle').textContent=r.title;
  $('endSub').textContent=r.sub;
  $('endModal').style.display='flex';
}
function openMenu(){ $('menu').style.display='flex'; }
function menuExit(){
  startGame('local','0,0');
  openMenu();
}

function fmt(ms){
  if(ms>=60000){const s=Math.ceil(ms/1000);return Math.floor(s/60)+':'+String(s%60).padStart(2,'0');}
  return (ms/1000).toFixed(1);
}
function renderClocks(){
  for(const col of['w','b']){
    const el=$(col==='w'?'cw':'cb');
    el.textContent=timed?fmt(clk[col]):'∞';
    el.className='clock'+(timed&&started&&!flagged&&S.turn===col?' on':'')+(timed&&clk[col]<10000?' low':'');
  }
}
function tick(){
  const now=Date.now(), dt=now-lastTick;
  lastTick=now;
  if(!timed||!started||gameOver()||replayIdx!==null){renderClocks();return;}
  clk[S.turn]=Math.max(0,clk[S.turn]-dt);
  if(clk[S.turn]===0) flagged=S.turn;
  renderClocks();
  if(flagged) updateInfo();
}

// kind: 'local' (v = "ms,inc"), 'bot' (v = level), 'online'
function startGame(k,v){
  leaveRoom();
  botBusy=false;
  replayIdx=null;
  endShown=false;
  $('endModal').style.display='none';
  $('onlineBox').style.display=k==='online'?'flex':'none';
  if(k==='bot'){
    mode={kind:'bot',level:+v};
    const [ms,i]=tcChoice.split(',').map(Number);
    timed=ms>0; inc=i||0; clk={w:ms,b:ms};
    flipped=humanColor==='b'; myColor=humanColor;
  } else if(k==='local'){
    mode={kind:'local'};
    const [ms,i]=v.split(',').map(Number);
    timed=ms>0; inc=i||0; clk={w:ms,b:ms};
    flipped=false; myColor=null;
  } else {
    mode={kind:'online'};
    timed=false; flipped=false; myColor=null;
  }
  started=false; flagged=null; lastTick=Date.now();
  S=initial(); hist=[]; last=null; sel=null; log=[]; moveList=[];
  refresh(); render();
  if(k==='bot') scheduleBot();
}
function newGame(){
  const [k,v]=$('mode').value.split(':');
  startGame(k,v);
}

// ---------- themes (saved on this device) ----------
const BOARDS={green:['#eeeed2','#769656'],wood:['#f0d9b5','#b58863'],ocean:['#dee3e6','#8ca2ad'],night:['#8f9bb3','#2e3440']};
const PSETS={
  classic:{wc:'#ffffff',wsh:'0 0 2px #000,1px 1px 0 #000',bc:'#1a1a1a',bsh:'0 0 1px #ccc'},
  wood:{wc:'#f3dcb0',wsh:'0 0 2px #5a3510,1px 1px 0 #5a3510',bc:'#4a2a12',bsh:'0 0 1px #d9b47a'},
  neon:{wc:'#7ef9ff',wsh:'0 0 6px #00e5ff,0 0 2px #00e5ff',bc:'#ff3d9a',bsh:'0 0 6px #ff0080,0 0 2px #ff0080'},
  marble:{wc:'#fafafa',wsh:'0 0 3px #888',bc:'#3b3f4a',bsh:'0 0 2px #000'}
};
let theme={board:'green',pset:'classic'};
try{ const t=JSON.parse(localStorage.getItem('chessTheme')||'null'); if(t&&BOARDS[t.board]&&PSETS[t.pset]) theme=t; }catch(e){}
function applyTheme(save){
  const [lt,dk]=BOARDS[theme.board], p=PSETS[theme.pset], r=document.documentElement.style;
  r.setProperty('--lt',lt); r.setProperty('--dk',dk);
  r.setProperty('--wc',p.wc); r.setProperty('--wsh',p.wsh);
  r.setProperty('--bc',p.bc); r.setProperty('--bsh',p.bsh);
  document.querySelectorAll('[data-board]').forEach(x=>x.classList.toggle('on',x.dataset.board===theme.board));
  document.querySelectorAll('[data-pset]').forEach(x=>x.classList.toggle('on',x.dataset.pset===theme.pset));
  if(save){ try{localStorage.setItem('chessTheme',JSON.stringify(theme));}catch(e){} }
}

// ---------- keyboard / gamepad: arrows move a cursor, Enter selects ----------
let kc=52, kbOn=false;
const DIRS={ArrowLeft:[0,-1],ArrowRight:[0,1],ArrowUp:[-1,0],ArrowDown:[1,0]};
document.addEventListener('keydown',e=>{
  if($('menu').style.display==='flex'||$('endModal').style.display==='flex') return;
  const free=!document.activeElement||document.activeElement===document.body;
  if(DIRS[e.key]&&free){
    e.preventDefault();
    const vi=flipped?63-kc:kc;
    const [dr,dc]=DIRS[e.key];
    const r=Math.max(0,Math.min(7,(vi>>3)+dr)), c=Math.max(0,Math.min(7,(vi&7)+dc));
    const nv=r*8+c;
    kc=flipped?63-nv:nv;
    kbOn=true;
    render();
  } else if((e.key==='Enter'||e.key===' ')&&free){
    e.preventDefault();
    kbOn=true;
    const el=document.querySelector('[data-i="'+kc+'"]');
    if(el) el.click();
  } else if(e.key==='Escape'&&free){
    sel=null; render();
  }
});

$('board').onclick=e=>{
  const d=e.target.closest('.sq');
  if(!d) return;
  const i=+d.dataset.i;
  const hits=targets().filter(m=>m.to===i);
  if(hits.length&&canMove()){
    if(hits[0].promo) showPromo(hits);
    else play(hits[0]);
    return;
  }
  const p=S.board[i];
  sel=(p&&p[0]===S.turn&&canMove())?i:null;
  render();
};

$('log').onclick=e=>{
  const t=e.target.closest('.mv');
  if(t) replayGo(+t.dataset.k);
};
$('r0').onclick=()=>replayGo(0);
$('r1').onclick=()=>replayGo(currentPos()-1);
$('r2').onclick=()=>replayGo(currentPos()+1);
$('r3').onclick=()=>replayGo(moveList.length);
$('rexit').onclick=exitReplay;

$('mode').onchange=newGame;
$('undo').onclick=undo;
$('new').onclick=()=>{ if(mode.kind==='online') return; newGame(); };
$('flip').onclick=()=>{flipped=!flipped;render();};
$('create').onclick=createRoom;
$('join').onclick=()=>joinRoom($('code').value);

// main menu
document.querySelectorAll('[data-bot]').forEach(t=>t.onclick=()=>{
  $('menu').style.display='none';
  startGame('bot',t.dataset.bot);
});
$('tLocal').onclick=()=>{ $('menu').style.display='none'; startGame('local',tcChoice); };
$('tOnline').onclick=()=>{ $('menu').style.display='none'; startGame('online','0'); };
document.querySelectorAll('.chip').forEach(c=>c.onclick=()=>{
  tcChoice=c.dataset.tc;
  document.querySelectorAll('.chip').forEach(x=>x.classList.toggle('on',x===c));
});
$('menuContinue').onclick=()=>{$('menu').style.display='none';};
$('menuExit').onclick=menuExit;
$('menuBtn').onclick=openMenu;
$('eReplay').onclick=()=>{$('endModal').style.display='none';};
$('eNew').onclick=()=>{$('endModal').style.display='none';newGame();};
$('eMenu').onclick=()=>{$('endModal').style.display='none';openMenu();};

document.querySelectorAll('[data-board]').forEach(x=>x.onclick=()=>{ theme.board=x.dataset.board; applyTheme(true); });
document.querySelectorAll('[data-pset]').forEach(x=>x.onclick=()=>{ theme.pset=x.dataset.pset; applyTheme(true); });
applyTheme(false);

// whole-screen flip (on by default, saved on this device)
let screenFlip=false;
function setScreenFlip(v){
  screenFlip=v;
  document.documentElement.classList.toggle('sideways',v);
  try{localStorage.setItem('chessFlip',v?'1':'0');}catch(e){}
  $('flipScreen').textContent=v?'⟲ Обычный экран':'⟲ Перевернуть экран';
}
$('flipScreen').onclick=()=>setScreenFlip(!screenFlip);
setScreenFlip(false);

document.querySelectorAll('[data-col]').forEach(c=>c.onclick=()=>{
  humanColor=c.dataset.col;
  document.querySelectorAll('[data-col]').forEach(x=>x.classList.toggle('on',x===c));
});

setInterval(tick,100);
newGame();
openMenu();
</script>
</body>
</html># chess
это игра про шахматы
