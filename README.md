import { useState, useEffect, useRef } from “react”;

// ============================================================
//  AD CONFIGURATION — edit this block to plug in AdMob
// ============================================================
const AD_CONFIG = {
// Master switch — set to true when AdMob is integrated
ENABLED: true,

// Your AdMob App ID (replace with real value from AdMob console)
APP_ID: “ca-app-pub-XXXXXXXXXXXXXXXX~XXXXXXXXXX”,

// Interstitial shown on the “Find Someone New” screen
// Triggers after every session ends before next connection
INTERSTITIAL: {
ENABLED: true,
UNIT_ID: “ca-app-pub-XXXXXXXXXXXXXXXX/XXXXXXXXXX”,
COUNTDOWN_SECONDS: 5, // how long user must watch before skipping
},

// Banner shown at the bottom of the Home screen
BANNER: {
ENABLED: true,
UNIT_ID: “ca-app-pub-XXXXXXXXXXXXXXXX/XXXXXXXXXX”,
HEIGHT: 60,
},
};
// ============================================================

const INTERESTS = [“🎮 Gaming”, “🎵 Music”, “🎨 Art”, “📚 Books”, “🌍 Travel”, “🍕 Food”, “💻 Tech”, “🎬 Movies”, “🏋️ Fitness”, “🌿 Nature”];

const STRANGER_PERSONAS = [
{ name: “Stranger”, age: 23, mood: “curious and friendly”, opener: “Hey! Random question — what’s something you’ve been really into lately?” },
{ name: “Stranger”, age: 27, mood: “thoughtful and philosophical”, opener: “Do you ever wonder if the people we meet randomly are actually random at all?” },
{ name: “Stranger”, age: 19, mood: “energetic and fun”, opener: “Okay so I have to know — pineapple on pizza, yes or no? This is very important.” },
{ name: “Stranger”, age: 31, mood: “chill and introspective”, opener: “What’s something small that made you genuinely happy today?” },
{ name: “Stranger”, age: 25, mood: “witty and playful”, opener: “Quick: would you rather fight 100 duck-sized horses or 1 horse-sized duck? Go.” },
];

