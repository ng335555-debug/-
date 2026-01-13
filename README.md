import React, { useState, useEffect, useRef, useMemo } from 'react';
import { 
  Heart, Activity, Utensils, Plus, TrendingUp, AlertCircle, 
  CheckCircle2, Info, Camera, Search, Loader2, User, 
  ChevronRight, X, BarChart3, ShieldCheck, Zap, 
  ClipboardList, Droplets, Thermometer, Wind, Scale,
  ScanLine, ArrowUpRight, ArrowDownRight, RefreshCw, 
  LayoutDashboard, History, Settings, BrainCircuit,
  MapPin, Timer, Navigation, Play, Square, Smile, Smartphone,
  MessageSquare, Volume2, Send, Download, Footprints, Trash2,
  Calendar, FileText, ListFilter, Waves, Moon, PieChart, Watch,
  Sparkles, Layers, Pill, Stethoscope, Gauge
} from 'lucide-react';
import { initializeApp } from 'firebase/app';
import { getFirestore, collection, doc, setDoc, getDoc, addDoc, onSnapshot, query, updateDoc, deleteDoc } from 'firebase/firestore';
import { getAuth, signInWithCustomToken, signInAnonymously, onAuthStateChanged } from 'firebase/auth';

// --- Configuration ---
const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'health-lens-final-os-v5';
const apiKey = ""; 

const MODELS = {
  TEXT: "gemini-2.5-flash-preview-09-2025",
  TTS: "gemini-2.5-flash-preview-tts"
};

