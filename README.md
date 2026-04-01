"use client";

import React, { useState, useEffect, useMemo } from "react";
import { motion, AnimatePresence } from "framer-motion";
import { 
  Sparkles, Target, Calendar, Video, TrendingUp, 
  RefreshCcw, Rocket, Zap, CheckCircle2, BarChart3, 
  Layers, MessageSquare, Flame
} from "lucide-react";
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

// --- Utility for Tailwind Classes ---
function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

// --- Types ---
type Category = "Food" | "Fitness" | "Fashion" | "Tech" | "Retail" | "General";

interface StrategyData {
  category: Category;
  analysis: string;
  audience: string;
  trends: string[];
  calendar: { day: string; hook: string; type: "Reel" | "Post" | "Story" }[];
  viralIdeas: string[];
  caption: string;
  hashtags: string;
  metrics: { label: string; value: string; color: string }[];
}

// --- Theme Configurations ---
const THEMES = {
  Food: "from-orange-500 via-red-500 to-amber-600",
  Fitness: "from-blue-600 via-cyan-500 to-emerald-500",
  Fashion: "from-pink-500 via-purple-500 to-indigo-600",
  Tech: "from-slate-700 via-blue-600 to-indigo-900",
  Retail: "from-yellow-400 via-orange-500 to-rose-500",
  General: "from-purple-600 via-violet-600 to-blue-600",
};

