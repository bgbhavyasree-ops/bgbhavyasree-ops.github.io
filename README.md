<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>B G Bhavya Sree – Portfolio</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;700;800&family=Source+Serif+4:wght@400;600&display=swap">
<style>
:root{
  --bg:#EDF1F4; --surface:#FFFFFF; --ink:#12263A; --muted:#51647A; --line:#CBD5DE;
  --accent:#0B7A86; --signal:#C98400;
  box-sizing:border-box; padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
  color-scheme:light;
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){--bg:#0E1A27; --surface:#15263A; --ink:#E6EDF4; --muted:#9DB0C3; --line:#2A3F55; --accent:#4FC3CF; --signal:#F0B43A; color-scheme:dark;}
}
:root[data-theme="dark"]{--bg:#0E1A27; --surface:#15263A; --ink:#E6EDF4; --muted:#9DB0C3; --line:#2A3F55; --accent:#4FC3CF; --signal:#F0B43A; color-scheme:dark;}
html{scroll-padding-top:env(safe-area-inset-top,0px);scroll-behavior:smooth}
*,*::before,*::after{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:400 1.0625rem/1.65 "Source Serif 4",Georgia,serif}
a{color:var(--accent)}
a:focus-visible,button:focus-visible{outline:3px solid var(--signal);outline-offset:3px}
h1,h2,h3{font-family:"Bricolage Grotesque","Segoe UI",system-ui,sans-serif;line-height:1.1;margin:0}
.wrap{max-width:68rem;margin:0 auto;padding:0 1.25rem}
header.top{display:flex;justify-content:space-between;align-items:center;padding:1.25rem 0;font-family:"Bricolage Grotesque",system-ui,sans-serif;font-weight:500}
header.top nav{display:flex;gap:1.1rem;flex-wrap:wrap}
header.top a{color:var(--ink);text-decoration:none}
header.top a:hover{color:var(--accent)}
.hero{display:grid;grid-template-columns:1.15fr .85fr;gap:2rem;align-items:center;padding:2.5rem 0 4rem}
.hero h1{font-size:clamp(2.6rem,7vw,5rem);font-weight:800;letter-spacing:-.03em}
.hero p.lead{font-size:1.25rem;max-width:34rem;color:var(--muted);margin:1.25rem 0 1.75rem}
.btns{display:flex;gap:.75rem;flex-wrap:wrap}
.btn{font-family:"Bricolage Grotesque",system-ui,sans-serif;font-weight:700;padding:.75rem 1.25rem;border-radius:.5rem;text-decoration:none;border:2px solid var(--ink);color:var(--ink)}
.btn.main{background:var(--ink);color:var(--bg)}
.btn:hover{border-color:var(--accent)}
.diagram{background:var(--surface);border:1px solid var(--line);border-radius:1rem;padding:1rem}
.diagram svg{display:block;width:100%;height:auto}
.diagram figcaption{font-size:.9rem;color:var(--muted);margin-top:.5rem}
section{padding:3.5rem 0;border-top:1px solid var(--line)}
section>.wrap>h2{font-size:clamp(1.8rem,4vw,2.6rem);margin-bottom:1.75rem;font-weight:700}
.about{display:grid;grid-template-columns:1fr 1fr;gap:2rem}
.about p{margin:0 0 1rem}
.facts{margin:0;padding:0;list-style:none;display:grid;gap:.75rem}
.facts li{background:var(--surface);border-left:4px solid var(--accent);padding:.75rem 1rem;border-radius:0 .5rem .5rem 0}
.research{background:var(--surface);border:1px solid var(--line);border-radius:1rem;padding:1.75rem}
.research h3{font-size:1.5rem;margin-bottom:.35rem}
.meta{color:var(--muted);margin:0 0 1rem}
.thd{display:flex;gap:2rem;flex-wrap:wrap;margin:1.25rem 0}
.thd div{font-family:"Bricolage Grotesque",system-ui,sans-serif}
.thd b{display:block;font-size:2.4rem;font-weight:800;color:var(--accent);line-height:1}
.thd span{color:var(--muted);font-size:.95rem}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(15rem,1fr));gap:1.25rem}
.card{background:var(--surface);border:1px solid var(--line);border-radius:.75rem;padding:1.25rem}
.card.feature{grid-column:1/-1}
.card h3{font-size:1.25rem;margin-bottom:.5rem}
.card p{margin:0 0 .6rem}
.tags{display:flex;flex-wrap:wrap;gap:.4rem;margin-top:.75rem;padding:0;list-style:none}
.tags li{font:600 .85rem "Bricolage Grotesque",system-ui,sans-serif;background:var(--bg);border:1px solid var(--line);border-radius:99px;padding:.15rem .7rem}
dl.skills{display:grid;grid-template-columns:11rem 1fr;gap:.75rem 1.5rem;margin:0}
dl.skills dt{font-family:"Bricolage Grotesque",system-ui,sans-serif;font-weight:700}
dl.skills dd{margin:0;color:var(--muted)}
.edu{list-style:none;margin:0;padding:0;display:grid;gap:1rem}
.edu li{display:flex;justify-content:space-between;gap:1rem;flex-wrap:wrap;border-bottom:1px solid var(--line);padding-bottom:1rem}
.edu strong{font-family:"Bricolage Grotesque",system-ui,sans-serif}
.certs{margin:0;padding-left:1.1rem;display:grid;gap:.5rem}
.contact p{font-size:1.2rem}
footer{padding:2rem 0;color:var(--muted);font-size:.9rem;border-top:1px solid var(--line)}
@media (max-width:760px){
  .hero,.about{grid-template-columns:1fr}
  dl.skills{grid-template-columns:1fr;gap:.2rem}
  dl.skills dd{margin-bottom:.75rem}
}
</style>
</head>
<body>
<div class="wrap">
  <header class="top">
    <span>B G Bhavya Sree</span>
    <nav aria-label="Sections"><a href="#research">Research</a><a href="#projects">Projects</a><a href="#skills">Skills</a><a href="#contact">Contact</a></nav>
  </header>

  <main>
    <div class="hero">
      <div>
        <h1>B G Bhavya Sree</h1>
        <p class="lead">Electrical and Electronics Engineering undergraduate building at the meeting point of power electronics, robotics and sensor fusion, with a focus on electric vehicles.</p>
        <div class="btns">
          <a class="btn main" href="#research">See my research</a>
          <a class="btn" href="mailto:bhavybg460@gmail.com">Email me</a>
          <a class="btn" href="https://github.com/bgbhavyasree-ops">GitHub</a>
        </div>
      </div>
      <figure class="diagram" style="margin:0">
        <svg id="sv" viewBox="0 0 300 300" role="img" aria-label="Animated space vector diagram: a reference vector rotating inside a hexagon of switching states">
          <g id="hex" fill="none" stroke="var(--line)" stroke-width="2"></g>
          <g id="spokes" stroke="var(--line)" stroke-width="1"></g>
          <path id="trail" fill="none" stroke="var(--accent)" stroke-width="3" stroke-linecap="round" opacity=".5"/>
          <line id="vec" x1="150" y1="150" x2="150" y2="150" stroke="var(--signal)" stroke-width="4" stroke-linecap="round"/>
          <circle id="tip" r="7" fill="var(--signal)"/>
          <circle cx="150" cy="150" r="4" fill="var(--ink)"/>
        </svg>
        <figcaption>Space vector diagram of a three-level inverter, the subject of my research project.</figcaption>
      </figure>
    </div>

    <section id="about">
      <div class="wrap">
        <h2>About</h2>
        <div class="about">
          <div>
            <p>I’m a B.Tech student at RGUKT RK Valley who likes to see an idea work, first in simulation and then on real hardware.</p>
            <p>At VNIT Nagpur I simulated a three-level NPC inverter with space vector modulation and matched the results of a reference IEEE paper. For the ISRO Robotics Challenge I built a LiDAR-based safe landing system for drones.</p>
            <p>I’m looking for an internship or entry-level role in hardware-software co-design and intelligent systems.</p>
          </div>
          <ul class="facts">
            <li>Two A+ certificates from ISRO – IIRS Dehradun</li>
            <li>Elite rank in NPTEL Industry 4.0 and IIoT</li>
            <li>Research project guided by Dr. Narendrababu A., VNIT Nagpur</li>
          </ul>
        </div>
      </div>
    </section>

    <section id="research">
      <div class="wrap">
        <h2>Research</h2>
        <article class="research">
          <h3>Space vector modulation for a three-level NPC inverter</h3>
          <p class="meta">Online Guided Research Project, VNIT Nagpur, May to July 2026. Supervisor: Dr. Narendrababu A.</p>
          <p>I simulated nearest-three-vector (N3V) space vector modulation in MATLAB/Simulink, deriving duty ratios from an equivalent two-level space vector diagram. I also analysed neutral-point voltage balancing, including the third-harmonic capacitor voltage ripple at high modulation index and low power factor.</p>
          <div class="thd">
            <div><b>25.69%</b><span>line-to-line THD at modulation index 0.98</span></div>
            <div><b>50.43%</b><span>line-to-line THD at modulation index 0.5</span></div>
          </div>
          <p class="meta" style="margin:0">Both results match the reference IEEE paper.</p>
          <ul class="tags"><li>MATLAB</li><li>Simulink</li><li>Power electronics</li><li>SVM</li></ul>
        </article>
      </div>
    </section>

    <section id="projects">
      <div class="wrap">
        <h2>Projects</h2>
        <div class="grid">
          <article class="card feature">
            <h3>Autonomous drone safe landing system</h3>
            <p>Built for the ISRO Robotics Challenge. The system reads LiDAR depth data and uses RANSAC plane extraction to find flat, obstacle-free landing zones.</p>
            <ul class="tags"><li>Python</li><li>ROS 2</li><li>PX4</li><li>LiDAR</li></ul>
          </article>
          <article class="card">
            <h3>Smart bridge health monitor</h3>
            <p>An ESP32 system that tracks vibration and tilt (MPU6050), load (HX711) and temperature (LM35) in real time. Readings stream to a Blynk dashboard, and LEDs and a buzzer warn of high load.</p>
            <ul class="tags"><li>ESP32</li><li>IoT</li><li>Blynk</li></ul>
          </article>
          <article class="card">
            <h3>Solar monitoring system</h3>
            <p>Voltage and current sensors on an Arduino Uno measure solar panel output, shown live on an LCD. Tested under motor and bulb loads.</p>
            <ul class="tags"><li>Arduino Uno</li><li>Sensors</li></ul>
          </article>
          <article class="card">
            <h3>Obstacle avoiding robot</h3>
            <p>An Arduino Uno robot that detects obstacles and changes direction on its own.</p>
            <ul class="tags"><li>Arduino Uno</li><li>Robotics</li></ul>
          </article>
        </div>
      </div>
    </section>

    <section id="skills">
      <div class="wrap">
        <h2>Skills</h2>
        <dl class="skills">
          <dt>Languages</dt><dd>Python, C (basics)</dd>
          <dt>Robotics</dt><dd>ROS 2, PX4 (basics)</dd>
          <dt>Sensors</dt><dd>LiDAR (Orbbec Gemini 2L), MPU6050, HX711 load cell, LM35, voltage and current sensors</dd>
          <dt>Embedded</dt><dd>Arduino Uno, ESP32, Raspberry Pi, NodeMCU</dd>
          <dt>Tools and concepts</dt><dd>MATLAB, Simulink, Octave, sensor fusion, space vector modulation, IoT, Blynk</dd>
        </dl>
      </div>
    </section>

    <section id="education">
      <div class="wrap">
        <h2>Education and certifications</h2>
        <ul class="edu">
          <li><div><strong>B.Tech, Electrical and Electronics Engineering</strong><br>RGUKT RK Valley, CGPA 7.1</div><span>2023 to 2027</span></li>
          <li><div><strong>Intermediate</strong><br>RGUKT RK Valley, CGPA 7.5</div><span>2021 to 2023</span></li>
          <li><div><strong>10th Standard</strong><br>ZPHS GD Nellore, CGPA 9.8</div><span>2021</span></li>
        </ul>
        <h3 style="margin:2rem 0 1rem;font-size:1.3rem">Certifications</h3>
        <ul class="certs">
          <li>Geodata Processing using Python and Machine Learning, ISRO – IIRS Dehradun, Feb 2025 (A+)</li>
          <li>Space Technology for Disaster Risk Reduction, ISRO – IIRS Dehradun, Mar 2025 (A+)</li>
          <li>Introduction to Industry 4.0 and Industrial IoT, NPTEL (IIT Madras), 2026 (Elite, 73%)</li>
          <li>Electric Vehicles, NPTEL, 2026 (80%)</li>
          <li>Micro and Nano Sensors, NPTEL, 2026 (60%)</li>
          <li>IoT Robotics Innovation: Hands-On Arduino Prototyping and Automation, RGUKT RK Valley, Oct 2024</li>
        </ul>
      </div>
    </section>

    <section id="contact" class="contact">
      <div class="wrap">
        <h2>Contact</h2>
        <p>Open to internships and entry-level roles in hardware-software co-design and intelligent systems.</p>
        <p><a href="mailto:bhavybg460@gmail.com">bhavybg460@gmail.com</a><br><a href="tel:+918639596251">+91 8639596251</a><br><a href="https://github.com/bgbhavyasree-ops">github.com/bgbhavyasree-ops</a></p>
      </div>
    </section>
  </main>
  <footer>© 2026 B G Bhavya Sree</footer>
