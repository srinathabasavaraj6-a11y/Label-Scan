<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Furnishka Label Scanner</title>
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f0f2f5;
      margin: 0;
      padding: 16px;
      display: flex;
      justify-content: center;
    }
    .scanner-card {
      width: 100%;
      max-width: 480px;
      background: #ffffff;
      border-radius: 14px;
      padding: 20px;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08);
      box-sizing: border-box;
    }
    h2 {
      margin: 0 0 18px 0;
      text-align: center;
      font-size: 24px;
      font-weight: 700;
      color: #111827;
    }
    .field-group {
      margin-bottom: 14px;
    }
    label {
      display: block;
      font-size: 15px;
      font-weight: 500;
      color: #1f2937;
      margin-bottom: 6px;
    }
    input[type="text"] {
      width: 100%;
      padding: 12px 14px;
      font-size: 15px;
      border: 1px solid #d1d5db;
      border-radius: 10px;
      box-sizing: border-box;
      outline: none;
    }
    input[type="text"]:focus {
      border-color: #1d70b8;
    }
    .camera-box {
      width: 100%;
      height: 240px;
      background: #222222;
      border-radius: 12px;
      overflow: hidden;
      margin: 14px 0 16px 0;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    video {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: none;
    }
    canvas {
      display: none;
    }
    .btn {
      width: 100%;
      padding: 13px;
      font-size: 16px;
      font-weight: 700;
      letter-spacing: 0.4px;
      color: #ffffff;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      margin-bottom: 10px;
      text-transform: uppercase;
    }
    .btn-start {
      background: #1d70b8;
    }
    .btn-start:hover {
      background: #155894;
    }
    .btn-stop {
      background: #c82333;
    }
    .btn-stop:hover {
      background: #a71d2a;
    }
    .btn:disabled {
      background: #9ca3af;
      cursor: not-allowed;
    }
    .status-box {
      width: 100%;
      background: #eef3f8;
      color: #1f2937;
      padding: 13px 14px;
      border-radius: 10px;
      font-size: 14px;
      line-height: 1.5;
      box-sizing: border-box;
      word-break: break-word;
    }
  </style>
</head>
<body>
  <div class="scanner-card">
    <h2>Furnishka Label Scanner</h2>

    <div class="field-group">
      <label for="staffName">Staff Name</label>
      <input type="text" id="staffName" placeholder="Enter staff name">
    </div>

    <div class="camera-box">
      <video id="video" playsinline autoplay muted></video>
      <canvas id="canvas"></canvas>
    </div>

    <button type="button" id="startBtn" class="btn btn-start">START SCANNING</button>
    <button type="button" id="stopBtn" class="btn btn-stop" disabled>STOP SCANNING</button>

    <div id="statusBox" class="status-box">Scanner is ready.</div>
  </div>

  <script>
    const SCRIPT_URL = "https://script.google.com/macros/s/AKfycbyI66UcRE5Zkg2si_BvO5IhhdLohQQsozfDQxNvziCRBDVZU4F115XzHezm_qxasns-TQ/exec";

    let stream = null;
    let isScanning = false;
    let isBusy = false;
    let scanTimer = null;
    let ocrWorker = null;

    const video = document.getElementById("video");
    const canvas = document.getElementById("canvas");
    const startBtn = document.getElementById("startBtn");
    const stopBtn = document.getElementById("stopBtn");
    const statusBox = document.getElementById("statusBox");

    function setStatus(htmlMsg, color = "#1f2937") {
      statusBox.innerHTML = htmlMsg;
      statusBox.style.color = color;
    }

    async function getWorker() {
      if (!ocrWorker) {
        ocrWorker = await Tesseract.createWorker("eng");
      }
      return ocrWorker;
    }

    // Fast scan sathi max width 960px ge resize madi canvas create maduvudu
    function createResizedFrame() {
      const maxDim = 960;
      let w = video.videoWidth;
      let h = video.videoHeight;
      if (w > maxDim || h > maxDim) {
        const scale = Math.min(maxDim / w, maxDim / h);
        w = Math.round(w * scale);
        h = Math.round(h * scale);
      }
      canvas.width = w;
      canvas.height = h;
      const ctx = canvas.getContext("2d");
      ctx.drawImage(video, 0, 0, w, h);
      return canvas;
    }

    function rotateCanvas(sourceCanvas, angle) {
      const out = document.createElement("canvas");
      const ctx = out.getContext("2d");

      if (angle === 90 || angle === 270) {
        out.width = sourceCanvas.height;
        out.height = sourceCanvas.width;
      } else {
        out.width = sourceCanvas.width;
        out.height = sourceCanvas.height;
      }

      ctx.translate(out.width / 2, out.height / 2);
      ctx.rotate((angle * Math.PI) / 180);
      ctx.drawImage(sourceCanvas, -sourceCanvas.width / 2, -sourceCanvas.height / 2);
      return out;
    }

    function scoreText(text) {
      let score = 0;
      if (/SHIPMENT[-\s]*\d+/i.test(text)) score += 6;
      if (/[A-Z]{2,6}\s*\/\s*SO\s*\/\s*\d+\s*\/\s*\d+/i.test(text)) score += 6;
      if (/CUSTOMER/i.test(text)) score += 3;
      if (/\b\d{2}[-/]\d{2}[-/]\d{4}\b/.test(text)) score += 3;
      if (/SKU/i.test(text) || /Description/i.test(text)) score += 3;
      return score;
    }

    function parseLabelText(text) {
      const shipmentMatch = text.match(/SHIPMENT[-\s]*\d+/i);
      const shipmentNo = shipmentMatch ? shipmentMatch[0].replace(/\s+/g, "").toUpperCase() : "";

      const orderMatch = text.match(/[A-Z]{2,6}\s*\/\s*SO\s*\/\s*\d+\s*\/\s*\d+/i);
      const orderId = orderMatch ? orderMatch[0].replace(/\s+/g, "").toUpperCase() : "";

      const dateMatch = text.match(/\b\d{2}[-/]\d{2}[-/]\d{4}\b/);
      const deliveryDate = dateMatch ? dateMatch[0] : "";

      let customer = "";
      const lines = text.split(/\r?\n/).map(l => l.trim()).filter(l => l.length > 0);
      for (let i = 0; i < lines.length; i++) {
        if (/CUSTOMER/i.test(lines[i])) {
          let sameLine = lines[i].replace(/.*CUSTOMER[:\s]*/i, "").replace(/DELIVERY.*/i, "").trim();
          if (sameLine && !/^\d{2}-\d{2}-\d{4}/.test(sameLine)) {
            customer = sameLine;
          } else if (lines[i + 1]) {
            customer = lines[i + 1].replace(/\d{2}-\d{2}-\d{4}.*/, "").trim();
          }
          break;
        }
      }

      const qtyMatch = text.match(/\b\d+\.\d+\b/);
      const qty = qtyMatch ? qtyMatch[0] : "";

      let sku = "";
      let description = "";
      const headerIdx = lines.findIndex(l => /SKU/i.test(l) || /Description/i.test(l));
      if (headerIdx !== -1) {
        let tableText = lines.slice(headerIdx + 1).join(" ");
        if (qty) tableText = tableText.replace(qty, " ");
        tableText = tableText.replace(/[|[\]{}_]+/g, " ").replace(/\s+/g, " ").trim();

        const skuTokenMatch = tableText.match(/\b[A-Za-z0-9]+(?:-[A-Za-z0-9]+)+\b/);
        if (skuTokenMatch) {
          sku = skuTokenMatch[0];
          description = tableText.replace(sku, "").trim();
        } else {
          const parts = tableText.split(" ");
          sku = parts[0] || "";
          description = parts.slice(1).join(" ");
        }
      }

      return {
        staffName: document.getElementById("staffName").value.trim(),
        shipmentNo,
        orderId,
        customer,
        deliveryDate,
        sku,
        description,
        qty
      };
    }

    async function saveDirectlyToSheet(payload) {
      setStatus(`Saving <b>${payload.orderId || payload.shipmentNo}</b>...`, "#1d70b8");

      const response = await fetch(SCRIPT_URL, {
        method: "POST",
        body: JSON.stringify(payload)
      });
      const result = await response.json();

      if (result.status === "success") {
        setStatus(
          `<b>Saved in Seconds!</b><br>` +
          `Shipment: ${payload.shipmentNo}<br>` +
          `Order ID: ${payload.orderId}<br>` +
          `Customer: ${payload.customer}<br>` +
          `Date: ${payload.deliveryDate}<br>` +
          `SKU: ${payload.sku}<br>` +
          `Desc: ${payload.description}<br>` +
          `Qty: ${payload.qty}`,
          "#15803d"
        );
      } else {
        setStatus("Sheet Error: " + result.message, "#c82333");
      }
    }

    async function captureAndScanFast() {
      if (!isScanning || isBusy || !video.videoWidth) return;
      isBusy = true;

      try {
        const worker = await getWorker();
        const baseFrame = createResizedFrame();
        const angles = [0, 90, 270, 180];

        let bestText = "";
        let bestScore = -1;

        for (const angle of angles) {
          if (!isScanning) break;
          setStatus(`Fast scanning (${angle}°)...`, "#1d70b8");

          const frame = angle === 0 ? baseFrame : rotateCanvas(baseFrame, angle);
          const { data } = await worker.recognize(frame);
          const text = data.text || "";
          const score = scoreText(text);

          if (score > bestScore) {
            bestScore = score;
            bestText = text;
          }

          // Shipment No + Order ID + 1 more field sigidre immediate stop & save
          if (score >= 12) break;
        }

        if (bestScore >= 6) {
          stopCamera();
          const parsed = parseLabelText(bestText);
          await saveDirectlyToSheet(parsed);
        } else if (isScanning) {
          setStatus("Hold label in view (any angle)...", "#1f2937");
          scanTimer = setTimeout(captureAndScanFast, 450);
        }
      } catch (err) {
        if (isScanning) {
          setStatus("Retrying scan...", "#c82333");
          scanTimer = setTimeout(captureAndScanFast, 600);
        }
      } finally {
        isBusy = false;
      }
    }

    async function startCamera() {
      try {
        stream = await navigator.mediaDevices.getUserMedia({
          video: {
            facingMode: { ideal: "environment" },
            width: { ideal: 1280 },
            height: { ideal: 720 }
          },
          audio: false
        });
        video.srcObject = stream;
        video.style.display = "block";
        isScanning = true;
        startBtn.disabled = true;
        stopBtn.disabled = false;
        setStatus("Starting fast scanner...", "#1d70b8");

        video.onloadedmetadata = () => {
          captureAndScanFast();
        };
      } catch (err) {
        setStatus("Camera error: " + err.message, "#c82333");
      }
    }

    function stopCamera() {
      isScanning = false;
      clearTimeout(scanTimer);
      if (stream) {
        stream.getTracks().forEach(track => track.stop());
        stream = null;
      }
      video.style.display = "none";
      startBtn.disabled = false;
      stopBtn.disabled = true;
    }

    startBtn.addEventListener("click", startCamera);
    stopBtn.addEventListener("click", () => {
      stopCamera();
      setStatus("Scanner is ready.", "#1f2937");
    });
  </script>
</body>
</html>
