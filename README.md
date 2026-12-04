<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FitBalance — питание и спорт</title>
<style>
  :root {
    --bg: #f7faf7;
    --text: #1d2b1f;
    --muted: #5c6b5e;
    --accent: #2e9e5b;
    --accent-dark: #1f7a43;
    --card: #ffffff;
    --border: #e2ece4;
  }
  [data-theme="dark"] {
    --bg: #121712;
    --text: #e8f2e9;
    --muted: #9db3a0;
    --accent: #4fd47f;
    --accent-dark: #35b264;
    --card: #1b221c;
    --border: #2a352b;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    background: var(--bg); color: var(--text);
    line-height: 1.6; transition: background .3s, color .3s;
  }
  header {
    position: sticky; top: 0; z-index: 10;
    background: color-mix(in srgb, var(--bg) 90%, transparent);
    backdrop-filter: blur(10px);
    border-bottom: 1px solid var(--border);
  }
  nav {
    max-width: 1100px; margin: 0 auto; padding: 14px 20px;
    display: flex; align-items: center; gap: 20px; flex-wrap: wrap;
  }
  .logo { font-weight: 800; font-size: 1.2rem; color: var(--accent); }
  .logo span { color: var(--text); }
  nav ul { list-style: none; display: flex; gap: 18px; flex-wrap: wrap; margin-left: auto; }
  nav a { color: var(--muted); text-decoration: none; font-size: .95rem; }
  nav a:hover { color: var(--accent); }
  .theme-btn {
    background: none; border: 1px solid var(--border); color: var(--text);
    border-radius: 8px; padding: 6px 10px; cursor: pointer; font-size: 1rem;
  }
  section { max-width: 1100px; margin: 0 auto; padding: 70px 20px; }
  .hero {
    display: grid; grid-template-columns: 1.2fr 1fr; gap: 40px;
    align-items: center; padding-top: 80px;
  }
  .hero h1 { font-size: clamp(1.9rem, 4vw, 3rem); line-height: 1.15; margin-bottom: 18px; }
  .hero h1 em { color: var(--accent); font-style: normal; }
  .hero p { color: var(--muted); font-size: 1.1rem; margin-bottom: 26px; }
  .btn {
    display: inline-block; background: var(--accent); color: #fff;
    padding: 13px 26px; border-radius: 10px; text-decoration: none;
    font-weight: 600; transition: background .2s, transform .2s;
  }
  .btn:hover { background: var(--accent-dark); transform: translateY(-2px); }
  .hero-art {
    aspect-ratio: 1/1; border-radius: 24px;
    background: linear-gradient(135deg, var(--accent), #7ed957 60%, #f7d060);
    display: flex; align-items: center; justify-content: center;
    font-size: 6rem; user-select: none;
  }
  h2 { font-size: clamp(1.5rem, 3vw, 2.1rem); margin-bottom: 12px; }
  .lead { color: var(--muted); margin-bottom: 34px; max-width: 700px; }
  .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 20px; }
  .card {
    background: var(--card); border: 1px solid var(--border);
    border-radius: 16px; padding: 24px;
    transition: transform .25s, box-shadow .25s;
  }
  .card:hover { transform: translateY(-4px); box-shadow: 0 12px 30px rgba(0,0,0,.08); }
  .card .icon { font-size: 1.8rem; margin-bottom: 12px; }
  .card h3 { font-size: 1.15rem; margin-bottom: 8px; }
  .card p { color: var(--muted); font-size: .95rem; }
  .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 30px; }
  .timeline { border-left: 3px solid var(--accent); padding-left: 22px; }
  .timeline .item { margin-bottom: 22px; position: relative; }
  .timeline .item::before {
    content: ""; position: absolute; left: -30px; top: 6px;
    width: 13px; height: 13px; border-radius: 50%;
    background: var(--accent); border: 2px solid var(--bg);
  }
  .timeline .item strong { display: block; margin-bottom: 4px; }
  .timeline .item span { color: var(--muted); font-size: .95rem; }
  .myth { padding: 18px 20px; border-radius: 12px; background: var(--card); border: 1px solid var(--border); }
  .myth b { color: var(--accent-dark); }
  .checklist { list-style: none; display: grid; gap: 10px; }
  .checklist li {
    background: var(--card); border: 1px solid var(--border);
    border-radius: 10px; padding: 14px 18px; display: flex; gap: 12px; align-items: center;
  }
  .checklist li::before { content: "✓"; color: var(--accent); font-weight: 800; }
  footer {
    border-top: 1px solid var(--border); text-align: center;
    padding: 40px 20px; color: var(--muted); font-size: .9rem;
  }
  .reveal { opacity: 0; transform: translateY(24px); transition: opacity .7s, transform .7s; }
  .reveal.visible { opacity: 1; transform: none; }
  @media (max-width: 820px) {
    .hero, .two-col { grid-template-columns: 1fr; }
    .hero-art { max-width: 340px; margin: 0 auto; width: 100%; }
    nav ul { gap: 12px; }
  }