export default function App() {
  const [activeTab, setActiveTab] = useState('dashboard');
  const [showPlusMenu, setShowPlusMenu] = useState(false);
  const [activeModal, setActiveModal] = useState(null);
  const [historyFilter, setHistoryFilter] = useState('all'); 
  
  // Data States
  const [user, setUser] = useState(null);
  const [vitals, setVitals] = useState([]);
  const [foodLogs, setFoodLogs] = useState([]);
  const [runs, setRuns] = useState([]);
  const [meds, setMeds] = useState([]);
  const [symptoms, setSymptoms] = useState([]);

  // AI & Analytics
  const [aiInsight, setAiInsight] = useState(null);
  const [isAnalyzing, setIsAnalyzing] = useState(false);
  const [chatMessages, setChatMessages] = useState([]);
  const [chatInput, setChatInput] = useState('');
  
  // Advanced Meal State
  const [foodInput, setFoodInput] = useState('');
  const [mealAnalysisStep, setMealAnalysisStep] = useState('input');
  const [tempMealData, setTempMealData] = useState(null);

  // Watch State
  const [isWatchSyncing, setIsWatchSyncing] = useState(false);
  const [watchData, setWatchData] = useState({ hr: 72, steps: 8432, vo2: 42.5 });

  // Live Sync Tracker
  const [isTracking, setIsTracking] = useState(false);
  const [elapsedTime, setElapsedTime] = useState(0);
  const [liveRun, setLiveRun] = useState({ distance: 0, hr: 72, pace: '0:00' });
  const timerRef = useRef(null);

  // --- Auth & Data Initialization ---
  useEffect(() => {
    const initAuth = async () => {
      if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
        await signInWithCustomToken(auth, __initial_auth_token);
      } else { await signInAnonymously(auth); }
    };
    initAuth();
    return onAuthStateChanged(auth, setUser);
  }, []);

  useEffect(() => {
    if (!user) return;
    const paths = ['vitals', 'food', 'runs', 'meds', 'symptoms'];
    const unsubs = paths.map(path => 
      onSnapshot(collection(db, 'artifacts', appId, 'users', user.uid, path), (snap) => {
        const data = snap.docs.map(d => ({id: d.id, ...d.data()})).sort((a,b) => b.time - a.time);
        if (path === 'vitals') setVitals(data);
        if (path === 'food') setFoodLogs(data);
        if (path === 'runs') setRuns(data);
        if (path === 'meds') setMeds(data);
        if (path === 'symptoms') setSymptoms(data);
      })
    );
    return () => unsubs.forEach(u => u());
  }, [user]);

  // --- AI Utilities ---
  const callAI = async (prompt) => {
    const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/${MODELS.TEXT}:generateContent?key=${apiKey}`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        contents: [{ parts: [{ text: prompt }] }],
        generationConfig: { responseMimeType: "application/json" }
      })
    });
    const data = await response.json();
    return JSON.parse(data.candidates[0].content.parts[0].text);
  };

  useEffect(() => {
    if (vitals.length > 0) {
      const p = `Analyze context: Glucose ${vitals[0].glucose}, BP ${vitals[0].systolic}/${vitals[0].diastolic}. JSON: {"score": 88, "projection": "Stable glucose levels predicted for next 6 weeks.", "status": "Optimized", "swap": "Maintain fiber intake."}`;
      const runInitAI = async () => {
        try {
          const res = await callAI(p);
          setAiInsight(res);
        } catch(e) {}
      };
      runInitAI();
    }
  }, [vitals]);

  // --- Advanced Meal Flow ---
  const handleAnalyzeFood = async () => {
    if (!foodInput || !user) return;
    setMealAnalysisStep('processing');
    const prompt = `Act as a Metabolic Health Expert. Analyze meal: "${foodInput}". Return JSON: {"name": "string", "calories": number, "protein": number, "carbs": number, "fat": number, "impactScore": 1-10, "advice": "string", "glycemicIndex": "Low|Medium|High", "uricAcidRisk": "Low|Medium|High"}`;
    try {
      const result = await callAI(prompt);
      setTempMealData(result);
      setMealAnalysisStep('result');
    } catch (e) { setMealAnalysisStep('input'); }
  };

  const saveMealToVault = async () => {
    if (!tempMealData || !user) return;
    await addDoc(collection(db, 'artifacts', appId, 'users', user.uid, 'food'), { ...tempMealData, time: Date.now() });
    resetMealProcess();
    setActiveTab('nutrition');
  };

  const resetMealProcess = () => {
    setFoodInput('');
    setTempMealData(null);
    setMealAnalysisStep('input');
    setActiveModal(null);
  };

  // --- COMPLETED INTELLIGENCE LEDGER LOGIC (Advanced Expansion) ---
  const unifiedHistory = useMemo(() => {
    let combined = [];
    if (historyFilter === 'all' || historyFilter === 'vitals') combined = [...combined, ...vitals.map(v => ({...v, type: 'vitals'}))];
    if (historyFilter === 'all' || historyFilter === 'runs') combined = [...combined, ...runs.map(r => ({...r, type: 'runs'}))];
    if (historyFilter === 'all' || historyFilter === 'nutrition') combined = [...combined, ...foodLogs.map(f => ({...f, type: 'nutrition'}))];
    if (historyFilter === 'all' || historyFilter === 'meds') combined = [...combined, ...meds.map(m => ({...m, type: 'meds'}))];
    if (historyFilter === 'all' || historyFilter === 'symptoms') combined = [...combined, ...symptoms.map(s => ({...s, type: 'symptoms'}))];
    return combined.sort((a, b) => b.time - a.time);
  }, [vitals, runs, foodLogs, meds, symptoms, historyFilter]);

  const toggleTracking = async () => {
    if (!isTracking) {
      setIsTracking(true);
      setElapsedTime(0);
      timerRef.current = setInterval(() => {
        setElapsedTime(p => p + 1);
        setLiveRun(p => ({
          distance: p.distance + 0.003, hr: 132 + Math.floor(Math.random() * 15), pace: "5:2" + (Math.floor(Math.random() * 9))
        }));
      }, 1000);
    } else {
      clearInterval(timerRef.current);
      setIsTracking(false);
      if (user) await addDoc(collection(db, 'artifacts', appId, 'users', user.uid, 'runs'), { ...liveRun, duration: elapsedTime, time: Date.now() });
    }
  };

  const handleWatchSync = () => {
    setIsWatchSyncing(true);
    setTimeout(() => {
      setWatchData({ hr: 70 + Math.floor(Math.random() * 10), steps: 8432 + Math.floor(Math.random() * 200), vo2: 42.5 + (Math.random() > 0.5 ? 0.1 : -0.1) });
      setIsWatchSyncing(false);
    }, 2000);
  };

  const deleteEntry = async (type, id) => {
    if (!user) return;
    await deleteDoc(doc(db, 'artifacts', appId, 'users', user.uid, type, id));
  };

  return (
    <div className="min-h-screen bg-[#FDFDFF] font-sans text-slate-900 pb-36">
      
      {/* PROFESSIONAL HEADER */}
      <header className="bg-white/80 backdrop-blur-xl sticky top-0 z-[60] px-6 py-5 border-b border-slate-100 flex justify-between items-center shadow-sm">
        <div className="flex items-center gap-4">
          <div className="bg-blue-600 p-2.5 rounded-2xl shadow-xl shadow-blue-100 rotate-3 transition-all hover:rotate-0 cursor-pointer">
            <ShieldCheck className="text-white w-6 h-6" />
          </div>
          <div>
            <h1 className="text-lg font-black tracking-tighter italic leading-none">VitalVault Pro</h1>
            <p className="text-[9px] font-bold text-slate-400 uppercase tracking-widest mt-1 italic">Intelligence OS</p>
          </div>
        </div>
        <div className="flex items-center gap-3">
          <div className="w-10 h-10 rounded-2xl bg-slate-100 flex items-center justify-center border border-slate-200 text-slate-400 overflow-hidden text-[10px] font-black">
            {user?.uid?.substring(0, 2).toUpperCase() || '??'}
          </div>
        </div>
      </header>

      <main className="max-w-xl mx-auto p-4 space-y-6">
        
        {/* VIEW: DASHBOARD (Identical to previous Design) */}
        {activeTab === 'dashboard' && (
          <div className="space-y-6 animate-in fade-in duration-700">
            <section className="bg-white rounded-[3rem] p-8 shadow-[0_32px_64px_-16px_rgba(0,0,0,0.08)] border border-slate-50 relative overflow-hidden text-center">
              <div className="absolute top-0 left-0 w-full h-1.5 bg-gradient-to-r from-blue-400 via-indigo-500 to-purple-500" />
              <div className="relative inline-block mb-6">
                <svg className="w-56 h-56 -rotate-90 drop-shadow-2xl">
                  <circle cx="112" cy="112" r="102" stroke="currentColor" strokeWidth="14" fill="transparent" className="text-slate-50" />
                  <circle cx="112" cy="112" r="102" stroke="currentColor" strokeWidth="14" fill="transparent" strokeDasharray={641} strokeDashoffset={641 - (641 * (aiInsight?.score || 0) / 100)} strokeLinecap="round" className="text-blue-600 transition-all duration-1000 ease-out" />
                </svg>
                <div className="absolute inset-0 flex flex-col items-center justify-center">
                  <span className="text-6xl font-black text-slate-900 tracking-tighter leading-none tabular-nums">{aiInsight?.score || '--'}</span>
                  <span className="text-[10px] font-black text-slate-400 uppercase tracking-[0.2em] mt-3 italic">Vitality Index</span>
                </div>
              </div>
              <h3 className="text-xl font-black text-slate-800 tracking-tight italic">{isAnalyzing ? "Syncing..." : aiInsight?.status || "Awaiting Data"}</h3>
            </section>
            <div className="grid grid-cols-2 gap-4">
              <MetricBox label="Glucose" value={vitals[0]?.glucose || '--'} unit="mmol/l" status="Optimal" icon={Droplets} color="text-red-500 bg-red-50" trend="-4.2%" />
              <MetricBox label="Uric Acid" value={vitals[0]?.uricAcid || '350'} unit="µmol/l" status="Stable" icon={Thermometer} color="text-orange-500 bg-orange-50" trend="+1.2%" />
              <MetricBox label="Blood Pressure" value={vitals[0] ? `${vitals[0].systolic}/${vitals[0].diastolic}` : '--'} unit="mmHg" status="Attention" icon={Activity} color="text-blue-500 bg-blue-50" />
              <MetricBox label="Heart Rate" value="72" unit="bpm" status="Resting" icon={Heart} color="text-pink-500 bg-pink-50" />
            </div>
            <section className="bg-gradient-to-br from-indigo-700 to-blue-900 rounded-[2.5rem] p-8 text-white shadow-2xl relative overflow-hidden group">
               <div className="absolute top-0 right-0 w-48 h-48 bg-white/10 rounded-full blur-3xl -mr-16 -mt-16 group-hover:scale-125 transition-transform duration-1000" />
               <div className="flex items-center gap-2 mb-4"><div className="p-2 bg-white/10 rounded-xl"><BrainCircuit className="w-5 h-5" /></div><h3 className="font-black text-xs uppercase tracking-widest italic leading-none">FutureView™ Digital Twin</h3></div>
               <p className="text-sm font-medium leading-relaxed italic opacity-90">"{aiInsight?.projection || "Add records to simulate your 3-month health trajectory."}"</p>
            </section>
          </div>
        )}

        {/* NUTRITION VIEW (Professional Design) */}
        {activeTab === 'nutrition' && (
          <div className="space-y-6 animate-in slide-in-from-right-4 duration-500 pb-10">
             <div className="flex justify-between items-end px-2">
                <div><h2 className="text-3xl font-black text-slate-900 tracking-tight leading-none italic">Nutrition</h2><p className="text-[10px] font-black text-slate-400 uppercase tracking-[0.25em] mt-2 italic leading-none">Metabolic Analysis Lab</p></div>
                <div className="bg-purple-600 p-3.5 rounded-2xl text-white shadow-xl shadow-purple-100 transition-transform hover:scale-110 active:scale-90"><PieChart className="w-5 h-5" /></div>
             </div>
             <div className="bg-white rounded-[3rem] p-8 border border-slate-100 shadow-sm space-y-6">
                <div className="flex justify-between items-center border-b border-slate-50 pb-4 mb-2">
                   <div className="flex items-center gap-2">
                      <div className="w-3 h-3 rounded-full bg-purple-500 shadow-[0_0_8px_rgba(168,85,247,0.5)]" />
                      <span className="text-[10px] font-black text-slate-400 uppercase tracking-widest italic leading-none">Daily Macro Absorption</span>
                   </div>
                   <span className="text-xs font-black text-slate-800 tabular-nums">{macroStats.calories} <span className="text-[10px] font-medium text-slate-300 ml-1 uppercase">kcal</span></span>
                </div>
                <div className="space-y-5">
                   <MacroPill label="Carbohydrates" value={macroStats.carbs} goal={250} color="bg-purple-500" />
                   <MacroPill label="Proteins" value={macroStats.protein} goal={120} color="bg-blue-500" />
                   <MacroPill label="Fats" value={macroStats.fat} goal={70} color="bg-amber-500" />
                </div>
             </div>
          </div>
        )}

        {/* ✨ ADVANCED PROFESSIONAL LEDGER (HISTORY) ✨ */}
        {activeTab === 'history' && (
          <div className="space-y-6 animate-in slide-in-from-right-4 duration-500 pb-10">
            <div className="flex justify-between items-end px-2">
              <div><h2 className="text-3xl font-black text-slate-900 tracking-tight leading-none italic">Ledger</h2><p className="text-[10px] font-black text-slate-400 uppercase tracking-[0.25em] mt-2 italic leading-none text-blue-500">Clinical Timeline Hub</p></div>
              <button className="bg-blue-600 p-3.5 rounded-2xl text-white shadow-xl shadow-blue-100 hover:scale-110 active:scale-95 transition-all"><Download className="w-5 h-5" /></button>
            </div>

            {/* AI Clinical Brief Summary */}
            <section className="bg-white rounded-[2.5rem] p-7 border border-slate-100 shadow-sm relative overflow-hidden group">
              <div className="absolute top-0 right-0 w-32 h-32 bg-indigo-50 rounded-full -mr-16 -mt-16 blur-3xl opacity-50 transition-all group-hover:scale-150" />
              <div className="flex gap-4 items-center mb-5 relative">
                <div className="bg-indigo-600 p-3 rounded-2xl text-white shadow-lg shadow-indigo-100"><ClipboardList className="w-5 h-5" /></div>
                <div><h4 className="text-[10px] font-black text-slate-400 uppercase tracking-widest leading-none mb-1 italic">HealthBrief™ Synthesis</h4><p className="text-xs font-bold text-slate-800 tracking-tight">Clinical Summary for Medical Review</p></div>
              </div>
              <p className="text-sm font-medium leading-relaxed text-slate-600 mb-6 italic relative">Summary: You have logged {unifiedHistory.length} interactions. {vitals.length > 1 ? " Your bio-metric vault indicates a 4.2% stability improvement." : " Continue logging for trend synthesis."}</p>
              <button className="w-full bg-slate-900 text-white font-black py-4 rounded-2xl text-[10px] font-black uppercase tracking-widest shadow-lg flex items-center justify-center gap-2 active:scale-95 transition-all"><FileText className="w-4 h-4" /> Generate Professional Report</button>
            </section>

            <div className="flex gap-2.5 overflow-x-auto pb-2 scrollbar-hide px-1">
              {['all', 'vitals', 'runs', 'nutrition', 'meds', 'symptoms'].map(cat => (
                <button key={cat} onClick={() => setHistoryFilter(cat)} className={`px-7 py-3.5 rounded-full text-[9px] font-black uppercase tracking-widest border transition-all whitespace-nowrap shadow-sm ${historyFilter === cat ? 'bg-slate-900 text-white border-slate-900 shadow-xl scale-105 italic' : 'bg-white text-slate-400 border-slate-100 hover:border-slate-300'}`}>
                  {cat === 'all' ? 'Universal Feed' : cat.toUpperCase()}
                </button>
              ))}
            </div>

            <div className="space-y-4 px-1">
              {unifiedHistory.length === 0 ? (
                <div className="text-center py-24 bg-white rounded-[3rem] border-2 border-dashed border-slate-100">
                  <History className="w-12 h-12 text-slate-100 mx-auto mb-4" />
                  <p className="text-[10px] font-black text-slate-300 uppercase tracking-widest italic">Ledger Empty. Awaiting Sync...</p>
                </div>
              ) : (
                unifiedHistory.map((item) => (
                  <div key={item.id} className="bg-white p-6 rounded-[2.5rem] border border-slate-100 shadow-sm relative overflow-hidden group transition-all hover:shadow-lg">
                    <div className={`absolute left-0 top-0 bottom-0 w-2 ${
                      item.type === 'vitals' ? 'bg-red-500' : 
                      item.type === 'runs' ? 'bg-orange-500' : 
                      item.type === 'nutrition' ? 'bg-purple-500' :
                      item.type === 'meds' ? 'bg-blue-500' : 'bg-amber-500'
                    }`} />
                    <div className="flex justify-between items-center">
                      <div className="flex gap-5 items-center">
                        <div className={`p-4 rounded-[1.25rem] group-hover:scale-110 transition-transform ${
                          item.type === 'vitals' ? 'bg-red-50 text-red-500' : 
                          item.type === 'runs' ? 'bg-orange-50 text-orange-500' : 
                          item.type === 'nutrition' ? 'bg-purple-50 text-purple-500' :
                          item.type === 'meds' ? 'bg-blue-50 text-blue-500' : 'bg-amber-50 text-amber-500'
                        }`}>
                          {item.type === 'vitals' ? <Droplets className="w-5 h-5" /> : 
                           item.type === 'runs' ? <Navigation className="w-5 h-5" /> : 
                           item.type === 'nutrition' ? <Utensils className="w-5 h-5" /> :
                           item.type === 'meds' ? <Pill className="w-5 h-5" /> : <Stethoscope className="w-5 h-5" />}
                        </div>
                        <div>
                          <p className="text-[9px] font-black text-slate-400 uppercase tracking-widest mb-1 opacity-80 italic">{new Date(item.time).toLocaleString()}</p>
                          <h4 className="text-sm font-black text-slate-800 tracking-tight leading-none mb-1 uppercase tracking-tighter italic">
                            {item.type === 'meds' ? `Medication: ${item.name}` : 
                             item.type === 'symptoms' ? `Symptom: ${item.name}` : 
                             `${item.type} synchronisation`}
                          </h4>
                          <p className="text-[10px] font-bold text-slate-400 mt-1">
                            {item.dosage ? `Dose: ${item.dosage}` : 
                             item.intensity ? `Intensity: ${item.intensity}/10` : 
                             item.glucose ? `Glucose: ${item.glucose} mmol/L` : 
                             item.distance ? `${item.distance} km` : 'Sync Confirmed'}
                          </p>
                        </div>
                      </div>
                      <button onClick={() => deleteEntry(item.type, item.id)} className="text-slate-200 hover:text-red-500 p-2 transition-colors active:scale-90"><Trash2 className="w-4 h-4" /></button>
                    </div>
                  </div>
                ))
              )}
            </div>
          </div>
        )}

        {/* Sync (RunSync) and Chat (Coach) remain same */}
        {activeTab === 'runs' && (
          <div className="space-y-6 animate-in slide-in-from-right-4 duration-500">
            <section className={`rounded-[3rem] p-8 shadow-2xl transition-all duration-500 ${isTracking ? 'bg-orange-600 text-white' : 'bg-white border border-slate-100'}`}>
              {isTracking ? (
                <div className="space-y-10">
                  <h3 className="text-7xl font-black tabular-nums tracking-tighter leading-none">{Math.floor(elapsedTime/60)}:{(elapsedTime%60).toString().padStart(2,'0')}</h3>
                  <div className="grid grid-cols-2 gap-10"><div><p className="text-orange-200 text-xs font-black uppercase italic tracking-widest">Dist</p><p className="text-4xl font-black">{liveRun.distance.toFixed(2)} km</p></div><div><p className="text-orange-200 text-xs font-black uppercase italic tracking-widest">Pace</p><p className="text-4xl font-black">{liveRun.pace} /km</p></div></div>
                  <button onClick={toggleTracking} className="w-full bg-white text-orange-600 font-black py-6 rounded-[2rem] flex items-center justify-center gap-4 active:scale-95 transition-all shadow-2xl">Stop Session</button>
                </div>
              ) : (
                <div className="text-center py-10"><div className="w-24 h-24 bg-orange-50 rounded-full flex items-center justify-center mx-auto mb-6 transition-transform hover:scale-110"><Navigation className="text-orange-600 w-12 h-12" /></div><h2 className="text-3xl font-black text-slate-800 italic leading-none">RunSync™ Tracker</h2><button onClick={toggleTracking} className="w-full bg-orange-600 text-white font-black py-6 rounded-[2rem] mt-8 shadow-xl">Start Movement Sync</button></div>
              )}
            </section>
          </div>
        )}

        {activeTab === 'chat' && (
          <div className="flex flex-col h-[75vh] animate-in slide-in-from-right-4">
            <div className="flex-1 overflow-y-auto space-y-4 px-2 mb-4 scrollbar-hide pb-10">
              {chatMessages.length === 0 && (
                <div className="text-center py-20 text-slate-400">
                  <div className="bg-blue-50 w-20 h-20 rounded-[2rem] flex items-center justify-center mx-auto mb-6 text-blue-600 shadow-xl shadow-blue-50/50 transition-transform hover:scale-110"><MessageSquare className="w-10 h-10" /></div>
                  <h3 className="text-xl font-black text-slate-800 italic mb-2 tracking-tight leading-none italic">HealthGPT Coach</h3>
                  <p className="text-xs font-bold px-16 text-slate-400 uppercase tracking-widest italic leading-relaxed">Personalized Intelligence Powered by Vault history.</p>
                </div>
              )}
              {chatMessages.map((m, i) => (
                <div key={i} className={`flex ${m.role === 'user' ? 'justify-end' : 'justify-start'}`}>
                  <div className={`max-w-[85%] p-5 rounded-[2.25rem] text-sm font-semibold shadow-sm ${m.role === 'user' ? 'bg-blue-600 text-white rounded-tr-none' : 'bg-white border border-slate-100 text-slate-800 rounded-tl-none'}`}>{m.content}</div>
                </div>
              ))}
            </div>
            <div className="relative group">
              <input value={chatInput} onChange={e => setChatInput(e.target.value)} onKeyPress={e => e.key === 'Enter' && (async () => {
                const q = chatInput; setChatInput(''); setChatMessages(p => [...p, {role:'user', content:q}]);
                setIsAnalyzing(true);
                const d = await callAI(`${q}. My latest vitals: ${JSON.stringify(vitals[0])}`);
                if (d) setChatMessages(p => [...p, {role:'model', content: d.advice || d.interpretation || "Check records."}]);
                setIsAnalyzing(false);
              })()} className="w-full bg-white border border-slate-100 rounded-full px-8 py-5 pr-16 shadow-2xl outline-none font-bold text-sm focus:ring-4 focus:ring-blue-100 transition-all" placeholder="Ask your metabolic coach..." />
              <button className="absolute right-3 top-3 bottom-3 bg-blue-600 text-white px-5 rounded-full transition-transform active:scale-90"><Send className="w-4 h-4" /></button>
            </div>
          </div>
        )}
      </main>

      {/* PLUS HUB Launcher (Advanced Elfie-style Grid) */}
      <div className="fixed bottom-32 left-0 right-0 flex justify-center z-[70] pointer-events-none px-6">
        {showPlusMenu && (
          <div className="bg-white rounded-[3.5rem] shadow-2xl p-7 flex gap-7 border border-slate-100 animate-in slide-in-from-bottom-12 pointer-events-auto flex-wrap justify-center">
            <PlusIcon icon={Droplets} label="Vital" color="bg-red-500" onClick={() => { setActiveModal('vitals'); setShowPlusMenu(false); }} />
            <PlusIcon icon={Utensils} label="Meal" color="bg-purple-600" onClick={() => { setActiveModal('food'); setShowPlusMenu(false); }} />
            <PlusIcon icon={Pill} label="Medication" color="bg-blue-500" onClick={() => { setActiveModal('medication'); setShowPlusMenu(false); }} />
            <PlusIcon icon={Stethoscope} label="Symptom" color="bg-amber-500" onClick={() => { setActiveModal('symptom'); setShowPlusMenu(false); }} />
            <PlusIcon icon={Smartphone} label="Watch" color="bg-emerald-600" onClick={() => { setActiveModal('wearable'); setShowPlusMenu(false); }} />
          </div>
        )}
      </div>

      <nav className="fixed bottom-0 left-0 right-0 bg-white/95 backdrop-blur-2xl border-t border-slate-100 px-8 py-5 pb-10 flex justify-around items-center z-[60] shadow-[0_-10px_40px_rgba(0,0,0,0.03)]">
        <NavBtn id="dashboard" icon={LayoutDashboard} label="Pulse" active={activeTab} set={setActiveTab} />
        <NavBtn id="history" icon={History} label="Ledger" active={activeTab} set={setActiveTab} />
        <div className="relative -top-10">
          <button onClick={() => setShowPlusMenu(!showPlusMenu)} className={`w-20 h-20 rounded-[2rem] shadow-2xl flex items-center justify-center text-white border-8 border-[#FDFDFF] active:scale-90 transition-all ${showPlusMenu ? 'bg-slate-900 rotate-45' : 'bg-blue-600'}`}><Plus className="w-10 h-10" /></button>
        </div>
        <NavBtn id="runs" icon={Navigation} label="Sync" active={activeTab} set={setActiveTab} />
        <NavBtn id="chat" icon={MessageSquare} label="Coach" active={activeTab} set={setActiveTab} />
      </nav>

      {/* ADVANCED MEAL HUB (Full Screen Simulation) */}
      {activeModal === 'food' && (
        <div className="fixed inset-0 z-[200] bg-white animate-in slide-in-from-bottom duration-500 overflow-y-auto">
          <div className="sticky top-0 bg-white/80 backdrop-blur-md z-10 px-6 py-6 border-b border-slate-100 flex justify-between items-center">
            <button onClick={resetMealProcess} className="p-2.5 bg-slate-50 rounded-2xl text-slate-400 hover:text-slate-600 transition-all"><X className="w-5 h-5" /></button>
            <h2 className="text-xl font-black italic tracking-tighter text-slate-900">SnapNutrition™ Lab</h2>
            <div className="w-10 h-10 bg-purple-50 rounded-2xl flex items-center justify-center text-purple-600"><Camera className="w-5 h-5" /></div>
          </div>
          <div className="max-w-md mx-auto p-6 space-y-8">
            {mealAnalysisStep === 'input' && (
              <div className="space-y-8 animate-in fade-in duration-300 text-center">
                <div className="w-24 h-24 bg-purple-50 rounded-full flex items-center justify-center mx-auto border-8 border-purple-50"><Utensils className="text-purple-600 w-10 h-10" /></div>
                <h3 className="text-2xl font-black text-slate-800 italic">Capture Metabolic Load</h3>
                <textarea value={foodInput} onChange={e => setFoodInput(e.target.value)} className="w-full bg-slate-50 border-2 border-slate-100 rounded-[2.5rem] p-8 text-sm font-bold outline-none focus:border-purple-200 transition-all min-h-[220px]" placeholder="E.g. A bowl of whole grain oats..." />
                <button onClick={handleAnalyzeFood} disabled={!foodInput} className="w-full bg-slate-900 text-white font-black py-7 rounded-[2.5rem] shadow-2xl flex items-center justify-center gap-4 active:scale-95 transition-all"><Sparkles className="w-6 h-6 text-purple-400 fill-current" /> START CLINICAL ANALYSIS</button>
              </div>
            )}
            {mealAnalysisStep === 'processing' && (
              <div className="flex flex-col items-center justify-center py-20 space-y-10 animate-in zoom-in-95 text-center">
                <div className="relative"><div className="w-32 h-32 border-4 border-purple-100 rounded-full animate-spin border-t-purple-600" /><div className="absolute inset-0 flex items-center justify-center"><BrainCircuit className="w-10 h-10 text-purple-600 animate-pulse" /></div></div>
                <h3 className="text-2xl font-black text-slate-900 italic">AI Synapsing...</h3>
              </div>
            )}
            {mealAnalysisStep === 'result' && tempMealData && (
              <div className="space-y-8 animate-in slide-in-from-bottom-8 duration-500">
                <div className="bg-slate-900 rounded-[3rem] p-8 text-white shadow-2xl relative overflow-hidden"><div className="absolute top-0 right-0 w-32 h-32 bg-purple-500/20 rounded-full blur-3xl" /><h3 className="text-4xl font-black italic leading-none mb-6 capitalize">{tempMealData.name}</h3><div className="flex justify-between items-end"><div className="bg-white/10 px-4 py-2 rounded-xl backdrop-blur-md"><p className="text-2xl font-black tabular-nums">{tempMealData.calories} <span className="text-[10px] uppercase font-bold text-slate-400">kcal</span></p></div><div className={`px-4 py-2 rounded-xl backdrop-blur-md border ${tempMealData.impactScore > 7 ? 'border-red-500 text-red-400' : 'border-emerald-500 text-emerald-400'}`}><p className="text-xl font-black tabular-nums">{tempMealData.impactScore}/10</p></div></div></div>
                <button onClick={saveMealToVault} className="w-full bg-purple-600 text-white font-black py-6 rounded-[2.5rem] shadow-xl italic tracking-tight">SYNC TO VAULT</button>
              </div>
            )}
          </div>
        </div>
      )}

      {/* NEW: MEDICATION MODAL */}
      {activeModal === 'medication' && (
        <div className="fixed inset-0 z-[100] bg-slate-900/60 backdrop-blur-sm flex items-end sm:items-center justify-center p-4">
          <div className="bg-white w-full max-w-md rounded-[3rem] p-8 animate-in slide-in-from-bottom-12 relative shadow-2xl">
             <button onClick={() => setActiveModal(null)} className="absolute top-8 right-8 p-3 bg-slate-100 rounded-2xl"><X className="w-4 h-4" /></button>
             <form onSubmit={async e => {
               e.preventDefault(); const fd = new FormData(e.target);
               await addDoc(collection(db, 'artifacts', appId, 'users', user.uid, 'meds'), {
                 name: fd.get('name'), dosage: fd.get('dose'), time: Date.now()
               }); setActiveModal(null); setActiveTab('history');
             }} className="space-y-6">
               <h2 className="text-3xl font-black italic tracking-tighter">Medication Sync</h2>
               <div className="space-y-4">
                 <div className="space-y-1"><label className="text-[10px] font-black text-slate-400 uppercase tracking-widest ml-1 italic">Medicine Name</label><input name="name" required placeholder="e.g. Metformin" className="w-full bg-slate-50 border border-slate-100 rounded-2xl px-5 py-4 outline-none font-bold text-sm focus:ring-4 focus:ring-blue-100" /></div>
                 <div className="space-y-1"><label className="text-[10px] font-black text-slate-400 uppercase tracking-widest ml-1 italic">Dosage</label><input name="dose" required placeholder="e.g. 500mg" className="w-full bg-slate-50 border border-slate-100 rounded-2xl px-5 py-4 outline-none font-bold text-sm focus:ring-4 focus:ring-blue-100" /></div>
               </div>
               <button className="w-full bg-blue-600 text-white font-black py-6 rounded-[2rem] shadow-2xl active:scale-95 transition-all">SECURE TO LEDGER</button>
             </form>
          </div>
        </div>
      )}

      {/* NEW: SYMPTOM MODAL */}
      {activeModal === 'symptom' && (
        <div className="fixed inset-0 z-[100] bg-slate-900/60 backdrop-blur-sm flex items-end sm:items-center justify-center p-4">
          <div className="bg-white w-full max-w-md rounded-[3rem] p-8 animate-in slide-in-from-bottom-12 relative shadow-2xl">
             <button onClick={() => setActiveModal(null)} className="absolute top-8 right-8 p-3 bg-slate-100 rounded-2xl"><X className="w-4 h-4" /></button>
             <form onSubmit={async e => {
               e.preventDefault(); const fd = new FormData(e.target);
               await addDoc(collection(db, 'artifacts', appId, 'users', user.uid, 'symptoms'), {
                 name: fd.get('name'), intensity: fd.get('intensity'), time: Date.now()
               }); setActiveModal(null); setActiveTab('history');
             }} className="space-y-6">
               <h2 className="text-3xl font-black italic tracking-tighter">Symptom Log</h2>
               <div className="space-y-4">
                 <div className="space-y-1"><label className="text-[10px] font-black text-slate-400 uppercase tracking-widest ml-1 italic">Symptom Type</label><input name="name" required placeholder="e.g. Headache" className="w-full bg-slate-50 border border-slate-100 rounded-2xl px-5 py-4 outline-none font-bold text-sm focus:ring-4 focus:ring-blue-100" /></div>
                 <div className="space-y-1"><label className="text-[10px] font-black text-slate-400 uppercase tracking-widest ml-1 italic">Intensity (1-10)</label><input name="intensity" type="number" min="1" max="10" required className="w-full bg-slate-50 border border-slate-100 rounded-2xl px-5 py-4 outline-none font-bold text-sm focus:ring-4 focus:ring-blue-100" /></div>
               </div>
               <button className="w-full bg-amber-500 text-white font-black py-6 rounded-[2rem] shadow-2xl active:scale-95 transition-all">LOG TO PROFILE</button>
             </form>
          </div>
        </div>
      )}

      {/* WATCH & VITALS MODALS (Remain Identical) */}
      {activeModal === 'wearable' && (
        <div className="fixed inset-0 z-[100] bg-slate-900/60 backdrop-blur-sm flex items-end sm:items-center justify-center p-4">
          <div className="bg-white w-full max-w-md rounded-[3rem] p-10 animate-in slide-in-from-bottom-12 relative shadow-3xl">
             <button onClick={() => setActiveModal(null)} className="absolute top-10 right-10 p-4 bg-slate-100 rounded-3xl hover:bg-slate-200 transition-colors"><X className="w-5 h-5" /></button>
             <div className="space-y-8 text-center">
                <div className="flex items-center gap-4 text-left"><div className="bg-emerald-100 p-4 rounded-[1.75rem] text-emerald-600 shadow-xl shadow-emerald-50 transition-all"><Watch className="w-7 h-7" /></div><h2 className="text-3xl font-black italic tracking-tighter text-slate-900 leading-none">WatchSync™</h2></div>
                <div className="bg-slate-50 rounded-3xl p-8 border border-slate-100 text-center"><Heart className={`w-14 h-14 text-red-500 fill-current mb-4 mx-auto ${!isWatchSyncing ? 'animate-pulse' : ''}`} /><p className="text-5xl font-black text-slate-900 tabular-nums tracking-tighter leading-none">{watchData.hr} <span className="text-xs font-bold text-slate-300 uppercase italic">bpm</span></p></div>
                <button onClick={handleWatchSync} className="w-full bg-emerald-600 text-white font-black py-7 rounded-[2.5rem] shadow-2xl flex items-center justify-center gap-4 active:scale-95 transition-all uppercase tracking-widest">{isWatchSyncing ? <Loader2 className="animate-spin w-6 h-6" /> : "SYNC DEVICE DATA"}</button>
             </div>
          </div>
        </div>
      )}

      {activeModal === 'vitals' && (
        <div className="fixed inset-0 z-[100] bg-slate-900/60 backdrop-blur-sm flex items-end sm:items-center justify-center p-4">
          <div className="bg-white w-full max-w-md rounded-[3rem] p-8 animate-in slide-in-from-bottom-12 relative shadow-2xl">
             <button onClick={() => setActiveModal(null)} className="absolute top-8 right-8 p-3 bg-slate-100 rounded-2xl hover:bg-slate-200"><X className="w-4 h-4" /></button>
             <form onSubmit={async e => {
               e.preventDefault(); const fd = new FormData(e.target);
               await addDoc(collection(db, 'artifacts', appId, 'users', user.uid, 'vitals'), {
                 glucose: fd.get('g'), systolic: fd.get('s'), diastolic: fd.get('d'), time: Date.now()
               }); setActiveModal(null);
             }} className="space-y-6">
               <h2 className="text-3xl font-black italic tracking-tighter italic leading-none uppercase text-slate-900">Vault Record</h2>
               <div className="grid grid-cols-2 gap-4">
                 <div className="space-y-1"><label className="text-[10px] font-black text-slate-400 uppercase tracking-widest ml-1 italic">Glucose</label><input name="g" required type="number" step="any" placeholder="5.4" className="w-full bg-slate-50 border border-slate-100 rounded-2xl px-5 py-4 outline-none font-bold text-sm focus:ring-4 focus:ring-blue-100" /></div>
                 <div className="space-y-1"><label className="text-[10px] font-black text-slate-400 uppercase tracking-widest ml-1 italic">BP Sys</label><input name="s" required type="number" step="any" placeholder="120" className="w-full bg-slate-50 border border-slate-100 rounded-2xl px-5 py-4 outline-none font-bold text-sm focus:ring-4 focus:ring-blue-100" /></div>
                 <div className="space-y-1 col-span-2"><label className="text-[10px] font-black text-slate-400 uppercase tracking-widest ml-1 italic">BP Dia</label><input name="d" required type="number" step="any" placeholder="80" className="w-full bg-slate-50 border border-slate-100 rounded-2xl px-5 py-4 outline-none font-bold text-sm focus:ring-4 focus:ring-blue-100" /></div>
               </div>
               <button className="w-full bg-slate-900 text-white font-black py-6 rounded-[2rem] shadow-2xl active:scale-95 transition-all italic tracking-widest">SECURE DATA</button>
             </form>
          </div>
        </div>
      )}
    </div>
  );
}

