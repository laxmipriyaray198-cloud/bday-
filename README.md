# bday-
import React, { useEffect, useMemo, useRef, useState } from "react"; import { motion, AnimatePresence } from "framer-motion"; import Confetti from "react-confetti"; import { Gift, Music, Music2, PartyPopper, Sparkles, Heart, Camera, MessageCircleHeart, TimerReset } from "lucide-react"; import { Button } from "@/components/ui/button"; import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

// ----- Utility: simple typewriter effect ----- function useTypewriter(text, speed = 40, start = false) { const [out, setOut] = useState(""); useEffect(() => { if (!start) return; setOut(""); let i = 0; const id = setInterval(() => { setOut((prev) => prev + text[i]); i += 1; if (i >= text.length) clearInterval(id); }, speed); return () => clearInterval(id); }, [text, speed, start]); return out; }

// ----- Fireworks Canvas (lightweight) ----- function Fireworks({ run }) { const ref = useRef(null); useEffect(() => { if (!run) return; const canvas = ref.current; const ctx = canvas.getContext("2d"); let w = (canvas.width = window.innerWidth); let h = (canvas.height = window.innerHeight); const TAU = Math.PI * 2;

const rand = (min, max) => Math.random() * (max - min) + min;
const particles = [];

function shoot(x = rand(0.2 * w, 0.8 * w), y = rand(0.1 * h, 0.4 * h)) {
  const count = 60;
  for (let i = 0; i < count; i++) {
    particles.push({
      x,
      y,
      vx: Math.cos((i / count) * TAU) * rand(1, 4),
      vy: Math.sin((i / count) * TAU) * rand(1, 4),
      life: rand(40, 80),
      age: 0,
    });
  }
}

let frame = 0;
let raf;
const onResize = () => {
  w = canvas.width = window.innerWidth;
  h = canvas.height = window.innerHeight;
};
window.addEventListener("resize", onResize);

function tick() {
  raf = requestAnimationFrame(tick);
  ctx.clearRect(0, 0, w, h);

  // occasional launch
  if (frame % 35 === 0) shoot();
  frame++;

  particles.forEach((p, i) => {
    p.x += p.vx;
    p.y += p.vy;
    p.vy += 0.02; // gravity
    p.age++;
    ctx.globalAlpha = Math.max(1 - p.age / p.life, 0);
    ctx.beginPath();
    ctx.arc(p.x, p.y, 2, 0, TAU);
    ctx.fill();
    if (p.age >= p.life) particles.splice(i, 1);
  });
}

tick();
return () => {
  cancelAnimationFrame(raf);
  window.removeEventListener("resize", onResize);
};
}, [run]);

return ( ); }

// ----- Floating balloons background ----- function Balloons({ count = 10 }) { const balloons = useMemo(() => new Array(count).fill(0).map((_, i) => ({ id: i, left: Math.random() * 100, delay: Math.random() * 5, scale: 0.8 + Math.random() * 0.6, duration: 8 + Math.random() * 8, })), [count]);

return (

{balloons.map(b => ( <motion.div key={b.id} initial={{ y: 50 }} animate={{ y: ["100%", "-20%"], rotate: [0, 10, -10, 0] }} transition={{ repeat: Infinity, duration: b.duration, delay: b.delay }} className="absolute bottom-0" style={{ left: ${b.left}%, scale: b.scale }} >
</motion.div> ))}
); }
// ----- Memory gallery card ----- function Gallery({ images = [] }) { if (!images.length) return null; return ( Favorite Memories

{images.map((src, i) => ( <motion.img key={i} src={src} alt={memory-${i}} className="w-full h-28 md:h-36 object-cover rounded-xl shadow" whileHover={{ scale: 1.03 }} /> ))}
); }
// ----- Wish notes card ----- function Wishes({ notes = [] }) { if (!notes.length) return null; return ( Little Notes

{notes.map((n, i) => ( <motion.div key={i} className="p-4 rounded-2xl bg-white shadow" initial={{ opacity: 0, y: 10 }} whileInView={{ opacity: 1, y: 0 }}>
{n}

</motion.div> ))}
); }
// ----- Countdown badge ----- function Countdown({ target }) { const [now, setNow] = useState(Date.now()); useEffect(() => { const id = setInterval(() => setNow(Date.now()), 1000); return () => clearInterval(id); }, []); const diff = Math.max(0, target - now); const s = Math.floor(diff / 1000) % 60; const m = Math.floor(diff / (1000 * 60)) % 60; const h = Math.floor(diff / (1000 * 60 * 60)) % 24; const d = Math.floor(diff / (1000 * 60 * 60 * 24)); return (

{d}d {h}h {m}m {s}s
); }
// ----- Main Site ----- export default function BirthdaySurpriseSite() { const [revealed, setRevealed] = useState(false); const [muted, setMuted] = useState(true); const [recipient] = useState("Sweetu ♥️"); const [playReady, setPlayReady] = useState(false); const audioRef = useRef(null);

const headline = useTypewriter(Happy Birthday, ${recipient}!, 50, revealed); const sub = useTypewriter("Wishing you joy, laughter, and a year full of adventures.", 20, revealed);

useEffect(() => { if (revealed && audioRef.current && !muted) { audioRef.current.currentTime = 0; audioRef.current.play().catch(() => {}); } }, [revealed, muted]);

