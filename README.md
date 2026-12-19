
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#080b16">
  <meta name="description" content="OrganizaIA: tu espacio inteligente para organizar tareas, notas y proyectos.">
  <title>OrganizaIA | Tu organización inteligente</title>
  <link rel="stylesheet" href="style.css">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
</head>
<body>

  <aside class="sidebar">
    <div class="brand">
      <span class="brand-icon">✦</span>
      <span>Organiza<span class="accent">IA</span></span>
    </div>

    <nav>
      <a href="#inicio" class="nav-link active">⌂ Inicio</a>
      <a href="#tareas" class="nav-link">▣ Tareas</a>
      <a href="#notas" class="nav-link">▤ Notas</a>
      <a href="#asistente" class="nav-link">✧ Asistente IA</a>
    </nav>

    <div class="sidebar-footer">
      <span class="status-dot"></span>
      Sistema activo
    </div>
  </aside>

  <main class="main-content" id="inicio">

    <header class="topbar">
      <div>
        <p class="eyebrow">TU ESPACIO DIGITAL</p>
        <h1>Organiza tu mundo.</h1>
        <p class="subtitle">Todo bajo control, en un solo lugar.</p>
      </div>
      <div class="date-display" id="current-date"></div>
    </header>

    <section class="stats">
      <article class="stat-card">
        <span class="stat-icon">▣</span>
        <p>Tareas totales</p>
        <h2 id="total-tasks">0</h2>
      </article>
      <article class="stat-card">
        <span class="stat-icon">✓</span>
        <p>Completadas</p>
        <h2 id="completed-tasks">0</h2>
      </article>
      <article class="stat-card">
        <span class="stat-icon">◷</span>
        <p>Pendientes</p>
        <h2 id="pending-tasks">0</h2>
      </article>
    </section>

    <section class="panel" id="tareas">
      <div class="section-heading">
        <div>
          <p class="eyebrow">PRODUCTIVIDAD</p>
          <h2>Mis tareas</h2>
        </div>
        <span class="tag">ORGANIZAIA</span>
      </div>

      <form id="task-form" class="task-form">
        <input id="task-input" type="text"
          placeholder="¿Qué necesitas hacer?" required maxlength="120">
        <select id="task-priority" aria-label="Prioridad">
          <option value="Normal">Normal</option>
          <option value="Alta">Alta</option>
          <option value="Baja">Baja</option>
        </select>
        <button type="submit">+ Añadir</button>
      </form>

      <div id="task-list" class="task-list">
        <p class="empty-state">Todavía no tienes tareas. ¡Añade la primera!</p>
      </div>
    </section>

    <section class="panel" id="notas">
      <div class="section-heading">
        <div>
          <p class="eyebrow">IDEAS Y RECORDATORIOS</p>
          <h2>Mis notas</h2>
        </div>
      </div>

      <textarea id="notes-input"
        placeholder="Escribe aquí tus ideas, recordatorios o apuntes..."></textarea>
      <p class="save-status" id="save-status">Tus notas se guardan automáticamente.</p>
    </section>

    <section class="panel assistant-panel" id="asistente">
      <div class="section-heading">
        <div>
          <p class="eyebrow">INTELIGENCIA ARTIFICIAL</p>
          <h2>Asistente OrganizaIA</h2>
        </div>
        <span class="ai-badge">✦ IA</span>
      </div>

      <div class="chat-box" id="chat-box">
        <div class="message assistant-message">
          ¡Hola! Soy OrganizaIA. Puedo ayudarte a organizar tus tareas
          y darte ideas para mejorar tu productividad.
        </div>
      </div>

      <form id="chat-form" class="chat-form">
        <input id="chat-input" type="text"
          placeholder="Escribe tu mensaje..." required maxlength="500">
        <button type="submit">Enviar ↗</button>
      </form>
      <p class="save-status">Versión inicial: asistente de demostración, sin conexión a un modelo de IA externo.</p>
    </section>

    <footer>
      <p>© 2026 OrganizaIA · Organiza tu mundo con inteligencia.</p>
    </footer>

  </main>

  <script src="script.js"></script>
</body>
</html>