</style>
</head>
<body>
<header>
  <nav>
    <div class="logo">Fit<span>Balance</span></div>
    <ul>
      <li><a href="#combine">Питание + спорт</a></li>
      <li><a href="#nutrition">Питание</a></li>
      <li><a href="#training">Тренировки</a></li>
      <li><a href="#myths">Мифы</a></li>
      <li><a href="#checklist">Чек-лист</a></li>
    </ul>
    <button class="theme-btn" id="themeBtn" aria-label="Сменить тему">🌙</button>
  </nav>
</header>

<section class="hero">
  <div class="reveal">
    <h1>Здоровое тело — это <em>питание плюс движение</em>, а не одно из двух</h1>
    <p>Тестовый проект о том, как грамотно совмещать правильное питание и тренировки: без жёстких диет, фанатизма и мифов. Только рабочие принципы.</p>
    <a class="btn" href="#combine">С чего начать</a>
  </div>
  <div class="hero-art reveal">🥗🏃</div>
</section>

<section id="combine">
  <div class="reveal">
    <h2>Совмещение правильного питания и спорта</h2>
    <p class="lead">Питание и тренировки работают в связке: еда даёт энергию и материал для восстановления, а движение помогает телу эти ресурсы правильно использовать. Если убрать одно звено, результат проседает.</p>
  </div>
  <div class="two-col">
    <div class="timeline reveal">
      <div class="item"><strong>До тренировки (1–2 часа)</strong><span>Сложные углеводы + немного белка: овсянка с ягодами, рис с курицей, банан с йогуртом.</span></div>
      <div class="item"><strong>Во время тренировки</strong><span>Вода. На длительных нагрузках (60+ мин) — электролиты или лёгкий изотоник.</span></div>
      <div class="item"><strong>После тренировки (в течение 1–2 часов)</strong><span>Белок 20–30 г + углеводы: творог, яйца, рыба, гречка, овощи.</span></div>
      <div class="item"><strong>В течение дня</strong><span>Равномерное распределение белка (1,6–2 г/кг веса при силовых), овощи в каждый приём, достаточная вода.</span></div>
    </div>
    <div class="grid reveal">
      <div class="card"><div class="icon">⚡</div><h3>Энергия</h3><p>Углеводы — топливо для мышц. Их дефицит = вялость и плохая техника.</p></div>
      <div class="card"><div class="icon">🛠️</div><h3>Восстановление</h3><p>Белок и сон чинят мышечные волокна. Без них тренировка не даёт роста.</p></div>
      <div class="card"><div class="icon">⚖️</div><h3>Баланс</h3><p>Дефицит калорий — для снижения веса, профицит — для набора. Спорт ускоряет обмен.</p></div>
      <div class="card"><div class="icon">💧</div><h3>Вода</h3><p>Даже лёгкое обезвоживание снижает выносливость и концентрацию.</p></div>
    </div>
  </div>
</section>

<section id="nutrition">
  <div class="reveal">
    <h2>Основы питания без фанатизма</h2>
    <p class="lead">Не нужно считать каждую калорию до десятой доли. Достаточно нескольких простых правил, которые легко держать годами.</p>
  </div>
  <div class="grid">
    <div class="card reveal"><div class="icon">🥦</div><h3>Половина тарелки — овощи</h3><p>Клетчатка, витамины, сытость. Свежие, тушёные, запечённые — любые.</p></div>
    <div class="card reveal"><div class="icon">🍗</div><h3>Белок в каждом приёме</h3><p>Курица, рыба, яйца, бобовые, творог. Помогает сохранять мышцы и насыщает.</p></div>
    <div class="card reveal"><div class="icon">🍚</div><h3>Сложные углеводы</h3><p>Крупы, картофель, хлеб из цельного зерна — вместо сладких перекусов.</p></div>
    <div class="card reveal"><div class="icon">🥑</div><h3>Полезные жиры</h3><p>Орехи, оливковое масло, авокадо, рыба. Не боимся жиров — боимся их избытка.</p></div>
    <div class="card reveal"><div class="icon">🍬</div><h3>Сахар — не запрет</h3><p>80/20: большую часть рациона составляют полезные продукты, 20% — любимые лакомства.</p></div>
    <div class="card reveal"><div class="icon">🕒</div><h3>Режим</h3><p>3–4 приёма пищи в удобное время. Пропуск завтрака — не грех, если так комфортнее.</p></div>
  </div>
