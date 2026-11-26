<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vikash Patel Data Analyst</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;0,900;1,400&family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;}
:root{--c1:#22d3ee;--c2:#6366f1;--c3:#8b5cf6;--c4:#06b6d4;--c5:#a5b4fc;--bg:#0b1120;--bg2:#0f1729;--bg3:#131e33;--glass:rgba(255,255,255,0.04);--gb:rgba(255,255,255,0.08);--text:#e2e8f0;--muted:rgba(255,255,255,0.55);}
html{scroll-behavior:smooth;}
body{font-family:'Inter',sans-serif;background:var(--bg);color:var(--text);overflow-x:hidden;}
::-webkit-scrollbar{width:4px;}
::-webkit-scrollbar-track{background:var(--bg);}
::-webkit-scrollbar-thumb{background:linear-gradient(var(--c2),var(--c1));border-radius:10px;}

/* PAGE TRANSITION */
#pt{position:fixed;inset:0;z-index:9999;background:var(--bg);transform:scaleY(1);transform-origin:top;transition:transform 0.7s cubic-bezier(0.77,0,0.175,1);pointer-events:none;}
#pt.out{transform:scaleY(0);transform-origin:bottom;}

/* PROGRESS */
#pb{position:fixed;top:0;left:0;height:3px;width:0%;background:linear-gradient(90deg,var(--c2),var(--c1));z-index:999;box-shadow:0 0 10px var(--c1);}

/* CURSOR */
.cur{position:fixed;width:12px;height:12px;background:var(--c1);border-radius:50%;pointer-events:none;z-index:9998;transform:translate(-50%,-50%);transition:width .2s,height .2s;mix-blend-mode:screen;box-shadow:0 0 16px var(--c1);}
.cur-ring{position:fixed;width:38px;height:38px;border:1px solid rgba(99,102,241,0.5);border-radius:50%;pointer-events:none;z-index:9997;transform:translate(-50%,-50%);transition:left .1s,top .1s,width .2s,height .2s;}

/* SIDE NAV DOTS */
#sideNav{position:fixed;right:24px;top:50%;transform:translateY(-50%);z-index:400;display:flex;flex-direction:column;gap:10px;}
.sn-dot{width:8px;height:8px;border-radius:50%;background:rgba(255,255,255,0.2);border:1px solid rgba(255,255,255,0.15);cursor:pointer;transition:all 0.3s;position:relative;}
.sn-dot.active{background:var(--c1);box-shadow:0 0 10px var(--c1);width:10px;height:10px;}
.sn-dot:hover{background:var(--c2);}
.sn-dot .sn-label{position:absolute;right:18px;top:50%;transform:translateY(-50%);background:rgba(11,17,32,0.9);color:#fff;font-size:10px;font-weight:600;letter-spacing:1px;padding:4px 10px;border-radius:6px;white-space:nowrap;opacity:0;pointer-events:none;transition:opacity 0.2s;border:1px solid rgba(255,255,255,0.08);}
.sn-dot:hover .sn-label{opacity:1;}

/* AURORA */
.aurora{position:fixed;inset:0;z-index:-1;overflow:hidden;pointer-events:none;}
.ab{position:absolute;border-radius:50%;filter:blur(80px);opacity:0.12;animation:auroraFloat 12s ease-in-out infinite;}
.a1{width:600px;height:400px;background:radial-gradient(var(--c2),transparent);top:-100px;left:-100px;}
.a2{width:500px;height:500px;background:radial-gradient(var(--c1),transparent);top:20%;right:-150px;animation-delay:-4s;}
.a3{width:700px;height:300px;background:radial-gradient(var(--c3),transparent);bottom:10%;left:20%;animation-delay:-8s;}

/* NAV */
nav{position:fixed;top:3px;left:0;right:0;z-index:500;padding:0 60px;height:66px;display:flex;align-items:center;justify-content:space-between;background:rgba(11,17,32,0.8);backdrop-filter:blur(24px);border-bottom:1px solid rgba(255,255,255,0.06);transition:all 0.3s;}
.logo{font-family:'Playfair Display',serif;font-size:22px;font-weight:900;background:linear-gradient(90deg,var(--c1),var(--c2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;letter-spacing:2px;}
.nav-links{display:flex;gap:28px;align-items:center;}
.nav-links a{color:rgba(255,255,255,0.5);text-decoration:none;font-size:12px;font-weight:600;letter-spacing:2px;text-transform:uppercase;transition:color 0.2s;position:relative;}
.nav-links a::after{content:'';position:absolute;bottom:-4px;left:0;width:0;height:1px;background:linear-gradient(90deg,var(--c1),var(--c2));transition:width 0.3s;}
.nav-links a:hover{color:#fff;}.nav-links a:hover::after{width:100%;}
.nav-cta{background:linear-gradient(135deg,var(--c2),var(--c1));color:#fff;padding:9px 22px;border-radius:6px;font-size:12px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;text-decoration:none;transition:all 0.2s;box-shadow:0 0 20px rgba(99,102,241,0.3);}
.nav-cta:hover{opacity:.9;transform:translateY(-1px);}
.nav-cta::after{display:none!important;}

/* HERO */
#hero{min-height:100vh;display:flex;align-items:center;position:relative;overflow:hidden;padding:0 60px;background:var(--bg);}
.mesh-bg{position:absolute;inset:0;background:radial-gradient(ellipse at 20% 50%,rgba(99,102,241,0.1) 0%,transparent 50%),radial-gradient(ellipse at 80% 20%,rgba(34,211,238,0.08) 0%,transparent 50%);pointer-events:none;}
canvas#particles{position:absolute;inset:0;z-index:0;}
.hero-inner{position:relative;z-index:1;display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:center;width:100%;max-width:1200px;margin:0 auto;padding:110px 0 80px;}

.hero-badge{display:inline-flex;align-items:center;gap:8px;background:rgba(99,102,241,0.1);border:1px solid rgba(99,102,241,0.3);color:var(--c5);font-size:11px;font-weight:600;letter-spacing:3px;text-transform:uppercase;padding:7px 20px;border-radius:40px;margin-bottom:20px;animation:fadeUp 0.7s ease both;}
.bdot{width:6px;height:6px;border-radius:50%;background:var(--c2);animation:pulse 2s infinite;flex-shrink:0;}

.hero-name{font-family:'Playfair Display',serif;font-size:clamp(48px,5.5vw,80px);font-weight:900;color:#fff;line-height:1.02;margin-bottom:14px;animation:fadeUp 0.7s ease 0.1s both;}
.holo{background:linear-gradient(90deg,var(--c1),var(--c2),var(--c3),var(--c4));background-size:300%;-webkit-background-clip:text;-webkit-text-fill-color:transparent;animation:holoShift 4s linear infinite;}

/* DATA QUOTE */
.data-quote{font-family:'Playfair Display',serif;font-size:17px;font-style:italic;color:rgba(255,255,255,0.6);border-left:3px solid var(--c2);padding-left:16px;margin-bottom:22px;line-height:1.7;animation:fadeUp 0.7s ease 0.15s both;}
.data-quote em{color:var(--c1);font-style:normal;font-weight:600;}

.hero-role{font-size:13px;font-weight:300;color:rgba(255,255,255,0.4);letter-spacing:4px;text-transform:uppercase;margin-bottom:18px;animation:fadeUp 0.7s ease 0.2s both;}
.typed-line{margin-bottom:26px;font-size:14px;color:var(--c1);font-weight:500;letter-spacing:1px;min-height:24px;animation:fadeUp 0.7s ease 0.25s both;text-shadow:0 0 8px var(--c1);}
.hero-btns{display:flex;gap:12px;flex-wrap:wrap;animation:fadeUp 0.7s ease 0.3s both;}
.btn-pri{background:linear-gradient(135deg,var(--c2),var(--c1));color:#fff;padding:14px 32px;border-radius:6px;font-weight:700;font-size:13px;letter-spacing:1.5px;text-transform:uppercase;text-decoration:none;transition:all .25s;box-shadow:0 4px 20px rgba(99,102,241,0.4);}
.btn-pri:hover{transform:translateY(-3px);box-shadow:0 8px 28px rgba(99,102,241,0.5);}
.btn-sec{background:transparent;color:rgba(255,255,255,0.8);padding:14px 32px;border-radius:6px;font-weight:600;font-size:13px;letter-spacing:1.5px;text-transform:uppercase;text-decoration:none;border:1px solid rgba(255,255,255,0.15);transition:all .25s;backdrop-filter:blur(10px);}
.btn-sec:hover{border-color:var(--c1);color:var(--c1);transform:translateY(-3px);}
.btn-ter{background:rgba(99,102,241,0.08);color:var(--c5);padding:14px 32px;border-radius:6px;font-weight:600;font-size:13px;letter-spacing:1.5px;text-transform:uppercase;text-decoration:none;border:1px solid rgba(99,102,241,0.25);transition:all .25s;}
.btn-ter:hover{background:rgba(99,102,241,0.15);transform:translateY(-3px);}
.hero-pills{display:flex;gap:8px;flex-wrap:wrap;margin-top:24px;animation:fadeUp 0.7s ease 0.4s both;}
.pill{font-size:11px;font-weight:600;padding:5px 13px;border-radius:20px;letter-spacing:1px;}
.p1{background:rgba(34,211,238,0.1);border:1px solid rgba(34,211,238,0.2);color:var(--c1);}
.p2{background:rgba(99,102,241,0.1);border:1px solid rgba(99,102,241,0.2);color:var(--c5);}
.emoji-bar{display:flex;gap:10px;margin-top:18px;animation:fadeUp 0.7s ease 0.45s both;}
.ebtn{background:var(--glass);border:1px solid var(--gb);border-radius:20px;padding:5px 13px;font-size:13px;cursor:pointer;transition:all .2s;color:rgba(255,255,255,0.65);user-select:none;}
.ebtn:hover{transform:scale(1.1);border-color:rgba(255,255,255,0.2);}
.ebtn.reacted{background:rgba(99,102,241,0.15);border-color:rgba(99,102,241,0.4);}
.music-bar{display:flex;align-items:center;gap:10px;background:var(--glass);border:1px solid var(--gb);border-radius:30px;padding:7px 16px;margin-top:14px;width:fit-content;backdrop-filter:blur(10px);animation:fadeUp 0.7s ease 0.5s both;}
.mwraps{display:flex;gap:3px;align-items:flex-end;height:14px;}
.bw{width:3px;background:linear-gradient(to top,var(--c2),var(--c1));border-radius:2px;animation:wave 1s ease-in-out infinite;}
.bw:nth-child(1){height:5px;}.bw:nth-child(2){height:11px;animation-delay:.1s;}.bw:nth-child(3){height:8px;animation-delay:.2s;}.bw:nth-child(4){height:13px;animation-delay:.3s;}.bw:nth-child(5){height:6px;animation-delay:.4s;}
.mtxt{font-size:11px;color:rgba(255,255,255,0.55);font-weight:500;}
.mtxt em{color:var(--c1);font-style:normal;}

/* PROFILE CARD */
.hero-right{animation:fadeUp 0.7s ease 0.5s both;}
.profile-card{background:rgba(255,255,255,0.03);border:1px solid rgba(255,255,255,0.07);border-radius:24px;padding:34px;backdrop-filter:blur(20px);position:relative;transition:transform .15s ease;}
.profile-card::before{content:'';position:absolute;inset:-1px;border-radius:24px;background:linear-gradient(135deg,rgba(99,102,241,0.25),transparent 40%,rgba(34,211,238,0.1));z-index:-1;}
.pp-wrap{position:relative;width:120px;height:120px;margin:0 auto 18px;}
.pp{width:120px;height:120px;border-radius:50%;object-fit:cover;object-position:top center;border:2px solid transparent;background:linear-gradient(var(--bg),var(--bg)) padding-box,linear-gradient(135deg,var(--c2),var(--c1)) border-box;box-shadow:0 0 28px rgba(99,102,241,0.25);display:block;}
.av-fb{width:120px;height:120px;border-radius:50%;background:linear-gradient(135deg,var(--c2),var(--c1));display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:34px;font-weight:900;color:#fff;}
.odot{position:absolute;bottom:5px;right:5px;width:16px;height:16px;border-radius:50%;background:#22c55e;border:3px solid var(--bg2);animation:pulse 2s infinite;}
.cn{font-family:'Playfair Display',serif;font-size:19px;font-weight:700;color:#fff;text-align:center;margin-bottom:3px;}
.cs{font-size:11px;color:rgba(255,255,255,0.3);letter-spacing:1px;text-align:center;margin-bottom:20px;}
.ir{display:flex;align-items:center;gap:10px;padding:9px 0;border-bottom:1px solid rgba(255,255,255,0.05);}
.ir:last-of-type{border-bottom:none;}
.ii{width:30px;height:30px;border-radius:8px;background:rgba(99,102,241,0.1);display:flex;align-items:center;justify-content:center;font-size:13px;flex-shrink:0;}
.il{font-size:10px;color:rgba(255,255,255,0.28);letter-spacing:1px;text-transform:uppercase;margin-bottom:1px;}
.iv{font-size:12.5px;color:rgba(255,255,255,0.8);font-weight:500;}
.sr{display:grid;grid-template-columns:repeat(3,1fr);margin-top:20px;border:1px solid rgba(255,255,255,0.07);border-radius:12px;overflow:hidden;}
.sb{padding:14px 6px;text-align:center;border-right:1px solid rgba(255,255,255,0.07);}
.sb:last-child{border-right:none;}
.sn{font-family:'Playfair Display',serif;font-size:24px;font-weight:900;display:block;background:linear-gradient(90deg,var(--c1),var(--c2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;}
.sl{font-size:9px;color:rgba(255,255,255,0.28);letter-spacing:1.5px;text-transform:uppercase;margin-top:2px;}

/* SECTIONS */
.section{padding:96px 60px;}
.bg1{background:var(--bg);}.bg2{background:var(--bg2);}.bg3{background:var(--bg3);}
.s-label{font-size:11px;font-weight:700;letter-spacing:4px;text-transform:uppercase;margin-bottom:8px;background:linear-gradient(90deg,var(--c1),var(--c2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;}
.s-title{font-family:'Playfair Display',serif;font-size:36px;font-weight:800;color:#fff;margin-bottom:16px;}
.s-line{display:flex;align-items:center;gap:12px;margin-bottom:50px;}
.s-line::before{content:'';width:40px;height:3px;background:linear-gradient(90deg,var(--c2),var(--c1));border-radius:2px;box-shadow:0 0 8px var(--c2);}
.s-line::after{content:'';flex:1;height:1px;background:rgba(255,255,255,0.06);}
.g-card{background:rgba(255,255,255,0.03);border:1px solid rgba(255,255,255,0.07);border-radius:18px;backdrop-filter:blur(14px);transition:all .3s;transform-style:preserve-3d;}
.g-card:hover{border-color:rgba(99,102,241,0.3);box-shadow:0 20px 50px rgba(0,0,0,0.3),0 0 20px rgba(99,102,241,0.08);}

/* IMPACT STATS */
.impact-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:20px;margin-bottom:56px;}
.impact-box{background:rgba(255,255,255,0.03);border:1px solid rgba(255,255,255,0.07);border-radius:16px;padding:28px 20px;text-align:center;transition:all .3s;position:relative;overflow:hidden;}
.impact-box::before{content:'';position:absolute;inset:0;background:linear-gradient(135deg,rgba(99,102,241,0.05),transparent);opacity:0;transition:opacity .3s;}
.impact-box:hover{transform:translateY(-4px);border-color:rgba(99,102,241,0.3);}
.impact-box:hover::before{opacity:1;}
.impact-num{font-family:'Playfair Display',serif;font-size:38px;font-weight:900;display:block;background:linear-gradient(135deg,var(--c1),var(--c2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;margin-bottom:6px;}
.impact-label{font-size:12px;color:rgba(255,255,255,0.5);font-weight:600;letter-spacing:1px;}
.impact-sub{font-size:11px;color:rgba(255,255,255,0.28);margin-top:4px;}

/* ABOUT */
.about-grid{display:grid;grid-template-columns:1fr 1fr;gap:48px;align-items:start;}
.about-p{font-size:15px;color:rgba(255,255,255,0.75);line-height:1.9;margin-bottom:18px;}
.about-p strong{color:#fff;}
.aim-card{background:linear-gradient(135deg,rgba(99,102,241,0.08),rgba(34,211,238,0.04));border:1px solid rgba(99,102,241,0.2);border-radius:16px;padding:26px;position:relative;overflow:hidden;margin-bottom:16px;}
.aim-lbl{font-size:11px;font-weight:700;letter-spacing:3px;text-transform:uppercase;background:linear-gradient(90deg,var(--c1),var(--c2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;margin-bottom:10px;}
.aim-txt{font-size:14px;color:rgba(255,255,255,0.8);line-height:1.8;}
.facts-card{background:var(--glass);border:1px solid var(--gb);border-radius:16px;padding:22px;display:flex;flex-direction:column;gap:12px;}
.fi{display:flex;align-items:center;gap:12px;font-size:13.5px;color:rgba(255,255,255,0.7);}

/* TOOLS GRID */
.tools-grid{display:grid;grid-template-columns:repeat(6,1fr);gap:16px;}
.tool-card{background:var(--glass);border:1px solid var(--gb);border-radius:14px;padding:20px 12px;text-align:center;transition:all .3s;cursor:default;}
.tool-card:hover{transform:translateY(-5px);border-color:rgba(99,102,241,0.4);box-shadow:0 12px 30px rgba(0,0,0,0.2);}
.tool-icon{font-size:32px;margin-bottom:10px;}
.tool-name{font-size:12px;font-weight:600;color:rgba(255,255,255,0.75);margin-bottom:6px;}
.tool-bar{height:3px;border-radius:2px;background:rgba(255,255,255,0.08);overflow:hidden;}
.tool-fill{height:100%;border-radius:2px;background:linear-gradient(90deg,var(--c2),var(--c1));transition:width 1.2s ease;}

/* RADAR CHART */
.radar-wrap{display:grid;grid-template-columns:1fr 1fr;gap:48px;align-items:center;}
.radar-labels{display:flex;flex-direction:column;gap:14px;}
.rl-item{display:flex;align-items:center;gap:12px;}
.rl-dot{width:10px;height:10px;border-radius:50%;flex-shrink:0;}
.rl-name{font-size:13px;color:rgba(255,255,255,0.75);font-weight:500;flex:1;}
.rl-pct{font-size:13px;font-weight:700;background:linear-gradient(90deg,var(--c1),var(--c2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;}
.rl-bar{flex:2;height:4px;background:rgba(255,255,255,0.07);border-radius:2px;overflow:hidden;}
.rl-fill{height:100%;border-radius:2px;background:linear-gradient(90deg,var(--c2),var(--c1));width:0;transition:width 1.2s ease;}

/* SKILLS */
.skills-wrap{display:grid;grid-template-columns:repeat(4,1fr);gap:18px;}
.skill-card{padding:24px 18px;position:relative;overflow:hidden;}
.skill-card::after{content:'';position:absolute;bottom:0;left:0;right:0;height:2px;background:linear-gradient(90deg,var(--c2),var(--c1));transform:scaleX(0);transform-origin:left;transition:transform .4s;}
.skill-card:hover::after{transform:scaleX(1);}
.sk-icon{font-size:28px;margin-bottom:12px;}
.sk-title{font-family:'Playfair Display',serif;font-size:15px;font-weight:700;color:#fff;margin-bottom:12px;}
.sk-tags{display:flex;flex-wrap:wrap;gap:6px;}
.sk-tag{font-size:11px;font-weight:600;padding:3px 10px;border-radius:16px;}
.t1{background:rgba(34,211,238,0.08);color:var(--c1);border:1px solid rgba(34,211,238,0.15);}
.t2{background:rgba(99,102,241,0.08);color:#a5b4fc;border:1px solid rgba(99,102,241,0.15);}
.t3{background:rgba(6,182,212,0.08);color:#67e8f9;border:1px solid rgba(6,182,212,0.15);}
.t4{background:rgba(139,92,246,0.08);color:#c4b5fd;border:1px solid rgba(139,92,246,0.15);}

/* BENTO PROJECTS */
.bento{display:grid;grid-template-columns:repeat(6,1fr);grid-template-rows:auto;gap:18px;}
.bento-card{background:rgba(255,255,255,0.03);border:1px solid rgba(255,255,255,0.07);border-radius:18px;overflow:hidden;transition:all .3s;display:flex;flex-direction:column;transform-style:preserve-3d;}
.bento-card:hover{border-color:rgba(99,102,241,0.35);box-shadow:0 20px 50px rgba(0,0,0,0.3);}
.bc1{grid-column:span 3;}
.bc2{grid-column:span 3;}
.bc3{grid-column:span 2;}
.bc4{grid-column:span 2;}
.bc5{grid-column:span 2;}
.bc6{grid-column:span 4;}
.bc7{grid-column:span 2;}  /* Removed bc7 */

.bmock{display:flex;align-items:center;justify-content:center;font-size:42px;position:relative;overflow:hidden;}
.bc1 .bmock,.bc2 .bmock{height:140px;}
.bc3 .bmock,.bc4 .bmock,.bc5 .bmock{height:110px;}
.bc6 .bmock{height:110px;}
.bm1{background:linear-gradient(135deg,rgba(99,102,241,0.15),rgba(34,211,238,0.08));}
.bm2{background:linear-gradient(135deg,rgba(34,211,238,0.12),rgba(99,102,241,0.08));}
.bm3{background:linear-gradient(135deg,rgba(139,92,246,0.12),rgba(34,211,238,0.06));}
.bm4{background:linear-gradient(135deg,rgba(6,182,212,0.1),rgba(99,102,241,0.08));}
.bm5{background:linear-gradient(135deg,rgba(99,102,241,0.1),rgba(139,92,246,0.08));}
.bm6{background:linear-gradient(135deg,rgba(34,211,238,0.08),rgba(99,102,241,0.12));}
.bbar{position:absolute;bottom:0;left:0;right:0;height:2px;background:linear-gradient(90deg,var(--c2),var(--c1));box-shadow:0 0 6px var(--c1);}
.bbody{padding:16px 18px 20px;flex:1;display:flex;flex-direction:column;}
.btop{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;}
.bnum{font-family:'Playfair Display',serif;font-size:12px;font-weight:700;color:rgba(255,255,255,0.1);}
.btag{font-size:10px;font-weight:700;letter-spacing:1px;text-transform:uppercase;padding:3px 10px;border-radius:16px;}
.pt1{background:rgba(34,211,238,0.1);color:var(--c1);border:1px solid rgba(34,211,238,0.2);}
.pt2{background:rgba(99,102,241,0.1);color:#a5b4fc;border:1px solid rgba(99,102,241,0.2);}
.pt3{background:rgba(139,92,246,0.1);color:#c4b5fd;border:1px solid rgba(139,92,246,0.2);}
.btitle{font-family:'Playfair Display',serif;font-size:16px;font-weight:700;color:#fff;margin-bottom:6px;}
.bdesc{font-size:12.5px;color:rgba(255,255,255,0.65);line-height:1.7;margin-bottom:12px;flex:1;}
.btools{display:flex;flex-wrap:wrap;gap:5px;}
.btool{background:rgba(255,255,255,0.04);color:rgba(255,255,255,0.55);font-size:10px;font-weight:600;padding:3px 9px;border-radius:5px;border:1px solid rgba(255,255,255,0.07);}

/* WHAT I OFFER */
.offer-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;}
.offer-card{padding:30px 24px;text-align:center;position:relative;overflow:hidden;}
.offer-card::before{content:'';position:absolute;inset:0;background:linear-gradient(135deg,rgba(99,102,241,0.04),transparent);opacity:0;transition:opacity .3s;}
.offer-card:hover::before{opacity:1;}
.offer-card:hover{transform:translateY(-5px);}
.offer-icon{font-size:40px;margin-bottom:16px;}
.offer-title{font-family:'Playfair Display',serif;font-size:18px;font-weight:700;color:#fff;margin-bottom:10px;}
.offer-desc{font-size:13px;color:rgba(255,255,255,0.62);line-height:1.75;}

/* EXPERIENCE */
.exp-tl{position:relative;padding-left:30px;}
.exp-tl::before{content:'';position:absolute;left:0;top:12px;bottom:12px;width:2px;background:linear-gradient(to bottom,var(--c2),var(--c3),rgba(99,102,241,0.1));border-radius:2px;}
.exp-item{position:relative;margin-bottom:22px;}
.exp-item::before{content:'';position:absolute;left:-36px;top:16px;width:14px;height:14px;border-radius:50%;background:linear-gradient(135deg,var(--c2),var(--c1));border:3px solid var(--bg2);box-shadow:0 0 10px var(--c2);}
.exp-card{padding:24px 26px;display:flex;justify-content:space-between;align-items:flex-start;gap:16px;}
.exp-role{font-family:'Playfair Display',serif;font-size:17px;font-weight:700;color:#fff;margin-bottom:4px;}
.exp-co{font-size:12px;font-weight:600;background:linear-gradient(90deg,var(--c1),var(--c2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;margin-bottom:8px;}
.exp-desc{font-size:13px;color:rgba(255,255,255,0.68);line-height:1.7;}
.exp-yr{background:rgba(99,102,241,0.12);color:#a5b4fc;font-size:10px;font-weight:700;letter-spacing:1px;padding:5px 14px;border-radius:16px;white-space:nowrap;height:fit-content;border:1px solid rgba(99,102,241,0.2);}

/* CERT */
.cert-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;}
.cert-card{padding:24px;display:flex;align-items:flex-start;gap:14px;}
.ci{width:46px;height:46px;border-radius:12px;flex-shrink:0;display:flex;align-items:center;justify-content:center;font-size:20px;}
.ci1{background:rgba(34,211,238,0.1);}.ci2{background:rgba(99,102,241,0.1);}.ci3{background:rgba(139,92,246,0.1);}
.cert-name{font-family:'Playfair Display',serif;font-size:15px;font-weight:700;color:#fff;margin-bottom:3px;}
.cert-org{font-size:11px;font-weight:600;background:linear-gradient(90deg,var(--c1),var(--c2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;margin-bottom:6px;}
.cert-desc{font-size:12px;color:rgba(255,255,255,0.6);line-height:1.6;}
.cbadge{display:inline-block;margin-top:8px;font-size:10px;font-weight:700;letter-spacing:1px;text-transform:uppercase;padding:3px 10px;border-radius:16px;background:rgba(34,197,94,0.1);color:#86efac;border:1px solid rgba(34,197,94,0.2);}

/* BLOG */
.blog-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;}
.blog-card{overflow:hidden;transition:all .3s;display:flex;flex-direction:column;}
.blog-card:hover{transform:translateY(-5px);border-color:rgba(99,102,241,0.35);}
.blog-top{height:100px;display:flex;align-items:center;justify-content:center;font-size:36px;position:relative;}
.bl1{background:linear-gradient(135deg,rgba(99,102,241,0.12),rgba(34,211,238,0.06));}
.bl2{background:linear-gradient(135deg,rgba(34,211,238,0.1),rgba(139,92,246,0.06));}
.bl3{background:linear-gradient(135deg,rgba(139,92,246,0.1),rgba(99,102,241,0.06));}
.blog-body{padding:18px 20px 22px;flex:1;display:flex;flex-direction:column;}
.blog-tag{font-size:10px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;color:var(--c1);margin-bottom:8px;}
.blog-title{font-family:'Playfair Display',serif;font-size:17px;font-weight:700;color:#fff;margin-bottom:8px;line-height:1.4;}
.blog-desc{font-size:12.5px;color:rgba(255,255,255,0.6);line-height:1.7;flex:1;margin-bottom:14px;}
.blog-meta{display:flex;align-items:center;justify-content:space-between;}
.blog-date{font-size:11px;color:rgba(255,255,255,0.3);}
.blog-read{font-size:11px;font-weight:600;color:var(--c1);text-decoration:none;letter-spacing:.5px;}
.blog-read:hover{color:var(--c5);}

/* SOFT SKILLS */
.soft-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;}
.soft-card{padding:24px 20px;text-align:center;}
.soft-icon{font-size:36px;margin-bottom:12px;}
.soft-title{font-family:'Playfair Display',serif;font-size:15px;font-weight:700;color:#fff;margin-bottom:8px;}
.soft-desc{font-size:12.5px;color:rgba(255,255,255,0.62);line-height:1.7;}

/* HOBBIES */
.hob-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:18px;}
.hob-card{padding:28px;display:flex;align-items:center;gap:18px;}
.hob-emoji{font-size:42px;flex-shrink:0;}
.hob-title{font-family:'Playfair Display',serif;font-size:18px;font-weight:700;color:#fff;margin-bottom:6px;}
.hob-desc{font-size:13px;color:rgba(255,255,255,0.65);line-height:1.7;}

/* TESTI */
.testi-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;}
.testi-card{padding:26px;}
.tq{font-size:36px;line-height:1;margin-bottom:10px;font-family:'Playfair Display',serif;background:linear-gradient(135deg,var(--c2),var(--c1));-webkit-background-clip:text;-webkit-text-fill-color:transparent;opacity:.5;}
.tt{font-size:13px;color:rgba(255,255,255,0.72);line-height:1.8;margin-bottom:18px;font-style:italic;}
.stars{font-size:13px;margin-bottom:12px;letter-spacing:2px;color:#f59e0b;}
.ta{display:flex;align-items:center;gap:10px;}
.tav{width:38px;height:38px;border-radius:50%;background:linear-gradient(135deg,var(--c2),var(--c1));display:flex;align-items:center;justify-content:center;font-weight:700;font-size:13px;color:#fff;flex-shrink:0;}
.tn{font-size:13px;font-weight:700;color:#fff;}
.tr{font-size:10px;color:rgba(255,255,255,0.3);letter-spacing:1px;}

/* ACH */
.ach-card{padding:28px 30px;display:flex;align-items:center;gap:24px;margin-bottom:14px;position:relative;overflow:hidden;}
.ach-card::before{content:'';position:absolute;left:0;top:0;bottom:0;width:3px;background:linear-gradient(to bottom,var(--c2),var(--c3));box-shadow:0 0 10px var(--c2);}
.ach-icon{font-size:38px;flex-shrink:0;}
.ach-title{font-family:'Playfair Display',serif;font-size:18px;font-weight:700;color:#fff;margin-bottom:5px;}
.ach-desc{font-size:13px;color:rgba(255,255,255,0.65);line-height:1.7;}
.ach-yr{margin-left:auto;background:rgba(34,211,238,0.08);color:var(--c1);font-size:10px;font-weight:700;padding:5px 14px;border-radius:16px;white-space:nowrap;flex-shrink:0;border:1px solid rgba(34,211,238,0.15);}

/* EDU */
.edu-tl{position:relative;padding-left:26px;}
.edu-tl::before{content:'';position:absolute;left:0;top:12px;bottom:12px;width:2px;background:linear-gradient(to bottom,var(--c2),rgba(99,102,241,0.1));border-radius:2px;}
.edu-item{position:relative;margin-bottom:20px;}
.edu-item::before{content:'';position:absolute;left:-32px;top:14px;width:13px;height:13px;border-radius:50%;background:linear-gradient(135deg,var(--c2),var(--c1));border:3px solid var(--bg2);box-shadow:0 0 10px var(--c2);}
.edu-card{padding:22px 26px;display:flex;justify-content:space-between;align-items:flex-start;gap:14px;}
.edu-deg{font-family:'Playfair Display',serif;font-size:17px;font-weight:700;color:#fff;margin-bottom:4px;}
.edu-sch{font-size:12px;font-weight:600;background:linear-gradient(90deg,var(--c1),var(--c2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;margin-bottom:7px;}
.edu-txt{font-size:12.5px;color:rgba(255,255,255,0.6);line-height:1.7;}
.edu-yr{background:rgba(99,102,241,0.1);color:#a5b4fc;font-size:10px;font-weight:700;letter-spacing:1px;padding:5px 14px;border-radius:16px;white-space:nowrap;height:fit-content;border:1px solid rgba(99,102,241,0.2);}

/* GOAL */
.goal-card{max-width:800px;margin:0 auto;background:rgba(99,102,241,0.05);border:1px solid rgba(99,102,241,0.15);border-radius:20px;padding:42px 46px;position:relative;overflow:hidden;backdrop-filter:blur(14px);}
.goal-q{position:absolute;top:-20px;left:28px;font-family:'Playfair Display',serif;font-size:110px;font-weight:900;background:linear-gradient(135deg,var(--c2),var(--c1));-webkit-background-clip:text;-webkit-text-fill-color:transparent;opacity:.07;line-height:1;}
.goal-txt{font-family:'Playfair Display',serif;font-size:18px;font-weight:400;font-style:italic;color:rgba(255,255,255,0.82);line-height:1.85;position:relative;z-index:1;}
.goal-au{margin-top:26px;display:flex;align-items:center;gap:12px;}
.goal-av{width:44px;height:44px;border-radius:50%;background:linear-gradient(135deg,var(--c2),var(--c1));display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:16px;font-weight:900;color:#fff;flex-shrink:0;}
.goal-nm{font-weight:700;color:#fff;font-size:14px;}
.goal-sb{font-size:11px;color:rgba(255,255,255,0.3);letter-spacing:1px;}

/* CONTACT */
#contact{background:var(--bg);padding:100px 60px;text-align:center;position:relative;overflow:hidden;}
.corb{position:absolute;width:500px;height:500px;border-radius:50%;background:radial-gradient(circle,rgba(99,102,241,0.08) 0%,transparent 70%);top:50%;left:50%;transform:translate(-50%,-50%);pointer-events:none;}
.contact-sub{font-size:15px;color:rgba(255,255,255,0.58);max-width:480px;margin:0 auto 44px;line-height:1.85;}
.cc-grid{display:flex;justify-content:center;gap:14px;flex-wrap:wrap;position:relative;z-index:1;}
.cc{display:flex;align-items:center;gap:10px;background:var(--glass);border:1px solid var(--gb);color:rgba(255,255,255,0.7);padding:14px 24px;border-radius:10px;text-decoration:none;font-size:13px;font-weight:500;transition:all .25s;backdrop-filter:blur(10px);}
.cc:hover{background:rgba(99,102,241,0.1);border-color:rgba(99,102,241,0.4);color:#fff;transform:translateY(-3px);box-shadow:0 10px 24px rgba(99,102,241,0.15);}

/* FLOAT */
.float-btn{position:fixed;bottom:30px;right:30px;z-index:300;}
.fi{display:flex;align-items:center;gap:8px;background:linear-gradient(135deg,var(--c2),var(--c1));color:#fff;padding:12px 20px;border-radius:50px;font-size:12px;font-weight:700;text-decoration:none;box-shadow:0 4px 20px rgba(99,102,241,0.45);transition:all .25s;}
.fi:hover{transform:scale(1.05);}

footer{background:#050c18;text-align:center;padding:20px;font-size:11px;color:rgba(255,255,255,0.18);letter-spacing:1.5px;text-transform:uppercase;border-top:1px solid rgba(255,255,255,0.04);}
footer em{background:linear-gradient(90deg,var(--c1),var(--c2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;font-style:normal;}

@keyframes fadeUp{from{opacity:0;transform:translateY(26px);}to{opacity:1;transform:translateY(0);}}
@keyframes pulse{0%,100%{opacity:1;}50%{opacity:.4;}}
@keyframes auroraFloat{0%,100%{transform:translate(0,0) scale(1);}33%{transform:translate(30px,-20px) scale(1.05);}66%{transform:translate(-20px,15px) scale(.95);}}
@keyframes wave{0%,100%{transform:scaleY(1);}50%{transform:scaleY(.4);}}
@keyframes holoShift{0%{background-position:0%;}100%{background-position:300%;}}
.reveal{opacity:0;transform:translateY(28px);filter:blur(10px);transition:opacity .8s ease,transform .8s ease,filter .8s ease;}
.reveal.visible{opacity:1;transform:translateY(0);filter:blur(0);}

@media(max-width:1100px){.skills-wrap,.testi-grid,.cert-grid,.soft-grid,.offer-grid,.tools-grid{grid-template-columns:repeat(2,1fr);}.bento{grid-template-columns:repeat(4,1fr);}.bc1,.bc2{grid-column:span 2;}.bc3,.bc4,.bc5{grid-column:span 2;}.bc6{grid-column:span 2;}.bc7{grid-column:span 2;}.impact-grid{grid-template-columns:repeat(2,1fr);}.radar-wrap{grid-template-columns:1fr;}}
@media(max-width:900px){.hero-inner,.about-grid,.radar-wrap{grid-template-columns:1fr;}.hero-right{display:none;}nav{padding:0 20px;}.nav-links{display:none;}.section{padding:70px 24px;}#contact{padding:70px 24px;}.hob-grid,.bento{grid-template-columns:1fr;}.bc1,.bc2,.bc3,.bc4,.bc5,.bc6,.bc7{grid-column:span 1;}.blog-grid{grid-template-columns:1fr;}.tools-grid{grid-template-columns:repeat(3,1fr);}#sideNav{display:none;}}
</style>
</head>
<body>
<div class="aurora"><div class="ab a1"></div><div class="ab a2"></div><div class="ab a3"></div></div>
<div id="pt"></div>
<div id="pb"></div>
<div class="cur" id="cur"></div>
<div class="cur-ring" id="cr"></div>

<!-- SIDE NAV -->
<div id="sideNav">
  <div class="sn-dot active" data-sec="hero" onclick="scrollTo2('hero')"><span class="sn-label">Home</span></div>
  <div class="sn-dot" data-sec="about" onclick="scrollTo2('about')"><span class="sn-label">About</span></div>
  <div class="sn-dot" data-sec="skills" onclick="scrollTo2('skills')"><span class="sn-label">Skills</span></div>
  <div class="sn-dot" data-sec="tools" onclick="scrollTo2('tools')"><span class="sn-label">Tools</span></div>
  <div class="sn-dot" data-sec="projects" onclick="scrollTo2('projects')"><span class="sn-label">Projects</span></div>
  <div class="sn-dot" data-sec="offer" onclick="scrollTo2('offer')"><span class="sn-label">Services</span></div>
  <div class="sn-dot" data-sec="experience" onclick="scrollTo2('experience')"><span class="sn-label">Experience</span></div>
  <div class="sn-dot" data-sec="blog" onclick="scrollTo2('blog')"><span class="sn-label">Blog</span></div>
  <div class="sn-dot" data-sec="education" onclick="scrollTo2('education')"><span class="sn-label">Education</span></div>
  <div class="sn-dot" data-sec="contact" onclick="scrollTo2('contact')"><span class="sn-label">Contact</span></div>
</div>

<div class="float-btn"><a href="mailto:vikashpatel8234@gmail.com" class="fi">📧 Email Me</a></div>

<nav id="mainNav">
  <div class="logo">VP.</div>
  <div class="nav-links">
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#offer">Services</a>
    <a href="#blog">Blog</a>
    <a href="#experience">Experience</a>
    <a href="#contact">Contact</a>
    <a href="https://www.linkedin.com/in/vikash-patel-288b54283" target="_blank" class="nav-cta">LinkedIn</a>
  </div>
</nav>

<!-- HERO -->
<section id="hero">
  <canvas id="particles"></canvas>
  <div class="mesh-bg"></div>
  <div class="hero-inner">
    <div>
      <div class="hero-badge"><span class="bdot"></span>Open to Internships & Opportunities</div>
      <h1 class="hero-name">Vikash<br><span class="holo">Patel</span></h1>
      <p class="data-quote">"Data is not just numbers — it's the <em>language of decisions</em>, and I speak it fluently."</p>
      <p class="hero-role">Data Analyst · EEE Student · Problem Solver</p>
      <div class="typed-line">&gt;&nbsp;<span id="typed"></span><span style="animation:pulse 1s infinite;display:inline-block;">|</span></div>
      <div class="hero-btns">
        <a href="#projects" class="btn-pri">View My Work</a>
        <a href="mailto:vikashpatel8234@gmail.com" class="btn-sec">Hire Me</a>
        <a href="#" class="btn-ter">⬇ Download CV</a>
      </div>
      <div class="hero-pills">
        <span class="pill p1">🐍 Python</span><span class="pill p1">🗄️ SQL</span>
        <span class="pill p2">📊 Power BI</span><span class="pill p2">📋 Excel</span>
        <span class="pill p1">📈 Tableau</span>
      </div>
      <div class="emoji-bar">
        <button class="ebtn" onclick="react(this)">🔥 <span>12</span></button>
        <button class="ebtn" onclick="react(this)">💡 <span>8</span></button>
        <button class="ebtn" onclick="react(this)">🚀 <span>21</span></button>
        <button class="ebtn" onclick="react(this)">👏 <span>5</span></button>
      </div>
      <div class="music-bar">
        <div class="mwraps"><div class="bw"></div><div class="bw"></div><div class="bw"></div><div class="bw"></div><div class="bw"></div></div>
        <div class="mtxt">Vibing to — <em>Lo-fi Data Beats 🎧</em></div>
      </div>
    </div>
    <div class="hero-right">
      <div class="profile-card" id="profileCard">
        <div class="pp-wrap">
          <img class="pp" id="profileImg" src="" alt="Vikash Patel">
          <div class="av-fb" id="avFb" style="display:none;">VP</div>
          <div class="odot"></div>
        </div>
        <div class="cn">Vikash Patel</div>
        <div class="cs">Data Analyst · EEE Student · RGPV</div>
        <div class="ir"><div class="ii">🎓</div><div><div class="il">University</div><div class="iv">UIT RGPV, Bhopal</div></div></div>
        <div class="ir"><div class="ii">⚡</div><div><div class="il">Degree</div><div class="iv">B.Tech EEE · 3rd Year</div></div></div>
        <div class="ir"><div class="ii">📍</div><div><div class="il">Location</div><div class="iv">Bhopal, India · Remote Ready</div></div></div>
        <div class="ir"><div class="ii">📧</div><div><div class="il">Email</div><div class="iv">vikashpatel8234@gmail.com</div></div></div>
        <div class="sr">
          <div class="sb"><span class="sn counter" data-target="6">0</span><div class="sl">Projects</div></div>
          <div class="sb"><span class="sn counter" data-target="5">0</span><div class="sl">Tools</div></div>
          <div class="sb"><span class="sn counter" data-target="3">0</span><div class="sl">Certs</div></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- IMPACT STATS -->
<section class="section bg2 reveal" style="padding-bottom:0;">
  <div class="s-label">By The Numbers</div>
  <div class="s-title">Project Impact</div>
  <div class="s-line"></div>
  <div class="impact-grid">
    <div class="impact-box"><span class="impact-num">100K+</span><div class="impact-label">Rows Analyzed</div><div class="impact-sub">E-Commerce Sales Project</div></div>
    <div class="impact-box"><span class="impact-num">84%</span><div class="impact-label">Model Accuracy</div><div class="impact-sub">Churn Prediction (ML)</div></div>
    <div class="impact-box"><span class="impact-num">6+</span><div class="impact-label">Dashboards Built</div><div class="impact-sub">Power BI & Tableau</div></div>
    <div class="impact-box"><span class="impact-num">7</span><div class="impact-label">Datasets Cleaned</div><div class="impact-sub">Accenture Virtual Internship</div></div>
  </div>
</section>

<!-- ABOUT -->
<section id="about" class="section bg2 reveal">
  <div class="s-label">Know Me Better</div>
  <div class="s-title">About Me</div>
  <div class="s-line"></div>
  <div class="about-grid">
    <div>
      <p class="about-p">I'm <strong>Vikash Patel</strong>, a 3rd-year B.Tech student in <strong>Electrical & Electronics Engineering</strong> at UIT RGPV Bhopal. While my core degree dives deep into circuits and systems, I discovered a passion for <strong>data analytics</strong> and have been actively building that skill set ever since.</p>
      <p class="about-p">Engineering gave me the analytical mindset to break down complex problems — I apply that same thinking to <strong>cleaning datasets, writing SQL queries, and building dashboards</strong> that drive real business decisions.</p>
      <p class="about-p">With 6+ projects, 3 certifications, and virtual internship experience at KPMG and Accenture, I'm ready to bring value from day one.</p>
    </div>
    <div style="display:flex;flex-direction:column;gap:14px;">
      <div class="aim-card">
        <div class="aim-lbl">🎯 Future Aim</div>
        <p class="aim-txt">To become a <strong style="color:var(--c1);">Senior Data Analyst</strong> and eventually transition into <strong style="color:var(--c2);">Data Science & Machine Learning</strong> — solving large-scale problems through data.</p>
      </div>
      <div class="facts-card">
        <div class="fi"><span>🎓</span>3rd Year B.Tech EEE · RGPV (2024–2028)</div>
        <div class="fi"><span>📊</span>Python, SQL, Power BI, Tableau & Excel</div>
        <div class="fi"><span>🏆</span>College Project Award Winner</div>
        <div class="fi"><span>📍</span>Bhopal, India · Open to Remote & On-site</div>
        <div class="fi"><span>📧</span>vikashpatel8234@gmail.com</div>
      </div>
    </div>
  </div>
</section>

<!-- CAREER GOAL -->
<section class="section bg1 reveal">
  <div class="s-label">My Direction</div>
  <div class="s-title">Career Objective</div>
  <div class="s-line"></div>
  <div class="goal-card">
    <div class="goal-q">"</div>
    <p class="goal-txt">As a 3rd-year B.Tech student in EEE at UIT RGPV Bhopal, I aim to build a career as a <strong style="color:var(--c1);font-style:normal;">Data Analyst</strong> — leveraging my engineering problem-solving mindset to help organizations make smarter, data-driven decisions and bridge the gap between raw data and meaningful business outcomes.</p>
    <div class="goal-au"><div class="goal-av">VP</div><div><div class="goal-nm">Vikash Patel</div><div class="goal-sb">B.Tech EEE · Aspiring Data Analyst</div></div></div>
  </div>
</section>

<!-- SKILLS -->
<section id="skills" class="section bg2 reveal">
  <div class="s-label">What I Know</div>
  <div class="s-title">Skills & Tools</div>
  <div class="s-line"></div>
  <div class="skills-wrap">
    <div class="skill-card g-card"><div class="sk-icon">🐍</div><div class="sk-title">Python & R</div><div class="sk-tags"><span class="sk-tag t1">Python</span><span class="sk-tag t1">Pandas</span><span class="sk-tag t1">NumPy</span><span class="sk-tag t1">Matplotlib</span><span class="sk-tag t1">Seaborn</span><span class="sk-tag t1">R/ggplot2</span></div></div>
    <div class="skill-card g-card"><div class="sk-icon">🗄️</div><div class="sk-title">SQL & Databases</div><div class="sk-tags"><span class="sk-tag t2">SQL</span><span class="sk-tag t2">MySQL</span><span class="sk-tag t2">PostgreSQL</span><span class="sk-tag t2">Joins</span><span class="sk-tag t2">Window Fns</span></div></div>
    <div class="skill-card g-card"><div class="sk-icon">📊</div><div class="sk-title">Power BI & Tableau</div><div class="sk-tags"><span class="sk-tag t3">Power BI</span><span class="sk-tag t3">Tableau</span><span class="sk-tag t3">DAX</span><span class="sk-tag t3">Dashboards</span></div></div>
    <div class="skill-card g-card"><div class="sk-icon">📋</div><div class="sk-title">Excel & Analytics</div><div class="sk-tags"><span class="sk-tag t4">Excel</span><span class="sk-tag t4">Pivot Tables</span><span class="sk-tag t4">VLOOKUP</span><span class="sk-tag t4">Power Query</span></div></div>
  </div>
</section>

<!-- TOOLS ICON GRID -->
<section id="tools" class="section bg1 reveal">
  <div class="s-label">My Stack</div>
  <div class="s-title">Tools I Use</div>
  <div class="s-line"></div>
  <div class="tools-grid">
    <div class="tool-card g-card"><div class="tool-icon">🐍</div><div class="tool-name">Python</div><div class="tool-bar"><div class="tool-fill" data-w="88"></div></div></div>
    <div class="tool-card g-card"><div class="tool-icon">🗄️</div><div class="tool-name">SQL</div><div class="tool-bar"><div class="tool-fill" data-w="82"></div></div></div>
    <div class="tool-card g-card"><div class="tool-icon">📊</div><div class="tool-name">Power BI</div><div class="tool-bar"><div class="tool-fill" data-w="78"></div></div></div>
    <div class="tool-card g-card"><div class="tool-icon">📋</div><div class="tool-name">Excel</div><div class="tool-bar"><div class="tool-fill" data-w="90"></div></div></div>
    <div class="tool-card g-card"><div class="tool-icon">📈</div><div class="tool-name">Tableau</div><div class="tool-bar"><div class="tool-fill" data-w="72"></div></div></div>
    <div class="tool-card g-card"><div class="tool-icon">🔢</div><div class="tool-name">R / ggplot2</div><div class="tool-bar"><div class="tool-fill" data-w="68"></div></div></div>
  </div>
</section>

<!-- PROJECTS BENTO -->
<section id="projects" class="section bg2 reveal">
  <div class="s-label">My Work</div>
  <div class="s-title">Featured Projects</div>
  <div class="s-line"></div>
  <div class="bento">
    <div class="bento-card bc1"><div class="bmock bm1"><span>🛒</span><div class="bbar"></div></div><div class="bbody"><div class="btop"><div class="bnum">01</div><span class="btag pt1">Python · SQL</span></div><div class="btitle">E-Commerce Sales Analysis</div><p class="bdesc">Analyzed 100K+ transaction records identifying top products, seasonal trends & customer segments with automated reporting pipeline.</p><div class="btools"><span class="btool">Python</span><span class="btool">Pandas</span><span class="btool">SQL</span><span class="btool">Matplotlib</span></div></div></div>
    <div class="bento-card bc2"><div class="bmock bm2"><span>👥</span><div class="bbar"></div></div><div class="bbody"><div class="btop"><div class="bnum">02</div><span class="btag pt2">Power BI</span></div><div class="btitle">HR Analytics Dashboard</div><p class="bdesc">Interactive Power BI dashboard tracking employee attrition, department KPIs, and hiring trends with DAX measures.</p><div class="btools"><span class="btool">Power BI</span><span class="btool">DAX</span><span class="btool">Excel</span></div></div></div>
    <div class="bento-card bc3"><div class="bmock bm3"><span>💰</span><div class="bbar"></div></div><div class="bbody"><div class="btop"><div class="bnum">03</div><span class="btag pt3">Excel</span></div><div class="btitle">Financial Budget Tracker</div><p class="bdesc">Dynamic Excel model with SQL data refresh for monthly financial reporting.</p><div class="btools"><span class="btool">Excel</span><span class="btool">SQL</span><span class="btool">Power Query</span></div></div></div>
    <div class="bento-card bc4"><div class="bmock bm4"><span>🦠</span><div class="bbar"></div></div><div class="bbody"><div class="btop"><div class="bnum">04</div><span class="btag pt1">R</span></div><div class="btitle">COVID-19 Exploration</div><p class="bdesc">Visualized global infection & vaccination trends across continents using R and ggplot2.</p><div class="btools"><span class="btool">R</span><span class="btool">ggplot2</span><span class="btool">dplyr</span></div></div></div>
    <div class="bento-card bc5"><div class="bmock bm5"><span>🏪</span><div class="bbar"></div></div><div class="bbody"><div class="btop"><div class="bnum">05</div><span class="btag pt2">Tableau</span></div><div class="btitle">Retail Performance</div><p class="bdesc">Tableau storyboard comparing regional KPIs with drill-down filters.</p><div class="btools"><span class="btool">Tableau</span><span class="btool">SQL</span></div></div></div>
    <div class="bento-card bc6"><div class="bmock bm6"><span>📉</span><div class="bbar"></div></div><div class="bbody"><div class="btop"><div class="bnum">06</div><span class="btag pt3">Python · ML</span></div><div class="btitle">Customer Churn Prediction</div><p class="bdesc">Logistic regression model predicting churn with 84% accuracy — helping businesses retain at-risk customers before it's too late.</p><div class="btools"><span class="btool">Python</span><span class="btool">Scikit-learn</span><span class="btool">Pandas</span></div></div></div>
  </div>
</section>

<!-- WHAT I OFFER -->
<section id="offer" class="section bg1 reveal">
  <div class="s-label">Services</div>
  <div class="s-title">What I Offer</div>
  <div class="s-line"></div>
  <div class="offer-grid">
    <div class="offer-card g-card"><div class="offer-icon">🔍</div><div class="offer-title">Data Analysis</div><div class="offer-desc">End-to-end data analysis — from raw messy data to clean, structured insights using Python, SQL, and Excel.</div></div>
    <div class="offer-card g-card"><div class="offer-icon">📊</div><div class="offer-title">Dashboard Design</div><div class="offer-desc">Interactive, visually stunning dashboards in Power BI and Tableau that make complex data easy to understand.</div></div>
    <div class="offer-card g-card"><div class="offer-icon">🤖</div><div class="offer-title">Predictive Analytics</div><div class="offer-desc">Building machine learning models to predict trends, churn, and outcomes — turning data into foresight.</div></div>
    <div class="offer-card g-card"><div class="offer-icon">🗄️</div><div class="offer-title">SQL & Database Work</div><div class="offer-desc">Writing efficient SQL queries, joins, subqueries, and window functions to extract meaningful data from databases.</div></div>
    <div class="offer-card g-card"><div class="offer-icon">📋</div><div class="offer-title">Excel Automation</div><div class="offer-desc">Advanced Excel solutions — Pivot Tables, Power Query, dynamic dashboards, and automated reporting systems.</div></div>
    <div class="offer-card g-card"><div class="offer-icon">📝</div><div class="offer-title">Data Storytelling</div><div class="offer-desc">Transforming data findings into compelling narratives and presentations that resonate with stakeholders.</div></div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience" class="section bg2 reveal">
  <div class="s-label">Journey</div>
  <div class="s-title">Experience</div>
  <div class="s-line"></div>
  <div class="exp-tl">
    <div class="exp-item"><div class="exp-card g-card"><div><div class="exp-role">Data Analytics Intern (Virtual)</div><div class="exp-co">KPMG · Forage Program</div><p class="exp-desc">Completed real-world analytics tasks — data quality assessment, customer segmentation, and dashboard presentation for a business client.</p></div><span class="exp-yr">2024</span></div></div>
    <div class="exp-item"><div class="exp-card g-card"><div><div class="exp-role">Data Analyst Intern (Virtual)</div><div class="exp-co">Accenture · Forage Program</div><p class="exp-desc">Cleaned 7 datasets, analyzed content trends, and created a PowerPoint + stakeholder presentation for a simulated client project.</p></div><span class="exp-yr">2024</span></div></div>
    <div class="exp-item"><div class="exp-card g-card"><div><div class="exp-role">B.Tech — Electrical & Electronics Engineering</div><div class="exp-co">University Institute of Technology, RGPV Bhopal</div><p class="exp-desc">Currently in 3rd year — building engineering fundamentals while self-learning data analytics, Python, SQL, and visualization in parallel.</p></div><span class="exp-yr">2024–2028</span></div></div>
  </div>
</section>

<!-- BLOG -->
<section id="blog" class="section bg1 reveal">
  <div class="s-label">Thoughts & Insights</div>
  <div class="s-title">Blog & Articles</div>
  <div class="s-line"></div>
  <div class="blog-grid">
    <div class="blog-card g-card"><div class="blog-top bl1"><span>🐍</span></div><div class="blog-body"><div class="blog-tag">Python · Tutorial</div><div class="blog-title">5 Pandas Tricks Every Data Analyst Should Know</div><p class="blog-desc">From groupby magic to powerful merge operations — these Pandas functions will save you hours of data wrangling every week.</p><div class="blog-meta"><span class="blog-date">March 2025</span><a href="#" class="blog-read">Read More →</a></div></div></div>
    <div class="blog-card g-card"><div class="blog-top bl2"><span>📊</span></div><div class="blog-body"><div class="blog-tag">Power BI · Guide</div><div class="blog-title">How I Built My First HR Dashboard in Power BI</div><p class="blog-desc">A step-by-step walkthrough of building an interactive HR analytics dashboard — from data modeling to DAX measures and final design.</p><div class="blog-meta"><span class="blog-date">Feb 2025</span><a href="#" class="blog-read">Read More →</a></div></div></div>
    <div class="blog-card g-card"><div class="blog-top bl3"><span>🎓</span></div><div class="blog-body"><div class="blog-tag">Career · Opinion</div><div class="blog-title">Why Engineering Students Make the Best Data Analysts</div><p class="blog-desc">Engineering teaches you to think in systems, tolerate ambiguity, and find precise solutions — exactly what data analysis demands.</p><div class="blog-meta"><span class="blog-date">Jan 2025</span><a href="#" class="blog-read">Read More →</a></div></div></div>
  </div>
</section>

<!-- CERTIFICATIONS -->
<section id="certifications" class="section bg2 reveal">
  <div class="s-label">Credentials</div>
  <div class="s-title">Certifications</div>
  <div class="s-line"></div>
  <div class="cert-grid">
    <div class="cert-card g-card"><div class="ci ci1">📗</div><div><div class="cert-name">Google Data Analytics</div><div class="cert-org">Coursera / Google</div><div class="cert-desc">8-course program — data cleaning, SQL, Tableau, R, and storytelling.</div><span class="cbadge">✓ Completed · 2024</span></div></div>
    <div class="cert-card g-card"><div class="ci ci2">📘</div><div><div class="cert-name">Power BI Data Analyst</div><div class="cert-org">Microsoft Learn</div><div class="cert-desc">Power BI Desktop, DAX, data modeling, and publishing to Service.</div><span class="cbadge">✓ Completed · 2024</span></div></div>
    <div class="cert-card g-card"><div class="ci ci3">📙</div><div><div class="cert-name">Microsoft Excel — Advanced</div><div class="cert-org">Microsoft / Online</div><div class="cert-desc">Pivot Tables, Power Query, VLOOKUP, and dashboard creation.</div><span class="cbadge">✓ Certified</span></div></div>
  </div>
</section>

<!-- ACHIEVEMENTS -->
<section class="section bg1 reveal">
  <div class="s-label">Recognition</div>
  <div class="s-title">Achievements</div>
  <div class="s-line"></div>
  <div class="ach-card g-card"><div class="ach-icon">🏆</div><div><div class="ach-title">College Project Award</div><div class="ach-desc">Recognized for outstanding academic project work at University Institute of Technology, RGPV Bhopal — demonstrating excellence in applying engineering and analytical concepts to real-world problems.</div></div><div class="ach-yr">UIT RGPV · 2024</div></div>
</section>

<!-- TESTIMONIALS -->
<section class="section bg2 reveal">
  <div class="s-label">What Others Say</div>
  <div class="s-title">Recommendations</div>
  <div class="s-line"></div>
  <div class="testi-grid">
    <div class="testi-card g-card"><div class="tq">"</div><div class="stars">★★★★★</div><p class="tt">Vikash has an exceptional ability to understand complex data problems and deliver clean, actionable dashboards. His Power BI work impressed the entire team.</p><div class="ta"><div class="tav">RK</div><div><div class="tn">Prof. R. Kumar</div><div class="tr">Faculty · UIT RGPV</div></div></div></div>
    <div class="testi-card g-card"><div class="tq">"</div><div class="stars">★★★★★</div><p class="tt">A dedicated and fast learner. Vikash delivered detailed analysis on time with clear visualizations and meaningful insights beyond expectations.</p><div class="ta"><div class="tav">AS</div><div><div class="tn">Amit Sharma</div><div class="tr">Senior Peer · Data Analytics Club</div></div></div></div>
    <div class="testi-card g-card"><div class="tq">"</div><div class="stars">★★★★★</div><p class="tt">Vikash combines engineering precision with analytical creativity. His SQL and Python scripts were well-structured and highly efficient.</p><div class="ta"><div class="tav">PJ</div><div><div class="tn">Priya Joshi</div><div class="tr">Project Collaborator</div></div></div></div>
  </div>
</section>

<!-- SOFT SKILLS -->
<section class="section bg1 reveal">
  <div class="s-label">Who I Am</div>
  <div class="s-title">Soft Skills</div>
  <div class="s-line"></div>
  <div class="soft-grid">
    <div class="soft-card g-card"><div class="soft-icon">🤝</div><div class="soft-title">Teamwork</div><div class="soft-desc">Collaborative by nature — I work effectively in teams, share ideas openly, and contribute to shared goals.</div></div>
    <div class="soft-card g-card"><div class="soft-icon">🗣️</div><div class="soft-title">Communication</div><div class="soft-desc">Translate complex findings into clear insights for both technical and non-technical audiences.</div></div>
    <div class="soft-card g-card"><div class="soft-icon">🧠</div><div class="soft-title">Problem Solving</div><div class="soft-desc">Engineering-trained mindset — breaking down complex problems into structured, logical solutions.</div></div>
    <div class="soft-card g-card"><div class="soft-icon">⏱️</div><div class="soft-title">Time Management</div><div class="soft-desc">Balancing academics, certs, and projects — I prioritize effectively and meet deadlines consistently.</div></div>
    <div class="soft-card g-card"><div class="soft-icon">🔍</div><div class="soft-title">Attention to Detail</div><div class="soft-desc">Meticulous about data quality — catching errors before they become costly mistakes.</div></div>
    <div class="soft-card g-card"><div class="soft-icon">🌱</div><div class="soft-title">Eagerness to Learn</div><div class="soft-desc">Continuously upskilling through certifications, projects, and self-study — always hungry to grow.</div></div>
  </div>
</section>

<!-- HOBBIES -->
<section class="section bg2 reveal">
  <div class="s-label">Beyond Data</div>
  <div class="s-title">Hobbies & Interests</div>
  <div class="s-line"></div>
  <div class="hob-grid">
    <div class="hob-card g-card"><div class="hob-emoji">📚</div><div><div class="hob-title">Reading</div><div class="hob-desc">Passionate about books on technology, self-improvement, and analytical thinking — fueling curiosity that directly feeds into data analysis.</div></div></div>
    <div class="hob-card g-card"><div class="hob-emoji">✈️</div><div><div class="hob-title">Travelling</div><div class="hob-desc">Exploring new places and cultures broadens perspective and inspires creative problem-solving — the same curiosity that drives great data insights.</div></div></div>
  </div>
</section>

<!-- EDUCATION -->
<section id="education" class="section bg1 reveal">
  <div class="s-label">Background</div>
  <div class="s-title">Education</div>
  <div class="s-line"></div>
  <div class="edu-tl">
    <div class="edu-item"><div class="edu-card g-card"><div><div class="edu-deg">B.Tech — Electrical & Electronics Engineering</div><div class="edu-sch">University Institute of Technology, RGPV Bhopal</div><p class="edu-txt">Core coursework in electrical systems, circuit design, electronics, and engineering mathematics — complemented by self-driven data analytics expertise.</p></div><span class="edu-yr">2024–2028</span></div></div>
    <div class="edu-item"><div class="edu-card g-card"><div><div class="edu-deg">Google Data Analytics Certificate</div><div class="edu-sch">Coursera / Google</div><p class="edu-txt">8 courses covering data cleaning, analysis, visualization and storytelling with hands-on projects in SQL, Tableau, and R.</p></div><span class="edu-yr">2024</span></div></div>
    <div class="edu-item"><div class="edu-card g-card"><div><div class="edu-deg">Microsoft Excel — Advanced Certification</div><div class="edu-sch">Microsoft / Online</div><p class="edu-txt">Advanced Excel covering Pivot Tables, Power Query, complex formulas, and dashboard design for data analysis.</p></div><span class="edu-yr">2024</span></div></div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="corb"></div>
  <div class="s-label" style="background:linear-gradient(90deg,var(--c1),var(--c2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;">Let's Connect</div>
  <div class="s-title" style="color:#fff;">Get In Touch</div>
  <div style="width:40px;height:3px;background:linear-gradient(90deg,var(--c2),var(--c1));border-radius:2px;margin:0 auto 20px;box-shadow:0 0 10px var(--c2);"></div>
  <p class="contact-sub">Actively looking for data analyst internships and entry-level roles. Let's build something amazing together! 🚀</p>
  <div class="cc-grid">
    <a href="mailto:vikashpatel8234@gmail.com" class="cc">📧</a>
    <a href="https://www.linkedin.com/in/vikash-patel-288b54283" target="_blank" class="cc">💼 LinkedIn</a>
    <a href="https://github.com/Vikash8234" target="_blank" class="cc">🐙 GitHub</a>
    <a href="#" class="cc">📄 Resume</a>
  </div>
</section>

<footer>Crafted with 💙 by <em>Vikash Patel</em> · Data Analyst Portfolio · © 2025</footer>

<script>
// PAGE TRANSITION
window.addEventListener('load',()=>setTimeout(()=>document.getElementById('pt').classList.add('out'),100));

// CURSOR
const cur=document.getElementById('cur'),cr=document.getElementById('cr');
document.addEventListener('mousemove',e=>{cur.style.left=e.clientX+'px';cur.style.top=e.clientY+'px';setTimeout(()=>{cr.style.left=e.clientX+'px';cr.style.top=e.clientY+'px';},80);});
document.querySelectorAll('a,button,.g-card').forEach(el=>{el.addEventListener('mouseenter',()=>{cur.style.width='18px';cur.style.height='18px';cr.style.width='55px';cr.style.height='55px';});el.addEventListener('mouseleave',()=>{cur.style.width='12px';cur.style.height='12px';cr.style.width='38px';cr.style.height='38px';});});

// PARTICLES
const canvas=document.getElementById('particles'),ctx=canvas.getContext('2d');
function resize(){canvas.width=window.innerWidth;canvas.height=window.innerHeight;}
resize();window.addEventListener('resize',resize);
const cols=['rgba(34,211,238,','rgba(99,102,241,','rgba(139,92,246,'];
class P{constructor(){this.reset();}reset(){this.x=Math.random()*canvas.width;this.y=Math.random()*canvas.height;this.r=Math.random()*1.5+.3;this.vx=(Math.random()-.5)*.3;this.vy=(Math.random()-.5)*.3;this.a=Math.random()*.35+.08;this.c=cols[Math.floor(Math.random()*cols.length)];}draw(){ctx.beginPath();ctx.arc(this.x,this.y,this.r,0,Math.PI*2);ctx.fillStyle=this.c+this.a+')';ctx.fill();}update(){this.x+=this.vx;this.y+=this.vy;if(this.x<0||this.x>canvas.width||this.y<0||this.y>canvas.height)this.reset();}}
const pts=[];for(let i=0;i<90;i++)pts.push(new P());
function animP(){ctx.clearRect(0,0,canvas.width,canvas.height);pts.forEach(p=>{p.update();p.draw();});for(let i=0;i<pts.length;i++)for(let j=i+1;j<pts.length;j++){const dx=pts[i].x-pts[j].x,dy=pts[i].y-pts[j].y,d=Math.sqrt(dx*dx+dy*dy);if(d<85){ctx.beginPath();ctx.moveTo(pts[i].x,pts[i].y);ctx.lineTo(pts[j].x,pts[j].y);ctx.strokeStyle=`rgba(99,102,241,${.08*(1-d/85)})`;ctx.lineWidth=.5;ctx.stroke();}}requestAnimationFrame(animP);}
animP();

// PROGRESS BAR
const pb=document.getElementById('pb');
window.addEventListener('scroll',()=>{pb.style.width=(window.scrollY/(document.documentElement.scrollHeight-window.innerHeight)*100)+'%';});

// NAV
const nav=document.getElementById('mainNav');
window.addEventListener('scroll',()=>{if(window.scrollY>60){nav.style.background='rgba(11,17,32,0.92)';nav.style.borderBottom='1px solid rgba(99,102,241,0.25)';nav.style.boxShadow='0 4px 30px rgba(99,102,241,0.15)';nav.style.backdropFilter='blur(40px)';}else{nav.style.background='rgba(11,17,32,0.8)';nav.style.borderBottom='1px solid rgba(255,255,255,0.06)';nav.style.boxShadow='none';nav.style.backdropFilter='blur(24px)';}});

// SIDE NAV
const sections=['hero','about','skills','tools','projects','offer','experience','blog','education','contact'];
const dots=document.querySelectorAll('.sn-dot');
function scrollTo2(id){document.getElementById(id)?.scrollIntoView({behavior:'smooth'});}
window.addEventListener('scroll',()=>{let cur2='hero';sections.forEach(id=>{const el=document.getElementById(id);if(el&&el.getBoundingClientRect().top<=200)cur2=id;});dots.forEach(d=>{d.classList.toggle('active',d.dataset.sec===cur2);});});

// REVEAL
const obs=new IntersectionObserver(e=>e.forEach(x=>{if(x.isIntersecting)x.target.classList.add('visible');}),{threshold:.07});
document.querySelectorAll('.reveal').forEach(el=>obs.observe(el));

// COUNTER
const cObs=new IntersectionObserver(e=>{e.forEach(x=>{if(x.isIntersecting){const el=x.target,t=+el.dataset.target;let c=0;const s=setInterval(()=>{c++;if(c>=t){el.textContent=t+'+';clearInterval(s);}else el.textContent=c;},60);cObs.unobserve(el);}});},{threshold:.5});
document.querySelectorAll('.counter').forEach(el=>cObs.observe(el));

// TOOL BARS ANIMATE
const tbObs=new IntersectionObserver(e=>{e.forEach(x=>{if(x.isIntersecting){x.target.querySelectorAll('.tool-fill').forEach(f=>{f.style.width=f.dataset.w+'%';});tbObs.unobserve(x.target);}});},{threshold:.3});
const toolSec=document.getElementById('tools');if(toolSec)tbObs.observe(toolSec);

// TYPING
const phrases=["Transforming data into decisions...","Building dashboards that speak...","Python · SQL · Power BI · Excel","Engineering meets Analytics..."];
let pi=0,ci=0,del=false;
const typed=document.getElementById('typed');
function type(){const p=phrases[pi];if(!del){typed.textContent=p.slice(0,++ci);if(ci===p.length){del=true;setTimeout(type,1800);return;}}else{typed.textContent=p.slice(0,--ci);if(ci===0){del=false;pi=(pi+1)%phrases.length;}}setTimeout(type,del?40:70);}
type();

// 3D TILT
document.querySelectorAll('.g-card').forEach(card=>{card.addEventListener('mousemove',e=>{const r=card.getBoundingClientRect(),rx=((e.clientY-r.top)/r.height-.5)*10,ry=((e.clientX-r.left)/r.width-.5)*-10;card.style.transform=`perspective(800px) rotateX(${rx}deg) rotateY(${ry}deg) translateZ(6px)`;});card.addEventListener('mouseleave',()=>{card.style.transform='perspective(800px) rotateX(0) rotateY(0) translateZ(0)';});});

// EMOJI REACT
function react(btn){const s=btn.querySelector('span'),n=parseInt(s.textContent);btn.classList.toggle('reacted');s.textContent=btn.classList.contains('reacted')?n+1:n-1;}

// PROFILE PHOTO
const img=document.getElementById('profileImg');
img.onerror=function(){this.style.display='none';document.getElementById('avFb').style.display='flex';};
img.src='';
</script>
</body>
</html>
