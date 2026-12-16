# Golu-
All videos uploaded 
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#0f172a" />
  <title>Creator Studio Cloud — Script, Photo & Video Hub</title>
  <style>
    :root {
      --bg: #0b1120;
      --card: #111827;
      --card-2: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --accent-2: #22c55e;
      --border: #334155;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
    }
    header {
      background: linear-gradient(135deg, #0f172a, #1e293b);
      border-bottom: 1px solid var(--border);
      padding: 16px;
      position: sticky;
      top: 0;
      z-index: 10;
    }
    .wrap { max-width: 980px; margin: 0 auto; padding: 16px; }
    h1 { margin: 0; font-size: 1.25rem; }
    .sub { color: var(--muted); font-size: 0.88rem; margin-top: 4px; }
    .grid { display: grid; grid-template-columns: 1fr; gap: 16px; }
    @media (min-width: 768px) {
      .grid-2 { grid-template-columns: 1.2fr 0.8fr; }
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px;
    }
    label { display: block; font-size: 0.9rem; color: var(--muted); margin: 10px 0 6px; }
    input, select, textarea {
      width: 100%;
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 10px 12px;
      font-size: 0.95rem;
    }
    textarea { min-height: 150px; resize: vertical; }
    .row { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 12px; align-items: center; }
    button {
      background: var(--accent);
      color: #06121e;
      border: none;
      border-radius: 10px;
      padding: 10px 14px;
      font-weight: 700;
      cursor: pointer;
    }
    button.secondary {
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--border);
    }
    button.success {
      background: var(--accent-2);
      color: #052e16;
    }
    .stats {
      display: flex;
      gap: 14px;
      flex-wrap: wrap;
      font-size: 0.85rem;
      color: var(--muted);
      margin-top: 8px;
    }
    .item {
      background: var(--card-2);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
      margin-top: 10px;
    }
    .item-title { font-weight: 700; font-size: 1rem; }
    .meta { font-size: 0.8rem; color: var(--accent); margin: 4px 0; }
    .preview-img {
      max-width: 100%;
      max-height: 220px;
      border-radius: 10px;
      margin-top: 10px;
      display: none;
      border: 1px solid var(--border);
    }
    .check-row {
      display: flex;
      align-items: center;
      gap: 8px;
      margin: 8px 0;
      font-size: 0.9rem;
    }
    .check-row input { width: auto; }
    .notice {
      font-size: 0.82rem;
      color: var(--muted);
      background: rgba(56, 189, 248, 0.08);
      border: 1px solid rgba(56, 189, 248, 0.25);
      padding: 10px 12px;
      border-radius: 10px;
      margin-top: 12px;
    }
  </style>
