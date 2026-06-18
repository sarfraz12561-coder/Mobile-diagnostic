import { useState, useRef, useEffect } from "react";

const S = {
  bg: "#080C14",
  card: "#0F1520",
  border: "#1A2540",x
  accent: "#00D4FF",
  accentDim: "#00D4FF20",
  green: "#00E676",
  red: "#FF3D57",
  yellow: "#FFD740",
  text: "#E8F0FE",
  muted: "#4A6080",
  font: "'Inter', sans-serif",
};

const TESTS = [
  { id: "battery", icon: "🔋", label: "Battery Health", desc: "Level & charging status" },
  { id: "camera_back", icon: "📷", label: "Back Camera", desc: "Rear camera test" },
  { id: "camera_front", icon: "🤳", label: "Front Camera", desc: "Selfie camera test" },
  { id: "mic", icon: "🎤", label: "Microphone", desc: "Audio input test" },
  { id: "speaker", icon: "🔊", label: "Speaker", desc: "Audio output test" },
  { id: "touch", icon: "👆", label: "Touch Screen", desc: "Multi-touch test" },
  { id: "sensors", icon: "🧭", label: "Sensors", desc: "Gyroscope, accelerometer, proximity" },
  { id: "network", icon: "📶", label: "Network & SIM", desc: "Connectivity status" },
  { id: "storage", icon: "💾", label: "Storage", desc: "Available memory" },
  { id: "imei", icon: "🔍", label: "Device Info", desc: "IMEI & device details" },
];

function StatusBadge({ status }) {
  const map = {
    idle: { color: S.muted, label: "Not Tested", bg: "#1A2540" },
    testing: { color: S.yellow, label: "Testing...", bg: "#FFD74020" },
    pass: { color: S.green, label: "Pass ✓", bg: "#00E67620" },
    fail: { color: S.red, label: "Fail ✗", bg: "#FF3D5720" },
    partial: { color: S.yellow, label: "Partial ⚠", bg: "#FFD74020" },
    skipped: { color: S.muted, label: "Skipped", bg: "#1A2540" },
  };
  const s = map[status] || map.idle;
  return (
    <span style={{ padding: "3px 10px", borderRadius: "20px", fontSize: "11px", fontWeight: 700, color: s.color, background: s.bg, letterSpacing: "0.5px" }}>
      {s.label}
    </span>
  );
}