</div>

<script>
(function(){
  var cx=150, cy=150, R=120, ns="http://www.w3.org/2000/svg";
  var hex=document.getElementById("hex"), spokes=document.getElementById("spokes");
  var pts=[];
  for(var i=0;i<6;i++){var a=i*Math.PI/3;pts.push([cx+R*Math.cos(a),cy-R*Math.sin(a)]);}
  var p=document.createElementNS(ns,"polygon");
  p.setAttribute("points",pts.map(function(q){return q.join(",")}).join(" "));
  hex.appendChild(p);
  pts.forEach(function(q){
    var l=document.createElementNS(ns,"line");
    l.setAttribute("x1",cx);l.setAttribute("y1",cy);l.setAttribute("x2",q[0]);l.setAttribute("y2",q[1]);
    spokes.appendChild(l);
  });
  var vec=document.getElementById("vec"), tip=document.getElementById("tip"), trail=document.getElementById("trail");
  var r=R*0.82;
  function draw(t){
    var x=cx+r*Math.cos(t), y=cy-r*Math.sin(t);
    vec.setAttribute("x2",x);vec.setAttribute("y2",y);
    tip.setAttribute("cx",x);tip.setAttribute("cy",y);
    var s=t-1.1, x0=cx+r*Math.cos(s), y0=cy-r*Math.sin(s);
    trail.setAttribute("d","M"+x0+" "+y0+" A"+r+" "+r+" 0 0 0 "+x+" "+y);
  }
  var reduce=window.matchMedia&&window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  if(reduce){draw(0.9);return;}
  var start=null;
  function frame(ts){
    if(start===null)start=ts;
    draw((ts-start)/1800);
    requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);
})();
</script>
</body>
</html>