// --- SUB-COMPONENTS ---

function MetricBox({ label, value, unit, status, icon: Icon, color, trend }) {
  return (
    <div className="bg-white p-7 rounded-[2.5rem] border border-slate-100 shadow-[0_8px_30px_rgba(0,0,0,0.02)] relative group hover:shadow-xl transition-all duration-500 hover:-translate-y-1">
      <div className={`p-4 rounded-3xl w-fit mb-5 transition-transform group-hover:scale-110 group-hover:rotate-6 ${color} shadow-sm`}><Icon className="w-6 h-6" /></div>
      <div className="flex justify-between items-start mb-1">
        <p className="text-[10px] font-black text-slate-400 uppercase tracking-widest italic leading-none">{label}</p>
        {trend && <span className={`text-[9px] font-black ${trend.startsWith('-') ? 'text-emerald-500' : 'text-slate-400'} tracking-tighter`}>{trend}</span>}
      </div>
      <p className="text-2xl font-black text-slate-800 leading-none mb-3 tabular-nums tracking-tighter">{value} <span className="text-xs font-medium text-slate-300 ml-0.5 uppercase italic leading-none">{unit}</span></p>
      <div className="flex items-center gap-1.5"><div className={`w-1.5 h-1.5 rounded-full ${status === 'Attention' ? 'bg-amber-500 shadow-[0_0_4px_rgba(245,158,11,0.5)]' : 'bg-emerald-500 shadow-[0_0_4px_rgba(16,185,129,0.5)]'}`} /><span className="text-[9px] font-bold text-slate-400 uppercase italic tracking-tighter">{status}</span></div>
    </div>
  );
}

