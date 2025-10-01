# DLXHeroLanding.jsx
import React from "react"; import { Youtube, Instagram, MessageSquare, Link as LinkIcon, Copy } from "lucide-react";

export default function DLXHeroLanding() { const youtube = "https://www.youtube.com/@dlxhero45"; const instagram = "https://www.instagram.com/dlx_hero_exe_100k?igsh=MTQzcGdibzdra3JlcA=="; const whatsapp = "https://whatsapp.com/channel/0029VanSvyiKLaHwT7KELk0w";

const copyToClipboard = async (text) => { try { await navigator.clipboard.writeText(text); alert("लिंक कॉपी हो गया!"); } catch (e) { alert("कॉपि करने में समस्या — मैन्युअल रूप से कॉपी करें: " + text); } };

return ( <main className="min-h-screen bg-gradient-to-b from-slate-900 via-slate-800 to-slate-900 flex items-center justify-center p-6"> <div className="w-full max-w-xl bg-white/5 backdrop-blur-sm rounded-2xl shadow-2xl p-8 border border-white/10"> <header className="flex items-center gap-4 mb-6"> <div className="w-16 h-16 rounded-lg bg-gradient-to-br from-red-500 to-yellow-400 flex items-center justify-center text-white text-xl font-bold">DLX</div> <div> <h1 className="text-white text-2xl font-extrabold">DLX HERO</h1> <p className="text-sm text-white/70">कॉन्केट लिंक — यूट्यूब, इंस्टाग्राम और WhatsApp चैनल</p> </div> </header>

<section className="space-y-4">
      <a
        href={youtube}
        target="_blank"
        rel="noopener noreferrer"
        className="block w-full rounded-xl bg-white/6 border border-white/8 p-4 flex items-center justify-between hover:scale-[1.01] transition-transform"
      >
        <div className="flex items-center gap-3">
          <div className="p-2 rounded-md bg-white/8">
            <Youtube size={26} />
          </div>
          <div>
            <div className="text-white font-semibold">YouTube</div>
            <div className="text-xs text-white/70">@dlxhero45</div>
          </div>
        </div>
        <div className="flex items-center gap-2">
          <button
            onClick={(e) => { e.preventDefault(); copyToClipboard(youtube); }}
            className="text-sm text-white/70 px-3 py-1 rounded-md border border-white/6"
            title="लिंक कॉपी करें"
          >
            <Copy size={14} />
          </button>
          <LinkIcon size={18} className="text-white/70" />
        </div>
      </a>

      <a
        href={instagram}
        target="_blank"
        rel="noopener noreferrer"
        className="block w-full rounded-xl bg-white/6 border border-white/8 p-4 flex items-center justify-between hover:scale-[1.01] transition-transform"
      >
        <div className="flex items-center gap-3">
          <div className="p-2 rounded-md bg-white/8">
            <Instagram size={26} />
          </div>
          <div>
            <div className="text-white font-semibold">Instagram</div>
            <div className="text-xs text-white/70">dlx_hero_exe_100k</div>
          </div>
        </div>
        <div className="flex items-center gap-2">
          <button
            onClick={(e) => { e.preventDefault(); copyToClipboard(instagram); }}
            className="text-sm text-white/70 px-3 py-1 rounded-md border border-white/6"
            title="लिंक कॉपी करें"
          >
            <Copy size={14} />
          </button>
          <LinkIcon size={18} className="text-white/70" />
        </div>
      </a>

      <a
        href={whatsapp}
        target="_blank"
        rel="noopener noreferrer"
        className="block w-full rounded-xl bg-green-600/10 border border-green-600/20 p-4 flex items-center justify-between hover:scale-[1.01] transition-transform"
      >
        <div className="flex items-center gap-3">
          <div className="p-2 rounded-md bg-green-600/20">
            <MessageSquare size={26} />
          </div>
          <div>
            <div className="text-white font-semibold">WhatsApp चैनल</div>
            <div className="text-xs text-white/70">DLX HERO चैनल को फ़ॉलो करें</div>
          </div>
        </div>
        <div className="flex items-center gap-2">
          <button
            onClick={(e) => { e.preventDefault(); copyToClipboard(whatsapp); }}
            className="text-sm text-white/70 px-3 py-1 rounded-md border border-white/6"
            title="लिंक कॉपी करें"
          >
            <Copy size={14} />
          </button>
          <LinkIcon size={18} className="text-white/70" />
        </div>
      </a>
    </section>

    <footer className="mt-8 text-center text-white/60 text-sm">
      <div>धन्यवाद! अपना कंटेंट शेयर करें और मुझे बताएं अगर आप थीम/रंग बदलवाना चाहते हैं।</div>
      <div className="mt-3">Made with ❤️ for DLX HERO</div>
    </footer>
  </div>
</main>

); }

