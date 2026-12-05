[index.html](https://github.com/user-attachments/files/35906629/index.html)
<div class="app">
<link rel="stylesheet" href="style.css" >
<body data-page="dashboard">
    <aside class="sidebar">
        <div class="logo">🎓 Smart Student</div>

        <div class="profile">
            <div class="avatar">S</div>
            <div>
                <h3>Student</h3>
                <p>O'quvchi profili</p>
            </div>
        </div>

        <nav>
            <a href="#dashboard" class="active">🏠 Bosh sahifa</a>
            <a href="#tasks">📝 Vazifalar</a>
            <a href="#subjects">📚 Fanlar</a>
            <a href="#schedule">📅 Kunlik reja</a>
        </nav>

        <div class="sidebar-bottom">
            <p>SMART STUDENT</p>
            <small>Bilim — kelajak kaliti!</small>
        </div>
    </aside>

    <main class="main-content">

        <header class="topbar">
            <div>
                <h1>Xush kelibsiz! 👋</h1>
                <p>Bugun ham yangi bilimlar sari qadam tashlang.</p>
            </div>
            <div class="top-icon">🔔</div>
        </header>

        <section class="welcome-banner" id="dashboard">
            <div>
                <span>YOUR FUTURE STARTS HERE</span>
                <h2>Bilimingizni<br>bugundan rivojlantiring!</h2>
                <p>Reja tuzing, vazifalarni bajaring va maqsadingizga erishing.</p>
                <a href="#tasks" class="banner-btn">Vazifalarim →</a>
            </div>
            <div class="banner-emoji">🚀</div>
        </section>

        <section class="stats">
            <div class="stat-card">
                <div class="stat-icon purple">📚</div>
                <p>Jami vazifalar</p>
                <h2 id="totalTasks">0</h2>
            </div>

            <div class="stat-card">
                <div class="stat-icon green">✅</div>
                <p>Bajarilgan</p>
                <h2 id="completedTasks">0</h2>
            </div>

            <div class="stat-card">
                <div class="stat-icon orange">⏳</div>
                <p>Kutilmoqda</p>
                <h2 id="pendingTasks">0</h2>
            </div>
        </section>

        <section class="content-grid">

            <div class="panel tasks-panel" id="tasks">
                <div class="section-heading">
                    <div>
                        <h2>📝 Mening vazifalarim</h2>
                        <p>Bugungi topshiriqlaringizni boshqaring</p>
                    </div>
                </div>

                <form id="taskForm">
                    <input
                        type="text"
                        id="taskInput"
                        placeholder="Yangi vazifani kiriting..."
                        required
                    >

                    <select id="subjectSelect">
                        <option value="Umumiy">Umumiy</option>
                        <option value="Matematika">Matematika</option>
                        <option value="Informatika">Informatika</option>
                        <option value="Ingliz tili">Ingliz tili</option>
                        <option value="Fizika">Fizika</option>
                        <option value="Tarix">Tarix</option>
                    </select>

                    <button type="submit" class="add-btn">+ Qo'shish</button>
                </form>

                <div class="filters">
                    <button class="filter-btn active" data-filter="all">Barchasi</button>
                    <button class="filter-btn" data-filter="pending">Kutilmoqda</button>
                    <button class="filter-btn" data-filter="completed">Bajarilgan</button>
                </div>

                <div id="taskList" class="task-list"></div>
            </div>

            <div class="right-column">

                <div class="panel" id="subjects">
                    <h2>📚 Fanlarim</h2>
                    <p class="muted">O'rganayotgan fanlaringiz</p>

                    <div class="subject-item">
                        <span>📐 Matematika</span>
                        <span class="subject-tag">01</span>
                    </div>

                    <div class="subject-item">
<span>💻 Informatika</span>
                        <span class="subject-tag">02</span>
                    </div>

                    <div class="subject-item">
                        <span>🌍 Ingliz tili</span>
                        <span class="subject-tag">03</span>
                    </div>

                    <div class="subject-item">
                        <span>⚛️ Fizika</span>
                        <span class="subject-tag">04</span>
                    </div>

                    <div class="subject-item">
                        <span>📖 Tarix</span>
                        <span class="subject-tag">05</span>
                    </div>
                </div>

                <div class="panel motivation" id="schedule">
                    <div class="motivation-icon">🌟</div>
                    <h2>Kun shiori</h2>
                    <p>“Bugungi mehnat — ertangi muvaffaqiyat!”</p>
                    <div class="progress-area">
                        <div class="progress-label">
                            <span>Bajarilish darajasi</span>
                            <b id="progressText">0%</b>
                        </div>
                        <div class="progress-bar">
                            <div id="progressFill"></div>
                        </div>
                    </div>
                </div>

            </div>
        </section>

        <footer>
            <p>© 2026 Smart Student | Barcha huquqlar himoyalangan</p>
        </footer>

    </main>
</div>

<script src="script.js"></script>
