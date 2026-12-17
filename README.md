[index.html](https://github.com/user-attachments/files/36492769/index-portal.2.html)
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>RoK #1858 — Портал снаряжения и маршей</title>
  <style>
    :root {
      --bg: #0b1120;
      --card: #151f32;
      --card-alt: #1e293b;
      --border: #2e3d56;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --gold: #f59e0b;
      --gold-hover: #d97706;
      --blue: #3b82f6;
      --green: #10b981;
      --red: #ef4444;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
    }
    .container { max-width: 1100px; margin: 0 auto; padding: 16px; }
    header {
      display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center;
      gap: 12px; padding-bottom: 16px; border-bottom: 1px solid var(--border); margin-bottom: 20px;
    }
    .brand { display: flex; align-items: center; gap: 10px; }
    .brand h1 { font-size: 1.35rem; margin: 0; color: var(--gold); }
    .badge { background: rgba(245,158,11,0.18); color: var(--gold); padding: 3px 8px; border-radius: 6px; font-size: 0.78rem; font-weight: 700; }
    .nav-tabs { display: flex; gap: 8px; }
    .tab-btn {
      background: var(--card); border: 1px solid var(--border); color: var(--text);
      padding: 8px 14px; border-radius: 8px; cursor: pointer; font-weight: 600; font-size: 0.88rem;
    }
    .tab-btn.active { background: var(--gold); color: #000; border-color: var(--gold); }
    .card {
      background: var(--card); border: 1px solid var(--border); border-radius: 12px;
      padding: 18px; margin-bottom: 16px;
    }
    .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 12px; }
    .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 12px; }
    label { display: block; font-size: 0.82rem; font-weight: 600; color: var(--muted); margin-bottom: 5px; }
    input, select, textarea {
      width: 100%; padding: 9px 11px; border-radius: 7px; border: 1px solid var(--border);
      background: var(--bg); color: var(--text); font-size: 0.9rem; font-family: inherit;
    }
    input:focus, select:focus, textarea:focus { outline: none; border-color: var(--gold); }
    button {
      padding: 9px 16px; border-radius: 7px; border: none; font-weight: 600; font-size: 0.88rem;
      cursor: pointer; background: var(--gold); color: #000; transition: 0.15s;
    }
    button:hover { background: var(--gold-hover); }
    button:disabled { opacity: 0.5; cursor: not-allowed; }
    button.btn-blue { background: var(--blue); color: #fff; }
    button.btn-green { background: var(--green); color: #000; }
    button.btn-sec { background: transparent; border: 1px solid var(--border); color: var(--text); }
    button.btn-sec:hover { background: rgba(255,255,255,0.06); }
    .march-card {
      background: var(--card-alt); border: 1px solid var(--border); border-radius: 10px;
      padding: 16px; margin-bottom: 14px;
    }
    .march-header {
      display: flex; justify-content: space-between; align-items: center;
      margin-bottom: 12px; padding-bottom: 8px; border-bottom: 1px solid var(--border);
    }
    .march-title { font-weight: 700; color: var(--gold); font-size: 1rem; }
    .img-uploads { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 10px; margin: 12px 0; }
    .upload-box {
      border: 1px dashed var(--border); border-radius: 8px; padding: 10px; text-align: center;
      background: var(--bg); position: relative;
    }
    .upload-box img { max-width: 100%; max-height: 110px; border-radius: 6px; margin-top: 6px; display: block; margin-left: auto; margin-right: auto; }
    .status-toast {
      padding: 10px 14px; border-radius: 8px; margin-bottom: 14px; font-size: 0.88rem; display: none;
    }
    .toast-ok { background: rgba(16,185,129,0.2); border: 1px solid var(--green); color: var(--green); }
    .toast-err { background: rgba(239,68,68,0.2); border: 1px solid var(--red); color: var(--red); }
    .toast-info { background: rgba(59,130,246,0.2); border: 1px solid var(--blue); color: #93c5fd; }
    table { width: 100%; border-collapse: collapse; font-size: 0.86rem; }
    th, td { padding: 10px; border-bottom: 1px solid var(--border); text-align: left; vertical-align: top; }
    th { color: var(--muted); font-weight: 600; background: var(--card-alt); }
    .hidden { display: none !important; }
    .pill-tag { display: inline-block; padding: 2px 7px; border-radius: 4px; font-size: 0.78rem; background: rgba(59,130,246,0.2); color: #93c5fd; margin: 2px 0; }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <h1>⚔️ RoK #1858 — Портал Альянса</h1>
        <span class="badge">v5.0</span>
      </div>
      <div class="nav-tabs">
        <button class="tab-btn active" data-tab="formTab">Моя анкета</button>
        <button class="tab-btn" data-tab="rosterTab">База альянса</button>
        <button class="tab-btn" data-tab="settingsTab">Подключение GAS</button>
      </div>
    </header>

    <div id="toast" class="status-toast"></div>

    <!-- ВХОД ПО КОДУ АЛЬЯНСА -->
    <div id="authCard" class="card">
      <h3 style="margin-top:0;">Авторизация #1858</h3>
      <div class="grid-2" style="align-items: end;">
        <div>
          <label for="accessCodeInput">Код альянса или код офицера</label>
          <input type="password" id="accessCodeInput" placeholder="Введите код доступа (по умолчанию 1858)" />
        </div>
        <div>
          <button id="loginBtn">Войти в портал</button>
        </div>
      </div>
    </div>

    <!-- ОСНОВНОЙ КОНТЕНТ -->
    <div id="mainApp" class="hidden">
      <!-- ВКЛАДКА 1: АНКЕТА ИГРОКА -->
      <div id="formTab">
        <div class="card">
          <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:10px; margin-bottom:12px;">
            <h2 style="margin:0; font-size:1.1rem;">Профиль губернатора</h2>
            <button id="loadMyProfileBtn" class="btn-sec">Загрузить мои данные по ID</button>
          </div>
          <div class="grid-3">
            <div>
              <label for="govId">ID губернатора *</label>
              <input type="text" id="govId" placeholder="Например: 12345678" />
            </div>
            <div>
              <label for="govNick">Игровой ник *</label>
              <input type="text" id="govNick" placeholder="[1858] Имя" />
            </div>
            <div>
              <label for="govPower">Мощь (в миллионах) *</label>
              <input type="number" step="0.1" id="govPower" placeholder="65.5" />
            </div>
          </div>
        </div>

        <div id="marchesContainer"></div>

        <div class="card" style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:12px;">
          <span style="color:var(--muted); font-size:0.85rem;">После заполнения нажмите «Сохранить в облако», чтобы отправить анкету и скриншоты в таблицу.</span>
          <button id="savePlayerBtn" class="btn-green" style="font-size:1rem; padding:12px 24px;">💾 Сохранить анкету в облако</button>
        </div>
      </div>

      <!-- ВКЛАДКА 2: БАЗА АЛЬЯНСА -->
      <div id="rosterTab" class="hidden">
        <div class="card">
          <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:10px; margin-bottom:14px;">
            <div>
              <h2 style="margin:0; font-size:1.1rem;">Зарегистрированные игроки (<span id="playersCount">0</span>)</h2>
              <a id="sheetLink" href="#" target="_blank" style="color:var(--gold); font-size:0.82rem; display:none;">Открыть Google Таблицу ↗</a>
            </div>
            <div style="display:flex; gap:8px;">
              <input type="text" id="searchRoster" placeholder="Поиск по нику или ID..." style="width:220px;" />
              <button id="refreshDataBtn" class="btn-sec">Обновить</button>
            </div>
          </div>
          <div style="overflow-x:auto;">
            <table>
              <thead>
                <tr>
                  <th>ID / Ник</th>
                  <th>Мощь</th>
                  <th>Обновлено</th>
                  <th>Марши (Связка / Крит / Культ / Вооружения)</th>
                </tr>
              </thead>
              <tbody id="rosterBody"></tbody>
            </table>
          </div>
        </div>
      </div>

      <!-- ВКЛАДКА 3: НАСТРОЙКИ ПОДКЛЮЧЕНИЯ -->
      <div id="settingsTab" class="hidden">
        <div class="card">
          <h2 style="margin-top:0; font-size:1.1rem;">Настройка связи с Google Apps Script</h2>
          <label for="gasEndpoint">URL веб-приложения (/exec)</label>
          <input type="url" id="gasEndpoint" placeholder="https://script.google.com/macros/s/.../exec" />
          <div style="margin-top:12px; display:flex; gap:10px;">
            <button id="saveEndpointBtn">Сохранить URL и подключиться</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    const DEFAULT_GAS_URL = ""; // Можно вписать ваш /exec URL сюда прямо в код перед загрузкой на GitHub
    const STORAGE_URL_KEY = "rok1858_gas_url";
    const STORAGE_AUTH_KEY = "rok1858_auth_role";

    let gasUrl = localStorage.getItem(STORAGE_URL_KEY) || DEFAULT_GAS_URL;
    let cachedData = { players: {}, authCodes: { alliance: "1858", officer: "admin1858" }, spreadsheetUrl: "" };
    let marchesState = Array.from({ length: 5 }, () => ({
      pair: "", troopType: "Кавалерия", critCount: 0, iconicTotal: 0,
      formation: "Клин", inscriptionTier: "Без редких надписей",
      inscriptionsNote: "", troopStatsSummary: "",
      pairImg: "", gearImg: "", armamentImg: ""
    }));

    const toastEl = document.getElementById("toast");
    function showToast(msg, type = "info") {
      toastEl.textContent = msg;
      toastEl.className = "status-toast " + (type === "ok" ? "toast-ok" : type === "err" ? "toast-err" : "toast-info");
      toastEl.style.display = "block";
      setTimeout(() => { toastEl.style.display = "none"; }, 6000);
    }

    document.getElementById("gasEndpoint").value = gasUrl;

    // Навигация
    document.querySelectorAll(".tab-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        ["formTab", "rosterTab", "settingsTab"].forEach(id => document.getElementById(id).classList.add("hidden"));
        document.getElementById(btn.dataset.tab).classList.remove("hidden");
      });
    });

    // Сжатие изображений на клиенте перед отправкой в GAS
    function compressImage(file, maxWidth = 1100, quality = 0.78) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = e => {
          const img = new Image();
          img.onload = () => {
            const canvas = document.createElement("canvas");
            let w = img.width, h = img.height;
            if (w > maxWidth) { h = Math.round(h * maxWidth / w); w = maxWidth; }
            canvas.width = w; canvas.height = h;
            canvas.getContext("2d").drawImage(img, 0, 0, w, h);
            resolve(canvas.toDataURL("image/jpeg", quality));
          };
          img.onerror = reject;
          img.src = e.target.result;
        };
        reader.onerror = reject;
        reader.readAsDataURL(file);
      });
    }

    // Рендер 5 карточек маршей
    function renderMarches() {
      const container = document.getElementById("marchesContainer");
      container.innerHTML = "";
      marchesState.forEach((m, idx) => {
        const card = document.createElement("div");
        card.className = "march-card";
        card.innerHTML = `
          <div class="march-header">
            <span class="march-title">Марш #${idx + 1}</span>
            <button type="button" class="btn-blue ai-btn" data-idx="${idx}">✨ Распознать скриншоты через ИИ</button>
          </div>
          <div class="img-uploads">
            ${["pairImg", "gearImg", "armamentImg"].map((field, fIdx) => {
              const labels = ["1. Скрин командиров", "2. Скрин снаряжения", "3. Скрин вооружений"];
              const imgHtml = m[field] ? `<img src="${m[field]}" alt="preview" />` : "";
              return `
                <div class="upload-box">
                  <label style="margin-bottom:4px;">${labels[fIdx]}</label>
                  <input type="file" accept="image/*" data-idx="${idx}" data-field="${field}" style="font-size:0.75rem; padding:4px;" />
                  ${imgHtml}
                </div>
              `;
            }).join("")}
          </div>
          <div class="grid-3">
            <div>
              <label>Связка командиров</label>
              <input type="text" data-idx="${idx}" data-key="pair" value="${m.pair}" placeholder="Невский + Жанна д'Арк" />
            </div>
            <div>
              <label>Тип войск</label>
              <select data-idx="${idx}" data-key="troopType">
                ${["Кавалерия", "Пехота", "Лучники", "Лидерство"].map(t => `<option value="${t}" ${m.troopType === t ? "selected" : ""}>${t}</option>`).join("")}
              </select>
            </div>
            <div>
              <label>Строй (Формация)</label>
              <select data-idx="${idx}" data-key="formation">
                ${["Клин", "Дельта", "Клещи", "Арка", "Пустотелый квадрат"].map(f => `<option value="${f}" ${m.formation === f ? "selected" : ""}>${f}</option>`).join("")}
              </select>
            </div>
          </div>
          <div class="grid-3" style="margin-top:10px;">
            <div>
              <label>Критов снаряжения (0-8)</label>
              <input type="number" min="0" max="8" data-idx="${idx}" data-key="critCount" value="${m.critCount}" />
            </div>
            <div>
              <label>Сумма уровней культа (0-40)</label>
              <input type="number" min="0" max="40" data-idx="${idx}" data-key="iconicTotal" value="${m.iconicTotal}" />
            </div>
            <div>
              <label>Уровень надписей</label>
              <select data-idx="${idx}" data-key="inscriptionTier">
                ${["Без редких надписей", "Обычные / 1 редкая", "2+ редких надписи", "Уникальная / 2+ редких (Посвящение)"].map(ins => `<option value="${ins}" ${m.inscriptionTier === ins ? "selected" : ""}>${ins}</option>`).join("")}
              </select>
            </div>
          </div>
          <div class="grid-2" style="margin-top:10px;">
            <div>
              <label>Посвящения и детали</label>
              <input type="text" data-idx="${idx}" data-key="inscriptionsNote" value="${m.inscriptionsNote}" placeholder="Названия посвящений, таланты..." />
            </div>
            <div>
              <label>Суммарные статы вооружений</label>
              <input type="text" data-idx="${idx}" data-key="troopStatsSummary" value="${m.troopStatsSummary}" placeholder="Атака +18%, Защита +12%..." />
            </div>
          </div>
        `;
        container.appendChild(card);
      });

      // Слушатели полей
      container.querySelectorAll("input[data-key], select[data-key]").forEach(el => {
        el.addEventListener("change", e => {
          const i = Number(e.target.dataset.idx);
          const k = e.target.dataset.key;
          marchesState[i][k] = e.target.type === "number" ? Number(e.target.value) : e.target.value;
        });
      });

      // Слушатели загрузки картинок
      container.querySelectorAll("input[type='file']").forEach(el => {
        el.addEventListener("change", async e => {
          const file = e.target.files[0];
          if (!file) return;
          const i = Number(e.target.dataset.idx);
          const field = e.target.dataset.field;
          showToast("Сжатие скриншота...", "info");
          marchesState[i][field] = await compressImage(file);
          renderMarches();
          showToast("Скриншот загружен и готов к анализу/сохранению", "ok");
        });
      });

      // Кнопки ИИ-анализа
      container.querySelectorAll(".ai-btn").forEach(btn => {
        btn.addEventListener("click", async e => {
          const i = Number(e.target.dataset.idx);
          const m = marchesState[i];
          const imgs = [m.pairImg, m.gearImg, m.armamentImg].filter(x => x && x.startsWith("data:image"));
          if (!imgs.length) {
            showToast("Сначала загрузите хотя бы один новый скриншот для Марша #" + (i + 1), "err");
            return;
          }
          if (!gasUrl) {
            showToast("Укажите URL Google Apps Script во вкладке «Подключение GAS»", "err");
            return;
          }
          btn.disabled = true;
          btn.textContent = "⏳ Gemini анализирует...";
          try {
            const res = await fetch(gasUrl, {
              method: "POST",
              headers: { "Content-Type": "text/plain;charset=utf-8" },
              body: JSON.stringify({ action: "analyzeImages", images: imgs })
            });
            const json = await res.json();
            if (json.status === "ok" && json.data) {
              Object.assign(marchesState[i], json.data);
              renderMarches();
              showToast("Марш #" + (i + 1) + " успешно распознан!", "ok");
            } else {
              showToast("Ошибка ИИ: " + (json.message || "неизвестная ошибка"), "err");
            }
          } catch (err) {
            showToast("Сетевая ошибка при вызове Gemini: " + err.message, "err");
          } finally {
            btn.disabled = false;
            btn.textContent = "✨ Распознать скриншоты через ИИ";
          }
        });
      });
    }

    async function fetchServerData() {
      if (!gasUrl) {
        showToast("Укажите URL веб-приложения во вкладке «Подключение GAS»", "info");
        return;
      }
      try {
        const res = await fetch(gasUrl + "?action=getData");
        const json = await res.json();
        if (json.status === "ok") {
          cachedData = json;
          renderRoster();
          if (json.spreadsheetUrl) {
            const link = document.getElementById("sheetLink");
            link.href = json.spreadsheetUrl;
            link.style.display = "inline-block";
          }
        }
      } catch (err) {
        showToast("Не удалось загрузить базу из GAS: " + err.message, "err");
      }
    }

    function renderRoster() {
      const tbody = document.getElementById("rosterBody");
      const query = document.getElementById("searchRoster").value.trim().toLowerCase();
      const list = Object.values(cachedData.players || {}).filter(p =>
        !query || String(p.id).includes(query) || (p.nick || "").toLowerCase().includes(query)
      );
      document.getElementById("playersCount").textContent = list.length;
      tbody.innerHTML = list.map(p => {
        const marchesHtml = (p.marches || []).filter(m => m && m.pair).map((m, idx) =>
          `<div class="pill-tag"><b>М${idx + 1}:</b> ${m.pair} (${m.troopType}) • Крит:${m.critCount} Культ:${m.iconicTotal} • ${m.formation}</div>`
        ).join("<br/>") || "<span style='color:var(--muted)'>Нет маршей</span>";
        return `
          <tr>
            <td><b>${p.nick || "Без ника"}</b><br/><span style="color:var(--muted);font-size:0.8rem;">ID: ${p.id}</span></td>
            <td><b>${p.power || 0}M</b></td>
            <td style="font-size:0.8rem;color:var(--muted);">${p.updatedAt || "—"}</td>
            <td>${marchesHtml}</td>
          </tr>
        `;
      }).join("");
    }

    // Авторизация
    document.getElementById("loginBtn").addEventListener("click", async () => {
      const code = document.getElementById("accessCodeInput").value.trim();
      if (gasUrl) await fetchServerData();
      const validCodes = [cachedData.authCodes.alliance, cachedData.authCodes.officer, "1858", "admin1858"];
      if (validCodes.includes(code)) {
        localStorage.setItem(STORAGE_AUTH_KEY, code);
        document.getElementById("authCard").classList.add("hidden");
        document.getElementById("mainApp").classList.remove("hidden");
        renderMarches();
        if (!gasUrl) {
          document.querySelector('[data-tab="settingsTab"]').click();
        }
      } else {
        showToast("Неверный код доступа альянса #1858", "err");
      }
    });

    if (localStorage.getItem(STORAGE_AUTH_KEY)) {
      document.getElementById("authCard").classList.add("hidden");
      document.getElementById("mainApp").classList.remove("hidden");
      renderMarches();
      fetchServerData();
    }

    document.getElementById("saveEndpointBtn").addEventListener("click", () => {
      gasUrl = document.getElementById("gasEndpoint").value.trim();
      localStorage.setItem(STORAGE_URL_KEY, gasUrl);
      showToast("URL сохранен. Загружаем данные...", "ok");
      fetchServerData();
    });

    document.getElementById("loadMyProfileBtn").addEventListener("click", () => {
      const id = document.getElementById("govId").value.trim();
      const existing = cachedData.players && cachedData.players[id];
      if (!existing) {
        showToast("Игрок с ID " + id + " не найден в базе", "err");
        return;
      }
      document.getElementById("govNick").value = existing.nick || "";
      document.getElementById("govPower").value = existing.power || "";
      if (Array.isArray(existing.marches) && existing.marches.length === 5) {
        marchesState = existing.marches;
        renderMarches();
      }
      showToast("Данные игрока " + existing.nick + " загружены!", "ok");
    });

    document.getElementById("savePlayerBtn").addEventListener("click", async () => {
      const id = document.getElementById("govId").value.trim();
      const nick = document.getElementById("govNick").value.trim();
      const power = document.getElementById("govPower").value.trim();
      if (!id || !nick) {
        showToast("Заполните ID губернатора и игровой ник", "err");
        return;
      }
      if (!gasUrl) {
        showToast("Не настроен URL Google Apps Script во вкладке «Подключение GAS»", "err");
        return;
      }
      const btn = document.getElementById("savePlayerBtn");
      btn.disabled = true;
      btn.textContent = "⏳ Сохранение на Диск и в Таблицу...";
      try {
        const playerObj = {
          id, nick, power: Number(power) || 0,
          updatedAt: new Date().toLocaleString("ru-RU"),
          marches: marchesState
        };
        const res = await fetch(gasUrl, {
          method: "POST",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify({ action: "savePlayer", player: playerObj })
        });
        const json = await res.json();
        if (json.status === "ok") {
          marchesState = json.player.marches;
          cachedData.players[id] = json.player;
          renderMarches();
          renderRoster();
          showToast("Анкета и скриншоты успешно сохранены в облако!", "ok");
        } else {
          showToast("Ошибка сохранения: " + json.message, "err");
        }
      } catch (err) {
        showToast("Ошибка сети: " + err.message, "err");
      } finally {
        btn.disabled = false;
        btn.textContent = "💾 Сохранить анкету в облако";
      }
    });

    document.getElementById("refreshDataBtn").addEventListener("click", fetchServerData);
    document.getElementById("searchRoster").addEventListener("input", renderRoster);
  </script>
</body>
</html>
