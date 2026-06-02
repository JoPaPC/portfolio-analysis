[factor-portfolio-analysis-public.html](https://github.com/user-attachments/files/28529698/factor-portfolio-analysis-public.html)
<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Factor Portfolio Analysis — Public Edition</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;1,400&family=Space+Grotesk:wght@300;400;500;600&family=JetBrains+Mono:wght@300;400;500&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html[data-theme="light"]{color-scheme:light;
  --ink:#12110e;--ink2:#3b3930;--ink3:#7a7668;--ink4:#b0ac9f;
  --paper:#faf8f3;--paper2:#f2ede3;--paper3:#e8e2d5;
  --gold:#9a7124;--gold-l:#f5e7c0;
  --teal:#1a6a55;--teal-l:#d0ece4;--teal-ll:#eef7f4;--teal-m:#2d8a6a;
  --red:#852020;--red-l:#f5dada;
  --blue:#1a4a7a;--blue-l:#d5e5f5;
  --amber:#8a5010;--amber-l:#f5e0c0;
  --purple:#4a2080;--purple-l:#e8d5f5;
  --green:#2a6020;--green-l:#d5f0c5;
  --orange:#7a3000;--orange-l:#fde8d0;
  --rule:rgba(18,17,14,0.09);--rule2:rgba(18,17,14,0.18);
  --chart-tick:#7a7668;--chart-grid:rgba(18,17,14,0.07);
  --chart-tt-bg:#12110e;--chart-tt-title:#faf8f3;--chart-tt-body:#e8e2d5;
  --row-opt:#eaf5ef;--row-multi:#f7f4f0;--row-tdf:#fdf8ef;
  --row-rec-hi:#fde0c5;--row-warm-tint:#fef2e5;--row-green-tint:#f4f9f5;
  --row-amber-tint:#f5ebe0;--row-purple-tint:#f5f0f8;
  --accent-primary:#5a2400;--accent-strong:#a64200;--accent-intl:#c15e20;
  --text-link:#1a4a7a;
}
html[data-theme="dark"]{color-scheme:dark;
  --ink:#e8e2d5;--ink2:#c4bdb0;--ink3:#8a8478;--ink4:#555048;
  --paper:#14120f;--paper2:#1d1a16;--paper3:#272320;
  --gold:#c89c30;--gold-l:#2a2010;
  --teal:#28a07a;--teal-l:#0d2820;--teal-ll:#0a1e18;--teal-m:#38c090;
  --red:#cc3838;--red-l:#280e0e;
  --blue:#3878cc;--blue-l:#0d1828;
  --amber:#c88020;--amber-l:#251808;
  --purple:#7848cc;--purple-l:#1a0e30;
  --green:#50a838;--green-l:#0e2208;
  --orange:#c05818;--orange-l:#231208;
  --rule:rgba(232,226,213,0.08);--rule2:rgba(232,226,213,0.15);
  --chart-tick:#8a8478;--chart-grid:rgba(232,226,213,0.10);
  --chart-tt-bg:#1d1a16;--chart-tt-title:#e8e2d5;--chart-tt-body:#c4bdb0;
  --row-opt:#0d2218;--row-multi:#1e1b18;--row-tdf:#1e1c14;
  --row-rec-hi:#1e1008;--row-warm-tint:#231508;--row-green-tint:#0e1e14;
  --row-amber-tint:#201508;--row-purple-tint:#1a0e28;
  --accent-primary:#e07030;--accent-strong:#d07030;--accent-intl:#e08040;
  --text-link:#5fa0e0;
}
/* Default to light if no attribute */
html:not([data-theme]){color-scheme:light;
  --ink:#12110e;--ink2:#3b3930;--ink3:#7a7668;--ink4:#b0ac9f;
  --paper:#faf8f3;--paper2:#f2ede3;--paper3:#e8e2d5;
  --gold:#9a7124;--gold-l:#f5e7c0;
  --teal:#1a6a55;--teal-l:#d0ece4;--teal-ll:#eef7f4;--teal-m:#2d8a6a;
  --red:#852020;--red-l:#f5dada;
  --blue:#1a4a7a;--blue-l:#d5e5f5;
  --amber:#8a5010;--amber-l:#f5e0c0;
  --purple:#4a2080;--purple-l:#e8d5f5;
  --green:#2a6020;--green-l:#d5f0c5;
  --orange:#7a3000;--orange-l:#fde8d0;
  --rule:rgba(18,17,14,0.09);--rule2:rgba(18,17,14,0.18);
  --chart-tick:#7a7668;--chart-grid:rgba(18,17,14,0.07);
  --chart-tt-bg:#12110e;--chart-tt-title:#faf8f3;--chart-tt-body:#e8e2d5;
}
html{font-size:14px;background:var(--paper)}
body{background:var(--paper);color:var(--ink);font-family:'Space Grotesk',sans-serif;line-height:1.55;padding:2.5rem 2.5rem 5rem}
.masthead{border-bottom:2.5px solid var(--ink);padding-bottom:1.1rem;margin-bottom:2rem}
.mast-top{display:flex;justify-content:space-between;align-items:flex-end;gap:1rem}
.kicker{font-family:'JetBrains Mono',monospace;font-size:.62rem;letter-spacing:.12em;color:var(--gold);text-transform:uppercase;margin-bottom:.35rem}
.mast-title{font-family:'Playfair Display',serif;font-size:2.1rem;line-height:1.05;letter-spacing:-.01em}
.mast-title em{font-style:italic;color:var(--teal)}
.mast-right{text-align:right;font-family:'JetBrains Mono',monospace;font-size:.62rem;color:var(--ink3);line-height:1.9}
.mast-tags{display:flex;gap:.38rem;margin-top:.6rem;flex-wrap:wrap}
.tag{font-family:'JetBrains Mono',monospace;font-size:.56rem;letter-spacing:.05em;text-transform:uppercase;padding:.16rem .48rem;border:1px solid currentColor;border-radius:2px}
.tg{color:var(--teal)}.ta{color:var(--amber)}.tk{color:var(--ink2)}.tp{color:var(--purple)}.tor{color:var(--orange)}.tgr{color:var(--green)}

.sh{display:flex;align-items:center;gap:.65rem;margin:2rem 0 .85rem}
.sn{font-family:'JetBrains Mono',monospace;font-size:.62rem;color:var(--ink3);letter-spacing:.1em;flex-shrink:0}
.st{font-family:'Playfair Display',serif;font-size:1.1rem;flex-shrink:0}
.sr{flex:1;height:1px;background:var(--rule2)}

.insight{border-left:3px solid var(--gold);padding:.65rem .9rem;background:var(--paper2);margin:.65rem 0;font-size:.76rem;color:var(--ink2);line-height:1.65}
.insight strong{color:var(--ink)}
.insight.teal{border-color:var(--teal);background:var(--teal-ll)}
.insight.amber{border-color:var(--amber);background:var(--amber-l)}
.insight.red{border-color:var(--red);background:var(--red-l)}
.insight.orange{border-color:var(--orange);background:var(--orange-l)}

.div{border:none;border-top:1px solid var(--rule);margin:.75rem 0}
.two{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
.two>*,.three>*{min-width:0}
.three{display:grid;grid-template-columns:1fr 1fr 1fr;gap:.85rem}
.s14grid{display:grid;grid-template-columns:1.5fr 1fr;gap:1.2rem;margin:1rem 0}

.pg{display:grid;grid-template-columns:repeat(5,1fr);gap:1px;background:var(--rule);border:1px solid var(--rule)}
.pc{background:var(--paper);padding:.7rem .85rem}
.pc .lbl{font-family:'JetBrains Mono',monospace;font-size:.58rem;letter-spacing:.07em;text-transform:uppercase;color:var(--ink3);margin-bottom:.18rem}
.pc .val{font-family:'Playfair Display',serif;font-size:1.4rem;color:var(--ink);line-height:1}
.pc .sub{font-size:.65rem;color:var(--ink3);margin-top:.16rem}
.pc.hl{background:var(--paper2)}
.vt{color:var(--teal)!important}.vr{color:var(--red)!important}.vg{color:var(--gold)!important}

/* HOLDINGS DIFF */
.hdiff{display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-bottom:1rem}
.hd-card{border:1px solid var(--rule2);background:var(--paper)}
.hd-card.orig{border-color:var(--ink4)}
.hd-card.opt{border-color:var(--teal);border-width:1.5px}
.hd-head{padding:.5rem .85rem;border-bottom:1px solid var(--rule2);display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:.25rem}
.hd-head.th-orig{background:var(--paper3)}.hd-head.th-opt{background:var(--teal)}
.hd-hl{font-family:'JetBrains Mono',monospace;font-size:.56rem;letter-spacing:.06em;text-transform:uppercase}
.hd-hl.dk{color:var(--ink3)}.hd-hl.wh{color:rgba(255,255,255,.75)}
.hd-name{font-size:.88rem;font-weight:500}
.hd-name.dk{color:var(--ink)}.hd-name.wh{color:white}
.hd-badge{font-family:'JetBrains Mono',monospace;font-size:.54rem;padding:.14rem .4rem;border-radius:2px}
.hd-badge.wh{border:1px solid rgba(255,255,255,.4);color:rgba(255,255,255,.9)}
.hd-badge.dk{border:1px solid var(--teal);color:var(--teal)}
.hg{padding:.42rem .85rem .2rem;border-bottom:1px solid var(--rule)}
.hg-lbl{font-family:'JetBrains Mono',monospace;font-size:.56rem;letter-spacing:.06em;text-transform:uppercase;color:var(--ink3);margin-bottom:.25rem}
.hr{display:flex;align-items:center;gap:3px;padding:.17rem 0;border-bottom:1px solid var(--rule)}
.hr:last-child{border-bottom:none}
.hr.changed{background:rgba(26,106,85,0.06)}
.hr.removed{background:rgba(133,32,32,0.05);opacity:.75}
.htick{font-family:'JetBrains Mono',monospace;font-size:.65rem;font-weight:500;color:var(--ink);min-width:32px}
.hname{font-size:.65rem;color:var(--ink2);flex:1;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.hbw{width:42px;height:5px;background:var(--paper3);border-radius:1px;overflow:hidden;flex-shrink:0}
.hpct{font-family:'JetBrains Mono',monospace;font-size:.60rem;color:var(--ink3);min-width:20px;text-align:right}
.her{font-family:'JetBrains Mono',monospace;font-size:.56rem;color:var(--ink4);min-width:28px;text-align:right}
.hmgr{font-size:.52rem;padding:1px 2px;border-radius:2px;flex-shrink:0;font-family:'JetBrains Mono',monospace}
.dfa{background:var(--blue-l);color:var(--blue)}.ava{background:var(--teal-l);color:var(--teal)}
.htag-new{font-family:'JetBrains Mono',monospace;font-size:.50rem;padding:1px 3px;border-radius:2px;background:var(--teal-l);color:var(--teal);flex-shrink:0}
.htag-rem{font-family:'JetBrains Mono',monospace;font-size:.50rem;padding:1px 3px;border-radius:2px;background:var(--red-l);color:var(--red);flex-shrink:0}
.htag-chg{font-family:'JetBrains Mono',monospace;font-size:.50rem;padding:1px 3px;border-radius:2px;background:var(--amber-l);color:var(--amber);flex-shrink:0}
.hd-foot{padding:.32rem .85rem;font-family:'JetBrains Mono',monospace;font-size:.58rem;color:var(--ink3);display:flex;justify-content:space-between;flex-wrap:wrap;gap:.2rem;background:var(--paper2);border-top:1px solid var(--rule)}

/* RETIREMENT CALCULATOR */
.rc-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:.75rem;margin:.65rem 0 1.2rem}
.rc-field{background:var(--paper2);border-left:2px solid var(--gold);padding:.5rem .7rem .55rem}
.rc-field.teal{border-left-color:var(--teal);background:var(--teal-ll)}
.rc-field.amber{border-left-color:var(--amber);background:var(--amber-l)}
.rc-field.red{border-left-color:var(--red);background:var(--red-l)}
.rc-field.blue{border-left-color:var(--blue);background:var(--blue-l)}
.rc-field .rc-lbl{font-family:'JetBrains Mono',monospace;font-size:.55rem;letter-spacing:.07em;text-transform:uppercase;color:var(--ink3);margin-bottom:.32rem;display:block}
.rc-field .rc-sub{font-family:'JetBrains Mono',monospace;font-size:.55rem;color:var(--ink3);margin-top:.22rem;line-height:1.4}
.rc-field input[type="number"], .rc-field input[type="text"], .rc-field select{
  width:100%;background:var(--paper);border:1px solid var(--rule2);color:var(--ink);
  font-family:'JetBrains Mono',monospace;font-size:.78rem;padding:.32rem .42rem;
  border-radius:0;outline:none;transition:border-color .15s,background .15s
}
.rc-field input[type="number"]:focus, .rc-field input[type="text"]:focus, .rc-field select:focus{
  border-color:var(--gold);background:var(--paper)
}
.rc-field input[type="checkbox"]{margin-right:.35rem;vertical-align:middle;accent-color:var(--teal)}
.rc-readonly{background:var(--paper3) !important;color:var(--ink2);cursor:not-allowed}
.rc-subtitle{font-family:'JetBrains Mono',monospace;font-size:.72rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin:1.6rem 0 .5rem;border-bottom:1px solid var(--rule);padding-bottom:.32rem}
.rc-subtitle .rc-st-tag{font-family:'JetBrains Mono',monospace;font-size:.55rem;color:var(--gold);text-transform:uppercase;letter-spacing:.08em;margin-left:.6rem;vertical-align:middle}
.rc-step-table, .rc-rate-table, .rc-acct-table{width:100%;border-collapse:collapse;font-size:.72rem;margin:.5rem 0 1rem}
.rc-step-table th, .rc-rate-table th, .rc-acct-table th{
  background:var(--paper3);font-family:'JetBrains Mono',monospace;font-size:.56rem;
  letter-spacing:.06em;text-transform:uppercase;color:var(--ink2);
  padding:.42rem .55rem;text-align:left;border-bottom:1.5px solid var(--ink2)
}
.rc-step-table td, .rc-rate-table td, .rc-acct-table td{
  padding:.32rem .5rem;border-bottom:1px solid var(--rule);vertical-align:middle
}
.rc-step-table input, .rc-rate-table input, .rc-acct-table input, .rc-acct-table select{
  width:100%;background:var(--paper);border:1px solid var(--rule);color:var(--ink);
  font-family:'JetBrains Mono',monospace;font-size:.7rem;padding:.22rem .32rem;
  border-radius:0;outline:none
}
.rc-step-table input:focus, .rc-rate-table input:focus, .rc-acct-table input:focus, .rc-acct-table select:focus{
  border-color:var(--gold)
}
.rc-btn{font-family:'JetBrains Mono',monospace;font-size:.62rem;letter-spacing:.06em;
  text-transform:uppercase;padding:.4rem .85rem;background:var(--paper2);
  border:1px solid var(--ink2);color:var(--ink);cursor:pointer;
  transition:background .15s,color .15s;border-radius:0;margin-right:.35rem}
.rc-btn:hover{background:var(--ink);color:var(--paper)}
.rc-btn.primary{background:var(--teal);color:white;border-color:var(--teal)}
.rc-btn.primary:hover{background:var(--ink);border-color:var(--ink)}
.rc-btn.danger{color:var(--red);border-color:var(--red)}
.rc-btn.danger:hover{background:var(--red);color:white}
.rc-btn.small{padding:.22rem .55rem;font-size:.55rem}
.rc-result-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:.6rem;margin:.7rem 0 1rem}
.rc-stat{background:var(--paper2);padding:.6rem .8rem;border-top:2px solid var(--teal)}
.rc-stat.amber{border-top-color:var(--amber)}
.rc-stat.red{border-top-color:var(--red)}
.rc-stat.gold{border-top-color:var(--gold)}
.rc-stat.blue{border-top-color:var(--blue)}
.rc-stat .rc-stat-lbl{font-family:'JetBrains Mono',monospace;font-size:.55rem;
  letter-spacing:.07em;text-transform:uppercase;color:var(--ink3);margin-bottom:.22rem}
.rc-stat .rc-stat-val{font-family:'Playfair Display',serif;font-size:1.45rem;
  color:var(--ink);line-height:1;letter-spacing:-.005em}
.rc-stat .rc-stat-sub{font-family:'JetBrains Mono',monospace;font-size:.6rem;
  color:var(--ink3);margin-top:.22rem}
.rc-chart-wrap{background:var(--paper);padding:.85rem .85rem .55rem;
  border:1px solid var(--rule);margin:.85rem 0 1.1rem;position:relative}
.rc-canvas-box{position:relative;width:100%;height:280px}
.rc-canvas-box.tall{height:320px}
.rc-canvas-box.short{height:240px}
@media (max-width:700px){
  .rc-canvas-box{height:240px}
  .rc-canvas-box.tall{height:280px}
  .rc-canvas-box.short{height:200px}
}
.rc-chart-title{font-family:'JetBrains Mono',monospace;font-size:.6rem;
  letter-spacing:.07em;text-transform:uppercase;color:var(--ink3);
  margin-bottom:.55rem;display:flex;justify-content:space-between;flex-wrap:wrap;gap:.4rem}
.rc-yearly-table{width:100%;border-collapse:collapse;font-size:.62rem;margin:.5rem 0;
  font-family:'JetBrains Mono',monospace}
.rc-yearly-table th{background:var(--paper3);padding:.32rem .42rem;text-align:right;
  font-size:.54rem;letter-spacing:.05em;text-transform:uppercase;color:var(--ink2);
  border-bottom:1.5px solid var(--ink2);position:sticky;top:0;z-index:1;white-space:nowrap}
.rc-yearly-table th:first-child, .rc-yearly-table td:first-child{text-align:left}
.rc-yearly-table td{padding:.26rem .42rem;border-bottom:1px solid var(--rule);
  text-align:right;color:var(--ink2);white-space:nowrap}
.rc-yearly-table tr.rc-y-retire td{background:var(--row-amber-tint);font-weight:500;color:var(--ink)}
.rc-yearly-table tr.rc-y-now td{background:var(--row-rec-hi);color:var(--ink);font-weight:500}
.rc-table-wrap{max-height:500px;overflow:auto;border:1px solid var(--rule);
  background:var(--paper);margin:.5rem 0 1rem}
.rc-cb-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));
  gap:.4rem;margin:.5rem 0}
.rc-cb-item{background:var(--paper);padding:.4rem .55rem;border:1px solid var(--rule);
  font-size:.7rem;display:flex;align-items:center}
.rc-cb-item label{cursor:pointer;display:flex;align-items:center;width:100%;color:var(--ink2)}
.rc-cb-item input[type="checkbox"]{margin-right:.4rem;accent-color:var(--teal)}
.rc-warn{background:var(--amber-l);border-left:3px solid var(--amber);
  padding:.5rem .85rem;margin:.5rem 0;font-size:.7rem;color:var(--ink2)}
.rc-info{background:var(--teal-ll);border-left:3px solid var(--teal);
  padding:.5rem .85rem;margin:.5rem 0;font-size:.7rem;color:var(--ink2)}
.rc-acct-table .rc-pct-col{width:90px}
.rc-acct-table .rc-acct-col{width:110px}
.rc-step-table td.rc-step-num, .rc-rate-table td.rc-step-num{
  width:38px;font-family:'JetBrains Mono',monospace;color:var(--ink3);font-size:.65rem}
.rc-help{font-size:.65rem;color:var(--ink3);margin:.3rem 0 .5rem;line-height:1.5}
.rc-row-add{background:var(--paper2)}
.rc-row-add td{padding:.45rem .55rem}
@media (max-width:700px){
  .rc-grid{grid-template-columns:1fr 1fr}
  .rc-result-grid{grid-template-columns:1fr 1fr}
  .rc-step-table, .rc-rate-table, .rc-acct-table{font-size:.66rem}
}

/* TABLES */
.ctable{width:100%;border-collapse:collapse;font-size:.65rem}
.ctable th{font-family:'JetBrains Mono',monospace;font-size:.54rem;letter-spacing:.04em;text-transform:uppercase;color:var(--ink3);padding:.35rem .48rem;text-align:left;border-bottom:1.5px solid var(--ink);white-space:nowrap;background:var(--paper2)}
.ctable td{padding:.33rem .48rem;border-bottom:1px solid var(--rule);color:var(--ink2);vertical-align:middle;font-size:.65rem}
.ctable tr.rec td{background:var(--teal-ll);color:var(--ink);font-weight:500}
.ctable tr.rec td:first-child{border-left:3px solid var(--teal)}
.ctable tr.opt-row td{background:var(--row-opt)}
.ctable tr.opt-row td:first-child{border-left:2px solid var(--teal-m)}
.ctable tr.intl-row td{background:var(--orange-l)}
.ctable tr.intl-row td:first-child{border-left:2px solid var(--orange)}
.ctable tr.multi td{background:var(--row-multi)}
.ctable tr.multi td:first-child{border-left:2px solid var(--green)}
.ctable tr.tdf td{background:var(--row-tdf)}
.ctable tr:last-child td{border-bottom:none}
.yn{color:var(--teal);font-weight:600}.no{color:var(--red)}.warn{color:var(--amber)}
.mono{font-family:'JetBrains Mono',monospace}
.tbl-cat td{font-family:'JetBrains Mono',monospace;font-size:.54rem;letter-spacing:.07em;text-transform:uppercase;color:var(--ink3);padding:.28rem .48rem;background:var(--paper3);border-bottom:1px solid var(--rule2);font-weight:500}

/* RISK TABLE */
.rtable{width:100%;border-collapse:collapse;font-size:.65rem}
.rtable th{font-family:'JetBrains Mono',monospace;font-size:.54rem;letter-spacing:.03em;text-transform:uppercase;color:var(--ink3);padding:.35rem .5rem;text-align:left;border-bottom:1.5px solid var(--ink);white-space:nowrap;background:var(--paper2)}
.rtable td{padding:.33rem .5rem;border-bottom:1px solid var(--rule);vertical-align:middle;font-size:.65rem;color:var(--ink2)}
.rtable tr:last-child td{border-bottom:none}
.rtable tr.rec td{background:var(--teal-ll)}
.rtable tr.rec td:first-child{border-left:3px solid var(--teal);font-weight:500}
.rtable tr.opt-row td{background:var(--row-opt)}
.rtable tr.opt-row td:first-child{border-left:2px solid var(--teal-m)}
.rtable tr.intl-row td{background:var(--orange-l)}
.rtable tr.intl-row td:first-child{border-left:2px solid var(--orange)}
.rtable tr.multi td{background:var(--row-multi)}
.rtable tr.multi td:first-child{border-left:2px solid var(--green)}
.rtable tr.tdf td{background:var(--row-tdf)}
.rcat td{font-family:'JetBrains Mono',monospace;font-size:.54rem;letter-spacing:.07em;text-transform:uppercase;color:var(--ink3);padding:.26rem .5rem;background:var(--paper3);border-bottom:1px solid var(--rule2);font-weight:500}
.pill{display:inline-block;font-family:'JetBrains Mono',monospace;font-size:.54rem;padding:1px 4px;border-radius:2px;white-space:nowrap}
.pill-g{background:var(--teal-l);color:var(--teal)}.pill-r{background:var(--red-l);color:var(--red)}
.pill-a{background:var(--amber-l);color:var(--amber)}.pill-b{background:var(--blue-l);color:var(--blue)}
.pill-k{background:var(--paper3);color:var(--ink2)}.pill-gr{background:var(--green-l);color:var(--green)}

/* HEATMAP */
.heatmap{border:1px solid var(--rule2);overflow-x:auto;-webkit-overflow-scrolling:touch}
.hm-head{display:grid;grid-template-columns:152px repeat(4,minmax(320px,1fr));min-width:1432px;background:var(--paper2);border-bottom:1px solid var(--rule2)}
.hm-head span{font-family:'JetBrains Mono',monospace;font-size:.56rem;letter-spacing:.04em;text-transform:uppercase;color:var(--ink3);padding:.38rem .5rem;border-right:1px solid var(--rule)}
.hm-head span:last-child{border-right:none}
.hm-row{display:grid;grid-template-columns:152px repeat(4,minmax(320px,1fr));min-width:1432px;border-bottom:1px solid var(--rule)}
.hm-row:last-child{border-bottom:none}
.hm-label{font-size:.68rem;color:var(--ink);padding:.38rem .5rem;border-right:1px solid var(--rule);display:flex;align-items:center;gap:3px}
.hm-cell{padding:.28rem .5rem;border-right:1px solid var(--rule);display:flex;align-items:center;min-width:0}
.hm-cell:last-child{border-right:none}
.hm-track{width:80%;height:8px;background-color:var(--paper3);border-radius:1px;flex-shrink:0;position:relative;overflow:hidden}
.hm-fill{position:absolute;left:0;top:0;height:100%;border-radius:1px}
.hm-score{font-family:'JetBrains Mono',monospace;font-size:.58rem;color:var(--ink3);margin-left:4px;flex-shrink:0;white-space:nowrap}

/* GLIDE */
.glide-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:1px;background:var(--rule);border:1px solid var(--rule)}
.gc{background:var(--paper);padding:.6rem .78rem}
.gc .lbl{font-family:'JetBrains Mono',monospace;font-size:.56rem;letter-spacing:.06em;text-transform:uppercase;color:var(--ink3);margin-bottom:.25rem}
.gc .fund{font-size:.70rem;font-weight:500;color:var(--ink);margin-bottom:.35rem}
.stk-bar{height:11px;border-radius:1px;background:var(--paper3);overflow:hidden;display:flex;margin:.12rem 0}
.seg-eq{background:#1a6a55}.seg-bnd{background:#9a7124}
.stk-note{font-size:.56rem;color:var(--amber);margin-top:2px;font-family:'JetBrains Mono',monospace}

/* CHARTS */
.chart-wrap{position:relative;width:100%;height:300px}
.chart-sm{position:relative;width:100%;height:250px}
.outcome-grid{display:grid;gap:1px;background:var(--rule);border:1px solid var(--rule);margin-top:.65rem}
.og-cell{padding:.52rem .68rem}
.og-lbl{font-family:'JetBrains Mono',monospace;font-size:.54rem;text-transform:uppercase;letter-spacing:.04em;margin-bottom:2px;color:var(--ink3)}
.og-val{font-family:'Playfair Display',serif;font-size:1.15rem;line-height:1.1;color:var(--ink)}
.og-sub{font-size:.58rem;color:var(--ink3);margin-top:1px;font-family:'JetBrains Mono',monospace}

/* SCENARIO COMPARISON */
.scen-grid{display:grid;grid-template-columns:repeat(6,1fr);gap:1px;background:var(--rule);border:1px solid var(--rule)}
.sg-head{padding:.45rem .65rem;background:var(--paper2);border-bottom:1px solid var(--rule2);font-family:'JetBrains Mono',monospace;font-size:.56rem;letter-spacing:.06em;text-transform:uppercase;text-align:center;color:var(--ink3)}
.sg-head.head-orig{background:var(--paper2);color:var(--ink2)}
.sg-head.head-opt{background:var(--teal-ll);color:var(--teal)}
.sg-head.head-intl{background:var(--orange-l);color:var(--orange)}
.sg-cell{padding:.5rem .65rem;background:var(--paper)}
.sg-name{font-size:.60rem;color:var(--ink3);margin-bottom:3px;font-family:'JetBrains Mono',monospace}
.sg-rate{font-family:'JetBrains Mono',monospace;font-size:1rem;font-weight:500;line-height:1;color:var(--ink)}
.sg-money{font-family:'JetBrains Mono',monospace;font-size:.60rem;color:var(--ink3);margin-top:2px}
.sg-delta{font-family:'JetBrains Mono',monospace;font-size:.58rem;margin-top:3px}
.d-up{color:var(--teal)}.d-dn{color:var(--red)}.d-eq{color:var(--ink3)}

/* RETURN BARS */
.ret-rows{display:flex;flex-direction:column;gap:.18rem}
.rrow{display:flex;align-items:center;gap:.55rem}
.rl{font-size:.68rem;color:var(--ink);min-width:175px;flex-shrink:0;line-height:1.3}
.rl span{display:block;font-size:.56rem;color:var(--ink3);margin-top:1px}
.rt{flex:1;height:17px;background:var(--paper3);border-radius:2px;overflow:hidden;position:relative}
.rb{height:100%;border-radius:2px}
.rbl{position:absolute;left:4px;top:50%;transform:translateY(-50%);font-size:.54rem;font-family:'JetBrains Mono',monospace;color:white;white-space:nowrap;pointer-events:none}
.rv{font-family:'JetBrains Mono',monospace;font-size:.68rem;font-weight:500;min-width:80px;text-align:right;color:var(--ink)}
.rcat-h{font-family:'JetBrains Mono',monospace;font-size:.56rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);padding:.4rem 0 .08rem;margin-top:.08rem;border-top:1px solid var(--rule)}
.badge{display:inline-block;font-size:.52rem;padding:1px 3px;border-radius:2px;margin-left:2px;font-family:'JetBrains Mono',monospace;vertical-align:middle}
.bg{background:var(--teal-l);color:var(--teal)}.br{background:var(--red-l);color:var(--red)}
.ba{background:var(--amber-l);color:var(--amber)}.bor{background:var(--orange-l);color:var(--orange)}

/* FOOTER */
.footer{margin-top:3rem;padding-top:.85rem;border-top:1px solid var(--rule2);display:grid;grid-template-columns:1fr auto;gap:2rem;align-items:end}
.fsrc{font-family:'JetBrains Mono',monospace;font-size:.58rem;color:var(--ink3);line-height:1.85}
.fdiscl{font-family:'JetBrains Mono',monospace;font-size:.58rem;color:var(--ink4);text-align:right;max-width:210px;font-style:italic}

/* ================================================================
   MOBILE STYLES — iPhone optimized (≤768px)
   ================================================================ */
@media (max-width: 768px) {

  /* --- Base --- */
  html { font-size: 15px }
  body { padding: 1.1rem 1rem 4rem }

  /* --- Masthead --- */
  .mast-top { flex-direction: column; align-items: flex-start; gap: .65rem }
  .mast-title { font-size: 1.5rem }
  .mast-right { text-align: left; font-size: .65rem; line-height: 1.7 }
  .kicker { font-size: .62rem }
  .mast-tags { gap: .28rem }
  .tag { font-size: .56rem; padding: .2rem .45rem }

  /* --- Section headers --- */
  .sh { margin: 1.5rem 0 .65rem; gap: .5rem }
  /* Section headers — allow long titles to wrap */
  .sh  { flex-wrap: wrap; align-items: baseline }
  .sn  { flex-shrink: 0 }
  .st  { font-size: 1rem; flex-shrink: 1; min-width: 0; word-break: break-word }
  .sr  { display: none }
  /* .sr hidden — handled in .sh flex-wrap block above */

  /* --- Insight boxes --- */
  .insight { font-size: .82rem; padding: .65rem .8rem; line-height: 1.62 }

  /* --- CSS-class grids → stack with !important --- */
  .two                { grid-template-columns: 1fr !important }
  .three              { grid-template-columns: 1fr !important }
  .s14grid            { grid-template-columns: 1fr !important }
  .s14grid > div      { min-width: 0; overflow: hidden }
  .hdiff              { grid-template-columns: 1fr !important }
  .hdiff > *          { min-width: 0 }
  .glide-grid         { grid-template-columns: 1fr 1fr !important }
  .pg                 { grid-template-columns: 1fr 1fr !important }
  .footer             { grid-template-columns: 1fr !important; gap: 1rem }

  /* Scenario grid — horizontal scroll */
  .scen-grid {
    grid-template-columns: 120px repeat(5, 105px) !important;
    overflow-x: auto !important;
    -webkit-overflow-scrolling: touch;
  }

  /* --- INLINE-style grids — all patterns → 1 column --- */
  /* These need !important because inline styles win otherwise */
  /* JS-injected class for reliable grid stacking */
  .mgstack  { grid-template-columns: 1fr !important }
  .mgstack2 { grid-template-columns: repeat(2,1fr) !important }

  div[style*="grid-template-columns:1fr 1fr"]       { grid-template-columns: 1fr !important }
  div[style*="grid-template-columns:1fr 1fr 1fr"]    { grid-template-columns: 1fr !important }
  div[style*="grid-template-columns:1.5fr 1fr"]      { grid-template-columns: 1fr !important }
  div[style*="grid-template-columns:1.2fr"]          { grid-template-columns: 1fr !important }

  /* Outcome grids — 2 column on mobile */
  .outcome-grid                                      { grid-template-columns: repeat(2,1fr) !important }
  div.outcome-grid[style*="repeat(6,1fr)"]           { grid-template-columns: repeat(2,1fr) !important }
  div.outcome-grid[style*="repeat(4,1fr)"]           { grid-template-columns: repeat(2,1fr) !important }
  div.outcome-grid[style*="repeat(3,1fr)"]           { grid-template-columns: repeat(2,1fr) !important }

  /* --- Tax profile values --- */
  .pc .val { font-size: 1.2rem }
  .pc .lbl { font-size: .6rem }
  .pc .sub { font-size: .65rem }

  /* --- Holdings rows --- */
  .hd-head    { align-items: flex-start }
  .hd-head > div { flex: 1; min-width: 0 }
  .hd-name   { font-size: .95rem; white-space: normal; word-break: break-word }
  .hd-badge  { flex-shrink: 0; margin-top: .15rem }
  .hd-badge  { font-size: .58rem }
  .htick     { font-size: .76rem; min-width: 36px }
  .hname     { font-size: .72rem }
  .hpct      { font-size: .68rem }
  .her       { font-size: .64rem }
  .hg-lbl    { font-size: .65rem }
  .hr        { padding: .32rem 0; gap: 5px }
  .hd-foot   { font-size: .65rem; flex-direction: column; gap: .15rem }
  .hd-foot span { overflow-wrap: break-word; word-break: break-word; min-width: 0 }
  /* All JetBrains Mono inline-styled divs: prevent overflow on mobile */
  .s14grid div[style], .hdiff div[style] { overflow-wrap: break-word; word-break: break-word; min-width: 0 }
  /* Monospace text blocks inside cards must not cause horizontal overflow */
  .hg > div  { overflow-wrap: break-word; word-break: break-word; white-space: normal !important }
  .hd-card   { overflow: hidden; min-width: 0 }

  /* Shrink TLH pair spans that have inline min-width */
  .hr span[style*="min-width:42px"] {
    min-width: 32px !important;
    font-size: .52rem !important;
  }

  /* --- Return decomposition bars --- */
  .ret-rows { gap: .55rem }
  .rrow     { flex-direction: column; align-items: stretch; gap: .2rem }
  .rl       { min-width: 0 !important; width: 100%; font-size: .80rem }
  .rl span  { font-size: .66rem }
  .rt       { height: 22px }
  .rv       { min-width: 0 !important; font-size: .78rem; text-align: left }
  .rbl      { font-size: .62rem }
  .rcat-h   { font-size: .65rem; padding: .6rem 0 .15rem; margin-top: .25rem }

  /* --- Scenario grid cells --- */
  .sg-head  { font-size: .60rem; padding: .42rem .38rem }
  .sg-cell  { padding: .45rem .38rem }
  .sg-name  { font-size: .64rem }
  .sg-rate  { font-size: .96rem }
  .sg-money { font-size: .64rem }
  .sg-delta { font-size: .60rem }

  /* --- Tables → scroll blocks --- */
  table.ctable,
  table.rtable {
    display: block;
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
    white-space: nowrap;
    max-width: 100%;
  }
  table.ctable td,
  table.rtable td    { white-space: normal; min-width: 88px }
  table.ctable td:first-child,
  table.rtable td:first-child { min-width: 140px }
  table.ctable th    { font-size: .62rem; padding: .4rem .5rem }
  table.ctable td    { font-size: .73rem; padding: .38rem .5rem }
  table.rtable th    { font-size: .60rem; padding: .38rem .5rem }
  table.rtable td    { font-size: .73rem; padding: .36rem .5rem }
  .tbl-cat td        { font-size: .62rem; padding: .34rem .5rem }
  .rcat td           { font-size: .62rem;  padding: .32rem .5rem }
  .pill              { font-size: .62rem; padding: 2px 5px }

  /* --- Heatmap → horizontal scroll --- */
  .heatmap  { overflow-x: auto; -webkit-overflow-scrolling: touch }
  /* hm-head/hm-row min-width set via grid minmax(320px,1fr) */
  .hm-label { font-size: .72rem }
  .hm-score { font-size: .65rem }

  /* --- Glide path cells --- */
  .gc .lbl  { font-size: .65rem }
  .gc .fund { font-size: .78rem }
  .stk-note { font-size: .65rem }

  /* --- Charts --- */
  .chart-wrap { height: 280px }
  .chart-sm   { height: 230px }

  /* --- Outcome grid text --- */
  .og-lbl { font-size: .64rem }
  .og-val { font-size: 1.15rem }
  .og-sub { font-size: .66rem }

  /* --- Footer --- */
  .fdiscl { text-align: left; max-width: unset }
  .fsrc   { font-size: .59rem }
}

/* ================================================================
   SMALL PHONE — iPhone SE / mini (≤390px)
   ================================================================ */
@media (max-width: 390px) {
  html  { font-size: 14px }
  body  { padding: .85rem .75rem 3.5rem }
  .mast-title { font-size: 1.25rem }
  .pg   { grid-template-columns: 1fr 1fr !important }
  .pc .val { font-size: 1.05rem }
  .scen-grid {
    grid-template-columns: 105px repeat(5, 88px) !important;
  }
  .sg-rate  { font-size: .82rem }
  table.ctable td:first-child,
  table.rtable td:first-child { min-width: 110px }
}
/* ================================================================
   LANDSCAPE IPHONE — section 9 chart columns
   ================================================================ */
@media (max-width: 960px) and (orientation: landscape) {
  /* Prevent label text overflowing chart columns */
  .two > div { min-width: 0; overflow: hidden }
  .two > div > div[style] { overflow-wrap: break-word; word-break: break-word; white-space: normal }
  /* Slightly shorter charts in landscape to use height efficiently */
  .chart-sm  { height: 210px }
  .chart-wrap { height: 240px }
}


  /* §2d toggle buttons */
  .s12btn{font-family:'JetBrains Mono',monospace;font-size:.58rem;letter-spacing:.04em;text-transform:uppercase;padding:.28rem .65rem;border:1px solid var(--rule2);background:var(--paper2);color:var(--ink3);cursor:pointer;border-radius:2px;transition:background .15s,color .15s}
  .s12btn:hover{background:var(--paper3);color:var(--ink2)}
  .s12btn.active{background:var(--teal);color:#fff;border-color:var(--teal)}

  /* Monte Carlo filter buttons */
  .mcbtn{font-family:'JetBrains Mono',monospace;font-size:.58rem;letter-spacing:.04em;text-transform:uppercase;padding:.32rem .65rem;border:1px solid var(--rule2);background:var(--paper2);color:var(--ink3);cursor:pointer;border-radius:2px;transition:background .15s,color .15s}
  .mcbtn:hover{background:var(--paper3);color:var(--ink2)}
  .mcbtn.active{background:var(--teal);color:#fff;border-color:var(--teal)}
  .mcbtn.mcbtn-all{color:var(--gold);border-color:var(--gold)}
  .mcbtn.mcbtn-none{color:var(--ink3)}

  /* Collapsible sections */
  .sh-collapsible { cursor: pointer; user-select: none; transition: background .15s }
  .sh-collapsible:hover { background: var(--paper2) }
  .sh-collapsible:hover .st { color: var(--teal) }
  .sh-toggle { font-family: 'JetBrains Mono', monospace; font-size: .62rem; color: var(--ink3); margin-left: .4rem; flex-shrink: 0; transition: transform .15s }
  .sh-collapsed { border-bottom: 1px dashed var(--rule2); padding-bottom: .4rem }
  .sh-collapsed .sr { opacity: .4 }
  #sh-controls { display: flex; gap: .5rem; margin: .5rem 0 1.5rem; flex-wrap: wrap }
  .sh-ctrl-btn { font-family: 'JetBrains Mono', monospace; font-size: .58rem; letter-spacing: .04em; text-transform: uppercase; padding: .32rem .7rem; border: 1px solid var(--rule2); background: var(--paper2); color: var(--ink3); cursor: pointer; border-radius: 2px; transition: background .15s, color .15s }
  .sh-ctrl-btn:hover { background: var(--paper3); color: var(--ink2) }
  
  /* S12 category filter — additional colors for all/none like MC */
  .s12btn.s12btn-all { color: var(--gold); border-color: var(--gold) }
  .s12btn.s12btn-none { color: var(--ink3) }


  /* Group bands — highest-level grouping */
  .group-band {
    display: flex; justify-content: space-between; align-items: center;
    padding: .6rem .9rem; margin: 2.2rem 0 1.2rem;
    background: var(--teal); color: #fff;
    border-radius: 3px; cursor: pointer; user-select: none;
    font-family: 'Playfair Display', serif;
    transition: background .15s;
  }
  .group-band:hover { background: var(--teal-m) }
  .group-band-title { font-size: 1.1rem; letter-spacing: .01em }
  .group-band-toggle { font-family: 'JetBrains Mono', monospace; font-size: .78rem; opacity: .9 }
  .group-band.group-collapsed {
    margin-bottom: .3rem; padding: .5rem .9rem;
    background: var(--paper2); color: var(--ink3); border: 1px solid var(--rule2);
  }
  .group-band.group-collapsed:hover { background: var(--paper3); color: var(--ink2) }
  
  /* Subsection collapsible styling */
  .sub-head { cursor: pointer; user-select: none; transition: background .15s; padding: .2rem .4rem; margin-left: -.4rem; margin-right: -.4rem; border-radius: 2px }
  .sub-head:hover { background: var(--paper2) }
  .sub-toggle { font-family: 'JetBrains Mono', monospace; font-size: .6rem; color: var(--ink3); margin-left: .3rem }
  .sub-collapsed { border-bottom: 1px dashed var(--rule); padding-bottom: .3rem }

</style>

<script>
/* Mobile grid stack — inject class so CSS overrides inline styles reliably */
(function(){
  function applyMob(){
    var isMob = window.innerWidth <= 768;
    document.querySelectorAll('div[style*="grid-template-columns"]').forEach(function(el){
      if(isMob) el.classList.add('mgstack');
      else el.classList.remove('mgstack');
    });
    // Outcome grids
    document.querySelectorAll('.outcome-grid').forEach(function(el){
      if(isMob) el.classList.add('mgstack2');
      else el.classList.remove('mgstack2');
    });
  }
  document.addEventListener('DOMContentLoaded', applyMob);
  window.addEventListener('resize', applyMob);
})();

/* ── Collapsible sections (v7.1) ── */
(function() {
  // Sub-section collapsibility — for .sub-head divs inside sections
  function makeSubSectionsCollapsible() {
    // Find all subsection headers — divs whose inner div contains "3a.1 —" style label
    // These are at structure: <div style="margin..."><div style="...">3a.1 — title</div></div>
    // We pick the OUTER div (the one with margin), so its siblings get toggled
    const subRe = /^\d[a-z]\.\d{1,2}\s+—/;
    const candidates = Array.from(document.querySelectorAll('div > div')).filter(inner => {
      const t = inner.textContent || '';
      return subRe.test(t.trim()) && inner.parentElement && inner.parentElement.parentElement;
    });
    
    candidates.forEach(innerEl => {
      const outerEl = innerEl.parentElement;
      if (!outerEl || outerEl.dataset.subCollapsible) return;
      outerEl.dataset.subCollapsible = '1';
      outerEl.classList.add('sub-head');
      outerEl.style.cursor = 'pointer';
      outerEl.setAttribute('role', 'button');
      outerEl.setAttribute('tabindex', '0');
      outerEl.setAttribute('aria-expanded', 'true');
      
      // Add indicator
      const indicator = document.createElement('span');
      indicator.className = 'sub-toggle';
      indicator.textContent = ' ▼';
      innerEl.appendChild(indicator);
      
      // Collect siblings until next subsection header or section header
      const siblings = [];
      let next = outerEl.nextElementSibling;
      while (next) {
        if (next.classList.contains('sh') || next.classList.contains('footer')) break;  // stop at next section or footer
        if (next.classList.contains('sub-head')) break;  // stop at next subsection
        // also stop if it CONTAINS a subsection label
        const innerDivs = next.querySelectorAll(':scope > div');
        let isSubHead = false;
        innerDivs.forEach(d => { if (subRe.test((d.textContent||'').trim())) isSubHead = true; });
        if (isSubHead) break;
        siblings.push(next);
        next = next.nextElementSibling;
      }
      
      function setCollapsed(collapsed) {
        siblings.forEach(el => el.style.display = collapsed ? 'none' : '');
        indicator.textContent = collapsed ? ' ▶' : ' ▼';
        outerEl.setAttribute('aria-expanded', !collapsed);
        outerEl.classList.toggle('sub-collapsed', collapsed);
      }
      
      outerEl._setCollapsed = setCollapsed;
      
      outerEl.addEventListener('click', e => {
        if (e.target.closest('button') || e.target.closest('a')) return;
        setCollapsed(!outerEl.classList.contains('sub-collapsed'));
      });
      outerEl.addEventListener('keydown', e => {
        if (e.key === 'Enter' || e.key === ' ') {
          e.preventDefault();
          setCollapsed(!outerEl.classList.contains('sub-collapsed'));
        }
      });
    });
  }

  function makeCollapsible() {
    const headers = Array.from(document.querySelectorAll('.sh'));
    // State persistence in sessionStorage
    const savedState = (() => {
      try { return JSON.parse(sessionStorage.getItem('v8collapsed') || '{}'); }
      catch { return {}; }
    })();
    
    headers.forEach((sh, idx) => {
      const snEl = sh.querySelector('.sn');
      if (!snEl) return;
      const sectionId = snEl.textContent.trim();
      sh.classList.add('sh-collapsible');
      sh.setAttribute('role', 'button');
      sh.setAttribute('tabindex', '0');
      sh.setAttribute('aria-expanded', 'true');
      sh.setAttribute('data-section-id', sectionId);
      
      // Add toggle indicator
      const indicator = document.createElement('span');
      indicator.className = 'sh-toggle';
      indicator.textContent = '▼';
      sh.appendChild(indicator);
      
      // Collect all siblings until next .sh
      const siblings = [];
      let next = sh.nextElementSibling;
      while (next && !next.classList.contains('sh') && !next.classList.contains('group-band') && !next.classList.contains('footer')) {
        siblings.push(next);
        next = next.nextElementSibling;
      }
      
      function setCollapsed(collapsed) {
        siblings.forEach(el => el.style.display = collapsed ? 'none' : '');
        indicator.textContent = collapsed ? '▶' : '▼';
        sh.setAttribute('aria-expanded', !collapsed);
        sh.classList.toggle('sh-collapsed', collapsed);
        savedState[sectionId] = collapsed;
        try { sessionStorage.setItem('v8collapsed', JSON.stringify(savedState)); }
        catch {}
        
        // When EXPANDING a section, force-collapse ALL child subsections (their content was wiped by display:'' override)
        if (!collapsed) {
          siblings.forEach(el => {
            if (el.classList && el.classList.contains('sub-head') && el._setCollapsed) {
              el._setCollapsed(true);
            }
            // Also handle nested sub-heads inside other elements
            if (el.querySelectorAll) {
              el.querySelectorAll('.sub-head').forEach(subEl => {
                if (subEl._setCollapsed) subEl._setCollapsed(true);
              });
            }
          });
        }
      }
      
      // Expose setCollapsed on the element so groups can call it directly
      sh._setCollapsed = setCollapsed;
      
      if (savedState[sectionId]) setCollapsed(true);
      
      sh.addEventListener('click', (e) => {
        if (e.target.closest('button') || e.target.closest('a')) return;
        setCollapsed(!sh.classList.contains('sh-collapsed'));
      });
      sh.addEventListener('keydown', (e) => {
        if (e.key === 'Enter' || e.key === ' ') {
          e.preventDefault();
          setCollapsed(!sh.classList.contains('sh-collapsed'));
        }
      });
    });
    
    // Now add group bands that wrap logical groupings of sections
    const groupings = [
      { name: '① Portfolios & Returns', ids: ['1a','1b','1c'] },
      { name: '② Risk & Performance', ids: ['2a','2b','2c','2d','2e'] },
      { name: '③ Implementation & Tools', ids: ['3a','3b','3c'] },
    ];
    
    const groupSavedState = (() => {
      try { return JSON.parse(sessionStorage.getItem('v8groupCollapsed') || '{}'); }
      catch { return {}; }
    })();
    
    groupings.forEach((group, gi) => {
      const firstSh = headers.find(sh => sh.getAttribute('data-section-id') === group.ids[0]);
      if (!firstSh) return;
      
      // Build group band element
      const band = document.createElement('div');
      band.className = 'group-band';
      band.setAttribute('role', 'button');
      band.setAttribute('tabindex', '0');
      band.setAttribute('data-group-id', 'g' + gi);
      band.innerHTML = '<span class="group-band-title">' + group.name + '</span><span class="group-band-toggle">▼</span>';
      
      firstSh.parentNode.insertBefore(band, firstSh);
      
      // Collect all section headers + their content in this group
      const groupMembers = [];
      group.ids.forEach(id => {
        const sh = headers.find(h => h.getAttribute('data-section-id') === id);
        if (!sh) return;
        groupMembers.push(sh);
        let next = sh.nextElementSibling;
        while (next && !next.classList.contains('sh') && !next.classList.contains('group-band') && !next.classList.contains('footer')) {
          groupMembers.push(next);
          next = next.nextElementSibling;
        }
      });
      
      function setGroupCollapsed(collapsed) {
        groupMembers.forEach(el => el.style.display = collapsed ? 'none' : '');
        band.querySelector('.group-band-toggle').textContent = collapsed ? '▶' : '▼';
        band.classList.toggle('group-collapsed', collapsed);
        groupSavedState['g' + gi] = collapsed;
        try { sessionStorage.setItem('v8groupCollapsed', JSON.stringify(groupSavedState)); }
        catch {}
        
        // When EXPANDING a group, force-collapse ALL child sections (their content was wiped by display:'' override)
        if (!collapsed) {
          groupMembers.forEach(el => {
            if (el.classList && el.classList.contains('sh-collapsible') && el._setCollapsed) {
              // Force-collapse regardless of prior state — ensures content is hidden after group expand
              el._setCollapsed(true);
            }
          });
        }
      }
      
      if (groupSavedState['g' + gi]) setGroupCollapsed(true);
      
      band.addEventListener('click', e => {
        if (e.target.closest('button') || e.target.closest('a')) return;
        setGroupCollapsed(!band.classList.contains('group-collapsed'));
      });
      band.addEventListener('keydown', e => {
        if (e.key === 'Enter' || e.key === ' ') {
          e.preventDefault();
          setGroupCollapsed(!band.classList.contains('group-collapsed'));
        }
      });
    });
    
    // Add controls below masthead
    const masthead = document.querySelector('.masthead');
    if (masthead && !document.getElementById('sh-controls')) {
      const controls = document.createElement('div');
      controls.id = 'sh-controls';
      controls.innerHTML = '<button class="sh-ctrl-btn" id="themeToggle">🌙 Dark</button><button class="sh-ctrl-btn" id="collapseAllGroups">Collapse groups</button><button class="sh-ctrl-btn" id="expandAllGroups">Expand groups</button><button class="sh-ctrl-btn" id="collapseAll">Collapse sections</button><button class="sh-ctrl-btn" id="expandAll">Expand sections</button><button class="sh-ctrl-btn" id="collapseAllSubs">Collapse subsections</button><button class="sh-ctrl-btn" id="expandAllSubs">Expand subsections</button>';
      masthead.insertAdjacentElement('afterend', controls);
      
      // Theme toggle
      function currentTheme() {
        return document.documentElement.getAttribute('data-theme') || 'light';
      }
      function setTheme(theme) {
        document.documentElement.setAttribute('data-theme', theme);
        try { localStorage.setItem('v8theme', theme); } catch(e) {}
        const btn = document.getElementById('themeToggle');
        if (btn) btn.textContent = theme === 'dark' ? '☀️ Light' : '🌙 Dark';
        // Re-render all Chart.js charts with updated colors
        if (typeof Chart !== 'undefined') {
          const ids = ['sharpeChart','scatterChart','growthChart','histChart','mcFanChart','mcBoxChart','mcSingleFan'];
          ids.forEach(function(id) {
            const ch = Chart.getChart(id);
            if (!ch) return;
            // Update options that reference theme colors
            const cs = getComputedStyle(document.documentElement);
            const tick = cs.getPropertyValue('--chart-tick').trim();
            const grid = cs.getPropertyValue('--chart-grid').trim();
            const ttBg = cs.getPropertyValue('--chart-tt-bg').trim();
            const ttTitle = cs.getPropertyValue('--chart-tt-title').trim();
            const ttBody = cs.getPropertyValue('--chart-tt-body').trim();
            // Walk the options object and update theme-sensitive fields
            function updateScales(scales) {
              if (!scales) return;
              Object.values(scales).forEach(function(s) {
                if (s.ticks) s.ticks.color = tick;
                if (s.grid) s.grid.color = grid;
                if (s.title && s.title.color !== undefined) s.title.color = tick;
              });
            }
            updateScales(ch.options.scales);
            if (ch.options.plugins && ch.options.plugins.tooltip) {
              ch.options.plugins.tooltip.backgroundColor = ttBg;
              ch.options.plugins.tooltip.titleColor = ttTitle;
              ch.options.plugins.tooltip.bodyColor = ttBody;
            }
            if (ch.options.plugins && ch.options.plugins.legend && ch.options.plugins.legend.labels) {
              ch.options.plugins.legend.labels.color = tick;
            }
            ch.update();
          });
        }
        // Re-render custom fan chart legend if it exists (dual-fan uses inline SVG, no theme issue)
      }
      
      // Initialize theme from localStorage or default
      (function initTheme() {
        let saved = 'light';
        try { saved = localStorage.getItem('v8theme') || 'light'; } catch(e) {}
        document.documentElement.setAttribute('data-theme', saved);
        const btn = document.getElementById('themeToggle');
        if (btn) btn.textContent = saved === 'dark' ? '☀️ Light' : '🌙 Dark';
      })();
      
      document.getElementById('themeToggle').addEventListener('click', function() {
        setTheme(currentTheme() === 'dark' ? 'light' : 'dark');
      });
      
      document.getElementById('collapseAll').addEventListener('click', () => {
        document.querySelectorAll('.sh-collapsible').forEach(sh => {
          if (!sh.classList.contains('sh-collapsed')) sh.click();
        });
      });
      document.getElementById('expandAll').addEventListener('click', () => {
        document.querySelectorAll('.sh-collapsible').forEach(sh => {
          if (sh.classList.contains('sh-collapsed')) sh.click();
        });
      });
      document.getElementById('collapseAllGroups').addEventListener('click', () => {
        document.querySelectorAll('.group-band').forEach(gb => {
          if (!gb.classList.contains('group-collapsed')) gb.click();
        });
      });
      document.getElementById('expandAllGroups').addEventListener('click', () => {
        document.querySelectorAll('.group-band').forEach(gb => {
          if (gb.classList.contains('group-collapsed')) gb.click();
        });
      });
      
      document.getElementById('collapseAllSubs').addEventListener('click', () => {
        document.querySelectorAll('.sub-head').forEach(sh => {
          if (!sh.classList.contains('sub-collapsed')) sh.click();
        });
      });
      document.getElementById('expandAllSubs').addEventListener('click', () => {
        document.querySelectorAll('.sub-head').forEach(sh => {
          if (sh.classList.contains('sub-collapsed')) sh.click();
        });
      });
    }
    
    // After sections are set up, make subsections collapsible too
    makeSubSectionsCollapsible();
  }
  
    if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', makeCollapsible);
  } else {
    makeCollapsible();
  }
})();
</script>
</head>
<body>

<!-- MASTHEAD -->
<div class="masthead">
  <div class="mast-top">
    <div>
      <div class="kicker">Factor Portfolio Analysis — Public Edition</div>
      <div class="mast-title">Factor-Tilted Portfolio Analysis — Returns, Risk &amp; Implementation</div>
</div>
  </div>
</div>



<!-- ③ the Roth sleeve HOLDINGS DIFF -->
<!-- 1a FUND COMPOSITIONS -->
<div class="sh"><span class="sn">1a</span><span class="st">Finalized Fund Compositions — Recommended Portfolios</span><div class="sr"></div></div>
<div class="insight">Target allocations for the finalized builds. Weights are percent of that account/sleeve. <strong>The Full Build</strong> uses two accounts (Roth sleeve + taxable sleeve, shown separately); the others are single-account. Convert any to dollar amounts in the Allocation Calculator (§3c).</div>
<div class="hd-card opt" style="margin-bottom:1rem">
  <div class="hd-head th-opt">
    <div><div class="hd-hl wh">Roth-Forward Simple</div><div class="hd-name wh">11 funds · single Roth account</div></div>
  </div>
  <div class="hg"><div class="hg-lbl">US equity — 64%</div>
<div class="hr"><span class="htick">DFUV</span><span class="hname">DFA US Marketwide Value</span><div class="hbw"><div style="height:5px;width:100%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">16%</span></div>
<div class="hr"><span class="htick">DFAC</span><span class="hname">DFA US Core Equity 2</span><div class="hbw"><div style="height:5px;width:75%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">12%</span></div>
<div class="hr"><span class="htick">AVLV</span><span class="hname">Avantis US Large Cap Value</span><div class="hbw"><div style="height:5px;width:75%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">12%</span></div>
<div class="hr"><span class="htick">DFSV</span><span class="hname">DFA US Small Cap Value</span><div class="hbw"><div style="height:5px;width:75%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">12%</span></div>
<div class="hr"><span class="htick">AVUV</span><span class="hname">Avantis US Small Cap Value</span><div class="hbw"><div style="height:5px;width:75%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">12%</span></div>
</div>
<div class="hg"><div class="hg-lbl">Intl developed — 24%</div>
<div class="hr"><span class="htick">DFIC</span><span class="hname">DFA Intl Core Equity 2</span><div class="hbw"><div style="height:5px;width:38%;background-color:var(--gold);border-radius:1px"></div></div><span class="hpct">6%</span></div>
<div class="hr"><span class="htick">AVIV</span><span class="hname">Avantis Intl Large Cap Value</span><div class="hbw"><div style="height:5px;width:38%;background-color:var(--gold);border-radius:1px"></div></div><span class="hpct">6%</span></div>
<div class="hr"><span class="htick">DISV</span><span class="hname">DFA Intl Small Cap Value</span><div class="hbw"><div style="height:5px;width:38%;background-color:var(--gold);border-radius:1px"></div></div><span class="hpct">6%</span></div>
<div class="hr"><span class="htick">AVDV</span><span class="hname">Avantis Intl Small Cap Value</span><div class="hbw"><div style="height:5px;width:38%;background-color:var(--gold);border-radius:1px"></div></div><span class="hpct">6%</span></div>
</div>
<div class="hg"><div class="hg-lbl">Emerging markets — 12%</div>
<div class="hr"><span class="htick">DFAX</span><span class="hname">DFA World ex-US Core 2</span><div class="hbw"><div style="height:5px;width:25%;background-color:var(--red);border-radius:1px"></div></div><span class="hpct">4%</span></div>
<div class="hr"><span class="htick">DFEM</span><span class="hname">DFA EM Core Equity 2</span><div class="hbw"><div style="height:5px;width:25%;background-color:var(--red);border-radius:1px"></div></div><span class="hpct">4%</span></div>
<div class="hr"><span class="htick">AVES</span><span class="hname">Avantis EM Value</span><div class="hbw"><div style="height:5px;width:25%;background-color:var(--red);border-radius:1px"></div></div><span class="hpct">4%</span></div>
</div>
<div class="hd-foot"><span>11-fund deep-factor global portfolio; hold in Roth/tax-advantaged. The simplest of the recommended builds.</span></div>
</div>
<div class="hd-card opt" style="margin-bottom:1rem">
  <div class="hd-head th-opt">
    <div><div class="hd-hl wh">The Full Build — Roth sleeve</div><div class="hd-name wh">11 funds · Roth account</div></div>
  </div>
  <div class="hg"><div class="hg-lbl">US equity — 50%</div>
<div class="hr"><span class="htick">DFUV</span><span class="hname">DFA US Marketwide Value</span><div class="hbw"><div style="height:5px;width:81%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">13%</span></div>
<div class="hr"><span class="htick">DFAC</span><span class="hname">DFA US Core Equity 2</span><div class="hbw"><div style="height:5px;width:94%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">15%</span></div>
<div class="hr"><span class="htick">AVLV</span><span class="hname">Avantis US Large Cap Value</span><div class="hbw"><div style="height:5px;width:94%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">15%</span></div>
<div class="hr"><span class="htick">DFAT</span><span class="hname">DFA US Targeted Value</span><div class="hbw"><div style="height:5px;width:44%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">7%</span></div>
</div>
<div class="hg"><div class="hg-lbl">Intl developed — 30%</div>
<div class="hr"><span class="htick">DFIC</span><span class="hname">DFA Intl Core Equity 2</span><div class="hbw"><div style="height:5px;width:47%;background-color:var(--gold);border-radius:1px"></div></div><span class="hpct">7.5%</span></div>
<div class="hr"><span class="htick">AVIV</span><span class="hname">Avantis Intl Large Cap Value</span><div class="hbw"><div style="height:5px;width:47%;background-color:var(--gold);border-radius:1px"></div></div><span class="hpct">7.5%</span></div>
<div class="hr"><span class="htick">DISV</span><span class="hname">DFA Intl Small Cap Value</span><div class="hbw"><div style="height:5px;width:47%;background-color:var(--gold);border-radius:1px"></div></div><span class="hpct">7.5%</span></div>
<div class="hr"><span class="htick">AVDV</span><span class="hname">Avantis Intl Small Cap Value</span><div class="hbw"><div style="height:5px;width:47%;background-color:var(--gold);border-radius:1px"></div></div><span class="hpct">7.5%</span></div>
</div>
<div class="hg"><div class="hg-lbl">Emerging markets — 20%</div>
<div class="hr"><span class="htick">DFAX</span><span class="hname">DFA World ex-US Core 2</span><div class="hbw"><div style="height:5px;width:42%;background-color:var(--red);border-radius:1px"></div></div><span class="hpct">6.7%</span></div>
<div class="hr"><span class="htick">DFEM</span><span class="hname">DFA EM Core Equity 2</span><div class="hbw"><div style="height:5px;width:42%;background-color:var(--red);border-radius:1px"></div></div><span class="hpct">6.7%</span></div>
<div class="hr"><span class="htick">AVES</span><span class="hname">Avantis EM Value</span><div class="hbw"><div style="height:5px;width:41%;background-color:var(--red);border-radius:1px"></div></div><span class="hpct">6.6%</span></div>
</div>
<div class="hd-foot"><span>Two-account strategy: deep-factor global in Roth + harvest-optimized value in Wealthfront taxable.</span></div>
</div>
<div class="hd-card opt" style="margin-bottom:1rem">
  <div class="hd-head th-opt">
    <div><div class="hd-hl wh">The Full Build — Taxable sleeve</div><div class="hd-name wh">6 funds · taxable, TLH-enabled</div></div>
  </div>
  <div class="hg"><div class="hg-lbl">US equity — 50%</div>
<div class="hr"><span class="htick">AVUS</span><span class="hname">Avantis US Equity</span><div class="hbw"><div style="height:5px;width:100%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">30%</span></div>
<div class="hr"><span class="htick">AVUV</span><span class="hname">Avantis US Small Cap Value</span><div class="hbw"><div style="height:5px;width:75%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">12%</span></div>
<div class="hr"><span class="htick">VTI</span><span class="hname">Vanguard Total Stock Market</span><div class="hbw"><div style="height:5px;width:50%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">8%</span></div>
</div>
<div class="hg"><div class="hg-lbl">Intl developed — 30%</div>
<div class="hr"><span class="htick">AVDE</span><span class="hname">Avantis Intl Equity</span><div class="hbw"><div style="height:5px;width:100%;background-color:var(--gold);border-radius:1px"></div></div><span class="hpct">25%</span></div>
<div class="hr"><span class="htick">VXUS</span><span class="hname">Vanguard Total International</span><div class="hbw"><div style="height:5px;width:31%;background-color:var(--gold);border-radius:1px"></div></div><span class="hpct">5%</span></div>
</div>
<div class="hg"><div class="hg-lbl">Emerging markets — 20%</div>
<div class="hr"><span class="htick">AVEM</span><span class="hname">Avantis EM Equity</span><div class="hbw"><div style="height:5px;width:100%;background-color:var(--red);border-radius:1px"></div></div><span class="hpct">20%</span></div>
</div>
<div class="hd-foot"><span>Six-fund taxable portfolio designed for Wealthfront tax-loss harvesting; AVUV/DFSV harvest pair. Hold in a taxable brokerage.</span></div>
</div>
<div class="hd-card opt" style="margin-bottom:1rem">
  <div class="hd-head th-orig">
    <div><div class="hd-hl wh">Deep-Factor 13-Fund Dual-Manager</div><div class="hd-name wh">13 funds · Roth · DFA+Avantis split</div></div>
  </div>
  <div class="hg"><div class="hg-lbl">US equity — 50%</div>
<div class="hr"><span class="htick">AVUS</span><span class="hname">Avantis US Equity</span><div class="hbw"><div style="height:5px;width:62%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">10%</span></div>
<div class="hr"><span class="htick">DFAU</span><span class="hname">DFA US Equity Market</span><div class="hbw"><div style="height:5px;width:44%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">7%</span></div>
<div class="hr"><span class="htick">DFUV</span><span class="hname">DFA US Marketwide Value</span><div class="hbw"><div style="height:5px;width:50%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">8%</span></div>
<div class="hr"><span class="htick">AVLV</span><span class="hname">Avantis US Large Cap Value</span><div class="hbw"><div style="height:5px;width:44%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">7%</span></div>
<div class="hr"><span class="htick">AVUV</span><span class="hname">Avantis US Small Cap Value</span><div class="hbw"><div style="height:5px;width:62%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">10%</span></div>
<div class="hr"><span class="htick">DFSV</span><span class="hname">DFA US Small Cap Value</span><div class="hbw"><div style="height:5px;width:50%;background-color:var(--teal);border-radius:1px"></div></div><span class="hpct">8%</span></div>
</div>
<div class="hg"><div class="hg-lbl">Intl developed — 30%</div>
<div class="hr"><span class="htick">AVDE</span><span class="hname">Avantis Intl Equity</span><div class="hbw"><div style="height:5px;width:38%;background-color:var(--gold);border-radius:1px"></div></div><span class="hpct">6%</span></div>
<div class="hr"><span class="htick">DFAI</span><span class="hname">DFA International Core</span><div class="hbw"><div style="height:5px;width:38%;background-color:var(--gold);border-radius:1px"></div></div><span class="hpct">6%</span></div>
<div class="hr"><span class="htick">AVDV</span><span class="hname">Avantis Intl Small Cap Value</span><div class="hbw"><div style="height:5px;width:62%;background-color:var(--gold);border-radius:1px"></div></div><span class="hpct">10%</span></div>
<div class="hr"><span class="htick">DISV</span><span class="hname">DFA Intl Small Cap Value</span><div class="hbw"><div style="height:5px;width:50%;background-color:var(--gold);border-radius:1px"></div></div><span class="hpct">8%</span></div>
</div>
<div class="hg"><div class="hg-lbl">Emerging markets — 20%</div>
<div class="hr"><span class="htick">AVEM</span><span class="hname">Avantis EM Equity</span><div class="hbw"><div style="height:5px;width:31%;background-color:var(--red);border-radius:1px"></div></div><span class="hpct">5%</span></div>
<div class="hr"><span class="htick">DFAE</span><span class="hname">DFA Emerging Markets Core</span><div class="hbw"><div style="height:5px;width:31%;background-color:var(--red);border-radius:1px"></div></div><span class="hpct">5%</span></div>
<div class="hr"><span class="htick">AVES</span><span class="hname">Avantis EM Value</span><div class="hbw"><div style="height:5px;width:62%;background-color:var(--red);border-radius:1px"></div></div><span class="hpct">10%</span></div>
</div>
<div class="hd-foot"><span>Deepest factor tilt with a DFA+Avantis dual-manager split for resilience. More funds to maintain than the 11-fund build.</span></div>
</div>

<div class="sh"><span class="sn">1b</span><span class="st">Return Decomposition — All Portfolios with Building Blocks</span><div class="sr"></div></div>

<div class="ret-rows">
  <div class="rcat-h">— Original scenarios (A–E) —</div>
  <div class="rrow"><span class="rl" style="font-weight:500">Orig-C: the Roth sleeve alone (Roth)<span>Pure deep factor · 7.23% gross − 0.256% ER</span></span><div class="rt"><div class="rb" style="width:86%;background:#1a6a55"><span class="rbl">7.23g → −0.26ER</span></div></div><span class="rv">6.97% · $741K</span></div>
  <div class="rrow"><span class="rl">Orig-A: the Roth sleeve + the Taxable sleeve with TLH<span>the Roth sleeve net 6.97% + the Taxable sleeve TLH net 6.29% / 2</span></span><div class="rt"><div class="rb" style="width:80%;background:#3d7a65"><span class="rbl">blend of 6.97 + 6.29</span></div></div><span class="rv">6.63% · $652K</span></div>
  <div class="rrow"><span class="rl">Orig-B: the Roth sleeve + the Taxable sleeve no TLH<span>the Roth sleeve net 6.97% + the Taxable sleeve noTLH net 5.74% / 2</span></span><div class="rt"><div class="rb" style="width:76%;background:#607868"><span class="rbl">blend of 6.97 + 5.74</span></div></div><span class="rv">6.36% · $588K</span></div>
  <div class="rrow"><span class="rl">Orig-D: the Taxable sleeve TLH alone<span>5.90 gross − 0.16 ER − 0.25 WF + 0.80 TLH</span></span><div class="rt"><div class="rb" style="width:75%;background:#4a2080"><span class="rbl">5.90g → ER+WF → +0.80 TLH</span></div></div><span class="rv">6.29% · $573K</span></div>
  <div class="rrow"><span class="rl">Orig-E: the Taxable sleeve no TLH<span>5.90 gross − 0.16 ER</span></span><div class="rt"><div class="rb" style="width:68%;background:#706b80"><span class="rbl" style="color:#3b3930">5.74 net · no TLH</span></div></div><span class="rv">5.74% · $466K</span></div>

  <div class="rcat-h">— Optimized scenarios (A–E) with AVUV in Wealthfront —</div>
  <div class="rrow"><span class="rl" style="font-weight:500;color:var(--teal)">Roth-Forward (Avantis/DFA): Roth sleeve (opt) alone (Roth)<span>DFAT replaces DFSV+AVUV · 7.08% gross</span></span><div class="rt"><div class="rb" style="width:84%;background:#2d8a6a"><span class="rbl">7.08g → −0.25ER</span></div></div><span class="rv" style="color:var(--teal)">6.84% · $705K</span></div>
  <div class="rrow"><span class="rl" style="color:var(--teal)">Avantis/DFA Blend (TLH pair): Roth sleeve (opt) + Taxable sleeve (opt) TLH<span>Roth sleeve (opt) net 6.84% + Taxable sleeve (opt) TLH 6.64% / 2</span></span><div class="rt"><div class="rb" style="width:83%;background:#1a6a55"><span class="rbl">blend of 6.84 + 6.67</span></div></div><span class="rv" style="color:var(--teal)">6.74% · $679K <span class="badge bg">+$31K</span></span></div>
  <div class="rrow"><span class="rl" style="color:var(--teal)">Avantis Value Taxable+TLH: Taxable sleeve (opt) TLH alone<span>+AVUV: 6.10g − 0.17ER − 0.25WF + 1.05TLH − 0.01div</span></span><div class="rt"><div class="rb" style="width:82%;background:#3d2e7a"><span class="rbl">6.10g → fees → +1.05 TLH</span></div></div><span class="rv" style="color:var(--teal)">6.64% · $654K <span class="badge bg">+$89K</span></span></div>
  <div class="rrow"><span class="rl">Avantis/DFA Blend (no TLH): Roth sleeve (opt) + Taxable sleeve (opt) no TLH<span>Roth sleeve (opt) net 6.84% + Taxable sleeve (opt) noTLH 5.92% / 2</span></span><div class="rt"><div class="rb" style="width:78%;background:#607868"><span class="rbl">blend of 6.84 + 5.92</span></div></div><span class="rv">6.38% · $593K</span></div>
  <div class="rrow"><span class="rl">Avantis Value (no TLH): Taxable sleeve (opt) no TLH<span>6.10 gross − 0.17 ER</span></span><div class="rt"><div class="rb" style="width:70%;background:#504b60"><span class="rbl">5.92 net · no TLH</span></div></div><span class="rv">5.92% · $499K <span class="badge bg">+$33K</span></span></div>

  <div class="rcat-h">— Intl-tilt variant v1 (only the Roth sleeve tilted) · 50/30/20 in the Roth sleeve, the Taxable sleeve unchanged —</div>
  <div class="rrow"><span class="rl" style="color:var(--orange)">Roth-Forward Simple: intl-tilt Roth sleeve alone (Roth)<span>Higher intl/EM for valuation case · 7.22% gross</span></span><div class="rt"><div class="rb" style="width:87%;background:#7a3000"><span class="rbl">7.22g → −0.24ER</span></div></div><span class="rv" style="color:var(--orange)">6.98% · $743K</span></div>

  <div class="rcat-h">— Deep-Factor 13-Fund Dual-Manager standalone (Roth-only optimal · no Wealthfront ever) —</div>
  <div class="rrow"><span class="rl" style="color:var(--teal)">Deep-Factor 13-Fund Dual-Manager: standalone Roth optimal<span>13 funds · DFA/Avantis blend · deeper SCV (AVUV+DFSV 18%) · uses TLH alternates freely</span></span><div class="rt"><div class="rb" style="width:88%;background:#28a07a"><span class="rbl">7.36g → −0.27ER</span></div></div><span class="rv" style="color:var(--teal)">7.09% · $775K</span></div>
  <div class="rrow"><span class="rl" style="color:var(--orange)">Intl-A: intl-tilt Roth sleeve + optimized Taxable sleeve TLH<span>Intl the Roth sleeve + unchanged the Taxable sleeve · blend 6.98 + 6.67</span></span><div class="rt"><div class="rb" style="width:85%;background:#a64200"><span class="rbl">blend of 6.98 + 6.67</span></div></div><span class="rv" style="color:var(--orange)">6.81% · $693K</span></div>

  <div class="rcat-h">— Intl-tilt v2 (BOTH the Roth sleeve and the Taxable sleeve tilted) · 50/30/20 in both accounts ★ —</div>
  <div class="rrow"><span class="rl" style="color:var(--accent-primary);font-weight:600">Taxable-Only Harvest-Optimized Value ★: intl-tilt Taxable sleeve TLH alone (taxable)<span>BEST standalone · 6.52g − 0.20ER − 0.25WF + 1.10TLH − 0.01div</span></span><div class="rt"><div class="rb" style="width:90%;background:#5a2400"><span class="rbl">6.52g → fees → +1.10 TLH</span></div></div><span class="rv" style="color:var(--accent-primary);font-weight:600">7.01% · $752K <span class="badge bor">+$98K vs Avantis Value Taxable+TLH</span></span></div>
  <div class="rrow"><span class="rl" style="color:var(--accent-primary);font-weight:600">The Full Build ★: intl-tilt Roth sleeve + intl-tilt Taxable sleeve TLH<span>BEST combined · blend 6.98 + 7.01</span></span><div class="rt"><div class="rb" style="width:89%;background:#7a3000"><span class="rbl">blend of 6.98 + 7.01</span></div></div><span class="rv" style="color:var(--accent-primary);font-weight:600">7.00% · $749K <span class="badge bor">+$56K vs Intl-A</span></span></div>
  <div class="rrow"><span class="rl" style="color:var(--orange)">Avantis Global Value 50/30/20 (no TLH): intl-tilt Taxable sleeve no TLH alone<span>6.52g − 0.20ER − 0.01div · no TLH</span></span><div class="rt"><div class="rb" style="width:79%;background:#a64200"><span class="rbl">6.31 net · no TLH</span></div></div><span class="rv" style="color:var(--orange)">6.31% · $578K <span class="badge bor">+$79K vs Avantis Value (no TLH)</span></span></div>
  <div class="rrow"><span class="rl" style="color:var(--orange)">Deep-Factor Global 50/30/20 (no TLH): intl-tilt Roth sleeve + intl-tilt Taxable sleeve no TLH<span>blend 6.98 + 6.31</span></span><div class="rt"><div class="rb" style="width:83%;background:#c15e20"><span class="rbl">blend of 6.98 + 6.31</span></div></div><span class="rv" style="color:var(--orange)">6.65% · $657K</span></div>

  <div class="rcat-h">— Multi-ETF popular portfolios —</div>
  <div class="rrow"><span class="rl">Merriman Ultimate 10-fund (100% eq)<span>Equal slices across factor/geo · ER ~0.18%</span></span><div class="rt"><div class="rb" style="width:75%;background:#3b7030"><span class="rbl">6.40g → −0.18ER</span></div></div><span class="rv">6.22% · $559K</span></div>
  <div class="rrow"><span class="rl">Swedroe 5-Fund Factor<span>VTI+VXUS base + AVUV+AVDV+AVES tilt</span></span><div class="rt"><div class="rb" style="width:72%;background:#4a7838"><span class="rbl">6.17g → −0.15ER</span></div></div><span class="rv">6.02% · $518K</span></div>
  <div class="rrow"><span class="rl">Bogleheads 3-Fund<span>VTI 60% + VXUS 30% + BND 10%</span></span><div class="rt"><div class="rb" style="width:60%;background:#888780"><span class="rbl" style="color:var(--ink)">5.10g → −0.04ER</span></div></div><span class="rv">5.06% · $360K</span></div>
  <div class="rrow"><span class="rl">Ferri Core-4<span>VTI+VXUS+VNQ+BND · 80% eq/20% bonds</span></span><div class="rt"><div class="rb" style="width:60%;background:#9a8a7a"><span class="rbl" style="color:var(--ink)">5.10g → −0.05ER</span></div></div><span class="rv">5.05% · $359K</span></div>
  <div class="rrow"><span class="rl warn">Golden Butterfly<span>20% each: VTI·AVUV·TLT·BIL·GLD · 40% eq</span></span><div class="rt"><div class="rb" style="width:51%;background:#b0a878"><span class="rbl" style="color:var(--ink)">4.40g → −0.13ER</span></div></div><span class="rv warn">4.27% · $266K</span></div>

  <div class="rcat-h">— Single-fund equity alternatives —</div>
  <div class="rrow"><span class="rl">AVGE — Avantis All Equity<span>Factor-tilted global · 0.23% ER</span></span><div class="rt"><div class="rb" style="width:71%;background:#555048"><span class="rbl">6.20g → −0.23ER</span></div></div><span class="rv">5.97% · $508K</span></div>
  <div class="rrow"><span class="rl">DFAW — DFA World Equity<span>Mild DFA global tilt · 0.25% ER</span></span><div class="rt"><div class="rb" style="width:68%;background:#706b62"><span class="rbl">5.90g → −0.25ER</span></div></div><span class="rv">5.65% · $451K</span></div>
  <div class="rrow"><span class="rl">VT — Vanguard Total World<span>Pure market cap · 0.07% ER</span></span><div class="rt"><div class="rb" style="width:60%;background:#888780"><span class="rbl" style="color:var(--ink)">5.10g → −0.07ER</span></div></div><span class="rv">5.03% · $356K</span></div>

  <div class="rcat-h">— Portfolio variant candidates (α–ζ · see §1bᶜ) —</div>
  <div class="rrow"><span class="rl" style="color:var(--orange);font-weight:600">Intl-Tilt 50/30/20 — Intl-tilt (= The Full Build) <span class="badge bor">adopt</span><span>50/30/20 in both the Roth sleeve &amp; the Taxable sleeve · same as baseline</span></span><div class="rt"><div class="rb" style="width:87%;background:#7a3000"><span class="rbl">6.87g → −0.20 + 1.10TLH blended</span></div></div><span class="rv" style="color:var(--accent-primary);font-weight:600">7.00% · $749K</span></div>
  <div class="rrow"><span class="rl">Concentrated Small-Value (rejected) <span class="badge br">reject</span><span>40% SCV (DFAT+AVUV) · σ 26%</span></span><div class="rt"><div class="rb" style="width:86%;background:#852020"><span class="rbl">7.01g → −0.24ER</span></div></div><span class="rv" style="color:var(--red)">6.92% · $726K</span></div>
  <div class="rrow"><span class="rl">Two-Fund Deep Value (DFUV+AVDV) <span class="badge ba">option</span><span>60% DFUV + 40% AVDV · no EM</span></span><div class="rt"><div class="rb" style="width:85%;background:#a85818"><span class="rbl">7.10g → −0.27ER</span></div></div><span class="rv">6.83% · $703K</span></div>
  <div class="rrow"><span class="rl">Deep-Factor + Momentum overlay (optimized Roth sleeve + QMOM) <span class="badge ba">marginal</span><span>95% optimized Roth sleeve + 5% QMOM momentum</span></span><div class="rt"><div class="rb" style="width:85%;background:#8a5010"><span class="rbl">7.04g → −0.25ER</span></div></div><span class="rv">6.79% · $692K</span></div>
  <div class="rrow"><span class="rl" style="color:var(--teal)">Avantis-Only Factor (PWL-style) <span class="badge bg">alternative</span><span>5-fund DFA-avoidant · VTI+VXUS+AVUV+AVDV+AVES</span></span><div class="rt"><div class="rb" style="width:82%;background:#2d8a6a"><span class="rbl">6.79g → −0.20ER</span></div></div><span class="rv" style="color:var(--teal)">6.59% · $642K</span></div>
  <div class="rrow"><span class="rl warn">Larry Portfolio 30/70 (rejected) <span class="badge br">reject</span><span>30% AVUV + 70% BND · vol 8%, wrong horizon</span></span><div class="rt"><div class="rb" style="width:66%;background:#6a1f1f"><span class="rbl">5.61g → −0.10ER</span></div></div><span class="rv" style="color:var(--red)">5.51% · $427K</span></div>

  <div class="rcat-h">— 401k mutual-fund-only portfolios (the investor's specific menu) —</div>
  <div class="rrow"><span class="rl" style="color:var(--blue)">401k-A · Clean Factor ★ <span class="badge bg">recommended</span><span>50/30/20 · FSKAX 35+DFSTX 10+FSMDX 5+FSPSX 30+FPADX 20</span></span><div class="rt"><div class="rb" style="width:71%;background:#3878cc"><span class="rbl">5.97g → −0.05ER</span></div></div><span class="rv" style="color:var(--blue)">5.91% · $497K</span></div>
  <div class="rrow"><span class="rl">401k-B · Mini intl-tilt Roth sleeve (active) <span class="badge ba">marginal</span><span>50/30/20 · 9 funds · uses high-ER actives PEQSX/APHKX/FKEMX</span></span><div class="rt"><div class="rb" style="width:74%;background:#5fa0e0"><span class="rbl">6.22g → −0.28ER</span></div></div><span class="rv">5.94% · $503K</span></div>
  <div class="rrow"><span class="rl">401k-C · Pure 3-Fund <span class="badge bg">simplest</span><span>50/30/20 · FSKAX 50+FSPSX 30+FPADX 20 · 0.03% ER</span></span><div class="rt"><div class="rb" style="width:67%;background:#90b8d8"><span class="rbl">5.64g → −0.03ER</span></div></div><span class="rv">5.61% · $444K</span></div>

  <div class="rcat-h">— Target date funds —</div>
  <div class="rrow"><span class="rl warn">FFLEX / FFIJX / VLXVX / VTTSX<span>All ~90% eq / 10% bonds · 0.08–0.12% ER</span></span><div class="rt"><div class="rb" style="width:52%;background:#9a7124"><span class="rbl">~4.40g → ER + bond drag</span></div></div><span class="rv warn">~4.32% · $271K</span></div>
  <div class="rrow"><span class="rl no">FFSFX — Fidelity active 2065<span>~89% eq · active mgmt · ~0.75% ER</span></span><div class="rt"><div class="rb" style="width:41%;background:#852020"><span class="rbl">4.20g → −0.75ER</span></div></div><span class="rv no">3.45% · $194K</span></div>
</div>

<!-- 1c FULL COMPARISON MATRIX -->

<div class="sh"><span class="sn">1c</span><span class="st">Full Comparison Matrix — All Portfolios</span><div class="sr"></div></div>
<div style="overflow-x:auto">
<table class="ctable">
  <thead><tr>
    <th>Portfolio / Scenario</th><th>Eq%</th><th>Factor</th><th>ER</th><th>TLH</th><th>Funds</th><th>Gross</th><th>Net</th><th>$50k→40yr</th><th>vs The Full Build</th>
  </tr></thead>
  <tbody>
    <tr class="tbl-cat"><td colspan="10">— Intl-tilt v2 (both the Roth sleeve and the Taxable sleeve tilted 50/30/20) ★ new recommended —</td></tr>
    <tr class="rec"><td><strong>The Full Build: intl-tilt Roth sleeve + intl-tilt Taxable sleeve TLH</strong></td><td class="mono">100%</td><td>Deep+intl OW</td><td class="mono">~0.22%</td><td class="yn">Daily</td><td>17</td><td class="mono">6.87%</td><td class="mono" style="color:var(--accent-primary);font-weight:600">7.00%</td><td class="mono" style="color:var(--accent-primary);font-weight:600">$749K</td><td class="mono d-eq">— (baseline)</td></tr>
    <tr class="intl-row"><td><span style="color:var(--accent-primary)">★★</span> Taxable-Only Harvest-Optimized Value: intl-tilt Taxable sleeve TLH alone</td><td class="mono">100%</td><td>Mild+SCV+intl</td><td class="mono">0.204%</td><td class="yn">Daily</td><td>6</td><td class="mono">6.52%</td><td class="mono" style="color:var(--accent-primary);font-weight:600">7.01%</td><td class="mono" style="color:var(--accent-primary);font-weight:600">$752K</td><td class="mono d-up">+$26K</td></tr>
    <tr class="intl-row"><td>Deep-Factor Global 50/30/20 (no TLH): intl-tilt Roth sleeve + intl-tilt Taxable sleeve no TLH</td><td class="mono">100%</td><td>Deep+intl OW</td><td class="mono">~0.22%</td><td class="no">No</td><td>17</td><td class="mono">6.87%</td><td class="mono">6.65%</td><td class="mono">$657K</td><td class="mono d-dn">−$112K</td></tr>
    <tr class="intl-row"><td>Avantis Global Value 50/30/20 (no TLH): intl-tilt Taxable sleeve no TLH alone</td><td class="mono">100%</td><td>Mild+SCV+intl</td><td class="mono">0.204%</td><td class="no">No</td><td>6</td><td class="mono">6.52%</td><td class="mono">6.31%</td><td class="mono">$578K</td><td class="mono d-dn">−$191K</td></tr>

    <tr class="tbl-cat"><td colspan="10">— Intl-tilt v1 (only the Roth sleeve tilted · the Taxable sleeve unchanged at 64/28/8) —</td></tr>
    <tr class="intl-row"><td><span style="color:var(--orange)">★</span> Roth-Forward Simple: intl-tilt Roth sleeve alone (Roth only)</td><td class="mono">100%</td><td>Deep+intl OW</td><td class="mono">0.244%</td><td class="no">No</td><td>11</td><td class="mono">7.22%</td><td class="mono" style="color:var(--orange)">6.98%</td><td class="mono" style="color:var(--orange)">$743K</td><td class="mono d-dn">−$27K</td></tr>
    <tr class="intl-row"><td><span style="color:var(--teal)">✓</span> Deep-Factor 13-Fund Dual-Manager (standalone Roth · no Wealthfront)</td><td class="mono">100%</td><td>Deep · AVUV+DFSV 18%</td><td class="mono">0.266%</td><td class="no">No</td><td>13</td><td class="mono">7.36%</td><td class="mono yn">7.09%</td><td class="mono yn">$775K</td><td class="mono d-up">+$32K vs Roth-Forward Simple</td></tr>
    <tr class="intl-row"><td>Intl-A: intl-tilt Roth sleeve + optimized Taxable sleeve TLH</td><td class="mono">100%</td><td>Deep+intl OW</td><td class="mono">~0.21%</td><td class="yn">Daily</td><td>17</td><td class="mono">6.66%</td><td class="mono">6.81%</td><td class="mono">$693K</td><td class="mono d-dn">−$68K</td></tr>
    <tr class="intl-row"><td>Intl-B: intl-tilt Roth sleeve + optimized Taxable sleeve no TLH</td><td class="mono">100%</td><td>Deep+intl OW</td><td class="mono">~0.21%</td><td class="no">No</td><td>17</td><td class="mono">6.66%</td><td class="mono">6.45%</td><td class="mono">$605K</td><td class="mono d-dn">−$164K</td></tr>

    <tr class="tbl-cat"><td colspan="10">— Optimized Roth/Taxable sleeves scenarios (AVUV in WF · no intl tilt) —</td></tr>
    <tr class="opt-row"><td>Avantis/DFA Blend (TLH pair): Roth sleeve (opt) + Taxable sleeve (opt) TLH</td><td class="mono">100%</td><td>Deep+SCV</td><td class="mono">~0.21%</td><td class="yn">Daily</td><td>17</td><td class="mono">6.59%</td><td class="mono">6.74%</td><td class="mono">$679K</td><td class="mono d-dn">−$86K</td></tr>
    <tr class="opt-row"><td>Avantis/DFA Blend (no TLH): Roth sleeve (opt) + Taxable sleeve (opt) no TLH</td><td class="mono">100%</td><td>Deep+SCV</td><td class="mono">~0.21%</td><td class="no">No</td><td>17</td><td class="mono">6.59%</td><td class="mono">6.38%</td><td class="mono">$593K</td><td class="mono d-dn">−$176K</td></tr>
    <tr class="opt-row"><td>Roth-Forward (Avantis/DFA): Roth sleeve (opt) alone</td><td class="mono">100%</td><td>Deep (soft SCV)</td><td class="mono">0.245%</td><td class="no">No</td><td>11</td><td class="mono">7.08%</td><td class="mono">6.84%</td><td class="mono">$705K</td><td class="mono d-dn">−$64K</td></tr>
    <tr class="opt-row"><td>Avantis Value Taxable+TLH: Taxable sleeve (opt) TLH alone</td><td class="mono">100%</td><td>Mild+SCV</td><td class="mono">~0.17%</td><td class="yn">Daily</td><td>6</td><td class="mono">6.10%</td><td class="mono">6.64%</td><td class="mono">$654K</td><td class="mono d-dn">−$107K</td></tr>
    <tr class="opt-row"><td>Avantis Value (no TLH): Taxable sleeve (opt) no TLH alone</td><td class="mono">100%</td><td>Mild+SCV</td><td class="mono">0.173%</td><td class="no">No</td><td>6</td><td class="mono">6.10%</td><td class="mono">5.92%</td><td class="mono">$499K</td><td class="mono d-dn">−$270K</td></tr>

    <tr class="tbl-cat"><td colspan="10">— Original Roth/Taxable sleeves scenarios (reference · pre AVUV-discovery) —</td></tr>
    <tr><td>Orig-A: the Roth sleeve + the Taxable sleeve TLH (original)</td><td class="mono">100%</td><td>Deep+SCV</td><td class="mono">~0.21%</td><td class="yn">Daily</td><td>17</td><td class="mono">6.56%</td><td class="mono">6.63%</td><td class="mono">$652K</td><td class="mono d-dn">−$117K</td></tr>
    <tr><td>Orig-B: the Roth sleeve + the Taxable sleeve no TLH (original)</td><td class="mono">100%</td><td>Deep+SCV</td><td class="mono">~0.21%</td><td class="no">No</td><td>17</td><td class="mono">6.56%</td><td class="mono">6.36%</td><td class="mono">$588K</td><td class="mono d-dn">−$181K</td></tr>
    <tr><td>Orig-C: the Roth sleeve alone (original)</td><td class="mono">100%</td><td>Deep+SCV full</td><td class="mono">0.256%</td><td class="no">No</td><td>12</td><td class="mono">7.23%</td><td class="mono">6.97%</td><td class="mono">$741K</td><td class="mono d-dn">−$28K</td></tr>
    <tr><td>Orig-D: the Taxable sleeve TLH alone (original)</td><td class="mono">100%</td><td>Mild only</td><td class="mono">~0.16%</td><td class="yn">Daily</td><td>5</td><td class="mono">5.90%</td><td class="mono">6.19%</td><td class="mono">$573K</td><td class="mono d-dn">−$196K</td></tr>
    <tr><td>Orig-E: the Taxable sleeve no TLH alone (original)</td><td class="mono">100%</td><td>Mild only</td><td class="mono">~0.16%</td><td class="no">No</td><td>5</td><td class="mono">5.90%</td><td class="mono">5.74%</td><td class="mono">$466K</td><td class="mono d-dn">−$303K</td></tr>

    <tr class="tbl-cat"><td colspan="10">— 401k mutual-fund-only portfolios (the investor's specific menu) —</td></tr>
    <tr class="multi"><td><strong>401k-A · Clean Factor ★</strong> (50/30/20 intl-tilt: FSKAX+DFSTX+FSMDX+FSPSX+FPADX)</td><td class="mono">100%</td><td>Mild SCV</td><td class="mono yn">0.05%</td><td class="no">No</td><td>5</td><td class="mono">5.97%</td><td class="mono">5.91%</td><td class="mono">$497K</td><td class="mono d-dn">−$252K</td></tr>
    <tr class="multi"><td>401k-B · Mini intl-tilt Roth sleeve active (50/30/20 with PEQSX+APHKX+FKEMX)</td><td class="mono">100%</td><td>Mod V+SC</td><td class="mono warn">0.28%</td><td class="no">No</td><td>9</td><td class="mono">6.22%</td><td class="mono">5.94%</td><td class="mono">$503K</td><td class="mono d-dn">−$246K</td></tr>
    <tr class="multi"><td>401k-C · Pure 3-Fund (50/30/20: FSKAX+FSPSX+FPADX)</td><td class="mono">100%</td><td>None</td><td class="mono yn">0.03%</td><td class="no">No</td><td>3</td><td class="mono">5.64%</td><td class="mono">5.61%</td><td class="mono">$444K</td><td class="mono d-dn">−$305K</td></tr>
    
    <tr class="tbl-cat"><td colspan="10">— Multi-ETF popular portfolios —</td></tr>
    <tr class="multi"><td>Merriman Ultimate (100% equity, 10 funds)</td><td class="mono">100%</td><td>Strong V+SC</td><td class="mono">~0.18%</td><td class="no">No</td><td>10</td><td class="mono">6.40%</td><td class="mono" style="color:var(--green)">6.22%</td><td class="mono" style="color:var(--green)">$559K</td><td class="mono d-dn">−$210K</td></tr>
    <tr class="multi"><td>Swedroe 5-Fund Factor</td><td class="mono">100%</td><td>Moderate SC</td><td class="mono">~0.15%</td><td class="no">No</td><td>5</td><td class="mono">6.17%</td><td class="mono" style="color:var(--green)">6.02%</td><td class="mono" style="color:var(--green)">$518K</td><td class="mono d-dn">−$251K</td></tr>
    <tr class="multi"><td>Bogleheads Three-Fund</td><td class="mono">90%</td><td>None</td><td class="mono">~0.04%</td><td class="no">No</td><td>3</td><td class="mono">5.10%</td><td class="mono">5.06%</td><td class="mono">$360K</td><td class="mono d-dn">−$409K</td></tr>
    <tr class="multi"><td>Ferri Core-4</td><td class="mono">80%</td><td>None</td><td class="mono">~0.05%</td><td class="no">No</td><td>4</td><td class="mono">5.10%</td><td class="mono">5.05%</td><td class="mono">$359K</td><td class="mono d-dn">−$410K</td></tr>
    <tr class="multi"><td>Golden Butterfly (low-vol)</td><td class="mono">40%</td><td>Mild SCV</td><td class="mono">~0.13%</td><td class="no">No</td><td>5</td><td class="mono">4.40%</td><td class="mono warn">4.27%</td><td class="mono warn">$266K</td><td class="mono d-dn">−$503K</td></tr>

    <tr class="tbl-cat"><td colspan="10">— Variant candidates (α–ζ · see §1bᶜ) —</td></tr>
    <tr class="multi"><td><span style="color:var(--orange)">✓</span> Intl-Tilt 50/30/20 — Intl-tilt (adopted; same as The Full Build)</td><td class="mono">100%</td><td>Deep+intl OW</td><td class="mono">0.22%</td><td class="yn">Daily</td><td>17</td><td class="mono">6.87%</td><td class="mono" style="color:var(--accent-primary)">7.00%</td><td class="mono" style="color:var(--accent-primary)">$749K</td><td class="mono d-eq">— (baseline)</td></tr>
    <tr class="multi"><td><span style="color:var(--teal)">✓</span> Avantis-Only Factor (PWL-style) (5-fund)</td><td class="mono">100%</td><td>Mod V+SC</td><td class="mono">0.20%</td><td class="no">No</td><td>5</td><td class="mono">6.79%</td><td class="mono">6.59%</td><td class="mono">$642K</td><td class="mono d-dn">−$127K</td></tr>
    <tr class="multi"><td><span style="color:var(--amber)">−</span> Two-Fund Deep Value (DFUV+AVDV)</td><td class="mono">100%</td><td>Deep V + SC intl</td><td class="mono">0.27%</td><td class="no">No</td><td>2</td><td class="mono">7.10%</td><td class="mono">6.83%</td><td class="mono">$703K</td><td class="mono d-dn">−$66K</td></tr>
    <tr class="multi"><td><span style="color:var(--amber)">−</span> Deep-Factor + Momentum overlay (optimized Roth sleeve + QMOM)</td><td class="mono">100%</td><td>Deep V+M</td><td class="mono">0.25%</td><td class="no">No</td><td>12</td><td class="mono">7.04%</td><td class="mono">6.79%</td><td class="mono">$692K</td><td class="mono d-dn">−$77K</td></tr>
    <tr class="multi"><td><span style="color:var(--red)">✗</span> Concentrated Small-Value (rejected) (40% SCV)</td><td class="mono">100%</td><td>Very deep SCV</td><td class="mono">0.24%</td><td class="no">No</td><td>11</td><td class="mono">7.01%</td><td class="mono">6.92%</td><td class="mono">$726K</td><td class="mono d-dn">−$43K</td></tr>
    <tr class="multi"><td><span style="color:var(--red)">✗</span> Larry Portfolio 30/70 (rejected) (30% SCV / 70% bonds)</td><td class="mono warn">30%</td><td>Concentrated SCV</td><td class="mono">0.10%</td><td class="no">No</td><td>2</td><td class="mono">5.61%</td><td class="mono">5.51%</td><td class="mono warn">$427K</td><td class="mono d-dn">−$342K</td></tr>

    <tr class="tbl-cat"><td colspan="10">— Single-fund equity —</td></tr>
    <tr><td>AVGE</td><td class="mono">100%</td><td>Moderate</td><td class="mono">0.23%</td><td class="no">No</td><td>1</td><td class="mono">6.20%</td><td class="mono">5.97%</td><td class="mono">$508K</td><td class="mono d-dn">−$261K</td></tr>
    <tr><td>DFAW</td><td class="mono">100%</td><td>Mild</td><td class="mono">0.25%</td><td class="no">No</td><td>1</td><td class="mono">5.90%</td><td class="mono">5.65%</td><td class="mono">$451K</td><td class="mono d-dn">−$298K</td></tr>
    <tr><td>VT</td><td class="mono">100%</td><td>None</td><td class="mono">0.07%</td><td class="no">No</td><td>1</td><td class="mono">5.10%</td><td class="mono">5.03%</td><td class="mono">$356K</td><td class="mono d-dn">−$413K</td></tr>

    <tr class="tbl-cat"><td colspan="10">— Target date funds —</td></tr>
    <tr class="tdf"><td>FFLEX / FFIJX / VLXVX / VTTSX (index TDFs)</td><td class="mono warn">~90%</td><td>None</td><td class="mono">0.08–0.12%</td><td class="no">No</td><td>1</td><td class="mono">4.40%</td><td class="mono warn">~4.32%</td><td class="mono warn">$271K</td><td class="mono d-dn">−$498K</td></tr>
    <tr><td>FFSFX (active TDF)</td><td class="mono warn">~89%</td><td>Active</td><td class="mono" style="color:var(--red)">~0.75%</td><td class="no">No</td><td>1</td><td class="mono">4.20%</td><td class="mono" style="color:var(--red)">3.45%</td><td class="mono" style="color:var(--red)">$194K</td><td class="mono d-dn">−$575K</td></tr>
  </tbody>
</table>
</div>
<div style="font-size:.58rem;font-family:'JetBrains Mono',monospace;color:var(--ink3);margin-top:.3rem;line-height:1.8">
  Combined scenarios (A/B) assume equal $25K split between the Roth sleeve and the Taxable sleeve.<br>
  the Taxable sleeve net includes: fund ER + 0.25% Wealthfront fee − TLH alpha + AVUV dividend drag (Opt/intl-tilt Taxable sleeve, ~0.009%).<br>
  TLH alpha: original Taxable sleeve = 0.55% blended · optimized Taxable sleeve = 0.70% blended · intl-tilt Taxable sleeve = 0.70% blended (40yr v7.1 honest avg) (higher EM vol adds harvesting opportunities).<br>
  "vs The Full Build" column shows delta vs the new recommended baseline.
</div>

<!-- 2a RISK PROFILES -->

<div class="sh"><span class="sn">2a</span><span class="st">Risk Profiles — Full Comparison</span><div class="sr"></div></div>
<div style="overflow-x:auto">
<table class="rtable">
  <thead><tr>
    <th>Portfolio</th><th>Std dev (σ)</th><th>Max drawdown</th><th>Sharpe†</th><th>Factor risk</th><th>Manager risk</th><th>Behavioural</th><th>Wash-sale</th><th>Glide</th>
  </tr></thead>
  <tbody>
    <tr class="rcat"><td colspan="9">— Intl-tilt v2 scenarios (both the Roth sleeve and the Taxable sleeve tilted 50/30/20) ★ —</td></tr>
    <tr class="rec"><td><strong>The Full Build: intl-tilt Roth sleeve + intl-tilt Taxable sleeve TLH</strong> (recommended)</td><td><span class="pill pill-r">~21.5%</span></td><td><span class="pill pill-r">~57–62%</span></td><td><span class="pill pill-g" style="font-weight:600">0.126</span></td><td><span class="pill pill-a">High · SCV+EM lag risk</span></td><td><span class="pill pill-g">Low · DFA+AVT</span></td><td><span class="pill pill-a">Mod · 17 funds</span></td><td><span class="pill pill-g">Eliminated</span></td><td><span class="pill pill-g">None · 100% eq</span></td></tr>
    <tr class="intl-row"><td><span style="color:var(--accent-primary)">★★</span> Taxable-Only Harvest-Optimized Value: intl-tilt Taxable sleeve TLH alone</td><td><span class="pill pill-b">~17.9%</span></td><td><span class="pill pill-b">~52–58%</span></td><td><span class="pill pill-g" style="font-weight:600;background:#a6d4bf">0.151</span></td><td><span class="pill pill-g">Mild + EM vol</span></td><td><span class="pill pill-a">Mod · AVT-heavy</span></td><td><span class="pill pill-g">Low · 6 funds</span></td><td><span class="pill pill-g">Clean</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="intl-row"><td>Deep-Factor Global 50/30/20 (no TLH): intl-tilt Roth sleeve + intl-tilt Taxable sleeve no TLH</td><td><span class="pill pill-r">~21.5%</span></td><td><span class="pill pill-r">~57–62%</span></td><td><span class="pill pill-b">0.110</span></td><td><span class="pill pill-a">High</span></td><td><span class="pill pill-g">Low</span></td><td><span class="pill pill-a">Mod · 17 funds</span></td><td><span class="pill pill-a">Must manage manually</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="intl-row"><td>Avantis Global Value 50/30/20 (no TLH): intl-tilt Taxable sleeve no TLH alone</td><td><span class="pill pill-b">~17.9%</span></td><td><span class="pill pill-b">~52–58%</span></td><td><span class="pill pill-b">0.112</span></td><td><span class="pill pill-g">Mild + EM vol</span></td><td><span class="pill pill-a">Mod · AVT-heavy</span></td><td><span class="pill pill-g">Low · 6 funds</span></td><td><span class="pill pill-k">Simple manual</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="rcat"><td colspan="9">— Intl-tilt v1 scenarios (only the Roth sleeve tilted · the Taxable sleeve unchanged) —</td></tr>
    <tr class="intl-row"><td>Intl-A: intl-tilt Roth sleeve + optimized Taxable sleeve TLH</td><td><span class="pill pill-r">~21%</span></td><td><span class="pill pill-r">~55–60%</span></td><td><span class="pill pill-g">0.120</span></td><td><span class="pill pill-a">High · higher EM in the Roth sleeve</span></td><td><span class="pill pill-g">Low</span></td><td><span class="pill pill-a">Mod · 17 funds</span></td><td><span class="pill pill-g">Eliminated</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="intl-row"><td>Intl-B: intl-tilt Roth sleeve + optimized Taxable sleeve no TLH</td><td><span class="pill pill-r">~21%</span></td><td><span class="pill pill-r">~55–60%</span></td><td><span class="pill pill-b">0.102</span></td><td><span class="pill pill-a">High</span></td><td><span class="pill pill-g">Low</span></td><td><span class="pill pill-a">Mod · 17 funds</span></td><td><span class="pill pill-a">Manual</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="intl-row"><td><span style="color:var(--orange)">★</span> Roth-Forward Simple: intl-tilt Roth sleeve alone (Roth only)</td><td><span class="pill pill-r">~22%</span></td><td><span class="pill pill-r">~58–64%</span></td><td><span class="pill pill-g">0.122</span></td><td><span class="pill pill-a">High · higher EM</span></td><td><span class="pill pill-g">Low</span></td><td><span class="pill pill-a">Mod · 11 funds</span></td><td><span class="pill pill-g">Clean</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="intl-row"><td><span style="color:var(--teal)">✓</span> Deep-Factor 13-Fund Dual-Manager (standalone Roth)</td><td><span class="pill pill-r">~22.5%</span></td><td><span class="pill pill-r">~58–63%</span></td><td><span class="pill pill-g">0.124</span></td><td><span class="pill pill-r">Very High · 18% pure SCV</span></td><td><span class="pill pill-g">Balanced · DFA/AVT</span></td><td><span class="pill pill-a">Mod · 13 funds</span></td><td><span class="pill pill-k">N/A · no taxable</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="rcat"><td colspan="9">— Optimized Roth/Taxable sleeves scenarios (AVUV in WF · no intl tilt) —</td></tr>
    <tr class="opt-row"><td>Avantis/DFA Blend (TLH pair): Roth sleeve (opt)+Taxable sleeve (opt) TLH</td><td><span class="pill pill-r">~20–22%</span></td><td><span class="pill pill-r">~55–60%</span></td><td><span class="pill pill-g">0.120</span></td><td><span class="pill pill-a">High · SCV lag risk</span></td><td><span class="pill pill-g">Low · DFA+AVT</span></td><td><span class="pill pill-a">Mod · 17 funds</span></td><td><span class="pill pill-g">Eliminated</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="opt-row"><td>Avantis/DFA Blend (no TLH): Roth sleeve (opt)+Taxable sleeve (opt) no TLH</td><td><span class="pill pill-r">~20–22%</span></td><td><span class="pill pill-r">~55–60%</span></td><td><span class="pill pill-b">0.102</span></td><td><span class="pill pill-a">High</span></td><td><span class="pill pill-g">Low</span></td><td><span class="pill pill-a">Mod · 17 funds</span></td><td><span class="pill pill-a">Manual</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="opt-row"><td>Roth-Forward (Avantis/DFA): Roth sleeve (opt) alone</td><td><span class="pill pill-r">~21–22%</span></td><td><span class="pill pill-r">~56–62%</span></td><td><span class="pill pill-g">0.121</span></td><td><span class="pill pill-a">High</span></td><td><span class="pill pill-g">Low</span></td><td><span class="pill pill-a">Mod · 11 funds</span></td><td><span class="pill pill-g">Clean</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="opt-row"><td>Avantis Value Taxable+TLH: Taxable sleeve (opt) TLH alone</td><td><span class="pill pill-b">~16.9%</span></td><td><span class="pill pill-b">~50–55%</span></td><td><span class="pill pill-g">0.149</span></td><td><span class="pill pill-g">Mild+SCV</span></td><td><span class="pill pill-a">Mod · AVT-heavy</span></td><td><span class="pill pill-g">Low · 6 funds</span></td><td><span class="pill pill-g">Clean</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="opt-row"><td>Avantis Value (no TLH): Taxable sleeve (opt) no TLH alone</td><td><span class="pill pill-b">~16.9%</span></td><td><span class="pill pill-b">~50–55%</span></td><td><span class="pill pill-k">0.096</span></td><td><span class="pill pill-g">Mild+SCV</span></td><td><span class="pill pill-a">Mod · AVT-heavy</span></td><td><span class="pill pill-g">Low · 6 funds</span></td><td><span class="pill pill-k">Simple manual</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="rcat"><td colspan="9">— Original Roth/Taxable sleeves scenarios (reference · pre AVUV-discovery) —</td></tr>
    <tr><td>Orig-A: the Roth sleeve + the Taxable sleeve TLH</td><td><span class="pill pill-r">~20–22%</span></td><td><span class="pill pill-r">~55–60%</span></td><td><span class="pill pill-b">0.114</span></td><td><span class="pill pill-a">High</span></td><td><span class="pill pill-g">Low</span></td><td><span class="pill pill-a">Mod · 17 funds</span></td><td><span class="pill pill-r">Conflict (AVUV/DFSV)</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr><td>Orig-B: the Roth sleeve + the Taxable sleeve no TLH</td><td><span class="pill pill-r">~20–22%</span></td><td><span class="pill pill-r">~55–60%</span></td><td><span class="pill pill-k">0.099</span></td><td><span class="pill pill-a">High</span></td><td><span class="pill pill-g">Low</span></td><td><span class="pill pill-a">Mod · 17 funds</span></td><td><span class="pill pill-a">Manual</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr><td>Orig-C: the Roth sleeve alone</td><td><span class="pill pill-r">~21–23%</span></td><td><span class="pill pill-r">~55–62%</span></td><td><span class="pill pill-g">0.124</span></td><td><span class="pill pill-a">High</span></td><td><span class="pill pill-g">Low</span></td><td><span class="pill pill-a">Mod · 12 funds</span></td><td><span class="pill pill-g">Clean (if no the Taxable sleeve)</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr><td>Orig-D: the Taxable sleeve TLH alone</td><td><span class="pill pill-b">~15.5%</span></td><td><span class="pill pill-b">~48–52%</span></td><td><span class="pill pill-b">0.128</span></td><td><span class="pill pill-g">Mild only</span></td><td><span class="pill pill-a">Mod · AVT-heavy</span></td><td><span class="pill pill-g">Low · 5 funds</span></td><td><span class="pill pill-g">Clean</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr><td>Orig-E: the Taxable sleeve no TLH alone</td><td><span class="pill pill-b">~15.5%</span></td><td><span class="pill pill-b">~48–52%</span></td><td><span class="pill pill-k">0.093</span></td><td><span class="pill pill-g">Mild only</span></td><td><span class="pill pill-a">Mod · AVT-heavy</span></td><td><span class="pill pill-g">Low · 5 funds</span></td><td><span class="pill pill-k">Simple manual</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="rcat"><td colspan="9">— 401k mutual-fund-only (the investor's specific menu) —</td></tr>
    <tr class="multi"><td><strong>401k-A · Clean Factor ★</strong></td><td><span class="pill pill-b">~17.5%</span></td><td><span class="pill pill-b">~52%</span></td><td><span class="pill pill-gr">0.092</span></td><td><span class="pill pill-a">Mild · DFSTX</span></td><td><span class="pill pill-g">Low</span></td><td><span class="pill pill-g">Low · 5 funds</span></td><td><span class="pill pill-k">No TLH</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="multi"><td>401k-B · Mini intl-tilt Roth sleeve active</td><td><span class="pill pill-b">~17.8%</span></td><td><span class="pill pill-b">~53%</span></td><td><span class="pill pill-gr">0.092</span></td><td><span class="pill pill-a">Mod · multi</span></td><td><span class="pill pill-a">3 active funds</span></td><td><span class="pill pill-a">Mod · 9 funds</span></td><td><span class="pill pill-k">No TLH</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="multi"><td>401k-C · Pure 3-Fund</td><td><span class="pill pill-b">~16.5%</span></td><td><span class="pill pill-b">~50%</span></td><td><span class="pill pill-k">0.079</span></td><td><span class="pill pill-g">None</span></td><td><span class="pill pill-g">Lowest</span></td><td><span class="pill pill-g">Lowest · 3</span></td><td><span class="pill pill-k">No TLH</span></td><td><span class="pill pill-g">None</span></td></tr>
    
    <tr class="rcat"><td colspan="9">— Multi-ETF popular portfolios —</td></tr>
    <tr class="multi"><td>Merriman Ultimate (100% eq · 10 funds)</td><td><span class="pill pill-r">~20.5%</span></td><td><span class="pill pill-r">~55–60%</span></td><td><span class="pill pill-b">0.094</span></td><td><span class="pill pill-a">High · broad factors</span></td><td><span class="pill pill-gr">Good · mixed</span></td><td><span class="pill pill-a">Mod · 10 funds</span></td><td><span class="pill pill-k">No TLH</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="multi"><td>Swedroe 5-Fund Factor (VTI+VXUS+AVUV+AVDV+AVES)</td><td><span class="pill pill-b">~19.5%</span></td><td><span class="pill pill-b">~53–58%</span></td><td><span class="pill pill-b">0.088</span></td><td><span class="pill pill-a">Mod · SCV tilt</span></td><td><span class="pill pill-a">AVT-heavy</span></td><td><span class="pill pill-g">Low · 5 funds</span></td><td><span class="pill pill-k">No TLH</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="multi"><td>Bogleheads 3-Fund (VTI/VXUS/BND)</td><td><span class="pill pill-k">~14.5%</span></td><td><span class="pill pill-k">~42–46%</span></td><td><span class="pill pill-k">0.052</span></td><td><span class="pill pill-g">None</span></td><td><span class="pill pill-g">Very low</span></td><td><span class="pill pill-g">Lowest · 3 funds</span></td><td><span class="pill pill-k">N/A</span></td><td><span class="pill pill-k">10% bonds static</span></td></tr>
    <tr class="multi"><td>Ferri Core-4 (VTI/VXUS/VNQ/BND)</td><td><span class="pill pill-k">~13.5%</span></td><td><span class="pill pill-k">~40–45%</span></td><td><span class="pill pill-k">0.056</span></td><td><span class="pill pill-g">None</span></td><td><span class="pill pill-g">Very low</span></td><td><span class="pill pill-g">Very low · 4 funds</span></td><td><span class="pill pill-k">N/A</span></td><td><span class="pill pill-k">20% bonds static</span></td></tr>
    <tr class="multi"><td>Golden Butterfly (40% eq)</td><td><span class="pill pill-g">~11.5%</span></td><td><span class="pill pill-g">~25–35%</span></td><td><span class="pill pill-k">−0.003</span></td><td><span class="pill pill-g">Mild SCV</span></td><td><span class="pill pill-g">Low</span></td><td><span class="pill pill-g">Low · 5 funds</span></td><td><span class="pill pill-k">N/A</span></td><td><span class="pill pill-g">None · static</span></td></tr>

    <tr class="rcat"><td colspan="9">— Variant candidates (α–ζ · see §1bᶜ) —</td></tr>
    <tr class="multi"><td><span style="color:var(--orange)">✓</span> Intl-Tilt 50/30/20 — Intl-tilt (= The Full Build baseline)</td><td><span class="pill pill-r">~21.5%</span></td><td><span class="pill pill-r">~57–62%</span></td><td><span class="pill pill-g" style="font-weight:600">0.126</span></td><td><span class="pill pill-a">High · SCV+EM</span></td><td><span class="pill pill-g">Low · DFA+AVT</span></td><td><span class="pill pill-a">Mod · 17 funds</span></td><td><span class="pill pill-g">Eliminated</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="multi"><td><span style="color:var(--teal)">✓</span> Avantis-Only Factor (PWL-style)</td><td><span class="pill pill-b">~19.5%</span></td><td><span class="pill pill-b">~53–58%</span></td><td><span class="pill pill-b">0.117</span></td><td><span class="pill pill-a">Mod · SCV tilt</span></td><td><span class="pill pill-gr">Good · mixed</span></td><td><span class="pill pill-g">Low · 5 funds</span></td><td><span class="pill pill-k">No TLH (unless WF)</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="multi"><td><span style="color:var(--amber)">−</span> Two-Fund Deep Value (DFUV+AVDV)</td><td><span class="pill pill-r">~22%</span></td><td><span class="pill pill-r">~58–63%</span></td><td><span class="pill pill-b">0.115</span></td><td><span class="pill pill-a">Concentrated V</span></td><td><span class="pill pill-g">Low</span></td><td><span class="pill pill-g">Lowest · 2 funds</span></td><td><span class="pill pill-k">Difficult</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="multi"><td><span style="color:var(--amber)">−</span> Deep-Factor + Momentum overlay (+ QMOM)</td><td><span class="pill pill-r">~21%</span></td><td><span class="pill pill-r">~56–61%</span></td><td><span class="pill pill-b">0.119</span></td><td><span class="pill pill-a">Deep V + M</span></td><td><span class="pill pill-a">Cross-family</span></td><td><span class="pill pill-a">Mod · 12 funds</span></td><td><span class="pill pill-g">Clean</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="multi"><td><span style="color:var(--red)">✗</span> Concentrated Small-Value (rejected) (40% SCV)</td><td><span class="pill pill-r" style="background:var(--red-l);color:var(--red);font-weight:600">~26%</span></td><td><span class="pill pill-r" style="background:var(--red-l);color:var(--red);font-weight:600">~62–68%</span></td><td><span class="pill pill-k">0.101</span></td><td><span class="pill pill-r">Very high</span></td><td><span class="pill pill-g">Low</span></td><td><span class="pill pill-a">Mod · 11 funds</span></td><td><span class="pill pill-g">Clean</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="multi"><td><span style="color:var(--red)">✗</span> Larry Portfolio 30/70 (rejected) (70% bonds)</td><td><span class="pill pill-g">~8%</span></td><td><span class="pill pill-g">~15–22%</span></td><td><span class="pill pill-g">0.151</span></td><td><span class="pill pill-g">Concentrated SCV</span></td><td><span class="pill pill-g">Low</span></td><td><span class="pill pill-g">Lowest · 2 funds</span></td><td><span class="pill pill-k">N/A</span></td><td><span class="pill pill-k">70% bonds static</span></td></tr>
    <tr class="rcat"><td colspan="9">— Single-fund equity —</td></tr>
    <tr><td>AVGE</td><td><span class="pill pill-b">~17.5%</span></td><td><span class="pill pill-b">~50–55%</span></td><td><span class="pill pill-b">0.095</span></td><td><span class="pill pill-b">Mod</span></td><td><span class="pill pill-a">AVT single</span></td><td><span class="pill pill-g">Lowest · 1 fund</span></td><td><span class="pill pill-g">N/A</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr><td>DFAW</td><td><span class="pill pill-b">~16.5%</span></td><td><span class="pill pill-b">~48–53%</span></td><td><span class="pill pill-k">0.082</span></td><td><span class="pill pill-g">Mild</span></td><td><span class="pill pill-a">DFA single</span></td><td><span class="pill pill-g">Lowest · 1 fund</span></td><td><span class="pill pill-g">N/A</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr><td>VT (Vanguard Total World)</td><td><span class="pill pill-b">~16.5%</span></td><td><span class="pill pill-k">~48–53%</span></td><td><span class="pill pill-k">0.044</span></td><td><span class="pill pill-g">None</span></td><td><span class="pill pill-g">Very low</span></td><td><span class="pill pill-g">Lowest · 1 fund</span></td><td><span class="pill pill-g">N/A</span></td><td><span class="pill pill-g">None</span></td></tr>
    <tr class="rcat"><td colspan="9">— Target date funds —</td></tr>
    <tr class="tdf"><td>FFLEX / FFIJX / VLXVX / VTTSX (index TDFs)</td><td><span class="pill pill-k">~15.5%</span></td><td><span class="pill pill-k">~42–47%</span></td><td><span class="pill pill-r">~0.001</span></td><td><span class="pill pill-g">None</span></td><td><span class="pill pill-g">Low</span></td><td><span class="pill pill-g">Lowest · 1 fund</span></td><td><span class="pill pill-g">N/A</span></td><td><span class="pill pill-r">Auto → 50% bonds</span></td></tr>
    <tr class="tdf"><td>FFSFX (active TDF)</td><td><span class="pill pill-k">~15.5%</span></td><td><span class="pill pill-k">~43–48%</span></td><td><span class="pill pill-r">−0.055</span></td><td><span class="pill pill-g">None</span></td><td><span class="pill pill-a">Active mgr</span></td><td><span class="pill pill-g">Lowest · 1 fund</span></td><td><span class="pill pill-g">N/A</span></td><td><span class="pill pill-r">Active + glide</span></td></tr>
  </tbody>
</table>
</div>
<div style="font-size:.58rem;font-family:'JetBrains Mono',monospace;color:var(--ink3);margin-top:.3rem">† Sharpe = (net return − 4.3% risk-free rate) / std dev (σ). Highest: Taxable-Only Harvest-Optimized Value at 0.151 — see §2e for detailed risk-adjusted analysis.</div>

<!-- 2b CHARTS -->

<div class="sh"><span class="sn">2b</span><span class="st">Sharpe Rankings & Risk/Return Scatter</span><div class="sr"></div></div>
<div class="two" style="align-items:start">
  <div>
    <div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.4rem">Sharpe ratio — top to bottom</div>
    <div class="chart-sm"><canvas id="sharpeChart" role="img" aria-label="Horizontal bar chart of Sharpe ratios. Taxable-Only Harvest-Optimized Value and Larry Portfolio 30/70 lead at 0.151, then Avantis Value Taxable+TLH at 0.138, The Full Build at 0.126, Deep-Factor 13-Fund Dual-Manager and Orig-C at 0.124, Orig-D and Roth-Forward Simple at 0.122. TDFs near 0, FFSFX at -0.055.">Sharpe ratios across all portfolios.</canvas></div>
  </div>
  <div>
    <div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.4rem">Std dev (σ) vs net return — efficient frontier perspective</div>
    <div class="chart-sm"><canvas id="scatterChart" role="img" aria-label="Scatter plot of portfolio std dev (σ) versus expected net return. Taxable-Only Harvest-Optimized Value and Avantis Value Taxable+TLH upper-left (high return, moderate vol). The Full Build, Roth-Forward Simple, Deep-Factor 13-Fund Dual-Manager upper-right (high return, higher vol). TDFs and bond-heavy variants lower area.">Risk-return positions for all portfolios.</canvas></div>
  </div>
</div>


<!-- 2c HISTORICAL PERFORMANCE -->

<div class="sh"><span class="sn">2c</span><span class="st">Historical Performance — Rolling Horizons</span><div class="sr"></div></div>

<div class="insight"><strong>From expected returns to observed returns.</strong> All prior sections use forward-looking capital market assumptions (CMAs) from Vanguard, Research Affiliates, BlackRock, and Schwab as of Dec 2025. This section backs out the historical perspective — what would each portfolio have actually produced over 10, 20, and 30-year rolling periods ending 2025? Where portfolios include funds launched after the window (e.g., AVUV in 2019, AVDE in 2019), asset-class proxies are used for the earlier portion of the window.</div>

<!-- Proxy methodology -->
<div class="insight amber" style="margin:.75rem 0"><strong>Proxy methodology for funds younger than the window:</strong>
<br><br>
<strong>Avantis funds (AVUV, AVDE, AVEM, AVUS, AVES, AVIV, AVDV, AVLV):</strong> launched 2019–2022. Proxied by corresponding DFA funds with similar factor loadings, which have track records back to 1993–1998 (DFSVX for US SCV since 1993; DISVX for intl SCV since 1994; DFEMX for EM since 1994; DFEVX for EM value since 1998).
<br><br>
<strong>Modern DFA ETFs (DFUV, DFAC, DFAT, DFIC, DFAX, DFEM):</strong> launched 2020–2022 as ETF wrappers of existing DFA mutual funds. Proxied by the corresponding DFA mutual funds (DFLVX, DFQTX, DFFVX, DFICX, DFAEX, DFEMX) for periods before ETF launch.
<br><br>
<strong>VTI, VXUS, BND, VEA, VWO:</strong> VTI (2001), BND (2007), VXUS (2011). For periods before inception, Vanguard institutional equivalents or asset-class indices are used (e.g., Russell 3000 for VTI pre-2001, MSCI EAFE for VEA pre-2007).
<br><br>
<strong>Methodology:</strong> Each portfolio's historical CAGR is computed as the weighted average of asset-class proxy returns, minus the current portfolio expense ratio. This approximates a "perfect-foresight index-fund" execution — it doesn't capture actual DFA/Avantis alpha (historically ~0.3–0.8%/yr from patient trading and securities lending), TLH benefits (which would add 0.5–1.5% for Taxable-Only Harvest-Optimized Value/Avantis Value Taxable+TLH in taxable), or rebalancing friction. Treat these as first-order approximations accurate to ±0.3% of a true backtest.</div>

<!-- Main historical CAGR table -->
<div style="margin:1.2rem 0">
  <div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.5rem">Historical net CAGR (after expense ratio, pre-tax) — all recommended portfolios &amp; comparators</div>
  <div style="overflow-x:auto">
  <table class="ctable">
    <thead><tr>
      <th>Portfolio</th>
      <th>10-yr<br>2016–2025</th>
      <th>20-yr<br>2006–2025</th>
      <th>30-yr<br>1996–2025</th>
      <th>ER</th>
      <th>CMA net<br>(Sec. 12)</th>
      <th>Delta<br>hist 30y vs CMA</th>
    </tr></thead>
    <tbody>
      <tr class="tbl-cat"><td colspan="7">— Primary recommendations (Intl-tilt v2) —</td></tr>
      <tr class="rec"><td><strong>The Full Build / Roth-Forward Simple</strong> (intl-tilt Roth sleeve)</td><td class="mono">8.13%</td><td class="mono">7.21%</td><td class="mono">8.45%</td><td class="mono">0.24%</td><td class="mono">6.98%</td><td class="mono yn">+1.47%</td></tr>
      <tr class="rec"><td><strong>Taxable-Only Harvest-Optimized Value</strong> ★★ (intl-tilt Taxable sleeve, WF TLH excluded from hist.)</td><td class="mono">8.40%</td><td class="mono">7.21%</td><td class="mono">8.16%</td><td class="mono">0.20%</td><td class="mono">6.52%*</td><td class="mono yn">+1.64%</td></tr>

      <tr class="tbl-cat"><td colspan="7">— Optimized variants (same structure, better funds) —</td></tr>
      <tr class="opt-row"><td>Roth-Forward (Avantis/DFA) (optimized Roth sleeve)</td><td class="mono">8.94%</td><td class="mono">7.59%</td><td class="mono">8.87%</td><td class="mono">0.25%</td><td class="mono">6.84%</td><td class="mono yn">+2.03%</td></tr>
      <tr class="opt-row"><td>Avantis Value Taxable+TLH (optimized Taxable sleeve, no TLH)</td><td class="mono">9.63%</td><td class="mono">7.87%</td><td class="mono">8.76%</td><td class="mono">0.17%</td><td class="mono">6.06%*</td><td class="mono yn">+2.70%</td></tr>

      <tr class="tbl-cat"><td colspan="7">— Original portfolios (pre-optimization) —</td></tr>
      <tr><td>Orig-C (Original Roth sleeve)</td><td class="mono">9.43%</td><td class="mono">7.82%</td><td class="mono">8.83%</td><td class="mono">0.23%</td><td class="mono">6.97%</td><td class="mono yn">+1.86%</td></tr>
      <tr><td>Orig-D (Original Taxable sleeve, no TLH)</td><td class="mono">9.79%</td><td class="mono">7.89%</td><td class="mono">8.70%</td><td class="mono">0.15%</td><td class="mono">5.49%*</td><td class="mono yn">+3.21%</td></tr>

      <tr class="tbl-cat"><td colspan="7">— Portfolio variant candidates (α–ζ) —</td></tr>
      <tr class="multi"><td>Concentrated Small-Value (rejected)</td><td class="mono yn">9.77%</td><td class="mono yn">8.29%</td><td class="mono yn">9.71%</td><td class="mono">0.24%</td><td class="mono">6.92%</td><td class="mono yn">+2.79%</td></tr>
      <tr class="multi"><td>Deep-Factor + Momentum overlay (proxied by Roth-Forward (Avantis/DFA))</td><td class="mono">8.93%</td><td class="mono">7.58%</td><td class="mono">8.86%</td><td class="mono">0.26%</td><td class="mono">6.79%</td><td class="mono yn">+2.07%</td></tr>
      <tr class="multi"><td>Larry Portfolio 30/70 — Larry (30% SCV / 70% BND)</td><td class="mono warn">4.56%</td><td class="mono warn">4.67%</td><td class="mono warn">5.99%</td><td class="mono">0.10%</td><td class="mono">5.51%</td><td class="mono">+0.48%</td></tr>
      <tr class="multi"><td>Two-Fund Deep Value — Two-fund (DFUV+AVDV)</td><td class="mono">8.75%</td><td class="mono">7.67%</td><td class="mono yn">9.25%</td><td class="mono">0.27%</td><td class="mono">6.83%</td><td class="mono yn">+2.42%</td></tr>
      <tr class="multi"><td>Avantis-Only Factor (PWL-style)</td><td class="mono">8.52%</td><td class="mono">7.30%</td><td class="mono">8.59%</td><td class="mono">0.20%</td><td class="mono">6.59%</td><td class="mono yn">+2.00%</td></tr>

      <tr class="tbl-cat"><td colspan="7">— Multi-ETF comparator portfolios —</td></tr>
      <tr class="multi"><td>Merriman Ultimate (10 funds)</td><td class="mono">8.05%</td><td class="mono">7.12%</td><td class="mono">8.41%</td><td class="mono">0.18%</td><td class="mono">6.22%</td><td class="mono yn">+2.19%</td></tr>
      <tr class="multi"><td>Swedroe 5-Fund Factor</td><td class="mono yn">9.57%</td><td class="mono yn">7.88%</td><td class="mono yn">9.12%</td><td class="mono">0.15%</td><td class="mono">6.02%</td><td class="mono yn">+3.10%</td></tr>
      <tr class="multi"><td>Bogleheads 3-Fund</td><td class="mono">9.36%</td><td class="mono">7.58%</td><td class="mono">8.33%</td><td class="mono">0.04%</td><td class="mono">5.06%</td><td class="mono yn">+3.27%</td></tr>
      <tr class="multi"><td>Ferri Core-4</td><td class="mono">8.17%</td><td class="mono">6.95%</td><td class="mono">7.81%</td><td class="mono">0.05%</td><td class="mono">5.05%</td><td class="mono yn">+2.76%</td></tr>
      <tr class="multi"><td>Golden Butterfly (40% eq)</td><td class="mono warn">7.19%</td><td class="mono">6.53%</td><td class="mono">7.17%</td><td class="mono">0.13%</td><td class="mono">4.27%</td><td class="mono yn">+2.90%</td></tr>
      <tr class="multi"><td>VT — Vanguard Total World</td><td class="mono yn">9.55%</td><td class="mono yn">7.84%</td><td class="mono">8.59%</td><td class="mono">0.07%</td><td class="mono">5.03%</td><td class="mono yn">+3.56%</td></tr>

      <tr class="tbl-cat"><td colspan="7">— 401k mutual-fund-only (the investor's specific menu) —</td></tr>
      <tr class="multi"><td>401k-A · Clean Factor (50/30/20: FSKAX+DFSTX+FSMDX+FSPSX+FPADX)</td><td class="mono">8.95%</td><td class="mono">7.32%</td><td class="mono">8.22%</td><td class="mono yn">0.05%</td><td class="mono">5.91%</td><td class="mono yn">+2.31%</td></tr>
      <tr class="multi"><td>401k-B · Mini intl-tilt Roth sleeve active (50/30/20 with high-ER active funds)</td><td class="mono">8.51%</td><td class="mono">6.99%</td><td class="mono">7.83%</td><td class="mono warn">0.28%</td><td class="mono">5.94%</td><td class="mono yn">+1.89%</td></tr>
      <tr class="multi"><td>401k-C · Pure 3-Fund (50/30/20: FSKAX+FSPSX+FPADX)</td><td class="mono">8.93%</td><td class="mono">7.27%</td><td class="mono">8.31%</td><td class="mono yn">0.03%</td><td class="mono">5.61%</td><td class="mono yn">+2.70%</td></tr>

      <tr class="tbl-cat"><td colspan="7">— Single-fund alternatives —</td></tr>
      <tr class="multi"><td>AVGE (Avantis All-Equity)</td><td class="mono">9.44%</td><td class="mono">7.80%</td><td class="mono">8.78%</td><td class="mono">0.23%</td><td class="mono">5.97%</td><td class="mono yn">+2.81%</td></tr>
      <tr class="multi"><td>DFAW (DFA All-Equity)</td><td class="mono">9.36%</td><td class="mono">7.75%</td><td class="mono">8.59%</td><td class="mono">0.25%</td><td class="mono">5.65%</td><td class="mono yn">+2.94%</td></tr>

      <tr class="tbl-cat"><td colspan="7">— Target date funds (young investor sleeves) —</td></tr>
      <tr class="tdf"><td>Index TDFs (VTTSX / VLXVX)</td><td class="mono">9.00%</td><td class="mono">7.41%</td><td class="mono">8.20%</td><td class="mono">0.08%</td><td class="mono">4.32%</td><td class="mono yn">+3.88%</td></tr>
      <tr class="tdf"><td>FFSFX (active TDF Fidelity 2065)</td><td class="mono warn">7.55%</td><td class="mono warn">6.27%</td><td class="mono warn">7.09%</td><td class="mono">0.75%</td><td class="mono">3.45%</td><td class="mono yn">+3.64%</td></tr>
    </tbody>
  </table>
  </div>
  <div style="font-size:.58rem;font-family:'JetBrains Mono',monospace;color:var(--ink3);margin-top:.3rem">* CMA net columns marked with asterisk are without-TLH equivalents for fair comparison to historical (which doesn't model TLH). Taxable-Only Harvest-Optimized Value with TLH = 7.01% CMA; without TLH baseline ≈ 6.52%. Avantis Value Taxable+TLH with TLH = 6.64% CMA; without TLH ≈ 5.94%. Orig-D with TLH = 6.29%; without TLH ≈ 5.49%.</div>
</div>

<!-- Key historical insights -->
<div class="insight teal" style="margin:1rem 0"><strong>What history tells us (and doesn't):</strong><br><br>
<strong>1. Every equity-heavy portfolio beat CMAs historically.</strong> The 30-year historical CAGR for nearly every portfolio exceeds its forward CMA by 1.5–3.5%. This reflects Research Affiliates and Vanguard's core thesis: <em>current high US equity valuations (CAPE 33.9) imply lower future returns than the historical average.</em> Don't anchor on historical returns when making forward-looking decisions.<br><br>
<strong>2. The factor premium is visible across all windows.</strong> Swedroe 5-Fund, Avantis Value Taxable+TLH, Orig-D, and Concentrated Small-Value (all deep SCV tilts) delivered 8.3–9.8% over 30 years vs Bogleheads 3-Fund at 8.3% and Ferri Core-4 at 7.8%. This is consistent with the ~2%/yr small-value premium that the CMAs extrapolate forward — the premium is observed, not just theorized.<br><br>
<strong>3. Larry Portfolio 30/70 (Larry Portfolio) is the clear laggard.</strong> 6.0% 30-year CAGR vs 8–10% for equity-heavy portfolios. The bond drag is severe over long horizons — confirmed by history, not just model. For a 23-year-old, this would have left ~$500K on the table versus any of the equity-tilted strategies over 30 years.<br><br>
<strong>4. Intl-tilt portfolios underperformed US-heavy in recent 10 years but kept up over 30.</strong> The Full Build/Roth-Forward Simple at 8.13% 10-yr vs Roth-Forward (Avantis/DFA) at 8.94% reflects the US dominance of 2010–2024. Over 30 years the gap narrows (8.45% vs 8.87%) as earlier decades saw stronger international performance. This illustrates why geographic diversification matters even when it hurts short-term.<br><br>
<strong>5. The "return premium" the analysis projects isn't a free lunch.</strong> It comes with tracking error — the pain of watching the investor's tilted portfolio underperform plain VT for multi-year stretches. 10-year Roth-Forward Simple CAGR (8.13%) is below VT (9.55%). The 2010s factor drought was real and lasted 13 years. Forward CMAs assume this eventually reverts; history shows it can take longer than comfortable.</div>

<!-- Risk/return comparison with historical data -->
<div style="margin:1.5rem 0">
  <div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.5rem">Historical 30-year CAGR vs CMA forecast — the "gap" shows expected mean reversion in asset class returns</div>
  <div class="chart-sm" style="height:340px"><canvas id="histChart" role="img" aria-label="Bar chart comparing 30-year historical CAGR against forward CMA forecast for all portfolios. Historical values are 1.5-3.9% higher across the board, reflecting high current US valuations and mean-reversion expectations.">Historical vs CMA comparison chart.</canvas></div>
</div>

<div class="insight red" style="margin:1rem 0"><strong>Caveats on historical performance data:</strong> (a) All returns are <em>nominal</em> (not inflation-adjusted) — real returns are 2–3% lower. (b) Proxy funds don't perfectly replicate target funds — Avantis has ~0.2–0.5%/yr tracking differences vs DFA. (c) No TLH alpha is included in historical — the Taxable-Only Harvest-Optimized Value/Avantis Value Taxable+TLH/Orig-D "with TLH" actuals would be ~0.8–1.1% higher than shown. (d) Past performance is not predictive — the 30-year window captures specific macro regimes (falling interest rates 1996–2021, US dollar strength 2011–2024, growth dominance 2010–2024) that may not repeat. (e) The 10-year window is especially weighted by US large-cap growth dominance; expecting these returns to continue is a bet against mean reversion.</div>

<!-- 2d 40-YEAR GROWTH PATH -->

<div class="sh"><span class="sn">2d</span><span class="st">$50,000 → 40-Year Growth Path</span><div class="sr"></div></div>
<div id="s12filter" style="margin:.9rem 0 .6rem">
  <div style="font-family:'JetBrains Mono',monospace;font-size:.58rem;letter-spacing:.04em;text-transform:uppercase;color:var(--ink3);margin-bottom:.35rem">Filter by category — click to toggle</div>
  <div style="display:flex;gap:.4rem;flex-wrap:wrap">
    <button class="s12btn active" data-cat="primary">★ Primary recs (4)</button>
    <button class="s12btn" data-cat="intl_v2">Intl v2 scenarios (2)</button>
    <button class="s12btn" data-cat="intl_v1">Intl v1 (1)</button>
    <button class="s12btn" data-cat="opt">Opt scenarios (4)</button>
    <button class="s12btn" data-cat="orig">Orig scenarios (3)</button>
    <button class="s12btn" data-cat="variant">Variants α–ζ (5)</button>
    <button class="s12btn" data-cat="compare">Comparators (6)</button>
    <button class="s12btn" data-cat="single">Single funds (2)</button>
    <button class="s12btn" data-cat="tdf">TDFs (2)</button>
    <button class="s12btn" data-cat="k401">401k options (3)</button>
    <button class="s12btn s12btn-all" data-cat="_all">All (32)</button>
    <button class="s12btn s12btn-none" data-cat="_none">None</button>
  </div>
</div>
<div class="chart-wrap"><canvas id="growthChart" role="img" aria-label="40-year growth chart. Deep-Factor 13-Fund Dual-Manager leads at $775K, then Taxable-Only Harvest-Optimized Value $752K, The Full Build $749K, Roth-Forward Simple $743K. Roth/Taxable sleeves scenarios cluster at $650-705K. Multi-ETF portfolios at $500-560K. 401k-A at $497K. TDFs at $270K. Active FFSFX at $194K.">40-year growth projections for all scenarios and comparators.</canvas></div>
<div class="outcome-grid" style="grid-template-columns:repeat(6,1fr)">
  <div class="og-cell" style="background:var(--teal-ll)"><div class="og-lbl" style="color:var(--teal)">Taxable-Only Harvest-Optimized Value ★★</div><div class="og-val" style="color:var(--teal)">$752K</div><div class="og-sub">Highest standalone</div></div>
  <div class="og-cell" style="background:var(--row-rec-hi)"><div class="og-lbl" style="color:var(--accent-primary)">The Full Build ★</div><div class="og-val" style="color:var(--accent-primary)">$749K</div><div class="og-sub">Highest combined</div></div>
  <div class="og-cell" style="background:var(--orange-l)"><div class="og-lbl" style="color:var(--orange)">Roth-Forward Simple</div><div class="og-val" style="color:var(--orange)">$743K</div><div class="og-sub">Roth-only best</div></div>
  <div class="og-cell" style="background:var(--row-opt)"><div class="og-lbl" style="color:var(--teal)">Avantis Value Taxable+TLH (non-intl the Taxable sleeve TLH)</div><div class="og-val" style="color:var(--teal)">$654K</div><div class="og-sub">Sharpe 0.138</div></div>
  <div class="og-cell" style="background:var(--green-l)"><div class="og-lbl" style="color:var(--green)">Best multi-ETF</div><div class="og-val" style="color:var(--green)">$559K</div><div class="og-sub">Merriman Ultimate</div></div>
  <div class="og-cell" style="background:var(--red-l)"><div class="og-lbl" style="color:var(--red)">Active TDF (worst)</div><div class="og-val" style="color:var(--red)">$194K</div><div class="og-sub">FFSFX · 3.45% net</div></div>
</div>

<!-- 2e MONTE CARLO -->

<div class="sh"><span class="sn">2e</span><span class="st">Monte Carlo Scenario Analysis</span><div class="sr"></div></div>

<div class="insight"><strong>From expected returns to full outcome distributions.</strong> All prior sections use expected (mean) wealth — the average outcome if returns match CMAs. Real markets produce enormous dispersion around the mean. This section runs 20,000 simulated 40-year paths per portfolio using log-normal annual returns (each portfolio's μ and σ from the analysis), across all 28 portfolios analyzed. Use the category filter to focus on subsets and avoid visual overload.</div>

<div class="insight amber" style="margin:.75rem 0"><strong>Methodology:</strong> Each year draws a random annual return from a log-normal distribution with the portfolio's expected mean (μ) and volatility (σ). Starting point: $50K lump-sum, 40-year horizon, pre-tax, no contributions (scale linearly for larger). Log-normal reflects wealth's multiplicative compounding. TLH effects are baked into each portfolio's μ (already using v7.1's 0.70%/yr revised TLH alpha). Real markets have fat tails, regime shifts, and parameter uncertainty that log-normal understates — treat probabilities as rough orientation.</div>

<!-- Category filter bar -->
<div id="mcfilter" style="margin:.9rem 0 .6rem">
  <div style="font-family:'JetBrains Mono',monospace;font-size:.58rem;letter-spacing:.04em;text-transform:uppercase;color:var(--ink3);margin-bottom:.35rem">Filter by category — click buttons to toggle groups</div>
  <div style="display:flex;gap:.4rem;flex-wrap:wrap">
    <button class="mcbtn active" data-cat="primary">★ Primary recs (4)</button>
    <button class="mcbtn" data-cat="intl_v2">Intl v2 scenarios (2)</button>
    <button class="mcbtn" data-cat="intl_v1">Intl v1 (1)</button>
    <button class="mcbtn" data-cat="opt">Opt scenarios (4)</button>
    <button class="mcbtn" data-cat="orig">Orig scenarios (3)</button>
    <button class="mcbtn" data-cat="variant">Variants α–ζ (5)</button>
    <button class="mcbtn" data-cat="compare">Comparators (6)</button>
    <button class="mcbtn" data-cat="single">Single funds (2)</button>
    <button class="mcbtn" data-cat="tdf">TDFs (2)</button>
    <button class="mcbtn" data-cat="k401">401k options (3)</button>
    <button class="mcbtn mcbtn-all" data-cat="_all">All (32)</button>
    <button class="mcbtn mcbtn-none" data-cat="_none">None</button>
  </div>
</div>

<!-- Stats table (filtered) -->
<div style="margin:1rem 0">
  <div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.5rem">Terminal wealth distribution — $50K lump sum over 40 years (20,000 simulations each)</div>
  <div style="overflow-x:auto">
  <table class="ctable" id="mcStatsTable">
    <thead><tr>
      <th>Portfolio</th>
      <th>μ / σ</th>
      <th>Mean</th>
      <th>5th %</th>
      <th>25th %</th>
      <th>Median</th>
      <th>75th %</th>
      <th>95th %</th>
      <th>P(≥$500K)</th>
      <th>P(≥$1M)</th>
    </tr></thead>
    <tbody id="mcStatsBody"></tbody>
  </table>
  </div>
  <div style="font-size:.58rem;font-family:'JetBrains Mono',monospace;color:var(--ink3);margin-top:.3rem">Mean ≫ median because lognormal has a long right tail. Median is the more informative "typical outcome" metric.</div>
</div>

<!-- Fan chart (filtered multi-line) -->
<div style="margin:1.5rem 0">
  <div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.5rem">Median wealth paths over time — selected portfolios (toggle categories above)</div>
  <div class="chart-wrap" style="height:360px"><canvas id="mcFanChart" role="img" aria-label="Monte Carlo median paths chart. Filter via category buttons.">Monte Carlo percentile paths — filtered view.</canvas></div>
  <div style="font-size:.58rem;font-family:'JetBrains Mono',monospace;color:var(--ink3);margin-top:.3rem">Shows the 50th percentile (median) path for each selected portfolio. For full percentile bands, use single-portfolio view by selecting a narrow filter.</div>
</div>

<!-- Dispersion box chart (filtered) -->
<div style="margin:1.5rem 0">
  <div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.5rem">Terminal wealth dispersion — 5th–95th and 25th–75th percentile ranges at year 40 (log scale)</div>
  <div class="chart-wrap" style="height:380px"><canvas id="mcBoxChart" role="img" aria-label="Terminal wealth box plot comparing selected portfolios.">Terminal wealth dispersion.</canvas></div>
</div>

<!-- Single-portfolio fan chart with full percentile bands -->
<div style="margin:1.5rem 0">
  <div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.5rem">Single or two-portfolio fan chart — percentile bands for direct comparison</div>
  <div id="mcCompareOdds" style="background:var(--paper2);border:1px solid var(--rule2);border-radius:2px;padding:.6rem .85rem;margin:.3rem 0 .7rem;font-family:'JetBrains Mono',monospace;font-size:.65rem;line-height:1.55;color:var(--ink2);display:none"></div>
  <div style="margin-bottom:.5rem;display:flex;flex-wrap:wrap;gap:.85rem;align-items:center">
    <div style="display:flex;align-items:center;gap:.4rem">
      <span style="display:inline-block;width:12px;height:12px;background:var(--orange);border-radius:2px"></span>
      <label style="font-family:'JetBrains Mono',monospace;font-size:.60rem;color:var(--ink3)">Portfolio A:</label>
      <select id="mcSingleSelect" style="font-family:'JetBrains Mono',monospace;font-size:.62rem;padding:.28rem .5rem;background:var(--paper2);color:var(--ink);border:1px solid var(--rule2);border-radius:2px"></select>
    </div>
    <div style="display:flex;align-items:center;gap:.4rem">
      <span style="display:inline-block;width:12px;height:12px;background:var(--teal);border-radius:2px"></span>
      <label style="font-family:'JetBrains Mono',monospace;font-size:.60rem;color:var(--ink3)">Portfolio B:</label>
      <select id="mcSingleSelectB" style="font-family:'JetBrains Mono',monospace;font-size:.62rem;padding:.28rem .5rem;background:var(--paper2);color:var(--ink);border:1px solid var(--rule2);border-radius:2px"></select>
    </div>
    <button id="mcSingleSwap" style="font-family:'JetBrains Mono',monospace;font-size:.56rem;letter-spacing:.04em;text-transform:uppercase;padding:.28rem .65rem;background:var(--paper2);color:var(--ink3);border:1px solid var(--rule2);border-radius:2px;cursor:pointer">Hide B</button>
  </div>
  <div class="chart-wrap" style="height:360px"><canvas id="mcSingleFan" role="img" aria-label="Single or dual portfolio percentile band fan chart for comparison."></canvas></div>
  <div id="mcSingleFanLegend" style="margin-top:.6rem;display:flex;flex-wrap:wrap;gap:.6rem 1rem;font-family:'JetBrains Mono',monospace;font-size:.56rem;color:var(--ink3);padding:.2rem 0"></div>
  <div style="font-size:.58rem;font-family:'JetBrains Mono',monospace;color:var(--ink3);margin-top:.3rem">Orange bands = Portfolio A (solid lines). Teal bands = Portfolio B (dashed lines). Where bands overlap, darker zones indicate both portfolios are likely there.</div>
</div>

<!-- Key insights -->
<div class="insight teal" style="margin:1rem 0"><strong>Key Monte Carlo insights with full portfolio set:</strong><br><br>
<strong>1. Taxable-Only Harvest-Optimized Value advantage persists but is smaller than v6/v7 suggested.</strong> With honest 0.70%/yr TLH, Taxable-Only Harvest-Optimized Value's median terminal ($438K) still exceeds The Full Build's ($330K), but the gap narrows vs older modeling. The lower std dev (17.9% vs 21.5%) remains its key advantage.<br><br>
<strong>2. Larry Portfolio 30/70 (Larry) remains the outlier.</strong> Median ~$225K with tight dispersion — wrong horizon for 40-year investor. Sharpe 0.151 is misleading; absolute return too low.<br><br>
<strong>3. High-vol, high-return portfolios (β, ε) have enormous upside but punishing downside.</strong> Concentrated Small-Value (26% vol) has P95 of ~$3.3M but the Taxable sleeve of ~$28K — a 120× upside-downside range. Risk-adjusted, lower vol wins.<br><br>
<strong>4. The median-mean gap widens with volatility.</strong> Concentrated Small-Value has mean $1.06M but median $410K — a 2.6× ratio reflecting extreme right-tail skew. Lower-vol portfolios have narrower mean/median spread, making median a better planning target.<br><br>
<strong>5. Avantis-Only Factor (PWL 5-fund) is remarkably close to Roth-Forward Simple.</strong> Median $308K vs $312K, P95 similar. For investors avoiding DFA/Avantis complexity, ζ gives up very little in the Monte Carlo view.</div>

<div class="insight red" style="margin:1rem 0"><strong>Caveats on Monte Carlo limits:</strong> Log-normal understates real-world fat tails, serial correlation (bad years cluster), regime shifts, and parameter uncertainty. Real dispersion is likely wider than shown. Probabilities are orientation, not forecasts.</div>

<script>
// Theme-aware color refs for MC charts
function mcTc(v) { return getComputedStyle(document.documentElement).getPropertyValue(v).trim(); }
const MC_TICK = mcTc('--chart-tick') || MC_TICK;
const MC_GRID = mcTc('--chart-grid') || MC_GRID;
const MC_TTBG = mcTc('--chart-tt-bg') || MC_TTBG;
const MC_TTTITLE = mcTc('--chart-tt-title') || MC_TTTITLE;
const MC_TTBODY = mcTc('--chart-tt-body') || MC_TTBODY;

/* ═══ MONTE CARLO FILTER AND CHARTS — v7.1 ═══ */
const mcAll = {
  'The Full Build (primary)': {
    color: "#7a3000", cat: "primary", mu: 7.0, sigma: 21.5,
    p5:  [50000,37100,33300,31500,29600,28500,28100,27500,26900,26600,26000,25600,25300,25400,25400,25600,26000,25700,25700,26200,26600,26600,26700,27100,27400,27700,28000,27900,28500,29000,29200,29900,29800,30400,30300,30800,31700,32700,32700,33000,34100],
    p25: [50000,45400,44800,44800,44800,45600,46400,47200,48400,49700,50500,52000,53300,54700,55600,57200,59200,61400,62900,64800,66800,68700,70400,73200,75600,78700,80500,83400,86000,89500,92400,94800,98800,101900,105800,109200,112800,117300,120600,125300,130100],
    p50: [50000,52300,55000,57400,60100,63200,66200,69200,73000,76200,80000,83700,88000,91800,95800,100100,105700,110500,115300,121300,127000,133200,139900,147700,154800,162600,169100,176700,186400,195000,204400,217200,226400,238000,248100,260500,270300,282700,296600,311700,327800],
    p75: [50000,60400,67500,74100,80600,87000,94100,101800,109200,117300,125700,134000,145100,153500,164600,176300,187200,200200,212200,227900,244000,258100,274800,295000,311700,333200,353100,376800,399300,424900,449400,479700,506500,539800,572400,604100,643600,684200,728500,766300,809800],
    p95: [50000,74500,90500,105300,119900,138500,156300,174900,196900,219500,243100,272400,295200,329600,359800,393700,434100,478300,521100,573000,623100,685600,741700,820000,892000,954100,1042800,1125600,1214600,1313300,1407700,1543000,1670800,1774400,1917900,2067000,2219400,2418900,2577500,2803800,3050400],
    t_mean:808722, t_p5:34075, t_p25:130061, t_p50:327804, t_p75:809845, t_p95:3050408,
    pk250:57.8, pk500:37.7, pk1m:20.5, pk2m:9.1, pBN:8.4, pBR:25.8
  },
  'Taxable-Only Harvest-Optimized Value ★': {
    color: "#5a2400", cat: "primary", mu: 7.01, sigma: 17.9,
    p5:  [50000,39200,36600,35400,34600,34100,33700,33400,33400,33600,33800,34200,34400,35200,35300,35800,36400,37100,37700,38300,39800,41000,42200,42600,43700,44500,45700,46100,48200,49300,51300,52000,54200,55400,57300,58300,59900,61100,62900,65200,66500],
    p25: [50000,46700,46900,47500,48600,49800,51400,52900,54800,56800,58700,60700,62800,65400,68100,70700,74200,76500,79600,82600,86400,90300,93500,97200,101400,105500,109400,114800,119500,124400,129700,135200,140700,146400,152500,159300,167300,174600,182400,191200,198000],
    p50: [50000,52800,55800,58700,62200,65500,68900,72800,77100,81500,85900,90900,95600,100600,106100,112300,118300,124900,131200,138100,146700,154900,163600,172800,181600,191800,202600,212700,225100,237800,249100,263400,278100,293600,308700,326900,342500,361300,383400,404100,424500],
    p75: [50000,59600,66300,72500,78700,86000,92700,100300,108200,116200,125100,134800,145400,154900,166800,176900,190700,203400,219200,233400,250100,268900,288500,309900,327900,351900,373500,397700,422300,452000,480100,516100,547900,584900,622400,667400,711300,757300,809000,862100,925900],
    p95: [50000,70600,85100,97000,111200,126400,141700,159900,177200,197800,221000,243100,268300,297600,325400,354500,384100,419100,464600,507200,546500,598200,647700,704900,763800,833700,904400,986100,1076800,1168800,1266000,1362100,1471500,1586500,1721400,1851200,2000000,2151600,2357400,2500900,2726200],
    t_mean:809234, t_p5:66486, t_p25:198047, t_p50:424531, t_p75:925858, t_p95:2726228,
    pk250:68.0, pk500:44.5, pk1m:22.8, pk2m:8.6, pBN:2.8, pBR:15.1
  },
  'Roth-Forward Simple (Roth only)': {
    color: "#c15e20", cat: "primary", mu: 6.98, sigma: 22.0,
    p5:  [50000,36600,33000,30700,29100,28000,26900,26300,25700,25500,24900,24600,24400,24300,24600,24600,24700,24900,24900,24900,25300,25200,25800,25500,25700,25400,26300,27000,26400,27000,27100,27400,27300,27600,28500,29100,29200,29800,30500,31700,32400],
    p25: [50000,45100,44500,44100,44600,45200,46000,46900,47700,48500,49700,51100,52200,53600,54900,56300,57900,59400,61100,63000,64500,66900,69000,70700,73300,75900,78400,80700,83100,86400,88500,91100,93000,96600,99300,102800,106700,110400,114300,118000,121900],
    p50: [50000,52400,54800,57400,59900,62700,65900,69300,72400,75400,79000,82800,86800,91000,95200,99800,104300,110500,114900,120600,127200,132600,139300,145800,152200,159300,167200,175200,182600,192000,199500,210600,219400,229400,241200,248300,261900,274700,285700,298300,311600],
    p75: [50000,60500,67700,74100,80100,86800,94200,101900,108900,117700,126100,135000,145400,155400,165200,176900,188600,201900,216800,231200,246100,261800,278500,295300,313000,332300,356400,379600,401400,423900,450500,476800,507000,534700,565200,601900,640100,672500,713900,752300,795500],
    p95: [50000,74900,91200,107300,123200,140400,159000,178300,200000,221600,247600,274300,301200,329500,363600,405800,442500,480700,528000,574200,631000,678000,753700,803900,870800,958300,1031200,1112400,1203100,1307400,1449400,1570600,1693900,1808000,1974700,2138500,2309800,2481400,2621800,2872700,3141900],
    t_mean:821047, t_p5:32398, t_p25:121911, t_p50:311632, t_p75:795540, t_p95:3141930,
    pk250:56.5, pk500:36.6, pk1m:20.2, pk2m:9.3, pBN:9.3, pBR:27.2
  },
  'Deep-Factor 13-Fund Dual-Manager (Roth standalone)': {
    color: "#28a07a", cat: "primary", mu: 7.09, sigma: 22.5,
    p5:  [50000,36400,32500,30500,28500,27300,26800,26100,25400,25000,24400,23900,23500,23600,23400,23600,23900,23500,23400,23800,24100,24000,24000,24300,24500,24700,24900,24700,25200,25600,25600,26200,26000,26500,26300,26700,27400,28200,28100,28300,29100],
    p25: [50000,45000,44200,44100,44000,44600,45300,46000,47000,48100,48800,50100,51300,52500,53200,54700,56500,58400,59800,61400,63200,64800,66300,68800,70900,73700,75200,77800,80000,83100,85600,87700,91200,93900,97300,100300,103300,107300,110100,114100,118300],
    p50: [50000,52300,54900,57200,59800,62800,65700,68600,72200,75300,79000,82500,86700,90200,94100,98100,103500,108000,112600,118300,123700,129600,135900,143400,150100,157400,163500,170600,179800,187800,196600,208800,217300,228200,237500,249000,257900,269400,282300,296300,311300],
    p75: [50000,60700,67900,74700,81300,87700,94900,102700,110200,118300,126700,135000,146200,154500,165700,177400,188300,201300,213200,228900,245000,259000,275600,295800,312200,333600,353300,376800,399000,424300,448400,478400,504600,537600,569500,600500,639400,679400,722900,759600,802000],
    p95: [50000,75700,92400,107800,123200,142700,161400,180900,204100,227900,252800,283700,307500,343900,375700,411300,454000,500700,545800,600700,653500,719800,778900,862100,938200,1003200,1097100,1184300,1278100,1382200,1481100,1624700,1759700,1867500,2018800,2175800,2335800,2547000,2712700,2952000,3213200],
    t_mean:836309, t_p5:29122, t_p25:118301, t_p50:311264, t_p75:802023, t_p95:3213152,
    pk250:56.0, pk500:36.8, pk1m:20.5, pk2m:9.5, pBN:10.1, pBR:27.8
  },
  'Deep-Factor Global 50/30/20 (no TLH)': {
    color: "#d57030", cat: "intl_v2", mu: 6.65, sigma: 21.0,
    p5:  [50000,37100,33500,31500,30100,29000,28100,27400,27100,26800,26300,25800,25700,25700,25500,25600,25900,25700,25800,25900,25700,25800,26200,26100,26500,27200,27400,27600,28200,28600,28900,29500,29400,29500,30300,30400,30900,31600,32300,32700,32900],
    p25: [50000,45200,44600,44400,44900,45400,46200,46700,47800,48700,49700,50900,52000,53200,54300,56200,57600,59100,60600,62600,64300,66200,68400,70100,72200,75600,77100,79600,81800,84200,87100,89800,92800,96400,100000,103700,106300,108700,111800,115700,119000],
    p50: [50000,52100,54500,56900,59800,62300,65300,67700,70900,73700,77100,80500,84500,88600,92600,97300,101200,106000,110500,115700,121300,127600,132900,139600,145500,152200,159000,165700,173900,181700,189100,198000,206600,214400,224300,234200,245500,256800,267400,278600,291300],
    p75: [50000,60100,66600,72900,78900,85400,92000,98600,106000,112800,120500,129100,137600,147100,156700,167200,177500,189100,200600,213900,226200,239700,256100,268900,283800,304300,321400,342700,360900,381700,403300,429500,457900,481000,511200,533700,564300,598200,639700,674700,716700],
    p95: [50000,73900,89000,103500,118700,135600,151700,170100,191800,211200,232200,255600,282100,309600,338700,367600,402100,434200,474600,516100,552200,608000,651000,706000,776700,826800,899600,977800,1052700,1135700,1238300,1329000,1430700,1557700,1657800,1777100,1904700,2058300,2232600,2386400,2594400],
    t_mean:707318, t_p5:32883, t_p25:118996, t_p50:291350, t_p75:716740, t_p95:2594395,
    pk250:54.4, pk500:34.2, pk1m:17.8, pk2m:7.4, pBN:9.0, pBR:28.0
  },
  'Avantis Global Value 50/30/20 (no TLH)': {
    color: "#e08040", cat: "intl_v2", mu: 6.31, sigma: 17.9,
    p5:  [50000,39000,36200,34400,33400,32900,32700,32000,31600,31700,31500,31700,32000,32100,32400,32600,32900,33200,33800,34500,35200,35800,36500,37400,37800,38300,39300,40100,40500,41500,42200,43100,44200,44800,45100,46300,47400,48400,48900,50000,52000],
    p25: [50000,46400,46300,46800,47500,48400,49400,50800,52000,53200,54800,56600,58200,60000,62100,63800,66000,68100,70400,73200,75500,78000,80700,83600,87400,90200,93200,96800,100200,104500,108300,111700,115500,121100,124300,129100,134700,139900,145900,152800,156400],
    p50: [50000,52400,54900,57800,60800,63400,66400,69500,72700,76300,80100,84200,88100,92000,97000,101300,106800,111700,116000,122400,128500,134500,141500,148300,155900,162700,170400,179200,188100,197300,205900,215400,227400,238800,250100,262800,274100,287000,302500,312400,334100],
    p75: [50000,59100,65300,70900,76800,82900,89300,95800,102400,109900,117600,125300,133600,142700,151300,162000,171600,182300,195100,207100,220400,234500,249500,264600,281400,298800,314900,334500,356200,376100,398300,422000,445000,473700,501000,529500,562300,595900,630700,671200,706900],
    p95: [50000,70300,83400,95600,108800,122700,136500,151200,167100,183400,199900,220500,240700,260900,284100,312300,339500,370100,399700,432400,469500,513000,552600,599800,651000,704400,753800,804500,874000,936100,1014300,1100400,1183100,1273400,1379200,1478300,1605400,1733600,1841500,1989900,2126100],
    t_mean:625447, t_p5:52003, t_p25:156449, t_p50:334087, t_p75:706923, t_p95:2126141,
    pk250:60.1, pk500:35.8, pk1m:16.2, pk2m:5.6, pBN:4.7, pBR:20.7
  },
  'Intl-A (v1)': {
    color: "#a64200", cat: "intl_v1", mu: 6.81, sigma: 21.0,
    p5:  [50000,37000,33700,31500,30100,28900,27900,27400,26900,26900,26600,26500,26500,26000,26200,26300,26300,26300,26500,26700,26900,26700,27000,27200,27300,27600,28200,28200,28500,29600,30000,30200,30800,30900,31500,31800,32400,33300,33600,33900,34700],
    p25: [50000,45400,44900,44800,45400,46100,46700,47400,48500,49500,50700,51900,53100,54400,56100,57800,59000,60600,63000,64300,66300,68300,70100,72700,74900,77600,79700,82300,85100,89400,91500,95400,99500,101900,105700,109200,112100,117200,120500,124700,129500],
    p50: [50000,52300,55000,57700,60500,63000,66000,68900,72200,75900,79600,83400,87200,90300,94500,99000,104400,109200,114400,119100,125000,130900,137500,143900,150500,157300,164500,172700,181700,190900,200800,208100,218700,228600,240100,250600,261500,274200,286300,300500,313400],
    p75: [50000,60400,67200,74000,80300,86700,93700,100400,108000,116200,123500,132500,142300,151500,161300,172800,184200,197100,209600,222400,238100,252500,269900,285000,303600,322700,340200,360400,381700,405000,432900,460000,490800,519700,548600,582700,618000,651900,688800,731000,773400],
    p95: [50000,74700,89300,104800,120800,137100,153600,171400,192400,212600,236000,258700,284100,318400,350000,378200,413000,447000,482300,531300,585100,626200,696200,749600,824000,900000,969000,1039100,1135500,1222100,1330400,1435500,1533100,1652200,1783100,1939600,2103000,2291100,2484100,2679000,2854000],
    t_mean:764875, t_p5:34717, t_p25:129525, t_p50:313376, t_p75:773397, t_p95:2853972,
    pk250:56.7, pk500:36.8, pk1m:19.2, pk2m:8.3, pBN:8.4, pBR:25.9
  },
  'Avantis/DFA Blend (TLH pair)': {
    color: "#1a6a55", cat: "opt", mu: 6.74, sigma: 20.5,
    p5:  [50000,37300,33900,32000,30700,29700,29200,28600,27900,27900,27300,27300,27100,27000,26900,26900,26700,26900,27200,27500,27600,27900,27900,28200,29000,29100,29800,29700,30200,31100,31000,31700,32500,33000,33000,33200,34000,34700,35700,36100,37300],
    p25: [50000,45700,45100,45300,46000,46500,47300,48100,49200,50200,51300,52500,53900,55700,57200,59100,60600,63100,64600,66700,68800,70800,72900,74900,77200,80100,82200,85000,86900,91200,94400,96800,100300,104000,107100,110900,115200,118900,123000,126800,132300],
    p50: [50000,52300,54900,57700,60500,62800,66100,69500,73000,75900,80100,83700,87700,91900,96600,101000,105800,111200,117100,122100,127700,133200,140400,146600,152400,159100,167200,175500,183900,193300,203300,212900,221400,232500,242300,253800,264300,279700,288900,302900,319500],
    p75: [50000,60100,66900,73400,79700,86200,92200,99700,107400,115900,124500,133300,141900,152000,161100,173000,184100,196600,209900,225500,238400,252100,268300,284400,304300,321100,343800,365900,385600,410300,434400,461800,486900,517300,552000,577900,611500,646800,683800,727800,766100],
    p95: [50000,73400,88700,104400,119100,135600,152400,170400,189500,210900,234000,255600,285200,313700,340600,377900,410800,450100,488200,536800,580100,633300,691200,748700,812100,883200,951300,1023500,1100600,1208700,1280800,1393400,1491400,1638100,1744500,1904300,2057800,2235200,2415800,2569700,2760800],
    t_mean:750519, t_p5:37277, t_p25:132348, t_p50:319482, t_p75:766145, t_p95:2760757,
    pk250:57.7, pk500:36.6, pk1m:19.1, pk2m:8.1, pBN:7.9, pBR:25.4
  },
  'Roth-Forward (Avantis/DFA)': {
    color: "#2d8a6a", cat: "opt", mu: 6.84, sigma: 21.0,
    p5:  [50000,37100,33700,31600,30200,29300,28800,27900,27300,26900,26600,26500,26400,26200,26200,26000,26200,26500,26900,27100,27400,27500,27400,27600,28200,28500,28900,29000,29800,29900,30500,30500,31500,31200,32300,33400,33800,34400,35000,35500,36300],
    p25: [50000,45500,44900,44900,45200,46000,46800,47500,48700,49700,51000,52000,53400,55100,56900,58600,59500,61500,62900,65300,67500,69300,71500,73800,76200,78100,80600,83700,86800,89000,92200,95700,99100,103000,106600,110100,113400,117800,121500,125800,130400],
    p50: [50000,52300,54900,57300,60300,63200,66000,69000,72200,76200,79400,83600,87800,91000,95300,99500,104300,109600,114600,120400,125600,131700,137600,143500,149900,157700,165200,173900,180300,190800,199400,210500,218300,228300,242000,253600,264300,279500,291900,305300,319200],
    p75: [50000,60300,67200,73300,79700,86500,93000,100500,108000,116400,124700,133100,142100,151300,162000,172100,185100,196300,210000,224200,236400,252300,267200,283900,302000,320200,339900,358600,381200,403900,429500,457600,488700,515600,549100,580600,611200,646900,682300,722400,770500],
    p95: [50000,74000,89200,104000,120900,137200,155000,172400,192200,213100,235500,259500,287500,318000,344000,375300,409800,445900,491200,534300,581400,627400,676600,735200,794800,860100,941200,1018900,1111100,1197500,1296600,1390300,1493900,1620400,1780900,1928000,2080600,2230200,2398700,2601300,2774100],
    t_mean:769604, t_p5:36296, t_p25:130384, t_p50:319197, t_p75:770453, t_p95:2774108,
    pk250:57.4, pk500:36.5, pk1m:19.2, pk2m:8.0, pBN:8.0, pBR:25.7
  },
  'Avantis Value Taxable+TLH': {
    color: "#4a2080", cat: "opt", mu: 6.64, sigma: 16.9,
    p5:  [50000,40100,37800,36300,35700,34900,34700,34500,34700,34800,35100,35400,35900,36500,36600,37300,37700,38400,39600,41100,41300,42500,42600,43900,45500,46700,47800,49200,50200,51800,53000,54500,55500,57000,58300,60500,61600,63400,65500,68200,69600],
    p25: [50000,47100,47300,48200,49400,50800,51900,53600,55200,57000,59100,61200,63300,65800,68100,70800,73800,76500,79400,82800,86300,89900,93100,96900,100800,104900,109600,114800,118600,123600,129300,135600,140800,147400,154200,161100,167700,174300,181600,190100,198800],
    p50: [50000,52800,55600,58700,61900,65100,68900,72700,76200,80600,84800,89300,94400,99700,104700,110600,116200,123000,129500,135500,142800,150800,158900,167700,177300,186200,195700,207500,218900,231000,243800,256600,270400,284100,300100,315500,334300,353100,371000,389700,408400],
    p75: [50000,59200,65100,71300,77600,84100,90500,97800,105100,113500,121300,129800,140000,149600,160400,171100,183100,195500,209600,225000,239400,254600,268000,287900,307300,327100,347800,372200,394900,422600,450400,474900,508200,539800,576900,615300,656100,695400,738400,782300,829600],
    p95: [50000,69200,82200,94700,107300,120700,135100,150200,167200,183100,202800,222700,245600,271800,298500,323800,348100,379400,414200,454900,492900,526300,575400,625200,665600,722600,787200,853800,918700,1007800,1091300,1184800,1282100,1375400,1465100,1590400,1723400,1851500,1992500,2140300,2301800],
    t_mean:716217, t_p5:69621, t_p25:198823, t_p50:408392, t_p75:829564, t_p95:2301794,
    pk250:67.8, pk500:42.5, pk1m:19.7, pk2m:6.5, pBN:2.5, pBR:15.0
  },
  'Avantis Value (no TLH)': {
    color: "#6a5080", cat: "opt", mu: 5.94, sigma: 16.9,
    p5:  [50000,39500,37000,35500,34500,33900,33300,32700,32600,33000,32700,33100,33400,33200,33400,33700,34100,34500,34800,35600,35800,36200,36700,37700,38100,38600,39400,40200,41100,41800,42400,43000,43500,44900,46300,47200,47500,48000,49100,50600,51700],
    p25: [50000,46700,46600,47100,47900,48900,50000,51300,52500,53900,55400,56700,58200,59900,61600,63700,65700,68300,69900,72100,74400,76500,79200,81700,85100,88000,91000,93800,97400,101000,104200,107700,111600,114100,118800,124100,128900,133900,138600,143600,148200],
    p50: [50000,52200,54900,57400,60100,63000,65700,69100,72400,75700,79300,82800,86500,90500,94700,99000,104000,108400,113300,118600,123900,129800,135800,142200,148500,155700,162900,169400,177900,186100,193600,202200,210000,221100,231400,243600,254700,267000,279400,292000,304700],
    p75: [50000,58800,64500,69900,75300,81200,87000,93400,99600,106800,114300,121000,128300,136700,145700,154600,163400,172900,183600,194600,207000,220100,232900,245800,259700,275200,288600,304800,322600,342900,363100,382800,408200,431300,454500,480700,506300,536400,566600,596600,631500],
    p95: [50000,69100,81600,93500,105000,117400,129800,145400,159600,174200,191100,207900,226400,246300,263800,287200,309800,337800,363100,398600,421500,459500,496400,530800,575500,620000,660200,720800,773000,834900,898900,969800,1034100,1091300,1186300,1281400,1364000,1468900,1588500,1677200,1808300],
    t_mean:541845, t_p5:51669, t_p25:148219, t_p50:304661, t_p75:631498, t_p95:1808262,
    pk250:57.2, pk500:32.2, pk1m:13.4, pk2m:4.1, pBN:4.7, pBR:22.0
  },
  'Orig-C': {
    color: "#5a6855", cat: "orig", mu: 6.97, sigma: 21.5,
    p5:  [50000,36500,33100,30800,29200,28200,27800,27100,26600,26100,25600,25400,25500,25400,25200,25400,25200,25200,25200,25400,25700,25900,26000,26600,26900,27400,27400,28300,28400,28700,29200,29400,29800,30200,29600,30800,31500,32100,33100,33400,34100],
    p25: [50000,45300,44500,44300,44700,45200,46200,47200,48400,49100,50300,51500,53000,54500,55700,57000,58700,61000,63100,64800,65700,68000,69800,72300,74400,76900,79500,82200,85300,87700,90000,93000,97100,99600,103800,108200,112200,115600,120300,123100,127500],
    p50: [50000,52500,54900,57300,60100,62900,65800,68900,72100,75800,79500,83500,87200,91700,96000,100200,104700,109900,115400,120900,126600,133500,139100,146700,154200,161800,167800,175400,184100,193000,201900,212000,222600,232400,244600,255800,267700,279200,292600,306000,322200],
    p75: [50000,60600,67300,73800,80400,86600,93800,101200,109100,117200,125300,134800,144200,153200,164200,174700,186500,200200,214200,228800,241400,256800,274900,291900,310500,330200,354300,375400,397400,417600,442900,470400,497400,522800,557900,594200,628700,675000,718700,764100,806900],
    p95: [50000,74400,90100,106000,122500,140600,157900,176400,196500,216100,244100,271300,297300,325000,356100,392000,427700,468800,510800,558700,605900,670400,722000,785300,843600,913100,1003500,1089800,1172700,1268700,1382300,1487100,1611800,1752300,1929500,2094200,2254000,2414100,2596800,2829800,3052000],
    t_mean:794988, t_p5:34087, t_p25:127480, t_p50:322205, t_p75:806945, t_p95:3051994,
    pk250:57.1, pk500:37.4, pk1m:20.2, pk2m:9.1, pBN:8.6, pBR:26.1
  },
  'Orig-D': {
    color: "#6a5080", cat: "orig", mu: 6.19, sigma: 15.5,
    p5:  [50000,40900,38600,37500,36500,36200,36000,36000,36200,36300,36400,36900,37400,38100,38800,39500,40300,41200,42200,43100,44500,45500,46300,47100,48400,50100,50600,51700,53100,54100,55300,57200,59100,60500,62500,64100,64600,67200,68700,71300,73400],
    p25: [50000,47300,47700,48400,49400,50700,52000,53600,55200,57000,58800,61000,63300,65500,68100,70700,73400,75900,78900,81800,85300,88500,92400,95700,99700,104000,108100,112000,117400,121800,126500,130700,136700,141500,147900,154000,160300,167100,175300,182600,190000],
    p50: [50000,52500,55200,58000,61100,64300,67400,70800,74300,78700,82500,86700,90500,95300,100500,105300,111300,117000,123200,129500,136400,143000,150300,157000,165100,174700,183700,193800,203000,213200,225100,234800,248400,259700,272800,285900,299300,315100,332200,347600,365000],
    p75: [50000,58300,64200,69700,75400,81200,87400,94000,100300,106900,114000,121700,130700,138700,148100,158200,168700,180500,191700,204100,216500,230400,245400,261400,277500,295100,313300,332300,353700,373400,394500,417500,445600,474400,501600,529700,557700,595600,629500,666700,701600],
    p95: [50000,67900,79000,90000,101000,112500,125600,138100,152200,167200,183000,200300,217100,237700,261700,283600,308000,332700,363600,390600,425000,458700,492700,534100,572200,617200,669900,719500,777900,835900,892400,966500,1038100,1131500,1202600,1281600,1394600,1495500,1597300,1732600,1852600],
    t_mean:590328, t_p5:73380, t_p25:190045, t_p50:365020, t_p75:701625, t_p95:1852555,
    pk250:65.4, pk500:37.4, pk1m:15.3, pk2m:4.3, pBN:2.0, pBR:15.0
  },
  'Orig-E': {
    color: "#8a7080", cat: "orig", mu: 5.49, sigma: 15.5,
    p5:  [50000,40400,38100,36700,35700,35200,34600,34600,34200,34100,34400,34200,34600,34900,35100,35400,35700,35900,36600,37300,37700,38600,38700,38800,39900,40500,40900,41700,42800,43300,44700,45600,46700,47600,48800,49800,51400,51400,52600,53600,55500],
    p25: [50000,47000,46900,47300,48000,48800,49600,50900,52200,53400,55100,56500,57900,59400,60900,63100,64900,66900,68900,70900,73700,75700,78200,80600,83200,85900,88700,91500,94700,98200,101600,105500,108500,112400,116500,120200,123600,129100,133800,137900,142800],
    p50: [50000,52100,54400,56600,59100,61700,64100,67000,69700,73000,76400,79600,83300,87000,90800,94400,98300,102900,107500,112400,117300,122800,128100,134300,139100,145000,151400,158100,166100,174000,181100,188500,195900,205200,214100,224500,233900,243100,253600,265800,276600],
    p75: [50000,58100,63000,67900,72800,78200,83200,88600,93900,99700,106300,112800,119600,126900,134400,142700,150400,158900,167800,177100,186600,195900,208000,219200,231400,243400,258900,273400,288500,303800,321500,340700,354700,374500,393200,413000,438300,459900,482500,505400,535300],
    p95: [50000,67100,78000,88000,98700,109700,120800,132600,145400,157500,173400,188700,203700,219400,238500,255800,275900,296000,317700,340700,367400,390000,419800,457000,488300,524400,560300,593800,639900,674500,730300,773400,824900,880400,942600,1008400,1077800,1151900,1230500,1308100,1391300],
    t_mean:447176, t_p5:55464, t_p25:142819, t_p50:276620, t_p75:535310, t_p95:1391309,
    pk250:54.2, pk500:27.1, pk1m:9.4, pk2m:2.4, pBN:4.1, pBR:22.9
  },
  'Concentrated Small-Value (SCV conc)': {
    color: "#852020", cat: "variant", mu: 6.92, sigma: 26.0,
    p5:  [50000,33700,29400,26500,24400,22700,21600,20800,19800,19000,18200,18000,17400,16900,16600,16100,16000,15800,15800,15400,15100,15200,14900,14400,14700,14200,14400,14100,14100,14000,14000,13700,13800,13800,13800,13700,13600,13600,13500,13500,13700],
    p25: [50000,43400,41900,41000,40700,40300,40400,40200,40100,40500,40800,41000,41200,42000,42400,42700,43300,44000,44800,45400,46100,46300,47300,48400,49300,50600,51700,52700,53200,54100,55300,55900,56800,58500,59200,60600,61800,63300,65000,65700,67700],
    p50: [50000,51900,53900,55600,57700,59600,61700,64200,66100,68400,70800,73000,75700,79000,81000,83900,87300,91100,94500,97500,101900,106700,109600,112900,117800,120200,124900,130000,134100,138800,143200,148600,152700,157500,163500,168700,173800,180200,186900,194100,200600],
    p75: [50000,62000,68600,75000,81700,88300,94900,102100,109000,116100,123600,131000,139800,147600,157000,166900,177000,187800,198700,211000,223800,235000,247500,259400,276200,291000,304400,318900,335500,355800,372300,394000,408800,429100,451400,473800,496800,524400,557500,584200,613200],
    p95: [50000,79900,98000,115900,134600,154500,177100,198400,224100,248500,275600,310300,342400,370800,407000,443800,479400,522800,572400,615700,679600,755300,804700,872400,925200,1009000,1055600,1153800,1256400,1333600,1438100,1555700,1672100,1773000,1908100,2046300,2194700,2384500,2596100,2743800,3034600],
    t_mean:790373, t_p5:13691, t_p25:67685, t_p50:200553, t_p75:613197, t_p95:3034554,
    pk250:44.7, pk500:29.3, pk1m:16.3, pk2m:8.2, pBN:19.4, pBR:40.2
  },
  'Deep-Factor + Momentum (+QMOM)': {
    color: "#8a5010", cat: "variant", mu: 6.79, sigma: 21.0,
    p5:  [50000,37100,33800,31500,30100,29100,28200,27500,27100,26600,26500,26400,26100,26100,26300,25900,26000,26400,26400,26700,27100,27300,27300,27700,28100,28600,28700,29400,29500,29900,30100,30500,31000,31200,31600,32200,32900,33000,34100,34500,35800],
    p25: [50000,45300,44800,44700,45000,45700,46300,47200,48000,48800,50300,51400,52500,53800,55600,56800,58300,60000,62300,64100,65800,67700,70400,72400,74100,76600,78700,81900,84300,87700,90500,93600,97100,100700,102700,107600,111200,114500,118800,123400,127200],
    p50: [50000,52300,54600,57100,60000,62600,65300,68300,71400,75000,78700,82200,86200,90600,94800,99500,104900,109400,113200,119400,124400,130600,136500,143400,148800,156100,164300,170800,180200,188500,196600,206000,216300,225400,237300,247000,258800,270900,283600,297700,313000],
    p75: [50000,60200,66700,73100,79200,86200,92800,99800,106500,114200,123300,131300,140400,150100,159500,170800,181600,193800,207100,221400,236200,250200,267200,282600,300800,319700,338800,361000,383100,406000,429600,460600,486200,513800,548600,578800,609500,651900,691100,725100,768000],
    p95: [50000,73800,88800,102900,119000,134900,152900,171400,190500,210000,234200,259600,284300,309900,340000,372500,409200,445300,486700,522000,574900,625000,685800,744100,809100,875800,953500,1034000,1124100,1228100,1321200,1418800,1562400,1636600,1791800,1967000,2141200,2306000,2433600,2645000,2809600],
    t_mean:766350, t_p5:35799, t_p25:127215, t_p50:312972, t_p75:767999, t_p95:2809595,
    pk250:56.5, pk500:36.1, pk1m:19.2, pk2m:8.4, pBN:8.3, pBR:26.3
  },
  'Larry Portfolio 30/70 (Larry)': {
    color: "#6a1f1f", cat: "variant", mu: 5.51, sigma: 8.0,
    p5:  [50000,46200,46100,46500,47300,48400,49500,50600,52000,53500,55100,57100,59100,61100,63100,65400,68100,70200,72800,75600,78400,82000,84300,87600,91300,95400,99200,102800,107900,111600,115900,120700,125900,131500,137000,142300,148600,154800,161600,167600,175200],
    p25: [50000,49900,51400,53300,55300,57600,59800,62300,65100,67900,71000,74100,77600,81100,84800,88600,92500,97100,101800,106300,111500,116700,122200,127800,134100,140800,148000,154400,162000,169300,177400,186300,195700,205200,214800,225500,235600,247500,260000,271700,284700],
    p50: [50000,52700,55500,58500,61600,64900,68400,72000,75800,79900,84200,88600,93400,98500,103800,109500,115300,121600,128100,134800,142000,149800,157700,165800,174400,183800,193700,204200,215400,226500,238800,251900,264300,278600,293400,307800,324400,341900,360600,380700,400400],
    p75: [50000,55600,59800,64000,68600,73200,78200,82900,88200,93800,99800,105800,112800,119700,127000,135000,143100,152100,161200,170700,181100,191500,202900,215000,228000,241800,256400,271700,286900,302500,320200,338500,358200,380600,402400,425200,450300,476100,504600,532800,562600],
    p95: [50000,60100,66900,73500,80000,86900,93900,101600,109900,118200,127200,137100,147300,158400,169800,182100,194200,208700,224100,239800,255800,273600,293100,311800,332300,354200,379700,402300,430500,459600,488000,519900,553700,591500,630600,669600,713200,759400,809900,865600,915400],
    t_mean:454983, t_p5:175186, t_p25:284711, t_p50:400400, t_p75:562565, t_p95:915447,
    pk250:82.4, pk500:32.9, pk1m:3.5, pk2m:0.1, pBN:0.0, pBR:1.5
  },
  'Two-Fund Deep Value (2-fund)': {
    color: "#a85818", cat: "variant", mu: 6.83, sigma: 22.0,
    p5:  [50000,36300,32500,30400,28900,28000,27300,26600,25800,25700,25200,25200,24700,24500,24500,24300,24400,24400,24100,24000,24300,24500,24600,24700,24500,24900,24900,25300,25600,25600,26100,26500,27500,27600,28100,28300,29000,29200,29400,30200,30400],
    p25: [50000,45000,44000,44200,44400,44900,45500,46000,47100,47900,49200,50100,51400,52700,54000,55700,57400,58300,59900,61700,63200,65700,67100,69800,71200,72800,74900,77200,79300,81900,84600,86400,89000,92000,94000,96700,100400,103500,106700,111000,114100],
    p50: [50000,52100,54400,57200,59900,62600,65300,68400,71100,74200,77900,81300,85400,88900,93400,97800,102200,106600,111300,117700,122400,127300,133500,139400,145800,153000,159800,166500,174900,180600,188900,199000,208300,216300,226400,237600,245800,256600,270400,281700,292600],
    p75: [50000,60500,67100,73900,80200,86800,93500,100000,107200,115900,124600,132300,142000,151900,161500,172100,183300,196100,207600,219000,232100,250300,263500,278500,294800,313700,336500,356300,379000,400300,421900,451100,478300,508500,533000,566000,591600,620100,655300,696900,735400],
    p95: [50000,74600,90900,106000,122800,140500,158200,175400,197000,218000,243900,267000,293300,321600,353500,386700,421300,467000,504000,549400,599300,646000,710500,768100,837600,901500,979800,1070700,1158700,1246800,1334200,1471400,1573200,1690300,1829900,1974200,2117700,2298700,2433300,2636700,2814200],
    t_mean:768645, t_p5:30442, t_p25:114126, t_p50:292590, t_p75:735363, t_p95:2814206,
    pk250:54.6, pk500:34.8, pk1m:18.7, pk2m:8.1, pBN:10.1, pBR:28.9
  },
  'Avantis-Only Factor (PWL)': {
    color: "#2d8a6a", cat: "variant", mu: 6.59, sigma: 19.5,
    p5:  [50000,38100,34900,33000,31800,30700,30100,29400,29200,29200,29100,29300,29200,29300,29600,29500,29700,30000,30100,30200,30700,31000,31300,31400,31700,32700,33000,33400,34100,34700,35100,36100,36900,38000,37700,38400,39300,40100,40800,41500,42600],
    p25: [50000,46000,45600,45700,46200,47100,48000,48900,50200,51600,52800,54300,56400,57700,59400,61100,62800,65000,66700,69100,70900,73300,75600,78400,80800,84400,86500,89200,92800,95600,99400,102400,106600,110800,115900,119400,124100,129000,133300,138700,142200],
    p50: [50000,52400,55100,57600,60500,63400,66300,69300,72500,76500,79400,83700,88000,92100,96500,101100,106300,111500,115900,121500,127600,133900,141100,147800,154100,162400,169500,176400,184500,195000,202600,212600,222400,234100,246000,258500,272400,286300,297500,313400,328000],
    p75: [50000,59700,66300,72300,78700,84700,91700,98300,105300,112300,120800,128900,137600,147300,158100,168500,178700,190200,201400,215100,228300,243000,259000,275800,293300,313500,333100,350100,373300,394300,417400,443600,466400,490200,528300,555100,586400,622600,663200,702800,747300],
    p95: [50000,72300,86600,99700,114200,130000,146800,163300,181600,200000,220800,244200,264900,293100,316400,347000,379500,413200,453100,489700,528300,573200,616000,678200,734000,791700,866500,937200,1002200,1078200,1160900,1271900,1381900,1495600,1614000,1724100,1863600,2016300,2151900,2314300,2509500],
    t_mean:701840, t_p5:42632, t_p25:142241, t_p50:328040, t_p75:747345, t_p95:2509464,
    pk250:58.8, pk500:36.3, pk1m:18.0, pk2m:7.3, pBN:6.4, pBR:23.4
  },
  'Merriman Ultimate': {
    color: "#2a6020", cat: "compare", mu: 6.22, sigma: 20.5,
    p5:  [50000,37000,33800,31700,29900,28800,28200,27400,26800,26300,26100,25700,25500,25600,25500,25300,25500,25400,25500,25600,25400,25800,25900,26200,26000,26000,26200,26500,26500,26900,27200,27400,27700,28000,28300,29200,29300,29100,29600,29600,30700],
    p25: [50000,45400,44700,44700,44800,45200,45800,46400,47200,47800,48700,49600,50900,52000,53300,54100,55600,57100,58100,59400,61000,62600,64400,66300,68300,69800,71400,73700,75800,77900,80500,82600,85400,87700,90000,93600,95500,98900,101900,105100,107600],
    p50: [50000,52000,54300,56600,59100,61800,64400,66800,69800,72900,76000,78900,82400,85700,89400,93600,96900,101000,105800,109400,113600,118800,123800,129800,134800,140900,146100,152700,158900,165000,172800,178800,186800,196200,204900,213800,223000,232100,240300,250100,261200],
    p75: [50000,60000,66200,71900,78000,84400,90400,96800,103500,110800,117800,125900,134600,142100,151400,161100,169900,180300,191800,203900,215300,227700,239900,254000,268100,281900,296600,314300,330900,347900,367400,388600,408100,433400,454900,481200,505900,534800,566800,599700,628800],
    p95: [50000,73500,87800,102100,116000,131500,146700,164100,182500,204000,224800,247100,268500,292500,322900,348300,376700,410400,445300,484300,518600,565000,610400,655700,706700,767500,825900,897400,947200,1023700,1090400,1194100,1282500,1359600,1468700,1568900,1697400,1811100,1952900,2122200,2239900],
    t_mean:619732, t_p5:30738, t_p25:107566, t_p50:261166, t_p75:628783, t_p95:2239856,
    pk250:51.2, pk500:31.2, pk1m:15.0, pk2m:6.0, pBN:10.3, pBR:30.5
  },
  'Swedroe 5-Fund': {
    color: "#4a7838", cat: "compare", mu: 6.02, sigma: 19.5,
    p5:  [50000,37700,34600,32700,31000,30000,29000,28600,28200,27800,27200,27400,26800,27000,27000,27500,27100,27200,27600,27100,27300,27700,27800,28100,28400,28400,28800,29400,29700,29600,29800,30200,31100,31500,31700,32200,33000,33000,33900,34200,35100],
    p25: [50000,45700,45000,45200,45200,46000,46500,47300,48000,48900,49800,50800,51800,53100,54200,55800,57200,58600,59900,61600,63800,65300,67400,69000,70500,72700,74000,76100,78600,81500,83600,85900,89200,91400,93700,97700,100000,103500,107100,111000,114800],
    p50: [50000,52100,54300,56600,59200,61700,63900,66900,69500,72600,75500,78900,82000,86000,89100,93000,96200,100300,104800,109800,114200,119200,123400,128600,133800,139400,146300,150900,157900,165200,173000,180300,187500,194400,203200,212100,219900,229500,241000,251000,260800],
    p75: [50000,59400,65300,70900,76500,82100,88000,94400,100600,107500,114800,122000,129200,137800,146300,155300,165200,173000,182300,193100,205400,216700,228400,241600,255500,267900,284400,298500,317000,334300,348600,369600,392900,419200,436600,466200,488700,514500,539000,570400,602700],
    p95: [50000,71300,85300,97700,111100,124900,140200,156600,173500,191000,207900,230900,249600,270600,294200,320300,343600,376700,410100,442300,472200,516100,561200,609100,654700,700900,760100,815200,877300,936200,1007400,1076400,1146700,1247200,1337400,1421600,1527800,1634700,1731500,1839000,1988300],
    t_mean:562537, t_p5:35053, t_p25:114789, t_p50:260771, t_p75:602677, t_p95:1988299,
    pk250:51.5, pk500:30.0, pk1m:14.0, pk2m:5.0, pBN:8.7, pBR:29.4
  },
  'Bogleheads 3-Fund': {
    color: "#888780", cat: "compare", mu: 5.06, sigma: 14.5,
    p5:  [50000,40900,38600,37400,36800,36000,35500,35200,35300,35300,35300,35000,35200,35700,36200,36100,36600,37000,37200,37500,38600,39000,39300,40100,40700,41200,42100,43100,43500,43800,44700,45700,46000,46600,48100,48900,50300,51200,52400,52700,54300],
    p25: [50000,47100,47200,47700,48400,49200,50400,51500,52600,53800,54900,56300,57600,59200,60600,62400,63900,66000,68000,70100,72000,73900,76400,78400,80900,83700,86200,88600,91300,94300,97600,100300,103500,106200,110500,114200,117700,122100,125900,130800,134000],
    p50: [50000,52100,54200,56600,59000,61300,63800,66600,69000,72100,74900,78400,81300,84500,88100,91800,95200,98900,102900,107300,111400,116200,120700,125700,131600,136400,142900,148300,154500,160400,166700,174000,181800,188400,196100,204500,213400,222200,230800,240300,249500],
    p75: [50000,57500,62100,66800,71400,76200,80800,85600,90900,96200,102100,107900,114000,120600,126800,134300,141300,148800,156500,164700,173600,182500,192200,201300,211300,222500,234000,244500,258300,271900,286500,301000,316900,331300,348100,364500,381100,399100,419400,441000,462400],
    p95: [50000,66000,75500,84700,93900,104300,114900,124300,135100,147800,159900,173300,185400,201300,216200,230600,247100,262000,281800,301700,323700,346300,370000,393600,419400,444700,476100,509600,538600,569400,608200,651000,693300,733000,775600,822600,878600,929500,993600,1052700,1121600],
    t_mean:378320, t_p5:54335, t_p25:133996, t_p50:249545, t_p75:462416, t_p95:1121643,
    pk250:50.0, pk500:22.5, pk1m:6.5, pk2m:1.1, pBN:4.1, pBR:25.1
  },
  'Ferri Core-4': {
    color: "#9a8a7a", cat: "compare", mu: 5.05, sigma: 13.5,
    p5:  [50000,41800,39700,38800,37900,37300,37200,37400,37500,37400,37700,38000,38400,38700,39100,39400,39900,40500,41300,41800,42400,42800,43500,44700,45200,46400,47200,48200,49300,50300,51400,52200,53500,54300,55300,56900,58400,59600,60700,62700,64300],
    p25: [50000,47600,47900,48300,49400,50400,51400,52500,53800,55200,56800,58300,59800,61900,63100,64800,66800,68800,70900,73200,75100,77800,80300,82900,85900,88900,91700,94600,97700,101200,104400,108200,112500,115800,120100,124300,128400,132100,137100,141300,146800],
    p50: [50000,52100,54500,56600,59000,61600,64000,66800,69700,72700,75600,78700,82200,85600,89000,93100,96700,100600,104700,109000,113900,118600,123400,128800,134200,139400,145200,151700,157800,164600,171100,179800,187000,195800,204400,214000,221900,230500,240300,250300,261200],
    p75: [50000,57000,61700,66300,70900,75300,80200,84800,89900,95700,100900,106800,113400,119100,125800,133100,140100,147400,155000,163500,172400,181600,190400,200700,211000,221000,232200,244900,257200,269100,283000,297600,312000,329400,348000,365000,384800,402800,426800,446200,469900],
    p95: [50000,64900,74100,83000,91800,100900,110200,119600,129800,141100,152400,165400,178200,191400,206400,222100,237700,255300,270300,289900,310500,330000,353400,378700,402000,431100,460800,493600,521900,554300,585800,629300,668100,712000,745900,799400,844600,888100,940400,1003300,1057600],
    t_mean:378498, t_p5:64275, t_p25:146776, t_p50:261171, t_p75:469907, t_p95:1057605,
    pk250:52.1, pk500:22.8, pk1m:5.8, pk2m:0.9, pBN:2.6, pBR:21.7
  },
  'Golden Butterfly': {
    color: "#b0a878", cat: "compare", mu: 4.27, sigma: 11.5,
    p5:  [50000,42800,41200,40200,39500,39100,38800,39100,39000,39300,39400,39500,39900,40600,41000,41400,42200,42400,42800,44000,44600,45300,46200,47000,47800,48400,49200,50600,51100,52000,52900,53800,54500,55800,57000,57800,58900,60400,61500,63100,63900],
    p25: [50000,47900,48200,48700,49300,50300,51400,52400,53600,54600,55900,57400,58800,60300,61700,63500,65400,67300,69200,71000,73100,75200,77200,79400,81700,83800,85900,88700,91400,93500,96600,99800,101800,105300,108500,111500,115500,119300,122300,126000,130100],
    p50: [50000,51800,53700,55600,57700,59700,61800,64200,66900,69100,71600,74200,77100,80100,82800,86000,89200,92400,95700,99200,103000,106800,111400,115500,119800,123600,128300,132800,137400,142800,147800,153800,159200,165100,171100,176900,183800,190600,197200,203900,211200],
    p75: [50000,56000,60000,63700,67500,71000,74900,79200,83300,87400,91900,96600,101400,106000,111200,117200,122300,127800,133700,139600,145700,152200,159200,166200,173000,181100,190000,198700,207800,216500,226600,236900,248000,259200,270600,282600,295100,306700,320400,332600,349500],
    p95: [50000,62600,70100,77300,84500,91200,98200,106900,113900,121800,130000,139700,148900,159200,169400,179700,190400,201900,213100,224600,236600,252200,267400,281400,301800,319000,335400,351700,371200,392300,416500,438900,459400,487200,507100,537000,564100,593100,626900,655500,698800],
    t_mean:275886, t_p5:63854, t_p25:130088, t_p50:211224, t_p75:349542, t_p95:698834,
    pk250:41.0, pk500:12.1, pk1m:1.5, pk2m:0.0, pBN:2.3, pBR:26.3
  },
  'VT (Total World)': {
    color: "#b0aa9a", cat: "compare", mu: 5.03, sigma: 16.5,
    p5:  [50000,39400,36600,34900,33800,32800,32200,31400,31100,30600,30400,30400,30400,30300,30400,30500,30300,30800,31100,30800,31100,31200,31300,31800,31600,31800,32100,32900,33100,33800,34300,34600,34800,34900,35800,36500,36900,37400,37800,38100,38900],
    p25: [50000,46300,45900,46000,46300,46800,47400,48100,48900,49800,50600,51400,52600,53700,54900,56000,57300,58500,60100,61600,63000,64500,66200,68300,69600,71500,73200,75400,77300,78900,81400,82800,85700,87400,90300,92600,94500,97300,100400,102800,106400],
    p50: [50000,51900,53800,55900,57800,60000,62100,64500,67100,69500,72100,74700,77300,80200,83200,86800,90000,93000,96500,100100,104900,108600,111700,115900,120400,124800,130100,134900,139500,144700,150600,155400,161200,167000,174300,180700,186600,194100,200500,208300,216300],
    p75: [50000,58000,62800,67400,72100,77100,81500,86500,91500,97300,102800,108600,114500,120100,126500,132200,139700,147500,156000,163800,171600,179500,188300,196600,207500,217400,230800,241000,252000,263600,276700,290500,303400,316500,332100,347200,366500,382300,401300,417300,436500],
    p95: [50000,68200,79000,89300,99800,109700,121500,132400,144100,157100,170300,185100,199200,213500,229400,246700,264300,285600,301200,324800,349000,369700,394700,423800,448900,476700,511000,545400,586300,625700,661900,695900,747400,788500,830900,882600,937800,1007100,1061800,1130300,1195100],
    t_mean:372534, t_p5:38927, t_p25:106413, t_p50:216349, t_p75:436487, t_p95:1195061,
    pk250:44.4, pk500:21.1, pk1m:7.1, pk2m:1.6, pBN:8.1, pBR:32.7
  },
  'AVGE': {
    color: "#555048", cat: "single", mu: 5.97, sigma: 17.5,
    p5:  [50000,39200,36100,34300,33400,32400,32000,31500,31300,31400,31400,31200,31000,31200,31500,31600,32200,32400,32500,33400,33700,34300,34700,34800,35200,35900,36200,36800,37100,38000,38900,39700,40400,41000,42200,43000,43500,44300,45400,46100,47400],
    p25: [50000,46400,46100,46300,46900,47600,48700,49900,51100,52400,53800,55100,56600,58500,60400,62100,64300,66500,68000,70200,72700,74700,77200,79800,82200,85000,87400,90400,94200,97400,101100,104300,107700,111700,116200,120300,124200,128500,133100,139400,143800],
    p50: [50000,52200,54400,56900,59700,62200,65300,68400,71500,74600,78100,81300,84900,89100,93400,97700,102800,106800,111600,116700,123200,128500,134800,141200,146300,154100,160800,169200,175500,183800,193100,201600,210400,218400,229000,238300,249600,261000,273200,285200,297700],
    p75: [50000,58700,64400,69900,75600,81200,86800,92900,99800,106700,113800,121000,128700,137300,145500,154800,164000,174000,184600,196200,207700,219600,231500,246000,260400,275100,290600,308500,323500,341400,360100,381000,401600,425300,448500,474100,497700,524600,552700,586500,613100],
    p95: [50000,69400,82100,94200,105600,117700,131100,145800,159700,176700,192000,208700,227900,247200,272800,298400,321900,347100,375600,402300,438000,463300,510900,543200,587300,630000,679000,735800,784900,854800,917100,979000,1038400,1132200,1215200,1289300,1381300,1471200,1591300,1702500,1806400],
    t_mean:542223, t_p5:47427, t_p25:143770, t_p50:297715, t_p75:613089, t_p95:1806411,
    pk250:56.5, pk500:31.5, pk1m:13.2, pk2m:4.2, pBN:5.5, pBR:23.2
  },
  'DFAW': {
    color: "#706b62", cat: "single", mu: 5.65, sigma: 16.5,
    p5:  [50000,39800,37300,35400,34400,33600,33100,32900,32800,32700,32600,32600,32500,32800,33100,33400,33800,34000,34000,34000,34800,35500,35800,36500,36800,37500,37900,38500,39200,39800,40600,41100,41900,42500,43100,44000,45100,46300,47400,48500,49100],
    p25: [50000,46800,46500,46900,47500,48400,49300,50300,51400,52700,53700,55100,56400,58300,60400,62000,63700,65800,67600,69700,71700,74200,76700,78600,81100,83600,86000,88900,92500,95100,99000,102000,104400,108900,111200,114900,119300,122700,127800,132200,136400],
    p50: [50000,52400,54500,56900,59300,61900,64500,67300,70300,73300,76300,79800,83500,87300,90900,95200,99300,103800,108200,112600,117500,123200,128700,135200,140200,147100,152900,159200,166300,174600,182000,189000,198300,206900,216100,228000,236200,244100,254500,268800,278400],
    p75: [50000,58500,63800,69300,74100,79400,85000,90200,96500,102500,108800,115000,122000,129900,137800,146700,154900,165100,172800,184800,193800,204900,216500,229200,241100,255600,268300,284100,300700,317600,335200,353900,373100,392200,414900,436500,459600,480800,509400,533400,561000],
    p95: [50000,68400,80300,91100,102900,113800,125700,138800,152100,165100,181700,195800,213800,234200,256500,274500,296300,318600,345700,370300,401400,431000,459600,493400,529300,573600,616100,662000,700800,752400,807800,873900,932500,988200,1051000,1150400,1227000,1299900,1380200,1462900,1561800],
    t_mean:478117, t_p5:49094, t_p25:136409, t_p50:278405, t_p75:560984, t_p95:1561778,
    pk250:54.0, pk500:28.7, pk1m:11.0, pk2m:2.9, pBN:5.1, pBR:24.5
  },
  'Index TDFs (VTTSX)': {
    color: "#9a7124", cat: "tdf", mu: 4.32, sigma: 15.5,
    p5:  [50000,40000,37100,35200,33900,32900,31900,31400,31200,30600,30000,29800,29700,29600,29300,29300,29100,29200,29200,29200,29200,29300,29700,29500,29800,30100,29600,30000,30300,30600,30800,30900,31700,31500,32100,32100,32400,32400,32700,33100,33600],
    p25: [50000,46400,45800,45600,45900,46000,46600,47000,47500,48000,48900,49700,50500,51200,52100,53300,54200,55500,56500,57500,58500,59800,60500,62000,63300,64700,65900,67300,68500,70000,71600,72900,74800,76300,77300,79600,81600,83700,85800,87200,89200],
    p50: [50000,51600,53200,54900,56500,58200,60100,61900,63900,66200,68500,70400,72400,74700,77300,79700,82000,84600,87600,90600,93600,96400,100100,103000,106400,109700,112900,116000,120000,123500,127100,130600,134300,139200,144000,148800,153500,159200,163700,168500,173300],
    p75: [50000,57200,61600,65900,69700,73700,77600,81700,86300,90400,95000,99900,105000,109600,114700,119300,124600,130400,135500,142300,149700,156100,162600,170100,177100,185400,192200,199400,208500,217800,227400,236100,246800,256500,267000,277600,290000,301500,312000,326100,338000],
    p95: [50000,66500,76300,85400,94500,103100,113400,122700,132000,142500,153500,164600,176900,186300,199500,214100,229700,243200,257200,273400,292200,310000,327900,348700,368300,385200,412100,433200,454600,483200,511600,538000,559900,595100,630200,669900,705600,737100,778500,823500,867600],
    t_mean:278542, t_p5:33571, t_p25:89241, t_p50:173284, t_p75:338026, t_p95:867614,
    pk250:35.7, pk500:14.0, pk1m:3.7, pk2m:0.6, pBN:10.7, pBR:39.6
  },
  'FFSFX (active)': {
    color: "#852020", cat: "tdf", mu: 3.45, sigma: 15.5,
    p5:  [50000,39500,36300,34400,32900,31300,30500,29700,28900,28500,27900,27200,27000,26500,26000,25700,25500,25400,25200,25000,24700,25000,25000,24900,24800,24800,24700,24600,24400,24200,24000,24100,24200,24200,24100,24500,24300,24400,24100,24500,24300],
    p25: [50000,46000,45100,44700,44400,44400,44400,44500,44700,44700,45000,45100,45200,45500,45600,46000,46600,47300,47700,48200,48800,49300,50000,50900,51600,52000,52500,53400,53800,54900,55700,56500,57100,57800,58600,59500,60400,61500,62200,62900,63900],
    p50: [50000,51000,52200,53500,54800,56100,57500,58900,60300,61600,62900,64200,65500,66700,68200,69900,71300,72900,74300,76200,78400,80300,82400,84200,86000,87900,89800,91900,93800,95500,98200,100600,102600,105100,107500,110800,113200,115900,118300,121600,124100],
    p75: [50000,56800,60700,64300,67600,70700,74100,77600,81000,84200,87900,91200,94600,98100,101400,105500,109300,113000,117100,121500,125300,130100,135100,139700,144600,149300,153800,158800,163000,168500,175200,180300,185200,190500,197500,202700,210700,217000,223300,231500,237500],
    p95: [50000,66300,75200,83600,91600,98900,107500,115800,123800,132400,142600,150100,160200,168200,178000,191200,199200,213200,222100,235100,246700,259600,270400,286000,300200,315700,330800,348400,364700,376400,395400,415600,439800,453300,473200,502000,518900,548200,567200,599000,621700],
    t_mean:199977, t_p5:24322, t_p25:63886, t_p50:124101, t_p75:237525, t_p95:621749,
    pk250:23.2, pk500:7.7, pk1m:1.7, pk2m:0.2, pBN:17.9, pBR:53.3
  },
  '401k-A Clean Factor': {
    color: "#3878cc", cat: "k401", mu: 5.91, sigma: 17.5,
    p5:  [50000,39800,36900,35500,34100,33400,33300,32900,32700,32600,32300,32100,32100,32500,32700,33200,33900,33800,34100,34900,35600,35900,36300,37000,37600,38300,38900,39100,40000,41000,41500,42700,42900,43900,44100,45100,46500,48100,48400,49200,50800],
    p25: [50000,46700,46500,46900,47400,48400,49500,50500,52000,53400,54600,56300,57900,59500,60800,62700,64900,67300,69200,71400,73800,76000,78100,81200,84000,87300,89600,92900,96000,99800,103200,106200,110600,114300,118600,122600,126800,131800,135800,141100,146500],
    p50: [50000,52300,54800,57100,59700,62600,65500,68400,71900,75000,78500,82000,86100,89700,93500,97600,102700,107200,111800,117300,122600,128300,134400,141400,148000,155100,161200,168300,176900,184800,193400,204500,213000,223400,232700,243800,253000,264300,276700,290000,304300],
    p75: [50000,58500,64400,69900,75300,80600,86500,92800,98900,105500,112300,119000,127700,134600,143400,152600,161400,171500,181000,193000,205400,216400,229300,244400,257400,273400,288600,306200,323200,342200,360500,382700,402700,426900,450700,474100,502400,531600,563000,590700,622000],
    p95: [50000,69100,81200,92300,103100,116500,129200,142300,157600,173100,189100,208600,224000,246400,266200,288100,313700,341400,368300,400200,431000,468600,502700,548600,591000,628300,679400,727500,778800,835100,889300,963900,1034700,1093800,1172500,1253900,1337100,1442700,1529200,1647500,1775100],
    t_mean:535676, t_p5:50798, t_p25:146491, t_p50:304262, t_p75:622050, t_p95:1775138,
    pk250:57.1, pk500:32.1, pk1m:13.3, pk2m:3.9, pBN:4.9, pBR:22.6
  },
  '401k-B Mini intl-tilt Roth sleeve': {
    color: "#5fa0e0", cat: "k401", mu: 5.94, sigma: 17.8,
    p5:  [50000,39200,36500,35200,34200,33500,32900,32500,32300,32300,32400,32600,32600,33100,33100,33400,33800,34200,34500,34900,36000,36900,37800,38000,38700,39200,40000,40200,41700,42400,43900,44200,45900,46600,47900,48500,49500,50200,51400,53000,53700],
    p25: [50000,46600,46500,46900,47600,48500,49800,51000,52500,54000,55500,57100,58700,60800,62900,64900,67700,69400,71700,74000,77000,79900,82200,85000,88100,91100,94000,97900,101400,104800,108700,112600,116500,120500,124700,129500,135100,140200,145500,151600,156100],
    p50: [50000,52500,55100,57600,60600,63400,66300,69600,73200,76900,80500,84700,88600,92600,97000,102000,106800,112000,116900,122300,129100,135500,142200,149200,155800,163500,171600,179000,188300,197600,205700,216100,226700,237900,248500,261400,272200,285300,300800,315100,328900],
    p75: [50000,59100,65200,70800,76300,82800,88600,95200,102000,108800,116400,124500,133400,141200,151000,159100,170400,180500,193200,204400,217500,232300,247500,264100,277600,295900,312000,330100,348300,370200,390700,417100,440000,466600,493200,525400,556300,588300,624300,660900,705000],
    p95: [50000,69700,83200,94100,107000,120600,134200,150300,165200,183000,203000,221700,242800,267400,290200,313900,337800,366000,402600,436500,467000,507500,545800,589800,634600,687700,740900,802100,869600,937300,1008200,1077300,1155800,1237700,1333500,1424300,1528300,1632900,1776200,1872100,2026300],
    t_mean:609473, t_p5:53693, t_p25:156086, t_p50:328931, t_p75:704972, t_p95:2026323,
    pk250:59.7, pk500:36.0, pk1m:15.9, pk2m:5.2, pBN:4.3, pBR:20.5
  },
  '401k-C Pure 3-Fund': {
    color: "#90b8d8", cat: "k401", mu: 5.61, sigma: 16.5,
    p5:  [50000,40300,37800,36200,35200,34600,34000,33700,33600,33700,33500,33600,33700,33900,34600,35000,35400,36000,36400,36800,37600,37900,38900,39000,39700,39800,41200,42400,42200,43400,44000,44700,45100,46000,47500,48700,49400,50700,52100,54100,55600],
    p25: [50000,46900,46900,47100,48000,49000,50100,51400,52600,53800,55300,57000,58500,60300,62000,63800,65800,67800,69900,72300,74300,77100,79700,82000,85000,88100,91200,94100,97200,101000,103900,107200,110000,114300,117900,122100,126800,131400,136100,140800,145700],
    p50: [50000,52300,54600,57000,59500,62100,65100,68200,71200,74100,77500,81000,84700,88600,92600,96800,101000,106500,110700,115900,121700,126800,132800,138800,144700,151100,158200,165400,172300,180600,187600,197200,205300,214400,224700,231900,243600,254900,265100,276400,288400],
    p75: [50000,58000,63600,68700,73500,78700,84400,90300,95800,102500,108900,115600,123300,130800,138200,146800,155400,165000,175600,186000,196700,207900,219800,231800,244400,258000,274300,290300,305500,321200,339300,357300,377600,396700,417400,441600,466700,488800,516000,541700,570100],
    p95: [50000,67800,79100,89900,100500,111700,123500,135700,149100,162400,177800,193600,209500,226000,245300,268500,289000,310200,335600,360500,390200,415400,453500,480200,514400,557300,594100,634400,678700,728700,793700,850400,908000,962100,1036700,1110200,1186700,1263400,1328900,1435300,1548100],
    t_mean:481852, t_p5:55584, t_p25:145718, t_p50:288369, t_p75:570116, t_p95:1548127,
    pk250:55.8, pk500:29.3, pk1m:11.2, pk2m:2.7, pBN:4.0, pBR:22.5
  },
};

(function() {
  if (typeof Chart === 'undefined') return;
  
  const YEARS_ARR = Array.from({length: 41}, (_, i) => i);
  
  // Filter state
  const activeCats = new Set(['primary']);
  
  // Helper: get filtered portfolio names
  function getFiltered() {
    return Object.entries(mcAll).filter(([_, d]) => activeCats.has(d.cat)).map(([name, _]) => name);
  }
  
  // ── STATS TABLE RENDERING ──
  function renderStatsTable() {
    const tbody = document.getElementById('mcStatsBody');
    if (!tbody) return;
    const names = getFiltered();
    const fmt$ = v => (v >= 1_000_000) ? '$' + (v/1_000_000).toFixed(2) + 'M' : '$' + Math.round(v/1000) + 'K';
    const rows = names.map(name => {
      const d = mcAll[name];
      const catClass = (d.cat === 'primary') ? 'rec' : (d.cat === 'variant' || d.cat === 'compare') ? 'multi' : (d.cat === 'opt') ? 'opt-row' : (d.cat === 'intl_v2' || d.cat === 'intl_v1') ? 'intl-row' : (d.cat === 'tdf') ? 'tdf' : '';
      return `<tr class="${catClass}"><td><strong>${name}</strong></td><td class="mono">${d.mu}% / ${d.sigma}%</td><td class="mono">${fmt$(d.t_mean)}</td><td class="mono warn">${fmt$(d.t_p5)}</td><td class="mono">${fmt$(d.t_p25)}</td><td class="mono">${fmt$(d.t_p50)}</td><td class="mono">${fmt$(d.t_p75)}</td><td class="mono yn">${fmt$(d.t_p95)}</td><td class="mono">${d.pk500}%</td><td class="mono">${d.pk1m}%</td></tr>`;
    });
    tbody.innerHTML = rows.join('') || '<tr><td colspan="10" style="text-align:center;color:var(--ink3);padding:1rem">No portfolios selected — choose a category above.</td></tr>';
  }
  
  // ── MEDIAN PATHS LINE CHART ──
  let fanChart = null;
  function renderFanChart() {
    const canvas = document.getElementById('mcFanChart');
    if (!canvas) return;
    if (fanChart) fanChart.destroy();
    const names = getFiltered();
    const datasets = names.map(name => {
      const d = mcAll[name];
      return {
        label: name,
        data: d.p50,
        borderColor: d.color,
        backgroundColor: 'transparent',
        borderWidth: (d.cat === 'primary') ? 2.5 : 1.5,
        pointRadius: 0,
        tension: 0.25,
      };
    });
    fanChart = new Chart(canvas, {
      type: 'line',
      data: { labels: YEARS_ARR, datasets },
      options: {
        responsive: true, maintainAspectRatio: false,
        interaction: { mode: 'index', intersect: false },
        plugins: {
          legend: { position: 'bottom', labels: { color: MC_TICK, font: { size: 10, family: "'JetBrains Mono'" }, padding: 8, boxWidth: 14 } },
          tooltip: {
            backgroundColor: MC_TTBG, titleColor: MC_TTTITLE, bodyColor: MC_TTBODY,
            callbacks: {
              title: (items) => 'Year ' + items[0].label,
              label: (ctx) => {
                const v = ctx.parsed.y;
                return ctx.dataset.label + ': $' + (v/1000).toFixed(0) + 'K';
              },
            },
          },
        },
        scales: {
          x: { title: { display: true, text: 'Years', color: MC_TICK, font: { size: 10, family: "'JetBrains Mono'" } }, ticks: { color: MC_TICK, font: { size: 9, family: "'JetBrains Mono'" } }, grid: { color: MC_GRID } },
          y: { type: 'logarithmic', title: { display: true, text: 'Median wealth (log scale)', color: MC_TICK, font: { size: 10, family: "'JetBrains Mono'" } }, ticks: { color: MC_TICK, font: { size: 9, family: "'JetBrains Mono'" }, callback: v => '$' + (v >= 1_000_000 ? (v/1_000_000).toFixed(1) + 'M' : (v/1000).toFixed(0) + 'K') }, grid: { color: MC_GRID } },
        },
      },
    });
  }
  
  // ── BOX CHART (DISPERSION) ──
  let boxChart = null;
  function renderBoxChart() {
    const canvas = document.getElementById('mcBoxChart');
    if (!canvas) return;
    if (boxChart) boxChart.destroy();
    const names = getFiltered();
    if (names.length === 0) return;
    boxChart = new Chart(canvas, {
      type: 'bar',
      data: {
        labels: names,
        datasets: [
          { label: '5th–95th range', data: names.map(n => [mcAll[n].t_p5, mcAll[n].t_p95]), backgroundColor: names.map(n => mcAll[n].color + '25'), borderColor: names.map(n => mcAll[n].color), borderWidth: 1, borderSkipped: false },
          { label: '25th–75th range', data: names.map(n => [mcAll[n].t_p25, mcAll[n].t_p75]), backgroundColor: names.map(n => mcAll[n].color + '70'), borderColor: names.map(n => mcAll[n].color), borderWidth: 1.5, borderSkipped: false },
        ],
      },
      options: {
        indexAxis: 'y',
        responsive: true, maintainAspectRatio: false,
        plugins: {
          legend: { position: 'bottom', labels: { color: MC_TICK, font: { size: 10, family: "'JetBrains Mono'" }, padding: 10, boxWidth: 16 } },
          tooltip: {
            backgroundColor: MC_TTBG, titleColor: MC_TTTITLE, bodyColor: MC_TTBODY,
            callbacks: {
              label: (ctx) => {
                const v = ctx.raw;
                return ctx.dataset.label + ': $' + (v[0] < 1_000_000 ? (v[0]/1000).toFixed(0) + 'K' : (v[0]/1_000_000).toFixed(1) + 'M') + ' to $' + (v[1] < 1_000_000 ? (v[1]/1000).toFixed(0) + 'K' : (v[1]/1_000_000).toFixed(2) + 'M');
              },
            },
          },
        },
        scales: {
          x: { type: 'logarithmic', title: { display: true, text: 'Terminal wealth at year 40 (log scale)', color: MC_TICK, font: { size: 10, family: "'JetBrains Mono'" } }, ticks: { color: MC_TICK, font: { size: 9, family: "'JetBrains Mono'" }, callback: v => '$' + (v >= 1_000_000 ? (v/1_000_000).toFixed(1) + 'M' : (v/1000).toFixed(0) + 'K') }, grid: { color: MC_GRID } },
          y: { ticks: { color: MC_TICK, font: { size: 9, family: "'JetBrains Mono'" } }, grid: { display: false } },
        },
      },
    });
  }
  
  // ── SINGLE/DUAL-PORTFOLIO FAN CHART ──
  let singleFan = null;
  let showB = true;
  function renderDualFan(nameA, nameB) {
    const canvas = document.getElementById('mcSingleFan');
    if (!canvas) return;
    if (singleFan) singleFan.destroy();
    const dA = mcAll[nameA];
    if (!dA) return;
    const colorA = '#7a3000';  // A always uses orange theme
    const colorB = '#1a6a55';  // B always uses teal theme (if visible)
    const dB = (nameB && showB) ? mcAll[nameB] : null;
    
    const datasets = [];
    // Portfolio A bands (solid lines, orange tint fills)
    datasets.push(
      { label: nameA + ' · 95th', data: dA.p95, borderColor: colorA, backgroundColor: colorA + '20', borderWidth: 1.1, fill: '+1', pointRadius: 0, tension: 0.3 },
      { label: nameA + ' · 75th', data: dA.p75, borderColor: colorA, backgroundColor: colorA + '38', borderWidth: 1.1, fill: '+1', pointRadius: 0, tension: 0.3 },
      { label: nameA + ' · median', data: dA.p50, borderColor: colorA, backgroundColor: 'transparent', borderWidth: 2.8, fill: false, pointRadius: 0, tension: 0.3 },
      { label: nameA + ' · 25th', data: dA.p25, borderColor: colorA, backgroundColor: colorA + '38', borderWidth: 1.1, fill: '-1', pointRadius: 0, tension: 0.3 },
      { label: nameA + ' · 5th',  data: dA.p5,  borderColor: colorA, backgroundColor: colorA + '20', borderWidth: 1.1, fill: false, pointRadius: 0, tension: 0.3 }
    );
    
    // Portfolio B bands if present (dashed lines, teal fills)
    if (dB) {
      datasets.push(
        { label: nameB + ' · 95th', data: dB.p95, borderColor: colorB, backgroundColor: colorB + '20', borderWidth: 1.1, fill: '+1', pointRadius: 0, tension: 0.3, borderDash: [4,3] },
        { label: nameB + ' · 75th', data: dB.p75, borderColor: colorB, backgroundColor: colorB + '38', borderWidth: 1.1, fill: '+1', pointRadius: 0, tension: 0.3, borderDash: [4,3] },
        { label: nameB + ' · median', data: dB.p50, borderColor: colorB, backgroundColor: 'transparent', borderWidth: 2.8, fill: false, pointRadius: 0, tension: 0.3, borderDash: [6,2] },
        { label: nameB + ' · 25th', data: dB.p25, borderColor: colorB, backgroundColor: colorB + '38', borderWidth: 1.1, fill: '-1', pointRadius: 0, tension: 0.3, borderDash: [4,3] },
        { label: nameB + ' · 5th',  data: dB.p5,  borderColor: colorB, backgroundColor: colorB + '20', borderWidth: 1.1, fill: false, pointRadius: 0, tension: 0.3, borderDash: [4,3] }
      );
    }
    
    // Compute and display P(A > B) using analytical log-normal comparison
    var oddsEl = document.getElementById('mcCompareOdds');
    if (oddsEl) {
      if (dB) {
        // Analytical P(W_A > W_B) using log-normal assumption
        // ln(W_A/W_B) at year T ~ Normal(mu_diff*T, sigma_diff*sqrt(T))
        // Default correlation rho = 0.85 (reasonable for equity portfolios)
        function probAbeatsB(muA, sigA, muB, sigB, rho, T) {
          var muAd = muA/100, sigAd = sigA/100, muBd = muB/100, sigBd = sigB/100;
          var rA = muAd - 0.5 * sigAd * sigAd;
          var rB = muBd - 0.5 * sigBd * sigBd;
          var muDiff = (rA - rB) * T;
          var varDiff = (sigAd*sigAd + sigBd*sigBd - 2*rho*sigAd*sigBd) * T;
          var sigDiff = Math.sqrt(Math.max(varDiff, 1e-10));
          var z = muDiff / sigDiff;
          // Normal CDF via erf approximation (Abramowitz-Stegun)
          function cdf(x) {
            var t = 1 / (1 + 0.2316419 * Math.abs(x));
            var d = 0.3989422804 * Math.exp(-x*x/2);
            var p = d*t*(0.3193815 + t*(-0.3565638 + t*(1.781478 + t*(-1.821256 + t*1.330274))));
            return x > 0 ? 1 - p : p;
          }
          return cdf(z);
        }
        // Determine correlation heuristically based on portfolio categories
        function inferRho(catA, catB, muA, muB, sigA, sigB) {
          // Very different vol (>10pp diff) → low correlation (bond-heavy vs equity-heavy)
          if (Math.abs(sigA - sigB) > 10) return 0.50;
          // Same category → high correlation
          if (catA === catB) return 0.92;
          // Primary/variant/opt/orig/intl categories are all equity-heavy factor variants
          var equityFactor = ['primary', 'variant', 'opt', 'orig', 'intl_v2', 'intl_v1', 'single'];
          var plainCompare = ['compare', 'tdf'];
          var aIsFactor = equityFactor.indexOf(catA) >= 0;
          var bIsFactor = equityFactor.indexOf(catB) >= 0;
          if (aIsFactor && bIsFactor) return 0.88;
          if (!aIsFactor && !bIsFactor) return 0.85;
          return 0.80;  // factor vs non-factor
        }
        var rho = inferRho(dA.cat, dB.cat, dA.mu, dB.mu, dA.sigma, dB.sigma);
        var p40 = probAbeatsB(dA.mu, dA.sigma, dB.mu, dB.sigma, rho, 40);
        var p20 = probAbeatsB(dA.mu, dA.sigma, dB.mu, dB.sigma, rho, 20);
        var p10 = probAbeatsB(dA.mu, dA.sigma, dB.mu, dB.sigma, rho, 10);
        var p1 = probAbeatsB(dA.mu, dA.sigma, dB.mu, dB.sigma, rho, 1);
        function pct(v) { return (v*100).toFixed(0) + '%'; }
        function fmtReturn(m, s) { return m.toFixed(2) + '% / ' + s.toFixed(1) + '%'; }
        oddsEl.innerHTML = 
          '<div style="font-size:.58rem;letter-spacing:.05em;text-transform:uppercase;color:var(--ink3);margin-bottom:.35rem">Probability of outperformance — ' + nameA + ' vs ' + nameB + '</div>' +
          '<div style="display:flex;flex-wrap:wrap;gap:.6rem 1.2rem;align-items:baseline">' +
            '<div><span style="color:var(--orange);font-weight:600">' + nameA + '</span> (' + fmtReturn(dA.mu, dA.sigma) + ') beats <span style="color:var(--teal);font-weight:600">' + nameB + '</span> (' + fmtReturn(dB.mu, dB.sigma) + ')</div>' +
            '<div>at 1yr: <strong>' + pct(p1) + '</strong></div>' +
            '<div>at 10yr: <strong>' + pct(p10) + '</strong></div>' +
            '<div>at 20yr: <strong>' + pct(p20) + '</strong></div>' +
            '<div>at 40yr: <strong style="color:' + (p40 > 0.6 ? 'var(--teal)' : p40 < 0.4 ? 'var(--red)' : 'var(--amber)') + '">' + pct(p40) + '</strong></div>' +
          '</div>' +
          '<div style="font-size:.54rem;color:var(--ink3);margin-top:.3rem;line-height:1.5">Analytical log-normal comparison at assumed correlation &rho;=' + rho.toFixed(2) + ' (inferred from portfolio categories). Closer to 50% = high uncertainty; closer to 100% = A is a near-certain winner. Real markets have fat tails; treat as directional.</div>';
        oddsEl.style.display = 'block';
      } else {
        oddsEl.style.display = 'none';
      }
    }
    
        singleFan = new Chart(canvas, {
      type: 'line',
      data: { labels: YEARS_ARR, datasets },
      options: {
        responsive: true, maintainAspectRatio: false,
        interaction: { mode: 'index', intersect: false },
        plugins: {
          legend: { display: false },
          tooltip: {
            backgroundColor: MC_TTBG, titleColor: MC_TTTITLE, bodyColor: MC_TTBODY,
            callbacks: {
              title: (items) => 'Year ' + items[0].label,
              label: (ctx) => ctx.dataset.label + ': $' + (ctx.parsed.y / 1000).toFixed(0) + 'K'
            }
          }
        },
        scales: {
          x: { title: { display: true, text: 'Years', color: MC_TICK, font: { size: 10, family: "'JetBrains Mono'" } }, ticks: { color: MC_TICK, font: { size: 9, family: "'JetBrains Mono'" } }, grid: { color: MC_GRID } },
          y: { type: 'logarithmic', title: { display: true, text: 'Terminal wealth (log scale)', color: MC_TICK, font: { size: 10, family: "'JetBrains Mono'" } }, ticks: { color: MC_TICK, font: { size: 9, family: "'JetBrains Mono'" }, callback: v => '$' + (v >= 1_000_000 ? (v/1_000_000).toFixed(1) + 'M' : (v/1000).toFixed(0) + 'K') }, grid: { color: MC_GRID } }
        }
      }
    });
    // Build custom HTML legend
    var legendEl = document.getElementById('mcSingleFanLegend');
    if (legendEl) {
      legendEl.innerHTML = '';
      datasets.forEach(function(d, i) {
        var item = document.createElement('div');
        item.style.cssText = 'display:flex;align-items:center;gap:.35rem;white-space:nowrap';
        // Build inline SVG line swatch
        var dashAttr = (d.borderDash && d.borderDash.length) ? ' stroke-dasharray="' + d.borderDash.join(',') + '"' : '';
        var sw = '<svg width="28" height="8" style="flex-shrink:0"><line x1="1" y1="4" x2="27" y2="4" stroke="' + d.borderColor + '" stroke-width="' + (d.borderWidth || 2) + '"' + dashAttr + ' stroke-linecap="butt"/></svg>';
        item.innerHTML = sw + '<span>' + d.label + '</span>';
        legendEl.appendChild(item);
      });
    }

  }
  
  // ── DUAL-PORTFOLIO SELECT ──
  function populateSingleSelect() {
    const selA = document.getElementById('mcSingleSelect');
    const selB = document.getElementById('mcSingleSelectB');
    const btn = document.getElementById('mcSingleSwap');
    if (!selA || !selB) return;
    selA.innerHTML = '';
    selB.innerHTML = '';
    Object.keys(mcAll).forEach(name => {
      const optA = document.createElement('option');
      optA.value = name; optA.textContent = name; selA.appendChild(optA);
      const optB = document.createElement('option');
      optB.value = name; optB.textContent = name; selB.appendChild(optB);
    });
    selA.value = 'Taxable-Only Harvest-Optimized Value \u2605';
    selB.value = 'The Full Build (primary)';
    function update() { renderDualFan(selA.value, selB.value); }
    selA.addEventListener('change', update);
    selB.addEventListener('change', update);
    if (btn) {
      btn.addEventListener('click', function() {
        showB = !showB;
        btn.textContent = showB ? 'Hide B' : 'Show B';
        btn.style.color = showB ? 'var(--ink3)' : 'var(--teal)';
        update();
      });
    }
  }

  // ── FILTER BUTTONS ──
  function updateAll() {
    renderStatsTable();
    renderFanChart();
    renderBoxChart();
  }
  function initButtons() {
    document.querySelectorAll('.mcbtn').forEach(btn => {
      btn.addEventListener('click', function() {
        const cat = this.dataset.cat;
        if (cat === '_all') {
          activeCats.clear();
          Object.values(mcAll).forEach(d => activeCats.add(d.cat));
        } else if (cat === '_none') {
          activeCats.clear();
        } else {
          if (activeCats.has(cat)) activeCats.delete(cat);
          else activeCats.add(cat);
        }
        // Update button states
        document.querySelectorAll('.mcbtn').forEach(b => {
          const bc = b.dataset.cat;
          if (bc === '_all' || bc === '_none') return;
          b.classList.toggle('active', activeCats.has(bc));
        });
        updateAll();
      });
    });
  }
  
  // Init
  initButtons();
  populateSingleSelect();
  updateAll();
  renderDualFan('Taxable-Only Harvest-Optimized Value ★', 'The Full Build (primary)');
})();
</script>


<!-- 3a IMPLEMENTATION MECHANICS -->

<div class="sh"><span class="sn">3a</span><span class="st">Implementation Mechanics — Funding, Rebalancing & Cash-Flow Timing</span><div class="sr"></div></div>

<div class="insight"><strong>Strategy meets cash flow.</strong> The prior sections establish <em>what</em> to hold. This section covers <em>how</em> to actually fund and maintain the portfolios over a 40-year career: contribution cadence, account-specific deposit timing, rebalancing rules, and the behavioral guardrails that prevent small mistakes from accumulating into meaningful drag.</div>

<!-- 16a DOLLAR-COST AVERAGING -->
<div style="margin:1.2rem 0 .4rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.4rem">3a.1 — Dollar-cost averaging: when to use, when to skip</div></div>

<div class="insight amber" style="margin:.65rem 0"><strong>Core finding (Vanguard 2012 study):</strong> Lump-sum investing beat DCA over 12-month spreads roughly <strong>67% of the time</strong> across US/UK/Australian markets since 1926, with average outperformance of ~2.4% on $1M. Markets rise ~75% of calendar years — every month spent DCA'ing is a month of expected-return opportunity cost. <em>DCA's value is psychological (regret avoidance), not mathematical.</em></div>

<div style="overflow-x:auto">
<table class="ctable">
  <thead><tr><th>Situation</th><th>Recommendation</th><th>Rationale</th></tr></thead>
  <tbody>
    <tr class="rec"><td>Paycheck-funded Roth IRA (the typical case)</td><td><strong>Biweekly auto-deposit, not DCA</strong></td><td>One is investing as the investor earns — this is cash-flow-matched, not DCA. Aligning with paycheck cadence avoids saving-then-deploying friction.</td></tr>
    <tr class="opt-row"><td>Jan-1 Roth lump-sum (if $7.5K available)</td><td><strong>Best mathematically</strong></td><td>Captures ~6 extra months of tax-free growth vs monthly deposits. ~+$40K over 40 years vs monthly. Requires $7.5K cash buffer on Jan 1.</td></tr>
    <tr class="intl-row"><td>Large windfall ($50K+) to deploy</td><td><strong>Lump-sum if possible, otherwise 6-month DCA</strong></td><td>Vanguard research: 6-month DCA captures ~85% of lump-sum advantage while providing emotional buffer. Longer windows waste expected return.</td></tr>
    <tr class="multi"><td>Saving to Jan-1 lump-sum in HYSA</td><td><span class="no">Avoid</span></td><td>HYSA interest (~4% taxed at 17% ordinary = ~3.3% after-tax) &lt; lost tax-free growth (~7.0%). Net cost: ~$130/yr per $7.5K.</td></tr>
    <tr class="multi"><td>Weekly deposits</td><td><span class="warn">Marginal benefit</span></td><td>Only ~$200 better than biweekly over 40 years. Not worth the added operational friction unless brokerage automation supports weekly natively.</td></tr>
  </tbody>
</table>
</div>

<!-- 16b CONTRIBUTION CADENCE BY ACCOUNT -->
<div style="margin:1.5rem 0 .4rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.4rem">3a.2 — Optimal contribution cadence by account type</div></div>

<div style="overflow-x:auto">
<table class="ctable">
  <thead><tr><th>Account</th><th>Annual limit (2026)</th><th>Optimal cadence</th><th>Deposit size</th><th>Key mechanics</th></tr></thead>
  <tbody>
    <tr class="rec"><td><strong>Roth IRA</strong></td><td class="mono">$7,500</td><td>Biweekly auto-deposit (paycheck-matched)</td><td class="mono">$288 × 26 + $12 Dec top-up</td><td>Capture ~75% of Jan-1 lump-sum advantage with zero cash-flow friction. Set $288 (not $289 × 26 = $7,514 which exceeds limit).</td></tr>
    <tr class="opt-row"><td><strong>Roth 401k</strong></td><td class="mono">$24,500</td><td>Per-paycheck (payroll deduction)</td><td class="mono">% of gross</td><td>Check employer true-up provision — if no true-up, spread evenly through year to preserve matching; if true-up exists, front-loading is fine.</td></tr>
    <tr class="intl-row"><td><strong>Wealthfront taxable</strong></td><td>Unlimited</td><td>Monthly auto-deposit</td><td class="mono">Variable</td><td>Wealthfront auto-invests on rolling basis. Avoid large Q4 deposits — they create high cost basis that generates fewer harvestable losses in year one.</td></tr>
    <tr class="multi"><td><strong>HSA</strong> (if available)</td><td class="mono">$4,400 ind / $8,750 fam</td><td>Per-paycheck payroll deduction</td><td class="mono">% of gross</td><td>Pre-tax payroll contribution avoids FICA (save ~7.65%). Use HSA as retirement vehicle (triple tax-free): don't spend medical from HSA — pay out-of-pocket, save receipts, reimburse decades later.</td></tr>
    <tr class="multi"><td><strong>529</strong> (if kids)</td><td>MA deduction: $1K</td><td>Annual (before year-end)</td><td class="mono">$1,000+</td><td>Max MA state deduction at $1K filing joint. Above that, contributions are out-of-state-efficient if in-state fund has high ER.</td></tr>
  </tbody>
</table>
</div>

<!-- 16c BIWEEKLY MATH DEEP-DIVE -->
<div class="insight teal" style="margin:1rem 0"><strong>The biweekly contribution math:</strong><br><br>
<strong>The investor's paycheck cadence:</strong> 26 biweekly paychecks per year. Target: $7,500 Roth contribution (2026 limit).<br>
<strong>Exact division:</strong> $7,500 ÷ 26 = $288.46/paycheck (two-cent rounding)<br>
<strong>Safer approach:</strong> $288 × 26 = $7,488, then $12 manual top-up in December to hit the limit exactly<br>
<strong>Alternative with margin of safety:</strong> $275 × 26 = $7,150, then $350 Dec top-up (buffers against paycheck-cadence edge cases and any bonus-paycheck years with 27 pay periods)<br><br>
<strong>IRS limit enforcement:</strong> $7,500 is a hard cap. Excess contributions incur 6% annual penalty every year until removed. Don't rely on the brokerage to block overages — verify by setting $288 not $289 × 26 ($7,514 would exceed by $14).<br><br>
<strong>Deposit timing:</strong> Schedule 1–2 business days AFTER payday to avoid overdraft risk if employer deposit delays. Many brokerages let the investor links directly to a specific business day of the month rather than a calendar date — use this feature if available.<br><br>
<strong>Expected value difference vs monthly:</strong> ~$800–$1,000 over 40 years from earlier time-in-market. Small but compounding, and the real reason to prefer biweekly is <em>behavioral</em> — aligning to paycheck cadence eliminates cash-flow friction that might cause a missed contribution.</div>


<!-- 16c TLH CADENCE -->
<div style="margin:1.5rem 0 .4rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.4rem">3a.3 — TLH-specific cadence: why Wealthfront wants monthly, not biweekly</div></div>

<div class="insight amber" style="margin:.65rem 0"><strong>Different accounts, different optimal cadences.</strong> Roth IRA benefits from biweekly deposits (time-in-market wins). Wealthfront taxable with TLH benefits from <strong>monthly deposits</strong> — more frequent deposits interfere with Wealthfront's harvesting engine. The reasoning is non-obvious and worth understanding before setting auto-deposits.</div>

<div class="insight" style="margin:.65rem 0"><strong>Three competing forces in TLH cadence:</strong><br><br>
<strong>1. Time-in-market effect (favors frequent deposits).</strong> Same as Roth — every dollar earning 7% expected beats sitting in checking at 4%. Biweekly beats monthly by ~2 weeks of expected compounding per dollar.<br><br>
<strong>2. Cost basis dilution effect (favors LESS frequent deposits).</strong> Each new deposit establishes new cost-basis lots at or near current market price. These fresh lots have smaller harvestable losses than seasoned lots with lower cost bases. Frequent deposits dilute the average lot's harvest potential.<br><br>
<strong>3. Wash-sale cooldown effect (favors LESS frequent deposits).</strong> When Wealthfront harvests a loss on (e.g.) AVUV, it buys the alternate DFSV and must wait 31 days before buying AVUV again. If the investor deposits biweekly, each deposit potentially triggers re-buying a primary holding, <em>resetting the 30-day clock</em> and limiting harvest frequency throughout the year.<br><br>
<strong>Net effect:</strong> Monthly captures ~98% of the time-in-market benefit while letting Wealthfront's harvesting engine operate without constant wash-sale-window resets. Biweekly squeezes slightly more time-in-market but measurably interferes with TLH yield.</div>

<div style="overflow-x:auto">
<table class="ctable">
  <thead><tr><th>Cadence to Wealthfront</th><th>TLH alpha</th><th>Time-in-market</th><th>Net annual return</th><th>Verdict</th></tr></thead>
  <tbody>
    <tr class="multi"><td>Weekly</td><td class="mono warn">~0.65%</td><td>Highest</td><td class="mono">~7.00%</td><td class="no">Too frequent — dilutes TLH engine</td></tr>
    <tr class="multi"><td>Biweekly</td><td class="mono warn">~0.67%</td><td>High</td><td class="mono">~7.01%</td><td class="warn">Suboptimal — wash-sale interference</td></tr>
    <tr class="rec"><td><strong>Monthly (1st of month)</strong></td><td class="mono yn"><strong>~0.70%</strong></td><td>High</td><td class="mono yn"><strong>~7.02%</strong></td><td class="yn">Sweet spot — WF's recommendation</td></tr>
    <tr class="multi"><td>Quarterly</td><td class="mono yn">~0.72%</td><td>Moderate</td><td class="mono">~6.98%</td><td class="warn">More TLH but less growth — slight net loss</td></tr>
    <tr class="multi"><td>Annual lump</td><td class="mono yn">~0.75%</td><td class="warn">Lowest</td><td class="mono warn">~6.82%</td><td class="no">Worst — sacrifices ~0.20% time-in-market</td></tr>
  </tbody>
</table>
</div>

<div class="insight teal" style="margin:1rem 0"><strong>Practical setup given a biweekly paycheck:</strong><br><br>
<strong>Biweekly $288 → Roth IRA</strong> (time-in-market optimized, no TLH relevance since Roth is tax-free)<br>
<strong>Monthly 1st → Wealthfront</strong> (TLH-engine optimized)<br><br>
<strong>Cash flow bridge:</strong> Let biweekly paychecks accumulate in checking, then auto-transfer a fixed amount to Wealthfront on the 1st of each month. The investor's checking carries at most ~2–4 weeks of would-be Wealthfront cash at any time — yielding maybe ~$5/month of forgone HYSA interest, which is trivial compared to the TLH alpha gained.<br><br>
<strong>Scale matters:</strong> The cadence effect only matters at meaningful contribution levels. If one is putting $200–$500/month into Wealthfront, cadence barely registers. At $1,000+/month, the TLH engine becomes more sensitive to deposit patterns, and monthly-vs-biweekly can differ by ~$3K–$5K over 40 years. At $2,000+/month, monthly-vs-quarterly starts to matter and quarterly can even win.<br><br>
<strong>Don't over-optimize.</strong> Never stop contributing because the "perfect" cadence day hasn't arrived. Missing a month entirely is far worse than depositing a week early. If monthly isn't easy, biweekly is 99% as good.</div>

<!-- 16d REBALANCING -->
<div style="margin:1.5rem 0 .4rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.4rem">3a.4 — Rebalancing: concepts, rules, and scenario playbook</div></div>

<!-- What is a sleeve -->
<div class="insight" style="margin:.65rem 0"><strong>First, the concept of a "sleeve."</strong> A <em>sleeve</em> is a group of holdings within a portfolio that serve a single strategic purpose. intl-tilt Roth sleeve has three top-level sleeves: <strong>US (50%)</strong>, <strong>International developed (30%)</strong>, <strong>Emerging markets (20%)</strong>. Each sleeve is the sum of multiple funds — the US sleeve is DFUV + DFAC + AVLV + DFAT (totaling 50%), the international sleeve is DFIC + AVIV + DISV + AVDV (totaling 30%), and so on. Sub-allocations within a sleeve (e.g., DFUV 13% vs DFAC 15%) are <em>within-sleeve allocation</em>; their exact ratios matter far less than the top-level sleeve total. <strong>Rebalancing logic operates on sleeves, not individual funds.</strong></div>

<div class="insight amber" style="margin:.65rem 0"><strong>Why sleeve-level vs fund-level rebalancing matters:</strong> If DFUV is 16% (target 13%) and DFAC is 12% (target 15%), both are within the US sleeve — the total US exposure is still ~50%, just internally reshuffled. Selling DFUV to buy DFAC creates taxable events and transaction friction without changing the investor's portfolio's risk/return profile. Natural within-sleeve drift is harmless and self-correcting as new contributions flow in. <strong>Only cross-sleeve drift (US up, international down) meaningfully changes the investor's exposure and deserves correction.</strong></div>

<!-- Rebalancing research finding -->
<div class="insight amber" style="margin:.65rem 0"><strong>Core finding (Vanguard 2015, updated 2023):</strong> Annual rebalancing produces nearly identical risk-adjusted returns to monthly, with far fewer transactions and tax events. Monthly over-trades — costs outweigh incremental risk reduction. Threshold-based (rebalance only when drift &gt; 5 percentage points) is slightly better than pure calendar because it avoids trading on minor drift. <em>Optimal approach: annual check + 5pp threshold + contribution-based correction for smaller drift.</em></div>

<!-- Core rules -->
<div style="margin:1rem 0 .3rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.58rem;text-transform:uppercase;letter-spacing:.06em;color:var(--ink3);margin-bottom:.3rem">Core rebalancing rules</div></div>

<div style="overflow-x:auto">
<table class="ctable">
  <thead><tr><th>Trigger condition</th><th>Action</th><th>Why</th></tr></thead>
  <tbody>
    <tr class="rec"><td>Top-level sleeve drift &gt; 5pp (e.g., US 50→56%+)</td><td><strong>Rebalance via sale + purchase</strong></td><td>5pp threshold balances drift-cost against trading-cost. In Roth: zero tax impact. In Wealthfront: handled automatically.</td></tr>
    <tr class="opt-row"><td>Top-level sleeve drift 2–5pp</td><td><strong>Redirect contributions</strong></td><td>Direct next 2–3 months of new deposits to underweight sleeve until drift &lt; 2pp. No sales = no tax events, no transaction friction.</td></tr>
    <tr class="intl-row"><td>Top-level sleeve drift &lt; 2pp</td><td><strong>Skip — ignore</strong></td><td>Not worth the operational friction. Natural market movement typically reverses minor drift within 6–12 months.</td></tr>
    <tr class="multi"><td>Within-sleeve drift (e.g., DFUV 13→16%, DFAC 15→12%)</td><td><strong>Ignore unless extreme</strong></td><td>Sub-allocation precision doesn't meaningfully affect factor exposure. Only rebalance within-sleeve if one fund exceeds 2× its target weight (rare).</td></tr>
    <tr class="multi"><td>Market-wide drawdown ≥ 20%</td><td><strong>Opportunistic full rebalance</strong></td><td>Equity becomes mechanically underweight during severe drawdowns. Buying at discounted prices captures the rebalancing premium. Occurs ~every 5–7 years.</td></tr>
    <tr class="multi"><td>Wealthfront the Taxable sleeve</td><td><span class="no">Do NOT manually rebalance</span></td><td>Wealthfront rebalances via deposits &amp; TLH events. Manual rebalancing triggers capital gains realization that costs more than the drift.</td></tr>
    <tr class="multi"><td>401k auto-rebalance feature</td><td><strong>Enable at annual frequency</strong></td><td>Most 401ks offer free auto-rebalance. Quarterly is over-frequent. Annual matches research consensus.</td></tr>
  </tbody>
</table>
</div>

<!-- Scenario playbook -->
<div style="margin:1.5rem 0 .3rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.58rem;text-transform:uppercase;letter-spacing:.06em;color:var(--ink3);margin-bottom:.3rem">Scenario playbook — what to do in specific drift situations</div></div>

<div style="overflow-x:auto">
<table class="ctable">
  <thead><tr><th>Scenario</th><th>Example drift</th><th>Response</th><th>Operational steps</th></tr></thead>
  <tbody>
    <tr class="rec"><td><strong>Scenario 1 — Mild US outperformance</strong></td><td>US 50→53%, Intl 30→28%, EM 20→19%</td><td><strong>Contribution-based correction</strong></td><td>Direct next 2–3 months of Roth auto-deposits exclusively to intl + EM sleeves. Temporarily pause US-sleeve deposits. Re-check drift after 3 months. No selling needed.</td></tr>
    <tr class="opt-row"><td><strong>Scenario 2 — Strong US rally</strong></td><td>US 50→58%, Intl 30→25%, EM 20→17%</td><td><strong>Rebalance via sale + purchase</strong></td><td>Sell ~$X of highest-cost-basis US fund (DFAT typically holds longest). Buy proportionally into DFIC/AVIV (intl sleeve) and DFAX/DFEM (EM sleeve) to restore 50/30/20. In Roth: cost-free. Complete in one trading session.</td></tr>
    <tr class="intl-row"><td><strong>Scenario 3 — EM crash</strong></td><td>US 50→53%, Intl 30→31%, EM 20→16%</td><td><strong>Opportunistic EM buy</strong></td><td>Redirect ALL next 2–4 months of new contributions to EM sleeve (DFAX/DFEM/AVES). This is a favorable buying moment. If EM keeps falling, continue redirecting until sleeve reaches 19%+ of portfolio.</td></tr>
    <tr class="multi"><td><strong>Scenario 4 — Broad bear market</strong></td><td>All sleeves down 20–35%</td><td><strong>Stay the course + opportunistic add</strong></td><td>Sleeves stay roughly in ratio (all down together). Don't rebalance based on ratio. If cash buffer allows, accelerate contributions — add 2–3 months of deposits upfront to capture discounted prices. <em>Most important action: keep auto-deposits running.</em></td></tr>
    <tr class="multi"><td><strong>Scenario 5 — Factor divergence</strong></td><td>DFUV +15%, DFAC +8%, AVLV +6%, DFAT +4% (within-sleeve drift)</td><td><strong>Ignore</strong></td><td>All 4 US funds still within the US sleeve — total US allocation unchanged. Within-sleeve drift self-corrects through contributions. Don't trade on this.</td></tr>
    <tr class="multi"><td><strong>Scenario 6 — Single-fund concentration</strong></td><td>AVUV grows from 12% to 24% of portfolio</td><td><strong>Trim only if cross-sleeve impact</strong></td><td>Check if this pushed the US sleeve &gt; 55%. If yes, trim AVUV, redistribute across intl/EM sleeves. If US total is still ≤ 53%, ignore — AVUV's high weight is a natural consequence of SCV premium, which is the strategy.</td></tr>
    <tr class="multi"><td><strong>Scenario 7 — New ETF launched</strong></td><td>Avantis launches AVSC (a new US SCV ETF with lower ER)</td><td><strong>Don't chase — evaluate after 1-year track record</strong></td><td>New ETFs have tracking uncertainty. Wait for AUM to stabilize (typically &gt;$500M) and expense ratio to settle. Only substitute if annual ER savings × position size &gt; $50/yr.</td></tr>
    <tr class="multi"><td><strong>Scenario 8 — Fund closed/merged</strong></td><td>DFA announces DFAT will merge into DFUV</td><td><strong>Accept the merger, adjust allocation</strong></td><td>Post-merger, the investor's DFUV weight doubles. Recalculate sleeve totals. If US sleeve now exceeds 55%, rebalance across intl/EM. Don't pre-empt before merger date.</td></tr>
  </tbody>
</table>
</div>

<div class="insight teal" style="margin:1rem 0"><strong>Why the 5pp threshold is the right number:</strong> Vanguard tested thresholds of 1pp, 5pp, 10pp, and "never" across 1926–2014. 5pp consistently produced the best risk-adjusted returns because: (1) it prevents small drifts from triggering unnecessary trades, (2) it catches meaningful drift before it distorts the portfolio's risk profile, (3) it's within natural market-movement range so it doesn't trigger constantly, (4) it aligns with tax-loss-harvesting opportunities — the same large drift that triggers rebalancing often comes with harvestable losses on the sold positions. Tighter thresholds (1pp) trade too often; looser thresholds (10pp) let the portfolio drift too far from target risk.</div>

<div class="insight amber" style="margin:1rem 0"><strong>One crucial nuance for tax-heterogeneous setups:</strong> If the investor holds The Full Build (intl-tilt Roth sleeve in Roth + intl-tilt Taxable sleeve in Wealthfront), rebalance <em>at the total portfolio level</em>, not within each account separately. The Roth sleeve targets 50% US / 30% intl / 20% EM. The Wealthfront sleeve also targets 50/30/20. But if US rallies hard, Wealthfront will automatically rebalance via TLH-driven deposits (buying underweight intl), while Roth needs manual attention. Rebalance the Roth side to its 50/30/20 targets; trust Wealthfront's engine for the taxable side. Don't try to manually compensate Roth for imbalances on the Wealthfront side — that creates tax drag without benefit.</div>
<!-- 16e CALENDAR -->
<div style="margin:1.5rem 0 .4rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.4rem">3a.5 — Annual calendar of portfolio maintenance tasks</div></div>

<div style="overflow-x:auto">
<table class="ctable">
  <thead><tr><th>When</th><th>Task</th><th>Time</th><th>Notes</th></tr></thead>
  <tbody>
    <tr class="rec"><td><strong>January 1</strong></td><td>Verify Roth contribution auto-deposit amount correct for new year's IRS limit</td><td>5 min</td><td>IRS sometimes raises limit; update standing order if changed</td></tr>
    <tr class="intl-row"><td><strong>January (first full week)</strong></td><td>Annual rebalance check — review intl-tilt Roth sleeve allocation in Roth</td><td>10 min</td><td>If any sleeve &gt; 5pp off target, rebalance. Otherwise redirect Feb–Mar contributions to underweight sleeve.</td></tr>
    <tr class="multi"><td><strong>February–April</strong></td><td>Redirect tax refund (if any) into Roth to accelerate annual fill</td><td>5 min</td><td>Only if below $7K limit. Front-loading reduces vs-Jan-1 lump-sum gap.</td></tr>
    <tr class="opt-row"><td><strong>April 15</strong></td><td>Prior-year Roth contribution deadline (if the investor somehow missed)</td><td>—</td><td>Last chance to fund prior year's limit. Don't miss this if possible — lost Roth space is permanent.</td></tr>
    <tr class="multi"><td><strong>June or July</strong></td><td>Mid-year sanity check — confirm biweekly deposits running, Wealthfront balance growing</td><td>10 min</td><td>Catch any silent deposit failures. Brokerages occasionally reject deposits on expired cards or account changes.</td></tr>
    <tr class="multi"><td><strong>October–November</strong></td><td>Tax planning — estimate realized capital gains (if any), plan TLH opportunities</td><td>20 min</td><td>Wealthfront handles automatically. Only relevant for manual taxable accounts.</td></tr>
    <tr class="rec"><td><strong>December 15</strong></td><td>Verify Roth is fully funded at $7K — add manual top-up if biweekly left a gap</td><td>5 min</td><td>Missing $6–$20 is common with biweekly × 26 ≠ $7K exact. One-click top-up on Dec 15.</td></tr>
    <tr class="multi"><td><strong>December 31</strong></td><td>Year-end statement check — document any wash-sale disallowances, losses carried forward</td><td>15 min</td><td>Keep Wealthfront 1099-B handy for Feb tax filing.</td></tr>
    <tr class="multi"><td><strong>Bear market event (ad hoc)</strong></td><td>Opportunistic rebalance if market down 20%+</td><td>15 min</td><td>Buy equity while discounted. Typically happens ~5–7 year intervals.</td></tr>
    <tr class="multi"><td><strong>Job change or income jump</strong></td><td>Re-evaluate Roth vs Traditional, tax bracket, Wealthfront/Roth balance</td><td>30 min</td><td>Crossing the 15% federal LTCG threshold ($98,900 MFJ for 2026) materially changes TLH value. Revisit strategy.</td></tr>
  </tbody>
</table>
</div>

<!-- 16f BEHAVIORAL GUARDRAILS -->
<div class="insight red" style="margin:1rem 0"><strong>Behavioral guardrails — the mistakes that compound:</strong><br><br>
<strong>1. Don't stop contributing during drawdowns.</strong> The worst years in market history are when the investorr auto-deposits buy the most shares per dollar. Market down 30%? The investor's biweekly deposit buys 43% more shares than the peak. Turning off auto-deposit during a crash is the single most expensive mistake available — many studies estimate it costs 2–3% of lifetime returns vs staying the course.<br><br>
<strong>2. Don't "tactically" shift allocations based on news.</strong> The entire strategy depends on holding through multi-year factor droughts (SCV underperformed 2010–2020). If the investor moves to growth in 2022 because growth is winning, one will miss the 2023+ value rotation. Write an Investment Policy Statement (Investment Policy Statement) and re-read before every "I should change" impulse.<br><br>
<strong>3. Don't chase TLH yield by frontloading taxable deposits.</strong> A common mistake: depositing $20K to Wealthfront in December to "maximize harvesting next year." Reality: fresh deposits have cost basis near market, so they produce <em>fewer</em> harvestable losses in year one than older deposits. TLH yield is a function of holding period × volatility, not deposit timing.<br><br>
<strong>4. Don't skip Roth in "low-income years" thinking one will catch up later.</strong> Roth IRA limit is use-it-or-lose-it — the investor cannot retroactively fund a missed year. Missing one year of $7K compounds to ~$105K lost wealth at retirement (7% × 40 years). The fix: auto-deposit at biweekly cadence so the investor physically can't forget.<br><br>
<strong>5. Don't panic-sell after a bad TLH-triggered swap.</strong> Wealthfront's TLH sometimes swaps the investor into the alternate (DFSV for AVUV) at a moment when AVUV rallies while DFSV lags for a few weeks. This is <em>normal tracking variance</em>, not a Wealthfront error. The realized loss is locked in and worth ~0.25–0.40% tax alpha — don't override by selling the alternate.</div>


<!-- 16f TLH VS INCOME -->
<div style="margin:1.5rem 0 .4rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.4rem">3a.6 — How TLH alpha evolves as income rises (critical for career planning)</div></div>

<div class="insight" style="margin:.65rem 0"><strong>TLH alpha is not static.</strong> The 0.70%/yr figure used throughout this analysis is a 40-year <em>career-blended</em> estimate. The user's current bracket (MFJ below $98,900 — 0% federal LTCG, 12% federal ordinary, 8.5% MA STCG) produces only ~0.45%/yr current alpha; the headline 0.70% assumes income climbs into higher-bracket years where the spread widens. As household income rises over a career, the TLH spread (the gap between ST and LT tax rates that TLH exploits) changes in non-obvious ways. Understanding these transitions matters because they affect both whether to keep investing in Wealthfront at each stage AND how valuable Roth space becomes relative to taxable.</div>

<!-- TLH alpha decay/growth table -->
<div style="overflow-x:auto">
<table class="ctable">
  <thead><tr>
    <th>Phase</th>
    <th>Household taxable income (MFJ)</th>
    <th>Federal LTCG</th>
    <th>ST total rate</th>
    <th>LT total rate</th>
    <th>TLH spread</th>
    <th>TLH alpha (40yr avg)</th>
  </tr></thead>
  <tbody>
    <tr class="rec"><td><strong>Phase 1 (current)</strong></td><td class="mono">$0 – $98,900</td><td class="mono yn">0%</td><td class="mono">20.5%</td><td class="mono">5.0%</td><td class="mono yn">15.5pp</td><td class="mono yn">~0.45%</td></tr>
    <tr class="opt-row"><td>Phase 2a</td><td class="mono">$98,900 – $206,700</td><td class="mono">15%</td><td class="mono">40.5%</td><td class="mono">20.0%</td><td class="mono">20.5pp</td><td class="mono">~0.55%</td></tr>
    <tr class="opt-row"><td>Phase 2b</td><td class="mono">$206,700 – $394,600</td><td class="mono">15%</td><td class="mono">42.5%</td><td class="mono">20.0%</td><td class="mono">22.5pp</td><td class="mono">~0.60%</td></tr>
    <tr class="intl-row"><td>Phase 2c (NIIT)</td><td class="mono">$250,000+</td><td class="mono">18.8%</td><td class="mono">46.3%</td><td class="mono">23.8%</td><td class="mono">22.5pp</td><td class="mono">~0.60%</td></tr>
    <tr class="multi"><td><strong>Phase 3 (high earner)</strong></td><td class="mono">$394,600 – $501,050</td><td class="mono">18.8%</td><td class="mono">50.5%</td><td class="mono">23.8%</td><td class="mono yn">26.7pp</td><td class="mono yn">~0.75%</td></tr>
    <tr class="multi"><td>Phase 3b</td><td class="mono">$501,050 – $600,050</td><td class="mono">23.8%</td><td class="mono">53.5%</td><td class="mono">28.8%</td><td class="mono">24.7pp</td><td class="mono">~0.70%</td></tr>
    <tr class="multi"><td>Phase 3c (top bracket)</td><td class="mono">$600,050+</td><td class="mono">23.8%</td><td class="mono">55.5%</td><td class="mono">28.8%</td><td class="mono yn">26.7pp</td><td class="mono yn">~0.75%</td></tr>
  </tbody>
</table>
</div>
<div style="font-size:.58rem;font-family:'JetBrains Mono',monospace;color:var(--ink3);margin-top:.3rem">Rates assume MFJ + MA residence. ST rate includes federal income, MA 5%, FICA 7.65% (up to Social Security wage base $168,600), and Additional Medicare 0.9% above $250K. LT rate includes federal LTCG, NIIT above $250K, and MA 5%. Income figures are 2026 brackets; adjust annually for inflation indexing.</div>

<!-- Key insight on composition -->
<div class="insight amber" style="margin:1rem 0"><strong>Counterintuitive finding: TLH alpha is relatively stable from phase 1 through phase 3.</strong> What changes dramatically is <em>which portion of the tax system is creating the value</em>. In Phase 1, 90% of the TLH benefit comes from the 0% federal LTCG bracket — realizing gains is nearly free. In Phase 3, 100% of the benefit comes from the spread between 50%+ ST rates and ~24% LT rates — ST losses are worth double what LT gains cost. <strong>TLH value is never zero across realistic income levels, but its justification changes completely.</strong> Phase 2 (middle incomes) is actually the weakest spot for TLH — the investor lose the 0% LTCG benefit but haven't yet reached the high-bracket ST rates.</div>

<!-- Threshold-by-threshold guidance -->
<div style="margin:1rem 0 .3rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.58rem;text-transform:uppercase;letter-spacing:.06em;color:var(--ink3);margin-bottom:.3rem">Strategy changes to make at each income threshold</div></div>

<div style="overflow-x:auto">
<table class="ctable">
  <thead><tr><th>Threshold crossed</th><th>What changes</th><th>Action to take</th></tr></thead>
  <tbody>
    <tr class="rec"><td><strong>$98,900 MFJ</strong><br><span style="color:var(--ink3);font-size:.58rem">Loss of 0% federal LTCG (2026)</span></td><td>Realizing any capital gains now costs 15% federal LTCG + 5% MA = 20% total tax. TLH alpha rises from ~0.45% (Phase 1) to ~0.55% as the spread widens — STCG offsets become more valuable in the 22% federal bracket.</td><td><strong>Increase Roth priority relative to Wealthfront.</strong> Roth becomes more valuable per-dollar than before because its tax-free withdrawal advantage grows. Continue Wealthfront but shift marginal savings toward Roth-equivalent accounts (backdoor Roth if phased out of direct contributions).</td></tr>
    <tr class="opt-row"><td><strong>$201,050 MFJ</strong><br><span style="color:var(--ink3);font-size:.58rem">Direct Roth IRA phaseout begins</span></td><td>Can no longer contribute directly to Roth IRA. Must use backdoor Roth (contribute to Traditional non-deductible, then convert).</td><td><strong>Set up backdoor Roth immediately.</strong> Ensure no existing Traditional IRA balances (pro-rata rule complication). Execute annual conversion in the same tax year as the contribution to minimize gains.</td></tr>
    <tr class="intl-row"><td><strong>$250,000 MFJ</strong><br><span style="color:var(--ink3);font-size:.58rem">NIIT kicks in</span></td><td>3.8% NIIT applies to investment income above threshold. Raises effective LT rate to 18.8% (from 15%). Slightly narrows TLH spread.</td><td><strong>Consider municipal bonds for any fixed-income allocation</strong> (tax-free at federal level, avoids NIIT). For equities, this threshold doesn't meaningfully change strategy — Wealthfront still valuable.</td></tr>
    <tr class="multi"><td><strong>$394,600 MFJ</strong><br><span style="color:var(--ink3);font-size:.58rem">32% federal bracket + 20% LTCG</span></td><td>ST rate jumps to ~50%. LT rate rises to 23.8%. TLH spread <em>widens</em> to ~26.7pp — TLH alpha actually INCREASES to ~0.75%.</td><td><strong>Consider upgrading from ETF TLH to direct indexing.</strong> Services like Frec (0.10% fee) or Wealthfront's Stock-level TLH (Direct Indexing, 0.09% over Classic) capture 1.5–2× the TLH alpha of ETF-based harvesting. At a higher ST rate, this becomes materially valuable.</td></tr>
    <tr class="multi"><td><strong>$501,050 MFJ</strong><br><span style="color:var(--ink3);font-size:.58rem">35% federal bracket</span></td><td>ST rate 53.5%. Direct indexing becomes strongly preferred over ETF TLH. Mega-backdoor Roth (if available via employer) captures significant value.</td><td><strong>Max mega-backdoor Roth if employer plan allows.</strong> This lets the investor contribute post-tax dollars to 401k that convert to Roth — up to $46,500 additional per year above regular limits. Vastly more valuable than taxable investing at this income.</td></tr>
    <tr class="multi"><td><strong>$600,050 MFJ</strong><br><span style="color:var(--ink3);font-size:.58rem">Top 37% federal bracket</span></td><td>ST rate 55.5%. TLH alpha peaks at ~0.75%. Estate planning becomes material (step-up basis at death, GRAT/CLAT strategies).</td><td><strong>Consult estate planner for multi-generational strategy.</strong> Hold appreciated ETFs for step-up, bucket long-held tax-advantaged accounts for the investorr own spending. This is well beyond DIY territory.</td></tr>
  </tbody>
</table>
</div>

<!-- Important clarification -->
<div class="insight teal" style="margin:1rem 0"><strong>The critical nuance — "tax rate protection" ≠ TLH alpha.</strong> the recommendation summary argues that Roth wins because it protects against future tax-rate increases. This is NOT primarily about TLH alpha (which stays relatively stable). It's about the <em>eventual realization rate on accumulated gains</em>.<br><br>
Example: the investor accumulate $500K of gains in Wealthfront by retirement at age 63. At a 0% federal LTCG bracket, the investor pay only $25K in taxes (5% MA) when realizing — the investor keep $475K. But if the investor retired at a higher income bracket (e.g., continuing to earn part-time + large retirement account RMDs pushing the investor above $96K+ LTCG threshold), those same $500K of gains cost the investor $100K+ in taxes — keeping only ~$400K.<br><br>
<strong>Roth skips this risk entirely.</strong> Whether the investor's retirement income is $50K or $500K, the Roth withdrawal is tax-free. This asymmetric protection is worth more than the direct TLH math suggests — and it's why the The Full Build primary recommendation leans toward Roth even when Taxable-Only Harvest-Optimized Value wins on base-case math.</div>

<div class="insight red" style="margin:1rem 0"><strong>Caveats on these projections:</strong> Tax brackets and thresholds are 2026 figures and are inflation-indexed annually — expect nominal thresholds to rise ~3%/yr. Federal tax law can change (the Tax Cuts and Jobs Act provisions expiring in 2026 may raise brackets back to pre-2017 levels). MA state tax policy is stable but not guaranteed. TLH alpha estimates assume ongoing market volatility similar to 1990-2020 — prolonged bull markets reduce realized alpha regardless of rates. Treat these as planning signposts, not precise forecasts.</div>


<!-- 16g 401K FUND MENU STRATEGY -->
<div style="margin:1.5rem 0 .4rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.4rem">3a.7 — 401k fund menu strategy: when to use available funds vs brokerage link</div></div>

<div class="insight" style="margin:.65rem 0"><strong>Most 401k plans force a tradeoff.</strong> The default fund menu rarely contains factor-tilted ETFs (AVUV, AVDE, DFUV etc.), but most plans offer a <em>brokerage link</em> (sometimes called self-directed brokerage) for ~$100/yr that lets the investor buys any ETF. The decision between "use available funds" and "pay for brokerage access" depends on the investor's balance, the quality of the available menu, and contribution pace.</div>

<!-- User's specific 401k menu example -->
<div class="insight amber" style="margin:1rem 0"><strong>The investor's specific 401k menu — Putnam/Fidelity/DFA/Vanguard/MFS blend:</strong><br><br>
The investor's plan offers <strong>DFA US Small Cap (DFSTX)</strong> — a genuine DFA fund with factor exposure similar to AVUV. This is rare and valuable. Combined with Fidelity's near-zero-ER index funds (FSKAX 0.015%, FSPSX 0.035%, FPADX 0.075%, FSMDX 0.025%) and a few active value funds (PEQSX Large Value, APHKX Intl Value), the investor can build a "mini intl-tilt Roth sleeve" that captures ~90% of the true intl-tilt Roth sleeve factor exposure <em>without</em> paying the $100/yr brokerage fee.</div>

<!-- Three paths table -->
<div style="margin:1rem 0 .3rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.58rem;text-transform:uppercase;letter-spacing:.06em;color:var(--ink3);margin-bottom:.3rem">Three viable paths using the mutual-fund menu (ranked by expected return)</div></div>

<div style="overflow-x:auto">
<table class="ctable">
  <thead><tr><th>Path</th><th>Construction</th><th>Expected net</th><th>Notes</th></tr></thead>
  <tbody>
    <tr class="rec"><td><strong>Path 1A — Clean Factor ★</strong></td><td>FSKAX 35% · <strong>DFSTX 10%</strong> · FSMDX 5% · FSPSX 30% · FPADX 20%</td><td class="mono yn">~5.91%</td><td><strong>Recommended over 1B.</strong> 50/30/20 intl-tilt matching the analysis framework. Pure index funds + DFSTX for SCV tilt. Weighted ER ~0.05%. Avoids high-ER actives. Captures factor benefit cleanly.</td></tr>
    <tr class="opt-row"><td>Path 1B — Mini intl-tilt Roth sleeve (active)</td><td>FSKAX 25% · <strong>DFSTX 10%</strong> · FSMDX 5% · PEQSX 10% · FSPSX 15% · APHKX 10% · FICQX 5% · FPADX 15% · FKEMX 5%</td><td class="mono">~5.94%</td><td>50/30/20 intl-tilt. <strong>Headline return barely beats 1A (5.94 vs 5.91)</strong> despite 5× higher ER. The 0.03% return advantage is well within model error. <span class="warn">Not worth the ER drag</span> — the active funds don't earn their cost.</td></tr>
    <tr class="opt-row"><td><strong>Path 2 — Clean Three-Fund</strong></td><td>FSKAX 50% · FSPSX 30% · FPADX 20%</td><td class="mono">~5.61%</td><td>Pure 50/30/20 market-cap. Weighted ER ~0.03%. Extreme simplicity, lowest cost. Baseline — anything else must beat this clearly.</td></tr>
    <tr class="intl-row"><td><strong>Path 3 — VTTSX Target Date Fund</strong></td><td>VTTSX 100%</td><td class="mono warn">~4.32%</td><td>Single-fund set-and-forget. 0.08% ER. Already ~54% US / 36% intl / 10% EM. Solid but 2%+ lower than Path 1.</td></tr>
    <tr class="multi"><td><strong>Path 4 — Brokerage Link</strong></td><td>Full intl-tilt Roth sleeve via AVUV/AVLV/DFUV/etc. ETFs</td><td class="mono yn">~6.98%</td><td>Pay $100/yr ($25/quarter) for unlimited ETF access. Adds ~0.68% over Path 1. <strong>Breakeven balance: ~$14,700.</strong></td></tr>
  </tbody>
</table>
</div>

<!-- Funds to avoid -->
<div class="insight amber" style="margin:1rem 0"><strong>Why Path 1A is preferred over the original Path 1B:</strong> The original 9-fund Path 1 included active value funds (PEQSX 0.42% ER, APHKX 1.00% ER, FKEMX 0.85% ER) to chase factor tilt and active EM exposure. <em>These are the same funds flagged "avoid" below.</em> The contradiction: in isolation those funds are overpriced, but they were the only way to add value/active-EM exposure to the 401k portfolio. The honest resolution: <strong>skip them.</strong> A clean Fidelity-index + DFSTX portfolio (Path 1A) gives up ~0.35%/yr of theoretical factor exposure but avoids paying ~$50/yr in excess fees on a typical balance. Over 40 years, the cleaner portfolio likely outperforms because expensive actives rarely beat their benchmarks after fees. <strong>If the investor wants the missing factor exposure, the brokerage link is the right answer — not high-ER active funds.</strong></div>

<div style="margin:1rem 0 .3rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.58rem;text-transform:uppercase;letter-spacing:.06em;color:var(--ink3);margin-bottom:.3rem">Funds to avoid on this menu</div></div>

<div style="overflow-x:auto">
<table class="ctable">
  <thead><tr><th>Fund</th><th>Ticker</th><th>ER</th><th>Why skip</th></tr></thead>
  <tbody>
    <tr class="multi"><td>Artisan International Value</td><td class="mono">APHKX</td><td class="mono warn">1.00%</td><td>Only intl value fund available but 1.00% ER destroys the value premium. Use 10% max weight, or skip entirely.</td></tr>
    <tr class="multi"><td>Putnam Large Cap Value R6</td><td class="mono">PEQSX</td><td class="mono warn">0.42%</td><td>Only US value option. Acceptable at 12% weight for the tilt; skip if the investor wants lower-cost indexing.</td></tr>
    <tr class="multi"><td>FID Blue Chip Growth K6</td><td class="mono">FBCGX</td><td class="mono warn">Higher ER</td><td>Active growth — no clear factor story, likely underperforms FSKAX after fees.</td></tr>
    <tr class="multi"><td>FID Emerging Markets K</td><td class="mono">FKEMX</td><td class="mono warn">0.85%</td><td>11× the ER of FPADX (0.075%). Active EM rarely beats passive — skip unless the investor has strong conviction.</td></tr>
    <tr class="multi"><td>Invesco Discovery R6</td><td class="mono">ODIIX</td><td class="mono warn">Higher ER</td><td>Active small-cap — DFSTX offers superior factor exposure at similar cost.</td></tr>
    <tr class="multi"><td>FID Small Cap Value</td><td class="mono">FCPVX</td><td class="mono warn">Higher ER</td><td>Active SCV — DFSTX is the systematic factor-based alternative. Choose one, not both.</td></tr>
    <tr class="multi"><td>MFS Mid Cap Value</td><td class="mono">MVCKX</td><td class="mono warn">Higher ER</td><td>Active mid-cap value — FSMDX (0.025%) captures mid-cap beta for a fraction of the cost.</td></tr>
    <tr class="multi"><td>FID Mid Cap Fund</td><td class="mono">PMAQX</td><td class="mono warn">Higher ER</td><td>Active mid-cap blend — no factor story, duplicate exposure to FSKAX/FSMDX.</td></tr>
  </tbody>
</table>
</div>

<!-- Brokerage link breakeven math -->
<div class="insight teal" style="margin:1rem 0"><strong>Brokerage link breakeven math (revised):</strong><br><br>
<strong>Annual fee:</strong> $100 (paid quarterly at $25/quarter)<br>
<strong>Incremental return vs Path 1A:</strong> ~1.07%/yr (6.98% full intl-tilt Roth sleeve minus 5.91% clean factor)<br>
<strong>Pure mathematical breakeven:</strong> $100 ÷ 1.07% = $9,346 (year-1 net benefit goes positive above this)<br><br>
<strong>Practical decision zones (use higher thresholds for margin of safety):</strong><br>
• <strong>Below $15K:</strong> Stick with Path 1A (Clean Factor). Above the pure breakeven but the small expected gain ($0–60/yr) doesn't justify the switching hassle, factor-drought risk, and fee certainty.<br>
• <strong>$15K–$30K:</strong> Comfortable zone — net benefit $60–221/yr. Worth the switch.<br>
• <strong>$30K+:</strong> Clear win — net benefit $221+/yr. Fee becomes &lt;25% of expected gain.<br>
• <strong>$50K+:</strong> Obvious — fee becomes rounding error relative to factor premium captured.<br><br>
<strong>Why $15K instead of the $9,346 pure breakeven:</strong> Three reasons. (1) <em>Factor drought risk</em> — value/SCV underperformed broad market for most of 2010-2020. The 1.07%/yr advantage is expected value; in a bad factor decade, brokerage link could trail Path 1A while the investor keep paying $100/yr fees. (2) <em>Hassle cost</em> — initial setup is 4-6 hours, ongoing 1-2 hours/year. At $9.5K with $7/yr benefit, that's $1.50/hr. At $15K with $60/yr, $10/hr — still low, but reasonable. (3) <em>Fee is certain, alpha is uncertain</em> — risk-adjusted, the certain cost needs meaningful margin to be justified by the uncertain gain.<br><br>
<strong>If balance is &lt;$15K but grows quickly:</strong> If one will cross $15K within 6 months via contributions, switch now to avoid switching twice. Year 1 might be slightly negative; year 2+ is positive. Choose based on whether one would rather optimize the next 6 months or save the switching hassle.<br><br>
<strong>Special case — mega-backdoor available (§3a.h):</strong> If the investorr plan allows additional after-tax contributions AND in-service distribution to Roth IRA, then money flowing out via that pathway lands in the investor's Roth IRA which already holds full intl-tilt Roth sleeve. The 401k brokerage link only matters for funds that <em>stay</em> in the 401k. If most of the investor's 401k flows to Roth IRA via mega-backdoor, the investor might never need the brokerage link.</div>

<!-- Simplified 5-fund version -->
<div class="insight amber" style="margin:1rem 0"><strong>Simplified 5-fund version of Path 1A:</strong><br><br>
Path 1A is already only 5 funds: <strong>FSKAX 35% · DFSTX 10% · FSMDX 5% · FSPSX 30% · FPADX 20%</strong>. 50/30/20 intl-tilt matching the main analysis framework. Simpler than the active alternative and more defensible per-dollar.</div>

<!-- Recommendation box specific to user -->
<div class="insight teal" style="margin:1rem 0"><strong>Specific recommendation for the investorr situation ($6K current balance):</strong><br><br>
<strong>Use Path 1A (Clean Factor) via Fidelity index funds + DFSTX. Do NOT pay for brokerage link yet.</strong><br><br>
<strong>Three reasons:</strong><br>
<strong>1.</strong> DFSTX is the single most valuable fund in the factor-tilt strategy — most 401k plans don't offer DFA funds at all. Having it available in the investor's plan without a brokerage fee is a rare advantage.<br>
<strong>2.</strong> At $6K balance, $100/yr fee is 1.67% drag. The ~1.07% improvement from brokerage link is worth only ~$64/yr at this balance, minus $100 fee = net <strong>−$36/yr</strong>.<br>
<strong>3.</strong> Path 1A captures ~70% of intl-tilt Roth sleeve's factor exposure cleanly. The ~1.07% gap vs full intl-tilt Roth sleeve is real but not catastrophic — far smaller than the cost of a missed contribution year. Don't add expensive actives chasing the gap; use brokerage link when balance grows.<br><br>
<strong>Revisit trigger:</strong> When 401k balance crosses $15K, reassess whether to move to brokerage link. At $30K+ it becomes clearly worth it.</div>


<!-- 16h MEGA-BACKDOOR ROTH -->
<div style="margin:1.5rem 0 .4rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.4rem">3a.8 — Mega-backdoor Roth: converting after-tax 401k contributions to tax-free wealth</div></div>

<div class="insight teal" style="margin:.65rem 0"><strong>Mega-backdoor Roth: a high-ROI move IF the investor's plan allows additional after-tax contributions.</strong> The investor's employer matches the investor's 3% in Traditional pre-tax (the standard arrangement, not after-tax) — the match itself doesn't need conversion and isn't part of this strategy. The opportunity is the <em>third bucket</em>: optional <strong>after-tax employee contributions</strong> beyond the $24,500 Roth 401k limit. If the investorr plan allows them, the investor can contribute up to ~$44K/yr of post-tax money and convert it to Roth, capturing tax-free growth. <strong>The first action step is to verify whether the investor's plan offers this option at all</strong> — many plans don't, in which case this entire subsection doesn't apply.</div>

<div class="insight amber" style="margin:.65rem 0"><strong>Why after-tax additional contributions MUST be converted:</strong> If the investorr plan allows additional after-tax contributions and the investor make them, those dollars create a strange hybrid — the principal is already-taxed (no further income tax owed at withdrawal), but the <em>earnings on it</em> grow tax-deferred and are taxed at ordinary income rates when eventually withdrawn. This is the worst of both worlds. Conversion moves the money to Roth where earnings grow tax-free forever. <strong>Un-converted after-tax 401k contributions lose ~30% of their growth potential to future income tax</strong> versus same money in Roth. <em>If the investorr plan doesn't allow conversion, don't make additional after-tax contributions — they're worse than just stopping at the $24.5K Roth 401k limit and putting overflow elsewhere.</em></div>

<!-- 401k contribution stack visualization -->
<div style="margin:1rem 0 .3rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.58rem;text-transform:uppercase;letter-spacing:.06em;color:var(--ink3);margin-bottom:.3rem">2026 401k contribution stack — three buckets within $72,000 total limit</div></div>

<div style="overflow-x:auto">
<table class="ctable">
  <thead><tr><th>Bucket</th><th>Source</th><th>2026 limit</th><th>Tax treatment</th><th>Conversion needed?</th></tr></thead>
  <tbody>
    <tr class="rec"><td><strong>1. Roth 401k employee</strong></td><td>The investor's post-tax payroll deduction</td><td class="mono">$24,500</td><td>Already Roth — tax-free growth, tax-free withdrawal</td><td class="mono yn">No — already Roth</td></tr>
    <tr class="opt-row"><td>2. Employer match (the investor's plan)</td><td>Company 3% match in <strong>Traditional pre-tax</strong></td><td class="mono">~$3,150 (3% of $105K salary)</td><td>Pre-tax — taxed as ordinary income at retirement withdrawal</td><td class="mono">No — leave in Traditional</td></tr>
    <tr class="multi"><td><strong>3. Additional after-tax (THE OPPORTUNITY)</strong></td><td>Optional employee post-tax contributions IF the investor's plan allows</td><td class="mono">Up to ~$44,350 (= $72K total minus $24.5K minus $3.15K match)</td><td>After-tax bucket — earnings would be taxed at ordinary income WITHOUT conversion</td><td class="mono warn">YES — convert immediately if making these</td></tr>
    <tr class="multi"><td>Combined ceiling</td><td>All three buckets total</td><td class="mono yn">$72,000</td><td>Mixed depending on path chosen</td><td>—</td></tr>
  </tbody>
</table>
</div>

<!-- The math -->
<div class="insight" style="margin:1rem 0"><strong>The conversion math (per dollar contributed, 40-year horizon at 7% growth):</strong><br><br>
<strong>Without conversion:</strong> $1 grows to $14.97 → principal $1 stays tax-free (already paid tax) + earnings $13.97 × (1 − 0.27 future income tax) = <strong>$11.20 net keep</strong><br>
<strong>With conversion:</strong> $1 grows to $14.97 → all tax-free in Roth = <strong>$14.97 net keep</strong><br><br>
<strong>Difference per dollar: $3.77 (34% more wealth)</strong><br><br>
On $20,000/yr of after-tax contributions over 40 years: ~$300K+ extra retirement wealth from the conversion alone, on top of the base contribution growth.</div>

<!-- Conversion paths -->
<div style="margin:1rem 0 .3rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.58rem;text-transform:uppercase;letter-spacing:.06em;color:var(--ink3);margin-bottom:.3rem">Two conversion paths — check which the investor's plan supports</div></div>

<div style="overflow-x:auto">
<table class="ctable">
  <thead><tr><th>Path</th><th>Mechanism</th><th>Pros</th><th>Cons</th></tr></thead>
  <tbody>
    <tr class="rec"><td><strong>Path A — In-plan Roth conversion</strong> (simpler)</td><td>After-tax dollars convert to Roth 401k inside the same plan</td><td>One-click in plan portal · No external accounts · No paperwork at year-end · Fast</td><td>Money stays in 401k investment menu (limited fund choice) · Locked until separation/59½</td></tr>
    <tr class="opt-row"><td><strong>Path B — In-service distribution to Roth IRA</strong> (more flexible)</td><td>After-tax dollars roll out of 401k into the investor's external Roth IRA</td><td>Roth IRA gives access to ANY ETF (full intl-tilt Roth sleeve with DFUV/AVLV/AVUV/etc.) · Better fund selection vs limited 401k menu</td><td>Plan must allow in-service distributions · Requires periodic rollover paperwork · Watch pro-rata rule if the investor has Traditional IRA balance</td></tr>
  </tbody>
</table>
</div>

<div class="insight teal" style="margin:1rem 0"><strong>Path B is likely better for the investor</strong> — the investor's 401k menu is limited (no AVUV, AVLV, DFUV, AVDE, etc.) and the investor's Roth IRA can hold the full intl-tilt Roth sleeve strategy. Rolling after-tax money out to the investor's Roth IRA gets it into the higher-expected-return intl-tilt Roth sleeve holdings rather than 401k-A's mini version. The ~0.95% return premium of intl-tilt Roth sleeve (~6.98%) over 401k-A (~5.95%) compounds significantly over 40 years on rolled-over after-tax money.</div>

<!-- Conversion cadence -->
<div style="margin:1rem 0 .3rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.58rem;text-transform:uppercase;letter-spacing:.06em;color:var(--ink3);margin-bottom:.3rem">Conversion cadence — convert as fast as the investorr plan allows</div></div>

<div class="insight amber" style="margin:.65rem 0"><strong>The cadence rule:</strong> earnings <em>before</em> conversion are taxable at ordinary income rates; earnings <em>after</em> conversion grow tax-free forever. Every day after-tax money sits un-converted, the investor accumulate small taxable earnings. Convert immediately = pay $0 tax on conversion. Convert annually = pay potentially hundreds in tax on the year's accumulated earnings.</div>

<div style="overflow-x:auto">
<table class="ctable">
  <thead><tr><th>Plan offers</th><th>Optimal cadence</th><th>Per-conversion tax cost</th><th>Notes</th></tr></thead>
  <tbody>
    <tr class="rec"><td><strong>Auto-conversion (set-and-forget)</strong></td><td>Same-day, automatic</td><td class="mono yn">$0</td><td>Best case. Modern Fidelity/Schwab/Empower plans often have this. <strong>Enable immediately if available.</strong></td></tr>
    <tr class="opt-row"><td>Self-service in-plan conversion</td><td>After each paycheck (biweekly)</td><td class="mono">&lt;$5 typically</td><td>Takes 30 seconds in plan portal. Set a recurring biweekly calendar reminder.</td></tr>
    <tr class="intl-row"><td>Quarterly in-service distribution</td><td>Quarterly to Roth IRA</td><td class="mono">~$50-200/yr depending on growth</td><td>More setup but enables Path B (better fund access). Acceptable if monthly isn't allowed.</td></tr>
    <tr class="multi"><td>Annual conversion only</td><td>End of year</td><td class="mono warn">$200-800/yr depending on year's growth</td><td>Worst cadence — but still WAY better than no conversion. Better to convert slowly than not at all.</td></tr>
    <tr class="multi"><td>No conversion option</td><td>—</td><td class="mono warn">N/A — money stuck</td><td>Don't make additional after-tax contributions. Only the (rare) employer after-tax match is unavoidable. Consider this a major plan deficiency and consider switching jobs eventually.</td></tr>
  </tbody>
</table>
</div>

<!-- Step-by-step process -->
<div style="margin:1rem 0 .3rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.58rem;text-transform:uppercase;letter-spacing:.06em;color:var(--ink3);margin-bottom:.3rem">Step-by-step setup process</div></div>

<div style="overflow-x:auto">
<table class="ctable">
  <thead><tr><th>Step</th><th>Action</th><th>When</th><th>Notes</th></tr></thead>
  <tbody>
    <tr class="rec"><td>1</td><td>Call HR or 401k provider</td><td>Within 2 weeks</td><td>Ask explicitly: "Does my plan allow (a) after-tax contributions beyond the regular employee limit, (b) in-plan Roth conversions, AND (c) in-service distributions to a Roth IRA?" Get answers documented.</td></tr>
    <tr class="opt-row"><td>2</td><td>Check for auto-conversion setting</td><td>Same call</td><td>If available, enable immediately. Set-and-forget = $0 tax leakage.</td></tr>
    <tr class="intl-row"><td>3</td><td>Document basis tracking</td><td>Same call</td><td>Verify the investor's statements show "After-tax basis" separately from earnings. Plan provider should track automatically; verify it's correct.</td></tr>
    <tr class="multi"><td>4</td><td>Set after-tax contribution rate</td><td>This week</td><td>Calculate available room: $72K minus the investor's $24.5K Roth 401k minus employer match. Set additional after-tax contributions to fill remaining as cash flow allows.</td></tr>
    <tr class="multi"><td>5</td><td>Execute first conversion</td><td>Within 30 days</td><td>Either via portal (Path A) or rollover paperwork (Path B). Save confirmation.</td></tr>
    <tr class="multi"><td>6</td><td>Schedule recurring conversions</td><td>Ongoing</td><td>Calendar reminder for whatever cadence the investor's plan allows.</td></tr>
    <tr class="multi"><td>7</td><td>Annual tax filing</td><td>February-April</td><td>Receive Form 1099-R for each conversion. Report on Form 8606 Part II if Path B (Roth IRA), or just include 1099-R if Path A (in-plan). Pay tax only on earnings between contribution and conversion (should be ~$0 with prompt cadence).</td></tr>
  </tbody>
</table>
</div>

<!-- Gotchas -->
<div class="insight red" style="margin:1rem 0"><strong>Five gotchas to avoid:</strong><br><br>
<strong>1. Plan might limit after-tax contributions to a % of salary.</strong> Some plans cap after-tax at 10% of pay. Verify the investor's specific limit. Some plans only allow employer matches in after-tax, not employee contributions.<br><br>
<strong>2. Pro-rata rule (Path B only).</strong> If the investor has any <em>Traditional</em> IRA balance, conversions to Roth IRA get blended pro-rata across all the investor's IRAs (taxable proportionally based on pre-tax vs after-tax mix). To avoid: either keep Traditional IRA at $0 balance, or use Path A (in-plan conversion) only.<br><br>
<strong>3. Conversion is NOT a contribution.</strong> The conversion isn't subject to the $7K Roth IRA contribution limit, even if rolling to a Roth IRA. The $7K limit only applies to direct contributions.<br><br>
<strong>4. Five-year rule per conversion.</strong> Each Roth conversion has its own 5-year clock for penalty-free withdrawal of the converted amount. Not relevant for the investor at 23 with 40-year horizon, but worth knowing.<br><br>
<strong>5. Some plans don't allow in-service distributions before 59½.</strong> If the investorrs doesn't, one is stuck with Path A only (in-plan conversion). Still excellent, just less flexibility on investment options until the investor separate from the employer.</div>

<!-- Recommendation specific to user -->
<div class="insight teal" style="margin:1rem 0"><strong>Specific recommendation for the investorr situation:</strong><br><br>
<strong>Priority:</strong> Make a call to HR/plan provider in the next 7 days asking three specific questions: <em>(1) Does my plan allow after-tax employee contributions beyond the $24,500 Roth 401k limit? (2) Does it allow in-plan Roth conversion? (3) Does it allow in-service distributions to a Roth IRA?</em> The answers determine whether this entire strategy is available to the investor.<br><br>
<strong>If "yes" to (1) AND ((2) OR (3)):</strong> The mega-backdoor is available. Aim to fill as much of the ~$43K after-tax space as cash flow allows. Even $5-10K/yr of conversion adds materially over 40 years.<br><br>
<strong>If Path A available (in-plan conversion):</strong> Enable auto-conversion if possible; otherwise self-service biweekly.<br><br>
<strong>If Path B available (in-service distribution to Roth IRA):</strong> Roll out quarterly. The investor's Roth IRA can hold intl-tilt Roth sleeve's full factor exposure (~6.98% expected) vs 401k-A (~5.91%). The +1.07% return premium on rolled-over money is essentially "free" — one is moving the money for tax reasons anyway.<br><br>
<strong>If "no" to (1) — the investor's plan doesn't allow additional after-tax:</strong> This entire subsection doesn't apply. The mega-backdoor is unavailable. The investor's Traditional employer match stays Traditional (tax-deferred); the investor's $24.5K Roth 401k stays Roth; that's the full 401k story. Direct overflow savings to Wealthfront taxable instead.<br><br>
<strong>Expected wealth impact (assuming plan allows additional after-tax + conversion):</strong><br>
The mega-backdoor benefit comes from ADDITIONAL after-tax contributions (beyond $24.5K Roth + $3.15K match), not from the match itself. The match is Traditional pre-tax and stays that way. Three contribution-level scenarios:<br>
• <em>$5K/yr additional after-tax + convert</em>: ~$998K nominal / ~$372K real (2026). <strong>~$250K saved</strong> over 40 years vs no conversion.<br>
• <em>$15K/yr additional after-tax + convert</em>: ~$2.99M nominal / ~$1.12M real. <strong>~$748K saved</strong> via conversion.<br>
• <em>$30K/yr additional after-tax + convert</em> (ambitious for $105K income): ~$5.99M nominal / ~$2.23M real. <strong>~$1.5M saved</strong> via conversion.<br><br>
At even modest contribution levels, this is the highest single-action ROI in the document. At more aggressive levels, it dwarfs every other implementation optimization combined. <em>But this only matters if the investorr plan offers the after-tax + conversion combination — verify with HR before making any contribution changes.</em></div>

<!-- 16i OPTIMIZATION CHECKLIST -->
<div style="margin:1.5rem 0 .4rem"><div style="font-family:'JetBrains Mono',monospace;font-size:.60rem;text-transform:uppercase;letter-spacing:.07em;color:var(--ink3);margin-bottom:.4rem">3a.9 — Implementation optimization checklist (by priority)</div></div>

<div style="overflow-x:auto">
<table class="ctable">
  <thead><tr><th>Priority</th><th>Action</th><th>Annual $ impact</th><th>40-yr $ impact</th></tr></thead>
  <tbody>
    <tr class="rec"><td>★★★ Critical</td><td>Max Roth every year ($7K × biweekly $269 auto-deposit)</td><td class="mono yn">+$2,100/yr expected value</td><td class="mono yn">+~$1.4M tax-free</td></tr>
    <tr class="rec"><td>★★★ Critical</td><td>Don't stop deposits during bear markets</td><td class="mono yn">Variable</td><td class="mono yn">+2–3% lifetime returns</td></tr>
    <tr class="opt-row"><td>★★ High value</td><td>Max 401k with intl-tilt Roth sleeve if fund menu allows, else AVGE fallback</td><td class="mono yn">+$4K–$10K/yr expected</td><td class="mono yn">+~$2M+ tax-deferred</td></tr>
    <tr class="opt-row"><td>★★ High value</td><td>Enable HSA and max contribute (triple tax-free) if eligible</td><td class="mono yn">+~$900/yr tax savings</td><td class="mono yn">+~$500K tax-free</td></tr>
    <tr class="intl-row"><td>★ Meaningful</td><td>Switch contribution cadence from monthly to biweekly if payroll is biweekly</td><td class="mono">+$20/yr</td><td class="mono">+~$800</td></tr>
    <tr class="intl-row"><td>★ Meaningful</td><td>Annual rebalance in Roth with 5pp threshold</td><td class="mono">+0.1–0.3% RR</td><td class="mono">+~$30–$90K</td></tr>
    <tr class="multi"><td>— Optional</td><td>Jan-1 lump-sum Roth from cash buffer (vs monthly)</td><td class="mono">+$1,000/yr</td><td class="mono">+~$40K</td></tr>
    <tr class="multi"><td>— Optional</td><td>Front-load via tax refund in Feb–April</td><td class="mono">+$200/yr</td><td class="mono">+~$8K</td></tr>
    <tr class="multi"><td>Skip</td><td>Weekly instead of biweekly contributions</td><td class="mono warn">+$4/yr</td><td class="mono warn">+~$200</td></tr>
    <tr class="multi"><td>Skip</td><td>Monthly rebalancing instead of annual</td><td class="mono warn">$0 or negative (tax/transaction drag)</td><td class="mono warn">$0 or negative</td></tr>
  </tbody>
</table>
</div>

<div class="insight teal" style="margin:1rem 0"><strong>The 80/20 principle for implementation:</strong> The top two priorities (★★★) account for roughly 80% of the lifetime dollar impact. Nailing those — max Roth every year on biweekly auto, don't panic-sell in bear markets — matters far more than any optimization below them. Get those right before worrying about contribution cadence micro-optimization, Jan-1 lump-sum vs biweekly, or quarterly vs annual rebalancing. Those finer points add up to maybe $50K over a 40-year career; the core habits add up to millions.</div>



<!-- 3b RETIREMENT CALCULATOR -->

<div class="sh"><span class="sn">3b</span><span class="st">Retirement Calculator — Stepwise Career Modeling</span><div class="sr"></div></div>

<div class="insight teal"><strong>What this calculator does that the rest of the analysis doesn't:</strong> The portfolio sections above optimize <em>per-dollar return</em> assuming a fixed contribution. This calculator models the <em>actual lifetime trajectory</em> — stepwise salary growth, contribution-limit inflation, account-eligibility transitions (Roth phaseout, age-59½, age-65 HSA-cliff), spousal IRA, and a real-dollar drawdown phase. All assumptions are user-editable; the engine recomputes on every input change.</div>

<!-- ============== 18a ASSUMPTIONS ============== -->
<div class="rc-subtitle">3b.1 Macro Assumptions <span class="rc-st-tag">edit any field</span></div>
<div class="rc-grid">
  <div class="rc-field">
    <span class="rc-lbl">Current age</span>
    <input type="number" id="rc-age-now" value="23" min="18" max="80" step="1">
    <div class="rc-sub">Starting year of simulation</div>
  </div>
  <div class="rc-field">
    <span class="rc-lbl">Stop contributing age</span>
    <input type="number" id="rc-age-stop-contrib" value="65" min="40" max="85" step="1">
    <div class="rc-sub">Last year of new savings (e.g., end employment). Must be ≤ retirement age.</div>
  </div>
  <div class="rc-field">
    <span class="rc-lbl">Retirement age</span>
    <input type="number" id="rc-age-retire" value="65" min="40" max="85" step="1">
    <div class="rc-sub">Begin drawdown. Gap between stop-contributing and retirement = "coast" years (no income, no withdrawals).</div>
  </div>
  <div class="rc-field">
    <span class="rc-lbl">Death age (graph horizon)</span>
    <input type="number" id="rc-age-end" value="95" min="70" max="110" step="1">
    <div class="rc-sub">Drawdown plotted through this age — shows depletion timing</div>
  </div>
  <div class="rc-field">
    <span class="rc-lbl">Inflation rate (CPI)</span>
    <input type="number" id="rc-inflation" value="2.5" min="0" max="10" step="0.1">
    <div class="rc-sub">Long-term CPI assumption (%)</div>
  </div>
  <div class="rc-field">
    <span class="rc-lbl">Wage growth rate (post-step)</span>
    <input type="number" id="rc-wage-growth" value="3.0" min="0" max="10" step="0.1">
    <div class="rc-sub">Annual % after final step (real career growth)</div>
  </div>
  <div class="rc-field teal">
    <span class="rc-lbl">IRA limit growth (CAGR)</span>
    <input type="number" id="rc-ira-cagr" value="2.5" min="0" max="6" step="0.1">
    <div class="rc-sub">Historical 2002-2026 ≈ 2.4%/yr (rounded $500 steps)</div>
  </div>
  <div class="rc-field teal">
    <span class="rc-lbl">401k limit growth (CAGR)</span>
    <input type="number" id="rc-401k-cagr" value="2.8" min="0" max="6" step="0.1">
    <div class="rc-sub">Historical 2002-2026 ≈ 2.7%/yr</div>
  </div>
  <div class="rc-field teal">
    <span class="rc-lbl">HSA limit growth (CAGR)</span>
    <input type="number" id="rc-hsa-cagr" value="3.5" min="0" max="6" step="0.1">
    <div class="rc-sub">Historical 2004-2026 ≈ 3.3%/yr</div>
  </div>
  <div class="rc-field teal">
    <span class="rc-lbl">Std deduction growth (CAGR)</span>
    <input type="number" id="rc-stddeduc-cagr" value="3.0" min="0" max="6" step="0.1">
    <div class="rc-sub">Historical inflation-indexed; OBBBA bump in 2025</div>
  </div>
  <div class="rc-field blue">
    <span class="rc-lbl">Filing status</span>
    <select id="rc-filing">
      <option value="MFJ" selected>Married Filing Jointly</option>
      <option value="Single">Single</option>
    </select>
    <div class="rc-sub">Affects Roth phaseout & std deduction</div>
  </div>
  <div class="rc-field blue">
    <span class="rc-lbl">Spouse uses spousal IRA?</span>
    <select id="rc-spousal">
      <option value="0">No</option>
      <option value="1" selected>Yes (max same as own)</option>
    </select>
    <div class="rc-sub">Adds 2nd IRA contribution at user's limit</div>
  </div>
  <div class="rc-field red">
    <span class="rc-lbl">Portfolio volatility (σ)</span>
    <input type="number" id="rc-volatility" value="16" min="2" max="40" step="0.5" readonly style="background:var(--paper3);cursor:not-allowed;color:var(--ink2)">
    <div class="rc-sub" id="rc-volatility-note">Display shows σ at retirement age. During the Monte Carlo, σ is computed dynamically each year from the actual bucket composition that year — so it reweights as the investor accumulate (taxable grows) and drawdown (taxable depletes first).</div>
  </div>
  <div class="rc-field red">
    <span class="rc-lbl">Monte Carlo trials</span>
    <input type="number" id="rc-mc-trials" value="500" min="100" max="5000" step="100">
    <div class="rc-sub">Number of random paths for success-rate calc. More = stabler, slower.</div>
  </div>
</div>

<!-- ============== 18b INCOME STEPS ============== -->
<div class="rc-subtitle">3b.2 Income Steps <span class="rc-st-tag">up to 12 stepwise events, then % growth</span></div>
<div class="rc-help">Define stepwise salary &amp; bonus changes. Each row activates at the given age. After the last filled row, salary grows at the macro <em>wage growth rate</em>. Bonus % carries forward unless changed by a later step. Year 1 = "Current age" with the row matching age 23 (or earliest).</div>
<table class="rc-step-table" id="rc-step-table">
  <thead><tr>
    <th>#</th><th>Age</th><th>Gross Salary ($)</th><th>Bonus % of Salary</th><th>Note</th><th></th>
  </tr></thead>
  <tbody id="rc-step-tbody"></tbody>
</table>
<button class="rc-btn small" id="rc-step-add">+ Add Step</button>
<button class="rc-btn small" id="rc-step-reset">Reset to Default</button>

<!-- ============== 18c SAVINGS RATES BY YEAR/AGE BAND ============== -->
<div class="rc-subtitle">3b.3 Savings Rate Bands <span class="rc-st-tag">% of gross income going to retirement</span></div>
<div class="rc-help">Define age bands with different savings rates. Within each band, the % of <em>gross income</em> (salary+bonus) routed to retirement accounts stays constant. Net % is calculated. Bands fill the timeline from "Current age" to "Stop contributing age" (set in 3b.1). HSA contributions are <em>added on top</em> (always max family if "Use HSA?" is on). Years between stop-contributing and retirement are the "coast" period — no income or contributions, balances just compound.</div>
<table class="rc-rate-table" id="rc-rate-table">
  <thead><tr>
    <th>#</th><th>From Age</th><th>To Age</th><th>Savings % (Gross)</th><th>Use HSA?</th><th>Note</th><th></th>
  </tr></thead>
  <tbody id="rc-rate-tbody"></tbody>
</table>
<button class="rc-btn small" id="rc-rate-add">+ Add Band</button>
<button class="rc-btn small" id="rc-rate-reset">Reset to Default</button>

<!-- ============== 18c' NON-RETIREMENT SAVINGS BANDS ============== -->
<div class="rc-subtitle">3b.4 Non-Retirement Savings Bands <span class="rc-st-tag">% of gross going DIRECTLY to taxable</span></div>
<div class="rc-help">Define an additional savings stream that goes <strong>directly to taxable brokerage</strong> regardless of whether retirement accounts are filled. This is for goals like a home down payment, early-retirement bridge, or just preferring liquidity over tax-deferred lock-up. These contributions are <em>on top of</em> the retirement bands in 3b.3 — they don't compete for the same priority queue. Total savings burden (retirement + non-retirement) should not exceed the investor's take-home capacity. Leave all bands at 0% if the investor don't want a direct-taxable stream.</div>
<table class="rc-rate-table" id="rc-tax-rate-table">
  <thead><tr>
    <th>#</th><th>From Age</th><th>To Age</th><th>Direct-Taxable % (Gross)</th><th>Note</th><th></th>
  </tr></thead>
  <tbody id="rc-tax-rate-tbody"></tbody>
</table>
<button class="rc-btn small" id="rc-tax-rate-add">+ Add Band</button>
<button class="rc-btn small" id="rc-tax-rate-reset">Reset to Default</button>

<!-- ============== 18d CURRENT ACCOUNT BALANCES ============== -->
<div class="rc-subtitle">3b.5 Current Account Balances <span class="rc-st-tag">starting balances at "Current age"</span></div>
<div class="rc-help">Enter what the investor already have in each account type. The simulation starts with these balances at the "Current age" defined in 3b.1 and grows them at each account's assigned fund return. Leave at $0 for accounts the investor don't have yet. <strong>For taxable brokerage,</strong> entering a basis estimate (the cost the investor paid, not current market value) lets the calculator compute LTCG correctly during drawdown.</div>
<div class="rc-grid">
  <div class="rc-field">
    <span class="rc-lbl">HSA balance</span>
    <input type="number" id="rc-bal-hsa" value="0" min="0" step="100">
    <div class="rc-sub">Health Savings Account (any custodian)</div>
  </div>
  <div class="rc-field">
    <span class="rc-lbl">Roth IRA balance</span>
    <input type="number" id="rc-bal-rira" value="0" min="0" step="100">
    <div class="rc-sub">The investor's Roth IRA across all custodians</div>
  </div>
  <div class="rc-field">
    <span class="rc-lbl">Spousal Roth IRA balance</span>
    <input type="number" id="rc-bal-sira" value="0" min="0" step="100">
    <div class="rc-sub">Spouse's Roth IRA (if 3b.1 spousal flag is on)</div>
  </div>
  <div class="rc-field">
    <span class="rc-lbl">Roth 401k balance</span>
    <input type="number" id="rc-bal-401k-roth" value="0" min="0" step="100">
    <div class="rc-sub">Includes Roth match if the investorr plan elected SECURE 2.0 Roth match</div>
  </div>
  <div class="rc-field">
    <span class="rc-lbl">Traditional 401k balance</span>
    <input type="number" id="rc-bal-401k-trad" value="0" min="0" step="100">
    <div class="rc-sub">Pre-tax employee + pre-tax employer match</div>
  </div>
  <div class="rc-field">
    <span class="rc-lbl">Mega-Backdoor / After-tax 401k</span>
    <input type="number" id="rc-bal-megabd" value="0" min="0" step="100">
    <div class="rc-sub">Post-tax 401k that's been Roth-converted in-plan</div>
  </div>
  <div class="rc-field">
    <span class="rc-lbl">Taxable brokerage — market value</span>
    <input type="number" id="rc-bal-taxable" value="0" min="0" step="100">
    <div class="rc-sub">Wealthfront/Fidelity/Schwab — current $ value</div>
  </div>
  <div class="rc-field">
    <span class="rc-lbl">Taxable brokerage — cost basis</span>
    <input type="number" id="rc-bal-taxable-basis" value="0" min="0" step="100">
    <div class="rc-sub">What the investor originally paid (for LTCG calc; defaults to 50% of market if blank)</div>
  </div>
</div>

<!-- ============== 18e ACCOUNT ALLOCATION & FUNDS ============== -->
<div class="rc-subtitle">3b.6 Account Allocation &amp; Fund Selection <span class="rc-st-tag">where each savings dollar goes</span></div>
<div class="rc-help">For each contribution destination, choose its <em>priority</em> (lower number = filled first within annual budget) and the fund to use. Allocation rule: contributions flow into the highest-priority eligible accounts up to their limits, then spill to the next. <strong>Account eligibility</strong> is checked automatically — Roth IRA cuts off at MAGI thresholds, HSA follows the "Use HSA?" flag per band in 3b.3 (turn off the last band at Medicare age 65), 401k follows employer-plan availability.</div>
<table class="rc-acct-table" id="rc-acct-table">
  <thead><tr>
    <th>Priority</th><th>Account</th><th>Fund</th><th>Allocation Mode</th><th>Cap Override</th>
  </tr></thead>
  <tbody id="rc-acct-tbody"></tbody>
</table>

<div class="rc-info"><strong>Funds available</strong> — pulled directly from the analysis above. The dropdown in the table groups all 27 portfolios by category (recommended, optimized, variants, multi-ETF, single-fund, 401k-only, TDFs, bonds) with their net return shown. <strong>Returns are not editable here</strong> — they reflect §1b's canonical calculations (gross asset-class return − ER − applicable Wealthfront fees + TLH alpha where applicable). To change a return, edit the source analysis. The full reference table is below.</div>

<details style="margin:.6rem 0 1rem">
  <summary style="cursor:pointer;font-family:'JetBrains Mono',monospace;font-size:.7rem;color:var(--ink2);padding:.4rem .6rem;background:var(--paper2);border-left:3px solid var(--gold)">▸ Show all 27 fund/portfolio returns (sourced from §1b)</summary>
  <div style="padding:.5rem 0">
    <table class="rc-acct-table" style="font-size:.66rem">
      <thead><tr><th>Category</th><th>Strategy</th><th style="text-align:right">Net Return</th><th>Use Case</th></tr></thead>
      <tbody id="rc-fundlist-tbody"></tbody>
    </table>
  </div>
</details>

<div class="rc-grid" style="margin-top:.4rem">
  <div class="rc-field amber">
    <span class="rc-lbl">Employer 401k match %</span>
    <input type="number" id="rc-match-pct" value="3.0" min="0" max="20" step="0.1">
    <div class="rc-sub">% of salary matched (added on top)</div>
  </div>
  <div class="rc-field amber">
    <span class="rc-lbl">Match cap (% of salary)</span>
    <input type="number" id="rc-match-cap" value="3.0" min="0" max="20" step="0.1">
    <div class="rc-sub">Max % of salary employer matches</div>
  </div>
  <div class="rc-field amber">
    <span class="rc-lbl">Match contribution type</span>
    <select id="rc-match-type">
      <option value="pretax" selected>Pre-tax (Traditional 401k)</option>
      <option value="roth">Roth (taxed at contribution)</option>
      <option value="aftertax">After-tax (mega-backdoor pool)</option>
    </select>
    <div class="rc-sub">SECURE 2.0 allows Roth match if plan elects; some plans default match to pre-tax regardless of employee deferral type</div>
  </div>
  <div class="rc-field amber">
    <span class="rc-lbl">Mega-backdoor available?</span>
    <select id="rc-megabd">
      <option value="0" selected>No (most plans)</option>
      <option value="1">Yes (allows after-tax + in-plan Roth conversion)</option>
    </select>
    <div class="rc-sub">Unlocks $44K+ extra Roth space</div>
  </div>
  <div class="rc-field amber">
    <span class="rc-lbl">Pre-tax vs Roth 401k split</span>
    <select id="rc-401k-type">
      <option value="roth" selected>100% Roth 401k</option>
      <option value="trad">100% Traditional 401k</option>
      <option value="50-50">50/50 split</option>
    </select>
    <div class="rc-sub">Affects current taxable income</div>
  </div>
  <div class="rc-field teal">
    <span class="rc-lbl">Additional TLH on Taxable</span>
    <label style="display:flex;align-items:center;gap:.4rem;cursor:pointer;padding:.32rem .42rem;background:var(--paper);border:1px solid var(--rule2);font-family:'JetBrains Mono',monospace;font-size:.78rem">
      <input type="checkbox" id="rc-taxable-tlh-on" style="accent-color:var(--teal);margin:0">
      <span>Apply +0.70%/yr TLH alpha</span>
    </label>
    <div class="rc-sub" id="rc-taxable-tlh-note">Adds Khang et al. (2023) 40-year blended TLH alpha to the Taxable bucket. Leave unchecked if the assigned fund already includes TLH.</div>
  </div>
</div>

<!-- ============== 18e DRAWDOWN ============== -->
<div class="rc-subtitle">3b.7 Drawdown — Real-Dollar Income Target <span class="rc-st-tag">retirement spending</span></div>
<div class="rc-grid">
  <div class="rc-field red">
    <span class="rc-lbl">Target real income (today's $)</span>
    <input type="number" id="rc-draw-real" value="240000" min="0" step="1000">
    <div class="rc-sub">Annual spending in current dollars</div>
  </div>
  <div class="rc-field red">
    <span class="rc-lbl">Real-income decline %/yr</span>
    <input type="number" id="rc-draw-decline" value="0" min="-2" max="5" step="0.25">
    <div class="rc-sub">How much real income falls each year of retirement (0% = constant)</div>
  </div>
  <div class="rc-field red">
    <span class="rc-lbl">Drawdown order</span>
    <select id="rc-draw-order">
      <option value="taxable-first" selected>Taxable → Trad → Roth (tax-efficient)</option>
      <option value="proportional">Proportional across all accounts</option>
      <option value="roth-last">Trad → Taxable → Roth</option>
    </select>
    <div class="rc-sub">Which accounts deplete first</div>
  </div>
  <div class="rc-field red">
    <span class="rc-lbl">Tax method in retirement</span>
    <select id="rc-draw-tax-method">
      <option value="brackets" selected>Apply current federal + MA brackets to withdrawals</option>
      <option value="flat">Use a flat blended rate</option>
    </select>
    <div class="rc-sub">Brackets project to retirement using std-deduction CAGR; pre-tax/Roth/taxable each taxed correctly per bucket type</div>
  </div>
  <div class="rc-field red" id="rc-flat-tax-wrap" style="display:none">
    <span class="rc-lbl">Flat retirement tax rate %</span>
    <input type="number" id="rc-draw-tax" value="15" min="0" max="40" step="0.5">
    <div class="rc-sub">Used only if "flat rate" is selected above</div>
  </div>
</div>

<!-- ============== RUN ============== -->
<div style="text-align:center;margin:1.4rem 0 .8rem">
  <button class="rc-btn primary" id="rc-run">▶ Run Simulation</button>
  <button class="rc-btn" id="rc-reset-all">Reset All Inputs</button>
</div>

<!-- ============== RESULTS ============== -->
<div id="rc-results" style="display:none">
  <div class="rc-subtitle">3b.8 Results — Headline Numbers</div>
  <div class="rc-result-grid">
    <div class="rc-stat blue">
      <div class="rc-stat-lbl">Starting balances (today)</div>
      <div class="rc-stat-val" id="rc-r-start">—</div>
      <div class="rc-stat-sub" id="rc-r-start-sub">—</div>
    </div>
    <div class="rc-stat">
      <div class="rc-stat-lbl">Portfolio at retirement (nominal)</div>
      <div class="rc-stat-val" id="rc-r-nom">—</div>
      <div class="rc-stat-sub" id="rc-r-nom-sub">—</div>
    </div>
    <div class="rc-stat gold">
      <div class="rc-stat-lbl">Portfolio at retirement (real, today's $)</div>
      <div class="rc-stat-val" id="rc-r-real">—</div>
      <div class="rc-stat-sub" id="rc-r-real-sub">—</div>
    </div>
    <div class="rc-stat blue">
      <div class="rc-stat-lbl">Lifetime contributions (nominal)</div>
      <div class="rc-stat-val" id="rc-r-contrib">—</div>
      <div class="rc-stat-sub" id="rc-r-contrib-sub">—</div>
    </div>
    <div class="rc-stat amber">
      <div class="rc-stat-lbl">Depletion vs death age</div>
      <div class="rc-stat-val" id="rc-r-deplete">—</div>
      <div class="rc-stat-sub" id="rc-r-deplete-sub">—</div>
    </div>
    <div class="rc-stat gold">
      <div class="rc-stat-lbl">Max perpetuity income (real)</div>
      <div class="rc-stat-val" id="rc-r-perpetuity">—</div>
      <div class="rc-stat-sub" id="rc-r-perpetuity-sub">—</div>
    </div>
    <div class="rc-stat" id="rc-success-stat" style="border-top-color:var(--teal)">
      <div class="rc-stat-lbl">Monte Carlo success rate</div>
      <div class="rc-stat-val" id="rc-r-success">—</div>
      <div class="rc-stat-sub" id="rc-r-success-sub">—</div>
    </div>
  </div>

  <div class="rc-chart-wrap">
    <div class="rc-chart-title">
      <span>Portfolio balance — nominal vs real (current dollars)</span>
      <span id="rc-chart-tag" style="color:var(--gold)"></span>
    </div>
    <div class="rc-canvas-box tall"><canvas id="rc-chart-balance"></canvas></div>
  </div>

  <div class="rc-chart-wrap">
    <div class="rc-chart-title">
      <span>Monte Carlo fan chart — percentile bands (5/25/50/75/95)</span>
      <span style="display:flex;gap:.6rem;align-items:center;flex-wrap:wrap">
        <label style="display:flex;align-items:center;gap:.25rem;cursor:pointer;font-size:.6rem">
          <input type="radio" name="rc-mc-real" value="nominal" checked style="accent-color:var(--teal)">nominal
        </label>
        <label style="display:flex;align-items:center;gap:.25rem;cursor:pointer;font-size:.6rem">
          <input type="radio" name="rc-mc-real" value="real" style="accent-color:var(--teal)">real
        </label>
        <span id="rc-mc-tag" style="color:var(--gold);margin-left:.4rem"></span>
      </span>
    </div>
    <div class="rc-canvas-box tall"><canvas id="rc-chart-mc"></canvas></div>
  </div>
  <div class="rc-info" style="font-size:.65rem;margin-bottom:1rem"><strong>Reading the fan chart:</strong> Each band represents a percentile of trial outcomes — the median (P50) is the "typical" path, P25/P75 form the inner quartile range, the Taxable sleeve/P95 are the tail cases. <strong>Success rate</strong> = fraction of trials where balance stays positive through death age. </div>

  <div class="rc-chart-wrap">
    <div class="rc-chart-title">
      <span>Account balances over time — by account type</span>
      <span style="display:flex;gap:.6rem;align-items:center;flex-wrap:wrap">
        <label style="display:flex;align-items:center;gap:.25rem;cursor:pointer;font-size:.6rem">
          <input type="radio" name="rc-acct-view" value="stacked" checked style="accent-color:var(--teal)">stacked
        </label>
        <label style="display:flex;align-items:center;gap:.25rem;cursor:pointer;font-size:.6rem">
          <input type="radio" name="rc-acct-view" value="lines" style="accent-color:var(--teal)">lines
        </label>
        <span style="color:var(--ink3)">·</span>
        <label style="display:flex;align-items:center;gap:.25rem;cursor:pointer;font-size:.6rem">
          <input type="radio" name="rc-acct-real" value="nominal" checked style="accent-color:var(--teal)">nominal
        </label>
        <label style="display:flex;align-items:center;gap:.25rem;cursor:pointer;font-size:.6rem">
          <input type="radio" name="rc-acct-real" value="real" style="accent-color:var(--teal)">real
        </label>
      </span>
    </div>
    <div class="rc-canvas-box tall"><canvas id="rc-chart-accounts"></canvas></div>
  </div>

  <div class="rc-chart-wrap">
    <div class="rc-chart-title">
      <span>Annual contributions by account (nominal $)</span>
      <span style="color:var(--gold)">stacked</span>
    </div>
    <div class="rc-canvas-box"><canvas id="rc-chart-contrib"></canvas></div>
  </div>

  <div class="rc-chart-wrap">
    <div class="rc-chart-title">
      <span>Real annual income during retirement (today's $)</span>
      <span style="color:var(--gold)">decline-adjusted</span>
    </div>
    <div class="rc-canvas-box short"><canvas id="rc-chart-income"></canvas></div>
  </div>

  <div class="rc-subtitle">3b.9 Roth vs Traditional — Marginal Rate Crossover</div>
  <div class="rc-help">Compares the investor's <strong>current marginal tax rate</strong> on the next dollar of income (federal + MA state) to the <strong>projected retirement marginal rate</strong> on a Traditional withdrawal. <strong>Roth wins when current rate &lt; retirement rate</strong> (pay less tax now, avoid more later). <strong>Trad wins when current rate &gt; retirement rate</strong> (save more tax now). FICA is excluded because both choices pay it equally. <strong>The retirement rate uses the standard "all-Trad" counterfactual</strong>: assuming the investor's full real-dollar retirement income came from Traditional withdrawals, what bracket does the next dollar fall into? This is the right framing because it's independent of whether one has already chosen Roth or Trad — it answers "should the next contribution go pre-tax or after-tax?" without circular reasoning. Computed in real (today's) dollars against current 2026 brackets and standard deduction (which approximately track inflation, so the answer is stable across retirement years).</div>
  <div class="rc-info" style="font-size:.65rem;margin-top:.25rem"><strong>Why this rate doesn't depend on portfolio composition or drawdown order:</strong> The Roth-vs-Trad question is a <em>marginal</em> decision: "if I put $1 more pre-tax today, what rate would I pay on it later?" The honest comparison treats the investor's retirement income target as the relevant income level, regardless of where the dollars actually come from in the investor's simulation. If the investor raise the investor's real spending target, this rate rises (higher bracket). If the investor lower it, the rate drops. Drawdown order and fund choices affect <em>portfolio survival</em>, not <em>this</em> tax-bracket question.</div>
  <div id="rc-crossover-callout" style="margin:.55rem 0 .6rem"></div>
  <div class="rc-chart-wrap">
    <div class="rc-chart-title">
      <span>Marginal rate over time — current vs projected retirement</span>
      <span style="color:var(--gold)" id="rc-crossover-tag"></span>
    </div>
    <div class="rc-canvas-box"><canvas id="rc-chart-crossover"></canvas></div>
  </div>
  <div class="rc-info" style="font-size:.65rem"><strong>Caveats this chart can't capture:</strong> (1) <em>Tax diversification</em> — having both Roth and Trad gives flexibility against unknown future tax law. (2) <em>RMDs</em> — Trad balances force taxable distributions starting at 73-75 (current law), which can push the investor into higher brackets. (3) <em>Estate planning</em> — Roth has no RMDs in the investor's lifetime and gives heirs 10 years of tax-free growth. (4) <em>Future tax legislation</em> — projected rates assume current law (TCJA brackets through 2025, then projected). (5) <em>State changes</em> — moving from MA (5%) to a no-income-tax state in retirement flips Trad heavily favorable.</div>

  <div class="rc-subtitle">3b.10 Year-by-Year Contributions Detail</div>
  <div class="rc-help"><strong>Sav%</strong> = (savings budget) ÷ gross income — the input rate from section 3b.3. <strong>Net%</strong> = (savings from take-home) ÷ take-home pay — only counts contributions that come out of the investor's post-tax paycheck (Roth IRA, Roth 401k EE, taxable brokerage, mega-backdoor). HSA and pre-tax 401k are excluded since they're already deducted before take-home. Take-home accounts for federal income, MA state income, FICA (SS 6.2% + Medicare 1.45% + 0.9% additional over $250K MFJ), with HSA properly exempt from FICA (uniquely among retirement accounts).</div>
  <div class="rc-table-wrap">
    <table class="rc-yearly-table" id="rc-yearly-table">
      <thead><tr id="rc-yearly-head"></tr></thead>
      <tbody id="rc-yearly-tbody"></tbody>
    </table>
  </div>
</div>
<!-- end retirement calculator -->


<!-- 3c ALLOCATION CALCULATOR -->

<div class="sh"><span class="sn">3c</span><span class="st">Allocation Calculator — Dollar Breakdown by Holding</span><div class="sr"></div></div>

<div class="insight teal"><strong>What this does:</strong> Pick any portfolio from the analysis, enter a dollar amount one is investing, and get the exact dollar (and share-estimate) breakdown across each underlying ETF. Useful for placing a lump sum, a monthly contribution, or rebalancing a specific account. Weights are the target allocations from the analysis above.</div>

<div class="rc-grid" style="margin-bottom:1rem">
  <div class="rc-field">
    <span class="rc-lbl">Portfolio</span>
    <select id="ac-portfolio"></select>
    <div class="rc-sub" id="ac-portfolio-meta">—</div>
  </div>
  <div class="rc-field">
    <span class="rc-lbl">Amount to invest ($)</span>
    <input type="number" id="ac-amount" value="1000" min="0" step="100">
    <div class="rc-sub">Total dollars to allocate across holdings</div>
  </div>
  <div class="rc-field">
    <span class="rc-lbl">Show share estimates?</span>
    <select id="ac-shares">
      <option value="0" selected>No — dollars only</option>
      <option value="1">Yes — estimate share counts</option>
    </select>
    <div class="rc-sub">Uses approximate share prices; whole-share rounding shown</div>
  </div>
</div>

<div id="ac-results">
  <div class="rc-table-wrap">
    <table class="rc-yearly-table" id="ac-table">
      <thead><tr id="ac-head"></tr></thead>
      <tbody id="ac-tbody"></tbody>
      <tfoot id="ac-foot"></tfoot>
    </table>
  </div>
  <div class="rc-info" style="font-size:.65rem;margin-top:.6rem" id="ac-note"></div>
</div>


<!-- FOOTER -->
<div class="footer">
  <div class="fsrc">
    Sources (Jun 2026 v10 update): Vanguard VCMM Dec 2025 · Research Affiliates Dec 2025 · BlackRock CMAs 2025 · Morningstar 2026 survey · Schwab 2026 · Northern Trust 2026 CMA · Cambridge Associates 2026 Outlook · Wealthfront TLH whitepaper Jul 2025 · Bogleheads 2025 tax cost thread (AVUV 1.57% yield, 100% qualified) · AVUV/DFSV confirmed Wealthfront TLH pair Apr 2026<br>
    Asset class returns (nominal 10yr): US broad 4.5% · US value 6.5% · US SCV 7.5% · DFAT 7.3% · Intl dev broad 6.5% · Intl value 7.5% · Intl SCV 8.0% · EM broad 7.2% · EM value 8.0%<br>
    40-yr growth: $50,000 × (1+r)⁴⁰ · all returns nominal · no additional contributions · Sharpe = (net return − 4.3% rf) / std dev (σ)<br>
    Asset class variance: factor premiums have lagged for extended periods historically (e.g. SCV 2010–2020). Historical max drawdowns for aggressive equity: 55–62%. Volatility estimates for deep factor portfolios use historical Dimensional/Fama-French data.<br>
    Wash-sale: substantially identical definition for ETFs not formally established by IRS. Consult a tax advisor for specific determinations.
  </div>
  <div class="fdiscl">Educational only. Not investment, tax, or legal advice. All returns are estimates. Factor premiums are not guaranteed. Past performance does not guarantee future results. Consult a qualified fiduciary advisor.</div>
</div>

<script>
/* Theme-aware color helpers */
function tc(varName) {
  return getComputedStyle(document.documentElement).getPropertyValue(varName).trim();
}
const TICK = tc('--chart-tick') || TICK;
const GRID = tc('--chart-grid') || GRID;
const TTBG = tc('--chart-tt-bg') || TTBG;
const TTTITLE = tc('--chart-tt-title') || TTTITLE;
const TTBODY = tc('--chart-tt-body') || TTBODY;

/* SHARPE CHART */
const sData = {
  labels:['Taxable-Only Harvest-Optimized Value★','Var δ (Larry)✗','Avantis Value Taxable+TLH','The Full Build/α★','Orig-D','Deep-Factor 13-Fund Dual-Manager✓','Orig-C','Roth-Forward Simple','Roth-Forward (Avantis/DFA)','Avantis/DFA Blend (TLH pair)','Intl-A','Var γ✗','Var ζ✓','Var ε−','Avantis Global Value 50/30/20 (no TLH)','Deep-Factor Global 50/30/20 (no TLH)','Intl-B','Avantis/DFA Blend (no TLH)','Var β✗','Orig-B','Avantis Value (no TLH)','AVGE','Merriman','Orig-E','Swedroe','DFAW','3-Fund','Ferri','VT','GoldBfly','TDFs','FFSFX'],
  data:  [0.151,       0.151,          0.138, 0.126,          0.122,  0.124,    0.124,  0.122,  0.121, 0.120, 0.119, 0.119,    0.117,  0.115,  0.112,      0.110,      0.102,  0.102,  0.101,   0.099, 0.096,  0.095, 0.094,   0.093,   0.088,   0.082, 0.052,    0.056,  0.044, -0.003,   0.001,  -0.055],
  colors:['#5a2400',   '#852020',      '#1a6a55','#7a3000',   '#4a2080','#28a07a','#2d8a6a','#a64200','#4a7838','#3b7030','#c15e20','#8a5010','#2d8a6a','#8a5010','#d57030','#e08040','#f09050','#5a6855','#852020','#8a8070','#706b80','#555048','#3b7030','#908078','#4a7838','#706b62','#888780','#9a8a7a','#b0aa9a','#b0a878','#9a7124','#852020']
};
new Chart(document.getElementById('sharpeChart'),{
  type:'bar',
  data:{labels:sData.labels,datasets:[{data:sData.data,backgroundColor:sData.colors,borderWidth:0,barThickness:11}]},
  options:{indexAxis:'y',responsive:true,maintainAspectRatio:false,
    plugins:{legend:{display:false},tooltip:{backgroundColor:TTBG,titleColor:TTTITLE,bodyColor:TTBODY,titleFont:{family:'JetBrains Mono',size:10},bodyFont:{family:'JetBrains Mono',size:10},callbacks:{label:ctx=>' Sharpe: '+ctx.raw.toFixed(3)}}},
    scales:{
      x:{grid:{color:GRID},border:{display:false},ticks:{color:TICK,font:{family:'JetBrains Mono',size:8}},min:-0.08,max:0.18},
      y:{grid:{display:false},border:{display:false},ticks:{color:TICK,font:{family:'JetBrains Mono',size:8}}}
    }
  }
});

/* SCATTER */
new Chart(document.getElementById('scatterChart'),{
  type:'scatter',
  data:{datasets:[
    {label:'Taxable-Only Harvest-Optimized Value★★',data:[{x:17.9,y:7.01}],backgroundColor:'#5a2400',pointRadius:11,pointStyle:'star'},
    {label:'The Full Build★/α',data:[{x:21.5,y:7.00}],backgroundColor:'#7a3000',pointRadius:11,pointStyle:'star'},
    {label:'Roth-Forward Simple',data:[{x:22.0,y:6.98}],backgroundColor:'#a64200',pointRadius:8,pointStyle:'rect'},
    {label:'Deep-Factor 13-Fund Dual-Manager✓',data:[{x:22.5,y:7.09}],backgroundColor:'#28a07a',pointRadius:8,pointStyle:'rectRounded'},
    {label:'Avantis Global Value 50/30/20 (no TLH)',data:[{x:17.9,y:6.31}],backgroundColor:'#c15e20',pointRadius:6,pointStyle:'triangle'},
    {label:'Deep-Factor Global 50/30/20 (no TLH)',data:[{x:21.5,y:6.65}],backgroundColor:'#d57030',pointRadius:6,pointStyle:'rect'},
    {label:'Var β✗',data:[{x:26,y:6.92}],backgroundColor:'#852020',pointRadius:7,pointStyle:'crossRot'},
    {label:'Var γ−',data:[{x:21,y:6.79}],backgroundColor:'#8a5010',pointRadius:6,pointStyle:'triangle'},
    {label:'Var δ✗',data:[{x:8,y:5.51}],backgroundColor:'#6a1f1f',pointRadius:7,pointStyle:'crossRot'},
    {label:'Var ε−',data:[{x:22,y:6.83}],backgroundColor:'#a85818',pointRadius:6,pointStyle:'triangle'},
    {label:'Var ζ✓',data:[{x:19.5,y:6.59}],backgroundColor:'#2d8a6a',pointRadius:7,pointStyle:'rect'},
    {label:'Avantis/DFA Blend (TLH pair)',data:[{x:20.5,y:6.74}],backgroundColor:'#1a6a55',pointRadius:7,pointStyle:'circle'},
    {label:'Roth-Forward (Avantis/DFA)',data:[{x:21.0,y:6.84}],backgroundColor:'#2d8a6a',pointRadius:7,pointStyle:'circle'},
    {label:'Avantis Value Taxable+TLH',data:[{x:16.9,y:6.64}],backgroundColor:'#4a2080',pointRadius:8,pointStyle:'triangle'},
    {label:'Intl-A',data:[{x:21.0,y:6.81}],backgroundColor:'#c15e20',pointRadius:6,pointStyle:'circle'},
    {label:'Orig-C',data:[{x:21.5,y:6.97}],backgroundColor:'#5a6855',pointRadius:6,pointStyle:'circle'},
    {label:'Orig-D',data:[{x:15.5,y:6.19}],backgroundColor:'#6a5080',pointRadius:5,pointStyle:'triangle'},
    {label:'Merriman',data:[{x:20.5,y:6.22}],backgroundColor:'#3b7030',pointRadius:6,pointStyle:'rect'},
    {label:'Swedroe',data:[{x:19.5,y:6.02}],backgroundColor:'#4a7838',pointRadius:6,pointStyle:'rect'},
    {label:'AVGE',data:[{x:17.5,y:5.97}],backgroundColor:'#555048',pointRadius:6,pointStyle:'rect'},
    {label:'DFAW',data:[{x:16.5,y:5.65}],backgroundColor:'#706b62',pointRadius:5,pointStyle:'rect'},
    {label:'3-Fund',data:[{x:14.5,y:5.06}],backgroundColor:'#888780',pointRadius:5,pointStyle:'rectRot'},
    {label:'VT',data:[{x:16.5,y:5.03}],backgroundColor:'#b0aa9a',pointRadius:5,pointStyle:'rectRot'},
    {label:'Ferri',data:[{x:13.5,y:5.05}],backgroundColor:'#9a8a7a',pointRadius:5,pointStyle:'rectRot'},
    {label:'GoldBfly',data:[{x:11.5,y:4.27}],backgroundColor:'#b0a878',pointRadius:5,pointStyle:'crossRot'},
    {label:'TDFs',data:[{x:15.5,y:4.32}],backgroundColor:'#9a7124',pointRadius:5,pointStyle:'crossRot'},
    {label:'FFSFX',data:[{x:15.5,y:3.45}],backgroundColor:'#852020',pointRadius:6,pointStyle:'crossRot'},
  ]},
  options:{responsive:true,maintainAspectRatio:false,
    plugins:{legend:{display:false},tooltip:{backgroundColor:TTBG,titleColor:TTTITLE,bodyColor:TTBODY,titleFont:{family:'JetBrains Mono',size:10},bodyFont:{family:'JetBrains Mono',size:10},callbacks:{label:ctx=>' '+ctx.dataset.label+': vol '+ctx.raw.x+'% → '+ctx.raw.y.toFixed(2)+'% net'}}},
    scales:{
      x:{title:{display:true,text:'Std dev / σ (%)',color:TICK,font:{family:'JetBrains Mono',size:9}},grid:{color:GRID},border:{display:false},ticks:{color:TICK,font:{family:'JetBrains Mono',size:9}},min:9,max:25},
      y:{title:{display:true,text:'Net return (%/yr)',color:TICK,font:{family:'JetBrains Mono',size:9}},grid:{color:GRID},border:{display:false},ticks:{color:TICK,font:{family:'JetBrains Mono',size:9}},min:2.5,max:8}
    }
  }
});

/* GROWTH */
const yrs=Array.from({length:41},(_,i)=>i);
const pv=(r,y)=>Math.round(50000*Math.pow(1+r,y));
new Chart(document.getElementById('growthChart'),{
  type:'line',
  data:{
    labels:yrs.map(y=>y%10===0?(y===0?'Start':'Year '+y):''),
    datasets:[
      {label:'Taxable-Only Harvest-Optimized Value (7.01%)',data:yrs.map(y=>pv(0.0701,y)),borderColor:'#5a2400',borderWidth:3.5,pointRadius:0,fill:false,tension:0.3},
      {label:'The Full Build ★ (7.00%)',data:yrs.map(y=>pv(0.0700,y)),borderColor:'#7a3000',borderWidth:3,pointRadius:0,fill:false,tension:0.3},
      {label:'Deep-Factor 13-Fund Dual-Manager (7.09% Roth standalone)',data:yrs.map(y=>pv(0.0709,y)),borderColor:'#28a07a',borderWidth:2.5,pointRadius:0,fill:false,tension:0.3,borderDash:[2,2]},
      {label:'Roth-Forward Simple (6.98%)',data:yrs.map(y=>pv(0.0698,y)),borderColor:'#a64200',borderWidth:2,pointRadius:0,fill:false,tension:0.3,borderDash:[5,3]},
      {label:'Var β (SCV conc, 6.92%)',data:yrs.map(y=>pv(0.0692,y)),borderColor:'#852020',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[2,4]},
      {label:'Roth-Forward (Avantis/DFA) (6.84%)',data:yrs.map(y=>pv(0.0684,y)),borderColor:'#5fa888',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3},
      {label:'Var ε (2-fund, 6.83%)',data:yrs.map(y=>pv(0.0683,y)),borderColor:'#a85818',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[2,4]},
      {label:'Intl-A (6.81%)',data:yrs.map(y=>pv(0.0681,y)),borderColor:'#c15e20',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[4,2]},
      {label:'Var γ (+QMOM, 6.79%)',data:yrs.map(y=>pv(0.0679,y)),borderColor:'#8a5010',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[2,4]},
      {label:'Avantis/DFA Blend (TLH pair) (6.74%)',data:yrs.map(y=>pv(0.0674,y)),borderColor:'#1a6a55',borderWidth:2,pointRadius:0,fill:false,tension:0.3},
      {label:'Avantis Value Taxable+TLH (6.64%)',data:yrs.map(y=>pv(0.0664,y)),borderColor:'#4a2080',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3},
      {label:'Var ζ (PWL 5-fund, 6.59%)',data:yrs.map(y=>pv(0.0659,y)),borderColor:'#2d8a6a',borderWidth:2,pointRadius:0,fill:false,tension:0.3,borderDash:[6,2]},
      {label:'Avantis Global Value 50/30/20 (no TLH) (6.31%)',data:yrs.map(y=>pv(0.0631,y)),borderColor:'#d57030',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[6,3]},
      {label:'Merriman (6.22%)',data:yrs.map(y=>pv(0.0622,y)),borderColor:'#2a6020',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3},
      {label:'AVGE (5.97%)',data:yrs.map(y=>pv(0.0597,y)),borderColor:'#555048',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3},
      {label:'Var δ (Larry, 5.51%)',data:yrs.map(y=>pv(0.0551,y)),borderColor:'#6a1f1f',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[1,3]},
      {label:'3-Fund (5.06%)',data:yrs.map(y=>pv(0.0506,y)),borderColor:'#b0aa9a',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3},
      {label:'TDFs (4.32%)',data:yrs.map(y=>pv(0.0432,y)),borderColor:'#9a7124',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[8,4]},
      {label:'FFSFX (3.45%)',data:yrs.map(y=>pv(0.0345,y)),borderColor:'#852020',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[2,3]},
      {label:'Orig-C (6.97%)',data:yrs.map(y=>pv(0.0697,y)),borderColor:'#5a6855',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[3,3]},
      {label:'Deep-Factor Global 50/30/20 (no TLH) (6.65%)',data:yrs.map(y=>pv(0.0665,y)),borderColor:'#e08040',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[6,2]},
      {label:'Avantis Value (no TLH) (5.94%)',data:yrs.map(y=>pv(0.0594,y)),borderColor:'#6a5080',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[3,3]},
      {label:'DFAW (5.65%)',data:yrs.map(y=>pv(0.0565,y)),borderColor:'#706b62',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3},
      {label:'Orig-D (6.19%)',data:yrs.map(y=>pv(0.0619,y)),borderColor:'#8a7080',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[4,3]},
      {label:'Orig-E (5.49%)',data:yrs.map(y=>pv(0.0549,y)),borderColor:'#a89080',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[1,4]},
      {label:'Swedroe 5-Fund (6.02%)',data:yrs.map(y=>pv(0.0602,y)),borderColor:'#4a7838',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3},
      {label:'Ferri Core-4 (5.05%)',data:yrs.map(y=>pv(0.0505,y)),borderColor:'#9a8a7a',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3},
      {label:'Golden Butterfly (4.27%)',data:yrs.map(y=>pv(0.0427,y)),borderColor:'#b0a878',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[3,3]},
      {label:'VT (5.03%)',data:yrs.map(y=>pv(0.0503,y)),borderColor:'#b0aa9a',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[2,2]},
      {label:'401k-A Clean Factor (5.91%)',data:yrs.map(y=>pv(0.0591,y)),borderColor:'#3878cc',borderWidth:1.8,pointRadius:0,fill:false,tension:0.3,borderDash:[3,2]},
      {label:'401k-B Mini intl-tilt Roth sleeve (5.94%)',data:yrs.map(y=>pv(0.0594,y)),borderColor:'#5fa0e0',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[5,2]},
      {label:'401k-C Pure 3-Fund (5.61%)',data:yrs.map(y=>pv(0.0561,y)),borderColor:'#90b8d8',borderWidth:1.5,pointRadius:0,fill:false,tension:0.3,borderDash:[1,3]},

    ]
  },
  options:{responsive:true,maintainAspectRatio:false,
    plugins:{legend:{display:true,position:'bottom',align:'start',labels:{color:TICK,font:{size:9,family:"'JetBrains Mono'"},padding:7,boxWidth:30,boxHeight:0,generateLabels:function(chart){var ds=chart.data.datasets;return ds.map(function(d,i){return {text:d.label,fillStyle:'rgba(0,0,0,0)',strokeStyle:d.borderColor,lineWidth:d.borderWidth||2,lineDash:d.borderDash||[],hidden:!chart.isDatasetVisible(i),datasetIndex:i};}).filter(function(item){return !item.hidden;});}}},tooltip:{backgroundColor:TTBG,titleColor:TTTITLE,bodyColor:TTBODY,titleFont:{family:'JetBrains Mono',size:10},bodyFont:{family:'JetBrains Mono',size:10},callbacks:{label:function(ctx){var v=ctx.raw;return ' '+ctx.dataset.label.split('(')[0].trim()+': '+(v>=1000000?'$'+(v/1e6).toFixed(2)+'M':'$'+(v/1000).toFixed(0)+'K');}}}},
    scales:{
      x:{grid:{display:false},border:{color:'rgba(18,17,14,0.2)'},ticks:{color:TICK,font:{family:'JetBrains Mono',size:10},maxRotation:0}},
      y:{grid:{color:GRID},border:{display:false},ticks:{color:TICK,font:{family:'JetBrains Mono',size:10},padding:6,callback:v=>v>=1000000?'$'+(v/1e6).toFixed(1)+'M':'$'+(v/1000).toFixed(0)+'K'}}
    }
  }
});

/* ── §2d category filter (v7.1) ── */
(function() {
  const s12groups = {
    primary:  [0,1,2,3],
    intl_v2:  [12,20],
    intl_v1:  [7],
    opt:      [5,9,10,21],
    orig:     [19,23,24],
    variant:  [4,6,8,11,15],
    compare:  [13,16,25,26,27,28],
    single:   [14,22],
    tdf:      [17,18],
    k401:     [29,30,31],
  };
  const activeS12 = new Set(['primary']);
  function applyS12() {
    const gc = Chart.getChart('growthChart');
    if (!gc) return;
    const visibleIndices = new Set();
    activeS12.forEach(cat => {
      if (s12groups[cat]) s12groups[cat].forEach(i => visibleIndices.add(i));
    });
    gc.data.datasets.forEach((_, i) => gc.setDatasetVisibility(i, visibleIndices.has(i)));
    gc.update();
  }
  document.querySelectorAll('.s12btn').forEach(btn => {
    btn.addEventListener('click', function() {
      const cat = this.dataset.cat;
      if (cat === '_all') {
        activeS12.clear();
        Object.keys(s12groups).forEach(c => activeS12.add(c));
      } else if (cat === '_none') {
        activeS12.clear();
      } else {
        if (activeS12.has(cat)) activeS12.delete(cat);
        else activeS12.add(cat);
      }
      document.querySelectorAll('.s12btn').forEach(b => {
        const bc = b.dataset.cat;
        if (bc === '_all' || bc === '_none') return;
        b.classList.toggle('active', activeS12.has(bc));
      });
      applyS12();
    });
  });
  // Initialize — only primary visible by default
  setTimeout(applyS12, 100);
})();



/* ── HISTORICAL PERFORMANCE CHART ── */
(function() {
  if (typeof Chart === 'undefined') return;
  const canvas = document.getElementById('histChart');
  if (!canvas) return;

  const labels = [
    'Roth-Forward Simple (intl-tilt Roth sleeve)', 'Taxable-Only Harvest-Optimized Value', 'Roth-Forward (Avantis/DFA)', 'Avantis Value Taxable+TLH', 'Orig-C', 'Orig-D',
    'Var β', 'Var γ', 'Var δ', 'Var ε', 'Var ζ',
    'Merriman', 'Swedroe', 'Bogleheads', 'Ferri', 'GoldBfly', 'VT',
    'AVGE', 'DFAW', 'Idx TDFs', 'FFSFX'
  ];
  const historical = [8.45, 8.16, 8.87, 8.76, 8.83, 8.70, 9.71, 8.86, 5.99, 9.25, 8.59,
    8.41, 9.12, 8.33, 7.81, 7.17, 8.59, 8.78, 8.59, 8.20, 7.09];
  const cma = [6.98, 6.52, 6.84, 6.06, 6.97, 5.49, 6.92, 6.79, 5.51, 6.83, 6.59,
    6.22, 6.02, 5.06, 5.05, 4.27, 5.03, 5.97, 5.65, 4.32, 3.45];

  new Chart(canvas, {
    type: 'bar',
    data: {
      labels,
      datasets: [
        { label: '30-yr historical net CAGR', data: historical, backgroundColor: '#7a3000', borderColor: '#7a3000', borderWidth: 1 },
        { label: 'Forward CMA forecast (Sec. 12)', data: cma, backgroundColor: '#1a6a55' + '90', borderColor: '#1a6a55', borderWidth: 1 },
      ]
    },
    options: {
      responsive: true, maintainAspectRatio: false,
      interaction: { mode: 'index', intersect: false },
      plugins: {
        legend: { position: 'bottom', labels: { color: TICK, font: { size: 10, family: "'JetBrains Mono'" }, padding: 10, boxWidth: 16 } },
        tooltip: {
          backgroundColor: TTBG, titleColor: TTTITLE, bodyColor: TTBODY,
          callbacks: { label: (ctx) => ctx.dataset.label + ': ' + ctx.parsed.y.toFixed(2) + '%' }
        }
      },
      scales: {
        x: { ticks: { color: TICK, font: { size: 8.5, family: "'JetBrains Mono'" }, maxRotation: 60, minRotation: 45 }, grid: { display: false } },
        y: { title: { display: true, text: 'Net CAGR (%)', color: TICK, font: { size: 10, family: "'JetBrains Mono'" } }, ticks: { color: TICK, font: { size: 9, family: "'JetBrains Mono'" }, callback: (v) => v + '%' }, grid: { color: GRID } }
      }
    }
  });
})();

</script>
<script>
/* ============================================================
   RETIREMENT CALCULATOR ENGINE
   Year-by-year deterministic projection with multi-account allocation,
   stepwise income, eligibility checks, real-dollar drawdown.
   ============================================================ */
(function(){
  'use strict';

  // ============== 2026 IRS Reference Values ==============
  const IRS_2026 = {
    iraLimit: 7500,
    iraCatchup50: 1000,
    iraCatchup60: 11250 - 7500, // SECURE 2.0: ages 60-63 enhanced catchup
    k401Limit: 24500,
    k401Catchup50: 7500,
    k401Catchup60: 11250 - 7500, // SECURE 2.0 enhanced 60-63
    k401TotalLimit: 72000, // 415(c)
    hsaSelf: 4400,
    hsaFamily: 8750,
    hsaCatchup55: 1000,
    stdDeducMFJ: 32200,
    stdDeducSingle: 16100,
    rothPhaseStartMFJ: 246000,
    rothPhaseEndMFJ: 256000,
    rothPhaseStartSingle: 156000,
    rothPhaseEndSingle: 171000,
    fedBracketsMFJ: [ // 2026 (taxable income, marginal rate)
      [0, 0.10], [23850, 0.12], [96950, 0.22], [206700, 0.24],
      [394600, 0.32], [501050, 0.35], [751600, 0.37]
    ],
    fedBracketsSingle: [
      [0, 0.10], [11925, 0.12], [48475, 0.22], [103350, 0.24],
      [197300, 0.32], [250525, 0.35], [626350, 0.37]
    ],
    maOrdinary: 0.05,
    maSTCG: 0.085
  };

  // Default income steps (matches user's modeled trajectory)
  const DEFAULT_STEPS = [
    { age: 23, salary: 105000, bonusPct: 6,  note: 'C2' },
    { age: 24, salary: 125000, bonusPct: 12, note: 'SC1' },
    { age: 25, salary: 155000, bonusPct: 12, note: 'SC2' },
    { age: 26, salary: 170000, bonusPct: 16, note: 'M1' },
    { age: 27, salary: 180000, bonusPct: 16, note: 'M2' },
    { age: 28, salary: 190000, bonusPct: 20, note: 'SM1' },
    { age: 29, salary: 210000, bonusPct: 20, note: 'SM2' },
    { age: 30, salary: 215000, bonusPct: 24, note: 'D1' },
    { age: 31, salary: 230000, bonusPct: 24, note: 'D2' },
    { age: 32, salary: 240000, bonusPct: 24, note: 'SD1' },
    { age: 33, salary: 275000, bonusPct: 24, note: 'SD2' },
    { age: 34, salary: 300000, bonusPct: 24, note: 'P' }
  ];

  const DEFAULT_RATES = [
    { ageFrom: 23, ageTo: 30, savingsPct: 15, useHSA: 1, note: '' },
    { ageFrom: 30, ageTo: 40, savingsPct: 25, useHSA: 1, note: '' },
    { ageFrom: 40, ageTo: 65, savingsPct: 25, useHSA: 0, note: '' }
  ];

  // Non-retirement (direct-to-taxable) savings bands. Default: 10% in early career.
  const DEFAULT_TAX_RATES = [
    { ageFrom: 23, ageTo: 30, savingsPct: 10, note: '' }
  ];

  // FUND DATABASE — pulled from analysis (§1b, 6c, 11, 12)
  // Net returns include: gross asset-class return − ER − applicable fees + TLH alpha (where Wealthfront TLH used)
  // Returns are nominal, before drawdown tax. Annotations describe the strategy and section reference.
  // tlhIncluded: true → fund's net return ALREADY bakes in TLH alpha (e.g., Wealthfront-paired strategies).
  //              Setting "Additional TLH alpha" on top of these would double-count.
  // tlhIncluded: false → no TLH baked in. If user has direct-indexing TLH service (Wealthfront, Frec, etc.),
  //              they can apply additional alpha separately.
  const FUNDS = {
    // ===== Recommended (Sections 6, 4c) =====
    'IntlAv2':  { ret: 7.00, sigma: 21.5, name: '★ The Full Build — Roth + Taxable w/ Harvesting', cat: 'recommended', tlhIncluded: true },
    'IntlDv2':  { ret: 7.01, sigma: 17.9, name: '★ Taxable-Only — Harvest-Optimized Value',        cat: 'recommended', tlhIncluded: true },
    'IntlC':    { ret: 6.98, sigma: 22.0, name: '★ Roth-Forward Simple — 11-Fund Deep Factor',     cat: 'recommended', tlhIncluded: false },
    // ===== Optimized / alternative builds =====
    'IntlP3':   { ret: 7.09, sigma: 22.5, name: 'Deep-Factor Global — 13-Fund Dual-Manager',       cat: 'optimized',   tlhIncluded: false },
    'OptA':     { ret: 6.81, sigma: 20.5, name: 'Avantis/DFA Blend 64/28/8 — TLH pair',            cat: 'optimized',   tlhIncluded: true },
    'OptD':     { ret: 6.64, sigma: 16.9, name: 'Avantis Value 64/28/8 — Taxable+TLH',             cat: 'optimized',   tlhIncluded: true },
    'OptB':     { ret: 6.38, sigma: 20.0, name: 'Avantis/DFA Blend 64/28/8 — no TLH',              cat: 'optimized',   tlhIncluded: false },
    'OptE':     { ret: 5.92, sigma: 16.9, name: 'Avantis Value 64/28/8 — no TLH',                  cat: 'optimized',   tlhIncluded: false },
    'IntlEv2':  { ret: 6.31, sigma: 17.9, name: 'Avantis Global Value 50/30/20 — no TLH',          cat: 'optimized',   tlhIncluded: false },
    'IntlBv2':  { ret: 6.65, sigma: 21.0, name: 'Deep-Factor Global 50/30/20 — no TLH',            cat: 'optimized',   tlhIncluded: false },
    // ===== Variants (§1bc) =====
    'VarBeta':  { ret: 6.92, sigma: 26.0, name: 'Concentrated Small-Value (rejected — σ too high)', cat: 'variant',    tlhIncluded: false },
    'VarEps':   { ret: 6.83, sigma: 22.0, name: 'Two-Fund Deep Value (US value + intl small)',     cat: 'variant',     tlhIncluded: false },
    'VarGamma': { ret: 6.79, sigma: 21.0, name: 'Deep-Factor + Momentum overlay',                  cat: 'variant',     tlhIncluded: false },
    'VarZeta':  { ret: 6.59, sigma: 19.5, name: 'Avantis-Only Factor (PWL-style 5-fund)',          cat: 'variant',     tlhIncluded: false },
    'VarDelta': { ret: 5.51, sigma:  8.0, name: 'Larry Portfolio 30/70 (rejected — wrong horizon)', cat: 'variant',    tlhIncluded: false },
    // ===== Multi-ETF popular portfolios (§1bb) =====
    'Merriman': { ret: 6.22, sigma: 20.5, name: 'Merriman Ultimate 10-fund',                       cat: 'multi-etf',   tlhIncluded: false },
    'Swedroe':  { ret: 6.02, sigma: 19.5, name: 'Swedroe 5-Fund Factor',                           cat: 'multi-etf',   tlhIncluded: false },
    'BogH3':    { ret: 5.06, sigma: 14.5, name: 'Bogleheads 3-Fund (VTI+VXUS+BND)',                cat: 'multi-etf',   tlhIncluded: false },
    'Ferri4':   { ret: 5.05, sigma: 13.5, name: 'Ferri Core-4 (VTI+VXUS+VNQ+BND)',                 cat: 'multi-etf',   tlhIncluded: false },
    'GoldButterfly': { ret: 4.27, sigma: 11.5, name: 'Golden Butterfly (40% equity)',              cat: 'multi-etf',   tlhIncluded: false },
    // ===== Single-fund equity =====
    'AVGE':     { ret: 5.97, sigma: 17.5, name: 'AVGE — Avantis All Equity (single fund)',         cat: 'single-fund', tlhIncluded: false },
    'DFAW':     { ret: 5.65, sigma: 16.5, name: 'DFAW — DFA World Equity (single fund)',           cat: 'single-fund', tlhIncluded: false },
    'VT':       { ret: 5.03, sigma: 16.5, name: 'VT — Vanguard Total World (single fund)',         cat: 'single-fund', tlhIncluded: false },
    // ===== 401k mutual-fund-only portfolios (§3ag) =====
    'K401A':    { ret: 5.91, sigma: 17.5, name: '401k · Clean Factor ★ (Fidelity+DFSTX)',          cat: '401k',        tlhIncluded: false },
    'K401B':    { ret: 5.94, sigma: 17.8, name: '401k · Mini Deep-Factor (active)',                cat: '401k',        tlhIncluded: false },
    'K401C':    { ret: 5.61, sigma: 16.5, name: '401k · Pure 3-Fund (Fidelity index)',             cat: '401k',        tlhIncluded: false },
    // ===== Target date funds =====
    'TDFidx':   { ret: 4.32, sigma: 15.5, name: 'Index TDF (VTTSX/VLXVX/FFLEX/FFIJX)',             cat: 'tdf',         tlhIncluded: false },
    'FFSFX':    { ret: 3.45, sigma: 15.5, name: 'FFSFX — Fidelity active 2065',                    cat: 'tdf',         tlhIncluded: false },
    // ===== Drawdown / glide-path supporting =====
    'BND':      { ret: 3.50, sigma:  5.0, name: 'BND/AGG — bonds (drawdown phase)',                cat: 'bond',        tlhIncluded: false }
  };

  // Default account mapping (priority = lower fills first)
  // Defaults match the recommendation summary recommended architecture:
  //   HSA → AVGE (single-fund simplicity for non-Roth tax-advantaged)
  //   401k → 401k-A Clean Factor (best within Fidelity menu, §3ag)
  //   Roth IRA → Deep-Factor 13-Fund Dual-Manager (Roth-only deepest tilt, no Wealthfront concerns)
  //   Spousal IRA → Deep-Factor 13-Fund Dual-Manager (mirror primary)
  //   Mega-Backdoor → 401k-A (in-plan Roth conversion uses same menu)
  //   Taxable → Taxable-Only Harvest-Optimized Value (best standalone taxable with Wealthfront TLH)
  const DEFAULT_ACCTS = [
    { id: 'hsa',        priority: 1, name: 'HSA',                         fundKey: 'AVGE',   mode: 'max',      capOverride: '' },
    { id: 'k401-match', priority: 2, name: 'Roth 401k (to match)',        fundKey: 'K401A',  mode: 'to-match', capOverride: '' },
    { id: 'rira',       priority: 3, name: 'Roth IRA',                    fundKey: 'IntlC',  mode: 'max',      capOverride: '' },
    { id: 'sira',       priority: 4, name: 'Spousal IRA',                 fundKey: 'IntlC',  mode: 'max',      capOverride: '' },
    { id: 'k401-rest',  priority: 5, name: 'Roth 401k (remainder)',       fundKey: 'K401A',  mode: 'to-limit', capOverride: '' },
    { id: 'megabd',     priority: 6, name: 'Mega-Backdoor (after-tax 401k)', fundKey: 'K401A', mode: 'to-415c', capOverride: '' },
    { id: 'taxable',    priority: 7, name: 'Taxable (Wealthfront)',       fundKey: 'IntlDv2', mode: 'overflow', capOverride: '' }
  ];

  // ============== Element refs ==============
  const $ = id => document.getElementById(id);

  // ============== Step table builder ==============
  let stepRows = [...DEFAULT_STEPS];
  let rateRows = [...DEFAULT_RATES];
  let taxRateRows = [...DEFAULT_TAX_RATES];
  let acctRows = JSON.parse(JSON.stringify(DEFAULT_ACCTS));

  function renderStepTable(){
    const tbody = $('rc-step-tbody');
    tbody.innerHTML = '';
    stepRows.forEach((row, i) => {
      const tr = document.createElement('tr');
      tr.innerHTML = `
        <td class="rc-step-num">${i+1}</td>
        <td><input type="number" data-i="${i}" data-f="age" value="${row.age}" min="18" max="80" step="1"></td>
        <td><input type="number" data-i="${i}" data-f="salary" value="${row.salary}" min="0" step="1000"></td>
        <td><input type="number" data-i="${i}" data-f="bonusPct" value="${row.bonusPct}" min="0" max="200" step="0.5"></td>
        <td><input type="text"   data-i="${i}" data-f="note" value="${row.note||''}"></td>
        <td><button class="rc-btn small danger" data-del="${i}">×</button></td>`;
      tbody.appendChild(tr);
    });
    tbody.querySelectorAll('input').forEach(inp => {
      inp.addEventListener('change', e => {
        const i = +e.target.dataset.i;
        const f = e.target.dataset.f;
        stepRows[i][f] = (f === 'note') ? e.target.value : +e.target.value;
      });
    });
    tbody.querySelectorAll('button[data-del]').forEach(btn => {
      btn.addEventListener('click', e => {
        const i = +e.target.dataset.del;
        stepRows.splice(i, 1);
        renderStepTable();
      });
    });
  }

  function renderRateTable(){
    const tbody = $('rc-rate-tbody');
    tbody.innerHTML = '';
    rateRows.forEach((row, i) => {
      const tr = document.createElement('tr');
      tr.innerHTML = `
        <td class="rc-step-num">${i+1}</td>
        <td><input type="number" data-i="${i}" data-f="ageFrom" value="${row.ageFrom}" min="18" max="80"></td>
        <td><input type="number" data-i="${i}" data-f="ageTo"   value="${row.ageTo}" min="18" max="85"></td>
        <td><input type="number" data-i="${i}" data-f="savingsPct" value="${row.savingsPct}" min="0" max="100" step="0.5"></td>
        <td><input type="checkbox" data-i="${i}" data-f="useHSA" ${row.useHSA?'checked':''}></td>
        <td><input type="text"   data-i="${i}" data-f="note" value="${row.note||''}"></td>
        <td><button class="rc-btn small danger" data-del="${i}">×</button></td>`;
      tbody.appendChild(tr);
    });
    tbody.querySelectorAll('input').forEach(inp => {
      inp.addEventListener('change', e => {
        const i = +e.target.dataset.i;
        const f = e.target.dataset.f;
        if (f === 'useHSA') rateRows[i][f] = e.target.checked ? 1 : 0;
        else if (f === 'note') rateRows[i][f] = e.target.value;
        else rateRows[i][f] = +e.target.value;
      });
    });
    tbody.querySelectorAll('button[data-del]').forEach(btn => {
      btn.addEventListener('click', e => {
        const i = +e.target.dataset.del;
        rateRows.splice(i, 1);
        renderRateTable();
      });
    });
  }

  function renderTaxRateTable(){
    const tbody = $('rc-tax-rate-tbody');
    if (!tbody) return;
    tbody.innerHTML = '';
    taxRateRows.forEach((row, i) => {
      const tr = document.createElement('tr');
      tr.innerHTML = `
        <td class="rc-step-num">${i+1}</td>
        <td><input type="number" data-i="${i}" data-f="ageFrom" value="${row.ageFrom}" min="18" max="80"></td>
        <td><input type="number" data-i="${i}" data-f="ageTo"   value="${row.ageTo}" min="18" max="85"></td>
        <td><input type="number" data-i="${i}" data-f="savingsPct" value="${row.savingsPct}" min="0" max="100" step="0.5"></td>
        <td><input type="text"   data-i="${i}" data-f="note" value="${row.note||''}"></td>
        <td><button class="rc-btn small danger" data-del="${i}">×</button></td>`;
      tbody.appendChild(tr);
    });
    tbody.querySelectorAll('input').forEach(inp => {
      inp.addEventListener('change', e => {
        const i = +e.target.dataset.i;
        const f = e.target.dataset.f;
        if (f === 'note') taxRateRows[i][f] = e.target.value;
        else taxRateRows[i][f] = +e.target.value;
      });
    });
    tbody.querySelectorAll('button[data-del]').forEach(btn => {
      btn.addEventListener('click', e => {
        const i = +e.target.dataset.del;
        taxRateRows.splice(i, 1);
        renderTaxRateTable();
      });
    });
  }

  function renderAcctTable(){
    const tbody = $('rc-acct-tbody');
    tbody.innerHTML = '';
    // Group funds by category for usability
    const catLabels = {
      'recommended': '★ Recommended',
      'optimized':   'Optimized Roth/Taxable sleeves',
      'variant':     'Variants α–ζ',
      'multi-etf':   'Multi-ETF Popular',
      'single-fund': 'Single-Fund Equity',
      '401k':        '401k Mutual-Fund Only',
      'tdf':         'Target Date Funds',
      'bond':        'Bonds (drawdown)'
    };
    const fundsByCat = {};
    Object.keys(FUNDS).forEach(k => {
      const c = FUNDS[k].cat;
      if (!fundsByCat[c]) fundsByCat[c] = [];
      fundsByCat[c].push(k);
    });
    let fundOpts = '';
    Object.keys(catLabels).forEach(cat => {
      if (!fundsByCat[cat]) return;
      fundOpts += `<optgroup label="${catLabels[cat]}">`;
      fundsByCat[cat].forEach(k => {
        fundOpts += `<option value="${k}">${FUNDS[k].name} — ${FUNDS[k].ret.toFixed(2)}%</option>`;
      });
      fundOpts += `</optgroup>`;
    });
    const modeOpts = `
      <option value="max">Max limit</option>
      <option value="to-match">To employer match</option>
      <option value="to-limit">To 401k limit</option>
      <option value="to-415c">To 415(c) total limit</option>
      <option value="overflow">Receive overflow</option>
      <option value="off">Disabled</option>`;
    acctRows.forEach((row, i) => {
      const tr = document.createElement('tr');
      tr.innerHTML = `
        <td class="rc-step-num"><input type="number" data-i="${i}" data-f="priority" value="${row.priority}" min="1" max="20" style="width:50px"></td>
        <td class="rc-acct-col">${row.name}</td>
        <td><select data-i="${i}" data-f="fundKey">${fundOpts}</select></td>
        <td><select data-i="${i}" data-f="mode">${modeOpts}</select></td>
        <td class="rc-pct-col"><input type="text" data-i="${i}" data-f="capOverride" value="${row.capOverride||''}" placeholder="auto"></td>`;
      tbody.appendChild(tr);
      tr.querySelector(`select[data-f="fundKey"]`).value = row.fundKey;
      tr.querySelector(`select[data-f="mode"]`).value = row.mode;
    });
    tbody.querySelectorAll('input, select').forEach(el => {
      el.addEventListener('change', e => {
        const i = +e.target.dataset.i;
        const f = e.target.dataset.f;
        acctRows[i][f] = (f === 'priority') ? +e.target.value : e.target.value;
      });
    });
  }

  // ============== Step add/reset ==============
  $('rc-step-add').addEventListener('click', () => {
    if (stepRows.length >= 12) { alert('Max 12 steps'); return; }
    const last = stepRows[stepRows.length-1];
    stepRows.push({
      age: last.age + 3,
      salary: Math.round(last.salary * 1.15),
      bonusPct: last.bonusPct,
      note: ''
    });
    renderStepTable();
  });
  $('rc-step-reset').addEventListener('click', () => {
    stepRows = JSON.parse(JSON.stringify(DEFAULT_STEPS));
    renderStepTable();
  });
  $('rc-rate-add').addEventListener('click', () => {
    const last = rateRows[rateRows.length-1];
    rateRows.push({
      ageFrom: last.ageTo,
      ageTo: last.ageTo + 5,
      savingsPct: last.savingsPct,
      useHSA: last.useHSA,
      note: ''
    });
    renderRateTable();
  });
  $('rc-rate-reset').addEventListener('click', () => {
    rateRows = JSON.parse(JSON.stringify(DEFAULT_RATES));
    renderRateTable();
  });
  $('rc-tax-rate-add').addEventListener('click', () => {
    const last = taxRateRows[taxRateRows.length-1];
    taxRateRows.push({
      ageFrom: last.ageTo,
      ageTo: last.ageTo + 5,
      savingsPct: last.savingsPct,
      note: ''
    });
    renderTaxRateTable();
  });
  $('rc-tax-rate-reset').addEventListener('click', () => {
    taxRateRows = JSON.parse(JSON.stringify(DEFAULT_TAX_RATES));
    renderTaxRateTable();
  });

  // ============== Helper: salary at given age ==============
  function salaryAt(age, steps, wageGrowth){
    // Sort steps by age
    const sorted = [...steps].sort((a,b) => a.age - b.age);
    if (age < sorted[0].age) return { salary: sorted[0].salary, bonusPct: sorted[0].bonusPct };
    let activeIdx = 0;
    for (let i = 1; i < sorted.length; i++) {
      if (age >= sorted[i].age) activeIdx = i;
      else break;
    }
    const active = sorted[activeIdx];
    const isLastStep = activeIdx === sorted.length - 1;
    // Wage growth ONLY applies after the final step (between steps, salary is held flat per user instruction)
    const yearsAfterLast = isLastStep ? (age - active.age) : 0;
    const grownSalary = active.salary * Math.pow(1 + wageGrowth, yearsAfterLast);
    return { salary: grownSalary, bonusPct: active.bonusPct };
  }

  function savingsRateAt(age, rates){
    for (const r of rates) {
      if (age >= r.ageFrom && age < r.ageTo) return r;
    }
    // Beyond last band — use last band's rate
    return rates[rates.length-1];
  }

  // ============== Federal tax calc (rough, taxable income → fed tax) ==============
  function fedTax(taxable, brackets){
    if (taxable <= 0) return 0;
    let tax = 0;
    for (let i = 0; i < brackets.length; i++) {
      const [thr, rate] = brackets[i];
      const next = (i+1 < brackets.length) ? brackets[i+1][0] : Infinity;
      if (taxable > thr) {
        const taxedInThisBracket = Math.min(taxable, next) - thr;
        tax += taxedInThisBracket * rate;
      } else break;
    }
    return tax;
  }

  function fedMarginalRate(taxable, brackets){
    // Returns the marginal rate at this taxable income level
    if (taxable <= 0) return brackets[0][1];
    let rate = brackets[0][1];
    for (let i = 0; i < brackets.length; i++) {
      if (taxable >= brackets[i][0]) rate = brackets[i][1];
      else break;
    }
    return rate;
  }

  function maTax(income){ return Math.max(0, income) * IRS_2026.maOrdinary; }

  // ============== Roth phaseout fraction ==============
  function rothEligibleFrac(magi, filing){
    let s, e;
    if (filing === 'MFJ') { s = IRS_2026.rothPhaseStartMFJ; e = IRS_2026.rothPhaseEndMFJ; }
    else { s = IRS_2026.rothPhaseStartSingle; e = IRS_2026.rothPhaseEndSingle; }
    if (magi <= s) return 1;
    if (magi >= e) return 0;
    return 1 - (magi - s) / (e - s);
  }

  // ============== Limit projection ==============
  function projectLimit(base, cagr, yearsForward, roundTo){
    const grown = base * Math.pow(1 + cagr, yearsForward);
    return Math.round(grown / roundTo) * roundTo;
  }

  // ============== Main simulation ==============
  // simulate(returnShocks?) — if provided, returnShocks[year] is multiplied onto each fund's
  // annual return for stochastic Monte Carlo simulation. Without it, behaves deterministically.
  function simulate(returnShocks){
    // Read inputs
    const ageNow = +$('rc-age-now').value;
    const ageRetire = +$('rc-age-retire').value;
    let ageStopContrib = +$('rc-age-stop-contrib').value;
    // Clamp: can't contribute past retirement
    if (ageStopContrib > ageRetire) ageStopContrib = ageRetire;
    if (ageStopContrib < ageNow) ageStopContrib = ageNow;
    const ageEnd = +$('rc-age-end').value;
    const inflation = +$('rc-inflation').value / 100;
    const wageGrowth = +$('rc-wage-growth').value / 100;
    const iraCagr = +$('rc-ira-cagr').value / 100;
    const k401Cagr = +$('rc-401k-cagr').value / 100;
    const hsaCagr = +$('rc-hsa-cagr').value / 100;
    const stdCagr = +$('rc-stddeduc-cagr').value / 100;
    const filing = $('rc-filing').value;
    const useSpousal = $('rc-spousal').value === '1';
    const matchPct = +$('rc-match-pct').value / 100;
    const matchCap = +$('rc-match-cap').value / 100;
    const megabdAvail = $('rc-megabd').value === '1';
    const k401Type = $('rc-401k-type').value;
    const drawReal = +$('rc-draw-real').value;
    const drawDecline = +$('rc-draw-decline').value / 100;
    const drawOrder = $('rc-draw-order').value;
    const drawTaxMethod = $('rc-draw-tax-method').value; // 'brackets' | 'flat'
    const drawTax = +$('rc-draw-tax').value / 100;

    // Pull employer match settings
    const matchType = $('rc-match-type').value; // 'pretax' | 'roth' | 'aftertax'

    // TLH alpha applied to Taxable bucket (additive on top of fund's net return)
    // Toggle is a checkbox; when on, apply 0.70%/yr (Khang et al. 2023 40-year blended estimate)
    const taxableTlhOn = $('rc-taxable-tlh-on').checked;
    const taxableTlhAlpha = taxableTlhOn ? 0.0070 : 0;

    // Fund returns are now read directly from the FUNDS database (sourced from analysis)
    // No editable inputs — they reflect §1b canonical values

    // Sort accounts by priority and filter active ones
    const accts = [...acctRows].filter(a => a.mode !== 'off').sort((a,b) => a.priority - b.priority);

    // Read starting balances from inputs (default 0 if not entered)
    const startBal = {
      'hsa':            +($('rc-bal-hsa').value || 0),
      'rira':           +($('rc-bal-rira').value || 0),
      'sira':           +($('rc-bal-sira').value || 0),
      'k401-match':     +($('rc-bal-401k-roth').value || 0),    // Roth 401k bucket
      'k401-rest-trad': +($('rc-bal-401k-trad').value || 0),    // Pre-tax 401k bucket
      'megabd':         +($('rc-bal-megabd').value || 0),
      'taxable':        +($('rc-bal-taxable').value || 0)
    };
    // Cost basis for taxable brokerage (used for LTCG calculation)
    // If user leaves it blank/0 but has a market value, default to 50% of market (rough assumption)
    const taxableBasisInput = +($('rc-bal-taxable-basis').value || 0);
    const taxableBasisRatio = startBal['taxable'] > 0
      ? (taxableBasisInput > 0 ? Math.min(1, taxableBasisInput / startBal['taxable']) : 0.5)
      : 0.5;
    // Track the cost basis as a dollar amount that grows only by new contributions (not by gains)
    let taxableBasis = taxableBasisInput > 0 ? taxableBasisInput : startBal['taxable'] * 0.5;

    // Track balances by account id
    const balances = {};
    accts.forEach(a => balances[a.id] = startBal[a.id] || 0);
    // Ensure all known buckets exist
    Object.keys(startBal).forEach(id => {
      if (!balances.hasOwnProperty(id)) balances[id] = startBal[id];
    });
    balances['taxable'] = balances['taxable'] || 0;

    // Year-by-year
    const yearLog = [];
    const totalYears = ageEnd - ageNow + 1;

    for (let y = 0; y < totalYears; y++) {
      const age = ageNow + y;
      const calYear = 2026 + y; // assume sim starts 2026
      const isRetired = age >= ageRetire;
      // "Contributing" means actively saving from employment income.
      // After ageStopContrib (e.g., FIRE'd at 55) but before ageRetire (drawdown begins at 65)
      // is a "coast" period: no new contributions, no withdrawals, just compound growth.
      const isContributing = age < ageStopContrib;

      // Project limits (all rounded to typical IRS step)
      const iraLimit = projectLimit(IRS_2026.iraLimit, iraCagr, y, 500);
      const k401Limit = projectLimit(IRS_2026.k401Limit, k401Cagr, y, 500);
      const k401Total = projectLimit(IRS_2026.k401TotalLimit, k401Cagr, y, 1000);
      const hsaFamily = projectLimit(IRS_2026.hsaFamily, hsaCagr, y, 50);
      const stdDeduc = projectLimit(filing === 'MFJ' ? IRS_2026.stdDeducMFJ : IRS_2026.stdDeducSingle, stdCagr, y, 100);

      // Catch-ups based on age
      const iraCatchup = age >= 50 ? 1000 : 0;
      const k401Catchup = age >= 50 ? IRS_2026.k401Catchup50 : 0;
      // SECURE 2.0 ages 60-63 enhanced catchup (~150% of base catchup)
      const k401EnhancedCatchup = (age >= 60 && age <= 63) ? Math.round(k401Catchup * 0.5) : 0;
      const hsaCatchup = age >= 55 ? 1000 : 0;

      // ========= Income (or zero if not contributing) =========
      // Income & savings only flow during the contributing phase.
      // During the "coast" period (age >= ageStopContrib but < ageRetire) no new contributions are made.
      let salary = 0, bonus = 0, gross = 0;
      if (isContributing) {
        const sa = salaryAt(age, stepRows, wageGrowth);
        salary = sa.salary;
        bonus = salary * sa.bonusPct / 100;
        gross = salary + bonus;
      }

      const rateBand = isContributing ? savingsRateAt(age, rateRows) : null;
      const savingsBudget = isContributing ? gross * rateBand.savingsPct / 100 : 0;
      const useHSA = isContributing && rateBand.useHSA;

      // ========= Pre-allocate match (added on top, not from budget) =========
      const matchAmount = isContributing ? Math.min(salary * matchPct, salary * matchCap) : 0;

      // ========= Compute MAGI for Roth eligibility =========
      // Approximate: gross - traditional 401k contribution. Iterative; use simple estimate
      let approxK401Trad = 0;
      if (k401Type === 'trad') approxK401Trad = Math.min(k401Limit + k401Catchup + k401EnhancedCatchup, savingsBudget * 0.5);
      else if (k401Type === '50-50') approxK401Trad = Math.min(k401Limit + k401Catchup + k401EnhancedCatchup, savingsBudget * 0.25);
      const approxMAGI = Math.max(0, gross - approxK401Trad);
      const rothFrac = rothEligibleFrac(approxMAGI, filing);

      // ========= Allocate contributions =========
      // We process accounts in priority order; each receives min(remaining budget, its cap)
      let remaining = savingsBudget;
      const contribs = {}; // by account id
      accts.forEach(a => contribs[a.id] = 0);

      // Add HSA if eligible — comes BEFORE other allocations (pre-tax, max family)
      let hsaContrib = 0;
      if (useHSA) {
        hsaContrib = Math.min(hsaFamily + hsaCatchup, remaining);
        contribs['hsa'] = hsaContrib;
        remaining -= hsaContrib;
      }

      // 401k match contribution — separate budget, but counts toward 415c
      // Match is added by employer, doesn't draw from user budget
      // We'll track it separately
      let k401MatchContrib = matchAmount;
      let k401EmployeeContrib = 0;
      let k401AfterTax = 0;
      let iraContrib = 0;
      let spousalIraContrib = 0;
      let taxableContrib = 0;

      const k401EeLimit = k401Limit + k401Catchup + k401EnhancedCatchup;
      const k401MaxAfterTax = Math.max(0, k401Total + (age >= 50 ? k401Catchup + k401EnhancedCatchup : 0) - k401EeLimit - k401MatchContrib);

      // Process priority order
      // The k401-match and k401-rest accounts hold the EMPLOYEE'S portion only.
      // The EMPLOYER MATCH is added separately into match-type-specific buckets
      // (k401-match-trad / k401-match / k401-match-aftertax) below.
      // Employee 401k tax treatment depends on k401Type setting (Roth / Trad / 50-50).
      for (const a of accts) {
        if (remaining <= 0) break;
        if (a.id === 'hsa') continue; // handled above

        if (a.id === 'k401-match') {
          // Employee deferral up to the match cap to capture full employer match
          const matchTrigger = salary * matchCap;
          const c = Math.min(matchTrigger, remaining, k401EeLimit - k401EmployeeContrib);
          if (c > 0) {
            // Route to bucket based on employee's chosen 401k type
            // For 50-50 we split the contribution; for trad we use k401-rest-trad bucket; for roth use k401-match bucket
            // For simplicity we'll keep employee's to-match in k401-match (Roth) and use k401-rest-trad for traditional
            if (k401Type === 'trad') {
              if (!contribs['k401-rest-trad']) contribs['k401-rest-trad'] = 0;
              contribs['k401-rest-trad'] += c;
              if (!balances['k401-rest-trad']) balances['k401-rest-trad'] = 0;
            } else if (k401Type === '50-50') {
              if (!contribs['k401-rest-trad']) contribs['k401-rest-trad'] = 0;
              contribs[a.id] = (contribs[a.id]||0) + c * 0.5;
              contribs['k401-rest-trad'] += c * 0.5;
              if (!balances['k401-rest-trad']) balances['k401-rest-trad'] = 0;
            } else {
              contribs[a.id] = (contribs[a.id]||0) + c;
            }
            k401EmployeeContrib += c;
            remaining -= c;
          }
        }
        else if (a.id === 'rira') {
          // Roth IRA — subject to phaseout
          const eligible = iraLimit + iraCatchup;
          const eligibleAfterPhase = eligible * rothFrac;
          if (eligibleAfterPhase > 0.01) {
            const c = Math.min(eligibleAfterPhase, remaining);
            contribs[a.id] = c;
            iraContrib = c;
            remaining -= c;
          }
        }
        else if (a.id === 'sira') {
          if (useSpousal) {
            const eligible = iraLimit + iraCatchup;
            const eligibleAfterPhase = eligible * rothFrac;
            if (eligibleAfterPhase > 0.01) {
              const c = Math.min(eligibleAfterPhase, remaining);
              contribs[a.id] = c;
              spousalIraContrib = c;
              remaining -= c;
            }
          }
        }
        else if (a.id === 'k401-rest') {
          // Up to 401k employee limit
          const room = k401EeLimit - k401EmployeeContrib;
          if (room > 0) {
            const c = Math.min(room, remaining);
            if (k401Type === 'trad') {
              if (!contribs['k401-rest-trad']) contribs['k401-rest-trad'] = 0;
              contribs['k401-rest-trad'] += c;
              if (!balances['k401-rest-trad']) balances['k401-rest-trad'] = 0;
            } else if (k401Type === '50-50') {
              if (!contribs['k401-rest-trad']) contribs['k401-rest-trad'] = 0;
              contribs[a.id] = (contribs[a.id]||0) + c * 0.5;
              contribs['k401-rest-trad'] += c * 0.5;
              if (!balances['k401-rest-trad']) balances['k401-rest-trad'] = 0;
            } else {
              contribs[a.id] = (contribs[a.id]||0) + c;
            }
            k401EmployeeContrib += c;
            remaining -= c;
          }
        }
        else if (a.id === 'megabd') {
          if (megabdAvail && k401MaxAfterTax > 0) {
            const c = Math.min(k401MaxAfterTax, remaining);
            contribs[a.id] = c;
            k401AfterTax = c;
            remaining -= c;
          }
        }
        else if (a.id === 'taxable') {
          // Sweeps up everything left
          contribs[a.id] = remaining;
          taxableContrib = remaining;
          // New contributions add to basis dollar-for-dollar
          taxableBasis += remaining;
          remaining = 0;
        }
      }

      // ========= Direct-to-Taxable (non-retirement savings) — section 3b.4 =========
      // This is OUTSIDE the priority queue: a parallel stream straight to the taxable bucket.
      // It comes from take-home pay (not from gross), but we apply it to the taxable bucket
      // directly so the user can model home-down-payment, bridge funds, or general liquidity savings.
      let directTaxableContrib = 0;
      if (isContributing && taxRateRows.length > 0) {
        // Find the active band for this age
        let activeBand = null;
        for (const r of taxRateRows) {
          if (age >= r.ageFrom && age < r.ageTo) { activeBand = r; break; }
        }
        if (!activeBand && taxRateRows.length > 0) activeBand = taxRateRows[taxRateRows.length-1];
        const directPct = (activeBand && activeBand.savingsPct) ? activeBand.savingsPct / 100 : 0;
        directTaxableContrib = gross * directPct;
        if (directTaxableContrib > 0) {
          if (!contribs['taxable']) contribs['taxable'] = 0;
          contribs['taxable'] += directTaxableContrib;
          taxableContrib += directTaxableContrib;
          taxableBasis += directTaxableContrib;
        }
      }

      // Add match to appropriate bucket based on matchType
      // pretax → 'k401-match-trad' (taxed in drawdown)
      // roth → contributes to 'k401-match' (Roth, tax-free in drawdown, but counts as employee taxable income now under SECURE 2.0)
      // aftertax → 'k401-match-aftertax' (basis is post-tax; in mega-backdoor plans converted to Roth)
      let matchBucket;
      if (matchType === 'roth')        matchBucket = 'k401-match';        // Roth match
      else if (matchType === 'aftertax') matchBucket = 'k401-match-aftertax'; // After-tax match
      else                             matchBucket = 'k401-match-trad';  // Pre-tax (default)
      if (!contribs[matchBucket]) contribs[matchBucket] = 0;
      contribs[matchBucket] += k401MatchContrib;
      // Ensure balance bucket exists
      if (!balances[matchBucket]) balances[matchBucket] = 0;

      // ========= Compute taxable income (rough) =========
      // Pre-tax 401k reduces taxable income; sum from k401-rest-trad bucket (which now captures all Trad employee deferrals)
      const preTax401k = (contribs['k401-rest-trad'] || 0);
      // SECURE 2.0: Roth match IS counted as taxable income to the employee in year of contribution
      const rothMatchTaxable = matchType === 'roth' ? k401MatchContrib : 0;
      const taxableIncome = Math.max(0, gross + rothMatchTaxable - preTax401k - hsaContrib - stdDeduc);

      // ========= Grow balances at fund returns =========
      // For simplicity each account grows at its assigned fund's return.
      // Virtual buckets resolve to their parent account's fund:
      //   k401-match-trad/aftertax → k401-match parent
      //   k401-rest-trad → k401-rest parent
      // TLH alpha is applied additively to the Taxable bucket only (if set by user).
      // If the assigned fund already includes TLH (e.g., Taxable-Only Harvest-Optimized Value), the user should leave
      // taxableTlhAlpha at 0 to avoid double-counting; otherwise (e.g., AVGE in taxable with
      // Wealthfront direct indexing) they can opt in to extra alpha.
      const fundRet = id => {
        let lookupId = id;
        if (id === 'k401-match-trad' || id === 'k401-match-aftertax') lookupId = 'k401-match';
        else if (id === 'k401-rest-trad') lookupId = 'k401-rest';
        const acct = acctRows.find(a => a.id === lookupId);
        if (!acct) return 0;
        const fk = acct.fundKey;
        const baseRet = (FUNDS[fk] && FUNDS[fk].ret ? FUNDS[fk].ret : 0) / 100;
        // Apply TLH alpha additively to the Taxable bucket
        if (id === 'taxable') return baseRet + taxableTlhAlpha;
        return baseRet;
      };

      // Beginning of year balances (before this year's contributions+growth)
      const begBalances = {...balances};

      // Optional MC shock: same shock applies to all buckets this year (market beta).
      // returnShocks[y] is a STANDARD NORMAL z-draw (N(0,1)). We scale it by the
      // portfolio-weighted σ at the start of this year, which reweights dynamically as
      // the bucket composition changes (e.g., taxable depletes first → σ shifts to whatever
      // buckets remain). This makes the MC reflect actual time-varying portfolio risk
      // rather than a single retirement-age σ.
      let shockThisYear = 0;
      if (returnShocks && typeof returnShocks[y] === 'number') {
        // Compute portfolio σ from current beginning-of-year balances
        let totalBal = 0;
        let weightedSigma = 0;
        Object.keys(begBalances).forEach(id => {
          const bal = begBalances[id] || 0;
          if (bal <= 0) return;
          let lookupId = id;
          if (id === 'k401-match-trad' || id === 'k401-match-aftertax') lookupId = 'k401-match';
          else if (id === 'k401-rest-trad') lookupId = 'k401-rest';
          const acct = acctRows.find(a => a.id === lookupId);
          if (!acct) return;
          const fund = FUNDS[acct.fundKey];
          if (!fund || !fund.sigma) return;
          totalBal += bal;
          weightedSigma += bal * (fund.sigma / 100);
        });
        // Edge case: at age 0 with no starting balances, totalBal could be 0.
        // Fall back to a sensible default (equity-blend σ) so early-year volatility
        // matches the assumed fund composition.
        let yearSigma;
        if (totalBal > 0) {
          yearSigma = weightedSigma / totalBal;
        } else {
          // No balances yet — use the dominant accumulation-phase fund σ as a proxy.
          // Find the highest-priority active account and use its fund σ.
          const firstActive = [...accts].sort((a,b) => a.priority - b.priority)
            .find(a => a.mode !== 'off' && FUNDS[a.fundKey] && FUNDS[a.fundKey].sigma);
          yearSigma = firstActive ? FUNDS[firstActive.fundKey].sigma / 100 : 0.16;
        }
        shockThisYear = returnShocks[y] * yearSigma;
      }

      // Apply growth to ALL existing balances (not just those receiving contribs)
      Object.keys(balances).forEach(id => {
        const r = fundRet(id) + shockThisYear;
        balances[id] = balances[id] * (1 + r);
      });
      // Add new contributions with half-year growth approximation
      Object.keys(contribs).forEach(id => {
        if (!balances.hasOwnProperty(id)) balances[id] = 0;
        const r = fundRet(id) + shockThisYear;
        balances[id] = balances[id] + contribs[id] * (1 + r/2);
      });

      // ========= Drawdown phase =========
      let drawdownThisYear = 0;
      let drawdownReal = 0;
      let drawdownTaxPaid = 0;
      let drawdownEffectiveRate = 0;
      let drawdownNextDollarMarginal = 0;
      let endBalanceTotal = Object.values(balances).reduce((s,v) => s + v, 0);
      if (isRetired) {
        const yearsRetired = age - ageRetire;
        // Real income target this year (in today's $)
        const realTarget = drawReal * Math.pow(1 - drawDecline, yearsRetired);
        drawdownReal = realTarget;
        // Convert to nominal at this year's value
        const nominalTarget = realTarget * Math.pow(1 + inflation, y);

        // Account tax categorization:
        //   tax-free: rira, sira, k401-match (Roth), megabd (after-tax→Roth), k401-match-aftertax, k401-rest (Roth)
        //   pre-tax (ordinary income): k401-match-trad, k401-rest-trad, hsa-after-65 (treated as IRA after age 65 if non-medical)
        //   taxable brokerage (LTCG): taxable (basis assumed = 50% of balance for simplicity)
        const taxFreeBuckets = ['rira','sira','k401-match','megabd','k401-match-aftertax','k401-rest'];
        const pretaxBuckets = ['k401-match-trad','k401-rest-trad'];
        const taxableBuckets = ['taxable']; // brokerage with LTCG treatment
        const hsaBucket = 'hsa'; // After 65, non-medical HSA = ordinary income; assume 50/50 medical-vs-other split
        const isTaxFree = id => taxFreeBuckets.includes(id);
        const isPretax = id => pretaxBuckets.includes(id);
        const isTaxable = id => taxableBuckets.includes(id);

        // Determine drawdown order
        const taxFreeOrder = taxFreeBuckets;
        const pretaxOrder = pretaxBuckets;
        const taxableOrder = [...taxableBuckets, hsaBucket];

        const order = drawOrder === 'roth-last'
          ? [...pretaxOrder, ...taxableOrder, ...taxFreeOrder]
          : drawOrder === 'proportional'
            ? Object.keys(balances).filter(k => balances[k] > 0)
            : [...taxableOrder, ...pretaxOrder, ...taxFreeOrder]; // taxable-first default

        // Helper: simulate drawing $X net of tax, returning {grossWithdrawn, taxPaid, withdrawalsByBucket}
        // brackets-mode uses bracket-based federal+MA logic; flat-mode uses drawTax flat rate
        const computeDraw = (netNeeded) => {
          // Initial guess: gross = net (we'll iterate to find correct gross)
          let lastGross = netNeeded;
          let lastTax = 0;
          // Persist across iterations so the fallback return path has the latest values
          let lastPretaxIncome = 0, lastLtcgIncome = 0, lastTaxFreeWithdrawn = 0, lastTrial = null;
          for (let iter = 0; iter < 6; iter++) {
            const gross = netNeeded + lastTax;
            // Simulate withdrawing 'gross' across buckets in order
            const trial = {}; // withdrawals by bucket
            let need = gross;
            const tempBalances = {...balances};
            if (drawOrder === 'proportional') {
              const total = Object.values(tempBalances).reduce((s,v) => s + v, 0);
              if (total > 0) {
                const takeRatio = Math.min(need, total) / total;
                Object.keys(tempBalances).forEach(id => {
                  if (tempBalances[id] > 0) {
                    trial[id] = tempBalances[id] * takeRatio;
                  }
                });
              }
            } else {
              for (const id of order) {
                if (need <= 0) break;
                if (!tempBalances[id] || tempBalances[id] <= 0) continue;
                const take = Math.min(need, tempBalances[id]);
                trial[id] = take;
                need -= take;
              }
            }

            // Compute tax on this trial withdrawal
            let pretaxIncome = 0;
            let ltcgIncome = 0;
            let taxFreeWithdrawn = 0;
            // Current taxable bucket basis ratio (basis / market value)
            // As balance grows from contributions and growth, basis grows only from contributions
            const currentTaxableMarket = balances['taxable'] || 0;
            const currentBasisRatio = currentTaxableMarket > 0
              ? Math.min(1, taxableBasis / currentTaxableMarket)
              : 0.5;
            const gainRatio = 1 - currentBasisRatio;
            Object.keys(trial).forEach(id => {
              if (isPretax(id)) pretaxIncome += trial[id];
              else if (isTaxable(id)) {
                // Use actual basis ratio: only the gain portion is taxable as LTCG
                ltcgIncome += trial[id] * gainRatio;
              } else if (id === hsaBucket) {
                // HSA after age 65: assume 50% medical (tax-free), 50% non-medical (ordinary)
                if (age >= 65) {
                  pretaxIncome += trial[id] * 0.5;
                }
              } else if (isTaxFree(id)) {
                taxFreeWithdrawn += trial[id];
              }
            });

            let taxThisIter;
            if (drawTaxMethod === 'flat') {
              // Flat rate applied to pretax + ltcg income
              taxThisIter = (pretaxIncome + ltcgIncome) * drawTax;
            } else {
              // Bracket mode: compute fed + MA properly
              // Project std deduction to retirement year (y already accounts for this)
              const stdDeducRetire = projectLimit(filing === 'MFJ' ? IRS_2026.stdDeducMFJ : IRS_2026.stdDeducSingle, stdCagr, y, 100);
              const taxableOrdinary = Math.max(0, pretaxIncome - stdDeducRetire);
              // Federal ordinary tax
              const fedOrd = fedTax(taxableOrdinary, filing === 'MFJ' ? IRS_2026.fedBracketsMFJ : IRS_2026.fedBracketsSingle);
              // Federal LTCG: 0% up to ~$98,900 MFJ taxable income (2026), 15% above. Simplified.
              const ltcgFreeLimit = filing === 'MFJ' ? 98900 : 49475;
              const ltcgFreeRoom = Math.max(0, ltcgFreeLimit - taxableOrdinary);
              const ltcgIn0Pct = Math.min(ltcgIncome, ltcgFreeRoom);
              const ltcgIn15Pct = Math.max(0, ltcgIncome - ltcgIn0Pct);
              const fedLtcg = ltcgIn15Pct * 0.15;
              // MA: 5% on ordinary + 5% LTCG (MA flat)
              const maOrd = pretaxIncome * IRS_2026.maOrdinary;
              const maLtcg = ltcgIncome * IRS_2026.maOrdinary;
              taxThisIter = fedOrd + fedLtcg + maOrd + maLtcg;
            }

            // Convergence check
            if (Math.abs(taxThisIter - lastTax) < 1) {
              lastGross = gross;
              lastTax = taxThisIter;
              return { gross, tax: taxThisIter, trial, pretaxIncome, ltcgIncome, taxFreeWithdrawn };
            }
            // Save current iteration's values for fallback
            lastTax = taxThisIter;
            lastGross = gross;
            lastPretaxIncome = pretaxIncome;
            lastLtcgIncome = ltcgIncome;
            lastTaxFreeWithdrawn = taxFreeWithdrawn;
            lastTrial = trial;
          }
          return { gross: lastGross, tax: lastTax, trial: lastTrial, pretaxIncome: lastPretaxIncome, ltcgIncome: lastLtcgIncome, taxFreeWithdrawn: lastTaxFreeWithdrawn };
        };

        // Run iterative gross-up
        const drawResult = computeDraw(nominalTarget);
        const grossUp = drawResult.gross;
        drawdownTaxPaid = drawResult.tax;
        drawdownEffectiveRate = grossUp > 0 ? drawdownTaxPaid / grossUp : 0;
        drawdownThisYear = grossUp;

        // ===== Marginal rate on Traditional retirement income =====
        // For Roth-vs-Trad comparison, we use the COUNTERFACTUAL "all-Trad" assumption:
        // "If the investorr retirement income came entirely from Traditional withdrawals, what's the
        // marginal rate on the next dollar?" This is the standard textbook comparison and
        // is independent of the investor's actual current portfolio composition (otherwise the answer
        // would circularly depend on Roth vs Trad choices already made).
        //
        // We work in REAL (today's) dollars to avoid bracket-creep illusion. Federal brackets
        // and the std deduction grow approximately with inflation, so the marginal rate
        // applicable to $X real income today is approximately the same as $X*(1+infl)^y
        // nominal income against $X*(1+infl)^y nominal brackets in year y. By computing in
        // real terms with current brackets, we get a stable, year-independent answer that
        // correctly reflects the user's intended spending power.
        if (drawTaxMethod === 'flat') {
          drawdownNextDollarMarginal = drawTax; // user's flat rate
        } else {
          // Real income target this year (already computed as realTarget above)
          // Apply current (2026) std deduction in real terms; brackets are 2026 nominal which
          // approximate real brackets at retirement assuming bracket indexing tracks inflation.
          const stdDeducReal = filing === 'MFJ' ? IRS_2026.stdDeducMFJ : IRS_2026.stdDeducSingle;
          const realTaxableIfAllTrad = Math.max(0, realTarget - stdDeducReal);
          const fedM = fedMarginalRate(realTaxableIfAllTrad, filing === 'MFJ' ? IRS_2026.fedBracketsMFJ : IRS_2026.fedBracketsSingle);
          drawdownNextDollarMarginal = fedM + IRS_2026.maOrdinary;
        }

        // Now actually withdraw 'grossUp' from balances using the same logic
        let need = grossUp;
        if (drawOrder === 'proportional') {
          const total = Object.values(balances).reduce((s,v) => s + v, 0);
          if (total > 0) {
            const takeRatio = Math.min(need, total) / total;
            Object.keys(balances).forEach(id => {
              if (balances[id] > 0) {
                const taken = balances[id] * takeRatio;
                if (id === 'taxable') {
                  // Reduce basis proportionally to balance reduction
                  taxableBasis = taxableBasis * (1 - takeRatio);
                }
                balances[id] = balances[id] - taken;
              }
            });
          }
        } else {
          for (const id of order) {
            if (need <= 0) break;
            if (!balances[id] || balances[id] <= 0) continue;
            const take = Math.min(need, balances[id]);
            if (id === 'taxable' && balances[id] > 0) {
              // Reduce basis by the proportional share of withdrawal
              const withdrawalRatio = take / balances[id];
              taxableBasis = taxableBasis * (1 - withdrawalRatio);
            }
            balances[id] -= take;
            need -= take;
          }
        }
        endBalanceTotal = Object.values(balances).reduce((s,v) => s + v, 0);
      }

      // ========= Log year =========
      const realDeflator = Math.pow(1 + inflation, y);

      // ========= Compute net savings % correctly =========
      // "Net %" = fraction of after-tax take-home pay that goes to retirement savings.
      //
      // Tax treatment by contribution type:
      //   • HSA (payroll): exempt from federal income, state income, AND FICA (uniquely)
      //   • Pre-tax 401k (Trad): exempt from federal/state income tax, but FICA STILL APPLIES
      //   • Roth 401k: subject to all taxes (income + FICA)
      //   • Roth IRA / Spousal IRA: subject to all taxes (income + FICA)
      //   • Mega-backdoor / after-tax 401k: subject to all taxes
      //   • Taxable brokerage: subject to all taxes
      //
      // FICA 2026 (approximate; actual indexing varies):
      //   • SS 6.2% on wages up to $179,000 (2026 wage base, projected from $168,600 in 2024)
      //   • Medicare 1.45% (no cap)
      //   • Additional Medicare 0.9% on combined wages over $250K MFJ (no employer portion)
      //
      // Calculation:
      //   FICA wage base = gross − HSA contribution (since HSA is FICA-exempt)
      //                    [Note: pre-tax 401k is NOT FICA-exempt, so don't subtract it]
      //   FICA = 6.2% × min(wage_base, SS_cap) + 1.45% × wage_base + 0.9% × max(0, wage_base − 250K_MFJ)
      //   Take-home = gross − fed_income − state_income − FICA − pre_tax_401k − HSA
      //   Savings-from-take-home = Roth IRA + Spousal IRA + Roth 401k EE portion + Mega-BD + Taxable
      //   Net % = Savings-from-take-home / Take-home

      // FICA wage base (2026 estimates)
      const ssWageBase = 179000; // approximate 2026 SS wage cap
      const ficaWageBase = Math.max(0, gross - hsaContrib); // HSA reduces FICA base; 401k Trad does NOT
      const ficaSS = 0.062 * Math.min(ficaWageBase, ssWageBase);
      const ficaMedicare = 0.0145 * ficaWageBase;
      const additionalMedicareThreshold = filing === 'MFJ' ? 250000 : 200000;
      const ficaAdditional = 0.009 * Math.max(0, ficaWageBase - additionalMedicareThreshold);
      const ficaTotal = ficaSS + ficaMedicare + ficaAdditional;

      const fedIncomeTax = fedTax(taxableIncome, filing === 'MFJ' ? IRS_2026.fedBracketsMFJ : IRS_2026.fedBracketsSingle);
      const stateIncomeTax = maTax(taxableIncome);

      // Take-home pay: gross minus all withheld taxes AND pre-tax payroll deductions
      // (Pre-tax 401k and HSA are deducted before take-home; they're the "tax-advantaged out the gate")
      const takeHome = Math.max(1, gross - fedIncomeTax - stateIncomeTax - ficaTotal - preTax401k - hsaContrib);

      // Contributions FROM take-home (subject to all taxes already)
      // Includes: Roth IRA, Spousal IRA, Roth 401k EE portion, after-tax/megabd, taxable brokerage
      // EXCLUDES: pre-tax 401k (already deducted), HSA (already deducted), employer match (not from user)
      const fromTakeHome = (contribs['rira'] || 0)
                         + (contribs['sira'] || 0)
                         + (contribs['k401-match'] || 0)  // Roth 401k EE to-match portion
                         + (contribs['k401-rest'] || 0)   // Roth 401k EE rest
                         + (contribs['megabd'] || 0)
                         + (contribs['taxable'] || 0);
      // Note: contribs['k401-match'] in matchType='roth' includes the match amount which is NOT
      // from take-home. Subtract it back out:
      const fromTakeHomeAdjusted = fromTakeHome - (matchType === 'roth' ? (k401MatchContrib || 0) : 0);

      const netPct = takeHome > 0 ? (fromTakeHomeAdjusted / takeHome) * 100 : 0;

      // ========= Roth-vs-Traditional marginal rate analysis =========
      // Current marginal rate = federal + MA marginal rate on next dollar of income.
      // This is the rate the investor SAVE by going pre-tax (or pay extra by going Roth).
      // FICA is NOT included because Roth/Trad both pay FICA the same.
      const fedMargin = isContributing
        ? fedMarginalRate(taxableIncome, filing === 'MFJ' ? IRS_2026.fedBracketsMFJ : IRS_2026.fedBracketsSingle)
        : 0;
      const currentMarginalRate = isContributing ? (fedMargin + IRS_2026.maOrdinary) : 0;

      yearLog.push({
        year: calYear, age, isRetired, isContributing,
        salary, bonus, gross,
        savingsBudget, savingsRate: rateBand ? rateBand.savingsPct : 0,
        netSavingsPct: netPct,
        ficaTotal, fedIncomeTax, stateIncomeTax, takeHome,
        currentMarginalRate,
        contribs: {...contribs},
        contribsTotal: Object.values(contribs).reduce((s,v) => s+v, 0),
        matchAmount: k401MatchContrib,
        matchType: matchType,
        balances: {...balances},
        balanceTotal: endBalanceTotal,
        balanceReal: endBalanceTotal / realDeflator,
        iraLimit, k401Limit, hsaFamily, stdDeduc,
        rothFrac, taxableIncome,
        drawdownNominal: drawdownThisYear,
        drawdownReal: drawdownReal,
        drawdownTaxPaid: drawdownTaxPaid,
        drawdownEffectiveRate: drawdownEffectiveRate,
        drawdownNextDollarMarginal: drawdownNextDollarMarginal
      });
    }

    // ========= Post-process: compute projected retirement marginal rate =========
    // Each retirement year has drawdownNextDollarMarginal: the marginal tax rate that would
    // apply to the next dollar of Traditional withdrawal IF retirement income came entirely
    // from Trad. This is the standard textbook "all-Trad" counterfactual used for Roth-vs-Trad
    // comparisons — independent of actual portfolio composition or drawdown order, so it
    // gives a clean answer to "what would a Trad dollar cost in retirement vs today?"
    //
    // The rate is computed in REAL terms (real income vs current brackets+std-deduction)
    // because brackets and the std deduction approximately track inflation. So the answer
    // depends on the investor's real-income target, not on which year of retirement.
    //
    // If the user has a real-income decline, later years naturally average down. Otherwise
    // the rate is approximately constant across retirement years.
    const retYears = yearLog.filter(r => r.isRetired);
    let avgRetireMarginalRate = 0;
    if (retYears.length > 0) {
      let sum = 0, count = 0;
      retYears.forEach(r => {
        sum += (r.drawdownNextDollarMarginal || 0);
        count += 1;
      });
      avgRetireMarginalRate = count > 0 ? sum / count : 0;
    }

    // Tag each year with the (constant across years) projected retirement marginal rate
    yearLog.forEach(r => { r.retireMarginalRate = avgRetireMarginalRate; });

    // Find Roth-vs-Trad crossover age:
    // The age where current marginal first exceeds retirement marginal (Trad becomes optimal),
    // OR vice versa if user starts above retirement rate
    let crossoverAge = null;
    let crossoverDirection = null; // 'trad-becomes-better' or 'roth-becomes-better'
    if (avgRetireMarginalRate > 0) {
      const contribYears = yearLog.filter(r => r.isContributing);
      if (contribYears.length > 0) {
        const firstYear = contribYears[0];
        const startsBelow = firstYear.currentMarginalRate < avgRetireMarginalRate;
        for (let i = 1; i < contribYears.length; i++) {
          const prev = contribYears[i-1];
          const curr = contribYears[i];
          if (startsBelow && curr.currentMarginalRate >= avgRetireMarginalRate && prev.currentMarginalRate < avgRetireMarginalRate) {
            // Started below (Roth favored) → now above (Trad favored)
            crossoverAge = curr.age;
            crossoverDirection = 'trad-becomes-better';
            break;
          }
          if (!startsBelow && curr.currentMarginalRate < avgRetireMarginalRate && prev.currentMarginalRate >= avgRetireMarginalRate) {
            // Started above (Trad favored) → now below (Roth favored)
            crossoverAge = curr.age;
            crossoverDirection = 'roth-becomes-better';
            break;
          }
        }
      }
    }
    // Attach as a one-time computed property
    yearLog._crossoverAge = crossoverAge;
    yearLog._crossoverDirection = crossoverDirection;
    yearLog._avgRetireMarginal = avgRetireMarginalRate;

    return yearLog;
  }

  // ============== Monte Carlo simulation ==============
  // Runs simulate() N times with random annual return shocks drawn from N(0, σ²)
  // where σ is the user-specified portfolio volatility. Returns:
  //   - successRate: fraction of trials that don't deplete before death age
  //   - balancesByYear[ageIdx][trial] = real balance at that age in that trial
  //   - depletionAges: array of depletion ages (or null for solvent runs)
  // This captures sequence-of-returns risk while keeping the deterministic structure
  // for contributions, tax brackets, and drawdown order.
  function gaussianRandom() {
    // Box-Muller transform — standard normal N(0,1)
    let u = 0, v = 0;
    while (u === 0) u = Math.random();
    while (v === 0) v = Math.random();
    return Math.sqrt(-2 * Math.log(u)) * Math.cos(2 * Math.PI * v);
  }

  function runMonteCarlo(numTrials) {
    // Determine path length from a single deterministic run
    const reference = simulate();
    const numYears = reference.length;
    const ages = reference.map(r => r.age);
    const ageEnd = ages[ages.length - 1];
    const ageRetire = +$('rc-age-retire').value;

    const balancesByYear = ages.map(() => []); // [yearIdx] → [balances across trials]
    const realBalancesByYear = ages.map(() => []);
    const depletionAges = [];
    let solventCount = 0;

    for (let t = 0; t < numTrials; t++) {
      // Generate standard normal z-draws: one per year, ~N(0,1).
      // simulate() will scale by the time-varying portfolio σ computed each year
      // from current bucket composition (taxable depleting first, etc.).
      const shocks = [];
      for (let y = 0; y < numYears; y++) {
        shocks.push(gaussianRandom());
      }
      const log = simulate(shocks);

      // Check solvency: did balance reach 0 during retirement?
      let depletedAge = null;
      for (let i = 0; i < log.length; i++) {
        const r = log[i];
        balancesByYear[i].push(r.balanceTotal);
        realBalancesByYear[i].push(r.balanceReal);
        if (r.isRetired && r.balanceTotal <= 1 && depletedAge === null) {
          depletedAge = r.age;
        }
      }
      if (depletedAge === null) solventCount += 1;
      depletionAges.push(depletedAge);
    }

    // Compute percentile bands for each year
    const percentiles = [5, 25, 50, 75, 95];
    const percentileBands = {}; // {p: [year_value, ...]}
    const realPercentileBands = {};
    percentiles.forEach(p => {
      percentileBands[p] = [];
      realPercentileBands[p] = [];
    });
    for (let i = 0; i < ages.length; i++) {
      const sortedNom = [...balancesByYear[i]].sort((a, b) => a - b);
      const sortedReal = [...realBalancesByYear[i]].sort((a, b) => a - b);
      percentiles.forEach(p => {
        const idx = Math.floor(sortedNom.length * p / 100);
        percentileBands[p].push(sortedNom[idx] || 0);
        realPercentileBands[p].push(sortedReal[idx] || 0);
      });
    }

    // Depletion age percentiles (only for trials that depleted)
    const depletedTrials = depletionAges.filter(a => a !== null).sort((a, b) => a - b);
    const depPercentiles = {};
    if (depletedTrials.length > 0) {
      [5, 25, 50, 75, 95].forEach(p => {
        const idx = Math.floor(depletedTrials.length * p / 100);
        depPercentiles[p] = depletedTrials[Math.min(idx, depletedTrials.length-1)];
      });
    }

    return {
      successRate: solventCount / numTrials,
      numTrials,
      ages,
      ageRetire,
      ageEnd,
      percentileBands,
      realPercentileBands,
      depletionAges,
      depPercentiles,
      numDepleted: numTrials - solventCount
    };
  }

  // ============== Render results ==============
  let chartBalance = null, chartContrib = null, chartIncome = null, chartAccounts = null, chartCrossover = null, chartMC = null;
  let lastSimLog = null; // cached for re-rendering accounts chart on view toggle
  let lastMcResult = null; // cached for re-rendering MC chart on view toggle

  function renderResults(log){
    if (!log.length) return;
    const ageNow = +$('rc-age-now').value;
    const ageRetire = +$('rc-age-retire').value;
    let ageStopContrib = +$('rc-age-stop-contrib').value;
    if (ageStopContrib > ageRetire) ageStopContrib = ageRetire;
    if (ageStopContrib < ageNow) ageStopContrib = ageNow;
    const ageEnd = +$('rc-age-end').value;
    const inflation = +$('rc-inflation').value / 100;

    // Headline stats
    const retYear = log.find(r => r.age === ageRetire) || log[log.length-1];
    const retIdx = log.indexOf(retYear);
    const totalContribs = log.slice(0, retIdx+1).reduce((s,r) => s + r.contribsTotal, 0);
    const totalMatch = log.slice(0, retIdx+1).reduce((s,r) => s + r.matchAmount, 0);

    $('rc-r-nom').textContent = '$' + Math.round(retYear.balanceTotal/1000).toLocaleString() + 'K';
    $('rc-r-nom-sub').textContent = 'At age ' + ageRetire;
    $('rc-r-real').textContent = '$' + Math.round(retYear.balanceReal/1000).toLocaleString() + 'K';
    $('rc-r-real-sub').textContent = 'In ' + (new Date().getFullYear()) + ' dollars';
    $('rc-r-contrib').textContent = '$' + Math.round(totalContribs/1000).toLocaleString() + 'K';
    $('rc-r-contrib-sub').textContent = '+ $' + Math.round(totalMatch/1000).toLocaleString() + 'K employer match';

    // Starting balances total
    const startTotal =
      (+($('rc-bal-hsa').value || 0)) +
      (+($('rc-bal-rira').value || 0)) +
      (+($('rc-bal-sira').value || 0)) +
      (+($('rc-bal-401k-roth').value || 0)) +
      (+($('rc-bal-401k-trad').value || 0)) +
      (+($('rc-bal-megabd').value || 0)) +
      (+($('rc-bal-taxable').value || 0));
    if (startTotal > 0) {
      $('rc-r-start').textContent = '$' + Math.round(startTotal/1000).toLocaleString() + 'K';
      $('rc-r-start-sub').textContent = 'At age ' + ageNow;
    } else {
      $('rc-r-start').textContent = '$0';
      $('rc-r-start-sub').textContent = 'No prior balances entered';
    }

    // Find depletion age
    let depleteAge = null;
    for (const r of log) {
      if (r.isRetired && r.balanceTotal <= 0.01) { depleteAge = r.age; break; }
    }
    if (depleteAge) {
      $('rc-r-deplete').textContent = 'Age ' + depleteAge;
      const yearsShortOfDeath = ageEnd - depleteAge;
      $('rc-r-deplete-sub').textContent = `Depleted ${yearsShortOfDeath} yrs before death age ${ageEnd}`;
      $('rc-r-deplete').parentElement.classList.add('red');
      $('rc-r-deplete').parentElement.classList.remove('amber');
    } else {
      const finalReal = log[log.length-1].balanceReal;
      $('rc-r-deplete').textContent = 'Solvent';
      $('rc-r-deplete-sub').textContent = `Surplus at death age ${ageEnd}: $${Math.round(finalReal/1000).toLocaleString()}K real`;
      $('rc-r-deplete').parentElement.classList.remove('red');
      $('rc-r-deplete').parentElement.classList.add('amber');
    }

    // ========= Max perpetuity income (real) =========
    // Uses a FIXED 2.7% safe withdrawal rate applied to real balance at retirement.
    // 2.7% is the conservative end of the post-Bengen / Trinity-study literature for
    // very long (60+ year / multigenerational) horizons. Independent of portfolio
    // composition by design — this is a "what could I sustainably take indefinitely
    // under stress-tested historical conditions" floor, not a return-driven calculation.
    const PERPETUITY_RATE = 0.027;
    const retYearForPerp = log.find(r => r.age === ageRetire);
    let perpRealAnnual = 0;
    let perpRealAnnualAfterTax = 0;
    if (retYearForPerp && retYearForPerp.balanceTotal > 0) {
      const realBalance = retYearForPerp.balanceReal;
      perpRealAnnual = realBalance * PERPETUITY_RATE;

      // After-tax estimate: scale by (1 - effective drawdown tax rate from year 1 of retirement)
      const firstRetYear = log.find(r => r.isRetired && r.drawdownEffectiveRate > 0);
      const effRate = firstRetYear ? firstRetYear.drawdownEffectiveRate : 0;
      perpRealAnnualAfterTax = perpRealAnnual * (1 - effRate);
    }

    if (perpRealAnnual > 0) {
      $('rc-r-perpetuity').textContent = '$' + Math.round(perpRealAnnual/1000).toLocaleString() + 'K';
      $('rc-r-perpetuity-sub').textContent = `2.7% × real balance · ~$${Math.round(perpRealAnnualAfterTax/1000).toLocaleString()}K after tax`;
    } else {
      $('rc-r-perpetuity').textContent = '—';
      $('rc-r-perpetuity-sub').textContent = 'No retirement balance';
    }

    // ========= Balance chart =========
    const ages = log.map(r => r.age);
    const noms = log.map(r => r.balanceTotal);
    const reals = log.map(r => r.balanceReal);

    // Find depletion age (first age where balance hits ~0 during retirement)
    let depleteAgeForChart = null;
    for (const r of log) {
      if (r.isRetired && r.balanceTotal <= 1) { depleteAgeForChart = r.age; break; }
    }

    // Compute peak nominal for vertical-line scaling
    const peakNom = Math.max(...noms, 1);

    // Build vertical-line datasets: stop-contributing (if distinct), retirement, depletion
    const retireLineData = ages.map(a => a === ageRetire ? peakNom : null);
    const stopContribLineData = (ageStopContrib < ageRetire)
      ? ages.map(a => a === ageStopContrib ? peakNom : null)
      : null;
    const depleteLineData = depleteAgeForChart ? ages.map(a => a === depleteAgeForChart ? peakNom : null) : null;

    if (chartBalance) chartBalance.destroy();
    const datasetsBalance = [
      { label: 'Nominal $', data: noms, borderColor: 'rgba(154,113,36,0.95)', backgroundColor: 'rgba(154,113,36,0.10)', fill: true, tension: 0.18, pointRadius: 0, borderWidth: 2, order: 4 },
      { label: 'Real $ (today)', data: reals, borderColor: 'rgba(26,106,85,0.95)', backgroundColor: 'rgba(26,106,85,0.10)', fill: true, tension: 0.18, pointRadius: 0, borderWidth: 2, order: 3 }
    ];
    if (stopContribLineData) {
      datasetsBalance.push({
        label: `Stop contributing (age ${ageStopContrib})`,
        data: stopContribLineData,
        borderColor: 'rgba(138,80,16,0.85)',
        backgroundColor: 'rgba(138,80,16,0.85)',
        borderWidth: 0,
        pointRadius: 0,
        type: 'bar',
        barThickness: 2,
        order: 2
      });
    }
    datasetsBalance.push({
      label: `Retirement (age ${ageRetire})`,
      data: retireLineData,
      borderColor: 'rgba(26,74,122,0.85)',
      backgroundColor: 'rgba(26,74,122,0.85)',
      borderWidth: 0,
      pointRadius: 0,
      type: 'bar',
      barThickness: 2,
      order: 1
    });
    if (depleteLineData) {
      datasetsBalance.push({
        label: `Depletion (age ${depleteAgeForChart})`,
        data: depleteLineData,
        borderColor: 'rgba(133,32,32,0.95)',
        backgroundColor: 'rgba(133,32,32,0.95)',
        borderWidth: 0,
        pointRadius: 0,
        type: 'bar',
        barThickness: 2,
        order: 0
      });
    }

    chartBalance = new Chart($('rc-chart-balance').getContext('2d'), {
      type: 'line',
      data: { labels: ages, datasets: datasetsBalance },
      options: {
        responsive: true, maintainAspectRatio: false,
        plugins: {
          legend: { labels: { color: tc('--ink2'), font: { family: 'JetBrains Mono', size: 10 }, filter: item => item.text.length > 0 } },
          tooltip: {
            backgroundColor: tc('--chart-tt-bg'), titleColor: tc('--chart-tt-title'),
            bodyColor: tc('--chart-tt-body'),
            filter: ctx => !ctx.dataset.label.startsWith('Retirement') && !ctx.dataset.label.startsWith('Depletion') && !ctx.dataset.label.startsWith('Stop contributing'),
            callbacks: { label: c => c.dataset.label + ': $' + Math.round(c.parsed.y).toLocaleString() }
          }
        },
        scales: {
          x: { ticks: { color: tc('--chart-tick'), font: { family: 'JetBrains Mono', size: 9 } }, grid: { color: tc('--chart-grid') }, title: { display: true, text: 'Age (working → retirement → death)', color: tc('--ink3'), font: { family: 'JetBrains Mono', size: 10 } } },
          y: { ticks: { color: tc('--chart-tick'), font: { family: 'JetBrains Mono', size: 9 }, callback: v => '$' + (v/1000).toFixed(0) + 'K' }, grid: { color: tc('--chart-grid') } }
        }
      }
    });

    // Update chart tag with phases and depletion info
    const coastYears = ageRetire - ageStopContrib;
    const coastLabel = coastYears > 0 ? `coast ${coastYears}yr → ` : '';
    if (depleteAgeForChart) {
      $('rc-chart-tag').textContent = `stop ${ageStopContrib} → ${coastLabel}retire ${ageRetire} → DEPLETED at ${depleteAgeForChart} (death ${ageEnd})`;
      $('rc-chart-tag').style.color = 'var(--red)';
    } else {
      $('rc-chart-tag').textContent = `stop ${ageStopContrib} → ${coastLabel}retire ${ageRetire} → solvent through death ${ageEnd}`;
      $('rc-chart-tag').style.color = 'var(--teal)';
    }

    // ========= Account labels/colors (shared between accounts & contrib charts) =========
    const acctIds = ['hsa','k401-match','k401-match-trad','k401-match-aftertax','rira','sira','k401-rest','k401-rest-trad','megabd','taxable'];
    const acctLabels = {
      'hsa':'HSA',
      'k401-match':'Roth 401k EE+Match',
      'k401-match-trad':'Pre-tax 401k Match',
      'k401-match-aftertax':'After-tax 401k Match',
      'rira':'Roth IRA','sira':'Spousal IRA',
      'k401-rest':'Roth 401k EE Rest',
      'k401-rest-trad':'Pre-tax 401k EE',
      'megabd':'Mega-Backdoor','taxable':'Taxable'
    };
    const acctColors = {
      'hsa':'rgba(26,106,85,0.85)',
      'k401-match':'rgba(154,113,36,0.85)',
      'k401-match-trad':'rgba(112,82,28,0.85)',
      'k401-match-aftertax':'rgba(192,140,46,0.85)',
      'rira':'rgba(42,96,32,0.85)',
      'sira':'rgba(74,32,128,0.85)',
      'k401-rest':'rgba(138,80,16,0.85)',
      'k401-rest-trad':'rgba(95,55,8,0.85)',
      'megabd':'rgba(133,32,32,0.85)',
      'taxable':'rgba(26,74,122,0.85)'
    };

    // ========= Account balances over time =========
    renderAccountsChart(log, ages, acctIds, acctLabels, acctColors);

    // ========= Contributions stacked chart (only contributing years) =========
    const workLog = log.filter(r => r.isContributing);
    const datasetsContrib = acctIds.map(id => ({
      label: acctLabels[id],
      data: workLog.map(r => r.contribs[id] || 0),
      backgroundColor: acctColors[id],
      borderWidth: 0,
      stack: 'a'
    })).filter(d => d.data.some(v => v > 0));

    if (chartContrib) chartContrib.destroy();
    chartContrib = new Chart($('rc-chart-contrib').getContext('2d'), {
      type: 'bar',
      data: { labels: workLog.map(r => r.age), datasets: datasetsContrib },
      options: {
        responsive: true, maintainAspectRatio: false,
        plugins: {
          legend: { labels: { color: tc('--ink2'), font: { family: 'JetBrains Mono', size: 9 }, boxWidth: 10 } },
          tooltip: {
            backgroundColor: tc('--chart-tt-bg'), titleColor: tc('--chart-tt-title'), bodyColor: tc('--chart-tt-body'),
            callbacks: { label: c => c.dataset.label + ': $' + Math.round(c.parsed.y).toLocaleString() }
          }
        },
        scales: {
          x: { stacked: true, ticks: { color: tc('--chart-tick'), font: { family: 'JetBrains Mono', size: 9 } }, grid: { color: tc('--chart-grid') }, title: { display: true, text: 'Age', color: tc('--ink3'), font: { family: 'JetBrains Mono', size: 10 } } },
          y: { stacked: true, ticks: { color: tc('--chart-tick'), font: { family: 'JetBrains Mono', size: 9 }, callback: v => '$' + (v/1000).toFixed(0) + 'K' }, grid: { color: tc('--chart-grid') } }
        }
      }
    });

    // ========= Real income chart (retirement years only) =========
    const retLog = log.filter(r => r.isRetired);
    if (chartIncome) chartIncome.destroy();
    if (retLog.length > 0) {
      chartIncome = new Chart($('rc-chart-income').getContext('2d'), {
        type: 'line',
        data: {
          labels: retLog.map(r => r.age),
          datasets: [
            { label: 'Real income (today\'s $)', data: retLog.map(r => r.drawdownReal), borderColor: 'rgba(133,32,32,0.95)', backgroundColor: 'rgba(133,32,32,0.10)', fill: true, tension: 0.0, pointRadius: 1, borderWidth: 2 }
          ]
        },
        options: {
          responsive: true, maintainAspectRatio: false,
          plugins: {
            legend: { labels: { color: tc('--ink2'), font: { family: 'JetBrains Mono', size: 10 } } },
            tooltip: { backgroundColor: tc('--chart-tt-bg'), titleColor: tc('--chart-tt-title'), bodyColor: tc('--chart-tt-body'),
              callbacks: { label: c => 'Real income: $' + Math.round(c.parsed.y).toLocaleString() } }
          },
          scales: {
            x: { ticks: { color: tc('--chart-tick'), font: { family: 'JetBrains Mono', size: 9 } }, grid: { color: tc('--chart-grid') }, title: { display: true, text: 'Age', color: tc('--ink3'), font: { family: 'JetBrains Mono', size: 10 } } },
            y: { ticks: { color: tc('--chart-tick'), font: { family: 'JetBrains Mono', size: 9 }, callback: v => '$' + (v/1000).toFixed(0) + 'K' }, grid: { color: tc('--chart-grid') } }
          }
        }
      });
    }

    // ========= Roth vs Traditional crossover chart =========
    renderCrossoverChart(log, ages);

    // ========= Year-by-year contributions table =========
    const head = $('rc-yearly-head');
    head.innerHTML = `<th>Age</th><th>Year</th><th>Salary</th><th>Bonus</th><th>Gross</th><th>Sav%</th><th>Net%</th><th>HSA</th><th>401k EE</th><th>Match</th><th>Roth IRA</th><th>Spousal</th><th>Mega-BD</th><th>Taxable</th><th>Total Contrib</th><th>Withdraw</th><th>Tax Paid</th><th>Eff Tax%</th><th>Bal (Real)</th>`;
    const tbody = $('rc-yearly-tbody');
    tbody.innerHTML = '';
    log.forEach(r => {
      const tr = document.createElement('tr');
      if (r.age === ageNow) tr.classList.add('rc-y-now');
      if (r.age === ageRetire) tr.classList.add('rc-y-retire');
      // Total employee 401k = sum across Roth + Trad buckets minus the match itself (which inflates k401-match in roth case)
      const matchInRothBucket = r.matchType === 'roth' ? (r.matchAmount||0) : 0;
      const k401EE = (r.contribs['k401-match']||0) + (r.contribs['k401-rest']||0) + (r.contribs['k401-rest-trad']||0) - matchInRothBucket;
      // Sum match across all buckets
      const totalMatchRow = (r.matchAmount||0);
      const fmt = v => v > 0 ? '$' + Math.round(v/1000).toFixed(1) + 'K' : '—';
      const fmtPct = v => (v > 0) ? v.toFixed(1) + '%' : '—';
      tr.innerHTML = `
        <td>${r.age}</td>
        <td>${r.year}</td>
        <td>${fmt(r.salary)}</td>
        <td>${fmt(r.bonus)}</td>
        <td>${fmt(r.gross)}</td>
        <td>${fmtPct(r.savingsRate)}</td>
        <td>${fmtPct(r.netSavingsPct)}</td>
        <td>${fmt(r.contribs['hsa']||0)}</td>
        <td>${fmt(k401EE)}</td>
        <td>${fmt(totalMatchRow)}</td>
        <td>${fmt(r.contribs['rira']||0)}</td>
        <td>${fmt(r.contribs['sira']||0)}</td>
        <td>${fmt(r.contribs['megabd']||0)}</td>
        <td>${fmt(r.contribs['taxable']||0)}</td>
        <td>${fmt(r.contribsTotal||0)}</td>
        <td>${fmt(r.drawdownNominal||0)}</td>
        <td>${fmt(r.drawdownTaxPaid||0)}</td>
        <td>${fmtPct((r.drawdownEffectiveRate||0)*100)}</td>
        <td>${fmt(r.balanceReal||0)}</td>`;
      tbody.appendChild(tr);
    });

    // ========= Monte Carlo: success rate + fan chart =========
    // Derive portfolio volatility from the bucket-balance-weighted fund σ values at retirement.
    // We use balances at retirement age because that's when sequence-of-returns risk peaks
    // (early-retirement losses are hardest to recover from).
    const retYearForVol = log.find(r => r.age === ageRetire);
    let derivedSigma = 0.16; // sane fallback
    let volBreakdown = [];
    if (retYearForVol && retYearForVol.balanceTotal > 0) {
      const bals = retYearForVol.balances || {};
      const acctIdToFund = {};
      acctRows.forEach(a => { acctIdToFund[a.id] = a.fundKey; });
      const resolveFund = id => {
        let lookupId = id;
        if (id === 'k401-match-trad' || id === 'k401-match-aftertax') lookupId = 'k401-match';
        else if (id === 'k401-rest-trad') lookupId = 'k401-rest';
        return acctIdToFund[lookupId];
      };
      let totalBal = 0;
      let weightedSigma = 0;
      Object.keys(bals).forEach(id => {
        const bal = bals[id] || 0;
        if (bal <= 0) return;
        const fk = resolveFund(id);
        if (!fk || !FUNDS[fk] || !FUNDS[fk].sigma) return;
        const s = FUNDS[fk].sigma / 100;
        totalBal += bal;
        weightedSigma += bal * s;
        volBreakdown.push({ id, fk, bal, sigma: FUNDS[fk].sigma });
      });
      if (totalBal > 0) derivedSigma = weightedSigma / totalBal;
    }
    // Write derived sigma back to UI (readonly display)
    $('rc-volatility').value = (derivedSigma * 100).toFixed(1);
    // Update the help note with the breakdown
    if ($('rc-volatility-note') && volBreakdown.length > 0) {
      const topBuckets = volBreakdown
        .sort((a,b) => b.bal - a.bal)
        .slice(0, 3)
        .map(b => `${b.fk} ${b.sigma.toFixed(1)}%`)
        .join(', ');
      $('rc-volatility-note').textContent = `At retirement: ${topBuckets}${volBreakdown.length > 3 ? '...' : ''}. σ is time-varying through MC.`;
    }

    const numTrials = +($('rc-mc-trials').value || 500);
    const sigma = derivedSigma;
    // Show "running..." status; this may take a moment
    $('rc-r-success').textContent = '...';
    $('rc-r-success-sub').textContent = `running ${numTrials} trials...`;
    // Run async-ish: defer to next tick so UI shows the "running" state
    setTimeout(() => {
      try {
        const mc = runMonteCarlo(numTrials);
        lastMcResult = mc;
        // Populate success stat
        const pct = mc.successRate * 100;
        $('rc-r-success').textContent = pct.toFixed(1) + '%';
        const successBox = $('rc-success-stat');
        if (pct >= 90) {
          successBox.style.borderTopColor = 'var(--teal)';
        } else if (pct >= 75) {
          successBox.style.borderTopColor = 'var(--gold)';
        } else if (pct >= 50) {
          successBox.style.borderTopColor = 'var(--amber)';
        } else {
          successBox.style.borderTopColor = 'var(--red)';
        }
        const subParts = [`${mc.numTrials} trials · σ time-varying (retire ${(sigma*100).toFixed(1)}%)`];
        if (mc.numDepleted > 0 && mc.depPercentiles[50]) {
          subParts.push(`median depletion age ${mc.depPercentiles[50]}`);
        }
        $('rc-r-success-sub').textContent = subParts.join(' · ');

        // Render fan chart
        renderMonteCarloFanChart(mc);
      } catch (err) {
        $('rc-r-success').textContent = '—';
        $('rc-r-success-sub').textContent = 'MC error: ' + err.message;
        console.error('MC error:', err);
      }
    }, 10);

    $('rc-results').style.display = 'block';
  }

  // ============== Monte Carlo fan chart ==============
  function renderMonteCarloFanChart(mc) {
    if (!mc || !mc.ages.length) return;
    const realMode = (document.querySelector('input[name="rc-mc-real"]:checked')||{}).value || 'nominal';
    const bands = realMode === 'real' ? mc.realPercentileBands : mc.percentileBands;

    // Build datasets: median line + filled bands between percentiles
    // Stacked-area approach: lower-bound + (next - prev) for each band level
    // Use line fill: each upper percentile filled down to next lower
    const p5 = bands[5], p25 = bands[25], p50 = bands[50], p75 = bands[75], p95 = bands[95];

    if (chartMC) chartMC.destroy();
    chartMC = new Chart($('rc-chart-mc').getContext('2d'), {
      type: 'line',
      data: {
        labels: mc.ages,
        datasets: [
          {
            label: 'P95 (top 5% case)',
            data: p95,
            borderColor: 'rgba(26,106,85,0.4)',
            backgroundColor: 'rgba(26,106,85,0.08)',
            borderWidth: 1,
            fill: '+1',
            pointRadius: 0,
            tension: 0.18
          },
          {
            label: 'P75',
            data: p75,
            borderColor: 'rgba(26,106,85,0.55)',
            backgroundColor: 'rgba(26,106,85,0.15)',
            borderWidth: 1,
            fill: '+1',
            pointRadius: 0,
            tension: 0.18
          },
          {
            label: 'Median (P50)',
            data: p50,
            borderColor: 'rgba(154,113,36,0.95)',
            backgroundColor: 'rgba(154,113,36,0.15)',
            borderWidth: 2.5,
            fill: '+1',
            pointRadius: 0,
            tension: 0.18
          },
          {
            label: 'P25',
            data: p25,
            borderColor: 'rgba(154,113,36,0.55)',
            backgroundColor: 'rgba(154,113,36,0.10)',
            borderWidth: 1,
            fill: '+1',
            pointRadius: 0,
            tension: 0.18
          },
          {
            label: 'the Taxable sleeve (bottom 5% case)',
            data: p5,
            borderColor: 'rgba(133,32,32,0.7)',
            backgroundColor: 'rgba(133,32,32,0.08)',
            borderWidth: 1,
            fill: false,
            pointRadius: 0,
            tension: 0.18
          }
        ]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        interaction: { mode: 'nearest', axis: 'x', intersect: false },
        plugins: {
          legend: { labels: { color: tc('--ink2'), font: { family: 'JetBrains Mono', size: 9 }, boxWidth: 12 } },
          tooltip: {
            backgroundColor: tc('--chart-tt-bg'),
            titleColor: tc('--chart-tt-title'),
            bodyColor: tc('--chart-tt-body'),
            callbacks: {
              title: items => items.length ? `Age ${items[0].label}` : '',
              label: c => c.dataset.label + ': $' + Math.round(c.parsed.y).toLocaleString()
            }
          }
        },
        scales: {
          x: {
            ticks: { color: tc('--chart-tick'), font: { family: 'JetBrains Mono', size: 9 } },
            grid: { color: tc('--chart-grid') },
            title: { display: true, text: 'Age', color: tc('--ink3'), font: { family: 'JetBrains Mono', size: 10 } }
          },
          y: {
            ticks: { color: tc('--chart-tick'), font: { family: 'JetBrains Mono', size: 9 }, callback: v => '$' + (v/1000).toFixed(0) + 'K' },
            grid: { color: tc('--chart-grid') }
          }
        }
      }
    });

    // Update tag with depletion info
    const mcTag = $('rc-mc-tag');
    if (mcTag) {
      if (mc.numDepleted > 0 && mc.depPercentiles[50]) {
        mcTag.textContent = `${mc.numDepleted}/${mc.numTrials} depleted · median depletion ${mc.depPercentiles[50]}`;
      } else if (mc.numDepleted === 0) {
        mcTag.textContent = 'all trials solvent';
      } else {
        mcTag.textContent = `${mc.numDepleted}/${mc.numTrials} depleted`;
      }
    }
  }

  // Re-render MC fan chart on real/nominal toggle change
  function rerenderMcFromCache() {
    if (lastMcResult) renderMonteCarloFanChart(lastMcResult);
  }
  document.addEventListener('change', e => {
    if (e.target && e.target.matches && e.target.matches('input[name="rc-mc-real"]')) {
      rerenderMcFromCache();
    }
  });

  // ============== Per-account balance chart ==============
  function renderAccountsChart(log, ages, acctIds, acctLabels, acctColors) {
    if (!log || !log.length) return;
    const inflation = +$('rc-inflation').value / 100;
    const ageNow = +$('rc-age-now').value;
    // Read current view toggles
    const viewMode = (document.querySelector('input[name="rc-acct-view"]:checked')||{}).value || 'stacked';
    const realMode = (document.querySelector('input[name="rc-acct-real"]:checked')||{}).value || 'nominal';
    const isStacked = viewMode === 'stacked';
    const isReal = realMode === 'real';

    // Build datasets: one per account, year-by-year balance
    // Filter to accounts that have any balance during the simulation (skip empty ones)
    const usedAccts = acctIds.filter(id => log.some(r => (r.balances && r.balances[id]) > 0.01));

    const datasets = usedAccts.map(id => {
      const data = log.map((r, i) => {
        const raw = (r.balances && r.balances[id]) || 0;
        if (!isReal) return raw;
        // Convert nominal balance to real ($ in current dollars at ageNow)
        const yearsFromNow = r.age - ageNow;
        return raw / Math.pow(1 + inflation, yearsFromNow);
      });
      return {
        label: acctLabels[id] || id,
        data: data,
        backgroundColor: acctColors[id] || 'rgba(120,120,120,0.7)',
        borderColor: (acctColors[id] || 'rgba(120,120,120,0.9)').replace('0.85','0.95').replace('0.7','0.95'),
        borderWidth: isStacked ? 0 : 1.5,
        pointRadius: 0,
        tension: 0.18,
        fill: isStacked ? true : false
      };
    });

    if (chartAccounts) chartAccounts.destroy();
    chartAccounts = new Chart($('rc-chart-accounts').getContext('2d'), {
      type: 'line',
      data: { labels: ages, datasets: datasets },
      options: {
        responsive: true, maintainAspectRatio: false,
        interaction: { mode: 'nearest', axis: 'x', intersect: false },
        plugins: {
          legend: { labels: { color: tc('--ink2'), font: { family: 'JetBrains Mono', size: 9 }, boxWidth: 10 } },
          tooltip: {
            backgroundColor: tc('--chart-tt-bg'), titleColor: tc('--chart-tt-title'),
            bodyColor: tc('--chart-tt-body'),
            callbacks: {
              title: items => items.length ? `Age ${items[0].label}` : '',
              label: c => c.dataset.label + ': $' + Math.round(c.parsed.y).toLocaleString()
            }
          }
        },
        scales: {
          x: {
            stacked: isStacked,
            ticks: { color: tc('--chart-tick'), font: { family: 'JetBrains Mono', size: 9 } },
            grid: { color: tc('--chart-grid') },
            title: { display: true, text: 'Age', color: tc('--ink3'), font: { family: 'JetBrains Mono', size: 10 } }
          },
          y: {
            stacked: isStacked,
            ticks: { color: tc('--chart-tick'), font: { family: 'JetBrains Mono', size: 9 }, callback: v => '$' + (v/1000).toFixed(0) + 'K' },
            grid: { color: tc('--chart-grid') }
          }
        }
      }
    });
  }

  // ============== Roth vs Traditional crossover chart ==============
  function renderCrossoverChart(log, ages) {
    if (!log || !log.length) return;
    // Get the per-year current marginal rate and constant retirement marginal rate
    const currentRates = log.map(r => r.isContributing ? r.currentMarginalRate * 100 : null);
    const retireRate = (log._avgRetireMarginal || 0) * 100;
    const retireRateLine = log.map(() => retireRate);

    // Build crossover marker if we found one
    const crossoverAge = log._crossoverAge;
    const crossoverDir = log._crossoverDirection;
    const peakRate = Math.max(...currentRates.filter(v => v !== null), retireRate, 0.01) * 1.1;
    const crossoverLineData = crossoverAge ? ages.map(a => a === crossoverAge ? peakRate : null) : null;

    if (chartCrossover) chartCrossover.destroy();
    const datasets = [
      {
        label: 'Current marginal rate (Roth cost / Trad savings)',
        data: currentRates,
        borderColor: 'rgba(154,113,36,0.95)',
        backgroundColor: 'rgba(154,113,36,0.10)',
        fill: false,
        tension: 0.18,
        pointRadius: 0,
        borderWidth: 2,
        spanGaps: false,
        order: 2
      },
      {
        label: `Projected retirement rate (Trad withdrawal cost) — ${retireRate.toFixed(1)}%`,
        data: retireRateLine,
        borderColor: 'rgba(26,106,85,0.95)',
        backgroundColor: 'rgba(26,106,85,0.05)',
        fill: false,
        tension: 0,
        pointRadius: 0,
        borderWidth: 2,
        borderDash: [6, 4],
        order: 1
      }
    ];
    if (crossoverLineData) {
      datasets.push({
        label: `Crossover (age ${crossoverAge})`,
        data: crossoverLineData,
        borderColor: 'rgba(133,32,32,0.85)',
        backgroundColor: 'rgba(133,32,32,0.85)',
        borderWidth: 0,
        pointRadius: 0,
        type: 'bar',
        barThickness: 2,
        order: 0
      });
    }

    chartCrossover = new Chart($('rc-chart-crossover').getContext('2d'), {
      type: 'line',
      data: { labels: ages, datasets: datasets },
      options: {
        responsive: true, maintainAspectRatio: false,
        plugins: {
          legend: { labels: { color: tc('--ink2'), font: { family: 'JetBrains Mono', size: 9 }, boxWidth: 12 } },
          tooltip: {
            backgroundColor: tc('--chart-tt-bg'), titleColor: tc('--chart-tt-title'),
            bodyColor: tc('--chart-tt-body'),
            filter: ctx => !ctx.dataset.label.startsWith('Crossover'),
            callbacks: {
              title: items => items.length ? `Age ${items[0].label}` : '',
              label: c => c.dataset.label.split(' (')[0] + ': ' + (c.parsed.y).toFixed(1) + '%'
            }
          }
        },
        scales: {
          x: { ticks: { color: tc('--chart-tick'), font: { family: 'JetBrains Mono', size: 9 } }, grid: { color: tc('--chart-grid') }, title: { display: true, text: 'Age', color: tc('--ink3'), font: { family: 'JetBrains Mono', size: 10 } } },
          y: { ticks: { color: tc('--chart-tick'), font: { family: 'JetBrains Mono', size: 9 }, callback: v => v.toFixed(0) + '%' }, grid: { color: tc('--chart-grid') }, title: { display: true, text: 'Marginal tax rate (fed + MA)', color: tc('--ink3'), font: { family: 'JetBrains Mono', size: 10 } } }
        }
      }
    });

    // Render the callout
    const callout = $('rc-crossover-callout');
    const tag = $('rc-crossover-tag');
    if (!callout) return;

    // Find current marginal rate at the user's current age (first year)
    const firstContrib = log.find(r => r.isContributing);
    const currMR = firstContrib ? firstContrib.currentMarginalRate * 100 : 0;

    let calloutClass = 'rc-info';
    let recommendation = '';
    let tagText = '';
    if (retireRate <= 0) {
      calloutClass = 'rc-warn';
      recommendation = `<strong>Insufficient retirement income to evaluate.</strong> The simulation produces $0 of pretax withdrawals during retirement (likely because all balances are already Roth or the drawdown order doesn't touch pretax buckets). The Roth-vs-Trad comparison requires a meaningful Traditional balance to be drawn down. Consider increasing the savings rate, lowering retirement spending, or changing the drawdown order.`;
      tagText = 'no retirement Trad activity';
    } else if (currMR > retireRate) {
      calloutClass = 'rc-info';
      const gap = currMR - retireRate;
      recommendation = `<strong>Traditional currently favored.</strong> The investor's current marginal rate (<strong>${currMR.toFixed(1)}%</strong>) is <strong>${gap.toFixed(1)}pp higher</strong> than the projected retirement rate (${retireRate.toFixed(1)}%). Each dollar contributed pre-tax saves more in current taxes than one will pay on it in retirement. ${crossoverAge ? `<br><br>Reaches crossover at <strong>age ${crossoverAge}</strong> — at that point Roth becomes optimal.` : ''}`;
      tagText = `Trad favored by ${gap.toFixed(1)}pp now`;
    } else if (currMR < retireRate) {
      calloutClass = 'rc-info';
      const gap = retireRate - currMR;
      recommendation = `<strong>Roth currently favored.</strong> The investor's current marginal rate (<strong>${currMR.toFixed(1)}%</strong>) is <strong>${gap.toFixed(1)}pp lower</strong> than the projected retirement rate (${retireRate.toFixed(1)}%). Pay tax now at the lower rate; withdraw tax-free later. ${crossoverAge ? `<br><br>Reaches crossover at <strong>age ${crossoverAge}</strong> — at that point Trad becomes optimal.` : ''}`;
      tagText = `Roth favored by ${gap.toFixed(1)}pp now`;
    } else {
      calloutClass = 'rc-info';
      recommendation = `<strong>Roth and Traditional are tied.</strong> The investor's current rate (${currMR.toFixed(1)}%) matches projected retirement rate (${retireRate.toFixed(1)}%). At this point the choice is determined by other factors — tax diversification, RMDs, and estate planning.`;
      tagText = 'tied at break-even';
    }

    callout.innerHTML = `<div class="${calloutClass}">${recommendation}</div>`;
    if (tag) tag.textContent = tagText;
  }

  // Re-render accounts chart on view-toggle change (without re-running simulation)
  function rerenderAccountsChartFromCache() {
    if (!lastSimLog) return;
    const ages = lastSimLog.map(r => r.age);
    const acctIds = ['hsa','k401-match','k401-match-trad','k401-match-aftertax','rira','sira','k401-rest','k401-rest-trad','megabd','taxable'];
    const acctLabels = {
      'hsa':'HSA',
      'k401-match':'Roth 401k EE+Match',
      'k401-match-trad':'Pre-tax 401k Match',
      'k401-match-aftertax':'After-tax 401k Match',
      'rira':'Roth IRA','sira':'Spousal IRA',
      'k401-rest':'Roth 401k EE Rest',
      'k401-rest-trad':'Pre-tax 401k EE',
      'megabd':'Mega-Backdoor','taxable':'Taxable'
    };
    const acctColors = {
      'hsa':'rgba(26,106,85,0.85)',
      'k401-match':'rgba(154,113,36,0.85)',
      'k401-match-trad':'rgba(112,82,28,0.85)',
      'k401-match-aftertax':'rgba(192,140,46,0.85)',
      'rira':'rgba(42,96,32,0.85)',
      'sira':'rgba(74,32,128,0.85)',
      'k401-rest':'rgba(138,80,16,0.85)',
      'k401-rest-trad':'rgba(95,55,8,0.85)',
      'megabd':'rgba(133,32,32,0.85)',
      'taxable':'rgba(26,74,122,0.85)'
    };
    renderAccountsChart(lastSimLog, ages, acctIds, acctLabels, acctColors);
  }
  // Wire up the view toggles
  document.querySelectorAll('input[name="rc-acct-view"], input[name="rc-acct-real"]').forEach(el => {
    el.addEventListener('change', rerenderAccountsChartFromCache);
  });

  // ============== Run button ==============
  $('rc-run').addEventListener('click', () => {
    try {
      const log = simulate();
      lastSimLog = log; // cache for view-toggle re-renders
      renderResults(log);
      // Scroll to results
      setTimeout(() => $('rc-results').scrollIntoView({ behavior: 'smooth', block: 'start' }), 100);
    } catch (err) {
      alert('Simulation error: ' + err.message);
      console.error(err);
    }
  });

  $('rc-reset-all').addEventListener('click', () => {
    if (!confirm('Reset all calculator inputs to defaults?')) return;
    stepRows = JSON.parse(JSON.stringify(DEFAULT_STEPS));
    rateRows = JSON.parse(JSON.stringify(DEFAULT_RATES));
    taxRateRows = JSON.parse(JSON.stringify(DEFAULT_TAX_RATES));
    acctRows = JSON.parse(JSON.stringify(DEFAULT_ACCTS));
    renderStepTable();
    renderRateTable();
    renderTaxRateTable();
    renderAcctTable();
    $('rc-results').style.display = 'none';
  });

  // ============== Render fund reference list (read-only details panel) ==============
  function renderFundList(){
    const tbody = $('rc-fundlist-tbody');
    if (!tbody) return;
    const catLabels = {
      'recommended': '★ Recommended',
      'optimized':   'Optimized Roth/Taxable sleeves',
      'variant':     'Variants α–ζ',
      'multi-etf':   'Multi-ETF Popular',
      'single-fund': 'Single-Fund Equity',
      '401k':        '401k Mutual-Fund Only',
      'tdf':         'Target Date Funds',
      'bond':        'Bonds (drawdown)'
    };
    const useCases = {
      // Recommended — top picks from the analysis
      'IntlAv2': '★ Best combined: Roth (intl-tilt Roth sleeve) + Taxable (intl-tilt Taxable sleeve+TLH). $749K @ 40yr.',
      'IntlDv2': '★ Best standalone Taxable: intl-tilt Taxable sleeve alone with Wealthfront TLH. $752K @ 40yr.',
      'IntlC':   '★ Best Roth-only: intl-tilt Roth sleeve alone, no Wealthfront. 11 funds. $743K @ 40yr.',
      'IntlP3':  '★ Best deeper Roth-only: 13 funds, manager-balanced DFA+Avantis. $775K @ 40yr.',
      // Optimized Roth/Taxable sleeves (pre-international-tilt baseline)
      'OptA':    'Combined: optimized Roth sleeve (Roth) + optimized Taxable sleeve (Taxable+TLH). Pre-Intl-tilt baseline.',
      'OptD':    'Standalone Taxable: optimized Taxable sleeve alone with Wealthfront TLH. AVUV-in-WF version.',
      'OptB':    'Combined no-TLH: optimized Roth sleeve + optimized Taxable sleeve without harvesting. Conservative TLH assumption.',
      'OptE':    'Standalone Taxable no-TLH: optimized Taxable sleeve alone, no Wealthfront. Comparison baseline.',
      'IntlEv2': 'intl-tilt Taxable sleeve standalone, no TLH. Use only if avoiding Wealthfront fees.',
      'IntlBv2': 'Intl-tilt combined no-TLH: intl-tilt Roth sleeve + intl-tilt Taxable sleeve without harvesting.',
      // Variants α-ζ from §1bc
      'VarBeta':  '✗ Rejected: 40% SCV (DFAT+AVUV) — vol σ~26% exceeds risk budget.',
      'VarEps':   'Option: 60% DFUV + 40% AVDV — two-fund factor simplification, no EM.',
      'VarGamma': 'Marginal: 95% optimized Roth sleeve + 5% QMOM momentum — small added complexity.',
      'VarZeta':  'Alternative: 5-fund DFA-avoidant (VTI+VXUS+AVUV+AVDV+AVES) for Avantis-only.',
      'VarDelta': '✗ Rejected: 30% AVUV / 70% BND Larry Portfolio — wrong horizon for 40+yr.',
      // Multi-ETF popular portfolios
      'Merriman': '10 equal-weight slices across factor/geography. 100% equity.',
      'Swedroe':  '5-fund SCV-heavy: VTI+VXUS base + AVUV+AVDV+AVES factor tilt.',
      'BogH3':    'Classic 3-fund: VTI 60% + VXUS 30% + BND 10%. 90/10 stock/bond.',
      'Ferri4':   'Core-4: VTI+VXUS+VNQ+BND. 80/20 with REIT diversifier.',
      'GoldButterfly': 'Permanent Portfolio variant: 20% each VTI/AVUV/TLT/BIL/GLD. 40% equity.',
      // Single-fund equity
      'AVGE': 'Single-fund factor-tilted global. Best for one-fund simplicity in any account.',
      'DFAW': 'Single-fund DFA global. Mild factor tilt, broader diversification.',
      'VT':   'Single-fund cap-weighted total world. No factor tilt; market-only exposure.',
      // 401k mutual-fund-only (§3ag)
      'K401A': '★ Best 401k: 50/30/20 intl-tilt with FSKAX+DFSTX+FSMDX+FSPSX+FPADX. 5 funds.',
      'K401B': 'Active alternative within Fidelity menu. Higher ER (~0.28%) — generally avoid.',
      'K401C': 'Simplest 401k: pure 3-fund FSKAX+FSPSX+FPADX. No factor tilt; lowest ER.',
      // Target date funds
      'TDFidx': 'Index TDF (VTTSX/VLXVX/FFLEX/FFIJX). Auto-glide path; ~90/10 stock/bond now.',
      'FFSFX':  '✗ Avoid: active TDF with 0.75% ER. ~$300K of lifetime fee drag.',
      // Bonds
      'BND':    'Bond index — for drawdown phase or glide-path use. Not for accumulation.'
    };
    let html = '';
    Object.keys(catLabels).forEach(cat => {
      const matching = Object.keys(FUNDS).filter(k => FUNDS[k].cat === cat);
      matching.forEach(k => {
        html += `<tr><td>${catLabels[cat]}</td><td>${FUNDS[k].name}</td><td style="text-align:right;font-family:'JetBrains Mono',monospace">${FUNDS[k].ret.toFixed(2)}%</td><td style="font-size:.62rem;color:var(--ink3)">${useCases[k]||'—'}</td></tr>`;
      });
    });
    tbody.innerHTML = html;
  }

  // ============== Tax method visibility toggle ==============
  function updateTaxMethodVisibility() {
    const method = $('rc-draw-tax-method').value;
    const flatWrap = $('rc-flat-tax-wrap');
    if (flatWrap) flatWrap.style.display = method === 'flat' ? '' : 'none';
  }
  $('rc-draw-tax-method').addEventListener('change', updateTaxMethodVisibility);

  // ============== TLH alpha note updater ==============
  // Dynamically updates the help text under the TLH alpha checkbox based on whether
  // the assigned Taxable bucket fund already includes TLH (warns about double-counting).
  function updateTaxableTlhNote() {
    const note = $('rc-taxable-tlh-note');
    const checkbox = $('rc-taxable-tlh-on');
    if (!note || !checkbox) return;
    const taxableAcct = acctRows.find(a => a.id === 'taxable');
    if (!taxableAcct) return;
    const fund = FUNDS[taxableAcct.fundKey];
    if (!fund) return;
    const isOn = checkbox.checked;
    if (fund.tlhIncluded && isOn) {
      note.innerHTML = `<strong style="color:var(--red)">⚠ Double-counting risk:</strong> "${fund.name}" already includes TLH alpha in its ${fund.ret.toFixed(2)}% net return. Leaving the box checked will overstate returns. Uncheck it, or pick a fund without baked-in TLH (e.g., AVGE, Bogleheads 3-Fund, IntlC, IntlP3).`;
    } else if (fund.tlhIncluded) {
      note.innerHTML = `<strong style="color:var(--teal)">✓ TLH already baked in</strong> to "${fund.name}" (${fund.ret.toFixed(2)}% net). Leave this unchecked to avoid double-counting.`;
    } else if (isOn) {
      note.innerHTML = `Applying +0.70%/yr to "${fund.name}" → effective ${(fund.ret + 0.70).toFixed(2)}% on Taxable bucket. (Khang et al. 2023 40-year career-blended estimate; assumes direct-indexing service like Wealthfront, Frec, or Schwab DI.)`;
    } else {
      note.innerHTML = `"${fund.name}" does NOT include TLH alpha. Check this box if one is using a direct-indexing service (Wealthfront, Frec, Schwab DI) on this fund.`;
    }
  }
  $('rc-taxable-tlh-on').addEventListener('change', updateTaxableTlhNote);
  // Re-render note when fund selection changes (account-table dropdowns trigger re-render)
  document.addEventListener('change', e => {
    if (e.target && e.target.matches && e.target.matches('select[data-f="fundKey"]')) {
      updateTaxableTlhNote();
    }
  });

  // ============== Init ==============
  renderStepTable();
  renderRateTable();
  renderTaxRateTable();
  renderAcctTable();
  renderFundList();
  updateTaxMethodVisibility();
  updateTaxableTlhNote();

})();


/* ============================================================
   ALLOCATION CALCULATOR (§3c)
   Pick a portfolio, enter $, get per-holding dollar breakdown.
   ============================================================ */
(function(){
  const $ = id => document.getElementById(id);

  // Approximate share prices (USD), mid-2026 estimates — share-count display only.
  const PRICES = {
    VTI: 295, VXUS: 68, VTV: 175, VB: 245, VBR: 200, VNQ: 92, VNQI: 52,
    VEA: 53, VWO: 47, VT: 122, BND: 73, TLT: 92, BIL: 92, GLD: 215,
    AVUV: 102, AVDV: 78, AVES: 62, AVUS: 105, AVDE: 72, AVEM: 60,
    AVLV: 105, AVIV: 80, AVGE: 85, DFAW: 35,
    DFUV: 52, DFAC: 42, DFAT: 58, DFSV: 48, DFIC: 38, DISV: 42,
    DFAX: 40, DFEM: 38, DFAU: 45, DFAI: 40, DFAE: 38, QMOM: 75
  };

  const NAMES = {
    VTI:'Vanguard Total Stock Market', VXUS:'Vanguard Total International',
    VTV:'Vanguard US Large-Cap Value', VB:'Vanguard US Small-Cap Blend',
    VBR:'Vanguard US Small-Cap Value', VNQ:'Vanguard US REITs',
    VNQI:'Vanguard Intl REITs', VEA:'Vanguard Developed Markets',
    VWO:'Vanguard Emerging Markets', VT:'Vanguard Total World Stock',
    BND:'Vanguard Total Bond Market', TLT:'iShares 20+ Yr Treasury',
    BIL:'SPDR 1-3 Mo T-Bill', GLD:'SPDR Gold Shares',
    AVUV:'Avantis US Small Cap Value', AVDV:'Avantis Intl Small Cap Value',
    AVES:'Avantis EM Value', AVUS:'Avantis US Equity',
    AVDE:'Avantis Intl Equity', AVEM:'Avantis EM Equity',
    AVLV:'Avantis US Large Cap Value', AVIV:'Avantis Intl Large Cap Value',
    DFUV:'DFA US Marketwide Value', DFAC:'DFA US Core Equity 2',
    DFAT:'DFA US Targeted Value', DFSV:'DFA US Small Cap Value',
    DFIC:'DFA Intl Core Equity 2', DISV:'DFA Intl Small Cap Value',
    DFAX:'DFA World ex-US Core 2', DFEM:'DFA EM Core Equity 2',
    DFAU:'DFA US Equity Market', DFAI:'DFA International Core',
    DFAE:'DFA Emerging Markets Core', QMOM:'Alpha Architect US Momentum',
    AVGE:'Avantis All Equity Markets ETF', DFAW:'DFA World Equity ETF'
  };

  const PORTFOLIOS = {
    'IntlAv2': { label: '★ The Full Build — Roth sleeve (Deep-Factor Global 50/30/20)', note: 'Two-account strategy: deep-factor global in Roth + harvest-optimized value in Wealthfront taxable. This shows the Roth sleeve (11-fund, 50/30/20 US/intl/EM). For the taxable sleeve, pick "Taxable-Only — Harvest-Optimized Value".', holdings: [
      ['DFUV',13],['DFAC',15],['AVLV',15],['DFAT',7],['DFIC',7.5],['AVIV',7.5],['DISV',7.5],['AVDV',7.5],['DFAX',6.7],['DFEM',6.7],['AVES',6.6]
    ]},
    'IntlDv2': { label: '★ Taxable-Only — Harvest-Optimized Value (50/30/20)', note: 'Six-fund taxable portfolio designed for Wealthfront tax-loss harvesting; AVUV/DFSV harvest pair. Hold in a taxable brokerage.', holdings: [
      ['AVUS',30],['AVUV',12],['VTI',8],['AVDE',25],['VXUS',5],['AVEM',20]
    ]},
    'IntlC': { label: '★ Roth-Forward Simple — 11-Fund Deep Factor', note: '11-fund deep-factor global portfolio; hold in Roth/tax-advantaged. The simplest of the recommended builds.', holdings: [
      ['DFUV',16],['DFAC',12],['AVLV',12],['DFSV',12],['AVUV',12],['DFIC',6],['AVIV',6],['DISV',6],['AVDV',6],['DFAX',4],['DFEM',4],['AVES',4]
    ]},
    'IntlP3': { label: 'Deep-Factor Global — 13-Fund Dual-Manager', note: 'Deepest factor tilt with a DFA+Avantis dual-manager split for resilience. More funds to maintain than the 11-fund build.', holdings: [
      ['AVUS',10],['DFAU',7],['DFUV',8],['AVLV',7],['AVUV',10],['DFSV',8],['AVDE',6],['DFAI',6],['AVDV',10],['DISV',8],['AVEM',5],['DFAE',5],['AVES',10]
    ]},
    'OptA': { label: 'Avantis/DFA Blend 64/28/8 — Roth sleeve + Taxable TLH', note: 'Pre-international-tilt baseline (64% US). Roth sleeve shown; pair with "Avantis Value 64/28/8 — Taxable+TLH".', holdings: [
      ['DFUV',16],['DFAC',18],['AVLV',18],['DFAT',12],['DFIC',6],['AVIV',6],['DISV',6],['AVDV',6],['DFAX',4],['DFEM',4],['AVES',4]
    ]},
    'OptD': { label: 'Avantis Value 64/28/8 — Taxable + TLH', note: 'Six-fund taxable with AVUV in Wealthfront for harvesting. 64% US weighting.', holdings: [
      ['AVUS',36],['AVUV',12],['VTI',16],['AVDE',24],['VXUS',4],['AVEM',8]
    ]},
    'OptB': { label: 'Avantis/DFA Blend 64/28/8 — no TLH', note: 'Same holdings as the TLH pair, assuming no harvesting. Roth sleeve shown.', holdings: [
      ['DFUV',16],['DFAC',18],['AVLV',18],['DFAT',12],['DFIC',6],['AVIV',6],['DISV',6],['AVDV',6],['DFAX',4],['DFEM',4],['AVES',4]
    ]},
    'OptE': { label: 'Avantis Value 64/28/8 — no TLH', note: 'Six-fund taxable without harvesting. 64% US weighting.', holdings: [
      ['AVUS',36],['AVUV',12],['VTI',16],['AVDE',24],['VXUS',4],['AVEM',8]
    ]},
    'IntlEv2': { label: 'Avantis Global Value 50/30/20 — no TLH', note: 'International-tilt taxable sleeve without harvesting.', holdings: [
      ['AVUS',30],['AVUV',12],['VTI',8],['AVDE',25],['VXUS',5],['AVEM',20]
    ]},
    'IntlBv2': { label: 'Deep-Factor Global 50/30/20 — no TLH', note: 'Combined deep-factor build without harvesting. Roth sleeve (11-fund, 50/30/20) shown.', holdings: [
      ['DFUV',13],['DFAC',15],['AVLV',15],['DFAT',7],['DFIC',7.5],['AVIV',7.5],['DISV',7.5],['AVDV',7.5],['DFAX',6.7],['DFEM',6.7],['AVES',6.6]
    ]},
    'VarBeta': { label: 'Concentrated Small-Value (rejected — σ too high)', note: 'Concentrated small/value, high volatility (~26%). Rejected for being too undiversified.', holdings: [
      ['DFAT',20],['AVUV',20],['DFUV',18],['AVLV',18],['DFIC',12],['AVDV',12]
    ]},
    'VarEps': { label: 'Two-Fund Deep Value (US value + intl small)', note: 'Minimalist deep value: US marketwide value + intl small value.', holdings: [
      ['DFUV',60],['AVDV',40]
    ]},
    'VarGamma': { label: 'Deep-Factor + Momentum overlay', note: 'Deep-factor blend at 95% + a 5% momentum sleeve (QMOM).', holdings: [
      ['DFUV',15.2],['DFAC',17.1],['AVLV',17.1],['DFAT',11.4],['DFIC',5.7],['AVIV',5.7],['DISV',5.7],['AVDV',5.7],['DFAX',3.8],['DFEM',3.8],['AVES',3.8],['QMOM',5]
    ]},
    'VarZeta': { label: 'Avantis-Only Factor (PWL-style 5-fund)', note: 'Avantis-only factor portfolio, DFA-avoidant.', holdings: [
      ['VTI',22],['AVUV',22],['VXUS',22],['AVDV',22],['AVES',12]
    ]},
    'VarDelta': { label: 'Larry Portfolio 30/70 (rejected — wrong horizon)', note: '30% small value / 70% bonds. Low risk/return — wrong fit for a 40-year horizon.', holdings: [
      ['AVUV',30],['BND',70]
    ]},
    'Merriman': { label: 'Merriman Ultimate Buy-&-Hold (10-fund)', note: 'Equal-weight slices across factor and geography.', holdings: [
      ['VTI',10],['VTV',10],['VB',10],['VBR',10],['VNQ',10],['VEA',10],['AVIV',10],['AVDV',10],['VNQI',10],['VWO',10]
    ]},
    'Swedroe': { label: 'Swedroe 5-Fund Factor', note: 'SCV-heavy with broad-market base.', holdings: [
      ['VTI',30],['AVUV',30],['VXUS',15],['AVDV',15],['AVES',10]
    ]},
    'BogH3': { label: 'Bogleheads Three-Fund', note: 'Classic 90/10 cap-weighted.', holdings: [
      ['VTI',60],['VXUS',30],['BND',10]
    ]},
    'Ferri4': { label: 'Ferri Core-4', note: '80/20 with REIT diversifier.', holdings: [
      ['VTI',48],['VXUS',24],['VNQ',8],['BND',20]
    ]},
    'GoldButterfly': { label: 'Golden Butterfly', note: '40% equity permanent-portfolio variant.', holdings: [
      ['VTI',20],['AVUV',20],['TLT',20],['BIL',20],['GLD',20]
    ]},
    'AVGE': { label: 'AVGE \u2014 Avantis All Equity (single fund)', note: 'One-ticker factor-tilted global equity.', holdings: [['AVGE',100]] },
    'DFAW': { label: 'DFAW \u2014 DFA World Equity (single fund)', note: 'One-ticker DFA global.', holdings: [['DFAW',100]] },
    'VT': { label: 'VT \u2014 Vanguard Total World (single fund)', note: 'One-ticker cap-weighted global, ~60% US.', holdings: [['VT',100]] }
  };

  const sel = $('ac-portfolio');
  if (!sel) return;
  const groups = [
    ['Recommended', ['IntlAv2','IntlDv2','IntlC']],
    ['Alternative builds', ['IntlP3','OptA','OptD','OptB','OptE','IntlEv2','IntlBv2']],
    ['Variants', ['VarBeta','VarEps','VarGamma','VarZeta','VarDelta']],
    ['Multi-ETF', ['Merriman','Swedroe','BogH3','Ferri4','GoldButterfly']],
    ['Single-fund', ['AVGE','DFAW','VT']]
  ];
  groups.forEach(g => {
    const og = document.createElement('optgroup');
    og.label = g[0];
    g[1].forEach(k => {
      const o = document.createElement('option');
      o.value = k;
      o.textContent = PORTFOLIOS[k].label;
      og.appendChild(o);
    });
    sel.appendChild(og);
  });
  sel.value = 'IntlC';

  function render() {
    const port = PORTFOLIOS[sel.value];
    if (!port) return;
    const amount = +($('ac-amount').value || 0);
    const showShares = $('ac-shares').value === '1';
    const totalW = port.holdings.reduce((s, h) => s + h[1], 0);

    $('ac-portfolio-meta').textContent = port.holdings.length + ' holding' + (port.holdings.length>1?'s':'') + ' \u00b7 weights sum to ' + totalW.toFixed(0) + '%';

    $('ac-head').innerHTML = '<th>Ticker</th><th>Fund</th><th>Weight</th><th>Amount</th>' + (showShares ? '<th>~Price</th><th>~Shares</th>' : '');

    const tbody = $('ac-tbody');
    tbody.innerHTML = '';
    let allocatedTotal = 0;
    port.holdings.forEach(h => {
      const tk = h[0], w = h[1];
      const dollars = amount * w / totalW;
      allocatedTotal += dollars;
      const price = PRICES[tk];
      const shares = (showShares && price) ? dollars / price : null;
      const tr = document.createElement('tr');
      tr.innerHTML =
        '<td style="font-weight:600">' + tk + '</td>' +
        '<td style="text-align:left">' + (NAMES[tk] || '\u2014') + '</td>' +
        '<td>' + w + '%</td>' +
        '<td>$' + dollars.toLocaleString(undefined,{minimumFractionDigits:2,maximumFractionDigits:2}) + '</td>' +
        (showShares ? '<td>' + (price ? '$'+price : 'n/a') + '</td><td>' + (shares!==null ? shares.toFixed(2)+' ('+Math.floor(shares)+' whole)' : 'n/a') + '</td>' : '');
      tbody.appendChild(tr);
    });

    $('ac-foot').innerHTML = '<tr style="border-top:2px solid var(--rule2);font-weight:700">' +
      '<td>TOTAL</td><td style="text-align:left">' + port.holdings.length + ' funds</td><td>' + totalW.toFixed(0) + '%</td>' +
      '<td>$' + allocatedTotal.toLocaleString(undefined,{minimumFractionDigits:2,maximumFractionDigits:2}) + '</td>' +
      (showShares ? '<td></td><td></td>' : '') + '</tr>';

    let noteText = port.note;
    if (showShares) noteText += ' Share prices are rough mid-2026 estimates for convenience only \u2014 verify live prices before trading. Most brokers (Fidelity, Schwab, Wealthfront) support fractional shares; if the investorrs requires whole shares, use the "whole" figures and hold the remainder in cash.';
    $('ac-note').innerHTML = '<strong>Note:</strong> ' + noteText;
  }

  sel.addEventListener('change', render);
  $('ac-amount').addEventListener('input', render);
  $('ac-shares').addEventListener('change', render);
  render();
})();

</script>

</body>
</html>
