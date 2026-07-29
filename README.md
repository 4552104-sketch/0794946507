<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>עמותת הקהילה — לוח מודעות וטבלה שיתופית</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Frank+Ruhl+Libre:wght@500;700;900&family=Rubik:wght@400;500;600;700&display=swap" rel="stylesheet">
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    :root {
      --bg: #FBF7EF;
      --paper: #F5EEE0;
      --ink: #2B2A28;
      --ink-soft: #5B5750;
      --pine: #3C6255;
      --pine-dark: #263F38;
      --mustard: #D9A441;
      --rust: #8B5E3C;
      --card: #FFFFFF;
      --line: rgba(43,42,40,0.14);
      --shadow: 0 6px 18px rgba(43,42,40,0.10);
    }
    body {
      margin: 0;
      background: var(--bg);
      color: var(--ink);
      font-family: 'Rubik', sans-serif;
      line-height: 1.55;
    }
    h1, h2, h3 {
      font-family: 'Frank Ruhl Libre', serif;
    }
    .clip-jagged {
      clip-path: polygon(
        0% 100%, 2% 40%, 5% 100%, 8% 30%, 11% 100%, 14% 45%, 17% 100%, 20% 35%,
        23% 100%, 26% 40%, 29% 100%, 32% 30%, 35% 100%, 38% 45%, 41% 100%, 44% 35%,
        47% 100%, 50% 40%, 53% 100%, 56% 30%, 59% 100%, 62% 45%, 65% 100%, 68% 35%,
        71% 100%, 74% 40%, 77% 100%, 80% 30%, 83% 100%, 86% 45%, 89% 100%, 92% 35%,
        95% 100%, 98% 40%, 100% 100%
      );
    }
    .note-card:nth-child(3n+1) { transform: rotate(-1.2deg); }
    .note-card:nth-child(3n+2) { transform: rotate(0.8deg); }
    .note-card:nth-child(3n) { transform: rotate(-0.5deg); }
  </style>
