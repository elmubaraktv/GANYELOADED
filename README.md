<meta name='viewport' content='width=device-width, initial-scale=1'/><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover, user-scalable=yes">
<meta name="theme-color" content="#0d0d11">
<meta name="apple-mobile-web-app-capable" content="yes">
<title>GANYELOADED PRO • Official Music Streaming</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Outfit:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

<!-- Firebase Compat SDK -->
<script src="https://www.gstatic.com/firebasejs/10.14.1/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.14.1/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.14.1/firebase-database-compat.js"></script>

<style>
:root{
  --r:#e8352a;--r2:#b02b21;--r3:#ff6b6b;
  --cyan:#00d4d4;--gold:#ffd700;--gold2:#ffb347;
  --bg:#0d0d11;--bg2:#141418;--bg3:#1c1c24;
  --card:rgba(255,255,255,0.045);--card2:rgba(255,255,255,0.085);
  --border:rgba(255,255,255,0.08);--borderl:rgba(232,53,42,0.28);
  --txt:#f0f0fc;--muted:#68688a;--green:#00e676;--pink:#ff3366;
  --D:'Bebas Neue',cursive;--B:'Outfit',sans-serif;--t:.28s ease;
  --topbar-bg:rgba(10,10,15,.98);--mini-bg:rgba(10,10,15,.98);
}
/* DAY MODE */
body.day{
  --bg:#f0f2f8;--bg2:#e4e7f0;--bg3:#d8dce8;
  --card:rgba(0,0,0,0.04);--card2:rgba(0,0,0,0.08);
  --border:rgba(0,0,0,0.10);--borderl:rgba(232,53,42,0.25);
  --txt:#0d0d20;--muted:#7070a0;
  --topbar-bg:rgba(240,242,248,.98);--mini-bg:rgba(240,242,248,.98);
}
body.day #playerView{ background:var(--bg); }
body.day .top-bar{ background:var(--topbar-bg); }
body.day .mini-player{ background:var(--mini-bg); }
body.day #splash{ background:var(--bg); }
body.day .modal,body.day .modal-lg{ background:var(--bg2) !important; }
body.day .overlay{ background:rgba(200,205,220,.7) !important; }
body.day .art-bg-blur{ filter:blur(28px) brightness(.55); }
/* Theme toggle button */
.theme-btn{background:none;border:1.5px solid var(--border);border-radius:50%;width:34px;height:34px;display:flex;align-items:center;justify-content:center;cursor:pointer;color:var(--muted);font-size:.85rem;transition:var(--t);margin-right:6px;flex-shrink:0;}
.theme-btn:hover{border-color:var(--gold);color:var(--gold);transform:rotate(20deg);}
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
html,body{height:100%;overflow:hidden;}
body{font-family:var(--B);background:var(--bg);color:var(--txt);display:flex;flex-direction:column;}

/* SPLASH */
#splash{position:fixed;inset:0;z-index:9999;background:var(--bg);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px;transition:opacity .5s ease;}
#splash.gone{opacity:0;pointer-events:none;}
.splash-logo{width:90px;height:90px;display:flex;align-items:center;justify-content:center;animation:splPulse 1.4s ease-in-out infinite alternate;}
@keyframes splPulse{from{filter:drop-shadow(0 0 12px rgba(0,230,118,.5)) drop-shadow(0 0 6px rgba(0,176,255,.4));}to{filter:drop-shadow(0 0 30px rgba(0,230,118,.9)) drop-shadow(0 0 18px rgba(0,176,255,.8));}}
.splash-name{font-family:var(--D);font-size:1.6rem;letter-spacing:4px;color:var(--txt);}
.splash-tag{font-size:.58rem;color:var(--r);font-weight:700;letter-spacing:6px;text-transform:uppercase;}
.splash-owner{font-size:.5rem;color:var(--muted);letter-spacing:3px;text-transform:uppercase;}
.splash-bar{width:150px;height:3px;background:rgba(255,255,255,.08);border-radius:3px;overflow:hidden;margin-top:4px;}
.splash-fill{height:100%;background:linear-gradient(90deg,var(--r),var(--gold),var(--cyan));border-radius:3px;width:0%;transition:width .4s ease;}
.splash-status{font-size:.5rem;color:var(--muted);letter-spacing:1px;min-height:.9rem;}

/* VIEWS */
#homeView{flex:1;display:flex;flex-direction:column;overflow-y:auto;overflow-x:hidden;opacity:0;transition:opacity .4s ease;-webkit-overflow-scrolling:touch;}
#homeView.show{opacity:1;}
#playerView{position:fixed;inset:0;z-index:500;display:flex;flex-direction:column;background:var(--bg);transform:translateY(100%);transition:transform .4s cubic-bezier(.4,0,.2,1);}
#playerView.open{transform:translateY(0);}

/* TOP BAR - sticky */
.top-bar{background:rgba(10,10,15,.98);backdrop-filter:blur(30px);-webkit-backdrop-filter:blur(30px);border-bottom:1px solid var(--borderl);padding:.6rem 1rem;display:flex;align-items:center;justify-content:space-between;flex-shrink:0;position:sticky;top:0;z-index:50;}
.top-bar::after{content:'';position:absolute;bottom:0;left:0;right:0;height:1px;background:linear-gradient(90deg,transparent,var(--r) 40%,var(--gold) 60%,transparent);}
.logo-row{display:flex;align-items:center;gap:9px;cursor:pointer;user-select:none;}
.logo-box{width:34px;height:34px;display:flex;align-items:center;justify-content:center;filter:drop-shadow(0 0 6px rgba(0,230,118,.5));}
.logo-texts{display:flex;flex-direction:column;line-height:1.1;}
.logo-main{font-family:var(--D);font-size:.96rem;letter-spacing:2.5px;}
.logo-tag{font-size:.43rem;color:var(--r);font-weight:700;letter-spacing:4px;text-transform:uppercase;}