const sampleImages = [ "https://images.unsplash.com/photo-1513151233558-d860c5398176?q=80&w=800&auto=format&fit=crop", "https://images.unsplash.com/photo-1530103862676-de8c9debad1d?q=80&w=800&auto=format&fit=crop", "https://images.unsplash.com/photo-1514525253161-7a46d19cd819?q=80&w=800&auto=format&fit=crop", "https://images.unsplash.com/photo-1541343672885-9be56236302e?q=80&w=800&auto=format&fit=crop", ];

const notes = [ "You light up every room you enter. ✨", "Here’s to more inside jokes and spontaneous trips!", "May your coffee be strong and your Mondays short.", "Thanks for being wonderfully, unapologetically you. ❤️", ];

const target = useMemo(() => Date.now() + 1000 * 60 * 60 * 24, []); // 24h from now

return (

  {/* Audio */}
  <audio
    ref={audioRef}
    src="https://cdn.pixabay.com/audio/2022/03/15/audio_22b0c10f6e.mp3" // royalty-free short jingle
    onCanPlay={() => setPlayReady(true)}
  />

  <div className="max-w-4xl mx-auto px-4 py-10 md:py-16">
    {/* Top bar */}
    <div className="flex items-center justify-between mb-6">
      <div className="flex items-center gap-2">
        <PartyPopper className="w-5"/>
        <span className="font-semibold">Birthday Surprise</span>
      </div>
      <div className="flex items-center gap-3">
        <Countdown target={target} />
        <div className="flex items-center gap-2 text-sm bg-white/70 px-3 py-1 rounded-full shadow">
          <Sparkles className="w-4"/>
          <span>for {recipient}</span>
        </div>
        <Button variant="ghost" size="sm" onClick={() => setMuted((m) => !m)} disabled={!playReady}>
          {muted ? <Music2 className="w-4"/> : <Music className="w-4"/>}
        </Button>
      </div>
    </div>

    {/* Hero / Envelope */}
    <div className="grid md:grid-cols-2 gap-6 items-center">
      <motion.div initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }}>
        <Card className="backdrop-blur bg-white/60 border-none shadow-2xl">
          <CardHeader>
            <CardTitle className="flex items-center gap-2"><Gift className="w-5"/> A little surprise…</CardTitle>
          </CardHeader>
          <CardContent>
            <p className="text-sm text-neutral-700 leading-relaxed mb-4">
              Click the button to open your birthday surprise. Confetti, fireworks, and a heartfelt message await! 🎉
            </p>
            <Button className="rounded-2xl" size="lg" onClick={() => setRevealed(true)} disabled={revealed}>
              {revealed ? "Opened" : "Open the Surprise"}
            </Button>
          </CardContent>
        </Card>
      </motion.div>

      <motion.div initial={{ scale: 0.96, opacity: 0 }} animate={{ scale: 1, opacity: 1 }} className="text-center">
        <div className="relative p-8 rounded-3xl bg-white/60 shadow-2xl">
          <AnimatePresence>
            {revealed ? (
              <motion.div key="revealed" initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} exit={{ opacity: 0 }}>
                <h1 className="text-3xl md:text-4xl font-extrabold tracking-tight">
                  {headline || ""}
                </h1>
                <p className="mt-3 text-base md:text-lg text-neutral-700 min-h-[3rem]">{sub || ""}</p>
                <div className="mt-4 flex items-center justify-center gap-3">
                  <div className="px-3 py-1 rounded-full bg-rose-100 text-rose-700 text-xs flex items-center gap-2 shadow">
                    <Heart className="w-4"/> You are loved
                  </div>
                  <div className="px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs shadow">Make a wish ✨</div>
                </div>
              </motion.div>
            ) : (
              <motion.div key="sealed" initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} exit={{ opacity: 0 }}>
                <div className="mx-auto w-44 h-28 bg-gradient-to-b from-rose-200 to-rose-300 rounded-xl shadow relative">
                  <div className="absolute -top-6 left-1/2 -translate-x-1/2 w-10 h-10 rounded-full bg-rose-400"/>
                  <div className="absolute top-2 left-1/2 -translate-x-1/2 text-white font-semibold">For You</div>
                </div>
                <p className="mt-3 text-sm text-neutral-700">Psst… press the button!</p>
              </motion.div>
            )}
          </AnimatePresence>
        </div>
      </motion.div>
    </div>

    {/* Revealed content */}
    <AnimatePresence>
      {revealed && (
        <motion.div initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} exit={{ opacity: 0 }} className="mt-8 space-y-6">
          <Gallery images={sampleImages} />
          <Wishes notes={notes} />
          <Card className="backdrop-blur bg-white/50 border-none shadow-xl">
            <CardHeader>
              <CardTitle className="flex items-center gap-2"><Sparkles className="w-5"/> How to use this page</CardTitle>
            </CardHeader>
            <CardContent className="text-sm text-neutral-700 space-y-2">
              <p>• This page is already set up for Sweetu ♥️. • Toggle music with the button. • Replace images/notes in code. • Deploy anywhere (Vercel/Netlify/GitHub Pages).</p>
            </CardContent>
          </Card>
        </motion.div>
      )}
    </AnimatePresence>
  </div>

  {/* Effects */}
  <AnimatePresence>{revealed && <Confetti width={window.innerWidth} height={window.innerHeight} recycle={false} numberOfPieces={300} />}</AnimatePresence>
  <Fireworks run={revealed} />
</div>
); }

