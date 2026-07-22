import { createFileRoute } from "@tanstack/react-router";
import { useEffect, useRef, useState } from "react";

export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: "Eine kleine Überraschung für dich ❤️" },
      { name: "description", content: "Eine kleine Reise durch das Universum – nur für dich." },
      { property: "og:title", content: "Eine kleine Überraschung für dich ❤️" },
      { property: "og:description", content: "Eine kleine Reise durch das Universum – nur für dich." },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: Experience,
});

type Scene =
  | "intro"
  | "galaxy"
  | "globe"
  | "rose"
  | "hub"
  | "message"
  | "miss"
  | "why-rose"
  | "surprise"
  | "finale";

const surpriseMessages = [
  "⭐ Lächle heute einmal für mich 😊",
  "⭐ Ich hoffe, dein Tag wird schön.",
  "⭐ Vergiss nicht, wie besonders du bist ❤️",
  "⭐ Ich freue mich darauf, dich wiederzusehen.",
  "⭐ Du bist mehr wert, als du denkst ✨",
  "⭐ Irgendwo denkt jemand gerade an dich 🌙",
];

function Stars({ count = 120, className = "" }: { count?: number; className?: string }) {
  const stars = Array.from({ length: count }, (_, i) => ({
    id: i,
    top: Math.random() * 100,
    left: Math.random() * 100,
    size: Math.random() * 2 + 0.5,
    delay: Math.random() * 4,
    duration: Math.random() * 3 + 2,
  }));
  return (
    <div className={`pointer-events-none absolute inset-0 overflow-hidden ${className}`}>
      {stars.map((s) => (
        <span
          key={s.id}
          className="absolute rounded-full bg-white"
          style={{
            top: `${s.top}%`,
            left: `${s.left}%`,
            width: `${s.size}px`,
            height: `${s.size}px`,
            opacity: 0.8,
            animation: `twinkle ${s.duration}s ease-in-out ${s.delay}s infinite`,
            boxShadow: "0 0 6px rgba(255,255,255,0.8)",
          }}
        />
      ))}
    </div>
  );
}

function Petals() {
  const petals = Array.from({ length: 14 }, (_, i) => i);
  return (
    <div className="pointer-events-none absolute inset-0 overflow-hidden">
      {petals.map((i) => (
        <span
          key={i}
          className="absolute"
          style={{
            top: `-10%`,
            left: `${Math.random() * 100}%`,
            width: "14px",
            height: "14px",
            borderRadius: "60% 40% 60% 40%",
            background: "linear-gradient(135deg, #ff6b9d, #c44569)",
            animation: `fall ${6 + Math.random() * 5}s linear ${Math.random() * 4}s infinite`,
            opacity: 0.85,
          }}
        />
      ))}
    </div>
  );
}

