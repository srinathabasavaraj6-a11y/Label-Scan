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
      font-size: 15px;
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
    let scanTimer = null;

    const video = document.getElementById("video");
    const canvas = document.getElementById("canvas");
    const startBtn = document.getElementById("startBtn");
    const stopBtn = document.getElementById("stopBtn");
    const statusBox = document.getElementById("statusBox");

    function setStatus(msg, color = "#1f2937") {
      statusBox.textContent = msg;
      statusBox.style.color = color;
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
      if (/SHIPMENT[-\s]*\d+/i.test(text)) score += 5;
      if (/[A-Z]{2,6}\s*\/\s*SO\s*\/\s*\d+\s*\/\s*\d+/i.test(text)) score += 5;
      if (/CUSTOMER/i.test(text)) score += 3;
      if (/\b\d{2}[-/]\d{2}[-/]\d{4}\b/.test(text)) score += 3;
      if (/SKU/i.test(text) || /Description/i.test(text)) score += 3;
      return score;
    }

    function parseLabelText(text) {
      const shipmentMatch = text.match(/SHIPMENT[-\s]*\d+/i);
      const orderMatch = text.match(/[A-Z]{2,6}\s*\/\s*SO\s*\/\s*\d+\s*\/\s*\d+/i);
      const dateMatch = text.match(/\b\d{2}[-/]\d{2}[-/]\d{4}\b/);
      const customerMatch = text.match(/CUSTOMER\s*[\r\n:]+\s*([A-Za-z][A-Za-z .'-]{1,40})/i);
      const qtyMatch = text.match(/\b\d+\.\d+\b/);

      let sku = "";
      let description = "";

      const lines = text.split(/\r?\n/).map(l => l.trim()).filter(l => l.length > 1);
      for (let i = 0; i < lines.length; i++) {
        if (/^SKU\b/i.test(lines[i]) && lines[i + 1]) {
          let block = lines.slice(i + 1, i + 5).join(" ");
          if (qtyMatch) block = block.replace(qtyMatch[0], "").trim();
          const tokens = block.split(/\s+/).filter(Boolean);
          if (tokens.length > 0) {
            sku = tokens[0];
            description = tokens.slice(1).join(" ");
          }
          break;
        }
      }

      return {
        staffName: document.getElementById("staffName").value.trim(),
        shipmentNo: shipmentMatch ? shipmentMatch[0].replace(/\s+/g, "").toUpperCase() : "",
        orderId: orderMatch ? orderMatch[0].replace(/\s+/g, "").toUpperCase() : "",
        customer: customerMatch ? customerMatch[1].trim() : "",
        deliveryDate: dateMatch ? dateMatch[0] : "",
        sku: sku,
        description: description,
        qty: qtyMatch ? qtyMatch[0] : ""
      };
    }

    async function saveDirectlyToSheet(payload) {
      setStatus(`Saving ${payload.orderId || payload.shipmentNo} to Google Sheet...`, "#1d70b8");

      const response = await fetch(SCRIPT_URL, {
        method: "POST",
        body: JSON.stringify(payload)
      });
      const result = await response.json();

      if (result.status === "success") {
        setStatus(`Saved: ${payload.orderId || payload.shipmentNo} (${payload.sku || "No SKU"})`, "#15803d");
      } else {
        setStatus("Sheet Error: " + result.message, "#c82333");
      }
    }

    async function captureAndScanMultiAngle() {
      if (!isScanning || !video.videoWidth) return;

      canvas.width = video.videoWidth;
      canvas.height = video.videoHeight;
      const ctx = canvas.getContext("2d");
      ctx.drawImage(video, 0, 0, canvas.width, canvas.height);

      const angles = [0, 90, 180, 270];
      let bestText = "";
      let bestScore = -1;
      let bestAngle = 0;

      for (const angle of angles) {
        if (!isScanning) return;
        setStatus(`Scanning ${angle}°...`, "#1d70b8");

        const rotated = rotateCanvas(canvas, angle);
        const res = await Tesseract.recognize(rotated, "eng");
        const text = res.data.text || "";
        const score = scoreText(text);

        if (score > bestScore) {
          bestScore = score;
          bestText = text;
          bestAngle = angle;
        }

        if (score >= 10) break;
      }

      if (bestScore >= 5) {
        stopCamera();
        const data = parseLabelText(bestText);
        try {
          await saveDirectlyToSheet(data);
        } catch (err) {
          setStatus("Save failed: " + err.message, "#c82333");
        }
      } else if (isScanning) {
        setStatus("Hold label steady in any angle...", "#1f2937");
        scanTimer = setTimeout(captureAndScanMultiAngle, 1200);
      }
    }

    async function startCamera() {
      try {
        stream = await navigator.mediaDevices.getUserMedia({
          video: { facingMode: { ideal: "environment" } },
          audio: false
        });
        video.srcObject = stream;
        video.style.display = "block";
        isScanning = true;
        startBtn.disabled = true;
        stopBtn.disabled = false;
        setStatus("Camera started. Point at label...", "#1d70b8");

        video.onloadedmetadata = () => {
          captureAndScanMultiAngle();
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
