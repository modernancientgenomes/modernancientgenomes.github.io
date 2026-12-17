---
title: "euka vs quicksand on the same database: an interactive comparison"
tags:
  - benchmarking
  - ancient DNA
  - sedimentary DNA
  - euka
  - quicksand
author: Gabriel Renaud
member: gabriel-renaud
---

Two tools tell you which animals left their mitochondrial DNA in a sediment sample: our own
[euka](https://doi.org/10.1111/2041-210X.14214) (part of [vgan](https://github.com/grenaud/vgan)),
which maps reads to a pangenome graph of each taxon, and
[quicksand](https://doi.org/10.1093/molbev/msaf305) from the MPI for Evolutionary Anthropology,
which classifies reads with k-mers and then maps them to the best reference. They usually run on different
reference databases, so a difference in results can come from the database rather than the method. Here we
gave both tools **the same genomes**: we built a quicksand database from exactly the mitogenomes in euka's
database, and asked how many of the taxa present each tool finds, and how many it invents.

The short answer: with the settings euka shipped until now, quicksand finds far more. The bottleneck is euka's
detection filter, not its mapping. A new detection rule in vgan v4.1.0 (`--detect adaptive`) closes that gap on
these data. You can check every number below.

## The test

We used the nine simulated sediment datasets of the euka paper: cave, permafrost and human cave, each without,
with medium and with high ancient DNA damage. Real samples are often shallow, so we kept only **0.1%, 0.3%, 1%,
3% or 10%** of the reads, ten random draws each: 450 samples. Each tool reports taxonomic groups, and the two
tools do not draw the groups the same way, so we scored both on 231 shared groups (families or sets of families, merged where
one tool's group spans several of the other's). A detection is *true* if reads of that group were simulated
in the sample, *false* otherwise. We report two scopes: mammals only, the usual target of sediment studies,
and all taxa (mammals, birds, reptiles, amphibians, fish and arthropods).

## Each tool as it comes

This is what you get if you run each tool with its default settings. Use the buttons to switch between mammals
and all taxa, and between the environments.

<style>
.evq { --classic: #6b9bc3; --ada: #12355b; --qs: #d0661a; --ink: #1d1d1f; --muted: #5f6368; --grid: #e4e6ea;
  font-family: "Poppins", sans-serif; margin: 1.5rem 0 2rem; color: var(--ink); }
.evq-controls { display: flex; flex-wrap: wrap; gap: 0.5rem 1.25rem; align-items: center; margin-bottom: 0.75rem; font-size: 0.85rem; }
.evq-seg { display: inline-flex; border: 1px solid #c7ccd3; border-radius: 6px; overflow: hidden; }
.evq-seg button { font: inherit; font-size: 0.82rem; padding: 0.3rem 0.75rem; border: 0; background: #fff; color: var(--ink); cursor: pointer; }
.evq-seg button + button { border-left: 1px solid #c7ccd3; }
.evq-seg button[aria-pressed="true"] { background: #0277bd; color: #fff; }
.evq-seg button:disabled { color: #b0b4ba; cursor: default; }
.evq select { font: inherit; font-size: 0.82rem; padding: 0.25rem 0.4rem; border: 1px solid #c7ccd3; border-radius: 6px; background: #fff; }
.evq-label { color: var(--muted); font-size: 0.78rem; text-transform: uppercase; letter-spacing: 0.04em; margin-right: 0.35rem; }
.evq-legend { display: flex; flex-wrap: wrap; gap: 0.4rem 1.2rem; font-size: 0.8rem; color: var(--ink); margin: 0.25rem 0 0.5rem; }
.evq-legend span { display: inline-flex; align-items: center; gap: 0.4rem; }
.evq-key { width: 14px; height: 10px; border-radius: 2px; display: inline-block; }
.evq-plot { position: relative; width: 100%; }
.evq-plot svg { display: block; width: 100%; height: auto; overflow: visible; }
.evq-plot text { font-family: "Poppins", sans-serif; }
.evq-tip { position: absolute; pointer-events: none; background: #fff; border: 1px solid #c7ccd3; border-radius: 6px;
  box-shadow: 0 2px 8px #0000001f; padding: 0.4rem 0.6rem; font-size: 0.78rem; line-height: 1.35; max-width: 260px; z-index: 5; }
.evq-tip b { font-weight: 600; }
.evq-tablewrap { overflow-x: auto; margin-top: 0.75rem; }
.evq table { border-collapse: collapse; font-size: 0.8rem; width: 100%; min-width: 520px; }
.evq th, .evq td { padding: 0.3rem 0.5rem; text-align: right; border-bottom: 1px solid var(--grid); white-space: nowrap; }
.evq th:first-child, .evq td:first-child { text-align: left; }
.evq thead th { color: var(--muted); font-weight: 500; }
.evq td .fp { color: var(--muted); }
.evq-readout { font-size: 0.85rem; margin-top: 0.6rem; line-height: 1.5; }
.evq-note { font-size: 0.78rem; color: var(--muted); margin-top: 0.4rem; }
</style>
<div class="evq" id="evq-bars">
  <div class="evq-controls">
    <span><span class="evq-label">Taxa</span><span class="evq-seg" data-ctl="scope"><button data-v="mammal" aria-pressed="true">Mammals</button><button data-v="all" aria-pressed="false">All taxa</button></span></span>
    <span><span class="evq-label">Environment</span><select data-ctl="env"><option value="pooled">All three</option><option value="cave">Cave</option><option value="perma">Permafrost</option><option value="human_cave">Human cave</option></select></span>
  </div>
  <div class="evq-legend">
    <span><i class="evq-key" style="background:var(--classic)"></i>euka, classic rule (default up to v4.0.3)</span>
    <span><i class="evq-key" style="background:var(--ada)"></i>euka v4.1.0, <code>--detect adaptive</code></span>
    <span><i class="evq-key" style="background:var(--qs)"></i>quicksand, default filters</span>
  </div>
  <div class="evq-plot"></div>
  <div class="evq-tablewrap"><table></table></div>
  <div class="evq-note">Share of the taxa present that each tool detects, by the share of reads kept. Grey numbers: false detections, summed over all samples of that column.</div>
</div>

With its classic rule, euka misses most taxa at low depth: it asks that every informative stretch ("bin") of
a taxon's mitogenome be covered by reads, and with a few dozen reads, even a taxon that is really there leaves
some bins empty. At 0.1% of the reads the classic default detects no mammal at all. quicksand has no such
requirement and finds many more: 68% of the mammals against 39%, pooled over all depths. Both are nearly clean
on mammals (quicksand makes one false detection in 450 samples), but on all taxa quicksand's defaults make 101
false detections, almost all in insect groups.

## Any setting you like

Defaults are only one point. Both tools have filters you can loosen or tighten, so we re-scored every
combination: 420 settings of euka's classic filters (minimum reads, allowed empty bins, minimum informative
bins, entropy) and 960 settings of quicksand's (unique k-mers, reads, share of the family, expected breadth of
coverage, final reads). The curves show, for each number of false detections on the horizontal axis, the most
taxa that *one* setting finds, used for every sample of the selection. Hover over a point to see the setting.

<div class="evq" id="evq-roc">
  <div class="evq-controls">
    <span><span class="evq-label">Samples</span><span class="evq-seg" data-ctl="arm"><button data-v="A" aria-pressed="true">Genomes in the database</button><button data-v="heldout" aria-pressed="false">Held-out genomes</button></span></span>
    <span><span class="evq-label">Taxa</span><span class="evq-seg" data-ctl="scope"><button data-v="mammal" aria-pressed="true">Mammals</button><button data-v="all" aria-pressed="false">All taxa</button></span></span>
  </div>
  <div class="evq-controls">
    <span><span class="evq-label">Reads kept</span><span class="evq-seg" data-ctl="frac"><button data-v="all" aria-pressed="true">All depths</button><button data-v="0.001" aria-pressed="false">0.1%</button><button data-v="0.003" aria-pressed="false">0.3%</button><button data-v="0.01" aria-pressed="false">1%</button><button data-v="0.03" aria-pressed="false">3%</button><button data-v="0.1" aria-pressed="false">10%</button></span></span>
    <span><span class="evq-label">Environment</span><select data-ctl="env"><option value="pooled">All three</option><option value="cave">Cave</option><option value="perma">Permafrost</option><option value="human_cave">Human cave</option></select></span>
  </div>
  <div class="evq-legend">
    <span><i class="evq-key" style="background:var(--classic);height:3px"></i>euka classic, best of 420 settings</span>
    <span><i class="evq-key" style="background:var(--qs);height:3px"></i>quicksand, best of 960 settings</span>
    <span><svg width="14" height="14" viewBox="0 0 14 14"><circle cx="7" cy="7" r="4.5" fill="#fff" stroke="#5f6368" stroke-width="2"/></svg>default of each tool</span>
    <span><svg width="16" height="16" viewBox="-8 -8 16 16"><path d="M0,-7L1.9,-2.3L6.7,-2.2L2.9,0.8L4.2,5.6L0,2.8L-4.2,5.6L-2.9,0.8L-6.7,-2.2L-1.9,-2.3Z" fill="var(--ada)" stroke="#fff" stroke-width="1"/></svg>euka v4.1.0 <code>--detect adaptive</code></span>
  </div>
  <div class="evq-plot"></div>
  <div class="evq-readout"></div>
  <div class="evq-note">Horizontal axis: false detections summed over all samples in the selection, on a compressed scale. The depth buttons apply to the in-database samples only; the held-out samples have no depth series.</div>
</div>

Three things stand out.

**euka's mapping is not the problem; its filter is.** Pick 0.1% of the reads: tuned for that depth, euka's
classic filters find 51% of the mammals with no false detection, against 28% for the best quicksand setting.
But the setting that works at 0.1% (many empty bins allowed) lets false detections through at 10%, and the
one that works at 10% misses almost everything at 0.1%. Pooled over all depths, quicksand's curve lies above
euka's classic curve at any reasonable number of false detections.

**A rule that adapts to depth.** The adaptive rule of vgan v4.1.0 sets the number of empty bins it tolerates
from the data: from the number of reads assigned to the taxon (how many bins *should* stay empty by chance) and
from the total number of assigned reads in the sample (deeper samples get less slack). It also counts a bin as
empty only if no read touched it, asks a taxon to hold at least 0.5% of the assigned reads, and rejects
taxa whose reads pile up on one contiguous stretch. With this one setting, used on every sample, euka detects
75% of the mammals and 74% of all taxa with no false detection, against 68% and 58% for quicksand's best
zero-false setting. Per-depth tuning of the classic filters still wins at 0.1% of the reads (51% against 23%),
so there is room left.

**On genomes the database has never seen, it is closer.** The adaptive rule was designed on the 450 samples
above, so we also simulated 1,560 samples from mitogenomes that are in neither database (switch to *Held-out
genomes*). There euka adaptive finds 85% of the mammals with 12 false detections; quicksand's default finds 76%
with 3, and its best setting at 11 false detections finds 86%. For mammals that is a tie. On all taxa euka
adaptive finds 81% with 17 false detections, quicksand's default 75% with 628. All 12 false mammal detections of euka
are in one group: deer, musk deer, giraffes and pronghorn, whose mitogenomes are close enough for
a relative to be taken for a member.

## What to take from it

- If you run euka on shallow samples, use `vgan euka --detect adaptive` (vgan v4.1.0). The default stays the
  classic rule, so existing pipelines give the same results.
- On simulated data with the same reference genomes, euka with the adaptive rule detects more taxa than
  quicksand at no cost in false detections; on unseen mammal genomes the two tools are on par.
- Treat a detection of the deer/giraffe group, or of an arthropod with a low-complexity mitogenome, with care,
  whatever the tool.

## Caveats

These are simulations, not real sediments: the reads, the damage and the backgrounds follow the euka paper's
simulation protocol. quicksand was run with a database built from euka's genomes rather than its usual RefSeq
database, to compare the methods and not the databases.
The adaptive rule was designed on the in-database samples, which is why the held-out arm matters. The scoring
groups, the per-setting re-scoring and the comparison of the real program against an offline reimplementation
of the rule (identical on all 673,350 calls) are documented in the benchmark scripts. Get in touch if you want
them.

<script>
var D = {{ site.data.euka_quicksand | jsonify }};
(function () {
  var NS = "http://www.w3.org/2000/svg";
  var C = D.cells, P = D.params;
  var COL = { classic: "#6b9bc3", ada: "#12355b", qs: "#d0661a", ink: "#1d1d1f", muted: "#5f6368", grid: "#e4e6ea" };
  var FRACS = ["0.001", "0.003", "0.01", "0.03", "0.1", "all"];
  var FLAB = { "0.001": "0.1%", "0.003": "0.3%", "0.01": "1%", "0.03": "3%", "0.1": "10%", "all": "All depths" };
  var TOOLS = [
    { k: "classic", name: "euka, classic rule", get: function (c) { return c.euka_def; } },
    { k: "ada", name: "euka v4.1.0 adaptive", get: function (c) { return c.ada; } },
    { k: "qs", name: "quicksand default", get: function (c) { return c.qs_def; } }
  ];
  function el(tag, attrs, parent) {
    var e = document.createElementNS(NS, tag);
    for (var a in attrs) e.setAttribute(a, attrs[a]);
    if (parent) parent.appendChild(e);
    return e;
  }
  function txt(parent, x, y, s, attrs) {
    var t = el("text", Object.assign({ x: x, y: y, fill: COL.muted, "font-size": 11 }, attrs || {}), parent);
    t.textContent = s;
    return t;
  }
  function pct(a, n) { return n ? Math.round(100 * a / n) + "%" : "–"; }
  function fmt(n) { return n.toLocaleString("en-US"); }
  // shared control wiring: segmented buttons and selects inside a widget
  function controls(root, state, onchange) {
    root.querySelectorAll(".evq-seg").forEach(function (seg) {
      var key = seg.getAttribute("data-ctl");
      seg.querySelectorAll("button").forEach(function (b) {
        b.type = "button";
        b.addEventListener("click", function () {
          if (b.disabled) return;
          state[key] = b.getAttribute("data-v");
          seg.querySelectorAll("button").forEach(function (o) { o.setAttribute("aria-pressed", o === b ? "true" : "false"); });
          onchange();
        });
      });
    });
    root.querySelectorAll("select[data-ctl]").forEach(function (s) {
      s.addEventListener("change", function () { state[s.getAttribute("data-ctl")] = s.value; onchange(); });
    });
  }
  function tooltip(plot) {
    var tip = document.createElement("div");
    tip.className = "evq-tip"; tip.hidden = true; plot.appendChild(tip);
    return {
      show: function (html, x, y) {
        tip.innerHTML = html; tip.hidden = false;
        var w = plot.clientWidth, tw = tip.offsetWidth;
        var left = Math.min(Math.max(x + 12, 0), Math.max(w - tw, 0));
        if (x + 12 + tw > w) left = Math.max(x - tw - 12, 0);
        tip.style.left = left + "px"; tip.style.top = Math.max(y - 10, 0) + "px";
      },
      hide: function () { tip.hidden = true; }
    };
  }
  // ---------- Figure 1: grouped bars of the defaults ----------
  (function () {
    var root = document.getElementById("evq-bars"); if (!root) return;
    var plot = root.querySelector(".evq-plot"), table = root.querySelector("table");
    var state = { scope: "mammal", env: "pooled" };
    var tip = tooltip(plot);
    function cell(f) { return C["A|" + state.scope + "|" + state.env + "|" + f]; }
    function draw() {
      var W = Math.max(plot.clientWidth || 640, 300), narrow = W < 560;
      var H = narrow ? 240 : 280, m = { l: 40, r: 6, t: 22, b: 28 };
      var iw = W - m.l - m.r, ih = H - m.t - m.b;
      var old = plot.querySelector("svg"); if (old) plot.removeChild(old);
      var svg = el("svg", { viewBox: "0 0 " + W + " " + H, width: W, height: H, role: "img",
        "aria-label": "Share of taxa detected by each tool at its defaults, by share of reads kept" });
      plot.insertBefore(svg, plot.firstChild);
      var g = el("g", { transform: "translate(" + m.l + "," + m.t + ")" }, svg);
      [0, 25, 50, 75, 100].forEach(function (v) {
        var y = ih - ih * v / 100;
        el("line", { x1: 0, x2: iw, y1: y, y2: y, stroke: v ? COL.grid : "#b9bec5", "stroke-width": 1 }, g);
        txt(g, -6, y + 4, v + "%", { "text-anchor": "end" });
      });
      var gw = iw / FRACS.length, pad = gw * (narrow ? 0.14 : 0.2), bw = (gw - 2 * pad) / 3;
      FRACS.forEach(function (f, i) {
        var c = cell(f), x0 = i * gw + pad;
        if (f === "all") el("line", { x1: i * gw, x2: i * gw, y1: -12, y2: ih, stroke: COL.grid, "stroke-dasharray": "3 3" }, g);
        txt(g, i * gw + gw / 2, ih + 18, FLAB[f], { "text-anchor": "middle", fill: COL.ink, "font-weight": f === "all" ? 600 : 400 });
        TOOLS.forEach(function (t, j) {
          var v = t.get(c), h = ih * v[0] / c.pos, x = x0 + j * bw;
          // 2px surface gap between adjacent bars; rounded top only
          var w = Math.max(bw - 2, 2), r = Math.min(4, w / 2, h);
          var d = "M" + x + "," + ih + "V" + (ih - h + r) + "Q" + x + "," + (ih - h) + " " + (x + r) + "," + (ih - h) +
            "H" + (x + w - r) + "Q" + (x + w) + "," + (ih - h) + " " + (x + w) + "," + (ih - h + r) + "V" + ih + "Z";
          if (h > 0.5) el("path", { d: d, fill: COL[t.k] }, g);
          if (!narrow) txt(g, x + w / 2, ih - h - 5, pct(v[0], c.pos), { "text-anchor": "middle", fill: COL.ink, "font-size": 10.5 });
          var hit = el("rect", { x: x - 1, y: 0, width: w + 2, height: ih, fill: "transparent" }, g);
          hit.addEventListener("mousemove", function (ev) {
            var r0 = plot.getBoundingClientRect();
            tip.show("<b>" + t.name + "</b><br>" + FLAB[f] + " of reads: " + pct(v[0], c.pos) + " of taxa (" + fmt(v[0]) +
              " of " + fmt(c.pos) + ")<br>" + fmt(v[1]) + " false detection" + (v[1] === 1 ? "" : "s") + " in " + c.n + " samples",
              ev.clientX - r0.left, ev.clientY - r0.top);
          });
          hit.addEventListener("mouseleave", tip.hide);
        });
      });
      // table view: sensitivity and false detections
      var h = "<thead><tr><th>Reads kept</th>" + FRACS.map(function (f) { return "<th>" + FLAB[f] + "</th>"; }).join("") + "</tr></thead><tbody>";
      TOOLS.forEach(function (t) {
        h += "<tr><td><i class=\"evq-key\" style=\"background:" + COL[t.k] + ";margin-right:0.4rem\"></i>" + t.name + "</td>";
        FRACS.forEach(function (f) { var c = cell(f), v = t.get(c); h += "<td>" + pct(v[0], c.pos) + " <span class=\"fp\">" + v[1] + "</span></td>"; });
        h += "</tr>";
      });
      table.innerHTML = h + "</tbody>";
    }
    controls(root, state, draw);
    draw();
    window.addEventListener("resize", draw);
  })();
  // ---------- Figure 2: best-setting curves (Pareto frontiers) ----------
  (function () {
    var root = document.getElementById("evq-roc"); if (!root) return;
    var plot = root.querySelector(".evq-plot"), readout = root.querySelector(".evq-readout");
    var state = { arm: "A", scope: "mammal", frac: "all", env: "pooled" };
    var tip = tooltip(plot);
    var STAR = "M0,-7L1.9,-2.3L6.7,-2.2L2.9,0.8L4.2,5.6L0,2.8L-4.2,5.6L-2.9,0.8L-6.7,-2.2L-1.9,-2.3Z";
    function sx(v) { return Math.log10(1 + v); }  // compressed scale that keeps 0
    function ticks(max) {
      var out = [0];
      for (var p = 1; p <= 1e6; p *= 10) [1, 3].forEach(function (b) { if (b * p <= max) out.push(b * p); });
      return out;
    }
    function bestAt(fr, x) { var b = 0; fr.forEach(function (p) { if (p[1] <= x && p[0] > b) b = p[0]; }); return b; }
    function frontier(fr, x) { var b = null; fr.forEach(function (p) { if (p[1] <= x && (!b || p[0] > b[0])) b = p; }); return b; }
    function draw() {
      var fracBtns = root.querySelectorAll('[data-ctl="frac"] button');
      if (state.arm === "heldout") {
        state.frac = "all";
        fracBtns.forEach(function (b) { b.disabled = b.getAttribute("data-v") !== "all"; b.setAttribute("aria-pressed", b.getAttribute("data-v") === "all" ? "true" : "false"); });
      } else fracBtns.forEach(function (b) { b.disabled = false; });
      var c = C[state.arm + "|" + state.scope + "|" + state.env + "|" + state.frac];
      var W = Math.max(plot.clientWidth || 640, 300), H = W < 560 ? 310 : 370, m = { l: 44, r: 14, t: 24, b: 40 };
      var iw = W - m.l - m.r, ih = H - m.t - m.b;
      var old = plot.querySelector("svg"); if (old) plot.removeChild(old);
      var svg = el("svg", { viewBox: "0 0 " + W + " " + H, width: W, height: H, role: "img",
        "aria-label": "Share of taxa detected against false detections, best setting of each tool" });
      plot.insertBefore(svg, plot.firstChild);
      var g = el("g", { transform: "translate(" + m.l + "," + m.t + ")" }, svg);
      var maxfp = 1;
      [c.euka, c.qs].forEach(function (fr) { fr.forEach(function (p) { if (p[1] > maxfp) maxfp = p[1]; }); });
      [c.euka_def, c.qs_def, c.ada].forEach(function (p) { if (p[1] > maxfp) maxfp = p[1]; });
      var X = function (v) { return iw * sx(v) / sx(maxfp); };
      var Y = function (tp) { return ih - ih * tp / c.pos; };
      [0, 25, 50, 75, 100].forEach(function (v) {
        var y = ih - ih * v / 100;
        el("line", { x1: 0, x2: iw, y1: y, y2: y, stroke: v ? COL.grid : "#b9bec5" }, g);
        txt(g, -6, y + 4, v + "%", { "text-anchor": "end" });
      });
      var tk = ticks(maxfp), minGap = 26, lastX = -1e9;
      tk.forEach(function (t) {
        var x = X(t); if (x - lastX < minGap) return; lastX = x;
        el("line", { x1: x, x2: x, y1: 0, y2: ih, stroke: COL.grid }, g);
        txt(g, x, ih + 16, fmt(t), { "text-anchor": "middle" });
      });
      txt(g, iw / 2, ih + 34, "false detections (all samples together)", { "text-anchor": "middle", fill: COL.ink });
      txt(g, -40, -12, "share of taxa found", { "text-anchor": "start", fill: COL.ink });
      var pts = [];  // for hover: {x,y,html}
      [["euka", COL.classic, "euka classic"], ["qs", COL.qs, "quicksand"]].forEach(function (d) {
        var fr = c[d[0]].slice().sort(function (a, b) { return a[1] - b[1]; });
        var path = "";
        fr.forEach(function (p, i) {
          var x = X(p[1]), y = Y(p[0]);
          path += (i ? "H" + x + "V" + y : "M" + x + "," + y);
        });
        path += "H" + iw;
        el("path", { d: path, fill: "none", stroke: d[1], "stroke-width": 2, "stroke-linejoin": "round" }, g);
        fr.forEach(function (p) {
          var x = X(p[1]), y = Y(p[0]);
          el("circle", { cx: x, cy: y, r: 3, fill: d[1], stroke: "#fff", "stroke-width": 1 }, g);
          pts.push({ x: x, y: y, html: "<b>" + d[2] + "</b>, best setting with ≤ " + fmt(p[1]) + " false<br>" + pct(p[0], c.pos) +
            " of taxa (" + fmt(p[0]) + " of " + fmt(c.pos) + "), " + fmt(p[1]) + " false<br><span style=\"color:#5f6368\">" + P[p[2]] + "</span>" });
        });
      });
      [["euka_def", COL.classic, "euka classic default", "minFrag 10, maxBins 0, minBins 6, entropy 1.17"],
       ["qs_def", COL.qs, "quicksand default", "kmers 129, reads 3, family % 0.5, PEB 0.5, final reads 1"]].forEach(function (d) {
        var p = c[d[0]], x = X(p[1]), y = Y(p[0]);
        el("circle", { cx: x, cy: y, r: 5.5, fill: "#fff", stroke: d[1], "stroke-width": 2.5 }, g);
        pts.push({ x: x, y: y, html: "<b>" + d[2] + "</b><br>" + pct(p[0], c.pos) + " of taxa (" + fmt(p[0]) + " of " + fmt(c.pos) + "), " +
          fmt(p[1]) + " false<br><span style=\"color:#5f6368\">" + d[3] + "</span>" });
      });
      var a = c.ada, ax = X(a[1]), ay = Y(a[0]);
      el("path", { d: STAR, transform: "translate(" + ax + "," + ay + ") scale(1.25)", fill: COL.ada, stroke: "#fff", "stroke-width": 1.2 }, g);
      txt(g, ax + 10, ay - 8, "adaptive", { fill: COL.ink, "font-size": 11, "font-weight": 600 });
      pts.push({ x: ax, y: ay, html: "<b>euka v4.1.0 --detect adaptive</b> (one setting)<br>" + pct(a[0], c.pos) + " of taxa (" + fmt(a[0]) +
        " of " + fmt(c.pos) + "), " + fmt(a[1]) + " false" });
      var hit = el("rect", { x: -m.l, y: -m.t, width: W, height: H, fill: "transparent" }, g);
      function near(ev) {
        var r0 = svg.getBoundingClientRect(), k = W / r0.width;
        var mx = (ev.clientX - r0.left) * k - m.l, my = (ev.clientY - r0.top) * k - m.t, best = null, bd = 18 * 18;
        pts.forEach(function (p) { var d2 = (p.x - mx) * (p.x - mx) + (p.y - my) * (p.y - my); if (d2 < bd) { bd = d2; best = p; } });
        if (best) tip.show(best.html, (best.x + m.l) / k, (best.y + m.t) / k); else tip.hide();
      }
      hit.addEventListener("mousemove", near);
      hit.addEventListener("click", near);
      hit.addEventListener("mouseleave", tip.hide);
      // readout: the zero-false (or matched-false) comparison
      var e0 = bestAt(c.euka, 0), q0 = bestAt(c.qs, 0), qa = frontier(c.qs, a[1]);
      var s = "With <b>no false detection</b>: euka classic, best setting " + pct(e0, c.pos) + "; quicksand, best setting " +
        (q0 ? pct(q0, c.pos) : "none (every setting makes at least one)") + ". ";
      s += "euka adaptive: <b>" + pct(a[0], c.pos) + "</b> with " + fmt(a[1]) + " false";
      if (a[1] > 0 && qa) s += " (quicksand's best setting with at most " + fmt(a[1]) + " false: " + pct(qa[0], c.pos) + ")";
      s += ". " + fmt(c.pos) + " taxa present in " + fmt(c.n) + " samples.";
      readout.innerHTML = s;
    }
    controls(root, state, draw);
    draw();
    window.addEventListener("resize", draw);
  })();
})();
</script>