export default function AIMarketingStudio() {
  const [step, setStep] = useState<"hero" | "loading" | "dashboard">("hero");
  const [bizName, setBizName] = useState("");
  const [product, setProduct] = useState("");
  const [loadingText, setLoadingText] = useState("Initializing Neural Engine...");
  const [data, setData] = useState<StrategyData | null>(null);

  // --- Logic: Mock AI Generation ---
  const generateStrategy = () => {
    if (!bizName || !product) return;
    setStep("loading");

    const phases = [
      "Analyzing Brand Identity...",
      "Scraping Category Trends...",
      "Simulating Viral Reach...",
      "Building 7-Day Content Roadmap...",
      "Optimizing Growth Hacks..."
    ];

    phases.forEach((text, i) => {
      setTimeout(() => setLoadingText(text), i * 800);
    });

    setTimeout(() => {
      const input = (bizName + product).toLowerCase();
      let cat: Category = "General";
      if (input.match(/bake|food|cafe|restaurant|eat|sugar/)) cat = "Food";
      else if (input.match(/gym|fit|workout|coach|muscle/)) cat = "Fitness";
      else if (input.match(/cloth|wear|style|fashion|thrift/)) cat = "Fashion";
      else if (input.match(/app|software|tech|ai|code/)) cat = "Tech";
      else if (input.match(/shop|store|sell|buy/)) cat = "Retail";

      setData({
        category: cat,
        analysis: `${bizName} has high potential for visual storytelling. Your ${product} taps into current lifestyle-first consumer demands.`,
        audience: "Gen-Z & Millennial 'Aesthetic' seekers who value authenticity over ads.",
        trends: ["ASMR Process Videos", "POV: You found the hidden gem", "Day in the Life of a Founder"],
        calendar: [
          { day: "Mon", hook: "The 'Why' behind our brand", type: "Reel" },
          { day: "Tue", hook: "Pack an order with me", type: "Story" },
          { day: "Wed", hook: "Debunking a common myth", type: "Post" },
          { day: "Thu", hook: "Customer Spotlight / UGC", type: "Reel" },
          { day: "Fri", hook: "POV: You need this right now", type: "Reel" },
          { day: "Sat", hook: "Behind the scenes bloopers", type: "Story" },
          { day: "Sun", hook: "Weekly reset / Prep", type: "Post" },
        ],
        viralIdeas: [
          "The '3 reasons you're doing it wrong' hook",
          "Fast-cut aesthetic montage with trending Lo-Fi audio",
          "Interactive Poll: Which color do you prefer?"
        ],
        caption: `Finally found the perfect ${product}! 😭 No gatekeeping here, this is literally a game changer. Who else needs this in their life? 👇`,
        hashtags: `#${cat.toLowerCase()}life #smallbizcheck #viralreels #aesthetic #lifestyle #trending`,
        metrics: [
          { label: "Predicted Reach", value: "+145%", color: "text-emerald-400" },
          { label: "Engagement Rate", value: "8.2%", color: "text-blue-400" },
          { label: "Virality Score", value: "High", color: "text-orange-400" },
        ]
      });
      setStep("dashboard");
    }, 4500);
  };

  return (
    <div className="min-h-screen bg-[#050505] text-white overflow-x-hidden selection:bg-purple-500/30">
      {/* Dynamic Background Glow */}
      <div className="fixed inset-0 pointer-events-none">
        <div className={cn(
          "absolute -top-24 -left-24 w-96 h-96 rounded-full blur-[120px] opacity-20 transition-all duration-1000",
          data ? `bg-gradient-to-br ${THEMES[data.category]}` : "bg-purple-600"
        )} />
        <div className={cn(
          "absolute -bottom-24 -right-24 w-96 h-96 rounded-full blur-[120px] opacity-20 transition-all duration-1000",
          data ? `bg-gradient-to-br ${THEMES[data.category]}` : "bg-blue-600"
        )} />
      </div>

      <nav className="relative z-50 flex justify-between items-center px-6 py-8 max-w-7xl mx-auto">
        <div className="flex items-center gap-2 group cursor-pointer">
          <div className="bg-gradient-to-br from-purple-500 to-blue-600 p-2 rounded-xl">
            <Sparkles size={24} className="text-white" />
          </div>
          <h1 className="text-xl font-bold tracking-tighter">AI MARKETING STUDIO</h1>
        </div>
        <div className="hidden md:flex gap-6 text-sm font-medium text-slate-400">
          <span className="hover:text-white transition-colors cursor-pointer">Strategy</span>
          <span className="hover:text-white transition-colors cursor-pointer">Content</span>
          <span className="hover:text-white transition-colors cursor-pointer">Growth</span>
        </div>
      </nav>

      <main className="relative z-10 max-w-7xl mx-auto px-6 pb-20">
        <AnimatePresence mode="wait">
          
          {/* --- HERO / INPUT SECTION --- */}
          {step === "hero" && (
            <motion.div 
              key="hero"
              initial={{ opacity: 0, y: 20 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0, y: -20 }}
              className="flex flex-col items-center text-center mt-12 md:mt-24"
            >
              <motion.div
                initial={{ scale: 0.9, opacity: 0 }}
                animate={{ scale: 1, opacity: 1 }}
                className="mb-6 px-4 py-1.5 rounded-full border border-white/10 bg-white/5 text-xs font-bold tracking-widest text-purple-400"
              >
                V1.0 NEXT-GEN AI ENGINE
              </motion.div>
              <h2 className="text-5xl md:text-8xl font-black tracking-tighter mb-6 bg-clip-text text-transparent bg-gradient-to-b from-white to-white/40">
                Go Viral <br /> on Autopilot.
              </h2>
              <p className="text-slate-400 text-lg md:text-xl max-w-2xl mb-12">
                The first AI built specifically for small businesses to dominate social media. 
                Enter your details, and we'll handle the rest.
              </p>

              <div className="w-full max-w-xl bg-white/5 backdrop-blur-2xl border border-white/10 p-8 rounded-[2.5rem] shadow-2xl">
                <div className="space-y-4">
                  <div className="text-left">
                    <label className="text-xs uppercase font-bold text-slate-500 ml-2 mb-2 block">Business Identity</label>
                    <input 
                      placeholder="e.g. Moonlit Bakery"
                      className="w-full bg-white/5 border border-white/10 rounded-2xl px-5 py-4 outline-none focus:ring-2 ring-purple-500/50 transition-all"
                      value={bizName}
                      onChange={(e) => setBizName(e.target.value)}
                    />
                  </div>
                  <div className="text-left">
                    <label className="text-xs uppercase font-bold text-slate-500 ml-2 mb-2 block">Core Offering</label>
                    <input 
                      placeholder="e.g. Lavender Infused Croissants"
                      className="w-full bg-white/5 border border-white/10 rounded-2xl px-5 py-4 outline-none focus:ring-2 ring-purple-500/50 transition-all"
                      value={product}
                      onChange={(e) => setProduct(e.target.value)}
                    />
                  </div>
                  <button 
                    onClick={generateStrategy}
                    className="w-full py-4 mt-4 bg-white text-black font-black rounded-2xl hover:scale-[1.02] active:scale-[0.98] transition-all flex items-center justify-center gap-2 shadow-xl shadow-white/5"
                  >
                    GENERATE AI STRATEGY <Rocket size={20} />
                  </button>
                </div>
              </div>
            </motion.div>
          )}

          {/* --- LOADING SECTION --- */}
          {step === "loading" && (
            <motion.div 
              key="loading"
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              exit={{ opacity: 0 }}
              className="flex flex-col items-center justify-center py-40"
            >
              <div className="relative">
                <motion.div 
                  animate={{ rotate: 360 }}
                  transition={{ duration: 4, repeat: Infinity, ease: "linear" }}
                  className="w-32 h-32 border-t-2 border-r-2 border-purple-500 rounded-full"
                />
                <motion.div 
                  animate={{ rotate: -360 }}
                  transition={{ duration: 2, repeat: Infinity, ease: "linear" }}
                  className="absolute inset-2 border-b-2 border-l-2 border-blue-400 rounded-full"
                />
                <Sparkles className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 text-white animate-pulse" size={32} />
              </div>
              <motion.p 
                key={loadingText}
                initial={{ opacity: 0, y: 10 }}
                animate={{ opacity: 1, y: 0 }}
                className="mt-12 text-xl font-medium tracking-wide text-slate-300 italic"
              >
                {loadingText}
              </motion.p>
            </motion.div>
          )}

          {/* --- DASHBOARD SECTION --- */}
          {step === "dashboard" && data && (
            <motion.div 
              key="dashboard"
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              className="space-y-8"
            >
              {/* Header Info */}
              <div className="flex flex-col md:flex-row justify-between items-end gap-6 border-b border-white/10 pb-8">
                <div>
                  <div className="flex items-center gap-3 mb-2">
                    <span className={cn("px-3 py-1 rounded-full text-[10px] font-black uppercase tracking-tighter bg-gradient-to-r", THEMES[data.category])}>
                      {data.category} Verified
                    </span>
                    <span className="text-slate-500 text-sm font-medium">Strategy Report #8291</span>
                  </div>
                  <h2 className="text-4xl md:text-6xl font-black">{bizName}</h2>
                </div>
                <button 
                  onClick={() => setStep("hero")}
                  className="flex items-center gap-2 px-6 py-3 bg-white/5 border border-white/10 rounded-xl hover:bg-white/10 transition-all text-sm font-bold"
                >
                  <RefreshCcw size={16} /> NEW STRATEGY
                </button>
              </div>

              {/* Bento Grid */}
              <div className="grid grid-cols-1 md:grid-cols-12 gap-6">
                
                {/* Analysis Card */}
                <Card className="md:col-span-8" title="Brand Analysis" icon={<Target className="text-red-400" />}>
                  <p className="text-lg text-slate-300 leading-relaxed font-medium">
                    {data.analysis}
                  </p>
                  <div className="grid grid-cols-1 md:grid-cols-3 gap-4 mt-8">
                    {data.metrics.map((m, i) => (
                      <div key={i} className="bg-white/5 p-4 rounded-2xl border border-white/5">
                        <p className="text-xs font-bold text-slate-500 uppercase mb-1">{m.label}</p>
                        <p className={cn("text-2xl font-black", m.color)}>{m.value}</p>
                      </div>
                    ))}
                  </div>
                </Card>

                {/* Audience Card */}
                <Card className="md:col-span-4" title="Target Persona" icon={<Zap className="text-yellow-400" />}>
                  <div className="space-y-4">
                    <p className="text-slate-300">{data.audience}</p>
                    <div className="space-y-2">
                      <p className="text-[10px] font-bold text-slate-500 uppercase">Top Interests</p>
                      <div className="flex flex-wrap gap-2">
                        {data.trends.map((t, i) => (
                          <span key={i} className="px-3 py-1 bg-white/5 border border-white/10 rounded-lg text-xs text-slate-300 italic">
                            #{t.replace(/\s+/g, '')}
                          </span>
                        ))}
                      </div>
                    </div>
                  </div>
                </Card>

                {/* Content Calendar */}
                <Card className="md:col-span-12" title="7-Day Content Roadmap" icon={<Calendar className="text-blue-400" />}>
                  <div className="grid grid-cols-2 md:grid-cols-7 gap-4">
                    {data.calendar.map((item, i) => (
                      <motion.div 
                        whileHover={{ y: -5 }}
                        key={i} 
                        className="bg-white/[0.03] border border-white/5 p-4 rounded-2xl flex flex-col items-center gap-3 text-center"
                      >
                        <span className="text-[10px] font-black text-slate-500 uppercase">{item.day}</span>
                        <div className="p-2 rounded-full bg-white/5">
                          {item.type === "Reel" ? <Video size={16} className="text-purple-400" /> : <Layers size={16} className="text-blue-400" />}
                        </div>
                        <p className="text-[11px] font-bold text-slate-200 leading-tight h-8 flex items-center">{item.hook}</p>
                        <span className="text-[9px] font-bold px-2 py-0.5 bg-white/5 rounded-full text-slate-400 uppercase">{item.type}</span>
                      </motion.div>
                    ))}
                  </div>
                </Card>

                {/* Viral Ideas */}
                <Card className="md:col-span-6" title="Viral Reels Hooks" icon={<Flame className="text-orange-500" />}>
                   <div className="space-y-3">
                      {data.viralIdeas.map((idea, i) => (
                        <div key={i} className="group p-4 bg-white/5 rounded-2xl border border-white/5 hover:border-orange-500/50 transition-all flex items-center gap-4">
                          <span className="text-2xl font-black text-white/10 group-hover:text-orange-500/20">0{i+1}</span>
                          <p className="text-sm font-medium text-slate-300">{idea}</p>
                        </div>
                      ))}
                   </div>
                </Card>

                {/* Caption & Hashtags */}
                <Card className="md:col-span-6" title="AI Copywriting" icon={<MessageSquare className="text-emerald-400" />}>
                  <div className="space-y-4">
                    <div className="p-4 bg-white/5 rounded-2xl border border-white/5 relative">
                      <p className="text-sm text-slate-300 italic">"{data.caption}"</p>
                    </div>
                    <div>
                      <p className="text-[10px] font-bold text-slate-500 uppercase mb-2">Optimized Hashtags</p>
                      <p className="text-sm font-mono text-purple-400 bg-purple-500/5 p-3 rounded-xl border border-purple-500/10">
                        {data.hashtags}
                      </p>
                    </div>
                  </div>
                </Card>

              </div>
            </motion.div>
          )}
        </AnimatePresence>
      </main>

      {/* Footer Branding */}
      <footer className="py-12 border-t border-white/5 text-center relative z-10">
        <p className="text-slate-600 text-xs font-bold tracking-[0.2em] uppercase">
          Powered by Gemini Neural Engine • Hackathon Build 2024
        </p>
      </footer>
    </div>
  );
}

// --- Internal Reusable Card Component ---
function Card({ 
  title, 
  icon, 
  children, 
  className 
}: { 
  title: string; 
  icon: React.ReactNode; 
  children: React.ReactNode; 
  className?: string 
}) {
  return (
    <motion.div 
      initial={{ opacity: 0, scale: 0.98 }}
      animate={{ opacity: 1, scale: 1 }}
      whileHover={{ y: -4 }}
      className={cn(
        "bg-white/[0.03] backdrop-blur-3xl border border-white/10 rounded-[2.5rem] p-8 shadow-2xl transition-all",
        className
      )}
    >
      <div className="flex items-center gap-3 mb-6">
        <div className="bg-white/5 p-2.5 rounded-xl border border-white/10 shadow-inner">
          {icon}
        </div>
        <h3 className="font-black text-sm uppercase tracking-wider text-slate-200">{title}</h3>
      </div>
      {children}
    </motion.div>
  );
}