function Rose({ size = 180 }: { size?: number }) {
  return (
    <div className="relative" style={{ width: size, height: size * 1.5 }}>
      <svg viewBox="0 0 200 300" className="h-full w-full drop-shadow-[0_0_40px_rgba(255,90,140,0.55)]">
        <defs>
          <radialGradient id="petalCore" cx="50%" cy="55%" r="60%">
            <stop offset="0%" stopColor="#ffd4e0" />
            <stop offset="35%" stopColor="#ff6b8f" />
            <stop offset="75%" stopColor="#b81842" />
            <stop offset="100%" stopColor="#4a0413" />
          </radialGradient>
          <radialGradient id="petalOuter" cx="50%" cy="35%" r="70%">
            <stop offset="0%" stopColor="#ff8caa" />
            <stop offset="55%" stopColor="#c81f4a" />
            <stop offset="100%" stopColor="#3d0210" />
          </radialGradient>
          <radialGradient id="petalHighlight" cx="45%" cy="30%" r="45%">
            <stop offset="0%" stopColor="rgba(255,220,230,0.9)" />
            <stop offset="100%" stopColor="rgba(255,220,230,0)" />
          </radialGradient>
          <linearGradient id="stemGrad" x1="0" x2="0" y1="0" y2="1">
            <stop offset="0%" stopColor="#3d7a42" />
            <stop offset="50%" stopColor="#1f4a24" />
            <stop offset="100%" stopColor="#0d2812" />
          </linearGradient>
          <radialGradient id="leafGrad" cx="30%" cy="30%">
            <stop offset="0%" stopColor="#5aa05f" />
            <stop offset="70%" stopColor="#256b2c" />
            <stop offset="100%" stopColor="#0f3315" />
          </radialGradient>
          <filter id="softGlow" x="-20%" y="-20%" width="140%" height="140%">
            <feGaussianBlur stdDeviation="2.5" result="b" />
            <feMerge>
              <feMergeNode in="b" />
              <feMergeNode in="SourceGraphic" />
            </feMerge>
          </filter>
        </defs>

        <path d="M100 285 Q92 220 100 160 Q104 140 100 120" stroke="url(#stemGrad)" strokeWidth="4.5" fill="none" strokeLinecap="round" />
        <path d="M97 240 l-6 -3 l6 -1 z" fill="#1f4a24" />
        <path d="M103 215 l6 -3 l-6 -1 z" fill="#1f4a24" />
        <path d="M98 190 l-5 -2 l5 -1 z" fill="#1f4a24" />

        <g fill="url(#leafGrad)">
          <path d="M100 210 Q65 195 45 210 Q55 230 85 225 Q98 220 100 210 Z" />
          <path d="M45 210 Q65 212 85 225" stroke="#0f3315" strokeWidth="0.8" fill="none" opacity="0.6" />
          <path d="M100 235 Q135 220 158 238 Q145 258 115 250 Q102 245 100 235 Z" />
          <path d="M158 238 Q135 240 115 250" stroke="#0f3315" strokeWidth="0.8" fill="none" opacity="0.6" />
        </g>

        <g fill="url(#leafGrad)">
          <path d="M100 145 Q85 140 82 122 Q92 130 100 130 Z" />
          <path d="M100 145 Q115 140 118 122 Q108 130 100 130 Z" />
        </g>

        <g style={{ transformOrigin: "100px 95px", animation: "bloom 3s ease-out forwards" }} filter="url(#softGlow)">
          <path d="M100 145 Q55 130 45 90 Q50 45 95 40 Q100 55 100 95 Z" fill="url(#petalOuter)" />
          <path d="M100 145 Q145 130 155 90 Q150 45 105 40 Q100 55 100 95 Z" fill="url(#petalOuter)" />
          <path d="M55 100 Q40 60 75 35 Q95 45 100 90 Z" fill="url(#petalOuter)" opacity="0.95" />
          <path d="M145 100 Q160 60 125 35 Q105 45 100 90 Z" fill="url(#petalOuter)" opacity="0.95" />

          <path d="M100 130 Q65 118 62 85 Q75 60 100 62 Q100 90 100 100 Z" fill="url(#petalCore)" />
          <path d="M100 130 Q135 118 138 85 Q125 60 100 62 Q100 90 100 100 Z" fill="url(#petalCore)" />
          <path d="M75 108 Q68 78 90 65 Q100 78 100 100 Z" fill="url(#petalCore)" opacity="0.9" />
          <path d="M125 108 Q132 78 110 65 Q100 78 100 100 Z" fill="url(#petalCore)" opacity="0.9" />

          <path d="M100 115 Q82 108 82 92 Q90 82 100 88 Q100 100 100 108 Z" fill="url(#petalCore)" />
          <path d="M100 115 Q118 108 118 92 Q110 82 100 88 Q100 100 100 108 Z" fill="url(#petalCore)" />

          <path d="M100 105 Q90 100 92 90 Q100 88 100 95 Z" fill="#4a0818" />
          <path d="M100 105 Q110 100 108 90 Q100 88 100 95 Z" fill="#3a0512" />
          <ellipse cx="100" cy="94" rx="4" ry="6" fill="#2a0208" />

          <ellipse cx="85" cy="70" rx="14" ry="22" fill="url(#petalHighlight)" opacity="0.6" transform="rotate(-25 85 70)" />
        </g>
      </svg>
    </div>
  );
}

