<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Descargador de Videos Directos</title>
  <style>
    :root {
      --bg: #f0f2f5;
      --surface: #ffffff;
      --border: #d0d7de;
      --text: #1f2328;
      --muted: #656d76;
      --accent: #0969da;
      --accent-hover: #0550ae;
      --danger: #cf222e;
      --danger-hover: #a40e26;
      --success: #1a7f37;
    }

    * {
      box-sizing: border-box;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      margin: 0;
      padding: 24px 16px;
      background: var(--bg);
      color: var(--text);
      display: flex;
      justify-content: center;
      align-items: flex-start;
      min-height: 100vh;
    }

    .window {
      width: 100%;
      max-width: 700px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
      overflow: hidden;
    }

    .titlebar {
      background: #f6f8fa;
      border-bottom: 1px solid var(--border);
      padding: 12px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .titlebar h1 {
      margin: 0;
      font-size: 15px;
      font-weight: 600;
    }

    .badge {
      font-size: 11px;
      color: var(--muted);
      background: #eaeef2;
      padding: 3px 8px;
      border-radius: 999px;
    }

    .content {
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .row {
      display: flex;
      gap: 8px;
      align-items: center;
    }

    label {
      font-size: 13px;
      font-weight: 600;
      color: var(--text);
    }

    input[type="url"],
    input[type="text"] {
      flex: 1;
      padding: 8px 10px;
      border: 1px solid var(--border);
      border-radius: 6px;
      font-size: 13px;
      outline: none;
    }

    input:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 2px rgba(9, 105, 218, 0.15);
    }

    button {
      padding: 8px 14px;
      font-size: 13px;
      font-weight: 500;
      border-radius: 6px;
      border: 1px solid var(--border);
      background: #f6f8fa;
      color: var(--text);
      cursor: pointer;
      white-space: nowrap;
      transition: background 0.15s ease;
    }

    button:hover:not(:disabled) {
      background: #eaeef2;
    }

    button.primary {
      background: var(--accent);
      border-color: var(--accent);
      color: #ffffff;
    }

    button.primary:hover:not(:disabled) {
      background: var(--accent-hover);
    }

    button.danger {
      background: var(--danger);
      border-color: var(--danger);
      color: #ffffff;
    }

    button.danger:hover:not(:disabled) {
      background: var(--danger-hover);
    }

    button:disabled {
      opacity: 0.5;
      cursor: not-allowed;
    }

    .examples {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      align-items: center;
      font-size: 12px;
      color: var(--muted);
    }

    .chip {
      font-size: 11px;
      padding: 4px 8px;
      border-radius: 999px;
      background: #ddf4ff;
      color: var(--accent);
      border: 1px solid #b6e3ff;
    }

    .chip:hover {
      background: #b6e3ff;
    }

    .listbox {
      border: 1px solid var(--border);
      border-radius: 6px;
      background: #fafbfc;
      min-height: 110px;
      max-height: 200px;
      overflow-y: auto;
      padding: 4px;
    }

    .list-item {
      padding: 8px 10px;
      border-radius: 4px;
      font-size: 12.5px;
      word-break: break-all;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .list-item:hover {
      background: #eaeef2;
    }

    .list-item.selected {
      background: #ddf4ff;
      color: var(--accent);
      font-weight: 500;
    }

    .empty-msg {
      color: var(--muted);
      font-size: 12.5px;
      padding: 20px 10px;
      text-align: center;
    }

    .progress-wrap {
      width: 100%;
      height: 12px;
      background: #eaeef2;
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-bar {
      height: 100%;
      width: 0%;
      background: var(--accent);
      transition: width 0.15s ease;
    }

    .status {
      font-size: 12.5px;
      color: var(--muted);
      min-height: 18px;
    }

    .status.ok { color: var(--success); }
    .status.err { color: var(--danger); }

    .actions {
      display: flex;
      justify-content: flex-end;
      gap: 8px;
    }

    .fallback-box {
      display: none;
      padding: 10px 12px;
      border-radius: 6px;
      background: #fff8c5;
      border: 1px solid #d4a72c;
      font-size: 12.5px;
      line-height: 1.45;
    }

    .fallback-box a {
      color: var(--accent);
      font-weight: 600;
    }

    .note {
      font-size: 11.5px;
      color: var(--muted);
      border-top: 1px solid var(--border);
      padding-top: 10px;
      line-height: 1.45;
    }
  </style>
</head>
<body>
  <div class="window">
    <div class="titlebar">
      <h1>Descargador de Videos Directos</h1>
      <span class="badge">GitHub Pages</span>
    </div>

    <div class="content">
      <div>
        <label for="urlInput">URL del video o página web</label>
        <div class="row" style="margin-top: 6px;">
          <input
            type="url"
            id="urlInput"
            placeholder="https://ejemplo.com/video.mp4"
          />
          <button id="searchBtn">Analizar</button>
        </div>
      </div>

      <div class="examples">
        <span>Probar con un enlace directo:</span>
        <button type="button" class="chip" data-url="https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4">
          flower.mp4 (MDN)
        </button>
        <button type="button" class="chip" data-url="https://www.w3schools.com/html/mov_bbb.mp4">
          mov_bbb.mp4 (W3Schools)
        </button>
      </div>

      <div>
        <label for="filenameInput">Nombre del archivo (opcional)</label>
        <div class="row" style="margin-top: 6px;">
          <input
            type="text"
            id="filenameInput"
            placeholder="Se detecta automáticamente si lo dejas vacío"
          />
        </div>
      </div>

      <div>
        <label>Videos detectados</label>
        <div class="listbox" id="listbox" style="margin-top: 6px;">
          <div class="empty-msg">Ingresa una URL y presiona "Analizar".</div>
        </div>
      </div>

      <div>
        <div class="progress-wrap">
          <div class="progress-bar" id="progressBar"></div>
        </div>
        <div class="status" id="statusText" style="margin-top: 6px;">
          Listo.
        </div>
      </div>

      <div class="fallback-box" id="fallbackBox">
        El navegador bloqueó la descarga directa por política <strong>CORS</strong> de ese servidor.
        Puedes intentar abrirlo y guardarlo manualmente (clic derecho &rarr; Guardar video como...):
        <div style="margin-top: 6px;">
          <a id="fallbackLink" href="#" target="_blank" rel="noopener noreferrer">Abrir enlace del video</a>
        </div>
      </div>

      <div class="actions">
        <button id="cancelBtn" class="danger" disabled>Cancelar</button>
        <button id="downloadBtn" class="primary" disabled>Descargar seleccionado</button>
      </div>

      <div class="note">
        <strong>Nota:</strong> Esta versión web funciona con enlaces directos a archivos
        (<code>.mp4</code>, <code>.webm</code>, <code>.mov</code>, <code>.ogv</code>) que permitan
        CORS. Para analizar el HTML de cualquier sitio web sin restricciones del navegador, usa el
        script <code>descargador_gui.py</code> en Python.
      </div>
    </div>
  </div>

  <script>
    const VIDEO_EXTS = [".mp4", ".webm", ".ogv", ".mov", ".m4v", ".avi", ".mkv"];

    const urlInput = document.getElementById("urlInput");
    const filenameInput = document.getElementById("filenameInput");
    const searchBtn = document.getElementById("searchBtn");
    const downloadBtn = document.getElementById("downloadBtn");
    const cancelBtn = document.getElementById("cancelBtn");
    const listbox = document.getElementById("listbox");
    const progressBar = document.getElementById("progressBar");
    const statusText = document.getElementById("statusText");
    const fallbackBox = document.getElementById("fallbackBox");
    const fallbackLink = document.getElementById("fallbackLink");

    let detectedUrls = [];
    let selectedUrl = null;
    let controller = null;

    function setStatus(text, type = "") {
      statusText.textContent = text;
      statusText.className = "status " + type;
    }

    function hasVideoExt(urlStr) {
      try {
        const pathname = new URL(urlStr).pathname.toLowerCase();
        return VIDEO_EXTS.some((ext) => pathname.endsWith(ext));
      } catch {
        return false;
      }
    }

    function getFilename(urlStr) {
      const custom = filenameInput.value.trim();
      if (custom) return custom.includes(".") ? custom : custom + ".mp4";
      try {
        const base = new URL(urlStr).pathname.split("/").pop();
        return decodeURIComponent(base) || "video.mp4";
      } catch {
        return "video.mp4";
      }
    }

    function renderList(urls) {
      detectedUrls = urls;
      selectedUrl = urls.length > 0 ? urls[0] : null;
      listbox.innerHTML = "";

      if (urls.length === 0) {
        listbox.innerHTML = '<div class="empty-msg">No se encontraron enlaces directos a videos.</div>';
        downloadBtn.disabled = true;
        return;
      }

      urls.forEach((u, index) => {
        const item = document.createElement("div");
        item.className = "list-item" + (index === 0 ? " selected" : "");
        item.textContent = u;
        item.addEventListener("click", () => {
          document.querySelectorAll(".list-item").forEach((el) => el.classList.remove("selected"));
          item.classList.add("selected");
          selectedUrl = u;
        });
        listbox.appendChild(item);
      });

      downloadBtn.disabled = false;
    }

    async function analyzeUrl() {
      let rawUrl = urlInput.value.trim();
      fallbackBox.style.display = "none";
      progressBar.style.width = "0%";

      if (!rawUrl) {
        setStatus("Ingresa una URL válida.", "err");
        return;
      }

      if (!/^https?:\/\//i.test(rawUrl)) {
        rawUrl = "https://" + rawUrl;
        urlInput.value = rawUrl;
      }

      // Si ya es un enlace directo de video, lo agregamos de inmediato
      if (hasVideoExt(rawUrl)) {
        renderList([rawUrl]);
        setStatus("Enlace de video directo detectado. Listo para descargar.", "ok");
        return;
      }

      setStatus("Intentando leer el HTML de la página...");
      searchBtn.disabled = true;

      try {
        const res = await fetch(rawUrl);
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const contentType = res.headers.get("content-type") || "";

        if (contentType.startsWith("video/")) {
          renderList([rawUrl]);
          setStatus("Archivo de video detectado.", "ok");
          return;
        }

        const html = await res.text();
        const doc = new DOMParser().parseFromString(html, "text/html");
        const found = new Set();

        const add = (src) => {
          if (!src) return;
          try {
            const abs = new URL(src, rawUrl).href;
            if (/^https?:\/\//i.test(abs)) found.add(abs);
          } catch {}
        };

        doc.querySelectorAll("video").forEach((v) => {
          add(v.getAttribute("src"));
          v.querySelectorAll("source").forEach((s) => add(s.getAttribute("src")));
        });

        doc.querySelectorAll("a[href]").forEach((a) => {
          const href = a.getAttribute("href");
          try {
            const abs = new URL(href, rawUrl).href;
            if (hasVideoExt(abs)) add(abs);
          } catch {}
        });

        doc.querySelectorAll('meta[property^="og:video"]').forEach((m) => {
          add(m.getAttribute("content"));
        });

        const list = Array.from(found);
        renderList(list);
        if (list.length > 0) {
          setStatus(`Se encontraron ${list.length} video(s).`, "ok");
        } else {
          setStatus("No se encontraron videos directos en el HTML.");
        }
      } catch {
        // Si el sitio bloquea CORS, aún permitimos intentar abrir o descargar la URL ingresada
        renderList([rawUrl]);
        fallbackLink.href = rawUrl;
        fallbackBox.style.display = "block";
        setStatus("El servidor bloqueó la lectura automática (CORS).", "err");
      } finally {
        searchBtn.disabled = false;
      }
    }

    async function downloadSelected() {
      if (!selectedUrl) return;

      fallbackBox.style.display = "none";
      progressBar.style.width = "0%";
      controller = new AbortController();

      downloadBtn.disabled = true;
      searchBtn.disabled = true;
      cancelBtn.disabled = false;
      setStatus("Conectando...");

      try {
        const response = await fetch(selectedUrl, { signal: controller.signal });
        if (!response.ok) throw new Error(`HTTP ${response.status}`);

        const total = parseInt(response.headers.get("content-length") || "0", 10);
        const reader = response.body.getReader();
        const chunks = [];
        let received = 0;

        while (true) {
          const { done, value } = await reader.read();
          if (done) break;
          chunks.push(value);
          received += value.length;

          const mbDone = (received / (1024 * 1024)).toFixed(2);
          if (total > 0) {
            const pct = Math.min((received / total) * 100, 100);
            const mbTotal = (total / (1024 * 1024)).toFixed(2);
            progressBar.style.width = `${pct.toFixed(1)}%`;
            setStatus(`Descargando: ${pct.toFixed(1)}% (${mbDone} / ${mbTotal} MB)`);
          } else {
            progressBar.style.width = "50%";
            setStatus(`Descargando: ${mbDone} MB...`);
          }
        }

        const blob = new Blob(chunks, {
          type: response.headers.get("content-type") || "video/mp4",
        });
        const blobUrl = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = blobUrl;
        a.download = getFilename(selectedUrl);
        document.body.appendChild(a);
        a.click();
        a.remove();
        setTimeout(() => URL.revokeObjectURL(blobUrl), 5000);

        progressBar.style.width = "100%";
        setStatus(`Descarga completada: ${a.download}`, "ok");
      } catch (err) {
        if (err.name === "AbortError") {
          progressBar.style.width = "0%";
          setStatus("Descarga cancelada.");
        } else {
          fallbackLink.href = selectedUrl;
          fallbackBox.style.display = "block";
          setStatus("No se pudo descargar desde el navegador (posible bloqueo CORS).", "err");
        }
      } finally {
        controller = null;
        downloadBtn.disabled = detectedUrls.length === 0;
        searchBtn.disabled = false;
        cancelBtn.disabled = true;
      }
    }

    searchBtn.addEventListener("click", analyzeUrl);
    urlInput.addEventListener("keydown", (e) => {
      if (e.key === "Enter") analyzeUrl();
    });
    downloadBtn.addEventListener("click", downloadSelected);
    cancelBtn.addEventListener("click", () => {
      if (controller) controller.abort();
    });

    document.querySelectorAll(".chip").forEach((chip) => {
      chip.addEventListener("click", () => {
        urlInput.value = chip.dataset.url;
        analyzeUrl();
      });
    });
  </script>
</body>
</html>