// ── Banner Ad Placeholder ──────────────────────────────────
// Replace inner div content with AdMob BannerAd component when integrating
function BannerAd() {
if (!AD_CONFIG.ENABLED || !AD_CONFIG.BANNER.ENABLED) return null;
return (
<div style={{
width: “100%”,
height: AD_CONFIG.BANNER.HEIGHT,
background: “#111E2E”,
borderTop: “1px solid #1E2D42”,
display: “flex”,
alignItems: “center”,
justifyContent: “center”,
flexShrink: 0,
position: “relative”,
overflow: “hidden”,
}}>
{/* ── REPLACE THIS DIV WITH: <BannerAd unitId={AD_CONFIG.BANNER.UNIT_ID} size="BANNER" /> ── */}
<div style={{ display: “flex”, alignItems: “center”, gap: 10, opacity: 0.5 }}>
<div style={{ width: 32, height: 32, borderRadius: 6, background: “#1E2D42”, display: “flex”, alignItems: “center”, justifyContent: “center”, fontSize: 16 }}>📢</div>
<div>
<div style={{ fontSize: 11, color: “#8899AA”, marginBottom: 2 }}>Advertisement</div>
<div style={{ fontSize: 12, color: “#556677” }}>AdMob Banner · {AD_CONFIG.BANNER.UNIT_ID}</div>
</div>
</div>
<div style={{ position: “absolute”, top: 3, right: 8, fontSize: 9, color: “#33445566” }}>Ad</div>
</div>
);
}

// ── Interstitial Ad Gate ───────────────────────────────────
// Full-screen modal the user must watch before finding next person.
// Replace placeholder content with AdMob InterstitialAd / RewardedAd.
function InterstitialAd({ onComplete }) {
const [countdown, setCountdown] = useState(AD_CONFIG.INTERSTITIAL.COUNTDOWN_SECONDS);
const [canSkip, setCanSkip] = useState(false);
const [adProgress, setAdProgress] = useState(0);

useEffect(() => {
if (!AD_CONFIG.ENABLED || !AD_CONFIG.INTERSTITIAL.ENABLED) {
onComplete();
return;
}
const total = AD_CONFIG.INTERSTITIAL.COUNTDOWN_SECONDS;
const tick = setInterval(() => {
setCountdown(c => {
const next = c - 1;
setAdProgress(((total - next) / total) * 100);
if (next <= 0) {
clearInterval(tick);
setCanSkip(true);
}
return next;
});
}, 1000);
return () => clearInterval(tick);
}, []);

if (!AD_CONFIG.ENABLED || !AD_CONFIG.INTERSTITIAL.ENABLED) return null;

return (
<div style={{
position: “fixed”, inset: 0, zIndex: 100,
background: “rgba(5, 10, 18, 0.97)”,
display: “flex”, flexDirection: “column”,
maxWidth: 430, margin: “0 auto”,
}}>
{/* Progress bar */}
<div style={{ height: 3, background: “#1E2D42”, flexShrink: 0 }}>
<div style={{ height: “100%”, width: `${adProgress}%`, background: “#FF4D6D”, transition: “width 1s linear” }} />
</div>

```
  {/* Ad label + skip */}
  <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", padding: "12px 16px", flexShrink: 0 }}>
    <span style={{ fontSize: 11, color: "#44556699", letterSpacing: "0.1em", textTransform: "uppercase" }}>Advertisement</span>
    {canSkip ? (
      <button
        onClick={onComplete}
        style={{ padding: "6px 14px", borderRadius: 20, background: "#FF4D6D", color: "white", fontSize: 13, fontWeight: 700 }}
      >
        Skip →
      </button>
    ) : (
      <div style={{ padding: "6px 14px", borderRadius: 20, background: "#1E2D42", color: "#556677", fontSize: 13, fontWeight: 600 }}>
        {countdown}s
      </div>
    )}
  </div>

  {/* Ad content area */}
  {/* ── REPLACE THIS ENTIRE BLOCK WITH: ──
       <InterstitialAd
         unitId={AD_CONFIG.INTERSTITIAL.UNIT_ID}
         onAdClosed={onComplete}
         onAdFailedToLoad={onComplete}
       />
  ── */}
  <div style={{ flex: 1, display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", padding: "0 32px", gap: 20 }}>
    <div style={{
      width: 120, height: 120, borderRadius: 24,
      background: "linear-gradient(135deg, #1E2D42, #2A3D52)",
      display: "flex", alignItems: "center", justifyContent: "center",
      border: "2px dashed #2A3D52", fontSize: 48,
    }}>
      📱
    </div>
    <div style={{ textAlign: "center" }}>
      <div style={{ fontSize: 18, fontWeight: 700, marginBottom: 8, color: "#F0EEF6" }}>Your Ad Here</div>
      <div style={{ fontSize: 13, color: "#556677", lineHeight: 1.6 }}>
        AdMob Interstitial<br />
        Unit ID: {AD_CONFIG.INTERSTITIAL.UNIT_ID}
      </div>
    </div>
    <div style={{ background: "#1E2D42", borderRadius: 12, padding: "10px 20px", fontSize: 12, color: "#44556699", textAlign: "center" }}>
      Placeholder — replace with real AdMob component
    </div>
  </div>

  <div style={{ padding: "16px", flexShrink: 0, textAlign: "center" }}>
    <p style={{ fontSize: 12, color: "#33445566" }}>Watch ad to connect with someone new</p>
  </div>
</div>
```

);
}

function RadarPulse() {
return (
<div style={{ position: “relative”, width: 160, height: 160, margin: “0 auto” }}>
{[0, 1, 2].map(i => (
<div key={i} style={{
position: “absolute”, inset: 0, borderRadius: “50%”,
border: “2px solid #FF4D6D”,
animation: `radar-pulse 2s ease-out infinite`,
animationDelay: `${i * 0.6}s`,
opacity: 0,
}} />
))}
<div style={{
position: “absolute”, inset: “30px”, borderRadius: “50%”,
background: “radial-gradient(circle, #FF4D6D33 0%, #FF4D6D11 70%, transparent 100%)”,
display: “flex”, alignItems: “center”, justifyContent: “center”,
border: “2px solid #FF4D6D66”,
}}>
<span style={{ fontSize: 40 }}>🔮</span>
</div>
</div>
);
}

function TypingIndicator() {
return (
<div style={{ display: “flex”, alignItems: “center”, gap: 4, padding: “10px 14px”, background: “#1E2D42”, borderRadius: 18, width: “fit-content”, marginBottom: 8 }}>
{[0, 1, 2].map(i => (
<div key={i} style={{
width: 8, height: 8, borderRadius: “50%”, background: “#C9B8FF”,
animation: “bounce 1.2s ease-in-out infinite”,
animationDelay: `${i * 0.2}s`,
}} />
))}
</div>
);
}

function StrangerVideo({ speaking }) {
const canvasRef = useRef(null);
const animRef = useRef(null);
const timeRef = useRef(0);

useEffect(() => {
const canvas = canvasRef.current;
if (!canvas) return;
const ctx = canvas.getContext(“2d”);
const W = canvas.width, H = canvas.height;
const draw = () => {
timeRef.current += 0.018;
const t = timeRef.current;
ctx.fillStyle = “#0a1628”;
ctx.fillRect(0, 0, W, H);
const grad = ctx.createRadialGradient(W / 2, H / 2, 0, W / 2, H / 2, W * 0.7);
grad.addColorStop(0, “rgba(201,184,255,0.07)”);
grad.addColorStop(1, “transparent”);
ctx.fillStyle = grad;
ctx.fillRect(0, 0, W, H);
ctx.save();
ctx.translate(W / 2, H * 0.38);
const headR = W * 0.18;
const silGrad = ctx.createRadialGradient(0, -headR * 0.2, headR * 0.1, 0, 0, headR);
silGrad.addColorStop(0, “#2a3d5a”);
silGrad.addColorStop(1, “#1a2840”);
ctx.fillStyle = silGrad;
ctx.beginPath();
ctx.arc(0, 0, headR, 0, Math.PI * 2);
ctx.fill();
ctx.restore();
ctx.save();
ctx.translate(W / 2, H * 0.72);
ctx.fillStyle = “#1a2840”;
ctx.beginPath();
ctx.ellipse(0, 0, W * 0.38, H * 0.22, 0, 0, Math.PI * 2);
ctx.fill();
ctx.restore();
if (speaking) {
for (let r = 0; r < 3; r++) {
const phase = (t * 3 + r * 0.8) % (Math.PI * 2);
const alpha = Math.max(0, Math.sin(phase)) * 0.5;
const radius = W * 0.22 + r * W * 0.07 + Math.sin(phase) * W * 0.03;
ctx.save();
ctx.translate(W / 2, H * 0.38);
ctx.strokeStyle = `rgba(255,77,109,${alpha})`;
ctx.lineWidth = 2;
ctx.beginPath();
ctx.arc(0, 0, radius, 0, Math.PI * 2);
ctx.stroke();
ctx.restore();
}
}
for (let i = 0; i < 18; i++) {
const angle = (i / 18) * Math.PI * 2 + t * 0.3;
const dist = W * 0.3 + Math.sin(t * 1.2 + i) * W * 0.08;
const x = W / 2 + Math.cos(angle) * dist;
const y = H / 2 + Math.sin(angle * 0.7) * dist * 0.5;
const alpha = 0.15 + Math.sin(t + i) * 0.1;
ctx.fillStyle = `rgba(201,184,255,${alpha})`;
ctx.beginPath();
ctx.arc(x, y, 1.5, 0, Math.PI * 2);
ctx.fill();
}
ctx.fillStyle = “rgba(240,238,246,0.35)”;
ctx.font = “11px Inter, sans-serif”;
ctx.textAlign = “center”;
ctx.fillText(“Camera off”, W / 2, H - 14);
animRef.current = requestAnimationFrame(draw);
};
animRef.current = requestAnimationFrame(draw);
return () => cancelAnimationFrame(animRef.current);
}, [speaking]);

return <canvas ref={canvasRef} width={360} height={280} style={{ width: “100%”, height: “100%”, display: “block” }} />;
}

function AudioVisualizer({ stream, active }) {
const canvasRef = useRef(null);
const animRef = useRef(null);
const analyserRef = useRef(null);
const ctxAudioRef = useRef(null);

useEffect(() => {
if (!stream || !active) { cancelAnimationFrame(animRef.current); return; }
try {
ctxAudioRef.current = new (window.AudioContext || window.webkitAudioContext)();
analyserRef.current = ctxAudioRef.current.createAnalyser();
analyserRef.current.fftSize = 64;
ctxAudioRef.current.createMediaStreamSource(stream).connect(analyserRef.current);
} catch (e) { return; }
const canvas = canvasRef.current;
if (!canvas) return;
const ctx = canvas.getContext(“2d”);
const bufferLength = analyserRef.current.frequencyBinCount;
const dataArray = new Uint8Array(bufferLength);
const draw = () => {
animRef.current = requestAnimationFrame(draw);
analyserRef.current.getByteFrequencyData(dataArray);
ctx.clearRect(0, 0, canvas.width, canvas.height);
const barW = canvas.width / bufferLength * 1.5;
let x = 0;
for (let i = 0; i < bufferLength; i++) {
const barH = (dataArray[i] / 255) * canvas.height;
ctx.fillStyle = `rgba(255,77,109,${0.5 + dataArray[i] / 512})`;
ctx.fillRect(x, canvas.height - barH, barW - 1, barH);
x += barW;
}
};
draw();
return () => { cancelAnimationFrame(animRef.current); try { ctxAudioRef.current?.close(); } catch (e) {} };
}, [stream, active]);

return <canvas ref={canvasRef} width={80} height={24} style={{ width: 80, height: 24, borderRadius: 4 }} />;
}

export default function App() {
const [screen, setScreen] = useState(“home”);
const [selectedInterests, setSelectedInterests] = useState([]);
const [searchDots, setSearchDots] = useState(0);
const [messages, setMessages] = useState([]);
const [input, setInput] = useState(””);
const [isTyping, setIsTyping] = useState(false);
const [persona, setPersona] = useState(null);
const [connectionTime, setConnectionTime] = useState(0);
const [conversationHistory, setConversationHistory] = useState([]);
const [mode, setMode] = useState(“chat”);
const [callMode, setCallMode] = useState(null);
const [localStream, setLocalStream] = useState(null);
const [camOn, setCamOn] = useState(true);
const [micOn, setMicOn] = useState(true);
const [mediaError, setMediaError] = useState(null);
const [strangerSpeaking, setStrangerSpeaking] = useState(false);
const [showChat, setShowChat] = useState(false);
const [showAd, setShowAd] = useState(false);       // interstitial gate
const [pendingFindNew, setPendingFindNew] = useState(false);

const localVideoRef = useRef(null);
const messagesEndRef = useRef(null);
const timerRef = useRef(null);
const strangerSpeakTimerRef = useRef(null);

const formatTime = (s) => `${String(Math.floor(s / 60)).padStart(2, "0")}:${String(s % 60).padStart(2, "0")}`;

useEffect(() => {
if (screen === “chat”) {
timerRef.current = setInterval(() => setConnectionTime(t => t + 1), 1000);
} else {
clearInterval(timerRef.current);
setConnectionTime(0);
}
return () => clearInterval(timerRef.current);
}, [screen]);

useEffect(() => {
messagesEndRef.current?.scrollIntoView({ behavior: “smooth” });
}, [messages, isTyping]);

useEffect(() => {
if (localVideoRef.current && localStream) localVideoRef.current.srcObject = localStream;
}, [localStream]);

useEffect(() => {
if (screen === “searching”) {
const interval = setInterval(() => setSearchDots(d => (d + 1) % 4), 500);
const timeout = setTimeout(async () => {
clearInterval(interval);
const p = STRANGER_PERSONAS[Math.floor(Math.random() * STRANGER_PERSONAS.length)];
setPersona(p);
if (callMode) {
try {
const constraints = callMode === “video” ? { video: { facingMode: “user” }, audio: true } : { video: false, audio: true };
const stream = await navigator.mediaDevices.getUserMedia(constraints);
setLocalStream(stream);
setCamOn(callMode === “video”);
setMicOn(true);
setMediaError(null);
} catch (e) {
setMediaError(“Camera/mic access denied. Switched to text chat.”);
setCallMode(null);
}
}
setMessages([{ role: “stranger”, text: p.opener, time: new Date() }]);
setConversationHistory([{ role: “assistant”, content: p.opener }]);
setScreen(“chat”);
}, 3000 + Math.random() * 2000);
return () => { clearInterval(interval); clearTimeout(timeout); };
}
}, [screen, callMode]);

useEffect(() => {
if (screen === “chat” && callMode) {
const pulse = () => {
setStrangerSpeaking(true);
strangerSpeakTimerRef.current = setTimeout(() => {
setStrangerSpeaking(false);
strangerSpeakTimerRef.current = setTimeout(pulse, 3000 + Math.random() * 5000);
}, 1200 + Math.random() * 2000);
};
strangerSpeakTimerRef.current = setTimeout(pulse, 2000);
return () => clearTimeout(strangerSpeakTimerRef.current);
}
}, [screen, callMode]);

const stopStream = () => {
if (localStream) { localStream.getTracks().forEach(t => t.stop()); setLocalStream(null); }
};
const toggleCam = () => { if (localStream) { localStream.getVideoTracks().forEach(t => { t.enabled = !t.enabled; }); setCamOn(v => !v); } };
const toggleMic = () => { if (localStream) { localStream.getAudioTracks().forEach(t => { t.enabled = !t.enabled; }); setMicOn(v => !v); } };
const toggleInterest = (interest) => setSelectedInterests(prev => prev.includes(interest) ? prev.filter(i => i !== interest) : prev.length < 5 ? […prev, interest] : prev);

const sendMessage = async () => {
if (!input.trim() || isTyping) return;
const userText = input.trim();
setInput(””);
const newHistory = […conversationHistory, { role: “user”, content: userText }];
setMessages(prev => […prev, { role: “user”, text: userText }]);
setConversationHistory(newHistory);
setIsTyping(true);
try {
const interestsContext = selectedInterests.length > 0 ? `User interests: ${selectedInterests.join(", ")}.` : “”;
const response = await fetch(“https://api.anthropic.com/v1/messages”, {
method: “POST”,
headers: { “Content-Type”: “application/json” },
body: JSON.stringify({
model: “claude-sonnet-4-6”, max_tokens: 1000,
system: `You are playing a stranger in a random chat app. You are ${persona?.age} years old, ${persona?.mood}. ${interestsContext} Keep responses SHORT (1-3 sentences), conversational. Never reveal you're an AI.`,
messages: newHistory,
}),
});
const data = await response.json();
const replyText = data.content?.map(c => c.text || “”).join(””) || “…”;
setConversationHistory([…newHistory, { role: “assistant”, content: replyText }]);
setMessages(prev => […prev, { role: “stranger”, text: replyText }]);
} catch (e) {
setMessages(prev => […prev, { role: “stranger”, text: “hey my connection is spotty…” }]);
} finally {
setIsTyping(false);
}
};

const disconnect = () => {
stopStream();
setCallMode(null);
setShowChat(false);
setConversationHistory([]);
setScreen(“disconnected”);
};

// “Find Someone New” → show interstitial ad first if enabled
const findNew = () => {
setMessages([]);
setPersona(null);
setInput(””);
if (AD_CONFIG.ENABLED && AD_CONFIG.INTERSTITIAL.ENABLED) {
setShowAd(true);       // show interstitial gate
setPendingFindNew(true);
} else {
setScreen(“searching”);
}
};

// Called when user completes / skips the ad
const onAdComplete = () => {
setShowAd(false);
setPendingFindNew(false);
setScreen(“searching”);
};

const startConnect = (selectedMode) => {
setCallMode(selectedMode === “chat” ? null : selectedMode);
setScreen(“searching”);
};

return (
<div style={{ fontFamily: “‘Inter’, -apple-system, sans-serif”, background: “#0D1B2A”, minHeight: “100vh”, maxWidth: 430, margin: “0 auto”, color: “#F0EEF6”, position: “relative”, overflow: “hidden” }}>
<style>{`@keyframes radar-pulse { 0% { transform: scale(0.5); opacity: 0.8; } 100% { transform: scale(2.5); opacity: 0; } } @keyframes bounce { 0%, 80%, 100% { transform: translateY(0); } 40% { transform: translateY(-6px); } } @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } } @keyframes speakPulse { 0%, 100% { box-shadow: 0 0 0 0 rgba(76,175,80,0.5); } 50% { box-shadow: 0 0 0 8px rgba(76,175,80,0); } } * { box-sizing: border-box; margin: 0; padding: 0; } ::-webkit-scrollbar { width: 0; } input:focus { outline: none; } button { cursor: pointer; border: none; background: none; }`}</style>

```
  {/* ── INTERSTITIAL AD GATE (overlays everything) ── */}
  {showAd && <InterstitialAd onComplete={onAdComplete} />}

  {/* ── HOME ── */}
  {screen === "home" && (
    <div style={{ display: "flex", flexDirection: "column", minHeight: "100vh" }}>
      <div style={{ padding: "60px 28px 28px", flex: 1 }}>
        <div style={{ fontSize: 13, letterSpacing: "0.2em", color: "#C9B8FF", textTransform: "uppercase", marginBottom: 16 }}>Random Connect</div>
        <h1 style={{ fontSize: 42, fontWeight: 800, lineHeight: 1.1, marginBottom: 16 }}>
          Meet someone<br /><span style={{ color: "#FF4D6D" }}>unexpected.</span>
        </h1>
        <p style={{ color: "#8899AA", fontSize: 16, lineHeight: 1.6, marginBottom: 32 }}>
          Real conversations with real strangers. Text, voice, or video — your call.
        </p>
        <div style={{ background: "#1E2D42", borderRadius: 20, padding: 24, marginBottom: 24 }}>
          <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 16 }}>
            {[["2.4k", "online now"], ["180+", "countries"], ["∞", "possibilities"]].map(([n, l]) => (
              <div key={l} style={{ textAlign: "center" }}>
                <div style={{ fontSize: 22, fontWeight: 800, color: "#C9B8FF" }}>{n}</div>
                <div style={{ fontSize: 11, color: "#556677", marginTop: 2 }}>{l}</div>
              </div>
            ))}
          </div>
          <div style={{ height: 1, background: "#2A3D52", marginBottom: 16 }} />
          <div style={{ fontSize: 13, color: "#8899AA" }}>💬 Anonymous · ends when you disconnect</div>
        </div>
        <div style={{ marginBottom: 20 }}>
          <p style={{ color: "#8899AA", fontSize: 13, marginBottom: 12, textAlign: "center" }}>Choose how you want to connect</p>
          <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr 1fr", gap: 10 }}>
            {[{ id: "chat", icon: "💬", label: "Text" }, { id: "audio", icon: "🎙️", label: "Voice" }, { id: "video", icon: "📹", label: "Video" }].map(m => (
              <button key={m.id} onClick={() => setMode(m.id)}
                style={{ padding: "14px 8px", borderRadius: 14, background: mode === m.id ? "#FF4D6D" : "#1E2D42", color: mode === m.id ? "white" : "#8899AA", fontSize: 13, fontWeight: 600, display: "flex", flexDirection: "column", alignItems: "center", gap: 6, border: `2px solid ${mode === m.id ? "#FF4D6D" : "transparent"}`, transition: "all 0.15s" }}>
                <span style={{ fontSize: 22 }}>{m.icon}</span>{m.label}
              </button>
            ))}
          </div>
        </div>
        <button onClick={() => startConnect(mode)} style={{ width: "100%", padding: 18, borderRadius: 16, background: "#FF4D6D", color: "white", fontSize: 17, fontWeight: 700 }}>
          Start Connecting →
        </button>
      </div>
      {/* Banner ad sits at the very bottom of the home screen */}
      <BannerAd />
    </div>
  )}

  {/* ── SEARCHING ── */}
  {screen === "searching" && (
    <div style={{ padding: "80px 28px", minHeight: "100vh", display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", textAlign: "center" }}>
      <RadarPulse />
      <h2 style={{ fontSize: 28, fontWeight: 800, marginTop: 48, marginBottom: 12 }}>Searching{".".repeat(searchDots)}</h2>
      <p style={{ color: "#8899AA", fontSize: 15, maxWidth: 260, lineHeight: 1.6 }}>
        {callMode === "video" ? "Finding someone for a video call..." : callMode === "audio" ? "Finding someone for a voice call..." : "Looking for someone interesting..."}
      </p>
      <button onClick={() => { stopStream(); setScreen("home"); }} style={{ marginTop: 48, color: "#556677", fontSize: 14 }}>Cancel</button>
    </div>
  )}

  {/* ── TEXT CHAT ── */}
  {screen === "chat" && !callMode && (
    <div style={{ display: "flex", flexDirection: "column", height: "100vh" }}>
      {mediaError && <div style={{ background: "#FF4D6D22", color: "#FF4D6D", padding: "10px 16px", fontSize: 13, textAlign: "center" }}>{mediaError}</div>}
      <div style={{ padding: "16px 20px", paddingTop: 52, background: "#0D1B2A", borderBottom: "1px solid #1E2D42", display: "flex", alignItems: "center", gap: 12 }}>
        <div style={{ width: 40, height: 40, borderRadius: "50%", background: "linear-gradient(135deg, #FF4D6D, #C9B8FF)", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 18 }}>👤</div>
        <div style={{ flex: 1 }}>
          <div style={{ fontWeight: 700, fontSize: 15 }}>Stranger</div>
          <div style={{ fontSize: 12, color: "#4CAF50", display: "flex", alignItems: "center", gap: 4 }}>
            <span style={{ width: 6, height: 6, borderRadius: "50%", background: "#4CAF50", display: "inline-block" }} />
            Connected · {formatTime(connectionTime)}
          </div>
        </div>
        <button onClick={disconnect} style={{ padding: "8px 14px", borderRadius: 10, background: "#FF4D6D22", color: "#FF4D6D", fontSize: 13, fontWeight: 600 }}>End</button>
      </div>
      <div style={{ flex: 1, overflowY: "auto", padding: "20px 16px" }}>
        <div style={{ textAlign: "center", fontSize: 12, color: "#44566688", marginBottom: 20 }}>You're connected to a stranger.</div>
        {messages.map((msg, i) => {
          const isUser = msg.role === "user";
          return (
            <div key={i} style={{ display: "flex", justifyContent: isUser ? "flex-end" : "flex-start", marginBottom: 8, animation: "fadeIn 0.2s ease" }}>
              <div style={{ maxWidth: "78%", padding: "10px 14px", borderRadius: isUser ? "18px 18px 4px 18px" : "18px 18px 18px 4px", background: isUser ? "#FF4D6D" : "#1E2D42", color: isUser ? "white" : "#F0EEF6", fontSize: 15, lineHeight: 1.5 }}>{msg.text}</div>
            </div>
          );
        })}
        {isTyping && <div style={{ animation: "fadeIn 0.2s ease" }}><TypingIndicator /></div>}
        <div ref={messagesEndRef} />
      </div>
      <div style={{ padding: "12px 16px 28px", background: "#0D1B2A", borderTop: "1px solid #1E2D42", display: "flex", gap: 10, alignItems: "flex-end" }}>
        <input value={input} onChange={e => setInput(e.target.value)} onKeyDown={e => e.key === "Enter" && sendMessage()} placeholder="Say something..."
          style={{ flex: 1, padding: "12px 16px", borderRadius: 22, background: "#1E2D42", color: "#F0EEF6", fontSize: 15, border: "2px solid transparent" }} />
        <button onClick={sendMessage} disabled={!input.trim() || isTyping}
          style={{ width: 46, height: 46, borderRadius: "50%", background: input.trim() && !isTyping ? "#FF4D6D" : "#1E2D42", color: "white", fontSize: 20, display: "flex", alignItems: "center", justifyContent: "center", transition: "all 0.15s", flexShrink: 0 }}>↑</button>
      </div>
    </div>
  )}

  {/* ── VIDEO / AUDIO CALL ── */}
  {screen === "chat" && callMode && (
    <div style={{ display: "flex", flexDirection: "column", height: "100vh", background: "#070F1A" }}>
      <div style={{ position: "relative", flex: 1, overflow: "hidden" }}>
        <div style={{ position: "absolute", inset: 0 }}><StrangerVideo speaking={strangerSpeaking} /></div>
        <div style={{ position: "absolute", top: 0, left: 0, right: 0, padding: "48px 16px 16px", display: "flex", alignItems: "center", justifyContent: "space-between", background: "linear-gradient(to bottom, rgba(7,15,26,0.8) 0%, transparent 100%)" }}>
          <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
            <div style={{ width: 10, height: 10, borderRadius: "50%", background: "#4CAF50", animation: strangerSpeaking ? "speakPulse 1s ease-in-out infinite" : "none" }} />
            <span style={{ fontWeight: 700, fontSize: 15 }}>Stranger</span>
            {strangerSpeaking && <span style={{ fontSize: 12, color: "#C9B8FF" }}>speaking...</span>}
          </div>
          <div style={{ fontSize: 13, color: "#8899AACC" }}>{formatTime(connectionTime)}</div>
        </div>
        {callMode === "video" && (
          <div style={{ position: "absolute", bottom: 16, right: 16, width: 100, height: 140, borderRadius: 14, overflow: "hidden", border: "2px solid #1E2D42", background: "#0D1B2A" }}>
            {camOn && localStream ? (
              <video ref={localVideoRef} autoPlay muted playsInline style={{ width: "100%", height: "100%", objectFit: "cover", transform: "scaleX(-1)" }} />
            ) : (
              <div style={{ width: "100%", height: "100%", display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", gap: 6 }}>
                <span style={{ fontSize: 28 }}>🚫</span><span style={{ fontSize: 10, color: "#556677" }}>Cam off</span>
              </div>
            )}
          </div>
        )}
        {callMode === "audio" && (
          <div style={{ position: "absolute", bottom: 20, left: "50%", transform: "translateX(-50%)", background: "rgba(14,27,42,0.8)", borderRadius: 12, padding: "10px 16px", display: "flex", alignItems: "center", gap: 10 }}>
            <span style={{ fontSize: 14, color: "#C9B8FF" }}>Your mic</span>
            <AudioVisualizer stream={localStream} active={micOn} />
          </div>
        )}
        <button onClick={() => setShowChat(v => !v)} style={{ position: "absolute", top: 48, right: 16, background: showChat ? "#C9B8FF22" : "#1E2D4299", borderRadius: 10, padding: "8px 12px", color: showChat ? "#C9B8FF" : "#8899AA", fontSize: 13, fontWeight: 600 }}>
          💬 {messages.length}
        </button>
      </div>
      {showChat && (
        <div style={{ position: "absolute", left: 0, right: 0, bottom: 120, top: 120, background: "rgba(7,15,26,0.92)", display: "flex", flexDirection: "column", overflowY: "auto", padding: "12px 16px" }}>
          {messages.map((msg, i) => {
            const isUser = msg.role === "user";
            return (
              <div key={i} style={{ display: "flex", justifyContent: isUser ? "flex-end" : "flex-start", marginBottom: 6, animation: "fadeIn 0.2s ease" }}>
                <div style={{ maxWidth: "78%", padding: "8px 12px", borderRadius: isUser ? "16px 16px 4px 16px" : "16px 16px 16px 4px", background: isUser ? "#FF4D6D" : "#1E2D42", color: "white", fontSize: 14, lineHeight: 1.4 }}>{msg.text}</div>
              </div>
            );
          })}
          {isTyping && <TypingIndicator />}
          <div ref={messagesEndRef} />
        </div>
      )}
      <div style={{ padding: "16px 24px 36px", background: "rgba(7,15,26,0.95)", display: "flex", alignItems: "center", gap: 12, borderTop: "1px solid #1E2D42" }}>
        <button onClick={toggleMic} style={{ width: 52, height: 52, borderRadius: "50%", background: micOn ? "#1E2D42" : "#FF4D6D33", border: `2px solid ${micOn ? "#2A3D52" : "#FF4D6D"}`, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 22, flexShrink: 0 }}>
          {micOn ? "🎙️" : "🔇"}
        </button>
        {callMode === "video" && (
          <button onClick={toggleCam} style={{ width: 52, height: 52, borderRadius: "50%", background: camOn ? "#1E2D42" : "#FF4D6D33", border: `2px solid ${camOn ? "#2A3D52" : "#FF4D6D"}`, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 22, flexShrink: 0 }}>
            {camOn ? "📹" : "🚫"}
          </button>
        )}
        <input value={input} onChange={e => setInput(e.target.value)} onKeyDown={e => e.key === "Enter" && sendMessage()} placeholder="Send a message..."
          style={{ flex: 1, padding: "11px 14px", borderRadius: 20, background: "#1E2D42", color: "#F0EEF6", fontSize: 14, border: "none" }} />
        {input.trim() ? (
          <button onClick={sendMessage} style={{ width: 44, height: 44, borderRadius: "50%", background: "#FF4D6D", color: "white", fontSize: 18, display: "flex", alignItems: "center", justifyContent: "center", flexShrink: 0 }}>↑</button>
        ) : (
          <button onClick={disconnect} style={{ width: 52, height: 52, borderRadius: "50%", background: "#FF4D6D", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 22, flexShrink: 0 }}>📵</button>
        )}
      </div>
    </div>
  )}

  {/* ── DISCONNECTED ── */}
  {screen === "disconnected" && (
    <div style={{ padding: "80px 28px 40px", minHeight: "100vh", display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", textAlign: "center" }}>
      <div style={{ fontSize: 64, marginBottom: 24 }}>👋</div>
      <h2 style={{ fontSize: 28, fontWeight: 800, marginBottom: 12 }}>Conversation ended</h2>
      <p style={{ color: "#8899AA", fontSize: 15, maxWidth: 260, lineHeight: 1.6, marginBottom: 8 }}>
        You were connected for {formatTime(connectionTime)}.
      </p>
      <p style={{ color: "#44556677", fontSize: 13, marginBottom: 12 }}>
        {messages.filter(m => m.role === "user").length} messages sent
      </p>
      {AD_CONFIG.ENABLED && AD_CONFIG.INTERSTITIAL.ENABLED && (
        <p style={{ fontSize: 12, color: "#33445588", marginBottom: 36 }}>
          A short ad plays before your next connection
        </p>
      )}
      <div style={{ display: "flex", flexDirection: "column", gap: 12, width: "100%", marginTop: AD_CONFIG.ENABLED && AD_CONFIG.INTERSTITIAL.ENABLED ? 0 : 36 }}>
        <button onClick={findNew} style={{ width: "100%", padding: 18, borderRadius: 16, background: "#FF4D6D", color: "white", fontSize: 17, fontWeight: 700 }}>
          {AD_CONFIG.ENABLED && AD_CONFIG.INTERSTITIAL.ENABLED ? "Watch Ad & Find Someone New" : "Find Someone New"}
        </button>
        <button onClick={() => { setMessages([]); setScreen("home"); }} style={{ width: "100%", padding: 18, borderRadius: 16, background: "#1E2D42", color: "#8899AA", fontSize: 16, fontWeight: 600 }}>
          Go Home
        </button>
      </div>
    </div>
  )}
</div>
```

);
}