function Globe() {
  return (
    <div className="relative mx-auto" style={{ width: 260, height: 260 }}>
      <svg viewBox="0 0 260 260" className="h-full w-full drop-shadow-[0_0_40px_rgba(100,180,255,0.35)]">
        <defs>
          <radialGradient id="ocean" cx="35%" cy="30%" r="75%">
            <stop offset="0%" stopColor="#7ec8ff" />
            <stop offset="35%" stopColor="#3479d4" />
            <stop offset="75%" stopColor="#0f3a7a" />
            <stop offset="100%" stopColor="#04102e" />
          </radialGradient>
          <radialGradient id="atmo" cx="50%" cy="50%" r="50%">
            <stop offset="70%" stopColor="rgba(120,190,255,0)" />
            <stop offset="88%" stopColor="rgba(140,200,255,0.35)" />
            <stop offset="100%" stopColor="rgba(140,200,255,0)" />
          </radialGradient>
          <radialGradient id="spec" cx="28%" cy="22%" r="30%">
            <stop offset="0%" stopColor="rgba(255,255,255,0.55)" />
            <stop offset="100%" stopColor="rgba(255,255,255,0)" />
          </radialGradient>
          <radialGradient id="shade" cx="75%" cy="75%" r="65%">
            <stop offset="0%" stopColor="rgba(0,0,0,0)" />
            <stop offset="70%" stopColor="rgba(0,0,0,0.25)" />
            <stop offset="100%" stopColor="rgba(0,0,0,0.7)" />
          </radialGradient>
          <linearGradient id="landGrad" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0%" stopColor="#6db56f" />
            <stop offset="60%" stopColor="#2f7a3a" />
            <stop offset="100%" stopColor="#1a4a22" />
          </linearGradient>
          <linearGradient id="lineGrad" x1="0" x2="1">
            <stop offset="0%" stopColor="#ffe08a" />
            <stop offset="50%" stopColor="#ffb0d0" />
            <stop offset="100%" stopColor="#ff6b9d" />
          </linearGradient>
          <clipPath id="globeClip">
            <circle cx="130" cy="130" r="100" />
          </clipPath>
        </defs>

        <circle cx="130" cy="130" r="118" fill="url(#atmo)" />
        <circle cx="130" cy="130" r="100" fill="url(#ocean)" />

        <g clipPath="url(#globeClip)">
          <g stroke="rgba(180,220,255,0.12)" strokeWidth="0.5" fill="none">
            <ellipse cx="130" cy="130" rx="100" ry="30" />
            <ellipse cx="130" cy="130" rx="100" ry="60" />
            <ellipse cx="130" cy="130" rx="100" ry="90" />
            <ellipse cx="130" cy="130" rx="30" ry="100" />
            <ellipse cx="130" cy="130" rx="60" ry="100" />
            <ellipse cx="130" cy="130" rx="90" ry="100" />
          </g>

          <g fill="url(#landGrad)">
            <path d="M118 78 Q135 72 148 82 Q158 88 156 100 Q150 108 140 106 Q128 108 122 100 Q114 92 118 78 Z" />
            <path d="M140 68 Q148 62 152 72 Q150 82 144 80 Q138 76 140 68 Z" />
            <path d="M135 108 Q152 112 158 130 Q160 155 148 172 Q138 182 130 172 Q122 155 126 132 Q128 116 135 108 Z" />
            <path d="M160 92 Q195 88 210 108 Q205 128 180 128 Q168 122 160 110 Q156 100 160 92 Z" />
            <path d="M195 128 Q205 132 200 148 Q192 152 190 140 Q188 132 195 128 Z" />
            <path d="M75 100 Q85 95 92 112 Q90 135 78 150 Q68 145 70 125 Q68 108 75 100 Z" />
            <path d="M78 158 Q90 162 96 180 Q92 200 82 198 Q72 188 74 172 Q74 162 78 158 Z" />
          </g>

          <g fill="rgba(255,255,255,0.18)">
            <ellipse cx="105" cy="90" rx="22" ry="4" />
            <ellipse cx="170" cy="150" rx="28" ry="5" />
            <ellipse cx="90" cy="170" rx="18" ry="3" />
          </g>

          <circle cx="130" cy="130" r="100" fill="url(#shade)" />
          <circle cx="130" cy="130" r="100" fill="url(#spec)" />
        </g>

        <circle cx="130" cy="130" r="100" fill="none" stroke="rgba(180,220,255,0.35)" strokeWidth="0.8" />

        <g>
          <circle cx="138" cy="95" r="8" fill="rgba(255,224,138,0.25)">
            <animate attributeName="r" values="6;14;6" dur="2.4s" repeatCount="indefinite" />
            <animate attributeName="opacity" values="0.5;0;0.5" dur="2.4s" repeatCount="indefinite" />
          </circle>
          <circle cx="138" cy="95" r="3" fill="#ffe08a" stroke="#fff6d5" strokeWidth="0.6" />
        </g>

        <g>
          <circle cx="152" cy="100" r="8" fill="rgba(255,107,157,0.25)">
            <animate attributeName="r" values="6;14;6" dur="2.4s" begin="1.2s" repeatCount="indefinite" />
            <animate attributeName="opacity" values="0.5;0;0.5" dur="2.4s" begin="1.2s" repeatCount="indefinite" />
          </circle>
          <circle cx="152" cy="100" r="3" fill="#ff6b9d" stroke="#ffd5e5" strokeWidth="0.6" />
        </g>

        <path d="M138 95 Q145 72 152 100" stroke="url(#lineGrad)" strokeWidth="1.6" fill="none" strokeLinecap="round" strokeDasharray="3 4">
          <animate attributeName="stroke-dashoffset" values="0;-14" dur="1.4s" repeatCount="indefinite" />
        </path>
        <circle r="2.5" fill="#fff">
          <animateMotion dur="3s" repeatCount="indefinite" path="M138 95 Q145 72 152 100" />
          <animate attributeName="opacity" values="0;1;0" dur="3s" repeatCount="indefinite" />
        </circle>

        <text x="118" y="90" fontSize="7" fill="rgba(255,246,213,0.75)" fontFamily="serif" letterSpacing="1">DE</text>
        <text x="156" y="112" fontSize="7" fill="rgba(255,213,229,0.85)" fontFamily="serif" letterSpacing="1">MD</text>
      </svg>
    </div>
  );
}