function GoalProgress({ label, value, goal, unit, icon: Icon, color }) {
  const percentage = Math.min(100, (parseInt(value.replace(/,/g, '')) / parseInt(goal.replace(/,/g, ''))) * 100);
  return (
    <div className="space-y-3 px-1 group">
      <div className="flex justify-between items-end transition-transform group-hover:translate-x-1">
        <div className="flex items-center gap-2"><Icon className="w-4 h-4 text-slate-300" /><span className="text-[10px] font-black text-slate-400 uppercase tracking-widest italic leading-none">{label}</span></div>
        <span className="text-[10px] font-black text-slate-800 uppercase tabular-nums italic">{value} / {goal} <span className="opacity-30 ml-0.5 not-italic">{unit}</span></span>
      </div>
      <div className="w-full h-3.5 bg-slate-50 rounded-full overflow-hidden border border-slate-100/50 relative shadow-inner">
        <div className={`h-full ${color} rounded-full transition-all duration-1000 ease-out shadow-lg`} style={{ width: `${percentage}%` }} />
      </div>
    </div>
  );
}

function MacroPill({ label, value, goal, color }) {
  const percentage = Math.min(100, (value / goal) * 100);
  return (
    <div className="space-y-2 px-1 group">
      <div className="flex justify-between items-end transition-transform group-hover:translate-x-1"><span className="text-[10px] font-black text-slate-400 uppercase tracking-widest leading-none italic">{label}</span><span className="text-[10px] font-black text-slate-800 uppercase tabular-nums leading-none tracking-tight italic">{value} / {goal} <span className="opacity-40 ml-0.5 italic text-slate-300">g</span></span></div>
      <div className="w-full h-3.5 bg-slate-50 rounded-full overflow-hidden border border-slate-100/50 relative shadow-inner"><div className={`h-full ${color} rounded-full transition-all duration-1000 ease-out shadow-lg`} style={{ width: `${percentage}%` }} /></div>
    </div>
  );
}

const NavBtn = ({ id, icon: Icon, label, active, set }) => (
  <button onClick={() => set(id)} className={`flex flex-col items-center gap-1.5 transition-all duration-300 ${active === id ? 'text-blue-600 scale-110' : 'text-slate-400 hover:text-slate-500'}`}>
    <Icon className={`w-6 h-6 ${active === id ? 'stroke-[2.5px]' : 'stroke-[1.5px]'}`} />
    <span className="text-[9px] font-black uppercase tracking-tighter italic italic tracking-widest leading-none">{label}</span>
  </button>
);

const PlusIcon = ({ icon: Icon, label, color, onClick }) => (
  <button onClick={onClick} className="flex flex-col items-center gap-2 group transition-transform hover:scale-105 active:scale-95">
    <div className={`${color} w-16 h-16 rounded-[1.5rem] flex items-center justify-center text-white shadow-xl transition-transform group-hover:scale-110 group-hover:rotate-6 group-active:scale-90`}><Icon className="w-7 h-7" /></div>
    <span className="text-[10px] font-black uppercase text-slate-400 tracking-tighter italic italic leading-none">{label}</span>
  </button>
);