</section>

<section id="training">
  <div class="reveal">
    <h2>Тренировки: минимум, который работает</h2>
    <p class="lead">Тестовый набор принципов для новичка. Главное — регулярность, а не идеальная программа.</p>
  </div>
  <div class="grid">
    <div class="card reveal"><div class="icon">🏋️</div><h3>Силовые 2–3 раза в неделю</h3><p>Базовые движения: присед, тяга, жим, подтягивания. Прогрессия весов или повторений.</p></div>
    <div class="card reveal"><div class="icon">🚶</div><h3>10 000 шагов</h3><p>Самая недооценённая тренировка. Ходьба — это кардио, доступное каждому.</p></div>
    <div class="card reveal"><div class="icon">🧘</div><h3>Растяжка и мобильность</h3><p>5–10 минут в день снижают риск травм и улучшают самочувствие.</p></div>
    <div class="card reveal"><div class="icon">😴</div><h3>Сон 7–9 часов</h3><p>Без сна ни питание, ни тренировки не дадут результата. Это часть плана.</p></div>
  </div>
</section>

<section id="myths">
  <div class="reveal">
    <h2>Популярные мифы</h2>
    <p class="lead">Коротко о том, что чаще всего сбивает с толку новичков.</p>
  </div>
  <div class="grid">
    <div class="myth reveal"><b>Миф:</b> «Нужно есть 5–6 раз в день маленькими порциями».<br><b>На деле:</b> частота приёмов пищи почти не влияет на метаболизм. Важнее общий рацион.</div>
    <div class="myth reveal"><b>Миф:</b> «Углеводы после 18:00 откладываются в жир».<br><b>На деле:</b> значение имеет суточный баланс калорий, а не время ужина.</div>
    <div class="myth reveal"><b>Миф:</b> «Кардио сжигает жир, а силовые — нет».<br><b>На деле:</b> жир уходит при дефиците калорий. Силовые сохраняют мышцы и повышают расход.</div>
    <div class="myth reveal"><b>Миф:</b> «Протеин вреден для почек».<br><b>На деле:</b> у здоровых людей умеренно повышенный белок безопасен. При болезнях почек — консультация врача.</div>
  </div>
</section>

<section id="checklist">
  <div class="reveal">
    <h2>Чек-лист здоровой недели</h2>
    <p class="lead">Распечатайте или сохраните — и отмечайте выполненное.</p>
  </div>
  <ul class="checklist reveal">
    <li>2–3 силовые тренировки</li>
    <li>7–9 часов сна хотя бы 5 ночей из 7</li>
    <li>Овощи в каждый основной приём пищи</li>
    <li>1,5–2 литра воды в день</li>
    <li>10 000 шагов минимум 4 дня</li>
    <li>Один «разгрузочный» день без тренировок</li>
    <li>Одно любимое лакомство без чувства вины</li>
  </ul>
</section>

<footer>
  <p><strong>FitBalance</strong> — тестовый проект о здоровом образе жизни.</p>
  <p>Материалы носят информационный характер и не заменяют консультацию врача или нутрициолога.</p>
</footer>

<script>
  // Переключение темы
  const btn = document.getElementById('themeBtn');
  const saved = localStorage.getItem('theme');
  if (saved === 'dark') { document.documentElement.dataset.theme = 'dark'; btn.textContent = '☀️'; }
  btn.addEventListener('click', () => {
    const isDark = document.documentElement.dataset.theme === 'dark';
    document.documentElement.dataset.theme = isDark ? '' : 'dark';
    btn.textContent = isDark ? '🌙' : '☀️';
    localStorage.setItem('theme', isDark ? 'light' : 'dark');
  });

  // Анимация появления при скролле
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); observer.unobserve(e.target); } });
  }, { threshold: 0.12 });
  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
</script>
</body>
</html>
