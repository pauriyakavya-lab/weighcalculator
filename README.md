# weighcalculator
this software lets you know the weigh of anything in different planets you just have to type the exact weigh and it will convert it for you.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Solar System Weight Calculator</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@2.44.0/tabler-icons.min.css" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg: #ffffff;
      --bg-secondary: #f5f5f3;
      --bg-tertiary: #eeede8;
      --text-primary: #1a1a19;
      --text-secondary: #5f5e5a;
      --text-tertiary: #888780;
      --border: rgba(0,0,0,0.12);
      --border-md: rgba(0,0,0,0.22);
      --radius-md: 8px;
      --radius-lg: 12px;
      --radius-xl: 16px;
      --font: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    }

    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #1e1e1d;
        --bg-secondary: #2a2a28;
        --bg-tertiary: #242422;
        --text-primary: #f0efe9;
        --text-secondary: #a8a79f;
        --text-tertiary: #6e6d68;
        --border: rgba(255,255,255,0.1);
        --border-md: rgba(255,255,255,0.2);
      }
    }

    body {
      font-family: var(--font);
      background: var(--bg-tertiary);
      color: var(--text-primary);
      min-height: 100vh;
      padding: 2rem 1rem;
    }

    .container {
      max-width: 780px;
      margin: 0 auto;
    }

    header { margin-bottom: 2rem; }
    header h1 { font-size: 24px; font-weight: 500; margin-bottom: 6px; }
    header p { font-size: 15px; color: var(--text-secondary); line-height: 1.6; }

    .input-section {
      background: var(--bg);
      border: 0.5px solid var(--border);
      border-radius: var(--radius-lg);
      padding: 1.25rem 1.5rem;
      margin-bottom: 1.5rem;
    }

    .input-label {
      font-size: 13px;
      color: var(--text-secondary);
      margin-bottom: 10px;
      display: block;
    }

    .input-row { display: flex; gap: 10px; align-items: center; flex-wrap: wrap; }

    input[type="number"] {
      width: 150px;
      padding: 8px 12px;
      font-size: 16px;
      font-family: var(--font);
      background: var(--bg);
      color: var(--text-primary);
      border: 0.5px solid var(--border-md);
      border-radius: var(--radius-md);
      outline: none;
      transition: border-color 0.15s;
    }
    input[type="number"]:focus { border-color: #7f77dd; box-shadow: 0 0 0 3px rgba(127,119,221,0.15); }
    input[type="number"]::-webkit-inner-spin-button { opacity: 0.5; }

    .unit-btn {
      padding: 8px 18px;
      font-size: 14px;
      font-family: var(--font);
      border: 0.5px solid var(--border-md);
      border-radius: var(--radius-md);
      background: var(--bg);
      color: var(--text-secondary);
      cursor: pointer;
      transition: all 0.15s;
    }
    .unit-btn:hover { background: var(--bg-secondary); }
    .unit-btn.active {
      background: var(--bg-secondary);
      color: var(--text-primary);
      border-color: var(--border-md);
      font-weight: 500;
    }

    .planet-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
      gap: 10px;
      margin-bottom: 1rem;
    }

    .planet-card {
      background: var(--bg);
      border: 0.5px solid var(--border);
      border-radius: var(--radius-lg);
      padding: 16px 12px;
      text-align: center;
      cursor: pointer;
      transition: border-color 0.2s, transform 0.1s;
      user-select: none;
    }
    .planet-card:hover { border-color: var(--border-md); transform: translateY(-1px); }
    .planet-card.active-card { border-color: #7f77dd; box-shadow: 0 0 0 2px rgba(127,119,221,0.18); }

    .planet-emoji { font-size: 38px; display: block; margin-bottom: 8px; line-height: 1; }
    .planet-name { font-size: 12px; font-weight: 500; color: var(--text-secondary); margin-bottom: 8px; text-transform: uppercase; letter-spacing: 0.05em; }
    .planet-weight { font-size: 20px; font-weight: 500; color: var(--text-primary); }
    .planet-gravity { font-size: 11px; color: var(--text-tertiary); margin-top: 4px; }

    .fun-fact {
      background: var(--bg-secondary);
      border-radius: var(--radius-md);
      padding: 12px 16px;
      font-size: 14px;
      color: var(--text-secondary);
      line-height: 1.6;
      min-height: 44px;
      transition: opacity 0.2s;
      margin-bottom: 1.5rem;
    }

    .earth-note {
      font-size: 13px;
      color: var(--text-tertiary);
      text-align: center;
      margin-top: 1.5rem;
    }

    footer {
      margin-top: 3rem;
      text-align: center;
      font-size: 12px;
      color: var(--text-tertiary);
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>🪐 Solar System Weight Calculator</h1>
      <p>Enter your weight to see how much you'd weigh across the solar system — gravity varies dramatically from planet to planet.</p>
    </header>

    <div class="input-section">
      <span class="input-label">Your weight on Earth</span>
      <div class="input-row">
        <input type="number" id="weight-input" min="0.1" max="999999" step="0.1" value="70" placeholder="Enter weight" />
        <button class="unit-btn active" id="btn-kg" onclick="setUnit('kg')">kg</button>
        <button class="unit-btn" id="btn-lbs" onclick="setUnit('lbs')">lbs</button>
      </div>
    </div>

    <div class="planet-grid" id="planet-grid"></div>

    <div class="fun-fact" id="fun-fact">💡 Click any planet to learn a fun fact!</div>

    <div class="earth-note">Gravity constants relative to Earth (1.0 = 9.807 m/s²)</div>

    <footer>Built with HTML, CSS &amp; JavaScript &nbsp;·&nbsp; Gravity data from NASA</footer>
  </div>

  <script>
    const planets = [
      { name: "Mercury", emoji: "⚫", gravity: 0.38,  fact: "A single day on Mercury lasts 59 Earth days — longer than its year (88 days)!" },
      { name: "Venus",   emoji: "🟡", gravity: 0.91,  fact: "Venus is hotter than Mercury despite being farther from the Sun — its thick atmosphere traps heat at 465°C." },
      { name: "Moon",    emoji: "🌕", gravity: 0.165, fact: "The Moon's low gravity means astronauts could jump about 6× higher than on Earth!" },
      { name: "Mars",    emoji: "🔴", gravity: 0.38,  fact: "Mars has the tallest volcano in the solar system — Olympus Mons stands 22 km high, nearly 3× Everest." },
      { name: "Jupiter", emoji: "🟠", gravity: 2.53,  fact: "Jupiter's Great Red Spot is a storm that has been raging for over 350 years." },
      { name: "Saturn",  emoji: "💛", gravity: 1.07,  fact: "Saturn is the least dense planet — it would float on water if you had a large enough ocean." },
      { name: "Uranus",  emoji: "🔵", gravity: 0.89,  fact: "Uranus rotates completely on its side with a tilt of 98° — its poles get more sunlight than its equator!" },
      { name: "Neptune", emoji: "🟣", gravity: 1.14,  fact: "Neptune has the fastest winds in the solar system, reaching speeds of 2,100 km/h." },
      { name: "Pluto",   emoji: "🪐", gravity: 0.063, fact: "On Pluto, a 70 kg person weighs just 4.4 kg — less than a house cat on Earth." },
      { name: "Sun",     emoji: "☀️", gravity: 27.9,  fact: "The Sun contains 99.8% of all the mass in our solar system. On its surface, a 70 kg person would weigh almost 2 tonnes!" },
    ];

    let unit = 'kg';
    let activePlanet = null;

    function setUnit(u) {
      unit = u;
      document.getElementById('btn-kg').classList.toggle('active', u === 'kg');
      document.getElementById('btn-lbs').classList.toggle('active', u === 'lbs');
      render();
    }

    function getEarthWeightKg() {
      const raw = parseFloat(document.getElementById('weight-input').value) || 0;
      return unit === 'lbs' ? raw * 0.453592 : raw;
    }

    function displayWeight(kg) {
      if (unit === 'kg') {
        return kg >= 1000
          ? (Math.round(kg / 10) / 100).toFixed(2) + ' t'
          : (Math.round(kg * 10) / 10).toFixed(1) + ' kg';
      } else {
        const lbs = kg * 2.20462;
        return lbs >= 2000
          ? (Math.round(lbs / 10) / 100).toFixed(2) + ' t'
          : (Math.round(lbs * 10) / 10).toFixed(1) + ' lbs';
      }
    }

    function showFact(i) {
      activePlanet = i;
      const el = document.getElementById('fun-fact');
      el.style.opacity = '0';
      setTimeout(() => {
        el.textContent = '💡 ' + planets[i].fact;
        el.style.opacity = '1';
      }, 120);
      document.querySelectorAll('.planet-card').forEach((c, j) => {
        c.classList.toggle('active-card', j === i);
      });
    }

    function render() {
      const earthKg = getEarthWeightKg();
      const grid = document.getElementById('planet-grid');
      grid.innerHTML = planets.map((p, i) => {
        const wt = earthKg * p.gravity;
        return `<div class="planet-card${activePlanet === i ? ' active-card' : ''}" onclick="showFact(${i})">
          <span class="planet-emoji">${p.emoji}</span>
          <div class="planet-name">${p.name}</div>
          <div class="planet-weight">${displayWeight(wt)}</div>
          <div class="planet-gravity">gravity ×${p.gravity}</div>
        </div>`;
      }).join('');
    }

    document.getElementById('weight-input').addEventListener('input', render);
    render();
  </script>
</body>
</html>