</head>
<body>
  <header>
    <div class="wrap">
      <h1>Creator Studio Cloud</h1>
      <div class="sub">स्क्रिप्ट, कैरेक्टर सीन नोट्स, फ़ोटो प्रीव्यू और वीडियो चेकलिस्ट — बिना कॉपीराइट झंझट</div>
    </div>
  </header>

  <main class="wrap grid grid-2">
    <section class="card">
      <h2 style="margin:0 0 8px; font-size:1.1rem;">1. नई स्क्रिप्ट व कैरेक्टर सीन बनाएं</h2>

      <label for="projectTitle">प्रोजेक्ट / वीडियो शीर्षक</label>
      <input id="projectTitle" type="text" placeholder="उदा. Sheru Bhai — Day 1 या Emotional Scene" />

      <label for="category">श्रेणी (Category)</label>
      <select id="category">
        <option value="Game Character Script">Game Character Script</option>
        <option value="Emotional / Short Story">Emotional / Short Story</option>
        <option value="YouTube / Shorts Voiceover">YouTube / Shorts Voiceover</option>
        <option value="Thumbnail & Visual Concept">Thumbnail & Visual Concept</option>
      </select>

      <label for="scriptText">स्क्रिप्ट / डायलॉग / सीन नोट्स</label>
      <textarea id="scriptText" placeholder="यहाँ अपनी मौलिक स्क्रिप्ट, डायलॉग या कैरेक्टर एक्शन लिखें..."></textarea>

      <div class="stats">
        <span id="wordCount">शब्द: 0</span>
        <span id="estTime">अनुमानित समय: ~0 सेकंड</span>
      </div>

      <label for="photoInput">संदर्भ फ़ोटो प्रीव्यू (केवल लोकल ब्राउज़र में)</label>
      <input id="photoInput" type="file" accept="image/*" />
      <img id="photoPreview" class="preview-img" alt="Selected photo preview" />

      <div class="row">
        <button id="saveBtn" type="button">सेव करें</button>
        <button id="exportJsonBtn" type="button" class="secondary">बैकअप डाउनलोड (.json)</button>
        <button id="importTriggerBtn" type="button" class="secondary">बैकअप अपलोड</button>
        <input id="importFileInput" type="file" accept=".json,application/json" style="display:none;" />
      </div>

      <div class="notice">
        <strong>नोट:</strong> यह वेब ऐप पूरी तरह आपके अपने मौलिक विचारों/स्क्रिप्ट के लिए है। किसी भी तीसरे पक्ष के कॉपीराइटेड कैरेक्टर, लोगो या क्लिप का उपयोग न करें।
      </div>
    </section>

    <aside class="card">
      <h2 style="margin:0 0 8px; font-size:1.1rem;">2. प्रकाशन व सुरक्षा चेकलिस्ट</h2>
      <div id="checklistBox"></div>

      <h3 style="margin:18px 0 6px; font-size:1rem;">फ़ोन में ऐप की तरह कैसे जोड़ें?</h3>
      <p style="margin:0; font-size:0.88rem; color:var(--muted);">
        इस फ़ाइल को किसी भी वेब होस्टिंग (जैसे GitHub Pages, Netlify या Vercel) पर होस्ट करके फ़ोन के ब्राउज़र में खोलें और मेन्यू से <strong>"Add to Home Screen"</strong> चुनें।
      </p>
    </aside>
  </main>

  <section class="wrap" style="padding-top:0;">
    <div class="card">
      <h2 style="margin:0 0 8px; font-size:1.1rem;">3. सेव की गई स्क्रिप्ट व आइडियाज़</h2>
      <div id="savedList"></div>
    </div>
  </section>

  <script>
    const STORAGE_KEY = "creator_studio_cloud_items_v1";
    const CHECK_KEY = "creator_studio_cloud_checks_v1";

    const checklistItems = [
      "स्क्रिप्ट और कहानी मेरी अपनी मौलिक (Original) है",
      "आवाज़ (Voiceover) या लिप-सिंक स्पष्ट और समय के अनुसार है",
      "एक ही टेम्पलेट या वाक्य बार-बार दोहराया नहीं गया है",
      "ज़रूरी होने पर AI / Altered कंटेंट डिस्क्लोज़र दिया गया है",
      "साफ़ सबटाइटल, म्यूज़िक बैलेंस और सही एक्सपोर्ट क्वालिटी जाँच ली है"
    ];

    const titleEl = document.getElementById("projectTitle");
    const catEl = document.getElementById("category");
    const scriptEl = document.getElementById("scriptText");
    const wordCountEl = document.getElementById("wordCount");
    const estTimeEl = document.getElementById("estTime");
    const photoInputEl = document.getElementById("photoInput");
    const photoPreviewEl = document.getElementById("photoPreview");
    const savedListEl = document.getElementById("savedList");
    const checklistBoxEl = document.getElementById("checklistBox");

    function updateCounters() {
      const words = scriptEl.value.trim() ? scriptEl.value.trim().split(/\s+/).length : 0;
      const seconds = Math.round((words / 130) * 60);
      wordCountEl.textContent = `शब्द: ${words}`;
      estTimeEl.textContent = `अनुमानित समय: ~${seconds} सेकंड`;
    }

    function getItems() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
      } catch {
        return [];
      }
    }

    function setItems(items) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(items));
    }

    function renderItems() {
      const items = getItems();
      if (!items.length) {
        savedListEl.innerHTML = `<p style="color:var(--muted); margin:6px 0 0;">अभी कोई आइटम सेव नहीं है। ऊपर स्क्रिप्ट लिखकर "सेव करें" दबाएँ।</p>`;
        return;
      }
      savedListEl.innerHTML = items.map((item, idx) => `
        <div class="item">
          <div class="item-title">${escapeHtml(item.title || "बिना शीर्षक")}</div>
          <div class="meta">${escapeHtml(item.category)} • ${escapeHtml(item.date)}</div>
          <div style="white-space:pre-wrap; font-size:0.92rem;">${escapeHtml(item.script)}</div>
          <div class="row">
            <button type="button" class="secondary" onclick="loadItem(${idx})">एडिट करें</button>
            <button type="button" class="secondary" onclick="deleteItem(${idx})">हटाएँ</button>
          </div>
        </div>
      `).join("");
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    window.loadItem = function(idx) {
      const items = getItems();
      const target = items[idx];
      if (!target) return;
      titleEl.value = target.title;
      catEl.value = target.category;
      scriptEl.value = target.script;
      updateCounters();
      window.scrollTo({ top: 0, behavior: "smooth" });
    };

    window.deleteItem = function(idx) {
      const items = getItems();
      items.splice(idx, 1);
      setItems(items);
      renderItems();
    };

    document.getElementById("saveBtn").addEventListener("click", () => {
      const scriptVal = scriptEl.value.trim();
      if (!scriptVal) {
        alert("कृपया पहले स्क्रिप्ट या नोट्स लिखें।");
        return;
      }
      const items = getItems();
      items.unshift({
        title: titleEl.value.trim() || "नया प्रोजेक्ट",
        category: catEl.value,
        script: scriptVal,
        date: new Date().toLocaleString("hi-IN")
      });
      setItems(items);
      renderItems();
      titleEl.value = "";
      scriptEl.value = "";
      updateCounters();
    });

    document.getElementById("exportJsonBtn").addEventListener("click", () => {
      const dataStr = JSON.stringify(getItems(), null, 2);
      const blob = new Blob([dataStr], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "creator-studio-backup.json";
      a.click();
      URL.revokeObjectURL(url);
    });

    const importFileInput = document.getElementById("importFileInput");
    document.getElementById("importTriggerBtn").addEventListener("click", () => importFileInput.click());
    importFileInput.addEventListener("change", (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(reader.result);
          if (Array.isArray(parsed)) {
            setItems(parsed);
            renderItems();
            alert("बैकअप सफलतापूर्वक लोड हो गया।");
          } else {
            alert("अमान्य JSON फ़ाइल।");
          }
        } catch {
          alert("फ़ाइल पढ़ने में समस्या आई।");
        }
      };
      reader.readAsText(file);
    });

    photoInputEl.addEventListener("change", (e) => {
      const file = e.target.files[0];
      if (!file) {
        photoPreviewEl.style.display = "none";
        return;
      }
      const reader = new FileReader();
      reader.onload = () => {
        photoPreviewEl.src = reader.result;
        photoPreviewEl.style.display = "block";
      };
      reader.readAsDataURL(file);
    });

    function renderChecklist() {
      let savedChecks = {};
      try {
        savedChecks = JSON.parse(localStorage.getItem(CHECK_KEY) || "{}");
      } catch {}

      checklistBoxEl.innerHTML = checklistItems.map((label, i) => `
        <label class="check-row">
          <input type="checkbox" data-idx="${i}" ${savedChecks[i] ? "checked" : ""} />
          <span>${escapeHtml(label)}</span>
        </label>
      `).join("");

      checklistBoxEl.querySelectorAll("input[type='checkbox']").forEach(cb => {
        cb.addEventListener("change", () => {
          savedChecks[cb.dataset.idx] = cb.checked;
          localStorage.setItem(CHECK_KEY, JSON.stringify(savedChecks));
        });
      });
    }

    scriptEl.addEventListener("input", updateCounters);
    updateCounters();
    renderItems();
    renderChecklist();
  </script>
</body>
</html>