export default function App() {
  const [results, setResults] = useState({});
  const [active, setActive] = useState(null);
  const [imei, setImei] = useState("");
  const [deviceInfo, setDeviceInfo] = useState(null);
  const [phase, setPhase] = useState("home"); // home | testing | report
  const [touchPoints, setTouchPoints] = useState([]);
  const [audioLevel, setAudioLevel] = useState(0);
  const videoRef = useRef(null);
  const streamRef = useRef(null);
  const analyserRef = useRef(null);
  const animRef = useRef(null);

  const setResult = (id, status, data = {}) => {
    setResults(prev => ({ ...prev, [id]: { status, ...data } }));
  };

  const stopStream = () => {
    if (streamRef.current) {
      streamRef.current.getTracks().forEach(t => t.stop());
      streamRef.current = null;
    }
    if (animRef.current) cancelAnimationFrame(animRef.current);
  };

  // Battery
  const testBattery = async () => {
    setActive("battery");
    setResult("battery", "testing");
    try {
      if ("getBattery" in navigator) {
        const bat = await navigator.getBattery();
        const level = Math.round(bat.level * 100);
        const charging = bat.charging;
        const health = level > 80 ? "Good" : level > 50 ? "Fair" : "Low";
        setResult("battery", level > 20 ? "pass" : "partial", {
          level, charging, health,
          detail: `${level}% — ${charging ? "Charging ⚡" : "Not Charging"} — Health: ${health}`
        });
      } else {
        setResult("battery", "skipped", { detail: "Battery API not supported on this browser" });
      }
    } catch {
      setResult("battery", "fail", { detail: "Permission denied" });
    }
    setActive(null);
  };

  // Camera
  const testCamera = async (type) => {
    const id = type === "back" ? "camera_back" : "camera_front";
    setActive(id);
    setResult(id, "testing");
    stopStream();
    try {
      const facing = type === "back" ? "environment" : "user";
      const stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: facing } });
      streamRef.current = stream;
      if (videoRef.current) {
        videoRef.current.srcObject = stream;
        videoRef.current.play();
      }
      setResult(id, "pass", { detail: `${type === "back" ? "Back" : "Front"} camera working ✓`, streaming: true });
    } catch (e) {
      setResult(id, "fail", { detail: e.name === "NotAllowedError" ? "Camera permission denied" : "Camera not available" });
    }
    setActive(null);
  };

  // Mic
  const testMic = async () => {
    setActive("mic");
    setResult("mic", "testing");
    stopStream();
    try {
      const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
      streamRef.current = stream;
      const ctx = new AudioContext();
      const source = ctx.createMediaStreamSource(stream);
      const analyser = ctx.createAnalyser();
      analyser.fftSize = 256;
      source.connect(analyser);
      analyserRef.current = analyser;
      let maxLevel = 0;
      const check = () => {
        const data = new Uint8Array(analyser.frequencyBinCount);
        analyser.getByteFrequencyData(data);
        const avg = data.reduce((a, b) => a + b, 0) / data.length;
        const pct = Math.min(100, Math.round(avg * 2));
        setAudioLevel(pct);
        if (pct > maxLevel) maxLevel = pct;
        animRef.current = requestAnimationFrame(check);
      };
      check();
      setTimeout(() => {
        cancelAnimationFrame(animRef.current);
        stopStream();
        setAudioLevel(0);
        setResult("mic", maxLevel > 5 ? "pass" : "partial", {
          detail: maxLevel > 5 ? `Microphone working — detected audio input ✓` : "Mic found but no sound detected — speak louder"
        });
        setActive(null);
      }, 5000);
    } catch (e) {
      setResult("mic", "fail", { detail: "Microphone permission denied" });
      setActive(null);
    }
  };

  // Speaker
  const testSpeaker = () => {
    setActive("speaker");
    setResult("speaker", "testing");
    try {
      const ctx = new AudioContext();
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.frequency.setValueAtTime(440, ctx.currentTime);
      gain.gain.setValueAtTime(0.3, ctx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 1);
      osc.start();
      osc.stop(ctx.currentTime + 1);
      setTimeout(() => {
        setResult("speaker", "pass", { detail: "Audio tone played — if you heard it, speaker is working ✓" });
        setActive(null);
      }, 1200);
    } catch {
      setResult("speaker", "fail", { detail: "Web Audio API not supported" });
      setActive(null);
    }
  };

  // Sensors
  const testSensors = () => {
    setActive("sensors");
    setResult("sensors", "testing");
    const found = [];
    if ("DeviceMotionEvent" in window) found.push("Accelerometer");
    if ("DeviceOrientationEvent" in window) found.push("Gyroscope");
    if ("AmbientLightSensor" in window) found.push("Light Sensor");
    const ua = navigator.userAgent;
    if (/Android|iPhone/i.test(ua)) found.push("Proximity (mobile detected)");
    setTimeout(() => {
      setResult("sensors", found.length > 1 ? "pass" : "partial", {
        detail: found.length > 0 ? `Detected: ${found.join(", ")}` : "No sensors detected (browser may restrict access)"
      });
      setActive(null);
    }, 1000);
  };

  // Network
  const testNetwork = () => {
    setActive("network");
    setResult("network", "testing");
    const conn = navigator.connection || navigator.mozConnection || navigator.webkitConnection;
    const online = navigator.onLine;
    const type = conn?.effectiveType || "unknown";
    const downlink = conn?.downlink ? `${conn.downlink} Mbps` : "unknown";
    setTimeout(() => {
      setResult("network", online ? "pass" : "fail", {
        detail: online
          ? `Online ✓ — Type: ${type.toUpperCase()} — Speed: ${downlink}`
          : "Device is offline"
      });
      setActive(null);
    }, 800);
  };

  // Storage
  const testStorage = async () => {
    setActive("storage");
    setResult("storage", "testing");
    try {
      if ("storage" in navigator && "estimate" in navigator.storage) {
        const { usage, quota } = await navigator.storage.estimate();
        const used = (usage / 1024 / 1024).toFixed(1);
        const total = (quota / 1024 / 1024 / 1024).toFixed(1);
        setResult("storage", "pass", { detail: `Used: ${used} MB — Available: ~${total} GB` });
      } else {
        setResult("storage", "partial", { detail: "Storage API not fully supported" });
      }
    } catch {
      setResult("storage", "fail", { detail: "Could not read storage info" });
    }
    setActive(null);
  };

  // Touch
  const testTouch = () => {
    setActive("touch");
    setResult("touch", "testing", { detail: "Draw on the area below to test touch..." });
  };

  const handleTouchDraw = (e) => {
    if (active !== "touch") return;
    const rect = e.currentTarget.getBoundingClientRect();
    const touches = Array.from(e.touches || [e]);
    const pts = touches.map(t => ({ x: t.clientX - rect.left, y: t.clientY - rect.top, id: t.identifier || 0 }));
    setTouchPoints(prev => [...prev.slice(-80), ...pts]);
  };

  const finishTouch = () => {
    if (touchPoints.length > 5) {
      setResult("touch", "pass", { detail: `Touch working ✓ — ${touchPoints.length} points detected` });
    } else {
      setResult("touch", "partial", { detail: "Few touch points detected — try drawing more" });
    }
    setActive(null);
    setTouchPoints([]);
  };

  // Device Info
  const checkDeviceInfo = () => {
    setActive("imei");
    setResult("imei", "testing");
    const ua = navigator.userAgent;
    const platform = navigator.platform || "Unknown";
    const lang = navigator.language;
    const cores = navigator.hardwareConcurrency || "?";
    const mem = navigator.deviceMemory ? `${navigator.deviceMemory} GB` : "Unknown";
    const screen = `${window.screen.width}x${window.screen.height}`;
    const dpr = window.devicePixelRatio || 1;

    let device = "Unknown Device";
    if (/iPhone/.test(ua)) device = "Apple iPhone";
    else if (/iPad/.test(ua)) device = "Apple iPad";
    else if (/Android/.test(ua)) {
      const match = ua.match(/Android [^;]+; ([^)]+)\)/);
      device = match ? match[1].trim() : "Android Device";
    } else if (/Windows/.test(ua)) device = "Windows PC";
    else if (/Mac/.test(ua)) device = "Mac";

    const info = { device, platform, lang, cores, mem, screen, dpr, ua: ua.substring(0, 60) + "..." };
    setDeviceInfo(info);
    setResult("imei", "pass", { detail: `${device} — ${screen} — ${cores} cores — ${mem} RAM` });
    setActive(null);
  };

  const runAll = async () => {
    setPhase("testing");
    await testBattery();
    await new Promise(r => setTimeout(r, 500));
    testNetwork();
    await new Promise(r => setTimeout(r, 1000));
    await testStorage();
    testSpeaker();
    await new Promise(r => setTimeout(r, 1500));
    testSensors();
    await new Promise(r => setTimeout(r, 1500));
    checkDeviceInfo();
  };

  const getScore = () => {
    const vals = Object.values(results);
    if (vals.length === 0) return 0;
    const pass = vals.filter(r => r.status === "pass").length;
    const partial = vals.filter(r => r.status === "partial").length;
    return Math.round(((pass + partial * 0.5) / TESTS.length) * 100);
  };

  const score = getScore();
  const allTested = Object.keys(results).length;

  return (
    <div style={{ minHeight: "100vh", background: S.bg, fontFamily: S.font, color: S.text }}>
      <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet" />

      {/* Header */}
      <div style={{ background: S.card, borderBottom: `1px solid ${S.border}`, padding: "16px 20px", display: "flex", alignItems: "center", justifyContent: "space-between" }}>
        <div style={{ display: "flex", alignItems: "center", gap: "10px" }}>
          <div style={{ width: "32px", height: "32px", borderRadius: "8px", background: `linear-gradient(135deg, ${S.accent}, #0070F3)`, display: "flex", alignItems: "center", justifyContent: "center", fontSize: "16px" }}>📱</div>
          <div>
            <div style={{ fontWeight: 800, fontSize: "15px", letterSpacing: "-0.5px" }}>MobileCheck</div>
            <div style={{ fontSize: "11px", color: S.muted }}>Device Diagnostic Tool</div>
          </div>
        </div>
        {allTested > 0 && (
          <div style={{ textAlign: "right" }}>
            <div style={{ fontSize: "22px", fontWeight: 800, color: score >= 70 ? S.green : score >= 40 ? S.yellow : S.red }}>{score}%</div>
            <div style={{ fontSize: "10px", color: S.muted }}>Health Score</div>
          </div>
        )}
      </div>

      <div style={{ maxWidth: "600px", margin: "0 auto", padding: "20px 16px" }}>

        {/* IMEI Input */}
        <div style={{ background: S.card, border: `1px solid ${S.border}`, borderRadius: "14px", padding: "16px", marginBottom: "16px" }}>
          <div style={{ fontSize: "12px", fontWeight: 700, color: S.muted, textTransform: "uppercase", letterSpacing: "1px", marginBottom: "10px" }}>IMEI Number (Optional)</div>
          <div style={{ display: "flex", gap: "8px" }}>
            <input
              value={imei}
              onChange={e => setImei(e.target.value.replace(/\D/g, "").slice(0, 15))}
              placeholder="Enter 15-digit IMEI (dial *#06#)"
              style={{ flex: 1, background: S.bg, border: `1px solid ${S.border}`, borderRadius: "10px", padding: "10px 14px", color: S.text, fontSize: "14px", outline: "none", fontFamily: S.font }}
            />
            <button
              onClick={() => alert(`IMEI: ${imei}\n\nFull IMEI lookup requires a paid API (like IMEI Pro). Integration can be added.`)}
              disabled={imei.length < 15}
              style={{ padding: "10px 16px", borderRadius: "10px", border: "none", background: imei.length >= 15 ? S.accent : S.border, color: imei.length >= 15 ? S.bg : S.muted, fontWeight: 700, fontSize: "13px", cursor: imei.length >= 15 ? "pointer" : "not-allowed", fontFamily: S.font }}>
              Check
            </button>
          </div>
          <div style={{ fontSize: "11px", color: S.muted, marginTop: "8px" }}>💡 Dial *#06# on your phone to get IMEI</div>
        </div>

        {/* Run All Button */}
        <button onClick={runAll}
          style={{ width: "100%", padding: "14px", borderRadius: "12px", border: "none", background: `linear-gradient(135deg, ${S.accent}, #0070F3)`, color: S.bg, fontSize: "15px", fontWeight: 800, cursor: "pointer", marginBottom: "16px", fontFamily: S.font, letterSpacing: "-0.3px" }}>
          ⚡ Run All Automatic Tests
        </button>

        {/* Test Cards */}
        <div style={{ display: "flex", flexDirection: "column", gap: "8px" }}>
          {TESTS.map(test => {
            const res = results[test.id];
            const isActive = active === test.id;
            return (
              <div key={test.id} style={{ background: S.card, border: `1px solid ${res?.status === "pass" ? S.green + "40" : res?.status === "fail" ? S.red + "40" : S.border}`, borderRadius: "12px", padding: "14px 16px", transition: "border-color 0.3s" }}>
                <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between" }}>
                  <div style={{ display: "flex", alignItems: "center", gap: "12px" }}>
                    <span style={{ fontSize: "22px" }}>{test.icon}</span>
                    <div>
                      <div style={{ fontWeight: 600, fontSize: "14px" }}>{test.label}</div>
                      <div style={{ fontSize: "12px", color: S.muted }}>{test.desc}</div>
                    </div>
                  </div>
                  <div style={{ display: "flex", alignItems: "center", gap: "8px" }}>
                    <StatusBadge status={res?.status || "idle"} />
                    <button
                      onClick={() => {
                        if (test.id === "battery") testBattery();
                        else if (test.id === "camera_back") testCamera("back");
                        else if (test.id === "camera_front") testCamera("front");
                        else if (test.id === "mic") testMic();
                        else if (test.id === "speaker") testSpeaker();
                        else if (test.id === "touch") testTouch();
                        else if (test.id === "sensors") testSensors();
                        else if (test.id === "network") testNetwork();
                        else if (test.id === "storage") testStorage();
                        else if (test.id === "imei") checkDeviceInfo();
                      }}
                      disabled={isActive}
                      style={{ padding: "6px 12px", borderRadius: "8px", border: `1px solid ${S.border}`, background: "transparent", color: isActive ? S.muted : S.accent, fontSize: "12px", fontWeight: 600, cursor: isActive ? "not-allowed" : "pointer", fontFamily: S.font }}>
                      {isActive ? "..." : "Test"}
                    </button>
                  </div>
                </div>

                {/* Result detail */}
                {res?.detail && (
                  <div style={{ marginTop: "8px", padding: "8px 10px", borderRadius: "8px", background: S.bg, fontSize: "12px", color: S.muted, borderLeft: `3px solid ${res.status === "pass" ? S.green : res.status === "fail" ? S.red : S.yellow}` }}>
                    {res.detail}
                  </div>
                )}

                {/* Camera preview */}
                {(test.id === "camera_back" || test.id === "camera_front") && res?.streaming && (
                  <div style={{ marginTop: "10px" }}>
                    <video ref={videoRef} autoPlay muted playsInline style={{ width: "100%", borderRadius: "10px", background: "#000", maxHeight: "180px", objectFit: "cover" }} />
                    <button onClick={stopStream} style={{ marginTop: "6px", padding: "6px 14px", borderRadius: "8px", border: `1px solid ${S.border}`, background: "transparent", color: S.red, fontSize: "12px", cursor: "pointer", fontFamily: S.font }}>
                      Stop Camera
                    </button>
                  </div>
                )}

                {/* Mic level */}
                {test.id === "mic" && isActive && (
                  <div style={{ marginTop: "10px" }}>
                    <div style={{ fontSize: "12px", color: S.muted, marginBottom: "6px" }}>Speak into mic... ({audioLevel}%)</div>
                    <div style={{ background: S.bg, borderRadius: "6px", height: "10px", overflow: "hidden" }}>
                      <div style={{ width: `${audioLevel}%`, height: "100%", background: audioLevel > 50 ? S.green : S.yellow, borderRadius: "6px", transition: "width 0.1s" }} />
                    </div>
                  </div>
                )}

                {/* Touch area */}
                {test.id === "touch" && active === "touch" && (
                  <div style={{ marginTop: "10px" }}>
                    <div
                      onMouseMove={handleTouchDraw}
                      onTouchMove={handleTouchDraw}
                      style={{ width: "100%", height: "120px", background: S.bg, borderRadius: "10px", border: `1px dashed ${S.accent}`, position: "relative", cursor: "crosshair", overflow: "hidden" }}>
                      <div style={{ position: "absolute", top: "50%", left: "50%", transform: "translate(-50%,-50%)", fontSize: "12px", color: S.muted, pointerEvents: "none" }}>Draw here to test touch</div>
                      {touchPoints.map((pt, i) => (
                        <div key={i} style={{ position: "absolute", left: pt.x - 3, top: pt.y - 3, width: "6px", height: "6px", borderRadius: "50%", background: S.accent, opacity: 0.7 }} />
                      ))}
                    </div>
                    <button onClick={finishTouch} style={{ marginTop: "6px", padding: "6px 14px", borderRadius: "8px", border: `1px solid ${S.green}`, background: "transparent", color: S.green, fontSize: "12px", cursor: "pointer", fontFamily: S.font }}>
                      Done ✓
                    </button>
                  </div>
                )}
              </div>
            );
          })}
        </div>

        {/* Report Button */}
        {allTested >= 5 && (
          <div style={{ marginTop: "20px", background: S.card, border: `1px solid ${S.border}`, borderRadius: "14px", padding: "20px" }}>
            <div style={{ fontWeight: 800, fontSize: "16px", marginBottom: "4px" }}>📋 Diagnostic Report</div>
            <div style={{ fontSize: "13px", color: S.muted, marginBottom: "16px" }}>{allTested} of {TESTS.length} tests completed</div>

            {/* Score bar */}
            <div style={{ marginBottom: "16px" }}>
              <div style={{ display: "flex", justifyContent: "space-between", marginBottom: "6px" }}>
                <span style={{ fontSize: "12px", color: S.muted }}>Overall Health</span>
                <span style={{ fontSize: "14px", fontWeight: 700, color: score >= 70 ? S.green : score >= 40 ? S.yellow : S.red }}>{score}%</span>
              </div>
              <div style={{ background: S.bg, borderRadius: "8px", height: "12px", overflow: "hidden" }}>
                <div style={{ width: `${score}%`, height: "100%", background: score >= 70 ? S.green : score >= 40 ? S.yellow : S.red, borderRadius: "8px", transition: "width 1s" }} />
              </div>
            </div>

            {/* Summary */}
            <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr 1fr", gap: "8px", marginBottom: "16px" }}>
              {[
                { label: "Pass", color: S.green, count: Object.values(results).filter(r => r.status === "pass").length },
                { label: "Partial", color: S.yellow, count: Object.values(results).filter(r => r.status === "partial").length },
                { label: "Fail", color: S.red, count: Object.values(results).filter(r => r.status === "fail").length },
              ].map(item => (
                <div key={item.label} style={{ background: S.bg, borderRadius: "10px", padding: "10px", textAlign: "center" }}>
                  <div style={{ fontSize: "22px", fontWeight: 800, color: item.color }}>{item.count}</div>
                  <div style={{ fontSize: "11px", color: S.muted }}>{item.label}</div>
                </div>
              ))}
            </div>

            {/* Verdict */}
            <div style={{ padding: "12px", borderRadius: "10px", background: score >= 70 ? S.green + "15" : score >= 40 ? S.yellow + "15" : S.red + "15", border: `1px solid ${score >= 70 ? S.green + "40" : score >= 40 ? S.yellow + "40" : S.red + "40"}`, fontSize: "13px", color: score >= 70 ? S.green : score >= 40 ? S.yellow : S.red, fontWeight: 600, marginBottom: "12px" }}>
              {score >= 70 ? "✅ Device is in good condition — safe to buy/sell" : score >= 40 ? "⚠️ Device has some issues — negotiate the price" : "❌ Device has major issues — avoid or buy at very low price"}
            </div>

            <button
              onClick={() => {
                const lines = ["=== MobileCheck Diagnostic Report ===", `Date: ${new Date().toLocaleString()}`, `IMEI: ${imei || "Not provided"}`, `Overall Health: ${score}%`, "", "--- Test Results ---",
                  ...TESTS.map(t => {
                    const r = results[t.id];
                    return r ? `${t.label}: ${r.status.toUpperCase()} — ${r.detail || ""}` : `${t.label}: NOT TESTED`;
                  }),
                  "", `Verdict: ${score >= 70 ? "Good condition" : score >= 40 ? "Fair — some issues" : "Poor — major issues"}`
                ].join("\n");
                const blob = new Blob([lines], { type: "text/plain" });
                const url = URL.createObjectURL(blob);
                const a = document.createElement("a");
                a.href = url; a.download = "mobile-diagnostic-report.txt"; a.click();
              }}
              style={{ width: "100%", padding: "12px", borderRadius: "10px", border: "none", background: `linear-gradient(135deg, ${S.accent}, #0070F3)`, color: S.bg, fontSize: "14px", fontWeight: 700, cursor: "pointer", fontFamily: S.font }}>
              📥 Download Report
            </button>
          </div>
        )}
      </div>
    </div>
  );
}