function Experience() {
  const [scene, setScene] = useState<Scene>("intro");
  const [introStep, setIntroStep] = useState(0);
  const [globeStep, setGlobeStep] = useState(0);
  const [roseStep, setRoseStep] = useState(0);
  const [messageStep, setMessageStep] = useState(0);
  const [missStep, setMissStep] = useState(0);
  const [whyStep, setWhyStep] = useState(0);
  const [surpriseFound, setSurpriseFound] = useState(false);
  const [surpriseMsg, setSurpriseMsg] = useState<string | null>(null);
  const timers = useRef<number[]>([]);

  const clearTimers = () => {
    timers.current.forEach((t) => clearTimeout(t));
    timers.current = [];
  };
  useEffect(() => () => clearTimers(), []);

  const schedule = (fn: () => void, ms: number) => {
    const id = window.setTimeout(fn, ms);
    timers.current.push(id);
  };

  const startJourney = () => {
    setIntroStep(1);
    schedule(() => setScene("globe"), 3500);
  };

  useEffect(() => {
    if (scene === "globe") {
      setGlobeStep(0);
      schedule(() => setGlobeStep(1), 1200);
      schedule(() => setGlobeStep(2), 4200);
      schedule(() => setScene("rose"), 7500);
    }
    if (scene === "rose") {
      setRoseStep(0);
      schedule(() => setRoseStep(1), 1500);
      schedule(() => setRoseStep(2), 4000);
      schedule(() => setScene("hub"), 7500);
    }
    if (scene === "message") {
      setMessageStep(0);
      schedule(() => setMessageStep(1), 800);
      schedule(() => setMessageStep(2), 3200);
      schedule(() => setMessageStep(3), 5800);
      schedule(() => setMessageStep(4), 8400);
    }
    if (scene === "miss") {
      setMissStep(0);
      schedule(() => setMissStep(1), 1200);
      schedule(() => setMissStep(2), 3600);
      schedule(() => setMissStep(3), 6000);
    }
    if (scene === "why-rose") {
      setWhyStep(0);
      schedule(() => setWhyStep(1), 1500);
      schedule(() => setWhyStep(2), 3800);
      schedule(() => setWhyStep(3), 6200);
    }
    if (scene === "surprise") {
      setSurpriseFound(false);
      setSurpriseMsg(null);
    }
    return clearTimers;
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [scene]);

  const goHub = () => {
    clearTimers();
    setScene("hub");
  };

  return (
    <>
      <style>{`
        @keyframes twinkle { 0%,100%{opacity:.2} 50%{opacity:1} }
        @keyframes fall {
          0% { transform: translateY(-10vh) rotate(0deg); opacity: 0; }
          10% { opacity: 1; }
          100% { transform: translateY(110vh) rotate(720deg); opacity: 0; }
        }
        @keyframes bloom {
          0% { transform: scale(0); opacity: 0; }
          100% { transform: scale(1); opacity: 1; }
        }
        @keyframes floaty {
          0%,100% { transform: translateY(0); }
          50% { transform: translateY(-10px); }
        }
        @keyframes zoomGalaxy {
          0% { transform: scale(1); filter: blur(0); }
          100% { transform: scale(3.5); filter: blur(2px); }
        }
        @keyframes sunsetIn {
          0% { opacity: 0; }
          100% { opacity: 1; }
        }
        @keyframes riseUp {
          0% { opacity: 0; transform: translateY(20px); }
          100% { opacity: 1; transform: translateY(0); }
        }
        @keyframes pulseGlow {
          0%,100% { box-shadow: 0 0 20px rgba(255,255,255,.4); }
          50% { box-shadow: 0 0 40px rgba(255,255,255,.9); }
        }
        @keyframes moonRise {
          0% { transform: translateY(80px); opacity: 0; }
          100% { transform: translateY(0); opacity: 1; }
        }
        @keyframes drawHeart {
          0% { stroke-dashoffset: 1000; }
          100% { stroke-dashoffset: 0; }
        }
        .fade-in { animation: riseUp 1.2s ease-out both; }
      `}</style>

      <main className="relative min-h-screen w-full overflow-hidden font-serif text-white" style={{ background: "#000" }}>
        {scene === "intro" && (
          <section
            className="relative flex min-h-screen cursor-pointer flex-col items-center justify-center px-6 text-center"
            style={{
              background:
                introStep === 0
                  ? "radial-gradient(ellipse at center, #0a0a2e 0%, #000 70%)"
                  : "radial-gradient(ellipse at center, #4a1a5c 0%, #1a0530 50%, #000 100%)",
              transition: "background 3s ease",
            }}
            onClick={introStep === 0 ? startJourney : undefined}
          >
            <div style={introStep >= 1 ? { animation: "zoomGalaxy 3.5s ease-in forwards" } : {}}>
              <Stars count={introStep >= 1 ? 200 : 100} />
            </div>
            {introStep === 0 && (
              <div className="fade-in relative z-10">
                <h1 className="mb-6 text-3xl font-light tracking-wide sm:text-4xl md:text-5xl" style={{ textShadow: "0 0 30px rgba(255,180,220,.5)" }}>
                  Eine kleine Überraschung für dich <span className="text-pink-300">❤️</span>
                </h1>
                <p className="mt-8 text-sm tracking-[0.3em] text-white/70 uppercase" style={{ animation: "twinkle 2s ease-in-out infinite" }}>
                  Tippe, um zu beginnen
                </p>
              </div>
            )}
          </section>
        )}

        {scene === "globe" && (
          <section
            className="relative flex min-h-screen flex-col items-center justify-center px-6 text-center"
            style={{ background: "linear-gradient(180deg, #ff8a5c 0%, #d94b7a 40%, #6b2a7a 75%, #1a0530 100%)" }}
          >
            <Stars count={80} />
            <div className="fade-in relative z-10" style={{ animation: "floaty 6s ease-in-out infinite" }}>
              <Globe />
            </div>
            <div className="relative z-10 mt-8 min-h-[6rem] max-w-md">
              {globeStep >= 1 && (
                <p key="g1" className="fade-in text-lg sm:text-xl font-light" style={{ textShadow: "0 2px 20px rgba(0,0,0,.6)" }}>
                  „Auch wenn gerade Kilometer zwischen uns liegen…"
                </p>
              )}
              {globeStep >= 2 && (
                <p key="g2" className="fade-in mt-6 text-lg sm:text-xl font-light" style={{ textShadow: "0 2px 20px rgba(0,0,0,.6)" }}>
                  „Manchmal kann ein kleiner Gedanke trotzdem ganz nah sein."
                </p>
              )}
            </div>
          </section>
        )}

        {scene === "rose" && (
          <section
            className="relative flex min-h-screen flex-col items-center justify-end px-6 pb-16 text-center"
            style={{ background: "linear-gradient(180deg, #2a0a3e 0%, #4a1338 50%, #1a0812 100%)" }}
          >
            <Stars count={60} />
            <div className="relative z-10 mb-8">
              <Rose size={200} />
            </div>
            <div className="relative z-10 min-h-[8rem] max-w-md">
              {roseStep >= 1 && (
                <p key="r1" className="fade-in text-lg sm:text-xl font-light italic">
                  „Manchmal braucht es keine großen Dinge…"
                </p>
              )}
              {roseStep >= 2 && (
                <p key="r2" className="fade-in mt-4 text-lg sm:text-xl font-light italic">
                  „Manchmal reicht eine kleine Geste, um jemandem zu zeigen, dass man an ihn denkt."
                </p>
              )}
            </div>
          </section>
        )}

        {scene === "hub" && (
          <section className="relative flex min-h-screen flex-col items-center justify-center px-6 text-center" style={{ background: "radial-gradient(ellipse at center, #2a0a4a 0%, #0a0520 60%, #000 100%)" }}>
            <Stars count={150} />
            <h2 className="fade-in relative z-10 mb-12 text-2xl font-light tracking-wide sm:text-3xl">Deine kleine Galaxie ✨</h2>
            <div className="relative z-10 grid grid-cols-2 gap-6 sm:gap-10">
              {[
                { key: "message", icon: "❤️", label: "Eine Nachricht für dich", delay: "0s" },
                { key: "miss", icon: "🌙", label: "Wenn du mich vermisst", delay: "1s" },
                { key: "why-rose", icon: "🌹", label: "Warum diese Rose", delay: "2s" },
                { key: "surprise", icon: "✨", label: "Eine kleine Überraschung", delay: "1.5s" },
              ].map((s) => (
                <button
                  key={s.key}
                  onClick={() => setScene(s.key as Scene)}
                  className="group flex flex-col items-center gap-3 rounded-2xl bg-white/5 p-6 backdrop-blur-sm transition-all hover:scale-110 hover:bg-white/10"
                  style={{ animation: `floaty 5s ease-in-out ${s.delay} infinite` }}
                >
                  <span className="text-5xl transition-transform group-hover:scale-125" style={{ filter: "drop-shadow(0 0 15px rgba(255,200,230,.6))" }}>
                    {s.icon}
                  </span>
                  <span className="text-xs font-light tracking-wide text-white/80 sm:text-sm">{s.label}</span>
                </button>
              ))}
            </div>
            <button
              onClick={() => setScene("finale")}
              className="absolute bottom-8 left-1/2 z-20 -translate-x-1/2 rounded-full border border-white/30 bg-white/5 px-6 py-2 text-xs tracking-[0.25em] text-white/80 uppercase backdrop-blur transition hover:bg-white/15"
            >
              Zurück ins Universum 🌌
            </button>
          </section>
        )}

        {scene === "message" && (
          <section className="relative flex min-h-screen flex-col items-center justify-center px-6 text-center" style={{ background: "radial-gradient(ellipse at center, #5a1a4a 0%, #1a0518 70%, #000 100%)" }}>
            <Stars count={80} />
            <div className="pointer-events-none absolute inset-0">
              {Array.from({ length: 20 }).map((_, i) => (
                <span key={i} className="absolute text-pink-300" style={{ top: `${Math.random() * 100}%`, left: `${Math.random() * 100}%`, animation: `floaty ${3 + Math.random() * 3}s ease-in-out infinite`, opacity: 0.6 }}>
                  ✦
                </span>
              ))}
            </div>
            <div className="relative z-10 w-full max-w-md rounded-3xl border border-white/20 bg-gradient-to-br from-pink-900/40 to-purple-900/40 p-8 shadow-2xl backdrop-blur-md" style={{ animation: "riseUp 1s ease-out" }}>
              <div className="mb-6 text-6xl" style={{ animation: "floaty 3s ease-in-out infinite" }}>❤️</div>
              <div className="space-y-5 text-left">
                {messageStep >= 1 && (
                  <p className="fade-in text-lg font-light leading-relaxed">
                    Hey V ❤️<br />ich wollte dir einfach eine kleine Freude machen.
                  </p>
                )}
                {messageStep >= 2 && (
                  <p className="fade-in text-base font-light leading-relaxed text-white/90">
                    Nicht, weil es einen besonderen Anlass braucht, sondern weil du mir wichtig bist.
                  </p>
                )}
                {messageStep >= 3 && (
                  <p className="fade-in text-base font-light italic leading-relaxed text-white/85">
                    Manchmal sind es die kleinen Dinge, die zeigen, dass jemand an dich denkt.
                  </p>
                )}
                {messageStep >= 4 && (
                  <p className="fade-in text-base font-light leading-relaxed text-pink-200">
                    Danke, dass du ein Teil meines Lebens geworden bist ❤️
                  </p>
                )}
              </div>
            </div>
            <BackButton onClick={goHub} />
          </section>
        )}

        {scene === "miss" && (
          <section className="relative flex min-h-screen flex-col items-center justify-center px-6 text-center" style={{ background: "linear-gradient(180deg, #000 0%, #050a2a 60%, #0a0f3a 100%)" }}>
            <Stars count={250} />
            <div className="relative z-10 mb-8" style={{ animation: "moonRise 3s ease-out" }}>
              <div className="relative h-32 w-32 rounded-full" style={{ background: "radial-gradient(circle at 35% 35%, #fff8e0, #ded4a8 60%, #a89b6a 100%)", boxShadow: "0 0 80px rgba(255,240,200,.5), inset -20px -20px 40px rgba(0,0,0,.3)", animation: "pulseGlow 4s ease-in-out infinite" }} />
            </div>
            <div className="relative z-10 min-h-[10rem] max-w-md space-y-5">
              {missStep >= 1 && <p className="fade-in text-lg font-light">„Falls du irgendwann einen Moment hast, in dem du mich vermisst…"</p>}
              {missStep >= 2 && <p className="fade-in text-lg font-light">„Denk daran, dass irgendwo jemand gerade auch an dich denkt."</p>}
              {missStep >= 3 && (
                <>
                  <p className="fade-in text-base font-light text-white/85">„Entfernung bedeutet nur, dass zwei Menschen nicht am selben Ort sind."</p>
                  <p className="fade-in text-base font-light text-pink-200">„Nicht, dass sie sich weniger wichtig sind. ❤️"</p>
                </>
              )}
            </div>
            <BackButton onClick={goHub} />
          </section>
        )}

        {scene === "why-rose" && (
          <section className="relative flex min-h-screen flex-col items-center justify-center px-6 text-center" style={{ background: "linear-gradient(180deg, #2a0a2a 0%, #4a1030 60%, #1a0510 100%)" }}>
            <Petals />
            <Stars count={40} />
            <div className="relative z-10 mb-6">
              <Rose size={160} />
            </div>
            <div className="relative z-10 min-h-[10rem] max-w-md space-y-4">
              {whyStep >= 1 && <p className="fade-in text-lg font-light italic">„Eine Rose hält nicht ewig…"</p>}
              {whyStep >= 2 && <p className="fade-in text-lg font-light">„Aber die Bedeutung dahinter kann bleiben."</p>}
              {whyStep >= 3 && (
                <>
                  <p className="fade-in text-base font-light text-white/85">„Ich wollte dir nicht einfach Blumen schicken."</p>
                  <p className="fade-in text-base font-light text-white/85">„Ich wollte dir ein kleines Zeichen geben, dass ich an dich gedacht habe."</p>
                  <p className="fade-in mt-3 text-base font-light text-pink-200">„Diese Rose ist ein kleiner Gruß von mir zu dir 🌹"</p>
                </>
              )}
            </div>
            <BackButton onClick={goHub} />
          </section>
        )}

        {scene === "surprise" && (
          <section className="relative flex min-h-screen flex-col items-center justify-center px-6 text-center" style={{ background: "#000" }}>
            {!surpriseFound ? (
              <button
                onClick={() => setSurpriseFound(true)}
                aria-label="Lichtpunkt"
                className="relative h-6 w-6 rounded-full bg-white"
                style={{ boxShadow: "0 0 40px 10px rgba(255,255,255,.8)", animation: "pulseGlow 2s ease-in-out infinite" }}
              />
            ) : (
              <div className="fade-in relative z-10 max-w-md space-y-8">
                <Stars count={100} />
                <h3 className="text-2xl font-light">Du hast den geheimen Bereich gefunden ✨</h3>
                <p className="text-sm font-light text-white/70">Tippe einen Stern und empfange eine kleine Botschaft.</p>
                <div className="flex flex-wrap justify-center gap-4">
                  {surpriseMessages.map((m, i) => (
                    <button
                      key={i}
                      onClick={() => setSurpriseMsg(m)}
                      className="text-3xl transition-transform hover:scale-125"
                      style={{ animation: `floaty ${2 + i * 0.3}s ease-in-out infinite`, filter: "drop-shadow(0 0 10px rgba(255,255,200,.7))" }}
                    >
                      ⭐
                    </button>
                  ))}
                </div>
                {surpriseMsg && (
                  <p key={surpriseMsg} className="fade-in rounded-2xl border border-white/20 bg-white/5 p-5 text-lg font-light backdrop-blur">
                    {surpriseMsg}
                  </p>
                )}
              </div>
            )}
            <BackButton onClick={goHub} />
            {!surpriseFound && (
              <p className="absolute bottom-24 text-xs tracking-[0.3em] text-white/40 uppercase">Finde den Lichtpunkt</p>
            )}
          </section>
        )}

        {scene === "finale" && (
          <section className="relative flex min-h-screen flex-col items-center justify-center px-6 text-center" style={{ background: "radial-gradient(ellipse at center, #3a0a5a 0%, #0a0520 60%, #000 100%)" }}>
            <Stars count={200} />
            <div className="relative z-10 mb-8">
              <svg viewBox="0 0 200 180" className="h-40 w-40">
                <defs>
                  <linearGradient id="heartGrad" x1="0" x2="1" y1="0" y2="1">
                    <stop offset="0%" stopColor="#ff9ec4" />
                    <stop offset="100%" stopColor="#c44569" />
                  </linearGradient>
                </defs>
                <path
                  d="M100 160 C 40 120, 20 70, 50 45 C 75 25, 100 50, 100 70 C 100 50, 125 25, 150 45 C 180 70, 160 120, 100 160 Z"
                  fill="none"
                  stroke="url(#heartGrad)"
                  strokeWidth="2"
                  strokeDasharray="1000"
                  style={{ animation: "drawHeart 3s ease-out forwards" }}
                />
                {Array.from({ length: 24 }).map((_, i) => {
                  const angle = (i / 24) * Math.PI * 2;
                  const x = 100 + Math.cos(angle) * 55;
                  const y = 85 + Math.sin(angle) * 45;
                  return <circle key={i} cx={x} cy={y} r="1.5" fill="#fff" style={{ animation: `twinkle ${2 + (i % 3)}s ease-in-out ${i * 0.1}s infinite` }} />;
                })}
              </svg>
            </div>
            <div className="relative z-10 mb-4">
              <Rose size={110} />
            </div>
            <div className="relative z-10 max-w-md space-y-4">
              <p className="fade-in text-xl font-light italic">„Manche Menschen sind wie Sterne."</p>
              <p className="fade-in text-lg font-light">„Man sieht sie nicht immer, aber sie bringen Licht ins Leben."</p>
              <p className="fade-in mt-6 text-xl font-light text-pink-200">Danke, dass es dich gibt ❤️</p>
            </div>
            <button
              onClick={() => {
                setScene("intro");
                setIntroStep(0);
              }}
              className="mt-10 rounded-full border border-white/30 bg-white/5 px-6 py-2 text-xs tracking-[0.25em] text-white/70 uppercase backdrop-blur hover:bg-white/15"
            >
              Von vorne beginnen
            </button>
          </section>
        )}
      </main>
    </>
  );
}

function BackButton({ onClick }: { onClick: () => void }) {
  return (
    <button
      onClick={onClick}
      className="absolute top-6 left-6 z-20 rounded-full border border-white/20 bg-white/5 px-4 py-2 text-xs tracking-wider text-white/70 backdrop-blur transition hover:bg-white/15"
    >
      ← zurück
    </button>
  );
}