</head>
<body class="min-h-screen pb-16">

  <!-- Header Hero -->
  <header class="bg-gradient-to-br from-[#3C6255] to-[#263F38] text-[#F6F2E8] pt-12 pb-16 px-4 relative overflow-hidden shadow-lg">
    <div class="max-w-5xl mx-auto text-center relative z-10">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full border border-white/30 bg-white/10 text-xs tracking-wider mb-4 text-[#EFE7D2]">
        <span>✨</span> <span>עמותה קהילתית רשמית</span>
      </div>
      <h1 id="header-org-name" class="text-4xl sm:text-5xl md:text-6xl font-black mb-3 tracking-tight">
        עמותת הקהילה
      </h1>
      <p id="header-tagline" class="text-base sm:text-lg max-w-2xl mx-auto text-[#E7E0CC] font-light leading-relaxed mb-6">
        לוח מודעות ומידע פתוח לחברי העמותה — עדכונים שוטפים וטבלת נתונים משותפת בזמן אמת.
      </p>

      <!-- Quick stats -->
      <div class="flex flex-wrap items-center justify-center gap-4 sm:gap-8 text-xs sm:text-sm text-emerald-100/90 pt-2 border-t border-white/10 max-w-lg mx-auto">
        <div class="flex items-center gap-1.5">
          <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
          <span>מערכת מסונכרנת</span>
        </div>
        <div>📋 <span id="stat-records">0</span> רשומות בטבלה</div>
        <div>📌 <span id="stat-updates">0</span> עדכונים פעילים</div>
      </div>
    </div>
    <div class="absolute bottom-0 left-0 right-0 h-6 bg-[#FBF7EF] clip-jagged"></div>
  </header>

  <!-- Main Content -->
  <main class="max-w-5xl mx-auto px-4 mt-8 space-y-12">

    <!-- Updates Bulletin Section -->
    <section>
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-6 pb-3 border-b border-[#2B2A28]/10">
        <div>
          <h2 class="text-3xl font-bold text-[#263F38]">📌 לוח מודעות ועדכונים</h2>
          <p class="text-sm text-[#5B5750]">הודעות שוטפות, אירועים ועדכוני קהילה</p>
        </div>
        <div class="flex items-center gap-2">
          <button id="add-update-btn" onclick="toggleUpdateForm()" class="hidden bg-[#D9A441] hover:bg-[#c29135] text-[#3A2A0E] px-4 py-2 rounded-lg text-sm font-semibold shadow transition cursor-pointer">
            + עדכון חדש
          </button>
        </div>
      </div>

      <!-- Add Update Form -->
      <div id="update-form-box" class="hidden bg-[#F5EEE0] border border-[#2B2A28]/20 rounded-xl p-5 mb-8 shadow-sm">
        <h3 class="text-lg font-bold text-[#263F38] mb-3">פרסום עדכון חדש</h3>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-3">
          <input type="text" id="new-update-title" placeholder="כותרת העדכון" class="w-full px-3 py-2 border border-[#2B2A28]/20 rounded-lg text-sm bg-white focus:outline-none focus:ring-2 focus:ring-[#3C6255]">
          <input type="text" id="new-update-author" placeholder="שם המפרסם / תפקיד" class="w-full px-3 py-2 border border-[#2B2A28]/20 rounded-lg text-sm bg-white focus:outline-none focus:ring-2 focus:ring-[#3C6255]">
        </div>
        <textarea id="new-update-text" rows="3" placeholder="תוכן העדכון..." class="w-full px-3 py-2 border border-[#2B2A28]/20 rounded-lg text-sm bg-white focus:outline-none focus:ring-2 focus:ring-[#3C6255] mb-3"></textarea>
        <div class="flex justify-end gap-2">
          <button onclick="toggleUpdateForm()" class="px-4 py-2 text-sm font-medium text-gray-600 hover:text-gray-800 cursor-pointer">ביטול</button>
          <button onclick="submitNewUpdate()" class="bg-[#3C6255] hover:bg-[#263F38] text-white px-5 py-2 rounded-lg text-sm font-semibold shadow cursor-pointer">פרסום</button>
        </div>
      </div>

      <!-- Updates Grid -->
      <div id="updates-container" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Rendered dynamically -->
      </div>
    </section>

    <!-- Data Table Section -->
    <section>
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-4 pb-3 border-b border-[#2B2A28]/10">
        <div>
          <h2 class="text-3xl font-bold text-[#263F38]">📊 טבלת נתונים קהילתית</h2>
          <p class="text-sm text-[#5B5750]">טבלה משותפת בזמן אמת, ניתן לייצא ולערוך</p>
        </div>

        <!-- Lock Control Bar -->
        <div class="flex items-center gap-3 bg-white px-4 py-2 rounded-full border border-[#2B2A28]/15 shadow-sm">
          <div class="flex items-center gap-2 text-xs font-medium">
            <span id="editor-status-dot" class="w-2.5 h-2.5 rounded-full bg-[#8B5E3C]"></span>
            <span id="editor-status-text" class="text-gray-700">מצב צפייה בלבד</span>
          </div>
          <button id="editor-toggle-btn" onclick="handleLockToggle()" class="text-xs bg-[#3C6255] hover:bg-[#263F38] text-white px-3 py-1.5 rounded-md font-medium transition cursor-pointer">
            כניסת עורך
          </button>
        </div>
      </div>

      <!-- Search & Toolbar -->
      <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
        <div class="relative flex-1 min-w-[220px]">
          <input type="text" id="table-search-input" oninput="renderTable()" placeholder="🔍 חיפוש בטבלה..." class="w-full pl-3 pr-9 py-2 border border-[#2B2A28]/20 rounded-lg text-sm bg-white focus:outline-none focus:ring-2 focus:ring-[#3C6255]">
        </div>

        <div id="editor-toolbar" class="hidden flex flex-wrap items-center gap-2">
          <button onclick="addNewRow()" class="bg-white border border-[#3C6255] text-[#263F38] hover:bg-emerald-50 px-3 py-1.5 rounded-lg text-xs font-semibold shadow-sm cursor-pointer">+ שורה</button>
          <button onclick="addNewColumn()" class="bg-white border border-[#3C6255] text-[#263F38] hover:bg-emerald-50 px-3 py-1.5 rounded-lg text-xs font-semibold shadow-sm cursor-pointer">+ עמודה</button>
          <button onclick="openImportModal()" class="bg-[#D9A441] hover:bg-[#c29135] text-[#3A2A0E] px-3 py-1.5 rounded-lg text-xs font-semibold shadow-sm cursor-pointer">ייבוא מאקסל</button>
          <button onclick="exportToCsv()" class="bg-emerald-700 hover:bg-emerald-800 text-white px-3 py-1.5 rounded-lg text-xs font-semibold shadow-sm cursor-pointer">ייצוא ל-CSV</button>
        </div>
      </div>

      <!-- Table Wrapper -->
      <div class="bg-white rounded-xl shadow-md border border-[#2B2A28]/15 overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-right text-sm border-collapse">
            <thead>
              <tr id="table-head-row" class="bg-[#263F38] text-[#F6F2E8] font-semibold text-xs tracking-wider">
                <!-- Dynamic headers -->
              </tr>
            </thead>
            <tbody id="table-body-rows" class="divide-y divide-[#2B2A28]/10 text-gray-800">
              <!-- Dynamic rows -->
            </tbody>
          </table>
        </div>
      </div>
    </section>

  </main>

  <!-- Footer -->
  <footer class="mt-16 text-center text-xs text-[#5B5750] space-y-2">
    <div id="save-indicator-msg" class="h-4 text-emerald-700 font-medium"></div>
    <div>
      <button onclick="openAdminModal()" class="underline hover:text-black font-medium cursor-pointer">הגדרות מנהל מערכת</button>
    </div>
  </footer>

  <!-- Import Modal -->
  <div id="import-modal-overlay" class="hidden fixed inset-0 bg-black/60 z-50 flex items-center justify-center p-4">
    <div class="bg-white rounded-xl p-6 max-w-lg w-full shadow-2xl">
      <h3 class="text-xl font-bold text-[#263F38] mb-2">ייבוא נתונים מאקסל / Google Sheets</h3>
      <p class="text-xs text-gray-600 mb-4">
        העתיקו את הטבלה מאקסל או מגוגל שיטס (Ctrl+C) והדביקו אותה כאן (Ctrl+V). השורה הראשונה תוגדר ככותרות.
      </p>
      <textarea id="import-pasted-text" rows="6" placeholder="הדביקו כאן את הטבלה..." class="w-full p-3 text-xs border border-gray-300 rounded-lg mb-4 font-mono focus:outline-none focus:ring-2 focus:ring-[#3C6255]"></textarea>
      <div class="flex justify-end gap-2">
        <button onclick="closeImportModal()" class="px-4 py-2 text-xs font-medium text-gray-600 hover:text-gray-800 cursor-pointer">ביטול</button>
        <button onclick="applyImportData()" class="bg-[#3C6255] hover:bg-[#263F38] text-white px-5 py-2 rounded-lg text-xs font-semibold shadow cursor-pointer">ייבוא לטבלה</button>
      </div>
    </div>
  </div>

  <!-- Admin Modal -->
  <div id="admin-modal-overlay" class="hidden fixed inset-0 bg-black/60 z-50 flex items-center justify-center p-4">
    <div class="bg-white rounded-xl p-6 max-w-md w-full shadow-2xl space-y-4">
      <h3 class="text-xl font-bold text-[#263F38]">הגדרות מנהל מערכת</h3>
      <p class="text-xs text-gray-600">הזן סיסמת מנהל לביצוע שינויים בהגדרות:</p>
      <input type="password" id="admin-pass-input" placeholder="סיסמת מנהל" class="w-full px-3 py-2 border rounded-lg text-sm bg-gray-50">
      <div id="admin-settings-fields" class="hidden space-y-3 pt-2 border-t">
        <div>
          <label class="block text-xs font-medium text-gray-700 mb-1">שם העמותה:</label>
          <input type="text" id="admin-org-name" class="w-full px-3 py-1.5 text-xs border rounded-lg">
        </div>
        <div>
          <label class="block text-xs font-medium text-gray-700 mb-1">תיאור / תג ליין:</label>
          <input type="text" id="admin-org-tagline" class="w-full px-3 py-1.5 text-xs border rounded-lg">
        </div>
        <div>
          <label class="block text-xs font-medium text-gray-700 mb-1">סיסמת עורך חדשה:</label>
          <input type="text" id="admin-editor-pass" class="w-full px-3 py-1.5 text-xs border rounded-lg">
        </div>
        <div>
          <label class="block text-xs font-medium text-gray-700 mb-1">סיסמת מנהל חדשה:</label>
          <input type="text" id="admin-admin-pass" class="w-full px-3 py-1.5 text-xs border rounded-lg">
        </div>
      </div>
      <div class="flex justify-end gap-2 pt-2">
        <button onclick="closeAdminModal()" class="px-4 py-2 text-xs font-medium text-gray-600 cursor-pointer">סגור</button>
        <button id="admin-verify-btn" onclick="verifyAdminPass()" class="bg-[#3C6255] text-white px-4 py-2 rounded-lg text-xs font-semibold cursor-pointer">אשר סיסמה</button>
        <button id="admin-save-btn" onclick="saveAdminSettings()" class="hidden bg-emerald-700 text-white px-4 py-2 rounded-lg text-xs font-semibold cursor-pointer">שמור שינויים</button>
      </div>
    </div>
  </div>

  <script>
    let accessConfig = {
      editorPassword: "1234",
      adminPassword: "admin123",
      orgName: "עמותת הקהילה",
      orgTagline: "לוח מודעות ומידע פתוח לחברי העמותה — עדכונים שוטפים וטבלת נתונים משותפת בזמן אמת."
    };

    let tableData = {
      headers: ["שם מלא", "תפקיד בעמותה", "טלפון", "דוא\"ל", "אזור / צוות", "סטטוס"],
      rows: [
        ["אברהם כהן", "יו\"ר העמותה", "050-1234567", "avi@community.org.il", "מרכז", "פעיל"],
        ["שרה לוי", "רכזת מתנדבים", "052-9876543", "sara@community.org.il", "צפון", "פעיל"],
        ["דוד מזרחי", "גזבר העמותה", "054-5551234", "david@community.org.il", "ירושלים", "פעיל"],
        ["רחל גולדברג", "חברת ועד", "053-4449876", "rachel@community.org.il", "דרום", "פעיל"]
      ]
    };

    let updatesList = [
      {
        id: "update-1",
        title: "אספה כללית שנתית",
        text: "חברות וחברים יקרים, האספה הכללית השנתית תתקיים ביום שלישי הקרוב בשעה 19:00 במרכז הקהילתי. על הפרק: סקירת פעילות, אישור דוח כספי ובחירת חברי ועד.",
        author: "ועד העמותה",
        timestamp: Date.now() - 3600000 * 2,
        pinned: true
      },
      {
        id: "update-2",
        title: "מבצע חלוקת מצרכים לחג",
        text: "מבצע הלוגיסטיקה השנתי יוצא לדרך! דרושים מתנדבים עם רכבים לשינוע חבילות מזון.",
        author: "צוות לוגיסטיקה",
        timestamp: Date.now() - 3600000 * 24,
        pinned: false
      }
    ];

    let isEditor = false;

    // Load saved data
    try {
      const savedAccess = localStorage.getItem('sa_access');
      if (savedAccess) accessConfig = JSON.parse(savedAccess);
      const savedTable = localStorage.getItem('sa_table');
      if (savedTable) tableData = JSON.parse(savedTable);
      const savedUpdates = localStorage.getItem('sa_updates');
      if (savedUpdates) updatesList = JSON.parse(savedUpdates);
    } catch (e) {}

    function saveAll() {
      try {
        localStorage.setItem('sa_access', JSON.stringify(accessConfig));
        localStorage.setItem('sa_table', JSON.stringify(tableData));
        localStorage.setItem('sa_updates', JSON.stringify(updatesList));
        const ind = document.getElementById('save-indicator-msg');
        if (ind) {
          ind.textContent = 'נשמר בהצלחה ✓';
          setTimeout(() => { ind.textContent = ''; }, 2000);
        }
      } catch (e) {}
    }

    function renderAll() {
      document.getElementById('header-org-name').textContent = accessConfig.orgName || "עמותת הקהילה";
      document.getElementById('header-tagline').textContent = accessConfig.orgTagline || "";
      document.getElementById('stat-records').textContent = tableData.rows.length;
      document.getElementById('stat-updates').textContent = updatesList.length;

      const dot = document.getElementById('editor-status-dot');
      const text = document.getElementById('editor-status-text');
      const toggleBtn = document.getElementById('editor-toggle-btn');
      const toolbar = document.getElementById('editor-toolbar');
      const addUpdateBtn = document.getElementById('add-update-btn');

      if (isEditor) {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-emerald-500 animate-ping';
        text.textContent = 'מצב עריכה פעיל';
        toggleBtn.textContent = 'נעילה';
        toolbar.classList.remove('hidden');
        addUpdateBtn.classList.remove('hidden');
      } else {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-[#8B5E3C]';
        text.textContent = 'מצב צפייה בלבד';
        toggleBtn.textContent = 'כניסת עורך';
        toolbar.classList.add('hidden');
        addUpdateBtn.classList.add('hidden');
      }

      renderUpdates();
      renderTable();
    }

    function renderUpdates() {
      const container = document.getElementById('updates-container');
      container.innerHTML = '';

      if (!updatesList.length) {
        container.innerHTML = '<div class="col-span-full p-8 text-center bg-white rounded-xl border border-dashed border-gray-300 text-gray-500 text-sm">אין עדיין עדכונים בלוח המודעות.</div>';
        return;
      }

      updatesList.forEach((u) => {
        const card = document.createElement('div');
        card.className = 'note-card bg-white rounded-lg p-5 shadow-md border border-[#2B2A28]/15 relative flex flex-col justify-between';
        const dateStr = u.timestamp ? new Date(u.timestamp).toLocaleDateString('he-IL') : '';
        
        card.innerHTML = `
          <div class="absolute -top-2 right-6 w-4 h-4 rounded-full bg-[#8B5E3C] shadow-sm"></div>
          <div>
            <div class="flex items-center justify-between mb-2">
              <h3 class="text-lg font-bold text-[#2B2A28]">${escapeHtml(u.title)}</h3>
              ${u.pinned ? '<span class="text-xs bg-amber-100 text-amber-800 px-2 py-0.5 rounded font-medium">נעוץ 📌</span>' : ''}
            </div>
            <p class="text-xs text-[#5B5750] whitespace-pre-wrap leading-relaxed mb-4">${escapeHtml(u.text)}</p>
          </div>
          <div class="flex items-center justify-between text-[11px] text-[#8B5E3C] pt-2 border-t border-gray-100">
            <span>✍️ ${escapeHtml(u.author || "חבר עמותה")} · ${dateStr}</span>
            ${isEditor ? `<button onclick="deleteUpdate('${u.id}')" class="text-red-600 hover:underline cursor-pointer">מחיקה</button>` : ''}
          </div>
        `;
        container.appendChild(card);
      });
    }

    function renderTable() {
      const headRow = document.getElementById('table-head-row');
      const body = document.getElementById('table-body-rows');
      const searchVal = (document.getElementById('table-search-input')?.value || '').toLowerCase().trim();

      headRow.innerHTML = '';
      body.innerHTML = '';

      tableData.headers.forEach((h, colIdx) => {
        const th = document.createElement('th');
        th.className = 'px-4 py-3 border-b border-[#2B2A28]/20';
        th.textContent = h;
        if (isEditor) {
          th.contentEditable = true;
          th.onblur = (e) => {
            tableData.headers[colIdx] = e.target.textContent;
            saveAll();
          };
        }
        headRow.appendChild(th);
      });

      if (isEditor) {
        const actTh = document.createElement('th');
        actTh.className = 'px-4 py-3 border-b border-[#2B2A28]/20 w-20 text-center';
        actTh.textContent = 'פעולות';
        headRow.appendChild(actTh);
      }

      const filteredRows = tableData.rows.filter(row => {
        if (!searchVal) return true;
        return row.some(cell => String(cell).toLowerCase().includes(searchVal));
      });

      filteredRows.forEach((row, rIdx) => {
        const tr = document.createElement('tr');
        tr.className = rIdx % 2 === 0 ? 'bg-white' : 'bg-[#FAF6EC]';

        row.forEach((cell, cIdx) => {
          const td = document.createElement('td');
          td.className = 'px-4 py-3 border-b border-[#2B2A28]/10 text-xs';
          td.textContent = cell;
          if (isEditor) {
            td.contentEditable = true;
            td.className += ' focus:bg-amber-50 focus:outline-none focus:ring-1 focus:ring-[#D9A441]';
            td.onblur = (e) => {
              tableData.rows[rIdx][cIdx] = e.target.textContent;
              saveAll();
            };
          }
          tr.appendChild(td);
        });

        if (isEditor) {
          const actTd = document.createElement('td');
          actTd.className = 'px-4 py-3 border-b border-[#2B2A28]/10 text-center';
          actTd.innerHTML = `<button onclick="deleteRow(${rIdx})" class="text-xs text-red-600 hover:bg-red-50 px-2 py-1 rounded cursor-pointer">מחק</button>`;
          tr.appendChild(actTd);
        }

        body.appendChild(tr);
      });
    }

    function handleLockToggle() {
      if (isEditor) {
        isEditor = false;
        renderAll();
      } else {
        const pass = prompt('הזן סיסמת עורך:');
        if (pass === accessConfig.editorPassword) {
          isEditor = true;
          renderAll();
        } else if (pass !== null) {
          alert('סיסמה שגויה');
        }
      }
    }

    function toggleUpdateForm() {
      document.getElementById('update-form-box').classList.toggle('hidden');
    }

    function submitNewUpdate() {
      const title = document.getElementById('new-update-title').value.trim();
      const author = document.getElementById('new-update-author').value.trim() || 'חבר עמותה';
      const text = document.getElementById('new-update-text').value.trim();

      if (!title || !text) {
        alert('נא למלא כותרת ותוכן');
        return;
      }

      updatesList.unshift({
        id: 'up-' + Date.now(),
        title,
        text,
        author,
        timestamp: Date.now(),
        pinned: false
      });

      saveAll();
      toggleUpdateForm();
      document.getElementById('new-update-title').value = '';
      document.getElementById('new-update-text').value = '';
      renderAll();
    }

    function deleteUpdate(id) {
      if (confirm('למחוק עדכון זה?')) {
        updatesList = updatesList.filter(u => u.id !== id);
        saveAll();
        renderAll();
      }
    }

    function addNewRow() {
      tableData.rows.push(tableData.headers.map(() => ''));
      saveAll();
      renderAll();
    }

    function addNewColumn() {
      const name = prompt('שם העמודה החדשה:', 'עמודה חדשה');
      if (name) {
        tableData.headers.push(name);
        tableData.rows.forEach(r => r.push(''));
        saveAll();
        renderAll();
      }
    }

    function deleteRow(idx) {
      if (confirm('למחוק שורה זו?')) {
        tableData.rows.splice(idx, 1);
        saveAll();
        renderAll();
      }
    }

    function openImportModal() {
      document.getElementById('import-modal-overlay').classList.remove('hidden');
    }

    function closeImportModal() {
      document.getElementById('import-modal-overlay').classList.add('hidden');
      document.getElementById('import-pasted-text').value = '';
    }

    function applyImportData() {
      const raw = document.getElementById('import-pasted-text').value.trim();
      if (!raw) return;

      const lines = raw.split(/\r?\n/).filter(l => l.trim().length > 0);
      const parsed = lines.map(l => l.split('\t'));
      const newHeaders = parsed.shift();
      const maxCols = newHeaders.length;
      const newRows = parsed.map(r => {
        const copy = r.slice(0, maxCols);
        while (copy.length < maxCols) copy.push('');
        return copy;
      });

      if (confirm(`לייבא ${newRows.length} שורות ו-${newHeaders.length} עמודות? הפעולה תחליף את הטבלה הנוכחית.`)) {
        tableData = { headers: newHeaders, rows: newRows };
        saveAll();
        renderAll();
        closeImportModal();
      }
    }

    function exportToCsv() {
      let csvContent = "data:text/csv;charset=utf-8,\uFEFF";
      csvContent += tableData.headers.join(",") + "\n";
      tableData.rows.forEach(r => {
        csvContent += r.map(c => `"${String(c).replace(/"/g, '""')}"`).join(",") + "\n";
      });
      const encodedUri = encodeURI(csvContent);
      const link = document.createElement("a");
      link.setAttribute("href", encodedUri);
      link.setAttribute("download", "community_table.csv");
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
    }

    function openAdminModal() {
      document.getElementById('admin-modal-overlay').classList.remove('hidden');
    }

    function closeAdminModal() {
      document.getElementById('admin-modal-overlay').classList.add('hidden');
    }

    function verifyAdminPass() {
      const input = document.getElementById('admin-pass-input').value;
      if (input === accessConfig.adminPassword) {
        document.getElementById('admin-settings-fields').classList.remove('hidden');
        document.getElementById('admin-verify-btn').classList.add('hidden');
        document.getElementById('admin-save-btn').classList.remove('hidden');
        document.getElementById('admin-org-name').value = accessConfig.orgName || '';
        document.getElementById('admin-org-tagline').value = accessConfig.orgTagline || '';
        document.getElementById('admin-editor-pass').value = accessConfig.editorPassword || '';
        document.getElementById('admin-admin-pass').value = accessConfig.adminPassword || '';
      } else {
        alert('סיסמת מנהל שגויה');
      }
    }

    function saveAdminSettings() {
      accessConfig.orgName = document.getElementById('admin-org-name').value;
      accessConfig.orgTagline = document.getElementById('admin-org-tagline').value;
      accessConfig.editorPassword = document.getElementById('admin-editor-pass').value;
      accessConfig.adminPassword = document.getElementById('admin-admin-pass').value;
      saveAll();
      renderAll();
      closeAdminModal();
      alert('הגדרות המנהל נשמרו בהצלחה');
    }

    function escapeHtml(str) {
      const div = document.createElement('div');
      div.innerText = str || '';
      return div.innerHTML;
    }

    window.onload = function() {
      renderAll();
    };
  </script>
</body>
</html>