/* AUTH */
.auth-area{position:relative;display:flex;align-items:center;}
.ava-guest{width:36px;height:36px;border-radius:50%;border:2px solid var(--borderl);background:var(--bg3);cursor:pointer;display:flex;align-items:center;justify-content:center;transition:var(--t);flex-shrink:0;}
.ava-guest:hover{border-color:var(--r);transform:scale(1.06);}
.ava-guest-icon{font-size:1.4rem;color:var(--muted);}
.auth-logged{display:flex;align-items:center;gap:7px;cursor:pointer;position:relative;}
.auth-name{font-size:.7rem;font-weight:700;color:var(--txt);max-width:80px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.auth-role-badge{font-size:.46rem;padding:1px 6px;border-radius:10px;font-weight:700;text-transform:uppercase;letter-spacing:.5px;display:block;}
.auth-role-badge.artist{background:rgba(255,215,0,.15);color:var(--gold);border:1px solid rgba(255,215,0,.3);}
.auth-role-badge.listener{background:rgba(0,212,212,.12);color:var(--cyan);border:1px solid rgba(0,212,212,.25);}
.ava-initials{width:34px;height:34px;border-radius:50%;background:linear-gradient(135deg,var(--gold),var(--r));display:flex;align-items:center;justify-content:center;font-size:.64rem;font-weight:800;color:#000;flex-shrink:0;border:2px solid rgba(255,215,0,.4);}
.user-dropdown{position:absolute;top:46px;right:0;background:var(--bg3);border:1px solid var(--border);border-radius:18px;padding:6px;min-width:168px;z-index:200;box-shadow:0 16px 50px rgba(0,0,0,.8);display:none;}
.user-dropdown.show{display:block;animation:dropIn .22s ease;}
@keyframes dropIn{from{opacity:0;transform:translateY(-8px) scale(.96);}to{opacity:1;transform:translateY(0) scale(1);}}
.dd-header{padding:9px 13px 7px;border-bottom:1px solid var(--border);margin-bottom:4px;}
.dd-uname{font-size:.76rem;font-weight:800;color:var(--txt);}
.dd-email{font-size:.56rem;color:var(--muted);margin-top:1px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;max-width:140px;}
.dd-pts{font-size:.6rem;color:var(--gold);font-weight:700;margin-top:3px;display:flex;align-items:center;gap:4px;}
.dd-item{padding:8px 12px;font-size:.73rem;font-weight:600;cursor:pointer;border-radius:11px;transition:.18s;display:flex;align-items:center;gap:8px;color:var(--txt);}
.dd-item:hover{background:var(--card2);}
.dd-item.danger{color:var(--r);}

/* ADS BANNER */
.ads-banner{flex-shrink:0;background:linear-gradient(135deg,#08081a,#10101e);border-bottom:1px solid var(--border);overflow:hidden;position:relative;height:58px;}
.ads-track{display:flex;align-items:center;height:100%;animation:scrollAds 32s linear infinite;}
.ads-track:hover{animation-play-state:paused;}
.ad-item{display:flex;align-items:center;gap:10px;padding:0 22px;white-space:nowrap;flex-shrink:0;}
.ad-rank{font-family:var(--D);font-size:1.1rem;color:var(--gold);opacity:.65;min-width:28px;}
.ad-badge{width:36px;height:36px;border-radius:9px;border:1px solid var(--border);background:var(--bg3);display:flex;align-items:center;justify-content:center;font-size:1.2rem;flex-shrink:0;}
.ad-badge img{width:100%;height:100%;border-radius:9px;object-fit:cover;}
.ad-info{display:flex;flex-direction:column;}
.ad-name{font-size:.72rem;font-weight:700;color:var(--txt);}
.ad-sub{font-size:.56rem;color:var(--gold);font-weight:600;}
.ad-plays{font-size:.52rem;color:var(--muted);}
.ad-sep{width:1px;height:30px;background:var(--border);margin:0 8px;flex-shrink:0;}
.ads-label{position:absolute;left:0;top:0;bottom:0;width:58px;background:linear-gradient(90deg,#08081a 60%,transparent);display:flex;align-items:center;padding-left:8px;z-index:2;pointer-events:none;}
.ads-label-txt{font-size:.44rem;font-weight:800;color:var(--gold);text-transform:uppercase;letter-spacing:2px;}
.ads-fade-r{position:absolute;right:0;top:0;bottom:0;width:42px;background:linear-gradient(270deg,#08081a,transparent);z-index:2;pointer-events:none;}
@keyframes scrollAds{0%{transform:translateX(0);}100%{transform:translateX(-50%);}}

/* STATS */
.stats-strip{background:var(--bg2);border-bottom:1px solid var(--border);padding:.38rem 1rem;flex-shrink:0;}
.stats-row{display:flex;justify-content:center;gap:.5rem;flex-wrap:wrap;}
.chip{background:var(--card2);border:1px solid var(--border);padding:.16rem .7rem;border-radius:50px;display:inline-flex;align-items:center;gap:5px;font-weight:600;font-size:.61rem;}
.chip i{color:var(--r);}
.chip.gc{cursor:pointer;transition:var(--t);}
.chip.gc i{color:var(--gold);}
.chip.gc:hover{border-color:var(--gold);background:rgba(255,215,0,.07);}

/* WINNER BAR */
.winner-bar{margin:.4rem .9rem;background:linear-gradient(120deg,rgba(255,215,0,.18),rgba(255,179,71,.06));border:1px solid rgba(255,215,0,.35);border-radius:16px;padding:.55rem .9rem;display:flex;align-items:center;gap:9px;flex-shrink:0;}
.winner-txt{font-size:.65rem;font-weight:700;}
.winner-sub{font-size:.55rem;color:var(--muted);}

/* CHALLENGE BAR */
.chal-bar{margin:.55rem .9rem;background:linear-gradient(120deg,rgba(232,53,42,.14),rgba(255,107,107,.04));border:1px solid var(--borderl);border-radius:18px;padding:.66rem 1rem;display:flex;justify-content:space-between;align-items:center;cursor:pointer;transition:var(--t);flex-shrink:0;overflow:hidden;position:relative;}
.chal-bar::before{content:'';position:absolute;top:0;left:-100%;width:100%;height:100%;background:linear-gradient(90deg,transparent,rgba(255,255,255,.025),transparent);transition:left .55s;}
.chal-bar:hover::before{left:100%;}
.chal-bar:hover{border-color:var(--r);}
.chal-l{display:flex;align-items:center;gap:9px;}
.chal-icon{width:30px;height:30px;border-radius:8px;background:linear-gradient(135deg,var(--gold),var(--gold2));display:flex;align-items:center;justify-content:center;font-size:.82rem;color:#000;flex-shrink:0;}
.chal-title{font-size:.73rem;font-weight:700;}
.chal-sub{font-size:.56rem;color:var(--muted);}

/* STORE BANNER */
.store-banner{margin:.4rem .9rem;background:linear-gradient(135deg,rgba(0,212,212,.12),rgba(0,180,255,.06));border:1px solid rgba(0,212,212,.3);border-radius:16px;padding:.7rem 1rem;display:flex;align-items:center;justify-content:space-between;cursor:pointer;transition:var(--t);flex-shrink:0;}
.store-banner:hover{border-color:var(--cyan);background:rgba(0,212,212,.08);}
.store-l{display:flex;align-items:center;gap:10px;}
.store-icon{width:36px;height:36px;border-radius:10px;background:linear-gradient(135deg,var(--cyan),#0066cc);display:flex;align-items:center;justify-content:center;font-size:1rem;color:#fff;}
.store-title{font-size:.78rem;font-weight:700;}
.store-badge{background:var(--gold);color:#000;font-size:.45rem;font-weight:800;padding:2px 8px;border-radius:20px;text-transform:uppercase;letter-spacing:1px;}

/* NEWS TICKER */
.news-ticker{flex-shrink:0;background:var(--bg2);border-bottom:1px solid var(--border);padding:.35rem 0;overflow:hidden;white-space:nowrap;}
.news-track{display:inline-block;animation:scrollNews 25s linear infinite;}
.news-track:hover{animation-play-state:paused;}
.news-item{display:inline-block;margin-right:40px;font-size:.62rem;}
.news-item i{color:var(--r);margin-right:6px;}
.news-item strong{color:var(--gold);margin-right:4px;}
@keyframes scrollNews{0%{transform:translateX(0);}100%{transform:translateX(-50%);}}

/* TABS */
.cat-tabs{padding:.48rem .9rem .26rem;display:flex;gap:.48rem;overflow-x:auto;white-space:nowrap;scrollbar-width:none;flex-shrink:0;}
.cat-tabs::-webkit-scrollbar{display:none;}
.ctab{background:var(--card);border:1px solid var(--border);padding:.3rem .9rem;border-radius:50px;font-size:.67rem;font-weight:600;cursor:pointer;color:var(--muted);transition:var(--t);}
.ctab.on{background:var(--r);border-color:var(--r);color:#fff;}

/* LYRICS */
#lyricsContent{padding:.5rem 0;overflow-y:auto;}
.lyric-line{font-size:.87rem;line-height:1.9;color:var(--muted);padding:.18rem 0;transition:color .3s,transform .3s;cursor:default;opacity:0;transform:translateY(14px);animation:lyricIn .4s forwards;}
.lyric-line.active{color:var(--txt);font-weight:700;font-size:.93rem;transform:scale(1.03);}
.lyric-line.blank{height:.9rem;}
@keyframes lyricIn{to{opacity:1;transform:translateY(0);}}
.section{padding:.3rem .9rem;flex-shrink:0;}
.sec-head{display:flex;align-items:center;gap:7px;margin-bottom:.5rem;font-family:var(--D);font-size:.88rem;letter-spacing:2px;}
.dot{width:7px;height:7px;border-radius:50%;background:var(--r);animation:blink 1.6s infinite;}
@keyframes blink{0%,100%{opacity:1;}50%{opacity:.18;}}
.hscroll{display:flex;overflow-x:auto;gap:.6rem;padding-bottom:.28rem;scrollbar-width:none;}
.hscroll::-webkit-scrollbar{display:none;}
.tc{flex:0 0 122px;background:var(--card);border:1px solid var(--border);border-radius:16px;padding:.72rem .7rem;cursor:pointer;transition:var(--t);}
.tc:hover{transform:translateY(-3px);border-color:var(--borderl);}
.tc-num{font-family:var(--D);font-size:1.55rem;color:var(--r);opacity:.5;line-height:1;margin-bottom:.26rem;}
.tc-title{font-weight:700;font-size:.71rem;margin-bottom:2px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.tc-artist{font-size:.55rem;color:var(--muted);}
.tc-pts{font-size:.54rem;color:var(--r);margin-top:4px;font-weight:700;}

/* NEWS CARD */
.news-card{flex-shrink:0;margin:.4rem .9rem;background:var(--card);border:1px solid var(--border);border-radius:16px;padding:.7rem .9rem;cursor:pointer;transition:var(--t);}
.news-card:hover{border-color:var(--cyan);}
.news-card-title{font-size:.7rem;font-weight:700;color:var(--cyan);margin-bottom:3px;}
.news-card-preview{font-size:.6rem;color:var(--muted);}
.news-card-meta{font-size:.48rem;color:var(--muted);margin-top:5px;display:flex;gap:10px;}

/* SEARCH */
.srch{padding:.26rem .9rem;flex-shrink:0;}
.sbox{display:flex;align-items:center;gap:9px;background:var(--card2);border:1px solid var(--border);border-radius:50px;padding:.46rem 1rem;transition:border .2s;}
.sbox:focus-within{border-color:var(--borderl);}
.sbox i{color:var(--muted);font-size:.78rem;}
.sbox input{flex:1;background:transparent;border:none;color:var(--txt);font-family:var(--B);font-size:.8rem;outline:none;}
.sbox input::placeholder{color:var(--muted);}

/* SONGS */
.songs-wrap{flex:1;padding:.3rem .9rem .4rem;}
.scard{background:var(--card);border:1px solid var(--border);border-radius:18px;display:flex;align-items:center;gap:.7rem;padding:.62rem .78rem;margin-bottom:.48rem;transition:var(--t);position:relative;overflow:hidden;}
.scard::before{content:'';position:absolute;left:0;top:0;bottom:0;width:3px;background:var(--r);opacity:0;border-radius:0 2px 2px 0;transition:opacity .2s;}
.scard:hover{border-color:var(--borderl);background:var(--card2);transform:translateX(3px);}
.scard:hover::before,.scard.playing::before{opacity:1;}
.scard.playing{border-color:rgba(0,230,118,.28);background:rgba(0,230,118,.035);}
.scard.playing::before{background:var(--green);}
.sthumb{position:relative;flex-shrink:0;}
.simg{width:50px;height:50px;border-radius:13px;object-fit:cover;border:1px solid var(--border);background:var(--bg3);}
.wave-ov{position:absolute;inset:0;border-radius:13px;background:rgba(0,230,118,.4);display:none;align-items:center;justify-content:center;gap:2px;}
.scard.playing .wave-ov{display:flex;}
.wave-ov span{display:block;width:3px;border-radius:2px;background:#fff;animation:wv .8s ease-in-out infinite;}
.wave-ov span:nth-child(1){height:7px;animation-delay:0s;}
.wave-ov span:nth-child(2){height:14px;animation-delay:.12s;}
.wave-ov span:nth-child(3){height:9px;animation-delay:.25s;}
.wave-ov span:nth-child(4){height:16px;animation-delay:.08s;}
@keyframes wv{0%,100%{transform:scaleY(.4);}50%{transform:scaleY(1);}}
.sinfo{flex:1;min-width:0;}
.stitle{font-weight:700;font-size:.81rem;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;margin-bottom:1px;}
.sartist{font-size:.59rem;color:var(--muted);margin-bottom:3px;}
.sbadges{display:flex;gap:4px;}
.sbadge{background:rgba(232,53,42,.1);border:1px solid rgba(232,53,42,.18);padding:1px 6px;border-radius:30px;font-size:.47rem;font-weight:700;color:var(--r3);display:inline-flex;align-items:center;gap:3px;}
.sacts{display:flex;gap:5px;flex-shrink:0;}
.ibtn{width:34px;height:34px;border-radius:50%;border:none;cursor:pointer;display:inline-flex;align-items:center;justify-content:center;font-size:.78rem;transition:var(--t);}
.btn-p{background:var(--r);color:#fff;box-shadow:0 3px 10px rgba(232,53,42,.4);}
.btn-p:hover{transform:scale(1.1);}
.btn-p.on{background:var(--green);box-shadow:0 3px 12px rgba(0,230,118,.4);animation:pp 1.4s infinite;}
@keyframes pp{0%{box-shadow:0 0 0 0 rgba(0,230,118,.5);}70%{box-shadow:0 0 0 8px rgba(0,230,118,0);}100%{box-shadow:0 0 0 0 rgba(0,230,118,0);}}
.btn-l{background:var(--card2);border:1px solid var(--border);color:var(--muted);}
.btn-l:hover{border-color:rgba(255,51,102,.5);color:var(--pink);}
.btn-l.on{background:rgba(255,51,102,.15);border-color:var(--pink);color:var(--pink);}
.btn-l.on i{animation:hp .35s cubic-bezier(.34,1.5,.64,1);}
@keyframes hp{0%{transform:scale(1);}50%{transform:scale(1.6);}100%{transform:scale(1);}}
.btn-c{background:var(--card2);border:1px solid var(--border);color:var(--muted);}
.btn-c:hover{border-color:rgba(0,212,212,.4);color:var(--cyan);}

/* MINI PLAYER - sticky */
.mini-player{flex-shrink:0;background:rgba(10,10,15,.98);backdrop-filter:blur(30px);border-top:1px solid var(--borderl);position:sticky;bottom:0;}
.mini-prog-track{height:2px;background:rgba(255,255,255,.06);}
.mini-prog-fill{height:100%;background:linear-gradient(90deg,var(--r),var(--cyan));width:0%;transition:width .4s linear;}
.mini-inner{display:flex;align-items:center;gap:9px;padding:8px 12px;}
.mini-art{width:43px;height:43px;border-radius:11px;object-fit:cover;border:1px solid var(--borderl);cursor:pointer;flex-shrink:0;transition:transform .2s;background:var(--bg3);}
.mini-art:hover{transform:scale(1.06);}
.mini-info{flex:1;min-width:0;cursor:pointer;}
.mini-title{font-weight:700;font-size:.78rem;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.mini-artist{font-size:.58rem;color:var(--muted);}
.mini-ctrls{display:flex;gap:5px;align-items:center;}
.mc{background:none;border:none;color:var(--txt);width:34px;height:34px;border-radius:50%;cursor:pointer;display:inline-flex;align-items:center;justify-content:center;font-size:.82rem;transition:var(--t);}
.mc:hover{background:var(--card2);transform:scale(1.1);}
.mc.main{background:var(--r);width:40px;height:40px;font-size:.95rem;}

/* PLAYER */
.pv-nav{display:flex;align-items:center;justify-content:space-between;padding:.62rem 1rem;flex-shrink:0;}
.pv-back{background:none;border:none;color:var(--txt);font-size:1.05rem;cursor:pointer;width:36px;height:36px;display:flex;align-items:center;justify-content:center;border-radius:50%;transition:var(--t);}
.pv-back:hover{background:var(--card2);}
.pv-tabs{display:flex;gap:1.3rem;}
.pvtab{font-size:.77rem;font-weight:600;color:var(--muted);cursor:pointer;padding-bottom:3px;border-bottom:2px solid transparent;transition:var(--t);}
.pvtab.on{color:var(--txt);border-color:var(--cyan);}
.pv-more-btn{background:none;border:none;color:var(--txt);font-size:1.05rem;cursor:pointer;width:36px;height:36px;display:flex;align-items:center;justify-content:center;border-radius:50%;transition:var(--t);}
.pv-more-btn:hover{background:var(--card2);}
.art-wrap{width:100%;flex-shrink:0;background:#000;position:relative;overflow:hidden;}
.art-bg-blur{position:absolute;inset:-20px;background-size:cover;background-position:center;filter:blur(28px) brightness(.26);z-index:0;}
.art-img{width:100%;height:100%;object-fit:contain;display:block;position:relative;z-index:1;transition:opacity .4s;background:var(--bg3);}
.pv-info{padding:.7rem 1rem .26rem;flex-shrink:0;}
.pv-title{font-family:var(--D);font-size:1.42rem;letter-spacing:1.5px;margin-bottom:2px;}
.pv-artist{font-size:.77rem;color:var(--cyan);display:flex;align-items:center;gap:4px;font-weight:600;}
.pv-actions{display:flex;justify-content:space-around;padding:.48rem .5rem;border-bottom:1px solid var(--border);flex-shrink:0;}
.pva{display:flex;flex-direction:column;align-items:center;gap:4px;cursor:pointer;transition:var(--t);min-width:46px;padding:.2rem 0;}
.pva:hover .pva-icon{color:var(--cyan);}
.pva-icon{font-size:1.1rem;color:var(--muted);transition:color .2s;}
.pva-icon.liked{color:var(--pink);}
.pva-label{font-size:.5rem;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:.5px;}
.pv-seek-area{padding:.5rem 1rem .1rem;flex-shrink:0;}
.pv-times{display:flex;justify-content:space-between;font-size:.61rem;color:var(--muted);font-weight:600;margin-bottom:6px;}
.seek-track{width:100%;height:4px;border-radius:4px;background:rgba(255,255,255,.13);position:relative;cursor:pointer;}
.seek-fill{height:100%;border-radius:4px;background:linear-gradient(90deg,var(--cyan),var(--r3));pointer-events:none;}
.seek-thumb{width:14px;height:14px;border-radius:50%;background:var(--cyan);position:absolute;top:50%;transform:translate(-50%,-50%);box-shadow:0 0 8px rgba(0,212,212,.7);cursor:grab;}
.pv-vol-row{display:flex;align-items:center;gap:7px;padding:.05rem 1rem .12rem;flex-shrink:0;}
.vol-mute-btn{background:none;border:none;color:var(--muted);cursor:pointer;width:22px;height:22px;display:flex;align-items:center;justify-content:center;font-size:.75rem;flex-shrink:0;transition:var(--t);padding:0;}
.vol-mute-btn:hover{color:var(--cyan);}
.vol-track{width:90px;height:3px;border-radius:3px;background:rgba(255,255,255,.12);position:relative;cursor:pointer;flex-shrink:0;}
.vol-fill{height:100%;border-radius:3px;background:linear-gradient(90deg,var(--muted),var(--cyan));pointer-events:none;}
.vol-thumb{width:11px;height:11px;border-radius:50%;background:var(--cyan);position:absolute;top:50%;transform:translate(-50%,-50%);cursor:grab;}
.vol-pct{font-size:.56rem;color:var(--muted);font-weight:600;min-width:24px;}
.pv-ctrls{display:flex;justify-content:center;align-items:center;gap:1.2rem;padding:.38rem 1rem;flex-shrink:0;}
.pctl{background:none;border:none;color:var(--txt);width:42px;height:42px;border-radius:50%;cursor:pointer;display:inline-flex;align-items:center;justify-content:center;font-size:1.05rem;transition:var(--t);}
.pctl:hover{background:var(--card2);transform:scale(1.08);}
.pctl.big{width:60px;height:60px;font-size:1.45rem;background:var(--cyan);color:#000;box-shadow:0 6px 24px rgba(0,212,212,.4);}
.pctl.big:hover{transform:scale(1.07);}
.pctl.sm{font-size:.86rem;color:var(--muted);}
.pctl.sm.on{color:var(--cyan);}
.pv-panel{flex:1;overflow-y:auto;padding:.85rem 1rem;scrollbar-width:none;}
.pv-panel::-webkit-scrollbar{display:none;}
.discover-txt{font-size:.82rem;line-height:1.78;color:var(--muted);}
.discover-txt strong{color:var(--txt);}

/* COMMENTS */
.cmts-outer{flex:1;display:flex;flex-direction:column;overflow:hidden;min-height:0;}
.cmts-wrap{flex:1;overflow-y:auto;-webkit-overflow-scrolling:touch;scrollbar-width:thin;scrollbar-color:var(--borderl) transparent;padding:.52rem 1rem 0;}
.cmts-wrap::-webkit-scrollbar{width:3px;}
.cmts-wrap::-webkit-scrollbar-thumb{background:var(--borderl);border-radius:3px;}
.cmts-heading{font-size:.64rem;font-weight:800;color:var(--muted);text-transform:uppercase;letter-spacing:2px;margin-bottom:.52rem;display:flex;align-items:center;gap:6px;position:sticky;top:0;background:var(--bg);padding:4px 0 6px;z-index:2;}
.fb-badge{font-size:.5rem;background:rgba(0,230,118,.1);border:1px solid rgba(0,230,118,.2);color:var(--green);padding:2px 7px;border-radius:20px;font-weight:700;}
.cmt-item{background:var(--card2);border-radius:14px;padding:.46rem .72rem;margin-bottom:.35rem;animation:slideIn .22s ease;border-left:3px solid transparent;}
.cmt-item:hover{border-left-color:var(--r);}
@keyframes slideIn{from{opacity:0;transform:translateY(6px);}to{opacity:1;transform:translateY(0);}}
.cmt-user{font-size:.58rem;font-weight:800;color:var(--r);margin-bottom:2px;display:flex;align-items:center;gap:5px;}
.cmt-time{font-size:.49rem;color:var(--muted);font-weight:400;}
.cmt-text{font-size:.73rem;line-height:1.4;}
.no-cmt{font-size:.72rem;color:var(--muted);text-align:center;padding:1.2rem 0;}
.cmt-count{font-size:.57rem;color:var(--muted);margin-left:auto;}
.cmt-loading{text-align:center;padding:.8rem;color:var(--muted);font-size:.7rem;}
.cmt-bar{display:flex;gap:8px;padding:.46rem 1rem;flex-shrink:0;border-top:1px solid var(--border);background:var(--bg);}
.cmt-bar input{flex:1;background:var(--card2);border:1px solid var(--border);border-radius:50px;padding:9px 14px;color:var(--txt);font-family:var(--B);font-size:.77rem;outline:none;transition:border .2s;}
.cmt-bar input:focus{border-color:var(--borderl);}
.cmt-post-btn{background:var(--r);border:none;border-radius:50px;padding:0 16px;color:#fff;cursor:pointer;font-weight:700;font-size:.7rem;font-family:var(--B);transition:var(--t);min-width:52px;height:38px;display:flex;align-items:center;justify-content:center;}
.cmt-post-btn:hover{background:var(--r2);}
.cmt-post-btn:disabled{opacity:.6;pointer-events:none;}

/* MODALS */
.overlay{position:fixed;inset:0;z-index:2000;background:rgba(0,0,0,.88);backdrop-filter:blur(22px);display:flex;align-items:center;justify-content:center;opacity:0;visibility:hidden;transition:opacity .3s,visibility .3s;}
.overlay.open{opacity:1;visibility:visible;}
.modal{background:linear-gradient(145deg,#111128,#09091a);border:1px solid var(--border);width:92%;max-width:400px;border-radius:30px;padding:1.7rem 1.55rem;position:relative;box-shadow:0 40px 80px rgba(0,0,0,.75);transform:scale(.93) translateY(14px);transition:transform .35s cubic-bezier(.34,1.1,.64,1);}
.overlay.open .modal{transform:scale(1) translateY(0);}
.modal-lg{background:linear-gradient(145deg,#111128,#09091a);border:1px solid var(--border);width:92%;max-width:440px;max-height:88vh;border-radius:30px;padding:1.7rem 1.55rem;position:relative;box-shadow:0 40px 80px rgba(0,0,0,.75);transform:scale(.93) translateY(12px);transition:transform .3s;overflow-y:auto;}
.overlay.open .modal-lg{transform:scale(1) translateY(0);}
.mx{position:absolute;top:-11px;right:-11px;width:31px;height:31px;border-radius:50%;background:rgba(255,255,255,.12);border:1px solid rgba(255,255,255,.18);color:#fff;font-size:.74rem;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:var(--t);z-index:5;}
.mx:hover{background:var(--r);border-color:var(--r);transform:rotate(90deg) scale(1.1);}
.micons{display:flex;justify-content:center;gap:.9rem;margin-bottom:.8rem;font-size:1.35rem;animation:fi 2.5s ease-in-out infinite alternate;}
@keyframes fi{0%{transform:translateY(0);}100%{transform:translateY(-7px);}}
.mtitle{font-family:var(--D);font-size:1.75rem;letter-spacing:3px;text-align:center;margin-bottom:3px;background:linear-gradient(135deg,var(--r),var(--gold));-webkit-background-clip:text;background-clip:text;color:transparent;}
.msub{text-align:center;font-size:.63rem;color:var(--muted);margin-bottom:1rem;}
.auth-mode-tabs{display:flex;background:rgba(255,255,255,.05);border-radius:50px;padding:3px;margin-bottom:.9rem;}
.amt{flex:1;text-align:center;padding:7px;border-radius:50px;font-size:.7rem;font-weight:700;cursor:pointer;transition:var(--t);color:var(--muted);}
.amt.on{background:var(--r);color:#fff;}
.role-pick{display:flex;gap:8px;margin-bottom:.9rem;}
.role-btn{flex:1;padding:10px 6px;border-radius:16px;border:1.5px solid var(--border);background:var(--card);cursor:pointer;text-align:center;transition:var(--t);}
.role-btn.on{border-color:var(--r);background:rgba(232,53,42,.1);}
.role-btn i{font-size:1.2rem;color:var(--muted);display:block;margin-bottom:4px;}
.role-btn.on i{color:var(--r);}
.role-btn span{font-size:.68rem;font-weight:700;color:var(--muted);}
.role-btn.on span{color:var(--txt);}
.mfield{margin-bottom:.7rem;}
.mfield input,.mfield select{width:100%;padding:11px 16px;border-radius:50px;border:1.5px solid rgba(232,53,42,.2);background:rgba(5,5,20,.8);color:var(--txt);font-family:var(--B);font-size:.82rem;outline:none;transition:var(--t);}
.mfield select option{background:var(--bg3);}
.mfield input:focus,.mfield select:focus{border-color:var(--r);}
.mfield input.ef{border-color:var(--r);animation:shake .35s ease;}
@keyframes shake{0%,100%{transform:translateX(0);}20%,60%{transform:translateX(-5px);}40%,80%{transform:translateX(5px);}}
.ferr{font-size:.58rem;color:var(--r3);margin-top:4px;padding-left:14px;display:none;}
.ferr.show{display:block;}
.mbtn{width:100%;padding:13px;border:none;border-radius:50px;background:linear-gradient(95deg,var(--r),var(--r2));color:#fff;font-family:var(--D);font-size:1rem;letter-spacing:2px;cursor:pointer;margin-top:4px;transition:var(--t);box-shadow:0 5px 20px rgba(232,53,42,.35);display:flex;align-items:center;justify-content:center;gap:8px;}
.mbtn:hover{transform:scale(1.02);}
.mbtn:disabled{opacity:.7;pointer-events:none;}
.mbtn.gold{background:linear-gradient(95deg,var(--gold),var(--gold2));color:#000;}
.msm-title{font-family:var(--D);font-size:1.24rem;letter-spacing:2px;text-align:center;margin-bottom:3px;background:linear-gradient(135deg,var(--r),var(--gold));-webkit-background-clip:text;background-clip:text;color:transparent;}
.admin-tabs{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:1rem;}
.atab{padding:6px 12px;border-radius:50px;border:1px solid var(--border);font-size:.67rem;font-weight:700;cursor:pointer;color:var(--muted);transition:var(--t);}
.atab.on{background:var(--r);border-color:var(--r);color:#fff;}
.admin-section{display:none;}
.admin-section.on{display:block;}
.admin-list-item{background:var(--card2);border-radius:14px;padding:.6rem .9rem;margin-bottom:.5rem;border:1px solid var(--border);}
.ali-top{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:4px;}
.ali-title{font-size:.78rem;font-weight:700;}
.ali-artist{font-size:.6rem;color:var(--muted);}
.ali-actions{display:flex;gap:6px;}
.ali-btn{padding:4px 10px;border-radius:50px;border:none;font-size:.62rem;font-weight:700;cursor:pointer;transition:var(--t);}
.ali-btn.approve{background:rgba(0,230,118,.15);color:var(--green);border:1px solid rgba(0,230,118,.3);}
.ali-btn.approve:hover{background:var(--green);color:#000;}
.ali-btn.decline{background:rgba(232,53,42,.1);color:var(--r);border:1px solid rgba(232,53,42,.25);}
.ali-btn.decline:hover{background:var(--r);color:#fff;}
.pts-row{background:var(--card2);border:1px solid var(--border);border-radius:14px;padding:.6rem .9rem;margin-bottom:.45rem;display:flex;align-items:center;justify-content:space-between;}
.pts-user{font-size:.76rem;font-weight:700;}
.pts-meta{font-size:.58rem;color:var(--muted);}
.pts-val{font-family:var(--D);font-size:1.2rem;color:var(--gold);}
.wd-status{font-size:.62rem;padding:4px 10px;border-radius:50px;font-weight:700;}
.wd-status.pending{background:rgba(255,215,0,.12);color:var(--gold);}
.wd-status.approved{background:rgba(0,230,118,.12);color:var(--green);}
.wd-status.declined{background:rgba(232,53,42,.1);color:var(--r);}
.pts-dash{background:var(--card2);border:1px solid var(--border);border-radius:16px;padding:.8rem;margin-bottom:.7rem;}
.pts-dash-top{display:flex;align-items:center;justify-content:space-between;margin-bottom:.5rem;}
.pts-dash-label{font-size:.62rem;color:var(--muted);font-weight:600;}
.pts-dash-val{font-family:var(--D);font-size:2rem;color:var(--gold);line-height:1;}
.pts-dash-sub{font-size:.55rem;color:var(--muted);}
.pts-dash-rows{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:.55rem;}
.pts-mini{background:var(--card);border:1px solid var(--border);border-radius:12px;padding:.5rem .7rem;}
.pts-mini-label{font-size:.54rem;color:var(--muted);font-weight:600;}
.pts-mini-val{font-size:.9rem;font-weight:800;color:var(--txt);margin-top:2px;}

/* STORE VIEW */
#storeView{position:fixed;inset:0;z-index:550;background:var(--bg);display:flex;flex-direction:column;transform:translateX(100%);transition:transform .4s cubic-bezier(.4,0,.2,1);}
#storeView.open{transform:translateX(0);}
.store-header{display:flex;align-items:center;padding:.8rem 1rem;border-bottom:1px solid var(--border);flex-shrink:0;}
.store-back{background:none;border:none;color:var(--txt);font-size:1.2rem;cursor:pointer;padding:8px;margin-right:10px;}
.store-header h2{font-family:var(--D);font-size:1.3rem;letter-spacing:3px;}
.store-coming{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:2rem;text-align:center;}
.store-coming i{font-size:4rem;color:var(--gold);margin-bottom:1.5rem;opacity:.5;}
.store-coming h3{font-family:var(--D);font-size:1.5rem;margin-bottom:.5rem;}
.store-coming p{color:var(--muted);font-size:.8rem;margin-bottom:1.5rem;}
.store-notify{background:var(--card2);border:1px solid var(--border);border-radius:50px;padding:.8rem 1.5rem;display:flex;align-items:center;gap:10px;}
.store-notify i{font-size:.9rem;color:var(--cyan);margin:0;opacity:1;}
.store-notify span{font-size:.75rem;}

/* NEWS VIEW */
#newsView{position:fixed;inset:0;z-index:550;background:var(--bg);display:flex;flex-direction:column;transform:translateX(100%);transition:transform .4s cubic-bezier(.4,0,.2,1);}
#newsView.open{transform:translateX(0);}
.news-header{display:flex;align-items:center;padding:.8rem 1rem;border-bottom:1px solid var(--border);flex-shrink:0;}
.news-back{background:none;border:none;color:var(--txt);font-size:1.2rem;cursor:pointer;padding:8px;margin-right:10px;}
.news-header h2{font-family:var(--D);font-size:1.3rem;letter-spacing:3px;}
.news-content{flex:1;overflow-y:auto;padding:1rem;}
.news-full-item{background:var(--card);border:1px solid var(--border);border-radius:18px;padding:1rem;margin-bottom:1rem;}
.news-full-title{font-size:1rem;font-weight:700;color:var(--cyan);margin-bottom:.5rem;}
.news-full-meta{font-size:.55rem;color:var(--muted);margin-bottom:.8rem;display:flex;gap:15px;}
.news-full-body{font-size:.75rem;line-height:1.6;color:var(--muted);}
.news-full-body p{margin-bottom:.8rem;}

/* POPUP / TOAST */
.popup-stack{position:fixed;top:14px;right:14px;z-index:9999;display:flex;flex-direction:column;gap:8px;pointer-events:none;width:min(280px,calc(100vw - 28px));}
.popup{background:rgba(12,12,20,.97);backdrop-filter:blur(28px);border:1px solid var(--border);border-radius:18px;overflow:hidden;pointer-events:all;transform:translateX(110%);opacity:0;transition:transform .38s cubic-bezier(.34,1.1,.64,1),opacity .28s;}
.popup.show{transform:translateX(0);opacity:1;}
.popup.hiding{transform:translateX(110%);opacity:0;transition:transform .28s ease,opacity .22s;}
.ppbar{height:3px;width:100%;border-radius:3px 3px 0 0;animation:shrinkBar 4.2s linear forwards;}
@keyframes shrinkBar{from{width:100%;}to{width:0%;}}
.popup.success .ppbar{background:linear-gradient(90deg,var(--green),#00ffaa);}
.popup.error .ppbar{background:linear-gradient(90deg,var(--r),var(--r3));}
.popup.warning .ppbar{background:linear-gradient(90deg,var(--gold),var(--gold2));}
.popup.info .ppbar{background:linear-gradient(90deg,var(--cyan),#00aaff);}
.ppbody{display:flex;align-items:flex-start;gap:10px;padding:11px 12px 12px;}
.ppico{width:32px;height:32px;border-radius:9px;display:flex;align-items:center;justify-content:center;font-size:.88rem;flex-shrink:0;}
.popup.success .ppico{background:rgba(0,230,118,.13);color:var(--green);}
.popup.error .ppico{background:rgba(232,53,42,.13);color:var(--r3);}
.popup.warning .ppico{background:rgba(255,215,0,.1);color:var(--gold);}
.popup.info .ppico{background:rgba(0,212,212,.1);color:var(--cyan);}
.pptxt{flex:1;min-width:0;}
.pptitle{font-size:.72rem;font-weight:800;color:var(--txt);margin-bottom:2px;}
.ppmsg{font-size:.62rem;color:var(--muted);line-height:1.4;}
.ppx{background:none;border:none;color:var(--muted);cursor:pointer;font-size:.67rem;padding:2px;flex-shrink:0;}
.toast{position:fixed;bottom:90px;left:50%;transform:translateX(-50%) translateY(14px);background:rgba(12,12,22,.96);backdrop-filter:blur(20px);border:1px solid var(--border);border-radius:50px;padding:9px 20px;font-size:.73rem;font-weight:600;z-index:4000;opacity:0;transition:all .3s cubic-bezier(.34,1.2,.64,1);white-space:nowrap;pointer-events:none;}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0);}
.toast.err{border-color:var(--r);color:var(--r3);}
.toast.ok{border-color:var(--green);color:var(--green);}
.toast.tip{border-color:var(--gold);color:var(--gold);}

/* Image fallback styling */
img[data-fallback]{background:var(--bg3);}
</style>
</head>
<body>

<!-- SPLASH -->
<div id="splash">
  <div class="splash-logo">
    <svg viewBox="0 0 80 80" width="90" height="90" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <linearGradient id="gG" x1="0%" y1="0%" x2="100%" y2="100%">
          <stop offset="0%" style="stop-color:#00e676"/>
          <stop offset="50%" style="stop-color:#00b0ff"/>
          <stop offset="100%" style="stop-color:#00e676"/>
        </linearGradient>
        <linearGradient id="bG" x1="0%" y1="0%" x2="100%" y2="100%">
          <stop offset="0%" style="stop-color:#ffd700"/>
          <stop offset="100%" style="stop-color:#ffb347"/>
        </linearGradient>
        <filter id="gl"><feGaussianBlur stdDeviation="2" result="b"/><feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
      </defs>
      <path d="M65 20 Q40 5 18 22 Q5 33 5 50 Q5 70 25 75 Q45 80 60 68 L60 50 L40 50 L40 60 L52 60 Q44 68 30 65 Q14 60 14 50 Q14 35 28 26 Q45 18 62 28 Z" fill="url(#gG)" filter="url(#gl)"/>
      <polygon points="38,28 28,48 37,48 34,62 46,40 37,40 42,28" fill="url(#bG)" filter="url(#gl)"/>
      <line x1="60" y1="18" x2="72" y2="10" stroke="#fff" stroke-width="2" stroke-linecap="round" opacity=".7"/>
      <line x1="65" y1="24" x2="75" y2="20" stroke="#fff" stroke-width="1.5" stroke-linecap="round" opacity=".5"/>
    </svg>
  </div>
  <div class="splash-name">ANYELOADED</div>
  <div class="splash-tag">PRO • Official Music</div>
  <div class="splash-owner">By ELMUBARAK</div>
  <div class="splash-status" id="splashStatus">Loading...</div>
  <div class="splash-bar"><div class="splash-fill" id="splashFill"></div></div>
</div>

<!-- HOME -->
<div id="homeView">
  <div class="top-bar">
    <div class="logo-row" id="logoHdr">
      <div class="logo-box">
        <svg viewBox="0 0 80 80" width="28" height="28" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="tG" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" style="stop-color:#00e676"/>
              <stop offset="50%" style="stop-color:#00b0ff"/>
              <stop offset="100%" style="stop-color:#00e676"/>
            </linearGradient>
            <linearGradient id="tB" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" style="stop-color:#ffd700"/>
              <stop offset="100%" style="stop-color:#ffb347"/>
            </linearGradient>
          </defs>
          <path d="M65 20 Q40 5 18 22 Q5 33 5 50 Q5 70 25 75 Q45 80 60 68 L60 50 L40 50 L40 60 L52 60 Q44 68 30 65 Q14 60 14 50 Q14 35 28 26 Q45 18 62 28 Z" fill="url(#tG)"/>
          <polygon points="38,28 28,48 37,48 34,62 46,40 37,40 42,28" fill="url(#tB)"/>
        </svg>
      </div>
      <div class="logo-texts"><span class="logo-main">ANYELOADED</span><span class="logo-tag">PRO</span></div>
    </div>
    <div style="display:flex;align-items:center;gap:4px;">
      <button class="theme-btn" id="themeBtn" title="Toggle Day/Night"><i class="fas fa-sun" id="themeIcon"></i></button>
      <div class="auth-area" id="authArea">
        <div class="ava-guest" onclick="openAuthModal(false)">
          <i class="fas fa-user-circle ava-guest-icon"></i>
        </div>
      </div>
    </div>
  </div>

  <div class="ads-banner">
    <div class="ads-label"><span class="ads-label-txt" id="adsLabelTxt">🔥 HOT</span></div>
    <div class="ads-track" id="adsTrack"></div>
    <div class="ads-fade-r"></div>
  </div>

  <div class="news-ticker" id="newsTicker" onclick="openNewsView()">
    <div class="news-track" id="newsTrack"></div>
  </div>

  <div class="stats-strip">
    <div class="stats-row">
      <div class="chip"><i class="fas fa-headphones"></i> Plays: <strong id="totPlays">0</strong></div>
      <div class="chip"><i class="fas fa-heart"></i> Likes: <strong id="totLikes">0</strong></div>
      <div class="chip gc" id="ptsBadge"><i class="fas fa-coins"></i> Points: <strong id="userPts">0</strong></div>
    </div>
  </div>

  <div class="winner-bar" id="winnerBar" style="display:none">
    <div style="font-size:1.2rem">🏆</div>
    <div><div class="winner-txt" id="winnerTxt"></div><div class="winner-sub" id="winnerSub">Weekly Beat Challenge Winner</div></div>
  </div>

  <div class="chal-bar" id="chalBanner">
    <div class="chal-l">
      <div class="chal-icon"><i class="fas fa-trophy"></i></div>
      <div><div class="chal-title">🔥 WEEKLY BEAT CHALLENGE</div><div class="chal-sub">Most streams this week wins 500 pts!</div></div>
    </div>
    <i class="fas fa-chevron-right" style="color:var(--muted)"></i>
  </div>

  <div class="store-banner" onclick="openStoreView()">
    <div class="store-l">
      <div class="store-icon"><i class="fas fa-store"></i></div>
      <div><div class="store-title">🛍️ GANYELOADED STORE</div><div style="font-size:.52rem;color:var(--muted)">Official merch & exclusive drops</div></div>
    </div>
    <div class="store-badge">OPENING SOON</div>
  </div>

  <div class="news-card" id="featuredNews" onclick="openNewsView()">
    <div class="news-card-title" id="featuredTitle">Loading news...</div>
    <div class="news-card-preview" id="featuredPreview"></div>
    <div class="news-card-meta"><span id="featuredTime"></span> <span>📰 GANYELOADED NEWS</span></div>
  </div>

  <div class="cat-tabs">
    <div class="ctab on" data-c="all">✦ For You</div>
    <div class="ctab" data-c="trending">🔥 Trending</div>
    <div class="ctab" data-c="hot">⚡ Hot</div>
    <div class="ctab" data-c="gospel">🙏 Gospel</div>
    <div class="ctab" data-c="hiphop">🎤 Hip Hop</div>
  </div>

  <div class="section">
    <div class="sec-head"><span class="dot"></span> TRENDING NOW</div>
    <div class="hscroll" id="trendScroll"></div>
  </div>

  <div class="srch">
    <div class="sbox">
      <i class="fas fa-search"></i>
      <input type="text" id="srchInput" placeholder="Search songs, artists...">
    </div>
  </div>

  <div class="songs-wrap" id="songsWrap"></div>
</div>

<!-- MINI PLAYER (sticky at bottom) -->
<div class="mini-player">
  <div class="mini-prog-track"><div class="mini-prog-fill" id="miniProg"></div></div>
  <div class="mini-inner">
    <img class="mini-art" id="miniArt" src="" onerror="this.src='https://placehold.co/100x100/1c1c24/68688a?text=🎵'" onclick="showPlayer()">
    <div class="mini-info" onclick="showPlayer()">
      <div class="mini-title" id="miniTitle">Select a track</div>
      <div class="mini-artist" id="miniArtist">— GANYELOADED PRO</div>
    </div>
    <div class="mini-ctrls">
      <button class="mc" id="minPrev"><i class="fas fa-backward-step"></i></button>
      <button class="mc main" id="minPlay"><i class="fas fa-play"></i></button>
      <button class="mc" id="minNext"><i class="fas fa-forward-step"></i></button>
      <button class="mc" id="minLike"><i class="far fa-heart"></i></button>
    </div>
  </div>
</div>

<!-- STORE VIEW -->
<div id="storeView">
  <div class="store-header">
    <button class="store-back" onclick="closeStoreView()"><i class="fas fa-arrow-left"></i></button>
    <h2>🎵 GANYELOADED STORE</h2>
  </div>
  <div class="store-coming">
    <i class="fas fa-store-alt"></i>
    <h3>Store Opening Soon!</h3>
    <p>Official merchandise, exclusive drops, and limited editions are on the way.</p>
    <div class="store-notify">
      <i class="fas fa-bell"></i>
      <span>We'll notify you when the store launches</span>
    </div>
    <div style="margin-top:2rem;font-size:.6rem;color:var(--muted)">Powered by ELMUBARAK</div>
  </div>
</div>

<!-- NEWS VIEW -->
<div id="newsView">
  <div class="news-header">
    <button class="news-back" onclick="closeNewsView()"><i class="fas fa-arrow-left"></i></button>
    <h2>📰 GANYELOADED NEWS</h2>
  </div>
  <div class="news-content" id="newsContent">
    <div class="cmt-loading">Loading news...</div>
  </div>
</div>

<!-- PLAYER VIEW -->
<div id="playerView">
  <div class="pv-nav">
    <button class="pv-back" id="pvBack"><i class="fas fa-chevron-down"></i></button>
    <div class="pv-tabs">
      <span class="pvtab" data-tab="discover">Discover</span>
      <span class="pvtab on" data-tab="music">Music</span>
      <span class="pvtab" data-tab="lyrics">Lyrics</span>
    </div>
    <button class="pv-more-btn" id="pvShareBtn"><i class="fas fa-share-alt"></i></button>
  </div>
  <div class="art-wrap" id="artWrap">
    <div class="art-bg-blur" id="artBg"></div>
    <img class="art-img" id="pvArt" src="" onerror="this.src='https://placehold.co/400x400/1c1c24/68688a?text=🎵'">
  </div>
  <div class="pv-panel" id="discoverPanel" style="display:none"><div class="discover-txt" id="discoverTxt"></div></div>
  <div class="pv-panel" id="lyricsPanel" style="display:none"><div id="lyricsContent" style="font-size:.87rem;line-height:2.1;color:var(--muted)">No lyrics yet. Check back soon! 🎵</div></div>
  <div id="musicPanel">
    <div class="pv-info">
      <div class="pv-title" id="pvTitle">—</div>
      <div class="pv-artist"><span id="pvArtist">—</span></div>
    </div>
    <div class="pv-actions">
      <div class="pva" id="pvaDl"><div class="pva-icon"><i class="fas fa-download"></i></div><div class="pva-label">Download</div></div>
      <div class="pva" id="pvaFav"><div class="pva-icon" id="pvaFavIcon"><i class="far fa-heart"></i></div><div class="pva-label">Favourite</div></div>
      <div class="pva" id="pvaCmt"><div class="pva-icon"><i class="far fa-comment"></i></div><div class="pva-label">Comment</div></div>
      <div class="pva" id="pvaPl"><div class="pva-icon"><i class="fas fa-plus-square"></i></div><div class="pva-label">Playlist</div></div>
      <div class="pva" id="pvaShare"><div class="pva-icon"><i class="fas fa-share-alt"></i></div><div class="pva-label">Share</div></div>
    </div>
    <div class="pv-seek-area">
      <div class="pv-times"><span id="pvCur">0:00</span><span id="pvDur">0:00</span></div>
      <div class="seek-track" id="seekTrack">
        <div class="seek-fill" id="seekFill" style="width:0%"></div>
        <div class="seek-thumb" id="seekThumb" style="left:0%"></div>
      </div>
    </div>
    <div class="pv-vol-row">
      <button class="vol-mute-btn" id="volMuteBtn"><i class="fas fa-volume-high" id="volMuteIco"></i></button>
      <div class="vol-track" id="volTrack">
        <div class="vol-fill" id="volFill" style="width:80%"></div>
        <div class="vol-thumb" id="volThumb" style="left:80%"></div>
      </div>
      <span class="vol-pct" id="volPct">80%</span>
    </div>
    <div class="pv-ctrls">
      <button class="pctl sm" id="pvShuffle"><i class="fas fa-shuffle"></i></button>
      <button class="pctl" id="pvPrev"><i class="fas fa-backward-step"></i></button>
      <button class="pctl big" id="pvPlay"><i class="fas fa-pause"></i></button>
      <button class="pctl" id="pvNext"><i class="fas fa-forward-step"></i></button>
      <button class="pctl sm" id="pvRepeat"><i class="fas fa-redo"></i></button>
    </div>
  </div>
  <div class="cmts-outer" id="cmtsOuter" style="display:none">
    <div class="cmts-wrap" id="cmtsWrap">
      <div class="cmts-heading"><i class="fas fa-comment-dots"></i> COMMENTS <span class="cmt-count" id="cmtCount"></span><span class="fb-badge"><i class="fas fa-circle" style="font-size:.4rem"></i> Live</span></div>
      <div id="cList"><div class="cmt-loading">Be the first to comment 💬</div></div>
    </div>
    <div class="cmt-bar">
      <input type="text" id="cmtIn" placeholder="Write a comment..." maxlength="200">
      <button class="cmt-post-btn" id="cmtPostBtn">Post</button>
    </div>
  </div>
</div>

<!-- AUTH MODAL -->
<div class="overlay" id="authModal">
  <div class="modal">
    <button class="mx" onclick="closeOv('authModal')"><i class="fas fa-times"></i></button>
    <div class="micons"><i class="fas fa-drum"></i><i class="fas fa-guitar"></i><i class="fas fa-microphone-alt"></i><i class="fas fa-music"></i></div>
    <div class="mtitle">GANYELOADED</div>
    <div class="msub">🎧 stream · earn · vibe</div>
    <div class="auth-mode-tabs">
      <div class="amt on" id="tabSI" onclick="setAuthMode(false)">Sign In</div>
      <div class="amt" id="tabSU" onclick="setAuthMode(true)">Create Account</div>
    </div>
    <div id="roleWrap" style="display:none;margin-bottom:.9rem">
      <div style="font-size:.65rem;color:var(--muted);font-weight:700;margin-bottom:6px;text-align:center">JOIN AS</div>
      <div class="role-pick">
        <div class="role-btn on" id="roleListener" onclick="selectRole('listener')"><i class="fas fa-headphones"></i><span>Listener</span></div>
        <div class="role-btn" id="roleArtist" onclick="selectRole('artist')"><i class="fas fa-microphone"></i><span>Artist</span></div>
      </div>
    </div>
    <div class="mfield" id="uWrap" style="display:none"><input type="text" id="aUname" placeholder="Username (3–20 chars)"><div class="ferr" id="uErr">Username must be 3–20 characters</div></div>
    <div class="mfield"><input type="email" id="aEmail" placeholder="Email address"><div class="ferr" id="eErr">Enter a valid email</div></div>
    <div class="mfield"><input type="password" id="aPass" placeholder="Password (min 6 chars)"><div class="ferr" id="pErr">Password must be at least 6 characters</div></div>
    <button class="mbtn" id="aSubmit" onclick="doAuth()">
      <span id="aBtnTxt">SIGN IN</span>
      <i class="fas fa-circle-notch fa-spin" id="aSpinner" style="display:none"></i>
    </button>
  </div>
</div>

<!-- POINTS MODAL -->
<div class="overlay" id="ptsModal">
  <div class="modal">
    <button class="mx" onclick="closeOv('ptsModal')"><i class="fas fa-times"></i></button>
    <div class="msm-title" style="margin-bottom:.7rem">MY POINTS</div>
    <div class="pts-dash">
      <div class="pts-dash-top">
        <div><div class="pts-dash-label">Total Points</div><div class="pts-dash-val" id="myPtsVal">0</div></div>
        <div style="text-align:right"><div class="pts-dash-label">Rank</div><div style="font-size:.85rem;font-weight:800;color:var(--gold)" id="myRank">—</div></div>
      </div>
      <div class="pts-dash-sub">Points convert to rewards, airtime & premium features soon</div>
      <div class="pts-dash-rows">
        <div class="pts-mini"><div class="pts-mini-label">Streams</div><div class="pts-mini-val" id="ptsStreams">0</div></div>
        <div class="pts-mini"><div class="pts-mini-label">Likes</div><div class="pts-mini-val" id="ptsLikes">0</div></div>
        <div class="pts-mini"><div class="pts-mini-label">Comments</div><div class="pts-mini-val" id="ptsCmts">0</div></div>
        <div class="pts-mini"><div class="pts-mini-label">Challenge</div><div class="pts-mini-val" id="ptsWins">0</div></div>
      </div>
    </div>
    <div style="font-size:.62rem;color:var(--muted);text-align:center;margin-bottom:.7rem">Min <strong style="color:var(--gold)">1000 pts</strong> to withdraw</div>
    <button class="mbtn gold" id="withdrawBtn"><i class="fas fa-wallet"></i> <span>REQUEST WITHDRAWAL</span></button>
  </div>
</div>

<!-- WITHDRAWAL MODAL -->
<div class="overlay" id="wdModal">
  <div class="modal">
    <button class="mx" onclick="closeOv('wdModal')"><i class="fas fa-times"></i></button>
    <div class="msm-title" style="margin-bottom:.5rem">WITHDRAW POINTS</div>
    <div class="msub">Min 1000 pts · Airtime or cash</div>
    <div class="mfield"><input type="text" id="wdName" placeholder="Full Name *"></div>
    <div class="mfield"><input type="text" id="wdPhone" placeholder="Phone Number *"></div>
    <div class="mfield"><select id="wdMethod"><option value="">Select Method</option><option value="airtime">Airtime Recharge</option><option value="bank">Bank Transfer</option><option value="mobile">Mobile Money</option></select></div>
    <div class="mfield"><input type="number" id="wdPts" placeholder="Points to withdraw (min 1000)"></div>
    <button class="mbtn gold" id="wdSubmitBtn"><i class="fas fa-paper-plane"></i> <span>SUBMIT REQUEST</span></button>
  </div>
</div>

<!-- CHALLENGE MODAL -->
<div class="overlay" id="chalModal">
  <div class="modal">
    <button class="mx" onclick="closeOv('chalModal')"><i class="fas fa-times"></i></button>
    <div class="msm-title" style="margin-bottom:.4rem">CHALLENGE ENTRY</div>
    <div class="msub">Submit track · Most streams wins 500 pts!</div>
    <div class="mfield"><input type="text" id="chTitle" placeholder="Song Title *"></div>
    <div class="mfield"><input type="text" id="chArtist" placeholder="Your Artist Name *"></div>
    <div class="mfield"><input type="text" id="chUrl" placeholder="Audio URL (.mp3 direct link) *"></div>
    <div class="mfield"><input type="text" id="chImg" placeholder="Cover Image URL (optional)"></div>
    <button class="mbtn" id="chSubmit"><i class="fas fa-upload"></i> <span>SUBMIT ENTRY</span></button>
  </div>
</div>

<!-- ADMIN MODAL -->
<div class="overlay" id="adminModal">
  <div class="modal-lg">
    <button class="mx" onclick="closeOv('adminModal')"><i class="fas fa-times"></i></button>
    <div class="msm-title" style="margin-bottom:.3rem">🎧 ADMIN STUDIO</div>
    <div class="msub" style="margin-bottom:.8rem">Owner: ELMUBARAK</div>
    <div class="admin-tabs">
      <div class="atab on" data-asec="songs" onclick="setAdminTab('songs')">Add Song</div>
      <div class="atab" data-asec="challenges" onclick="setAdminTab('challenges')">Challenges</div>
      <div class="atab" data-asec="points" onclick="setAdminTab('points')">Points</div>
      <div class="atab" data-asec="withdrawals" onclick="setAdminTab('withdrawals')">Withdrawals</div>
      <div class="atab" data-asec="news" onclick="setAdminTab('news')">📰 News</div>
    </div>
    <div class="admin-section on" id="asec-songs">
      <div class="mfield"><input type="text" id="adTitle" placeholder="Song Title *"></div>
      <div class="mfield"><input type="text" id="adArtist" placeholder="Artist Name *"></div>
      <div class="mfield"><input type="text" id="adUrl" placeholder="Audio URL (.mp3) *"></div>
      <div class="mfield"><input type="text" id="adImg" placeholder="Cover Image URL"></div>
      <div class="mfield"><input type="text" id="adCat" placeholder="Category (trending/hot/gospel/hiphop)"></div>
      <div class="mfield"><textarea id="adLyrics" placeholder="Lyrics (optional) — paste full lyrics here, each line on a new line" style="width:100%;padding:11px 16px;border-radius:16px;border:1.5px solid rgba(232,53,42,.2);background:rgba(5,5,20,.8);color:var(--txt);font-family:var(--B);font-size:.82rem;outline:none;resize:vertical;min-height:90px;"></textarea></div>
      <button class="mbtn" id="adAdd">➕ ADD SONG</button>
    </div>
    <div class="admin-section" id="asec-challenges">
      <div style="font-size:.68rem;color:var(--muted);margin-bottom:.6rem;font-weight:600">Pending submissions — approve to go live</div>
      <div id="chalAdminList"><div class="cmt-loading">Loading...</div></div>
      <button class="mbtn" style="margin-top:.8rem" id="pickWinnerBtn"><i class="fas fa-trophy"></i> PICK WINNER NOW</button>
    </div>
    <div class="admin-section" id="asec-points">
      <div style="font-size:.68rem;color:var(--muted);margin-bottom:.6rem;font-weight:600">All users by points</div>
      <div id="adminPtsList"><div class="cmt-loading">Loading...</div></div>
    </div>
    <div class="admin-section" id="asec-withdrawals">
      <div style="font-size:.68rem;color:var(--muted);margin-bottom:.6rem;font-weight:600">Withdrawal requests</div>
      <div id="adminWdList"><div class="cmt-loading">Loading...</div></div>
    </div>
    <div class="admin-section" id="asec-news">
      <div style="font-size:.68rem;color:var(--muted);margin-bottom:.6rem;font-weight:600">Publish News</div>
      <div class="mfield"><input type="text" id="newsTitle" placeholder="News Title *"></div>
      <div class="mfield"><textarea id="adminNewsContent" placeholder="News Content (supports paragraphs)" style="width:100%;padding:11px 16px;border-radius:16px;border:1.5px solid rgba(232,53,42,.2);background:rgba(5,5,20,.8);color:var(--txt);font-family:var(--B);font-size:.82rem;outline:none;resize:vertical;min-height:100px;"></textarea></div>
      <div class="mfield"><input type="text" id="newsImage" placeholder="Image URL (optional)"></div>
      <div class="mfield"><input type="text" id="newsTag" placeholder="Tag (e.g., New Release, Event, Update)"></div>
      <button class="mbtn" id="publishNewsBtn"><i class="fas fa-newspaper"></i> PUBLISH NEWS</button>
      <div style="margin-top:1rem;border-top:1px solid var(--border);padding-top:1rem;">
        <div style="font-size:.68rem;color:var(--muted);margin-bottom:.6rem;font-weight:600">Published News</div>
        <div id="adminNewsList"><div class="cmt-loading">Loading...</div></div>
      </div>
    </div>
  </div>
</div>

<div class="popup-stack" id="popupStack"></div>
<div class="toast" id="toast"></div>
<audio id="aud" preload="none"></audio>

<script>
// GANYELOADED PRO — Main App Script
// Fixed: Image fallbacks, scrollable home, proper activity counts

// SPLASH CONTROL
var _splashDone = false;
function setSplash(msg, pct) {
  var s = document.getElementById('splashStatus');
  var f = document.getElementById('splashFill');
  if (s) s.textContent = msg;
  if (f) f.style.width = pct + '%';
}
function dismissSplash() {
  if (_splashDone) return;
  _splashDone = true;
  setSplash('Ready ✓', 100);
  setTimeout(function() {
    var sp = document.getElementById('splash');
    var hv = document.getElementById('homeView');
    if (sp) sp.classList.add('gone');
    if (hv) hv.classList.add('show');
    setTimeout(function(){ if(sp) sp.style.display='none'; }, 600);
  }, 250);
}
setTimeout(dismissSplash, 3000);

// FIREBASE INIT
setSplash('Connecting...', 20);
var firebaseConfig = {
  apiKey: "AIzaSyAB6dMgVT6YzoVWLxwVA0S-G_2bSXsGEW8",
  authDomain: "ganyeloaded-d1f80.firebaseapp.com",
  databaseURL: "https://ganyeloaded-d1f80-default-rtdb.firebaseio.com",
  projectId: "ganyeloaded-d1f80",
  storageBucket: "ganyeloaded-d1f80.firebasestorage.app",
  messagingSenderId: "635089588695",
  appId: "1:635089588695:web:18827d3b6f056ffc5a7b92",
  measurementId: "G-V8KPQNJ2EP"
};
var fbApp = null, fbAuth = null, fbDb = null;
try {
  fbApp = firebase.initializeApp(firebaseConfig);
  fbAuth = firebase.auth();
  fbDb = firebase.database();
  fbAuth.setPersistence(firebase.auth.Auth.Persistence.LOCAL).catch(function(){});
  setSplash('Checking session...', 50);
} catch(e) {
  console.error('Firebase init error:', e);
  setSplash('Offline mode', 90);
}

// SONGS — loaded from Firebase
var songs = [];
var newsArticles = [];

// STATE
var curIdx = 0, isPlaying = false;
var firebaseUser = null, userProfile = null;
var curCat = 'all', curPvTab = 'music';
var repeatMode = false, shuffleMode = false;
var volLevel = 0.8, prevVol = 80;
var liked = new Set(), cmtUnsub = null;
var selectedRole = 'listener', signupMode = false;
var aud = document.getElementById('aud');
aud.volume = volLevel;

// User activity stats for points modal
var userStreams = 0, userLikes = 0, userComments = 0, userChallengeWins = 0;

// LOCAL STORAGE — only used for guest "wishlist", never for auth'd like state
function loadLikes(){ 
  if(getCached()) return; // logged-in user → Firebase listener is authoritative, skip LS
  try{ var l=localStorage.getItem('gl_l'); if(l) liked=new Set(JSON.parse(l)); }catch(e){} 
}
function cacheUser(u, p){ if(u){ localStorage.setItem('gl_cu', JSON.stringify({uid:u.uid,name:u.displayName,email:u.email,role:(p&&p.role)||'listener'})); }else{ localStorage.removeItem('gl_cu'); } }
function getCached(){ try{ return JSON.parse(localStorage.getItem('gl_cu')||'null'); }catch(e){ return null; } }

// UTILS
function fN(n){ return n>=1000?(n/1000).toFixed(1)+'k':String(n||0); }
function fT(s){ if(!s||isNaN(s))return'0:00'; var m=Math.floor(s/60),sec=Math.floor(s%60); return m+':'+(sec<10?'0':'')+sec; }
function esc(s){ return (s||'').replace(/[&<>"']/g,function(m){return({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]);}); }
function timeAgo(ts){ if(!ts)return''; var d=Date.now()-ts,s=Math.floor(d/1000),m=Math.floor(s/60),h=Math.floor(m/60); if(s<60)return'just now'; if(m<60)return m+'m ago'; if(h<24)return h+'h ago'; return Math.floor(h/24)+'d ago'; }
function getWeekKey(){ var d=new Date(),y=d.getFullYear(),start=new Date(y,0,1); return y+'_W'+Math.ceil(((d-start)/86400000+start.getDay()+1)/7); }
function needLogin(action){ if(!firebaseUser){ popup('Login Required','Please sign in to '+action,'warning','<i class="fas fa-lock"></i>'); setTimeout(function(){ openAuthModal(false); },600); return true; } return false; }

// Safe image URL with fallback
function safeImg(url, fallbackType) {
  if (!url || url === 'undefined' || url === 'null') {
    return fallbackType === 'song' ? 'https://placehold.co/100x100/1c1c24/68688a?text=🎵' : 'https://placehold.co/400x400/1c1c24/68688a?text=🎵';
  }
  return url;
}

// POPUP / TOAST
function popup(title, msg, type, icon){
  type = type||'success'; icon = icon||'<i class="fas fa-info"></i>';
  var stack = document.getElementById('popupStack');
  var el = document.createElement('div');
  el.className = 'popup '+type;
  el.innerHTML = '<div class="ppbar"></div><div class="ppbody"><div class="ppico">'+icon+'</div><div class="pptxt"><div class="pptitle">'+esc(title)+'</div><div class="ppmsg">'+esc(msg)+'</div></div><button class="ppx" onclick="this.closest(\'.popup\').classList.add(\'hiding\');setTimeout(()=>this.closest(\'.popup\')?.remove(),320)"><i class="fas fa-times"></i></button></div>';
  stack.appendChild(el);
  requestAnimationFrame(function(){ requestAnimationFrame(function(){ el.classList.add('show'); }); });
  setTimeout(function(){ el.classList.add('hiding'); setTimeout(function(){ el.remove(); },320); }, 4500);
}
var toastT;
function toast(msg, type){
  var el = document.getElementById('toast');
  el.textContent = msg; el.className = 'toast '+(type||'tip')+' show';
  clearTimeout(toastT); toastT = setTimeout(function(){ el.classList.remove('show'); }, 3000);
}

// STATS
function updateStats(){
  var tp=songs.reduce(function(a,s){return a+(s.plays||0);},0);
  var tl=songs.reduce(function(a,s){return a+(s.likes||0);},0);
  document.getElementById('totPlays').textContent = fN(tp);
  document.getElementById('totLikes').textContent = fN(tl);
  document.getElementById('userPts').textContent = fN(Math.floor(tp/8)+tl);
}

// ADS BANNER
var TOP_LISTENERS = [
  {name:'MusicKing_99',plays:'12.4k',badge:'👑'},{name:'BeatQueen',plays:'9.8k',badge:'🎵'},
  {name:'SoundViber',plays:'8.2k',badge:'🔥'},{name:'GospelFan',plays:'7.5k',badge:'🙏'},
  {name:'HipHopHead',plays:'6.9k',badge:'🎤'},{name:'NaijaBeat',plays:'6.1k',badge:'🌍'}
];
function buildAds(winner){
  var track = document.getElementById('adsTrack');
  if(!track) return;
  var items = [];
  if(newsArticles.length){
    newsArticles.slice(0,3).forEach(function(n){
      items.push({type:'news',title:n.title,badge:'📰',isNews:true});
    });
  }
  var list = TOP_LISTENERS.slice();
  if(winner) list = [{name:winner,plays:"This week's winner",badge:'🏆',isWinner:true}].concat(list);
  items = items.concat(list).concat(list);
  var html = items.map(function(item,i){
    if(item.type==='news'){
      return '<div class="ad-item"><div class="ad-rank" style="color:var(--cyan)">📰</div><div class="ad-badge" style="color:var(--cyan)"><i class="fas fa-newspaper"></i></div><div class="ad-info"><div class="ad-name" style="color:var(--cyan)">'+esc(item.title.slice(0,20))+'</div><div class="ad-sub">BREAKING NEWS</div><div class="ad-plays"><i class="fas fa-bolt"></i> Just In</div></div>'+(i<items.length-1?'<div class="ad-sep"></div>':'')+'</div>';
    }
    return '<div class="ad-item"><div class="ad-rank" style="'+(item.isWinner?'color:var(--gold)':'')+'">'+(item.isWinner?'🏆':'#'+((i%list.length)+1))+'</div><div class="ad-badge">'+item.badge+'</div><div class="ad-info"><div class="ad-name" style="'+(item.isWinner?'color:var(--gold)':'')+'">'+esc(item.name)+'</div><div class="ad-sub">'+(item.isWinner?'Weekly Champion':'Top Listener')+'</div><div class="ad-plays"><i class="fas fa-headphones"></i> '+item.plays+'</div></div>'+(i<items.length-1?'<div class="ad-sep"></div>':'')+'</div>';
  }).join('');
  track.innerHTML = html;
}

// NEWS
function loadNews(){
  if(!fbDb) return;
  fbDb.ref('news').orderByChild('ts').limitToLast(20).on('value', function(snap){
    var data = snap.val();
    var all = data ? Object.values(data).sort(function(a,b){return (b.ts||0)-(a.ts||0);}) : [];
    // Only show articles explicitly marked as published
    newsArticles = all.filter(function(n){ return n.published === true; });
    renderNewsTicker();
    renderFeaturedNews();
    buildAds(null);
  });
}
function renderNewsTicker(){
  var track = document.getElementById('newsTrack');
  var ticker = document.getElementById('newsTicker');
  if(!track) return;
  if(!newsArticles.length){
    ticker.style.display = 'none';
    return;
  }
  ticker.style.display = 'block';
  var items = newsArticles.concat(newsArticles);
  track.innerHTML = items.map(function(n){
    return '<span class="news-item"><i class="fas fa-circle" style="font-size:.3rem"></i> <strong>'+(n.tag||'NEWS')+':</strong> '+esc(n.title)+'</span>';
  }).join('');
}
function renderFeaturedNews(){
  if(!newsArticles.length){
    document.getElementById('featuredTitle').textContent = 'Welcome to GANYELOADED PRO!';
    document.getElementById('featuredPreview').textContent = 'Stream the hottest music and earn points.';
    document.getElementById('featuredTime').textContent = '🎵 Official Music Platform';
    return;
  }
  var latest = newsArticles[0];
  document.getElementById('featuredTitle').textContent = latest.title;
  document.getElementById('featuredPreview').textContent = (latest.content||'').slice(0,80)+'...';
  document.getElementById('featuredTime').innerHTML = '<i class="far fa-clock"></i> '+timeAgo(latest.ts);
}
function renderNewsView(){
  var content = document.getElementById('newsContent');
  if(!newsArticles.length){
    content.innerHTML = '<div class="no-cmt">No news yet. Check back soon! 📰</div>';
    return;
  }
  content.innerHTML = newsArticles.map(function(n){
    var body = (n.content||'').split('\n').map(function(p){ return '<p>'+esc(p)+'</p>'; }).join('');
    return '<div class="news-full-item"><div class="news-full-title">'+esc(n.title)+'</div><div class="news-full-meta"><span><i class="far fa-clock"></i> '+timeAgo(n.ts)+'</span><span><i class="fas fa-tag"></i> '+esc(n.tag||'News')+'</span></div><div class="news-full-body">'+body+'</div></div>';
  }).join('');
}

// STORE VIEW
function openStoreView(){ document.getElementById('storeView').classList.add('open'); }
function closeStoreView(){ document.getElementById('storeView').classList.remove('open'); }
function openNewsView(){ 
  renderNewsView(); 
  document.getElementById('newsView').classList.add('open');
  // Award reading points (1 pt per session open, not per article to avoid abuse)
  if(firebaseUser && fbDb){
    var todayKey = new Date().toISOString().slice(0,10).replace(/-/g,'');
    var readKey = 'newsRead_'+todayKey;
    var alreadyRewarded = sessionStorage.getItem(readKey);
    if(!alreadyRewarded){
      sessionStorage.setItem(readKey, '1');
      fbDb.ref('userPoints/'+firebaseUser.uid).transaction(function(v){return (v||0)+2;});
      fbDb.ref('userActivity/'+firebaseUser.uid+'/newsReads').transaction(function(v){return (v||0)+1;});
      setTimeout(function(){ toast('📰 +2 pts for reading news!','ok'); }, 600);
    }
  }
}
function closeNewsView(){ document.getElementById('newsView').classList.remove('open'); }

// WEEKLY CHALLENGE
function checkWeeklyChallenge(){
  if(!fbDb) return;
  var wk = getWeekKey();
  fbDb.ref('challenges/week/'+wk).once('value').then(function(snap){
    var d = snap.val()||{};
    if(d.winner){
      var wb=document.getElementById('winnerBar');
      var wt=document.getElementById('winnerTxt');
      var ws=document.getElementById('winnerSub');
      if(wb){ wb.style.display='flex'; }
      if(wt) wt.textContent = '🏆 '+d.winner+' won this week!';
      if(ws) ws.textContent = '+500 pts · Week '+wk.replace('_',' ');
    }
    if(d.endTs && Date.now()>d.endTs && !d.winner) pickWeeklyWinner(wk);
    if(!d.endTs){
      var dx=new Date(), daysLeft=7-dx.getDay();
      var endTs=new Date(dx.getFullYear(),dx.getMonth(),dx.getDate()+daysLeft,23,59,59).getTime();
      fbDb.ref('challenges/week/'+wk+'/endTs').set(endTs);
    }
    buildAds(d.winner||null);
  }).catch(function(){ buildAds(null); });
}
function pickWeeklyWinner(wk){
  fbDb.ref('challenges/approved').once('value').then(function(snap){
    var approved = snap.val();
    if(!approved) return;
    var arr = Object.values(approved);
    var best = null, bestPlays = 0;
    arr.forEach(function(s){ if((s.weekPlays||0)>bestPlays){ bestPlays=s.weekPlays; best=s; } });
    if(!best) return;
    var winner = best.artist||best.by||'Unknown';
    if(best.uid){
      fbDb.ref('userPoints/'+best.uid).once('value').then(function(ps){
        fbDb.ref('userPoints/'+best.uid).set((ps.val()||0)+500);
        fbDb.ref('userActivity/'+best.uid+'/challengeWins').transaction(function(v){return (v||0)+1;});
      });
    }
    fbDb.ref('challenges/week/'+wk).update({winner:winner,winnerSong:best.title,pickedAt:Date.now()});
    popup('🏆 '+winner+' wins!','"'+best.title+'" had the most streams! +500 pts awarded.','success','<i class="fas fa-trophy"></i>');
    var wb=document.getElementById('winnerBar');
    var wt=document.getElementById('winnerTxt');
    if(wb) wb.style.display='flex';
    if(wt) wt.textContent='🏆 '+winner+' won this week!';
    buildAds(winner);
  });
}

// AUTH AREA
function renderAuthArea(){
  var area = document.getElementById('authArea');
  if(!area) return;
  if(firebaseUser){
    var name = firebaseUser.displayName||firebaseUser.email.split('@')[0];
    var ini  = name.slice(0,2).toUpperCase();
    var role = (userProfile&&userProfile.role)||'listener';
    area.innerHTML =
      '<div class="auth-logged" id="authLogged" onclick="toggleDD()">' +
        '<div>' +
          '<div class="auth-name">'+esc(name)+'</div>' +
          '<span class="auth-role-badge '+role+'">'+(role==='artist'?'🎤 Artist':'🎧 Listener')+'</span>' +
        '</div>' +
        '<div class="ava-initials">'+ini+'</div>' +
      '</div>' +
      '<div class="user-dropdown" id="userDrop">' +
        '<div class="dd-header">' +
          '<div class="dd-uname">'+esc(name)+'</div>' +
          '<div class="dd-email">'+esc(firebaseUser.email)+'</div>' +
          '<div class="dd-pts"><i class="fas fa-coins"></i> <span id="ddPts">...</span> pts</div>' +
        '</div>' +
        '<div class="dd-item" onclick="closeDD();openOv(\'ptsModal\');loadMyPoints()"><i class="fas fa-coins"></i> My Points</div>' +
        '<div class="dd-item" onclick="closeDD();openOv(\'wdModal\')"><i class="fas fa-wallet"></i> Withdraw</div>' +
        '<div class="dd-item danger" onclick="doLogout()"><i class="fas fa-sign-out-alt"></i> Logout</div>' +
      '</div>';
    loadMyPoints();
  } else {
    area.innerHTML = '<div class="ava-guest" onclick="openAuthModal(false)"><i class="fas fa-user-circle ava-guest-icon"></i></div>';
  }
}
window.toggleDD = function(){ var d=document.getElementById('userDrop'); if(d) d.classList.toggle('show'); };
window.closeDD  = function(){ var d=document.getElementById('userDrop'); if(d) d.classList.remove('show'); };
document.addEventListener('click', function(e){
  var d=document.getElementById('userDrop'), l=document.getElementById('authLogged');
  if(d&&l&&!l.contains(e.target)) d.classList.remove('show');
});

// POINTS — with proper activity counts
function loadUserActivity(){
  if(!firebaseUser||!fbDb) return;
  fbDb.ref('userActivity/'+firebaseUser.uid).once('value').then(function(snap){
    var act = snap.val()||{};
    userStreams = act.streams||0;
    userLikes = act.likes||0;
    userComments = act.comments||0;
    userChallengeWins = act.challengeWins||0;
    
    document.getElementById('ptsStreams').textContent = userStreams;
    document.getElementById('ptsLikes').textContent = userLikes;
    document.getElementById('ptsCmts').textContent = userComments;
    document.getElementById('ptsWins').textContent = userChallengeWins;
  });
}
function loadMyPoints(){
  if(!firebaseUser||!fbDb) return;
  fbDb.ref('userPoints/'+firebaseUser.uid).once('value').then(function(snap){
    var pts = snap.val()||0;
    var dd=document.getElementById('ddPts'); if(dd) dd.textContent=pts;
    var mv=document.getElementById('myPtsVal'); if(mv) mv.textContent=pts;
    var rk=document.getElementById('myRank'); if(rk) rk.textContent=pts>=1000?'🏆 Top':pts>=500?'⭐ Rising':'🎵 Active';
  });
  loadUserActivity();
}
document.getElementById('ptsBadge').addEventListener('click', function(){
  if(!firebaseUser){ openAuthModal(false); return; }
  openOv('ptsModal'); loadMyPoints();
});
document.getElementById('withdrawBtn').addEventListener('click', function(){ closeOv('ptsModal'); openOv('wdModal'); });
document.getElementById('wdSubmitBtn').addEventListener('click', function(){
  if(needLogin('request withdrawal')) return;
  var name=document.getElementById('wdName').value.trim();
  var phone=document.getElementById('wdPhone').value.trim();
  var method=document.getElementById('wdMethod').value;
  var pts=parseInt(document.getElementById('wdPts').value)||0;
  if(!name||!phone||!method){ toast('Fill all fields','err'); return; }
  if(pts<1000){ toast('Minimum 1000 points','err'); return; }
  fbDb.ref('userPoints/'+firebaseUser.uid).once('value').then(function(snap){
    var cur=snap.val()||0;
    if(pts>cur){ toast('You only have '+cur+' pts','err'); return; }
    var uname=firebaseUser.displayName||firebaseUser.email.split('@')[0];
    fbDb.ref('withdrawals').push({uid:firebaseUser.uid,name:name,phone:phone,method:method,points:pts,user:uname,email:firebaseUser.email,status:'pending',ts:Date.now()});
    closeOv('wdModal');
    popup('Submitted! 💰','Your withdrawal of '+pts+' pts is under review.','success','<i class="fas fa-wallet"></i>');
    ['wdName','wdPhone','wdPts'].forEach(function(id){ document.getElementById(id).value=''; });
    document.getElementById('wdMethod').value='';
  });
});

// AUTH MODAL
window.openAuthModal = function(signup){ signupMode=!!signup; _resetForm(); setAuthMode(signupMode); openOv('authModal'); };
window.setAuthMode = function(signup){
  signupMode=!!signup;
  document.getElementById('uWrap').style.display=signup?'block':'none';
  document.getElementById('roleWrap').style.display=signup?'block':'none';
  document.getElementById('aBtnTxt').textContent=signup?'CREATE ACCOUNT':'SIGN IN';
  document.getElementById('tabSI').classList.toggle('on',!signup);
  document.getElementById('tabSU').classList.toggle('on',signup);
  _resetForm();
};
window.selectRole = function(role){
  selectedRole=role;
  document.getElementById('roleListener').classList.toggle('on',role==='listener');
  document.getElementById('roleArtist').classList.toggle('on',role==='artist');
};
function _resetForm(){
  ['aUname','aEmail','aPass'].forEach(function(id){ var el=document.getElementById(id); if(el){el.value='';el.classList.remove('ef');} });
  ['uErr','eErr','pErr'].forEach(function(id){ var el=document.getElementById(id); if(el) el.classList.remove('show'); });
}
function setAuthLoading(on){
  var btn=document.getElementById('aSubmit'), sp=document.getElementById('aSpinner');
  if(btn) btn.disabled=on;
  if(sp)  sp.style.display=on?'inline-block':'none';
}
function fieldErr(fid, eid, msg){
  var f=document.getElementById(fid), e=document.getElementById(eid);
  if(f) f.classList.add('ef');
  if(e){ e.textContent=msg; e.classList.add('show'); }
}
window.doAuth = function(){
  var email=document.getElementById('aEmail').value.trim().toLowerCase();
  var pass=document.getElementById('aPass').value;
  var uname=document.getElementById('aUname').value.trim();
  ['aUname','aEmail','aPass'].forEach(function(id){ var el=document.getElementById(id); if(el) el.classList.remove('ef'); });
  ['uErr','eErr','pErr'].forEach(function(id){ var el=document.getElementById(id); if(el) el.classList.remove('show'); });
  var ok=true;
  if(signupMode&&(uname.length<3||uname.length>20)){ fieldErr('aUname','uErr','Username 3–20 chars'); ok=false; }
  if(!email||!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)){ fieldErr('aEmail','eErr','Enter a valid email'); ok=false; }
  if(pass.length<6){ fieldErr('aPass','pErr','Password min 6 chars'); ok=false; }
  if(!ok) return;
  setAuthLoading(true);
  if(signupMode){
    fbAuth.createUserWithEmailAndPassword(email,pass).then(function(cred){
      return cred.user.updateProfile({displayName:uname}).then(function(){
        var profile={name:uname,email:email,role:selectedRole,createdAt:Date.now(),points:0};
        if(fbDb){
          fbDb.ref('users/'+cred.user.uid).set(profile);
          fbDb.ref('userPoints/'+cred.user.uid).set(0);
          fbDb.ref('userActivity/'+cred.user.uid).set({streams:0,likes:0,comments:0,challengeWins:0});
        }
        closeOv('authModal');
        popup('Welcome, '+uname+'! 🎉',(selectedRole==='artist'?'🎤 Artist':'🎧 Listener')+' account created!','success','<i class="fas fa-user-plus"></i>');
      });
    }).catch(function(err){
      var c=err.code||'';
      if(c==='auth/email-already-in-use') fieldErr('aEmail','eErr','Email already registered');
      else popup('Error',err.message||'Try again','error','<i class="fas fa-exclamation-circle"></i>');
    }).finally(function(){ setAuthLoading(false); });
  } else {
    fbAuth.signInWithEmailAndPassword(email,pass).then(function(){
      closeOv('authModal');
      var n=fbAuth.currentUser&&fbAuth.currentUser.displayName||email.split('@')[0];
      popup('Welcome Back! 🎵','Great to see you, '+n+'!','success','<i class="fas fa-check-circle"></i>');
    }).catch(function(err){
      var c=err.code||'';
      if(c.includes('user-not-found')||c.includes('invalid-credential')) fieldErr('aEmail','eErr','No account with this email');
      else if(c==='auth/wrong-password') fieldErr('aPass','pErr','Incorrect password');
      else if(c==='auth/too-many-requests') popup('Too Many Attempts','Try again later','warning','<i class="fas fa-shield-alt"></i>');
      else popup('Error',err.message||'Try again','error','<i class="fas fa-exclamation-circle"></i>');
    }).finally(function(){ setAuthLoading(false); });
  }
};
['aEmail','aPass','aUname'].forEach(function(id){
  var el=document.getElementById(id);
  if(el) el.addEventListener('keydown',function(e){ if(e.key==='Enter') doAuth(); });
});
window.doLogout = function(){
  fbAuth.signOut().then(function(){ 
    // Listener detach + state clear is handled by onAuthStateChanged above
    closeDD(); 
    popup('Logged Out','See you soon! 👋','info','<i class="fas fa-sign-out-alt"></i>'); 
  }).catch(function(){ toast('Logout failed','err'); });
};

// AUTH STATE LISTENER
if(fbAuth){
  fbAuth.onAuthStateChanged(function(fbU){
    firebaseUser = fbU || null;
    if(fbU && fbDb){
      fbDb.ref('users/'+fbU.uid).once('value').then(function(snap){
        userProfile = snap.val() || {role:'listener'};
        cacheUser(fbU, userProfile);
        renderAuthArea();
        // Attach permanent real-time likes listener — survives song list reloads
        attachLikesListener(fbU.uid);
        loadMyPoints();
      }).catch(function(){
        userProfile = {role:'listener'};
        renderAuthArea();
        attachLikesListener(fbU.uid);
      });
    } else {
      // Logged out — detach listener, clear state
      detachLikesListener();
      liked = new Set();
      userProfile = null;
      cacheUser(null, null);
      renderAuthArea();
      syncLikeUI();
      renderGrid(filtered());
    }
    setSplash('Ready ✓', 100);
    dismissSplash();
  });
}

// LOAD SONGS FROM FIREBASE
function loadSongsFromFirebase(){
  if(!fbDb) return;
  fbDb.ref('songs').on('value', function(snap){
    var data = snap.val();
    songs = data ? Object.values(data) : [];
    // Preload cover images into browser cache
    songs.forEach(function(s){ if(s.img){ var i=new Image(); i.src=s.img; } });
    renderGrid(filtered());
    renderTrending();
    updateStats();
  });
}
loadSongsFromFirebase();
loadNews();

// MODALS
function openOv(id){ var el=document.getElementById(id); if(el) el.classList.add('open'); }
window.openOv = openOv;
window.closeOv = function(id){ var el=document.getElementById(id); if(el) el.classList.remove('open'); };
document.querySelectorAll('.overlay').forEach(function(ov){
  ov.addEventListener('click', function(e){ if(e.target===ov) ov.classList.remove('open'); });
});

// ============================================================
// LIKES SYSTEM — Production Grade
// Structure:
//   likes_by_user/{uid}/{songId} = true   → O(1) per-user lookup
//   songs/{songId}/likes          = count  → displayed count
// Rules enforced: one like per user per song, auth required
// Real-time listener keeps UI in sync across tabs/sessions
// ============================================================

var _likesListener = null; // active RTDB listener ref, cleaned up on logout

// Called once on login — attaches a real-time listener to the user's likes node.
// Any write (from this tab or another) instantly updates the liked Set + UI.
function attachLikesListener(uid) {
  detachLikesListener(); // always clean up previous listener first
  if (!fbDb) return;
  var ref = fbDb.ref('likes_by_user/' + uid);
  var handler = ref.on('value', function(snap) {
    var data = snap.val();
    // Rebuild liked Set from Firebase — this is the ONLY source of truth
    liked = data
      ? new Set(Object.keys(data).filter(function(k) { return data[k] === true; }))
      : new Set();
    syncLikeUI();
    renderGrid(filtered());
  }, function(err) {
    console.warn('Likes listener error:', err.code);
  });
  _likesListener = { ref: ref, handler: handler };
}

function detachLikesListener() {
  if (_likesListener) {
    _likesListener.ref.off('value', _likesListener.handler);
    _likesListener = null;
  }
}

// Core toggle — idempotent, atomic, server-enforced one-like-per-user
function toggleLike(songId) {
  if (needLogin('like songs')) return;
  if (!songId) return;
  var uid = firebaseUser.uid;
  var isLiked = liked.has(songId);

  // ── Optimistic UI update (instant feedback) ──────────────
  if (isLiked) {
    liked.delete(songId);
  } else {
    liked.add(songId);
  }
  syncLikeUI();
  renderGrid(filtered());

  if (!fbDb) return;

  // ── Paths ────────────────────────────────────────────────
  var userLikeRef  = fbDb.ref('likes_by_user/' + uid + '/' + songId);
  var songLikeRef  = fbDb.ref('songs/' + songId + '/likes');
  var activityRef  = fbDb.ref('userActivity/' + uid + '/likes');
  var pointsRef    = fbDb.ref('userPoints/' + uid);

  if (isLiked) {
    // ── UNLIKE ───────────────────────────────────────────
    // Use a multi-path update so all nodes change atomically
    var unlikeUpdate = {};
    unlikeUpdate['likes_by_user/' + uid + '/' + songId] = null; // delete
    fbDb.ref().update(unlikeUpdate);

    // Safely decrement like count (never below 0)
    songLikeRef.transaction(function(current) {
      return Math.max(0, (current || 0) - 1);
    });
    activityRef.transaction(function(v) { return Math.max(0, (v || 0) - 1); });

    toast('💔 Unliked', 'tip');

  } else {
    // ── LIKE ─────────────────────────────────────────────
    // Write the user-like node first. RTDB rules prevent a second write
    // (value === true already), so this is naturally idempotent.
    userLikeRef.transaction(function(current) {
      // If someone already liked (current === true), abort — no double-write
      if (current === true) return; // returning undefined aborts the transaction
      return true;
    }, function(error, committed) {
      if (!committed) {
        // Already liked — revert optimistic update and show correct state
        liked.delete(songId);
        syncLikeUI();
        renderGrid(filtered());
        toast('Already liked!', 'tip');
        return;
      }
      // Transaction committed — now increment the aggregates
      songLikeRef.transaction(function(v) { return (v || 0) + 1; });
      pointsRef.transaction(function(v) { return (v || 0) + 1; });
      activityRef.transaction(function(v) { return (v || 0) + 1; });
      toast('❤️ Liked! +1 pt', 'ok');
    });
  }
}

// Check if current user has liked a specific song — returns Promise<boolean>
function checkLiked(songId) {
  if (!firebaseUser || !fbDb) return Promise.resolve(false);
  return fbDb.ref('likes_by_user/' + firebaseUser.uid + '/' + songId)
    .once('value')
    .then(function(snap) { return snap.val() === true; });
}

function syncLikeUI() {
  var s = songs[curIdx];
  var on = firebaseUser && s && liked.has(s.id);
  var ml = document.getElementById('minLike');
  if (ml) {
    ml.querySelector('i').className = on ? 'fas fa-heart' : 'far fa-heart';
    ml.style.color = on ? '#ff3366' : '';
  }
  var fi = document.getElementById('pvaFavIcon');
  if (fi) fi.innerHTML = on
    ? '<i class="fas fa-heart liked"></i>'
    : '<i class="far fa-heart"></i>';
}

// localStorage is NEVER used for like state of logged-in users.
// It is only used for the guest "wishlist" (optional, non-critical).
function saveLikes() {
  if (firebaseUser) return; // logged-in: Firebase is source of truth — never save to LS
  try { localStorage.setItem('gl_l', JSON.stringify([...liked])); } catch(e) {}
}

// COMMENTS
function listenComments(songId){
  if(cmtUnsub){ cmtUnsub(); cmtUnsub=null; }
  var cList=document.getElementById('cList'), cntEl=document.getElementById('cmtCount');
  if(!cList) return;
  if(!fbDb||!songId){ cList.innerHTML='<div class="no-cmt">Comments unavailable</div>'; return; }
  cList.innerHTML='<div class="cmt-loading"><i class="fas fa-circle-notch fa-spin"></i> Loading...</div>';
  var ref=fbDb.ref('comments/'+songId);
  var handler=ref.on('value', function(snap){
    var data=snap.val();
    if(!data){ cList.innerHTML='<div class="no-cmt">No comments yet. Be first! 💬</div>'; if(cntEl) cntEl.textContent=''; return; }
    var arr=Object.values(data).sort(function(a,b){return (a.ts||0)-(b.ts||0);});
    if(cntEl) cntEl.textContent=arr.length;
    cList.innerHTML=arr.map(function(c){
      return '<div class="cmt-item"><div class="cmt-user"><i class="fas fa-user-circle" style="color:var(--muted)"></i> '+esc(c.user)+'<span class="cmt-time"> '+timeAgo(c.ts)+'</span></div><div class="cmt-text">'+esc(c.text)+'</div></div>';
    }).join('');
    var wrap=document.getElementById('cmtsWrap'); if(wrap) wrap.scrollTop=wrap.scrollHeight;
  });
  cmtUnsub=function(){ ref.off('value',handler); };
}
function postComment(){
  if(needLogin('comment')) return;
  var inp=document.getElementById('cmtIn'), btn=document.getElementById('cmtPostBtn');
  var text=inp.value.trim();
  if(!text){ toast('Comment cannot be empty','err'); return; }
  var songId=songs[curIdx]&&songs[curIdx].id; if(!songId) return;
  var name=firebaseUser.displayName||firebaseUser.email.split('@')[0];
  inp.value=''; btn.disabled=true; btn.textContent='...';
  fbDb.ref('comments/'+songId).push({user:name,text:text,ts:Date.now(),uid:firebaseUser.uid}).then(function(){
    btn.disabled=false; btn.textContent='Post';
    fbDb.ref('userPoints/'+firebaseUser.uid).transaction(function(v){return (v||0)+1;});
    fbDb.ref('userActivity/'+firebaseUser.uid+'/comments').transaction(function(v){return (v||0)+1;});
  }).catch(function(){ btn.disabled=false; btn.textContent='Post'; toast('Failed. Check connection.','err'); });
}

// CHALLENGE
document.getElementById('chalBanner').addEventListener('click', function(){
  if(!firebaseUser){ openAuthModal(false); return; }
  if(!userProfile||userProfile.role!=='artist'){ popup('Artists Only','Only artist accounts can submit!','info','<i class="fas fa-microphone"></i>'); return; }
  openOv('chalModal');
});
document.getElementById('chSubmit').addEventListener('click', function(){
  if(needLogin('submit')) return;
  var t=document.getElementById('chTitle').value.trim();
  var a=document.getElementById('chArtist').value.trim();
  var u=document.getElementById('chUrl').value.trim();
  if(!t||!a||!u){ toast('Title, Artist and URL required','err'); return; }
  var wk=getWeekKey();
  fbDb.ref('challenges/pending').push({title:t,artist:a,url:u,img:document.getElementById('chImg').value.trim()||'',
    by:firebaseUser.displayName||firebaseUser.email,uid:firebaseUser.uid,email:firebaseUser.email,week:wk,ts:Date.now(),status:'pending',weekPlays:0});
  closeOv('chalModal');
  popup('Submitted! 🎤','"'+t+'" is under review. Win 500 pts if most streamed!','success','<i class="fas fa-trophy"></i>');
  ['chTitle','chArtist','chUrl','chImg'].forEach(function(id){ document.getElementById(id).value=''; });
});

// ADMIN
window.setAdminTab = function(sec){
  document.querySelectorAll('.atab').forEach(function(t){ t.classList.toggle('on',t.dataset.asec===sec); });
  document.querySelectorAll('.admin-section').forEach(function(s){ s.classList.remove('on'); });
  var tgt=document.getElementById('asec-'+sec); if(tgt) tgt.classList.add('on');
  if(sec==='challenges') loadAdminChallenges();
  if(sec==='points')     loadAdminPoints();
  if(sec==='withdrawals')loadAdminWithdrawals();
  if(sec==='news')       loadAdminNews();
};
function loadAdminChallenges(){
  var el=document.getElementById('chalAdminList'); if(!el||!fbDb) return;
  el.innerHTML='<div class="cmt-loading"><i class="fas fa-circle-notch fa-spin"></i></div>';
  fbDb.ref('challenges/pending').once('value').then(function(snap){
    var data=snap.val();
    if(!data){ el.innerHTML='<div class="no-cmt">No pending submissions</div>'; return; }
    el.innerHTML=Object.entries(data).map(function(e){
      var key=e[0], c=e[1];
      return '<div class="admin-list-item"><div class="ali-top"><div><div class="ali-title">'+esc(c.title)+'</div><div class="ali-artist">by '+esc(c.artist)+' · '+esc(c.by)+' · '+timeAgo(c.ts)+'</div></div><div class="ali-actions"><button class="ali-btn approve" onclick="approveChallenge(\''+key+'\')">✓ Approve</button><button class="ali-btn decline" onclick="declineChallenge(\''+key+'\')">✗ Decline</button></div></div><div style="font-size:.55rem;color:var(--muted);word-break:break-all">'+esc(c.url)+'</div></div>';
    }).join('');
  });
}
window.approveChallenge = function(key){
  fbDb.ref('challenges/pending/'+key).once('value').then(function(snap){
    var c=snap.val(); if(!c) return;
    fbDb.ref('challenges/approved/'+key).set(Object.assign({},c,{status:'approved',approvedAt:Date.now()}));
    fbDb.ref('challenges/pending/'+key).remove();
    var ns={id:'ch_'+key,title:c.title,artist:c.artist,cat:'hot',url:c.url,img:c.img||'https://placehold.co/400x400/1c1c24/68688a?text=🎵',plays:0,likes:0,challengeKey:key,uid:c.uid};
    fbDb.ref('songs/'+ns.id).set(ns);
    loadAdminChallenges();
    popup('Approved ✅','"'+c.title+'" is now live!','success','<i class="fas fa-music"></i>');
  });
};
window.declineChallenge = function(key){
  fbDb.ref('challenges/pending/'+key).remove().then(function(){ loadAdminChallenges(); toast('Entry declined','tip'); });
};
function loadAdminPoints(){
  var el=document.getElementById('adminPtsList'); if(!el||!fbDb) return;
  el.innerHTML='<div class="cmt-loading"><i class="fas fa-circle-notch fa-spin"></i></div>';
  fbDb.ref('userPoints').once('value').then(function(pSnap){
    fbDb.ref('users').once('value').then(function(uSnap){
      var pts=pSnap.val()||{}, users=uSnap.val()||{};
      var arr=Object.entries(pts).map(function(e){ return {uid:e[0],pts:e[1],name:(users[e[0]]&&users[e[0]].name)||e[0],role:(users[e[0]]&&users[e[0]].role)||'listener'}; }).sort(function(a,b){return b.pts-a.pts;});
      if(!arr.length){ el.innerHTML='<div class="no-cmt">No data</div>'; return; }
      el.innerHTML=arr.map(function(u,i){ return '<div class="pts-row"><div><div class="pts-user">#'+(i+1)+' '+esc(u.name)+'</div><div class="pts-meta">'+(u.role==='artist'?'🎤 Artist':'🎧 Listener')+'</div></div><div class="pts-val">'+fN(u.pts)+'</div></div>'; }).join('');
    });
  });
}
function loadAdminWithdrawals(){
  var el=document.getElementById('adminWdList'); if(!el||!fbDb) return;
  el.innerHTML='<div class="cmt-loading"><i class="fas fa-circle-notch fa-spin"></i></div>';
  fbDb.ref('withdrawals').once('value').then(function(snap){
    var data=snap.val();
    if(!data){ el.innerHTML='<div class="no-cmt">No requests</div>'; return; }
    var arr=Object.entries(data).sort(function(a,b){return (b[1].ts||0)-(a[1].ts||0);});
    el.innerHTML=arr.map(function(e){
      var key=e[0],w=e[1];
      return '<div class="admin-list-item"><div class="ali-top"><div><div class="ali-title">'+esc(w.name)+' · '+esc(w.points)+' pts</div><div class="ali-artist">'+esc(w.phone)+' · '+esc(w.method)+' · '+esc(w.user)+'</div></div><div style="display:flex;flex-direction:column;gap:4px;align-items:flex-end"><span class="wd-status '+w.status+'">'+w.status+'</span>'+(w.status==='pending'?'<div class="ali-actions"><button class="ali-btn approve" onclick="approveWd(\''+key+'\')">Pay</button><button class="ali-btn decline" onclick="declineWd(\''+key+'\')">Deny</button></div>':'')+'</div></div><div style="font-size:.52rem;color:var(--muted)">'+timeAgo(w.ts)+'</div></div>';
    }).join('');
  });
}
function loadAdminNews(){
  var el=document.getElementById('adminNewsList'); if(!el||!fbDb) return;
  el.innerHTML='<div class="cmt-loading"><i class="fas fa-circle-notch fa-spin"></i></div>';
  fbDb.ref('news').orderByChild('ts').limitToLast(10).once('value').then(function(snap){
    var data=snap.val();
    if(!data){ el.innerHTML='<div class="no-cmt">No news published</div>'; return; }
    var arr=Object.entries(data).sort(function(a,b){return (b[1].ts||0)-(a[1].ts||0);});
    el.innerHTML=arr.map(function(e){
      var key=e[0],n=e[1];
      var isPublished = n.published === true;
      var statusBadge = isPublished 
        ? '<span style="font-size:.48rem;color:var(--green);font-weight:700;background:rgba(0,230,118,.1);border:1px solid rgba(0,230,118,.3);padding:2px 7px;border-radius:20px;">● LIVE</span>'
        : '<span style="font-size:.48rem;color:var(--muted);font-weight:700;background:rgba(255,255,255,.05);border:1px solid var(--border);padding:2px 7px;border-radius:20px;">● DRAFT</span>';
      var toggleBtn = isPublished
        ? '<button class="ali-btn" style="background:rgba(255,179,71,.15);color:var(--gold2);border-color:rgba(255,179,71,.3)" onclick="toggleNewsPublish(\''+key+'\',false)">⬇ Unpublish</button>'
        : '<button class="ali-btn approve" onclick="toggleNewsPublish(\''+key+'\',true)">⬆ Publish</button>';
      return '<div class="admin-list-item"><div class="ali-top"><div><div class="ali-title">'+esc(n.title)+' '+statusBadge+'</div><div class="ali-artist">'+esc(n.tag||'News')+' · '+timeAgo(n.ts)+'</div></div><div class="ali-actions">'+toggleBtn+'<button class="ali-btn decline" onclick="deleteNews(\''+key+'\')">🗑️</button></div></div><div style="font-size:.55rem;color:var(--muted)">'+(n.content||'').slice(0,60)+'...</div></div>';
    }).join('');
  });
}
window.deleteNews = function(key){
  fbDb.ref('news/'+key).remove().then(function(){ loadAdminNews(); toast('News deleted','tip'); });
};
window.toggleNewsPublish = function(key, publish){
  fbDb.ref('news/'+key).update({published: publish}).then(function(){ 
    loadAdminNews(); 
    toast(publish ? '✅ News is now LIVE!' : '📝 Moved to draft', publish ? 'ok' : 'tip'); 
  });
};
window.approveWd = function(key){
  fbDb.ref('withdrawals/'+key).update({status:'approved',processedAt:Date.now()}).then(function(){
    fbDb.ref('withdrawals/'+key).once('value').then(function(snap){
      var w=snap.val(); if(w&&w.uid){
        fbDb.ref('userPoints/'+w.uid).transaction(function(v){ return Math.max(0,(v||0)-w.points); });
      }
      loadAdminWithdrawals(); toast('Approved ✅','ok');
    });
  });
};
window.declineWd = function(key){
  fbDb.ref('withdrawals/'+key).update({status:'declined',processedAt:Date.now()}).then(function(){ loadAdminWithdrawals(); toast('Declined','tip'); });
};
document.getElementById('pickWinnerBtn').addEventListener('click', function(){
  pickWeeklyWinner(getWeekKey()); loadAdminChallenges();
});
document.getElementById('adAdd').addEventListener('click', function(){
  var t=document.getElementById('adTitle').value.trim();
  var a=document.getElementById('adArtist').value.trim();
  var u=document.getElementById('adUrl').value.trim();
  if(!t||!a||!u){ toast('Fill required fields','err'); return; }
  var ns={id:'s'+Date.now(),title:t,artist:a,cat:document.getElementById('adCat').value.trim()||'all',url:u,img:document.getElementById('adImg').value.trim()||'https://placehold.co/400x400/1c1c24/68688a?text=🎵',plays:0,likes:0};
  var lyricsVal = document.getElementById('adLyrics').value.trim();
  if(lyricsVal) ns.lyrics = lyricsVal;
  if(fbDb) fbDb.ref('songs/'+ns.id).set(ns);
  popup('Song Added ✅','"'+t+'" by '+a+' is live!','success','<i class="fas fa-music"></i>');
  ['adTitle','adArtist','adUrl','adImg','adCat','adLyrics'].forEach(function(id){ document.getElementById(id).value=''; });
});
document.getElementById('publishNewsBtn').addEventListener('click', function(){
  var title=document.getElementById('newsTitle').value.trim();
  var content=document.getElementById('adminNewsContent').value.trim();
  var image=document.getElementById('newsImage').value.trim();
  var tag=document.getElementById('newsTag').value.trim()||'News';
  if(!title||!content){ toast('Title and content required','err'); return; }
  fbDb.ref('news').push({
    title:title, content:content, image:image, tag:tag,
    ts:Date.now(), author:firebaseUser?.displayName||'Admin',
    published: true
  }).then(function(){
    popup('News Published! 📰','"'+title+'" is now live!','success','<i class="fas fa-newspaper"></i>');
    document.getElementById('newsTitle').value='';
    document.getElementById('adminNewsContent').value='';
    document.getElementById('newsImage').value='';
    document.getElementById('newsTag').value='';
    loadAdminNews();
  });
});

// VOLUME
var volDragging=false;
function setVolume(pct){
  volLevel=Math.max(0,Math.min(1,pct/100)); aud.volume=volLevel;
  document.getElementById('volFill').style.width=pct+'%';
  document.getElementById('volThumb').style.left=pct+'%';
  var pe=document.getElementById('volPct'); if(pe) pe.textContent=Math.round(pct)+'%';
  var ico=document.getElementById('volMuteIco'); if(ico) ico.className=volLevel===0?'fas fa-volume-xmark':volLevel<0.4?'fas fa-volume-low':volLevel<0.7?'fas fa-volume':'fas fa-volume-high';
}
var volTrk=document.getElementById('volTrack');
function getVP(e,el){ var r=el.getBoundingClientRect(); return Math.max(0,Math.min(100,((e.touches?e.touches[0].clientX:e.clientX)-r.left)/r.width*100)); }
if(volTrk){
  volTrk.addEventListener('mousedown',function(e){ volDragging=true; setVolume(getVP(e,volTrk)); });
  volTrk.addEventListener('touchstart',function(e){ volDragging=true; setVolume(getVP(e,volTrk)); },{passive:true});
}
document.addEventListener('mousemove',function(e){ if(volDragging&&volTrk) setVolume(getVP(e,volTrk)); });
document.addEventListener('touchmove',function(e){ if(volDragging&&volTrk) setVolume(getVP(e,volTrk)); },{passive:true});
document.addEventListener('mouseup',function(){ volDragging=false; });
document.addEventListener('touchend',function(){ volDragging=false; seekDragging=false; });
document.getElementById('volMuteBtn').addEventListener('click',function(){ if(volLevel>0){prevVol=volLevel*100;setVolume(0);}else setVolume(prevVol||80); });

// PLAYBACK
function playSong(idx){
  if(!songs.length){ toast('No songs available','tip'); return; }
  if(idx<0||idx>=songs.length) return;
  var s=songs[idx];
  if(curIdx===idx&&aud.src){
    if(!aud.paused){aud.pause();isPlaying=false;}else{aud.play().catch(function(){});isPlaying=true;}
    updatePlayUI(); updateCardState(idx,isPlaying); return;
  }
  updateCardState(curIdx,false); curIdx=idx;
  aud.pause(); aud.src=''; 
  aud.src=s.url; aud.preload='auto'; aud.volume=volLevel;
  updateMiniBar(); updatePvInfo();
  var playPromise = aud.play();
  if(playPromise !== undefined){
    playPromise.then(function(){
      isPlaying=true; updatePlayUI(); updateCardState(idx,true);
      s.plays=(s.plays||0)+1; updateStats();
      if(fbDb){
        fbDb.ref('songs/'+s.id+'/plays').transaction(function(v){return (v||0)+1;});
        if(s.challengeKey) fbDb.ref('challenges/approved/'+s.challengeKey).transaction(function(v){ if(v) v.weekPlays=(v.weekPlays||0)+1; return v; });
        if(firebaseUser){ 
          fbDb.ref('userPoints/'+firebaseUser.uid).transaction(function(v){return (v||0)+1;});
          fbDb.ref('userActivity/'+firebaseUser.uid+'/streams').transaction(function(v){return (v||0)+1;});
        }
      }
    }).catch(function(e){ 
      // Autoplay blocked — show play button ready state
      isPlaying=false; updatePlayUI(); 
      updateCardState(idx,false);
      toast('▶ Tap play to listen','tip'); 
    });
  }
}
function updatePlayUI(){
  var ic=isPlaying?'fa-pause':'fa-play';
  [document.getElementById('minPlay'),document.getElementById('pvPlay')].forEach(function(b){ if(b) b.querySelector('i').className='fas '+ic; });
}
function updateCardState(idx,on){
  document.querySelectorAll('.scard').forEach(function(c){ c.classList.remove('playing'); });
  var card=document.querySelector('.scard[data-i="'+idx+'"]');
  if(card) card.classList.toggle('playing',on);
  var pb=card&&card.querySelector('.btn-p');
  if(pb){ pb.classList.toggle('on',on); pb.querySelector('i').className='fas '+(on?'fa-pause':'fa-play'); }
}
function updateMiniBar(){
  var s=songs[curIdx]; if(!s) return;
  document.getElementById('miniTitle').textContent=s.title||'Unknown';
  document.getElementById('miniArtist').textContent=s.artist||'Unknown';
  var art = document.getElementById('miniArt');
  var url = safeImg(s.img, 'song');
  var tmp = new Image();
  tmp.onload = function(){ art.src = url; };
  tmp.onerror = function(){ art.src='https://placehold.co/100x100/1c1c24/68688a?text=🎵'; };
  tmp.src = url;
}
function updatePvInfo(){
  var s=songs[curIdx]; if(!s) return;
  document.getElementById('pvTitle').textContent=s.title||'Unknown';
  document.getElementById('pvArtist').textContent=s.artist||'Unknown';
  var art = document.getElementById('pvArt');
  var artBg = document.getElementById('artBg');
  var url = safeImg(s.img, 'player');
  // Preload image then swap — no blank flicker
  var tmp = new Image();
  tmp.onload = function(){ 
    art.src = url; 
    artBg.style.backgroundImage='url(\''+url+'\')';
  };
  tmp.onerror = function(){ 
    var fb = 'https://placehold.co/400x400/1c1c24/68688a?text=🎵';
    art.src = fb; 
    artBg.style.backgroundImage='url(\''+fb+'\')';
  };
  tmp.src = url;
  document.getElementById('discoverTxt').innerHTML='<strong>'+esc(s.title||'Unknown')+'</strong> by <strong>'+esc(s.artist||'Unknown')+'</strong><br><br>Category: <strong>'+esc(s.cat||'all')+'</strong> · Plays: <strong>'+fN(s.plays)+'</strong> · Likes: <strong>'+fN(s.likes)+'</strong><br><br>🎵 GANYELOADED PRO — by ELMUBARAK';
  syncLikeUI();
  renderLyrics(s);
}
function renderLyrics(s){
  var el = document.getElementById('lyricsContent');
  if(!el) return;
  if(!s || !s.lyrics){
    el.innerHTML = '<div style="font-size:.87rem;line-height:2.1;color:var(--muted);padding:1rem 0">🎵 No lyrics available for this track.</div>';
    return;
  }
  var lines = s.lyrics.split('\n');
  el.innerHTML = lines.map(function(line, i){
    if(!line.trim()) return '<div class="lyric-line blank" style="animation-delay:'+(i*0.04)+'s"></div>';
    return '<div class="lyric-line" style="animation-delay:'+(i*0.04)+'s">'+esc(line)+'</div>';
  }).join('');
}
// Highlight active lyric line as song plays (basic time-based highlight on lyrics tab)
function tickLyricHighlight(){
  if(!aud||!aud.duration) return;
  var pct = aud.currentTime / aud.duration;
  var lines = document.querySelectorAll('#lyricsContent .lyric-line:not(.blank)');
  if(!lines.length) return;
  var active = Math.floor(pct * lines.length);
  lines.forEach(function(l,i){ l.classList.toggle('active', i===active); });
  // Scroll active line into view
  if(lines[active]) lines[active].scrollIntoView({block:'center',behavior:'smooth'});
}
setInterval(function(){ if(document.getElementById('lyricsPanel').style.display!=='none') tickLyricHighlight(); }, 2000);
function nextTrack(){ if(!songs.length) return; updateCardState(curIdx,false); playSong(getNextIdx()); }
function prevTrack(){ if(!songs.length) return; updateCardState(curIdx,false); playSong((curIdx-1+songs.length)%songs.length); }

// SEEK
var seekDragging=false;
function updateSeekUI(p){
  document.getElementById('seekFill').style.width=p+'%';
  document.getElementById('seekThumb').style.left=p+'%';
  document.getElementById('miniProg').style.width=p+'%';
}
aud.addEventListener('timeupdate',function(){ if(seekDragging||!aud.duration) return; var p=(aud.currentTime/aud.duration)*100; updateSeekUI(p); document.getElementById('pvCur').textContent=fT(aud.currentTime); });
aud.addEventListener('loadedmetadata',function(){ document.getElementById('pvDur').textContent=fT(aud.duration); });
aud.addEventListener('ended',function(){ if(repeatMode){aud.currentTime=0;aud.play();}else nextTrack(); });
var seekTrk=document.getElementById('seekTrack');
function getP(e,el){ var r=el.getBoundingClientRect(); return Math.max(0,Math.min(100,((e.touches?e.touches[0].clientX:e.clientX)-r.left)/r.width*100)); }
function seekTo(p){ if(aud.duration) aud.currentTime=(p/100)*aud.duration; updateSeekUI(p); document.getElementById('pvCur').textContent=fT(aud.currentTime); }
if(seekTrk){
  seekTrk.addEventListener('mousedown',function(e){ seekDragging=true; seekTo(getP(e,seekTrk)); });
  seekTrk.addEventListener('touchstart',function(e){ seekDragging=true; seekTo(getP(e,seekTrk)); },{passive:true});
}
document.addEventListener('mousemove',function(e){ if(seekDragging&&seekTrk) seekTo(getP(e,seekTrk)); });
document.addEventListener('touchmove',function(e){ if(seekDragging&&seekTrk) seekTo(getP(e,seekTrk)); },{passive:true});

// VIEWS
function showPlayer(){ document.getElementById('playerView').classList.add('open'); updatePvInfo(); updatePlayUI(); setPvTab(curPvTab); }
function hidePlayer(){ document.getElementById('playerView').classList.remove('open'); }
function setPvTab(tab){
  curPvTab=tab;
  document.querySelectorAll('.pvtab').forEach(function(t){ t.classList.toggle('on',t.dataset.tab===tab); });
  var isM=tab==='music'||tab==='comment';
  document.getElementById('discoverPanel').style.display=tab==='discover'?'flex':'none';
  document.getElementById('lyricsPanel').style.display=tab==='lyrics'?'flex':'none';
  document.getElementById('musicPanel').style.display=isM?'block':'none';
  var showCmt=tab==='comment';
  document.getElementById('cmtsOuter').style.display=showCmt?'flex':'none';
  if(showCmt) listenComments(songs[curIdx]&&songs[curIdx].id);
  else if(cmtUnsub){ cmtUnsub(); cmtUnsub=null; }
}
document.querySelectorAll('.pvtab').forEach(function(t){ t.addEventListener('click',function(){ setPvTab(t.dataset.tab); }); });
document.getElementById('pvBack').addEventListener('click', hidePlayer);

// TRENDING
function renderTrending(){
  var top=songs.slice().sort(function(a,b){return ((b.plays||0)*.7+(b.likes||0)*1.5)-((a.plays||0)*.7+(a.likes||0)*1.5);}).slice(0,6);
  var wrap=document.getElementById('trendScroll');
  if(!top.length){ wrap.innerHTML='<div style="color:var(--muted);padding:1rem;">Add songs to see trending 🔥</div>'; return; }
  wrap.innerHTML=top.map(function(s,i){
    var idx=songs.findIndex(function(x){return x.id===s.id;});
    return '<div class="tc" onclick="playSong('+idx+')"><div class="tc-num">#'+(i+1)+'</div><div class="tc-title">'+esc(s.title||'Unknown')+'</div><div class="tc-artist">'+esc(s.artist||'Unknown')+'</div><div class="tc-pts"><i class="fas fa-fire"></i> '+Math.floor((s.plays||0)*.7+(s.likes||0)*1.5)+' pts</div></div>';
  }).join('');
}

// SONGS GRID
function filtered(){ return curCat==='all'?songs:songs.filter(function(s){return s.cat===curCat;}); }
function renderGrid(arr){
  var wrap=document.getElementById('songsWrap');
  if(!arr||!arr.length){ wrap.innerHTML='<div style="text-align:center;padding:2rem;color:var(--muted);font-size:.82rem">No songs yet. Add via Admin Studio! 🎵</div>'; return; }
  wrap.innerHTML=arr.map(function(s){
    var idx=songs.findIndex(function(x){return x.id===s.id;});
    var on=curIdx===idx&&isPlaying;
    var isLiked=firebaseUser&&liked.has(s.id);
    return '<div class="scard '+(on?'playing':'')+'" data-i="'+idx+'">'+
      '<div class="sthumb"><img class="simg" src="'+safeImg(s.img,'song')+'" onerror="this.src=\'https://placehold.co/100x100/1c1c24/68688a?text=🎵\'" loading="eager" decoding="async" width="50" height="50"><div class="wave-ov"><span></span><span></span><span></span><span></span></div></div>'+
      '<div class="sinfo"><div class="stitle">'+esc(s.title||'Unknown')+'</div><div class="sartist">'+esc(s.artist||'Unknown')+'</div>'+
      '<div class="sbadges"><span class="sbadge"><i class="fas fa-headphones"></i>'+fN(s.plays)+'</span><span class="sbadge"><i class="fas fa-heart"></i>'+fN(s.likes)+'</span></div></div>'+
      '<div class="sacts">'+
      '<button class="ibtn btn-p '+(on?'on':'')+'" onclick="playSong('+idx+')"><i class="fas '+(on?'fa-pause':'fa-play')+'"></i></button>'+
      '<button class="ibtn btn-l '+(isLiked?'on':'')+'" onclick="toggleLike(\''+s.id+'\')"><i class="'+(isLiked?'fas':'far')+' fa-heart"></i></button>'+
      '<button class="ibtn btn-c" onclick="openCmt('+idx+')"><i class="fas fa-comment"></i></button>'+
      '</div></div>';
  }).join('');
}
function openCmt(idx){ curIdx=idx; updateMiniBar(); showPlayer(); setPvTab('comment'); }

// BUTTON WIRING
var doTogglePlay=function(){
  if(!aud.src){ if(songs.length) playSong(0); return; }
  if(isPlaying){aud.pause();isPlaying=false;}else{aud.play().catch(function(){});isPlaying=true;}
  updatePlayUI(); updateCardState(curIdx,isPlaying);
};
document.getElementById('pvPlay').addEventListener('click',doTogglePlay);
document.getElementById('minPlay').addEventListener('click',doTogglePlay);
document.getElementById('pvPrev').addEventListener('click',prevTrack);
document.getElementById('pvNext').addEventListener('click',nextTrack);
document.getElementById('minPrev').addEventListener('click',prevTrack);
document.getElementById('minNext').addEventListener('click',nextTrack);
document.getElementById('minLike').addEventListener('click',function(){ if(songs[curIdx]) toggleLike(songs[curIdx].id); });
document.getElementById('pvRepeat').addEventListener('click',function(){ repeatMode=!repeatMode; document.getElementById('pvRepeat').classList.toggle('on',repeatMode); toast(repeatMode?'🔁 Repeat ON':'Repeat OFF','tip'); });
document.getElementById('pvShuffle').addEventListener('click',function(){ shuffleMode=!shuffleMode; document.getElementById('pvShuffle').classList.toggle('on',shuffleMode); toast(shuffleMode?'🔀 Shuffle ON':'Shuffle OFF','tip'); });
document.getElementById('pvaFav').addEventListener('click',function(){ if(songs[curIdx]) toggleLike(songs[curIdx].id); });
document.getElementById('pvaDl').addEventListener('click',function(){ var s=songs[curIdx]; if(!s) return; var a=document.createElement('a'); a.href=s.url; a.download=(s.title||'song')+'.mp3'; a.click(); toast('⬇️ Download started','tip'); });
document.getElementById('pvaCmt').addEventListener('click',function(){ setPvTab('comment'); });
document.getElementById('pvaPl').addEventListener('click',function(){ toast('Playlist coming soon!','tip'); });
document.getElementById('pvaShare').addEventListener('click',doShare);
document.getElementById('pvShareBtn').addEventListener('click',doShare);
document.getElementById('cmtPostBtn').addEventListener('click',postComment);
document.getElementById('cmtIn').addEventListener('keydown',function(e){ if(e.key==='Enter') postComment(); });
document.getElementById('miniArt').addEventListener('click',showPlayer);
document.querySelectorAll('.mini-info').forEach(function(el){ el.addEventListener('click',showPlayer); });
document.querySelectorAll('.ctab').forEach(function(t){
  t.addEventListener('click',function(){
    document.querySelectorAll('.ctab').forEach(function(x){ x.classList.remove('on'); });
    t.classList.add('on'); curCat=t.dataset.c; renderGrid(filtered());
  });
});
document.getElementById('srchInput').addEventListener('input',function(e){
  var q=e.target.value.toLowerCase();
  renderGrid(filtered().filter(function(s){ return (s.title||'').toLowerCase().includes(q)||(s.artist||'').toLowerCase().includes(q); }));
});

function doShare(){
  var s=songs[curIdx]; if(!s) return;
  var text='🎵 "'+(s.title||'Song')+'" by '+(s.artist||'Artist')+' on GANYELOADED PRO!';
  if(navigator.share) navigator.share({title:'GANYELOADED PRO',text:text,url:window.location.href}).catch(function(){});
  else{ navigator.clipboard&&navigator.clipboard.writeText(text+' '+window.location.href).then(function(){ toast('Link copied! 📋','ok'); }).catch(function(){ toast(text,'tip'); }); }
}

// Secret admin tap logo 5 times
var taps=0, tapT;
document.getElementById('logoHdr').addEventListener('click',function(){
  taps++; clearTimeout(tapT); tapT=setTimeout(function(){ taps=0; },1200);
  if(taps>=5){ openOv('adminModal'); taps=0; }
});

function setArtH(){ var w=document.getElementById('artWrap'); if(w) w.style.height=Math.min(Math.max(window.innerHeight*.37,175),285)+'px'; }
window.addEventListener('resize',setArtH); setArtH();

// DAY / NIGHT THEME
(function(){
  var isDayMode = localStorage.getItem('gl_theme') === 'day';
  function applyTheme(day){
    document.body.classList.toggle('day', day);
    var icon = document.getElementById('themeIcon');
    if(icon) icon.className = day ? 'fas fa-moon' : 'fas fa-sun';
    localStorage.setItem('gl_theme', day ? 'day' : 'night');
    // Update meta theme-color
    var meta = document.querySelector('meta[name="theme-color"]');
    if(meta) meta.content = day ? '#f0f2f8' : '#0d0d11';
  }
  applyTheme(isDayMode);
  document.getElementById('themeBtn').addEventListener('click', function(){
    isDayMode = !isDayMode;
    applyTheme(isDayMode);
    toast(isDayMode ? '☀️ Day Mode' : '🌙 Night Mode', 'tip');
  });
})();

// EXPOSE GLOBALS
window.playSong = playSong;
window.toggleLike = toggleLike;
window.checkLiked = checkLiked;
window.openCmt = openCmt;
window.showPlayer = showPlayer;
window.doAuth = doAuth;
window.openAuthModal = openAuthModal;
window.setAuthMode = setAuthMode;
window.doLogout = doLogout;
window.openStoreView = openStoreView;
window.closeStoreView = closeStoreView;
window.openNewsView = openNewsView;
window.closeNewsView = closeNewsView;

// INIT
loadLikes();
buildAds(null);
renderGrid(filtered());
renderTrending();
updateStats();

// Restore cached user header
(function(){
  var cu = getCached();
  if(cu){
    var area=document.getElementById('authArea');
    if(area){
      var ini=(cu.name||cu.email||'?').slice(0,2).toUpperCase();
      var role=cu.role||'listener';
      area.innerHTML='<div class="auth-logged" onclick="toggleDD()"><div><div class="auth-name">'+esc(cu.name||cu.email||'')+'</div><span class="auth-role-badge '+role+'">'+(role==='artist'?'🎤 Artist':'🎧 Listener')+'</span></div><div class="ava-initials">'+ini+'</div></div>';
    }
  }
})();

if(fbDb) setTimeout(checkWeeklyChallenge, 500);
</script>
</body>
</html>
