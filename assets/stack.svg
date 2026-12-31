const fs = require('fs');
const path = require('path');

const assetsDir = path.join(__dirname, 'assets');
if (!fs.existsSync(assetsDir)) {
  fs.mkdirSync(assetsDir, { recursive: true });
}

const files = {
  'README.md': `<!-- Copy this folder's contents into the root of sahilraza12/sahilraza12 -->

<p align="center">
  <img src="./assets/hero.svg?v=1" width="100%" alt="Hi, I'm Sahil Raza — Full-Stack Developer & Applied GenAI Builder. Building scalable web apps and AI-powered systems." />
</p>

<img src="./assets/about-life.svg?v=1" width="100%" alt="Full-stack web development, Applied GenAI and RAG pipelines, real-time systems. Beyond code: Java DSA, strength training, and music composition." />

<img src="./assets/stack.svg?v=1" width="100%" alt="My stack: Java, JavaScript, TypeScript, React, Next.js, Node.js, Express, MongoDB, PostgreSQL, Prisma, Tailwind CSS, Gemini API, and LangChain." />

### Things I've built

| Project | What it does | Focus |
| :--- | :--- | :--- |
| [**J.A.R.V.I.S. AI & Enclave**](https://github.com/sahilraza12) | Voice-activated AI assistant & E2E encrypted real-time chat (ECDH + AES-256-GCM) | GenAI + Security |
| [**VIQ LMS & SHIMT ERP**](https://github.com/sahilraza12) | Full-stack LMS (Next.js, Prisma, Postgres) & College ERP with Socket.IO + Face Auth | Full-Stack + Real-Time |
| [**Humrah**](https://humrah-frontend.vercel.app) | Full-stack MERN travel platform with JWT authentication & Nodemailer OTP flows | MERN + REST APIs |
| [**Online Exam Portal**](https://online-exam-portal-dc1f.vercel.app) | Full-stack online assessment, test management, and automated scoring platform | Full-Stack Web |

<img src="./assets/id-dashboard.svg?v=1" width="100%" alt="Sahil's builder ID and highlights. 6+ client & production projects, 3x Hackathon Finalist/Runner-Up, Oracle Cloud Infrastructure Certified." />

<img src="./assets/connect.svg?v=1" width="100%" alt="Let's build what's next. Connect on LinkedIn, GitHub, or LeetCode using the links below." />

<p align="center">
  <a href="https://www.linkedin.com/in/sahil-raza-69b651298/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://github.com/sahilraza12">GitHub</a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/">LeetCode</a> &nbsp;·&nbsp;
  <a href="mailto:your-email@example.com">Email</a>
</p>

<p align="center"><sub>Building with intent. Shipping clean code.</sub></p>
`,

  'assets/hero.svg': `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 320" width="1000" height="320">
  <defs>
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#090d16"/>
      <stop offset="55%" stop-color="#0f172a"/>
      <stop offset="100%" stop-color="#130c14"/>
    </linearGradient>
    <linearGradient id="redBlue" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#38bdf8"/>
      <stop offset="100%" stop-color="#ef4444"/>
    </linearGradient>
    <linearGradient id="sweepGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#ffffff" stop-opacity="0"/>
      <stop offset="50%" stop-color="#ffffff" stop-opacity="0.08"/>
      <stop offset="100%" stop-color="#ffffff" stop-opacity="0"/>
    </linearGradient>
    <pattern id="grid" width="32" height="32" patternUnits="userSpaceOnUse">
      <path d="M 32 0 L 0 0 0 32" fill="none" stroke="#1e293b" stroke-width="0.7" opacity="0.5"/>
    </pattern>
    <clipPath id="cardClip">
      <rect width="1000" height="320" rx="18"/>
    </clipPath>
  </defs>
  <style>
    .font-sans { font-family: 'Segoe UI', system-ui, -apple-system, sans-serif; }
    .font-mono { font-family: 'Consolas', 'Courier New', monospace; }
    .role { opacity: 0; animation: roleCycle 9s infinite; }
    .role-1 { animation-delay: 0s; }
    .role-2 { animation-delay: 3s; }
    .role-3 { animation-delay: 6s; }
    @keyframes roleCycle {
      0%, 4% { opacity: 0; transform: translateY(8px); }
      10%, 28% { opacity: 1; transform: translateY(0px); }
      34%, 100% { opacity: 0; transform: translateY(-8px); }
    }
    .pulse { animation: pulseDot 2s ease-in-out infinite; }
    @keyframes pulseDot { 0%, 100% { opacity: 1; } 50% { opacity: 0.3; } }
    .sweep { animation: lightSweep 5.5s ease-in-out infinite; }
    @keyframes lightSweep { 0% { transform: translateX(-350px); } 100% { transform: translateX(1200px); } }
  </style>
  <g clip-path="url(#cardClip)">
    <rect width="1000" height="320" fill="url(#bgGrad)"/>
    <rect width="1000" height="320" fill="url(#grid)"/>
    <circle cx="120" cy="40" r="180" fill="#38bdf8" opacity="0.08"/>
    <circle cx="880" cy="280" r="190" fill="#ef4444" opacity="0.11"/>
    <rect x="0" y="0" width="1000" height="3" fill="url(#redBlue)"/>
    <rect x="52" y="42" width="232" height="28" rx="14" fill="#111827" stroke="#1e293b" stroke-width="1"/>
    <circle cx="70" cy="56" r="4.5" fill="#22c55e" class="pulse"/>
    <text x="84" y="60" fill="#cbd5e1" font-size="11.5" font-weight="600" letter-spacing="1.2" class="font-mono">ONLINE · SAHILRAZA12</text>
    <text x="52" y="132" fill="#f8fafc" font-size="46" font-weight="800" class="font-sans">Hi, I'm Sahil Raza</text>
    <g class="role role-1"><text x="52" y="176" fill="#38bdf8" font-size="22" font-weight="700" class="font-sans">Full-Stack Web Developer (MERN &amp; Next.js)</text></g>
    <g class="role role-2"><text x="52" y="176" fill="#f87171" font-size="22" font-weight="700" class="font-sans">Applied GenAI &amp; RAG Systems Builder</text></g>
    <g class="role role-3"><text x="52" y="176" fill="#38bdf8" font-size="22" font-weight="700" class="font-sans">Java &amp; DSA Problem Solver · B.Tech CSE '27</text></g>
    <text x="52" y="220" fill="#94a3b8" font-size="15.5" class="font-sans">Engineering scalable web applications, real-time ERPs, and AI-powered tools.</text>
    <rect x="52" y="248" width="142" height="30" rx="8" fill="#0f172a" stroke="#38bdf8" stroke-opacity="0.4"/>
    <text x="123" y="268" text-anchor="middle" fill="#e2e8f0" font-size="12" font-weight="600" class="font-mono">MERN + NEXT.JS</text>
    <rect x="206" y="248" width="136" height="30" rx="8" fill="#0f172a" stroke="#ef4444" stroke-opacity="0.45"/>
    <text x="274" y="268" text-anchor="middle" fill="#e2e8f0" font-size="12" font-weight="600" class="font-mono">APPLIED GENAI</text>
    <rect x="354" y="248" width="128" height="30" rx="8" fill="#0f172a" stroke="#334155"/>
    <text x="418" y="268" text-anchor="middle" fill="#cbd5e1" font-size="12" font-weight="600" class="font-mono">JAVA + DSA</text>
    <g transform="translate(740, 58)">
      <rect x="0" y="0" width="204" height="204" rx="26" fill="#0b1120" stroke="url(#redBlue)" stroke-width="2"/>
      <circle cx="102" cy="102" r="76" fill="none" stroke="#1e293b" stroke-width="1.5" stroke-dasharray="6 6"/>
      <text x="102" y="122" text-anchor="middle" fill="#f8fafc" font-size="68" font-weight="900" letter-spacing="-2" class="font-sans">SR</text>
      <text x="102" y="162" text-anchor="middle" fill="#ef4444" font-size="11" font-weight="700" letter-spacing="2.5" class="font-mono">REDLINE // DEV</text>
    </g>
    <polygon points="0,0 160,0 60,320 -100,320" fill="url(#sweepGrad)" class="sweep"/>
  </g>
  <rect x="0.5" y="0.5" width="999" height="319" rx="18" fill="none" stroke="#1e293b" stroke-width="1"/>
</svg>`,

  'assets/about-life.svg': `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 250" width="1000" height="250">
  <style>
    .sans { font-family: 'Segoe UI', system-ui, -apple-system, sans-serif; }
    .mono { font-family: 'Consolas', 'Courier New', monospace; }
  </style>
  <rect width="1000" height="250" rx="16" fill="#090d16" stroke="#1e293b" stroke-width="1"/>
  <rect x="24" y="24" width="464" height="202" rx="14" fill="#0f172a" stroke="#1e293b"/>
  <rect x="24" y="24" width="4" height="202" rx="2" fill="#38bdf8"/>
  <text x="48" y="56" fill="#38bdf8" font-size="12" font-weight="700" letter-spacing="1.8" class="mono">01 // ENGINEERING FOCUS</text>
  <text x="48" y="84" fill="#f8fafc" font-size="20" font-weight="700" class="sans">What I Build</text>
  <circle cx="54" cy="116" r="3.5" fill="#38bdf8"/>
  <text x="68" y="121" fill="#cbd5e1" font-size="14" class="sans">Production Full-Stack Apps (MERN, Next.js, TypeScript)</text>
  <circle cx="54" cy="148" r="3.5" fill="#38bdf8"/>
  <text x="68" y="153" fill="#cbd5e1" font-size="14" class="sans">Applied GenAI, RAG Pipelines &amp; Vector Search</text>
  <circle cx="54" cy="180" r="3.5" fill="#38bdf8"/>
  <text x="68" y="185" fill="#cbd5e1" font-size="14" class="sans">Real-Time ERPs, Socket.IO &amp; Secure Auth Systems</text>
  <rect x="512" y="24" width="464" height="202" rx="14" fill="#0f172a" stroke="#1e293b"/>
  <rect x="512" y="24" width="4" height="202" rx="2" fill="#ef4444"/>
  <text x="536" y="56" fill="#f87171" font-size="12" font-weight="700" letter-spacing="1.8" class="mono">02 // BEYOND THE EDITOR</text>
  <text x="536" y="84" fill="#f8fafc" font-size="20" font-weight="700" class="sans">Outside Shipping Code</text>
  <circle cx="542" cy="116" r="3.5" fill="#ef4444"/>
  <text x="556" y="121" fill="#cbd5e1" font-size="14" class="sans">Daily Java DSA, System Architecture &amp; Mentoring Peers</text>
  <circle cx="542" cy="148" r="3.5" fill="#ef4444"/>
  <text x="556" y="153" fill="#cbd5e1" font-size="14" class="sans">Strength Training, Hypertrophy &amp; High-Protein Cooking</text>
  <circle cx="542" cy="180" r="3.5" fill="#ef4444"/>
  <text x="556" y="185" fill="#cbd5e1" font-size="14" class="sans">Singing, BGM Production &amp; Experimental AI Music</text>
</svg>`,

  'assets/stack.svg': `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 280" width="1000" height="280">
  <style>
    .sans { font-family: 'Segoe UI', system-ui, -apple-system, sans-serif; }
    .mono { font-family: 'Consolas', 'Courier New', monospace; }
    .orbit-cw { transform-origin: 155px 145px; animation: spinCW 18s linear infinite; }
    .orbit-ccw { transform-origin: 155px 145px; animation: spinCCW 12s linear infinite; }
    @keyframes spinCW { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
    @keyframes spinCCW { from { transform: rotate(360deg); } to { transform: rotate(0deg); } }
  </style>
  <rect width="1000" height="280" rx="16" fill="#090d16" stroke="#1e293b" stroke-width="1"/>
  <g>
    <circle cx="155" cy="145" r="88" fill="none" stroke="#1e293b" stroke-width="1.5"/>
    <circle cx="155" cy="145" r="56" fill="none" stroke="#1e293b" stroke-width="1.5" stroke-dasharray="4 4"/>
    <circle cx="155" cy="145" r="26" fill="#0f172a" stroke="#38bdf8" stroke-width="2"/>
    <text x="155" y="150" text-anchor="middle" fill="#f8fafc" font-size="13" font-weight="800" class="mono">STACK</text>
    <g class="orbit-cw">
      <circle cx="155" cy="57" r="6" fill="#38bdf8"/>
      <circle cx="243" cy="145" r="5" fill="#ef4444"/>
    </g>
    <g class="orbit-ccw">
      <circle cx="155" cy="201" r="5" fill="#22c55e"/>
      <circle cx="99" cy="145" r="4.5" fill="#f59e0b"/>
    </g>
  </g>
  <text x="300" y="48" fill="#38bdf8" font-size="12" font-weight="700" letter-spacing="1.8" class="mono">TECH ARSENAL // CORE TOOLS</text>
  <text x="300" y="82" fill="#64748b" font-size="11.5" font-weight="700" class="mono">LANGUAGES</text>
  <rect x="300" y="92" width="84" height="32" rx="8" fill="#0f172a" stroke="#334155"/>
  <text x="342" y="113" text-anchor="middle" fill="#f8fafc" font-size="13" font-weight="600" class="sans">Java</text>
  <rect x="394" y="92" width="116" height="32" rx="8" fill="#0f172a" stroke="#334155"/>
  <text x="452" y="113" text-anchor="middle" fill="#f8fafc" font-size="13" font-weight="600" class="sans">JavaScript</text>
  <rect x="520" y="92" width="116" height="32" rx="8" fill="#0f172a" stroke="#334155"/>
  <text x="578" y="113" text-anchor="middle" fill="#f8fafc" font-size="13" font-weight="600" class="sans">TypeScript</text>
  <rect x="646" y="92" width="76" height="32" rx="8" fill="#0f172a" stroke="#334155"/>
  <text x="684" y="113" text-anchor="middle" fill="#f8fafc" font-size="13" font-weight="600" class="sans">SQL</text>
  <text x="300" y="152" fill="#64748b" font-size="11.5" font-weight="700" class="mono">FULL-STACK &amp; REAL-TIME</text>
  <rect x="300" y="162" width="94" height="32" rx="8" fill="#0f172a" stroke="#38bdf8" stroke-opacity="0.45"/>
  <text x="347" y="183" text-anchor="middle" fill="#e2e8f0" font-size="13" font-weight="600" class="sans">React.js</text>
  <rect x="404" y="162" width="92" height="32" rx="8" fill="#0f172a" stroke="#38bdf8" stroke-opacity="0.45"/>
  <text x="450" y="183" text-anchor="middle" fill="#e2e8f0" font-size="13" font-weight="600" class="sans">Next.js</text>
  <rect x="506" y="162" width="96" height="32" rx="8" fill="#0f172a" stroke="#38bdf8" stroke-opacity="0.45"/>
  <text x="554" y="183" text-anchor="middle" fill="#e2e8f0" font-size="13" font-weight="600" class="sans">Node.js</text>
  <rect x="612" y="162" width="98" height="32" rx="8" fill="#0f172a" stroke="#38bdf8" stroke-opacity="0.45"/>
  <text x="661" y="183" text-anchor="middle" fill="#e2e8f0" font-size="13" font-weight="600" class="sans">Express</text>
  <rect x="720" y="162" width="110" height="32" rx="8" fill="#0f172a" stroke="#38bdf8" stroke-opacity="0.45"/>
  <text x="775" y="183" text-anchor="middle" fill="#e2e8f0" font-size="13" font-weight="600" class="sans">Tailwind</text>
  <rect x="840" y="162" width="108" height="32" rx="8" fill="#0f172a" stroke="#38bdf8" stroke-opacity="0.45"/>
  <text x="894" y="183" text-anchor="middle" fill="#e2e8f0" font-size="13" font-weight="600" class="sans">Socket.IO</text>
  <text x="300" y="220" fill="#64748b" font-size="11.5" font-weight="700" class="mono">DATABASES &amp; APPLIED AI</text>
  <rect x="300" y="230" width="108" height="32" rx="8" fill="#0f172a" stroke="#ef4444" stroke-opacity="0.45"/>
  <text x="354" y="251" text-anchor="middle" fill="#e2e8f0" font-size="13" font-weight="600" class="sans">MongoDB</text>
  <rect x="418" y="230" width="116" height="32" rx="8" fill="#0f172a" stroke="#ef4444" stroke-opacity="0.45"/>
  <text x="476" y="251" text-anchor="middle" fill="#e2e8f0" font-size="13" font-weight="600" class="sans">PostgreSQL</text>
  <rect x="544" y="230" width="90" height="32" rx="8" fill="#0f172a" stroke="#ef4444" stroke-opacity="0.45"/>
  <text x="589" y="251" text-anchor="middle" fill="#e2e8f0" font-size="13" font-weight="600" class="sans">Prisma</text>
  <rect x="644" y="230" width="116" height="32" rx="8" fill="#0f172a" stroke="#ef4444" stroke-opacity="0.45"/>
  <text x="702" y="251" text-anchor="middle" fill="#e2e8f0" font-size="13" font-weight="600" class="sans">Gemini API</text>
  <rect x="770" y="230" width="116" height="32" rx="8" fill="#0f172a" stroke="#ef4444" stroke-opacity="0.45"/>
  <text x="828" y="251" text-anchor="middle" fill="#e2e8f0" font-size="13" font-weight="600" class="sans">LangChain</text>
</svg>`,

  'assets/id-dashboard.svg': `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 300" width="1000" height="300">
  <style>
    .sans { font-family: 'Segoe UI', system-ui, -apple-system, sans-serif; }
    .mono { font-family: 'Consolas', 'Courier New', monospace; }
    .swing { transform-origin: 180px 18px; animation: idSwing 4.6s ease-in-out infinite; }
    @keyframes idSwing { 0%, 100% { transform: rotate(-2.2deg); } 50% { transform: rotate(2.2deg); } }
  </style>
  <rect width="1000" height="300" rx="16" fill="#090d16" stroke="#1e293b" stroke-width="1"/>
  <g class="swing">
    <rect x="171" y="0" width="18" height="34" fill="#ef4444"/>
    <rect x="160" y="28" width="40" height="14" rx="4" fill="#334155"/>
    <rect x="70" y="42" width="220" height="232" rx="14" fill="#0f172a" stroke="#38bdf8" stroke-width="1.5"/>
    <rect x="70" y="42" width="220" height="40" rx="14" fill="#1e293b"/>
    <rect x="70" y="66" width="220" height="16" fill="#1e293b"/>
    <text x="180" y="67" text-anchor="middle" fill="#38bdf8" font-size="11" font-weight="700" letter-spacing="1.6" class="mono">BUILDER ID // 2027</text>
    <circle cx="180" cy="126" r="32" fill="#0b1120" stroke="#ef4444" stroke-width="2"/>
    <text x="180" y="135" text-anchor="middle" fill="#f8fafc" font-size="24" font-weight="800" class="sans">SR</text>
    <text x="180" y="182" text-anchor="middle" fill="#f8fafc" font-size="18" font-weight="800" class="sans">SAHIL RAZA</text>
    <text x="180" y="202" text-anchor="middle" fill="#94a3b8" font-size="12" class="mono">B.Tech CSE · Final Year</text>
    <rect x="94" y="222" width="172" height="28" rx="6" fill="#052e16" stroke="#22c55e" stroke-opacity="0.5"/>
    <text x="180" y="240" text-anchor="middle" fill="#4ade80" font-size="10.5" font-weight="700" letter-spacing="0.8" class="mono">OPEN TO SDE ROLES</text>
  </g>
  <text x="340" y="54" fill="#f87171" font-size="12" font-weight="700" letter-spacing="1.8" class="mono">PUBLIC DASHBOARD // SNAPSHOT</text>
  <text x="340" y="84" fill="#f8fafc" font-size="24" font-weight="800" class="sans">Builder Metrics &amp; Credentials</text>
  <rect x="340" y="110" width="192" height="144" rx="14" fill="#0f172a" stroke="#1e293b"/>
  <text x="364" y="164" fill="#38bdf8" font-size="40" font-weight="800" class="sans">6+</text>
  <text x="364" y="196" fill="#f8fafc" font-size="14" font-weight="700" class="sans">Client &amp; Prod Apps</text>
  <text x="364" y="218" fill="#94a3b8" font-size="12" class="sans">Shipped in internship</text>
  <text x="364" y="234" fill="#94a3b8" font-size="12" class="sans">&amp; personal builds</text>
  <rect x="552" y="110" width="192" height="144" rx="14" fill="#0f172a" stroke="#1e293b"/>
  <text x="576" y="164" fill="#ef4444" font-size="40" font-weight="800" class="sans">3x</text>
  <text x="576" y="196" fill="#f8fafc" font-size="14" font-weight="700" class="sans">Hackathon Wins</text>
  <text x="576" y="218" fill="#94a3b8" font-size="12" class="sans">Runner-Up &amp; Top 5</text>
  <text x="576" y="234" fill="#94a3b8" font-size="12" class="sans">across 60+ teams</text>
  <rect x="764" y="110" width="192" height="144" rx="14" fill="#0f172a" stroke="#1e293b"/>
  <text x="788" y="164" fill="#38bdf8" font-size="40" font-weight="800" class="sans">OCI</text>
  <text x="788" y="196" fill="#f8fafc" font-size="14" font-weight="700" class="sans">Cloud Certified</text>
  <text x="788" y="218" fill="#94a3b8" font-size="12" class="sans">Oracle Cloud Infra</text>
  <text x="788" y="234" fill="#94a3b8" font-size="12" class="sans">Dev &amp; Foundations</text>
</svg>`,

  'assets/connect.svg': `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 210" width="1000" height="210">
  <style>
    .sans { font-family: 'Segoe UI', system-ui, -apple-system, sans-serif; }
    .mono { font-family: 'Consolas', 'Courier New', monospace; }
    .arrow { animation: nudge 1.8s ease-in-out infinite; }
    @keyframes nudge { 0%, 100% { transform: translateX(0px); } 50% { transform: translateX(5px); } }
  </style>
  <rect width="1000" height="210" rx="16" fill="#090d16" stroke="#1e293b" stroke-width="1"/>
  <text x="36" y="48" fill="#38bdf8" font-size="12" font-weight="700" letter-spacing="1.8" class="mono">CONNECT // LET'S BUILD WHAT'S NEXT</text>
  <text x="36" y="76" fill="#f8fafc" font-size="22" font-weight="800" class="sans">Open to SDE roles, full-stack projects &amp; engineering collaborations</text>
  <rect x="36" y="102" width="218" height="78" rx="12" fill="#0f172a" stroke="#1e293b"/>
  <text x="56" y="134" fill="#38bdf8" font-size="15" font-weight="700" class="sans">LinkedIn</text>
  <text x="56" y="158" fill="#94a3b8" font-size="12" class="mono">/in/sahil-raza</text>
  <text x="220" y="148" fill="#38bdf8" font-size="18" font-weight="700" class="arrow">→</text>
  <rect x="272" y="102" width="218" height="78" rx="12" fill="#0f172a" stroke="#1e293b"/>
  <text x="292" y="134" fill="#f8fafc" font-size="15" font-weight="700" class="sans">GitHub</text>
  <text x="292" y="158" fill="#94a3b8" font-size="12" class="mono">@sahilraza12</text>
  <text x="456" y="148" fill="#f8fafc" font-size="18" font-weight="700" class="arrow">→</text>
  <rect x="508" y="102" width="218" height="78" rx="12" fill="#0f172a" stroke="#1e293b"/>
  <text x="528" y="134" fill="#f59e0b" font-size="15" font-weight="700" class="sans">LeetCode</text>
  <text x="528" y="158" fill="#94a3b8" font-size="12" class="mono">Java DSA Grind</text>
  <text x="692" y="148" fill="#f59e0b" font-size="18" font-weight="700" class="arrow">→</text>
  <rect x="744" y="102" width="220" height="78" rx="12" fill="#0f172a" stroke="#ef4444" stroke-opacity="0.45"/>
  <text x="764" y="134" fill="#f87171" font-size="15" font-weight="700" class="sans">Direct Contact</text>
  <text x="764" y="158" fill="#94a3b8" font-size="12" class="mono">Drop a message</text>
  <text x="928" y="148" fill="#f87171" font-size="18" font-weight="700" class="arrow">→</text>
</svg>`
};

for (const [filePath, content] of Object.entries(files)) {
  fs.writeFileSync(path.join(__dirname, filePath), content, 'utf8');
  console.log('Created:', filePath);
}
console.log('Done! Now delete setup.js and push to GitHub.');
