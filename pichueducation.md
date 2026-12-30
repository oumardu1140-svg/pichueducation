<!DOCTYPE html>

<html lang="fr">

<head>

&#x20; <meta charset="UTF-8" />

&#x20; <meta name="viewport" content="width=device-width, initial-scale=1.0" />

&#x20; <title>Pichueducation — École numérique 5e/6e primaire (FWB)</title>

&#x20; <link id="faviconLink" rel="icon" href="logo officielle pichueducation.jpg" />

&#x20; <script src="https://cdn.tailwindcss.com"></script>

&#x20; <link rel="preconnect" href="https://fonts.googleapis.com" />

&#x20; <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />

&#x20; <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900\&display=swap" rel="stylesheet" />

&#x20; <style>

&#x20;   :root {

&#x20;     --pichu-logo-url: url('logo officielle pichueducation.jpg');

&#x20;   }

&#x20;   html, body {

&#x20;     font-family: 'Inter', system-ui, -apple-system, sans-serif;

&#x20;     background-color: #f8fafc;

&#x20;     color: #0f172a;

&#x20;     overflow-x: hidden;

&#x20;   }

&#x20;   .tab-panel { display: none; }

&#x20;   .tab-panel.active { display: block; }

&#x20;   .msforms-canvas {

&#x20;     background:

&#x20;       radial-gradient(circle at 0% 0%, rgba(167, 139, 250, 0.22), transparent 42%),

&#x20;       radial-gradient(circle at 100% 100%, rgba(196, 181, 253, 0.26), transparent 45%),

&#x20;       linear-gradient(135deg, #f5f3ff 0%, #ede9fe 55%, #e0e7ff 100%);

&#x20;   }

&#x20;   .pichu-watermark {

&#x20;     position: relative;

&#x20;     overflow: hidden;

&#x20;   }

&#x20;   .pichu-watermark::after {

&#x20;     content: "";

&#x20;     position: absolute;

&#x20;     right: -18px;

&#x20;     bottom: -18px;

&#x20;     width: 140px;

&#x20;     height: 140px;

&#x20;     background-image: var(--pichu-logo-url);

&#x20;     background-size: contain;

&#x20;     background-repeat: no-repeat;

&#x20;     background-position: center;

&#x20;     opacity: 0.06;

&#x20;     pointer-events: none;

&#x20;   }

&#x20;   .print-sheet { display: none; }

&#x20;   @media print {

&#x20;     body { background: #fff !important; }

&#x20;     header, #toastBox, #recoveryBanner, .no-print, .tab-panel, #emailModal, #accessModal { display: none !important; }

&#x20;     .print-sheet.active-print { display: block !important; }

&#x20;     .pichu-watermark::after { opacity: 0.08; }

&#x20;   }

&#x20; </style>

</head>

<body class="min-h-screen flex flex-col">

&#x20; <!-- En-tête principal avec barre d'onglets toujours visible -->

&#x20; <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-slate-200 shadow-sm">

&#x20;   <div class="max-w-7xl mx-auto px-3 sm:px-4 py-2.5 flex flex-col gap-2.5">

&#x20;     <div class="flex items-center justify-between gap-3">

&#x20;       <button type="button" onclick="switchTab('accueil')" class="flex items-center gap-3 text-left min-w-0">

&#x20;         <div class="w-11 h-11 rounded-xl bg-white border border-slate-200 p-1 flex items-center justify-center overflow-hidden shrink-0">

&#x20;           <img

&#x20;             src="logo officielle pichueducation.jpg"

&#x20;             alt="Logo Pichueducation"

&#x20;             class="w-full h-full object-contain"

&#x20;             onerror="applyLogoFallback(this)"

&#x20;           />

&#x20;         </div>

&#x20;         <div class="min-w-0">

&#x20;           <div class="flex items-center gap-2 flex-wrap">

&#x20;             <span class="font-black text-base sm:text-lg tracking-tight text-slate-900">pichueducation</span>

&#x20;             <span id="headerCycleBadge" class="rounded-full bg-blue-900 text-white text-\[10px] font-bold px-2 py-0.5">5e primaire FWB</span>

&#x20;           </div>

&#x20;           <div class="text-\[11px] text-slate-500 truncate">Portail FWB • État v10 • PIN Admin 2202</div>

&#x20;         </div>

&#x20;       </button>



&#x20;       <div class="flex items-center gap-2 shrink-0">

&#x20;         <button type="button" onclick="openAccessModal()" class="rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 px-3 py-1.5 text-xs font-extrabold">

&#x20;           🔑 Code

&#x20;         </button>

&#x20;         <button type="button" onclick="switchTab('admin')" class="relative rounded-xl bg-slate-900 hover:bg-slate-800 text-white px-3 py-1.5 text-xs font-bold">

&#x20;           Admin

&#x20;           <span id="adminNotifBadge" class="hidden ml-1 inline-flex items-center justify-center rounded-full bg-rose-500 text-white text-\[10px] px-1.5 py-0.2">0</span>

&#x20;         </button>

&#x20;       </div>

&#x20;     </div>



&#x20;     <!-- Barre d'onglets complète et responsive -->

&#x20;     <nav id="mainNav" aria-label="Navigation principale" class="flex items-center gap-1.5 flex-wrap pb-0.5"></nav>

&#x20;   </div>

&#x20; </header>



&#x20; <!-- Bannière de récupération / réinitialisation du cache -->

&#x20; <div id="recoveryBanner" class="hidden max-w-7xl w-full mx-auto px-4 pt-3">

&#x20;   <div class="rounded-2xl border border-amber-300 bg-amber-50 px-4 py-3 text-xs sm:text-sm text-amber-950 flex flex-wrap items-center justify-between gap-3">

&#x20;     <div id="recoveryText">Récupération automatique du cache local activée.</div>

&#x20;     <div class="flex items-center gap-2">

&#x20;       <button type="button" onclick="resetCacheV10()" class="rounded-lg bg-amber-900 text-white font-semibold px-3 py-1.5 text-xs hover:bg-amber-800">

&#x20;         Réinitialiser le cache v10

&#x20;       </button>

&#x20;       <button type="button" onclick="document.getElementById('recoveryBanner').classList.add('hidden')" class="text-xs underline font-semibold">

&#x20;         Masquer

&#x20;       </button>

&#x20;     </div>

&#x20;   </div>

&#x20; </div>



&#x20; <!-- Toast -->

&#x20; <div class="max-w-7xl w-full mx-auto px-4 pt-3">

&#x20;   <div id="toastBox" class="hidden rounded-xl border px-4 py-3 text-sm font-medium flex items-center justify-between gap-3">

&#x20;     <span id="toastText"></span>

&#x20;     <button type="button" onclick="hideToast()" class="text-xs underline opacity-75 hover:opacity-100">Fermer</button>

&#x20;   </div>

&#x20; </div>



&#x20; <!-- Contenu principal -->

&#x20; <main class="max-w-7xl w-full mx-auto px-4 py-6 flex-1 space-y-6">

&#x20;   <!-- 1. ACCUEIL -->

&#x20;   <section id="tab-accueil" class="tab-panel active space-y-6">

&#x20;     <div class="pichu-watermark rounded-3xl bg-gradient-to-br from-blue-950 via-blue-800 to-amber-500 text-white p-6 sm:p-10 shadow-sm">

&#x20;       <div class="max-w-3xl space-y-4">

&#x20;         <div class="inline-flex items-center gap-2.5 rounded-full bg-white/15 px-3.5 py-1.5 text-xs font-semibold">

&#x20;           <img src="logo officielle pichueducation.jpg" alt="Pichu" class="w-5 h-5 rounded-full object-cover bg-white" onerror="applyLogoFallback(this)" />

&#x20;           <span>Fédération Wallonie-Bruxelles • Double portail 5e / 6e primaire</span>

&#x20;         </div>

&#x20;         <h1 class="text-3xl sm:text-5xl font-black tracking-tight">

&#x20;           Pichueducation : pilotage scolaire, évaluations \&amp; CEB.

&#x20;         </h1>

&#x20;         <p class="text-white/90 text-sm sm:text-base leading-relaxed">

&#x20;           Verrou de décision le <strong>6 juillet</strong>, ouverture du portail <strong>6e primaire (Nouvelle aventure)</strong> le <strong>10 juillet</strong> (à partir de 2027), bulletins des <strong>6 matières FWB</strong> en moyennes, brouillon d'évaluation avec anti-triche <strong>Pichu Guide</strong>, devoirs anti-IA et <strong>Inspecteur Pichu</strong>.

&#x20;         </p>

&#x20;         <div class="flex flex-wrap gap-3 pt-2">

&#x20;           <button type="button" onclick="switchTab('inscription')" class="rounded-xl bg-white text-blue-950 font-bold px-5 py-2.5 text-sm hover:bg-blue-50">

&#x20;             Connexion / Inscription

&#x20;           </button>

&#x20;           <button type="button" onclick="switchTab('evaluations')" class="rounded-xl bg-amber-400 text-slate-950 font-bold px-5 py-2.5 text-sm hover:bg-amber-300">

&#x20;             📝 Lancer une évaluation

&#x20;           </button>

&#x20;           <button type="button" onclick="switchTab('synthese')" class="rounded-xl bg-white/15 border border-white/30 text-white font-semibold px-5 py-2.5 text-sm hover:bg-white/25">

&#x20;             ✨ Synthèse Pichu Guide

&#x20;           </button>

&#x20;         </div>

&#x20;       </div>

&#x20;     </div>



&#x20;     <div id="portal6eBanner" class="hidden pichu-watermark rounded-2xl border-2 border-indigo-300 bg-indigo-50 p-5 flex flex-wrap items-center justify-between gap-4">

&#x20;       <div class="space-y-1">

&#x20;         <div class="text-xs font-extrabold uppercase tracking-wide text-indigo-700">Nouvelle aventure — Portail 6e primaire actif</div>

&#x20;         <div id="portal6eSummary" class="text-sm font-semibold text-slate-900"></div>

&#x20;       </div>

&#x20;       <button type="button" onclick="switchTab('portail6e')" class="rounded-xl bg-indigo-700 hover:bg-indigo-800 text-white font-bold px-4 py-2 text-sm">

&#x20;         Ouvrir le portail 6e \&amp; CEB

&#x20;       </button>

&#x20;     </div>



&#x20;     <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-4">

&#x20;       <div class="pichu-watermark rounded-2xl bg-white border border-slate-200 p-5">

&#x20;         <div class="text-2xl mb-2">📚</div>

&#x20;         <h2 class="font-bold text-slate-900">Bulletins 6 matières</h2>

&#x20;         <p class="text-sm text-slate-600 mt-1">Moyennes par matière sur 3 périodes + Bilan final, calcul Pichu Guide.</p>

&#x20;       </div>

&#x20;       <div class="pichu-watermark rounded-2xl bg-white border border-slate-200 p-5">

&#x20;         <div class="text-2xl mb-2">📘</div>

&#x20;         <h2 class="font-bold text-slate-900">Devoirs \&amp; Anti-IA</h2>

&#x20;         <p class="text-sm text-slate-600 mt-1">Détection IA Pichu Guide, alerte auto, sanctions \&amp; choix Coté/Non coté.</p>

&#x20;       </div>

&#x20;       <div class="pichu-watermark rounded-2xl bg-white border border-slate-200 p-5">

&#x20;         <div class="text-2xl mb-2">🕵️</div>

&#x20;         <h2 class="font-bold text-slate-900">Inspecteur Pichu</h2>

&#x20;         <p class="text-sm text-slate-600 mt-1">Commentaires officiels, décision de fin d'année \&amp; double autorisation.</p>

&#x20;       </div>

&#x20;       <div class="pichu-watermark rounded-2xl bg-white border border-slate-200 p-5">

&#x20;         <div class="text-2xl mb-2">🎓</div>

&#x20;         <h2 class="font-bold text-slate-900">Portail 6e \&amp; CEB</h2>

&#x20;         <p class="text-sm text-slate-600 mt-1">Décisions AOA, AOB, AOC ou Non obtenu dès le 10 juillet (dès 2027).</p>

&#x20;       </div>

&#x20;     </div>

&#x20;   </section>



&#x20;   <!-- 2. CONNEXION / INSCRIPTION -->

&#x20;   <section id="tab-inscription" class="tab-panel space-y-6">

&#x20;     <div class="rounded-xl border border-red-300 bg-red-50 p-4 text-sm text-red-950 font-semibold flex items-center gap-3">

&#x20;       <img src="logo officielle pichueducation.jpg" alt="Pichu" class="w-8 h-8 rounded-lg object-contain bg-white p-0.5 shrink-0" onerror="applyLogoFallback(this)" />

&#x20;       <span>⚠️ Confidentialité : ton code <strong>PICHU-XXXX</strong> est personnel. Ne le partage qu'à ton <strong>tuteur légal</strong> et à l'<strong>Admin</strong>.</span>

&#x20;     </div>

&#x20;     <div class="grid lg:grid-cols-2 gap-6">

&#x20;       <div class="pichu-watermark rounded-2xl bg-white border border-slate-200 p-6 space-y-4">

&#x20;         <h2 class="text-xl font-extrabold text-slate-900">Connexion élève / parent</h2>

&#x20;         <form onsubmit="handleLoginSubmit(event)" class="space-y-3">

&#x20;           <input id="loginIdInput" type="text" required placeholder="Identifiant ou e-mail (ex: eleve\_demo)" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm" />

&#x20;           <input id="loginCodeInput" type="text" required placeholder="Code d'accès (ex: PICHU-1042)" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm font-mono" />

&#x20;           <button type="submit" class="w-full rounded-xl bg-blue-900 hover:bg-blue-800 text-white font-bold py-2.5 text-sm">Se connecter</button>

&#x20;         </form>

&#x20;       </div>

&#x20;       <div class="pichu-watermark rounded-2xl bg-white border border-slate-200 p-6 space-y-4">

&#x20;         <h2 class="text-xl font-extrabold text-slate-900">Demande d'inscription</h2>

&#x20;         <form onsubmit="handleRegisterStudent(event)" class="space-y-3">

&#x20;           <input id="regUsername" type="text" required placeholder="Nom d'utilisateur élève" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm" />

&#x20;           <div class="grid sm:grid-cols-2 gap-3">

&#x20;             <input id="regEmail" type="email" required placeholder="E-mail élève" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm" />

&#x20;             <input id="regGuardianEmail" type="email" placeholder="E-mail tuteur légal" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm" />

&#x20;           </div>

&#x20;           <button type="submit" class="w-full rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-bold py-2.5 text-sm">Envoyer la demande</button>

&#x20;         </form>

&#x20;       </div>

&#x20;     </div>

&#x20;   </section>



&#x20;   <!-- 3. PICHU GUIDE -->

&#x20;   <section id="tab-guide" class="tab-panel space-y-6">

&#x20;     <div class="pichu-watermark rounded-2xl bg-white border border-slate-200 p-6 space-y-5">

&#x20;       <div class="flex flex-wrap items-center justify-between gap-3">

&#x20;         <div class="flex items-center gap-3">

&#x20;           <img src="logo officielle pichueducation.jpg" alt="Pichu Guide" class="w-12 h-12 rounded-xl object-contain border border-slate-200 p-1" onerror="applyLogoFallback(this)" />

&#x20;           <div>

&#x20;             <h2 class="text-2xl font-extrabold text-slate-900">Pichu Guide \&amp; Journal de classe</h2>

&#x20;             <p class="text-xs text-slate-500">Évaluation la plus proche présélectionnée, flashcards, mini-jeu \&amp; convocations automatiques.</p>

&#x20;           </div>

&#x20;         </div>

&#x20;         <div class="flex flex-wrap gap-2">

&#x20;           <button type="button" onclick="pichuGuideAutoComputeBulletin()" class="rounded-xl bg-emerald-600 text-white font-semibold px-4 py-2 text-xs">

&#x20;             ⚡ Calculer moyennes \&amp; bilan

&#x20;           </button>

&#x20;           <button type="button" onclick="switchTab('synthese')" class="rounded-xl bg-indigo-700 text-white font-semibold px-4 py-2 text-xs">

&#x20;             ✨ Ouvrir Synthèse

&#x20;           </button>

&#x20;         </div>

&#x20;       </div>



&#x20;       <div id="guideNearestBanner" class="rounded-xl border border-emerald-200 bg-emerald-50 p-3.5 text-xs sm:text-sm text-emerald-950 font-semibold"></div>



&#x20;       <div class="grid lg:grid-cols-3 gap-4">

&#x20;         <div class="rounded-xl border border-slate-200 bg-slate-50 p-4 space-y-3">

&#x20;           <div class="font-bold text-slate-900">📇 Flashcards</div>

&#x20;           <div id="flashcardBox" class="rounded-xl bg-white border border-slate-200 p-4 text-sm font-medium text-slate-800 min-h-\[92px] flex items-center justify-center text-center"></div>

&#x20;           <button type="button" onclick="nextFlashcard()" class="w-full rounded-xl bg-blue-900 text-white text-xs font-semibold py-2">Carte suivante</button>

&#x20;         </div>

&#x20;         <div class="rounded-xl border border-slate-200 bg-slate-50 p-4 space-y-3">

&#x20;           <div class="font-bold text-slate-900">🎮 Mini-jeu FWB</div>

&#x20;           <div id="miniGameQuestion" class="text-sm text-slate-700"></div>

&#x20;           <div id="miniGameOptions" class="space-y-1.5"></div>

&#x20;           <div id="miniGameFeedback" class="text-xs font-semibold text-emerald-700"></div>

&#x20;         </div>

&#x20;         <div class="rounded-xl border border-slate-200 bg-slate-50 p-4 space-y-3">

&#x20;           <div class="font-bold text-slate-900">🗓️ Journal de classe \&amp; Convocation</div>

&#x20;           <div id="journalList" class="space-y-2 max-h-44 overflow-y-auto"></div>

&#x20;           <button type="button" onclick="summonDetentionFromGuide()" class="w-full rounded-xl bg-orange-600 text-white text-xs font-bold py-2">

&#x20;             Convocation retenue auto

&#x20;           </button>

&#x20;         </div>

&#x20;       </div>

&#x20;     </div>

&#x20;   </section>



&#x20;   <!-- 4. SYNTHÈSE -->

&#x20;   <section id="tab-synthese" class="tab-panel space-y-6">

&#x20;     <div class="pichu-watermark rounded-2xl bg-white border border-slate-200 p-6 space-y-4">

&#x20;       <div class="flex flex-wrap items-center justify-between gap-3">

&#x20;         <div class="flex items-center gap-3">

&#x20;           <img src="logo officielle pichueducation.jpg" alt="Synthèse" class="w-12 h-12 rounded-xl object-contain border border-slate-200 p-1" onerror="applyLogoFallback(this)" />

&#x20;           <div>

&#x20;             <h2 class="text-2xl font-extrabold text-slate-900">Synthèse Pichu Guide</h2>

&#x20;             <p class="text-xs text-slate-500">Présélection automatique de l'évaluation la plus proche + choix manuel.</p>

&#x20;           </div>

&#x20;         </div>

&#x20;         <span id="nearestEvalBadge" class="rounded-full bg-emerald-100 text-emerald-900 px-3 py-1 text-xs font-bold"></span>

&#x20;       </div>



&#x20;       <div class="flex flex-wrap items-center gap-3">

&#x20;         <select id="syntheseEvalSelect" onchange="renderSynthese()" class="rounded-xl border border-slate-300 bg-white px-3.5 py-2 text-sm font-medium flex-1 min-w-\[240px]"></select>

&#x20;         <button type="button" onclick="generateSyntheseNotes()" class="rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-bold px-4 py-2 text-sm">

&#x20;           Générer la synthèse

&#x20;         </button>

&#x20;       </div>



&#x20;       <div id="syntheseOutput" class="rounded-2xl border border-indigo-200 bg-indigo-50/50 p-5 space-y-3 text-sm text-slate-800"></div>

&#x20;     </div>

&#x20;   </section>



&#x20;   <!-- 5. DEVOIRS (ANTI-IA + COTÉ / NON COTÉ) -->

&#x20;   <section id="tab-devoirs" class="tab-panel space-y-6">

&#x20;     <div class="pichu-watermark rounded-2xl bg-white border border-slate-200 p-6 space-y-5">

&#x20;       <div class="flex flex-wrap items-center justify-between gap-3">

&#x20;         <div class="flex items-center gap-3">

&#x20;           <img src="logo officielle pichueducation.jpg" alt="Devoirs" class="w-12 h-12 rounded-xl object-contain border border-slate-200 p-1" onerror="applyLogoFallback(this)" />

&#x20;           <div>

&#x20;             <h2 class="text-2xl font-extrabold text-slate-900">Devoirs \&amp; Analyse Anti-IA Pichu Guide</h2>

&#x20;             <p class="text-xs text-slate-500">Remise élève, détection IA automatique, sanctions graduées \&amp; décision Coté / Non coté.</p>

&#x20;           </div>

&#x20;         </div>

&#x20;         <div class="flex items-center gap-2">

&#x20;           <select id="devoirsStudentSelect" onchange="renderDevoirs()" class="rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm"></select>

&#x20;           <span id="devoirsTeacherBadge" class="rounded-full bg-slate-100 text-slate-700 px-3 py-1 text-xs font-bold"></span>

&#x20;         </div>

&#x20;       </div>



&#x20;       <form onsubmit="handleAssignHomework(event)" class="rounded-2xl border border-blue-200 bg-blue-50/40 p-4 grid sm:grid-cols-2 lg:grid-cols-4 gap-3">

&#x20;         <input id="hwTitleInput" type="text" required placeholder="Titre du devoir" class="rounded-xl border bg-white px-3 py-2 text-sm" />

&#x20;         <select id="hwSubjectInput" class="rounded-xl border bg-white px-3 py-2 text-sm"></select>

&#x20;         <input id="hwDueDateInput" type="date" required class="rounded-xl border bg-white px-3 py-2 text-sm" />

&#x20;         <button type="submit" class="rounded-xl bg-blue-900 text-white font-bold px-4 py-2 text-sm">+ Donner le devoir</button>

&#x20;         <input id="hwInstructionsInput" type="text" required placeholder="Consignes du devoir..." class="sm:col-span-2 lg:col-span-3 rounded-xl border bg-white px-3 py-2 text-sm" />

&#x20;         <div id="hwAssignStudentsBox" class="flex flex-wrap items-center gap-2 text-xs font-semibold"></div>

&#x20;       </form>



&#x20;       <div id="homeworkList" class="space-y-4"></div>

&#x20;     </div>

&#x20;   </section>



&#x20;   <!-- 6. ÉVALUATIONS (PICHU FORMS + BROUILLON + ANTI-TRICHE) -->

&#x20;   <section id="tab-evaluations" class="tab-panel space-y-6">

&#x20;     <div class="pichu-watermark rounded-2xl bg-white border border-slate-200 p-6 space-y-5">

&#x20;       <div class="flex flex-wrap items-center justify-between gap-3">

&#x20;         <div class="flex items-center gap-3">

&#x20;           <img src="logo officielle pichueducation.jpg" alt="Pichu Forms" class="w-11 h-11 rounded-xl object-contain border border-slate-200 bg-white p-0.5" onerror="applyLogoFallback(this)" />

&#x20;           <div>

&#x20;             <h2 class="text-2xl font-extrabold text-slate-900">Évaluations Pichu Forms</h2>

&#x20;             <p class="text-xs text-slate-600">Brouillon auto-sauvegardé + surveillance anti-triche Pichu Guide.</p>

&#x20;           </div>

&#x20;         </div>

&#x20;         <select id="evalStudentSelect" onchange="loadDraftForActiveEval()" class="rounded-xl border border-slate-300 bg-white px-3.5 py-2 text-sm font-medium"></select>

&#x20;       </div>



&#x20;       <div class="grid lg:grid-cols-3 gap-5">

&#x20;         <div id="evaluationsList" class="lg:col-span-2 space-y-4"></div>



&#x20;         <div class="space-y-4">

&#x20;           <div class="rounded-2xl border border-amber-300 bg-amber-50/70 p-4 space-y-2">

&#x20;             <div class="flex items-center justify-between">

&#x20;               <h3 class="font-extrabold text-amber-950 text-sm">✏️ Brouillon (auto-sauvegardé)</h3>

&#x20;               <span id="draftSaveStatus" class="text-\[11px] font-semibold text-amber-800">Prêt</span>

&#x20;             </div>

&#x20;             <textarea id="evalDraftTextarea" rows="8" oninput="saveEvalDraft()" placeholder="Notes de calcul, schémas, idées..." class="w-full rounded-xl border border-amber-300 bg-white p-3 text-xs"></textarea>

&#x20;           </div>



&#x20;           <div class="rounded-2xl border border-rose-200 bg-rose-50/70 p-4 space-y-2 text-xs">

&#x20;             <div class="flex items-center gap-2 font-extrabold text-rose-950">

&#x20;               <img src="logo officielle pichueducation.jpg" alt="Pichu" class="w-5 h-5 object-contain" onerror="applyLogoFallback(this)" />

&#x20;               <span>🛡️ Anti-triche Pichu Guide</span>

&#x20;             </div>

&#x20;             <p class="text-rose-900">Toute sortie de l'onglet ou perte de focus pendant l'évaluation alerte l'Admin et propose une sanction calibrée.</p>

&#x20;             <div id="antiCheatAlertCount" class="font-bold text-rose-950">Alertes session : 0</div>

&#x20;             <button type="button" onclick="triggerAntiCheatAlert('Simulation manuelle de sortie d’onglet')" class="w-full rounded-xl bg-rose-700 text-white font-bold py-2 text-xs">

&#x20;               Simuler alerte anti-triche

&#x20;             </button>

&#x20;           </div>

&#x20;         </div>

&#x20;       </div>

&#x20;     </div>

&#x20;   </section>



&#x20;   <!-- 7. BULLETINS (6 MATIÈRES FWB EN MOYENNES) -->

&#x20;   <section id="tab-bulletins" class="tab-panel space-y-6">

&#x20;     <div class="pichu-watermark rounded-2xl bg-white border border-slate-200 p-6 space-y-5">

&#x20;       <div class="flex flex-wrap items-center justify-between gap-3">

&#x20;         <div class="flex items-center gap-3">

&#x20;           <img src="logo officielle pichueducation.jpg" alt="Logo" class="w-12 h-12 rounded-xl object-contain border border-slate-200 p-0.5" onerror="applyLogoFallback(this)" />

&#x20;           <div>

&#x20;             <h2 class="text-2xl font-extrabold text-slate-900">Bulletins scolaires — 6 matières FWB</h2>

&#x20;             <p class="text-xs text-slate-500">Strictement les moyennes par matière sur Période 1, Période 2, Période 3 et Bilan final.</p>

&#x20;           </div>

&#x20;         </div>

&#x20;         <div class="flex flex-wrap gap-2">

&#x20;           <select id="bulletinViewStudentSelect" onchange="renderBulletinsTab()" class="rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm"></select>

&#x20;           <select id="bulletinViewPeriodSelect" onchange="renderBulletinsTab()" class="rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm">

&#x20;             <option value="Période 1">Période 1</option>

&#x20;             <option value="Période 2">Période 2</option>

&#x20;             <option value="Période 3">Période 3</option>

&#x20;             <option value="Bilan final">Bilan final</option>

&#x20;           </select>

&#x20;           <button type="button" onclick="pichuGuideAutoComputeBulletin()" class="rounded-xl bg-emerald-600 text-white font-bold px-3 py-2 text-xs">⚡ Calcul Pichu Guide</button>

&#x20;           <button type="button" onclick="printBulletinSheet()" class="rounded-xl bg-blue-900 hover:bg-blue-800 text-white font-bold px-4 py-2 text-sm">🖨️ Imprimer</button>

&#x20;         </div>

&#x20;       </div>

&#x20;       <div id="bulletinSubjectsTableWrap" class="overflow-x-auto"></div>

&#x20;       <div id="bulletinSummaryComment" class="rounded-2xl border border-slate-200 bg-slate-50 p-4 text-sm text-slate-800"></div>

&#x20;     </div>

&#x20;   </section>



&#x20;   <!-- 8. HISTORIQUE DES ÉVALUATIONS -->

&#x20;   <section id="tab-historique" class="tab-panel space-y-6">

&#x20;     <div class="pichu-watermark rounded-2xl bg-white border border-slate-200 p-6 space-y-4">

&#x20;       <div class="flex flex-wrap items-center justify-between gap-3">

&#x20;         <h2 class="text-2xl font-extrabold text-slate-900">Historique des évaluations</h2>

&#x20;         <div class="flex flex-wrap gap-2">

&#x20;           <select id="historyStudentFilter" onchange="renderHistoryTab()" class="rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm"></select>

&#x20;           <select id="historySubjectFilter" onchange="renderHistoryTab()" class="rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm"></select>

&#x20;         </div>

&#x20;       </div>

&#x20;       <div id="historyList" class="space-y-3"></div>

&#x20;     </div>

&#x20;   </section>



&#x20;   <!-- 9. VIE DE CLASSE \& DISCIPLINE / PARENTS -->

&#x20;   <section id="tab-vieclasse" class="tab-panel space-y-6">

&#x20;     <div class="pichu-watermark rounded-2xl bg-white border border-slate-200 p-6 space-y-5">

&#x20;       <div class="flex flex-wrap items-center justify-between gap-3">

&#x20;         <div class="flex items-center gap-3">

&#x20;           <img src="logo officielle pichueducation.jpg" alt="Logo" class="w-12 h-12 rounded-xl object-contain border border-slate-200 p-0.5" onerror="applyLogoFallback(this)" />

&#x20;           <div>

&#x20;             <h2 class="text-2xl font-extrabold text-slate-900">Vie de classe, Discipline \&amp; Courriels</h2>

&#x20;             <p class="text-xs text-slate-500">Retards, retenues, exclusions IA, annonces d'évaluation, courriels reçus \&amp; fiches imprimables.</p>

&#x20;           </div>

&#x20;         </div>

&#x20;         <div class="flex flex-wrap gap-2">

&#x20;           <select id="parentStudentSelect" onchange="renderVieClasse()" class="rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm"></select>

&#x20;           <button type="button" onclick="printDisciplineSheet('retard')" class="rounded-xl bg-amber-400 text-slate-950 font-bold px-3 py-2 text-xs">🖨️ Fiche retard</button>

&#x20;           <button type="button" onclick="printDisciplineSheet('retenue')" class="rounded-xl bg-orange-500 text-white font-bold px-3 py-2 text-xs">🖨️ Fiche retenue</button>

&#x20;           <button type="button" onclick="printDisciplineSheet('exclusion')" class="rounded-xl bg-rose-700 text-white font-bold px-3 py-2 text-xs">🖨️ Fiche exclusion</button>

&#x20;         </div>

&#x20;       </div>



&#x20;       <div id="parentAuthorizationNotice" class="rounded-xl border border-emerald-200 bg-emerald-50 p-3.5 text-xs sm:text-sm text-emerald-950"></div>



&#x20;       <div class="grid lg:grid-cols-2 gap-4">

&#x20;         <div class="rounded-2xl border border-blue-200 bg-blue-50/40 p-4 space-y-2.5">

&#x20;           <h3 class="font-extrabold text-blue-950 text-sm">✉️ Courriels \&amp; annonces d'évaluation</h3>

&#x20;           <div id="parentEmailsList" class="space-y-2 max-h-72 overflow-y-auto"></div>

&#x20;         </div>

&#x20;         <div class="rounded-2xl border border-amber-200 bg-amber-50/50 p-4 space-y-2.5">

&#x20;           <h3 class="font-extrabold text-amber-950 text-sm">🔔 Rappels ciblés \&amp; Discipline</h3>

&#x20;           <div id="parentRemindersList" class="space-y-2 max-h-36 overflow-y-auto"></div>

&#x20;           <div id="parentDisciplineBox" class="rounded-xl bg-white border p-3 text-xs space-y-1"></div>

&#x20;         </div>

&#x20;       </div>



&#x20;       <div class="rounded-2xl border border-slate-200 p-4 space-y-2">

&#x20;         <h3 class="font-extrabold text-slate-900 text-sm">💬 Messagerie</h3>

&#x20;         <div id="parentMessagesList" class="space-y-1.5 max-h-36 overflow-y-auto text-xs"></div>

&#x20;         <form onsubmit="sendParentMessage(event)" class="flex gap-2">

&#x20;           <input id="parentMsgInput" type="text" placeholder="Écrire un message..." class="flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs" />

&#x20;           <button type="submit" class="rounded-xl bg-slate-900 text-white font-semibold px-4 py-2 text-xs">Envoyer</button>

&#x20;         </form>

&#x20;       </div>

&#x20;     </div>

&#x20;   </section>



&#x20;   <!-- 10. INSPECTEUR PICHU -->

&#x20;   <section id="tab-inspecteur" class="tab-panel space-y-6">

&#x20;     <div class="pichu-watermark rounded-2xl bg-white border border-indigo-200 p-6 space-y-5">

&#x20;       <div class="flex flex-wrap items-center justify-between gap-3">

&#x20;         <div class="flex items-center gap-3">

&#x20;           <img src="logo officielle pichueducation.jpg" alt="Inspecteur Pichu" class="w-12 h-12 rounded-xl object-contain border border-indigo-200 p-1" onerror="applyLogoFallback(this)" />

&#x20;           <div>

&#x20;             <h2 class="text-2xl font-extrabold text-indigo-950">Inspecteur Pichu — Décision de fin d'année</h2>

&#x20;             <p class="text-xs text-slate-600">Commentaires professeur \&amp; inspecteur, motif, date de notification \&amp; double autorisation pour le portail 6e.</p>

&#x20;           </div>

&#x20;         </div>

&#x20;         <select id="inspectorStudentSelect" onchange="renderInspectorSection()" class="rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm"></select>

&#x20;       </div>



&#x20;       <div id="inspectorSubjectMatrix" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-3"></div>



&#x20;       <div class="grid lg:grid-cols-2 gap-4">

&#x20;         <div class="space-y-2">

&#x20;           <label class="text-xs font-bold text-slate-700">Commentaire professeur</label>

&#x20;           <textarea id="inspectorTeacherComment" rows="4" class="w-full rounded-xl border border-slate-300 p-3 text-sm"></textarea>

&#x20;         </div>

&#x20;         <div class="space-y-2">

&#x20;           <div class="flex items-center justify-between">

&#x20;             <label class="text-xs font-bold text-indigo-950">Commentaire officiel Inspecteur Pichu</label>

&#x20;             <button type="button" onclick="inspectorDraftComment()" class="rounded-lg bg-indigo-100 text-indigo-900 font-bold px-2.5 py-1 text-xs">Rédiger auto</button>

&#x20;           </div>

&#x20;           <textarea id="inspectorOfficialComment" rows="4" class="w-full rounded-xl border border-indigo-300 p-3 text-sm"></textarea>

&#x20;         </div>

&#x20;       </div>



&#x20;       <div class="grid sm:grid-cols-3 gap-3">

&#x20;         <select id="inspectorDecisionSelect" class="rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm">

&#x20;           <option value="AOA">AOA — Passage automatique</option>

&#x20;           <option value="AOB">AOB — Passage avec remédiation</option>

&#x20;           <option value="AOC">AOC — Ajournement / Révision</option>

&#x20;           <option value="Non obtenu">Non obtenu</option>

&#x20;         </select>

&#x20;         <input id="inspectorReasonInput" type="text" placeholder="Raison de la décision..." class="rounded-xl border border-slate-300 px-3 py-2 text-sm" />

&#x20;         <input id="inspectorNotifyDateInput" type="date" class="rounded-xl border border-slate-300 px-3 py-2 text-sm" />

&#x20;       </div>



&#x20;       <div class="flex flex-wrap items-center justify-between gap-4 rounded-xl border border-emerald-200 bg-emerald-50 p-4">

&#x20;         <div class="flex flex-wrap gap-4 text-xs font-bold text-emerald-950">

&#x20;           <label class="flex items-center gap-2 cursor-pointer">

&#x20;             <input id="authAdminCheck" type="checkbox" />

&#x20;             Autorisation Admin (PIN 2202)

&#x20;           </label>

&#x20;           <label class="flex items-center gap-2 cursor-pointer">

&#x20;             <input id="authInspectorCheck" type="checkbox" />

&#x20;             Autorisation Inspecteur Pichu

&#x20;           </label>

&#x20;         </div>

&#x20;         <button type="button" onclick="saveInspectorDecision()" class="rounded-xl bg-indigo-700 hover:bg-indigo-800 text-white font-bold px-5 py-2.5 text-sm">

&#x20;           Enregistrer \&amp; programmer la notification

&#x20;         </button>

&#x20;       </div>

&#x20;     </div>

&#x20;   </section>



&#x20;   <!-- 11. PORTAIL 6E (CEB) -->

&#x20;   <section id="tab-portail6e" class="tab-panel space-y-6">

&#x20;     <div class="pichu-watermark rounded-2xl bg-white border border-indigo-200 p-6 space-y-5">

&#x20;       <div class="flex flex-wrap items-center justify-between gap-3">

&#x20;         <div class="flex items-center gap-3">

&#x20;           <img src="logo officielle pichueducation.jpg" alt="Pichu 6e" class="w-12 h-12 rounded-xl object-contain border border-indigo-200 p-1" onerror="applyLogoFallback(this)" />

&#x20;           <div>

&#x20;             <h2 class="text-2xl font-extrabold text-indigo-950">Portail 6e primaire — Nouvelle aventure (CEB)</h2>

&#x20;             <p class="text-xs text-slate-600">Ouvert chaque 10 juillet à partir de 2027 (ou via simulation Admin).</p>

&#x20;           </div>

&#x20;         </div>

&#x20;         <button type="button" onclick="printCebSheet()" class="rounded-xl bg-indigo-700 hover:bg-indigo-800 text-white font-bold px-4 py-2 text-sm">

&#x20;           🖨️ Imprimer la fiche CEB

&#x20;         </button>

&#x20;       </div>

&#x20;       <div id="portal6eGateNotice" class="rounded-xl border border-amber-300 bg-amber-50 p-4 text-sm text-amber-950"></div>

&#x20;       <div id="portal6eDecisionCard" class="rounded-2xl border border-slate-200 bg-slate-50 p-5 space-y-2"></div>

&#x20;     </div>

&#x20;   </section>



&#x20;   <!-- 12. ADMIN -->

&#x20;   <section id="tab-admin" class="tab-panel space-y-6">

&#x20;     <div id="adminLockCard" class="max-w-md rounded-2xl bg-white border border-slate-200 p-6 space-y-4">

&#x20;       <div class="flex items-center gap-3">

&#x20;         <img src="logo officielle pichueducation.jpg" alt="Admin" class="w-10 h-10 rounded-xl object-contain border border-slate-200 p-0.5" onerror="applyLogoFallback(this)" />

&#x20;         <h2 class="text-xl font-extrabold text-slate-900">Connexion Admin</h2>

&#x20;       </div>

&#x20;       <p class="text-sm text-slate-600">Code PIN administrateur : <strong>2202</strong>.</p>

&#x20;       <input id="adminPinInput" type="password" placeholder="PIN Admin" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm" />

&#x20;       <button type="button" onclick="unlockAdmin()" class="rounded-xl bg-slate-900 text-white font-semibold px-5 py-2.5 text-sm hover:bg-slate-800">

&#x20;         Déverrouiller Admin

&#x20;       </button>

&#x20;     </div>



&#x20;     <div id="adminDashboard" class="hidden space-y-6">

&#x20;       <div class="rounded-2xl bg-white border border-slate-200 p-5 flex flex-wrap items-center justify-between gap-3">

&#x20;         <div>

&#x20;           <h2 class="text-2xl font-extrabold text-slate-900">Tableau de bord Admin</h2>

&#x20;           <p class="text-xs text-slate-500">Clé : <code class="font-mono">pichueducation\_state\_v10</code> • <span id="lastUpdatedLabel"></span></p>

&#x20;         </div>

&#x20;         <div class="flex flex-wrap items-center gap-2">

&#x20;           <button type="button" onclick="markAllAdminNotificationsRead()" class="rounded-xl bg-emerald-600 text-white px-3.5 py-2 text-xs font-bold">Tout marquer comme lu</button>

&#x20;           <button type="button" onclick="resetCacheV10()" class="rounded-xl bg-slate-200 text-slate-900 px-3.5 py-2 text-xs font-bold">Reset cache</button>

&#x20;         </div>

&#x20;       </div>



&#x20;       <div class="pichu-watermark rounded-2xl bg-white border border-indigo-200 p-5 space-y-3">

&#x20;         <h3 class="text-base font-extrabold text-indigo-950">🔔 Notifications automatiques (Évaluations \&amp; Anti-triche Pichu Guide)</h3>

&#x20;         <div id="adminNotificationsList" class="space-y-2.5"></div>

&#x20;       </div>



&#x20;       <div class="flex flex-wrap gap-2">

&#x20;         <button type="button" onclick="switchAdminSection('general')" class="rounded-xl bg-slate-900 text-white px-4 py-2 text-xs font-bold">Inscriptions \&amp; Comptes</button>

&#x20;         <button type="button" onclick="switchAdminSection('bulletins')" class="rounded-xl bg-white border border-slate-300 text-slate-800 px-4 py-2 text-xs font-bold">Bulletins (6 matières)</button>

&#x20;         <button type="button" onclick="switchAdminSection('forms')" class="rounded-xl bg-white border border-slate-300 text-slate-800 px-4 py-2 text-xs font-bold">Pichu Forms</button>

&#x20;         <button type="button" onclick="switchAdminSection('rappels')" class="rounded-xl bg-amber-400 text-slate-950 px-4 py-2 text-xs font-extrabold">🔔 Rappel évaluation</button>

&#x20;         <button type="button" onclick="switchAdminSection('anticheat')" class="rounded-xl bg-rose-600 text-white px-4 py-2 text-xs font-extrabold">🛡️ Anti-triche Pichu Guide</button>

&#x20;         <button type="button" onclick="switchAdminSection('discipline')" class="rounded-xl bg-white border border-slate-300 text-slate-800 px-4 py-2 text-xs font-bold">Retards \&amp; Exclusions IA</button>

&#x20;         <button type="button" onclick="switchAdminSection('cycle6e')" class="rounded-xl bg-white border border-slate-300 text-slate-800 px-4 py-2 text-xs font-bold">6 juillet \&amp; Portail 6e (CEB)</button>

&#x20;         <button type="button" onclick="switchAdminSection('outbox')" class="rounded-xl bg-white border border-slate-300 text-slate-800 px-4 py-2 text-xs font-bold">✉️ Outbox</button>

&#x20;       </div>



&#x20;       <div id="admin-sec-general" class="admin-sec rounded-2xl bg-white border border-slate-200 p-6 space-y-4">

&#x20;         <h3 class="text-lg font-bold text-amber-950">File d'attente des inscriptions</h3>

&#x20;         <div id="pendingRegistrationsList" class="space-y-2"></div>

&#x20;         <h3 class="text-lg font-bold pt-2">Comptes élèves</h3>

&#x20;         <div id="adminStudentsList" class="space-y-2 text-sm"></div>

&#x20;       </div>



&#x20;       <div id="admin-sec-bulletins" class="admin-sec hidden rounded-2xl bg-white border border-slate-200 p-6 space-y-4">

&#x20;         <div class="flex flex-wrap gap-2">

&#x20;           <select id="bulletinStudentSelect" onchange="renderAdminBulletins()" class="rounded-xl border border-slate-300 px-3 py-2 text-sm"></select>

&#x20;           <select id="bulletinPeriodSelect" onchange="renderAdminBulletins()" class="rounded-xl border border-slate-300 px-3 py-2 text-sm">

&#x20;             <option value="Période 1">Période 1</option>

&#x20;             <option value="Période 2">Période 2</option>

&#x20;             <option value="Période 3">Période 3</option>

&#x20;             <option value="Bilan final">Bilan final</option>

&#x20;           </select>

&#x20;           <input id="bulletinReleaseDateInput" type="date" onchange="saveBulletinMeta()" class="rounded-xl border border-slate-300 px-3 py-2 text-sm" />

&#x20;         </div>

&#x20;         <form onsubmit="handleAddGrade(event)" class="grid sm:grid-cols-4 gap-3 rounded-xl border p-4">

&#x20;           <select id="gradeSubjectInput" class="rounded-xl border border-slate-300 px-3 py-2 text-sm bg-white"></select>

&#x20;           <input id="gradeTitleInput" type="text" required placeholder="Titre évaluation" class="rounded-xl border border-slate-300 px-3 py-2 text-sm" />

&#x20;           <div class="flex gap-2">

&#x20;             <input id="gradeScoreInput" type="number" step="0.5" min="0" required placeholder="Note" class="w-1/2 rounded-xl border border-slate-300 px-3 py-2 text-sm" />

&#x20;             <input id="gradeMaxInput" type="number" min="1" value="20" required class="w-1/2 rounded-xl border border-slate-300 px-3 py-2 text-sm" />

&#x20;           </div>

&#x20;           <button type="submit" class="rounded-xl bg-emerald-600 text-white font-bold px-4 py-2 text-sm">+ Ajouter</button>

&#x20;         </form>

&#x20;         <div id="adminBulletinGradesList" class="space-y-2"></div>

&#x20;       </div>



&#x20;       <div id="admin-sec-forms" class="admin-sec hidden rounded-3xl border border-purple-200 msforms-canvas p-5 space-y-4">

&#x20;         <div class="bg-\[#5b5fc7] text-white rounded-2xl px-4 py-3 flex flex-wrap items-center justify-between gap-3">

&#x20;           <input id="msfTitleInput" type="text" value="Évaluation FWB" oninput="state.msfDraft.title=this.value;saveState();" class="bg-transparent font-bold text-lg text-white focus:outline-none" />

&#x20;           <div class="flex flex-wrap gap-2 text-xs">

&#x20;             <button type="button" onclick="generatePdfFallbackQuiz()" class="rounded-lg bg-amber-300 text-slate-950 font-bold px-3 py-1.5">📄 PDF -> Quiz</button>

&#x20;             <button type="button" onclick="toggleFormsQr()" class="rounded-lg bg-white/15 px-3 py-1.5 font-semibold">📱 QR Code</button>

&#x20;             <button type="button" onclick="requestFormsAuthorization()" class="rounded-lg bg-emerald-400 text-slate-950 font-bold px-3 py-1.5">✅ Autorisation</button>

&#x20;           </div>

&#x20;         </div>

&#x20;         <div id="msfExtraBox" class="hidden rounded-2xl bg-white border p-4 text-xs"></div>

&#x20;         <div class="rounded-2xl bg-white border p-5 space-y-3">

&#x20;           <div class="flex flex-wrap gap-2">

&#x20;             <select id="msfSubjectSelect" onchange="state.msfDraft.subject=this.value;saveState();" class="rounded-xl border px-3 py-2 text-sm bg-white"></select>

&#x20;             <button type="button" onclick="addMsfQuestion('choice')" class="rounded-lg bg-purple-50 border px-3 py-1.5 text-xs font-semibold">+ QCM</button>

&#x20;             <button type="button" onclick="publishMsfEvaluation()" class="ml-auto rounded-xl bg-emerald-600 text-white font-bold px-4 py-2 text-sm">Publier \&amp; notifier élèves</button>

&#x20;           </div>

&#x20;           <div id="msfQuestionsBuilder" class="space-y-2"></div>

&#x20;         </div>

&#x20;       </div>



&#x20;       <div id="admin-sec-rappels" class="admin-sec hidden pichu-watermark rounded-2xl bg-white border border-amber-300 p-6 space-y-4">

&#x20;         <h3 class="text-xl font-extrabold text-slate-900">🔔 Rappel évaluation (ciblage strict)</h3>

&#x20;         <div class="rounded-2xl border border-indigo-200 bg-indigo-50/70 p-4 space-y-3">

&#x20;           <div class="flex flex-wrap items-center justify-between gap-3">

&#x20;             <div>

&#x20;               <div class="text-sm font-extrabold text-indigo-950">⚡ Automatisations Pichu Guide — Étudier les évaluations à venir</div>

&#x20;               <div class="text-xs text-slate-600">Configure l'envoi automatique de rappels aux élèves assignés avant chaque évaluation.</div>

&#x20;             </div>

&#x20;             <label class="flex items-center gap-2 rounded-xl bg-white border border-indigo-200 px-3.5 py-2 text-xs font-bold cursor-pointer">

&#x20;               <input id="autoReminderEnabledToggle" type="checkbox" onchange="saveAutoReminderConfig()" />

&#x20;               Activer les rappels auto Pichu Guide

&#x20;             </label>

&#x20;           </div>

&#x20;           <div class="flex flex-wrap items-center gap-3 text-xs">

&#x20;             <label class="flex items-center gap-2 font-semibold text-slate-800">

&#x20;               Fenêtre d'anticipation :

&#x20;               <select id="autoReminderDaysSelect" onchange="saveAutoReminderConfig()" class="rounded-xl border border-slate-300 bg-white px-3 py-1.5 font-bold">

&#x20;                 <option value="1">J-1 (veille)</option>

&#x20;                 <option value="3">J-3 (3 jours avant)</option>

&#x20;                 <option value="7">J-7 (1 semaine avant)</option>

&#x20;                 <option value="14">J-14 (2 semaines avant)</option>

&#x20;               </select>

&#x20;             </label>

&#x20;             <button type="button" onclick="runPichuGuideAutoReminders(true)" class="rounded-xl bg-indigo-700 hover:bg-indigo-800 text-white font-bold px-4 py-2">

&#x20;               ⚡ Lancer la passe Pichu Guide maintenant

&#x20;             </button>

&#x20;             <span id="autoReminderLastRun" class="text-slate-600 font-medium"></span>

&#x20;           </div>

&#x20;         </div>

&#x20;         <div class="grid md:grid-cols-2 gap-4">

&#x20;           <select id="reminderEvalSelect" onchange="renderReminderRecipients()" class="rounded-xl border border-slate-300 bg-white px-3.5 py-2.5 text-sm"></select>

&#x20;           <input id="reminderCustomNote" type="text" placeholder="Message complémentaire..." class="rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm" />

&#x20;         </div>

&#x20;         <div id="reminderRecipientsList" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-2"></div>

&#x20;         <div id="reminderPreviewBox" class="rounded-xl border border-blue-200 bg-blue-50/50 p-3.5 text-xs"></div>

&#x20;         <button type="button" onclick="sendTargetedReminders()" class="rounded-xl bg-amber-400 text-slate-950 font-extrabold px-5 py-2.5 text-sm">

&#x20;           Envoyer les rappels aux élèves assignés

&#x20;         </button>

&#x20;       </div>



&#x20;       <div id="admin-sec-anticheat" class="admin-sec hidden pichu-watermark rounded-2xl bg-white border border-rose-300 p-6 space-y-5">

&#x20;         <div class="flex flex-wrap items-center justify-between gap-3">

&#x20;           <div class="flex items-center gap-3">

&#x20;             <img src="logo officielle pichueducation.jpg" alt="Anti-triche Pichu Guide" class="w-12 h-12 rounded-xl object-contain border border-rose-200 p-1" onerror="applyLogoFallback(this)" />

&#x20;             <div>

&#x20;               <h3 class="text-xl font-extrabold text-rose-950">🛡️ Anti-triche Pichu Guide — Puissance \&amp; Réglages</h3>

&#x20;               <p class="text-xs text-slate-600">Choisissez le niveau de détection, le seuil d'escalade et la sanction par défaut.</p>

&#x20;             </div>

&#x20;           </div>

&#x20;           <span id="antiCheatPowerBadge" class="rounded-full bg-rose-100 text-rose-900 px-3.5 py-1 text-xs font-extrabold"></span>

&#x20;         </div>



&#x20;         <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-3">

&#x20;           <button type="button" onclick="setAntiCheatPower('doux')" data-power-btn="doux" class="rounded-2xl border p-4 text-left transition">

&#x20;             <div class="font-extrabold text-sm">🟢 Doux</div>

&#x20;             <div class="text-xs text-slate-600 mt-1">Tolérance élevée, alerte après 3 sorties.</div>

&#x20;           </button>

&#x20;           <button type="button" onclick="setAntiCheatPower('standard')" data-power-btn="standard" class="rounded-2xl border p-4 text-left transition">

&#x20;             <div class="font-extrabold text-sm">🟡 Standard</div>

&#x20;             <div class="text-xs text-slate-600 mt-1">Équilibré, alerte dès 2 sorties d'onglet.</div>

&#x20;           </button>

&#x20;           <button type="button" onclick="setAntiCheatPower('strict')" data-power-btn="strict" class="rounded-2xl border p-4 text-left transition">

&#x20;             <div class="font-extrabold text-sm">🟠 Strict</div>

&#x20;             <div class="text-xs text-slate-600 mt-1">Alerte immédiate + retenue recommandée dès 2.</div>

&#x20;           </button>

&#x20;           <button type="button" onclick="setAntiCheatPower('ultra')" data-power-btn="ultra" class="rounded-2xl border p-4 text-left transition">

&#x20;             <div class="font-extrabold text-sm">🔴 Ultra</div>

&#x20;             <div class="text-xs text-slate-600 mt-1">Détection maximale (onglet, focus, copie) + annulation.</div>

&#x20;           </button>

&#x20;         </div>



&#x20;         <div class="grid sm:grid-cols-3 gap-4 rounded-2xl border border-slate-200 bg-slate-50 p-4 text-xs">

&#x20;           <label class="space-y-1">

&#x20;             <span class="font-bold text-slate-800">Seuil d'escalade (alertes)</span>

&#x20;             <input id="antiCheatThresholdInput" type="number" min="1" max="10" onchange="saveAntiCheatConfig()" class="w-full rounded-xl border bg-white px-3 py-2 text-sm font-bold" />

&#x20;           </label>

&#x20;           <label class="flex items-center gap-2 font-bold text-slate-800 pt-5 cursor-pointer">

&#x20;             <input id="antiCheatBlockCopyToggle" type="checkbox" onchange="saveAntiCheatConfig()" />

&#x20;             Bloquer copier/coller en évaluation

&#x20;           </label>

&#x20;           <label class="flex items-center gap-2 font-bold text-slate-800 pt-5 cursor-pointer">

&#x20;             <input id="antiCheatAutoDetentionToggle" type="checkbox" onchange="saveAntiCheatConfig()" />

&#x20;             Retenue auto au seuil atteint

&#x20;           </label>

&#x20;         </div>

&#x20;       </div>

&#x20;       <button type="button" onclick="document.getElementById('emailModal').classList.add('hidden')" class="font-bold">✕</button>

&#x20;     </div>

&#x20;     <div id="emailModalMeta" class="text-xs text-slate-500"></div>

&#x20;     <div id="emailModalBody" class="rounded-xl bg-slate-50 border p-4 text-sm whitespace-pre-line"></div>

&#x20;     <div class="flex justify-end gap-2">

&#x20;       <button type="button" onclick="copyEmailModal()" class="rounded-xl bg-slate-200 px-4 py-2 text-xs font-semibold">Copier</button>

&#x20;       <button type="button" onclick="document.getElementById('emailModal').classList.add('hidden')" class="rounded-xl bg-slate-900 text-white px-4 py-2 text-xs font-semibold">Fermer</button>

&#x20;     </div>

&#x20;   </div>

&#x20; </div>



&#x20; <!-- Feuilles imprimables -->

&#x20; <div id="printBulletinSheet" class="print-sheet pichu-watermark max-w-3xl mx-auto p-8 space-y-5"></div>

&#x20; <div id="printCebSheet" class="print-sheet pichu-watermark max-w-3xl mx-auto p-8 space-y-5"></div>

&#x20; <div id="printDisciplineSheet" class="print-sheet pichu-watermark max-w-3xl mx-auto p-8 space-y-5"></div>



&#x20; <script>

&#x20;   const ADMIN\_PIN = '2202';

&#x20;   const STORAGE\_KEY = 'pichueducation\_state\_v10';

&#x20;   const LOGO\_SRC = 'logo officielle pichueducation.jpg';

&#x20;   const SVG\_FALLBACK\_DATA\_URI = "data:image/svg+xml;utf8," + encodeURIComponent(

&#x20;     `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120"><rect width="120" height="120" rx="24" fill="#1e3a8a"/><circle cx="60" cy="56" r="28" fill="#facc15"/><text x="60" y="66" text-anchor="middle" font-family="Inter,sans-serif" font-size="28" font-weight="900" fill="#0f172a">PE</text><text x="60" y="106" text-anchor="middle" font-family="Inter,sans-serif" font-size="13" font-weight="700" fill="#ffffff">PICHU</text></svg>`

&#x20;   );



&#x20;   function applyLogoFallback(img) {

&#x20;     if (!img || img.dataset.fallbackApplied) return;

&#x20;     img.dataset.fallbackApplied = '1';

&#x20;     img.src = SVG\_FALLBACK\_DATA\_URI;

&#x20;   }



&#x20;   const FWB\_SUBJECTS = \[

&#x20;     'Éducation culturelle et artistiques',

&#x20;     'Formations manuelle techniques et technologiques',

&#x20;     'Néerlandais',

&#x20;     'Éveil',

&#x20;     'Français',

&#x20;     'Mathématiques'

&#x20;   ];

&#x20;   const PERIODS = \['Période 1', 'Période 2', 'Période 3', 'Bilan final'];



&#x20;   const TAB\_META = \[

&#x20;     { id: 'accueil', label: 'Accueil' },

&#x20;     { id: 'inscription', label: 'Connexion / Inscription' },

&#x20;     { id: 'guide', label: 'Pichu Guide' },

&#x20;     { id: 'synthese', label: 'Synthèse' },

&#x20;     { id: 'devoirs', label: 'Devoirs' },

&#x20;     { id: 'evaluations', label: 'Évaluations' },

&#x20;     { id: 'bulletins', label: 'Bulletins' },

&#x20;     { id: 'historique', label: 'Historique évaluations' },

&#x20;     { id: 'vieclasse', label: 'Vie de classe' },

&#x20;     { id: 'inspecteur', label: 'Inspecteur Pichu' },

&#x20;     { id: 'portail6e', label: 'Portail 6e (CEB)' }

&#x20;   ];



&#x20;   function emptyPeriods() {

&#x20;     return {

&#x20;       'Période 1': { releaseDate: '2026-12-20', manualAvg: '', comment: '', grades: \[{ subject: 'Éducation culturelle et artistiques', title: 'Module 1', score: 17, maxScore: 20 }] },

&#x20;       'Période 2': { releaseDate: '2027-03-31', manualAvg: '', comment: '', grades: \[] },

&#x20;       'Période 3': { releaseDate: '2027-06-25', manualAvg: '', comment: '', grades: \[] },

&#x20;       'Bilan final': { releaseDate: '2027-07-06', manualAvg: '', comment: '', grades: \[] }

&#x20;     };

&#x20;   }



&#x20;   function getDefaultState() {

&#x20;     return {

&#x20;       version: 10,

&#x20;       activeTab: 'accueil',

&#x20;       adminUnlocked: false,

&#x20;       unlockedByCode: false,

&#x20;       visitorCode: 'PICHU2026',

&#x20;       simulateJuly10: false,

&#x20;       antiCheatConfig: {

&#x20;         power: 'standard',

&#x20;         threshold: 2,

&#x20;         blockCopy: false,

&#x20;         autoDetention: false

&#x20;       },

&#x20;       autoReminderConfig: {

&#x20;         enabled: true,

&#x20;         daysBefore: 3,

&#x20;         lastRun: '',

&#x20;         sentKeys: \[]

&#x20;       },

&#x20;       pendingRegistrations: \[],

&#x20;       students: \[

&#x20;         {

&#x20;           id: 'stu-1',

&#x20;           username: 'eleve\_demo',

&#x20;           email: 'demo@pichueducation.be',

&#x20;           guardianEmail: 'parent.demo@pichueducation.be',

&#x20;           accessCode: 'PICHU-1042',

&#x20;           approved: true,

&#x20;           periods: emptyPeriods(),

&#x20;           remarks: \[],

&#x20;           retards: \[],

&#x20;           detentions: \[],

&#x20;           exclusions: \[],

&#x20;           messages: \[{ from: 'École FWB', text: 'Bienvenue sur Pichueducation.', date: '2026-09-01' }],

&#x20;           inbox: \[],

&#x20;           reminders: \[],

&#x20;           drafts: {},

&#x20;           ceb: { decision: '', date: '' },

&#x20;           inspectorDecision: {

&#x20;             decision: 'AOA',

&#x20;             reason: '',

&#x20;             teacherComment: '',

&#x20;             inspectorComment: '',

&#x20;             notifyDate: '2027-07-06',

&#x20;             adminAuthorized: false,

&#x20;             inspectorAuthorized: false,

&#x20;             notified: false

&#x20;           }

&#x20;         }

&#x20;       ],

&#x20;       homeworks: \[

&#x20;         {

&#x20;           id: 'hw-1',

&#x20;           title: 'Résumé d’un article en français',

&#x20;           subject: 'Français',

&#x20;           dueDate: '2027-01-25',

&#x20;           instructions: 'Rédige un résumé personnel en 5 phrases maximum sans copier-coller.',

&#x20;           assignedStudentIds: \['stu-1'],

&#x20;           submissions: \[]

&#x20;         }

&#x20;       ],

&#x20;       journalEvaluations: \[

&#x20;         { id: 'ev-1', title: 'Fractions \& équivalences', subject: 'Mathématiques', date: '2027-01-18', maxScore: 20, assignedStudentIds: \['stu-1'] },

&#x20;         { id: 'ev-2', title: 'Accord du participe passé', subject: 'Français', date: '2027-02-04', maxScore: 20, assignedStudentIds: \['stu-1'] }

&#x20;       ],

&#x20;       formEvals: \[

&#x20;         {

&#x20;           id: 'form-1',

&#x20;           title: 'Mathématiques — Fractions (5e FWB)',

&#x20;           subject: 'Mathématiques',

&#x20;           maxScore: 20,

&#x20;           authorizedByAdmin: true,

&#x20;           questions: \[

&#x20;             { id: 'q1', type: 'choice', prompt: 'Quelle fraction vaut 1/2 ?', options: \['2/4', '1/5', '3/8'], correctIndex: 0 }

&#x20;           ]

&#x20;         }

&#x20;       ],

&#x20;       evalHistory: \[],

&#x20;       adminNotifications: \[],

&#x20;       msfDraft: {

&#x20;         title: 'Évaluation FWB',

&#x20;         subject: 'Mathématiques',

&#x20;         maxScore: 20,

&#x20;         questions: \[

&#x20;           { id: 'dq1', type: 'choice', prompt: 'Question exemple :', options: \['Réponse A', 'Réponse B'], correctIndex: 0 }

&#x20;         ]

&#x20;       },

&#x20;       outbox: \[]

&#x20;     };

&#x20;   }



&#x20;   function normalizeState(raw) {

&#x20;     const def = getDefaultState();

&#x20;     if (!raw || typeof raw !== 'object') return def;

&#x20;     const students = Array.isArray(raw.students) \&\& raw.students.length

&#x20;       ? raw.students.map((s, idx) => ({

&#x20;           id: s.id || 'stu-' + (idx + 1),

&#x20;           username: s.username || 'eleve\_' + (idx + 1),

&#x20;           email: s.email || 'eleve@exemple.be',

&#x20;           guardianEmail: s.guardianEmail || '',

&#x20;           accessCode: s.accessCode || 'PICHU-' + String(1000 + idx),

&#x20;           approved: s.approved !== false,

&#x20;           periods: { ...emptyPeriods(), ...(s.periods || {}) },

&#x20;           remarks: Array.isArray(s.remarks) ? s.remarks : \[],

&#x20;           retards: Array.isArray(s.retards) ? s.retards : \[],

&#x20;           detentions: Array.isArray(s.detentions) ? s.detentions : \[],

&#x20;           exclusions: Array.isArray(s.exclusions) ? s.exclusions : \[],

&#x20;           messages: Array.isArray(s.messages) ? s.messages : \[],

&#x20;           inbox: Array.isArray(s.inbox) ? s.inbox : \[],

&#x20;           reminders: Array.isArray(s.reminders) ? s.reminders : \[],

&#x20;           drafts: s.drafts \&\& typeof s.drafts === 'object' ? s.drafts : {},

&#x20;           ceb: { decision: s.ceb?.decision || '', date: s.ceb?.date || '' },

&#x20;           inspectorDecision: { ...def.students\[0].inspectorDecision, ...(s.inspectorDecision || {}) }

&#x20;         }))

&#x20;       : def.students;



&#x20;     const validTabIds = new Set(\[...TAB\_META.map((t) => t.id), 'admin']);

&#x20;     const activeTab = validTabIds.has(raw.activeTab) ? raw.activeTab : 'accueil';



&#x20;     return {

&#x20;       ...def,

&#x20;       ...raw,

&#x20;       activeTab,

&#x20;       pendingRegistrations: Array.isArray(raw.pendingRegistrations) ? raw.pendingRegistrations : \[],

&#x20;       students,

&#x20;       homeworks: Array.isArray(raw.homeworks) \&\& raw.homeworks.length ? raw.homeworks : def.homeworks,

&#x20;       journalEvaluations: Array.isArray(raw.journalEvaluations) \&\& raw.journalEvaluations.length ? raw.journalEvaluations : def.journalEvaluations,

&#x20;       formEvals: Array.isArray(raw.formEvals) \&\& raw.formEvals.length ? raw.formEvals : def.formEvals,

&#x20;       evalHistory: Array.isArray(raw.evalHistory) ? raw.evalHistory : \[],

&#x20;       adminNotifications: Array.isArray(raw.adminNotifications) ? raw.adminNotifications : \[],

&#x20;       msfDraft: { ...def.msfDraft, ...(raw.msfDraft || {}) },

&#x20;       antiCheatConfig: { ...def.antiCheatConfig, ...(raw.antiCheatConfig || {}) },

&#x20;       autoReminderConfig: {

&#x20;         ...def.autoReminderConfig,

&#x20;         ...(raw.autoReminderConfig || {}),

&#x20;         sentKeys: Array.isArray(raw.autoReminderConfig?.sentKeys) ? raw.autoReminderConfig.sentKeys : \[]

&#x20;       },

&#x20;       outbox: Array.isArray(raw.outbox) ? raw.outbox : \[]

&#x20;     };

&#x20;   }



&#x20;   function loadState() {

&#x20;     try {

&#x20;       const raw = localStorage.getItem(STORAGE\_KEY);

&#x20;       if (!raw) return getDefaultState();

&#x20;       return normalizeState(JSON.parse(raw));

&#x20;     } catch (e) {

&#x20;       document.getElementById('recoveryBanner').classList.remove('hidden');

&#x20;       document.getElementById('recoveryText').textContent = 'Cache local endommagé : récupération par défaut activée.';

&#x20;       return getDefaultState();

&#x20;     }

&#x20;   }



&#x20;   let state = loadState();

&#x20;   let activeEvalId = state.formEvals\[0]?.id || 'form-1';

&#x20;   let antiCheatCount = 0;

&#x20;   let lastModalEmail = null;



&#x20;   function saveState() {

&#x20;     try {

&#x20;       localStorage.setItem(STORAGE\_KEY, JSON.stringify(state));

&#x20;     } catch (e) {

&#x20;       showToast('Erreur de sauvegarde localStorage.', 'error');

&#x20;     }

&#x20;   }



&#x20;   function resetCacheV10() {

&#x20;     localStorage.removeItem(STORAGE\_KEY);

&#x20;     state = getDefaultState();

&#x20;     saveState();

&#x20;     switchTab('accueil');

&#x20;     showToast('Cache v10 réinitialisé.');

&#x20;   }



&#x20;   function showToast(msg, type = 'info') {

&#x20;     const box = document.getElementById('toastBox');

&#x20;     document.getElementById('toastText').textContent = msg;

&#x20;     box.className = 'rounded-xl border px-4 py-3 text-sm font-medium flex items-center justify-between gap-3 ' +

&#x20;       (type === 'error' ? 'bg-red-50 border-red-200 text-red-900' : 'bg-blue-50 border-blue-200 text-blue-950');

&#x20;     box.classList.remove('hidden');

&#x20;   }

&#x20;   function hideToast() { document.getElementById('toastBox').classList.add('hidden'); }



&#x20;   function openAccessModal() { document.getElementById('accessModal').classList.remove('hidden'); }



&#x20;   function isNew6ePortalOpen(now = new Date()) {

&#x20;     if (state.simulateJuly10) return true;

&#x20;     const y = now.getFullYear();

&#x20;     return y >= 2027 \&\& now >= new Date(y, 6, 10, 0, 0, 0);

&#x20;   }



&#x20;   function dispatchEmail({ to, guardianTo = '', studentId = null, subject, body, tag = 'Info' }) {

&#x20;     const entry = {

&#x20;       id: 'mail-' + Date.now() + '-' + Math.random().toString(36).slice(2, 5),

&#x20;       to, guardianTo, studentId, subject, body, tag,

&#x20;       date: new Date().toLocaleString('fr-BE')

&#x20;     };

&#x20;     state.outbox.unshift(entry);

&#x20;     if (studentId) {

&#x20;       const stu = state.students.find((s) => s.id === studentId);

&#x20;       if (stu) stu.inbox.unshift(entry);

&#x20;     }

&#x20;     saveState();

&#x20;     return entry;

&#x20;   }



&#x20;   function pushAdminNotification({ type, title, detail, studentId = null, recommendedSanction = '', options = \[] }) {

&#x20;     state.adminNotifications.unshift({

&#x20;       id: 'notif-' + Date.now() + '-' + Math.random().toString(36).slice(2, 5),

&#x20;       type, title, detail, studentId, recommendedSanction, options,

&#x20;       read: false,

&#x20;       sanctionApplied: '',

&#x20;       date: new Date().toLocaleString('fr-BE')

&#x20;     });

&#x20;     saveState();

&#x20;   }



&#x20;   function openEmailModal(mail) {

&#x20;     lastModalEmail = mail;

&#x20;     document.getElementById('emailModalSubject').textContent = mail.subject;

&#x20;     document.getElementById('emailModalMeta').textContent = `À : ${mail.to} • ${mail.date}`;

&#x20;     document.getElementById('emailModalBody').textContent = mail.body;

&#x20;     document.getElementById('emailModal').classList.remove('hidden');

&#x20;   }

&#x20;   function copyEmailModal() {

&#x20;     if (!lastModalEmail) return;

&#x20;     const ta = document.createElement('textarea');

&#x20;     ta.value = `${lastModalEmail.subject}\\n\\n${lastModalEmail.body}`;

&#x20;     document.body.appendChild(ta);

&#x20;     ta.select();

&#x20;     document.execCommand('copy');

&#x20;     document.body.removeChild(ta);

&#x20;     showToast('E-mail copié.');

&#x20;   }



&#x20;   /\* Navigation \*/

&#x20;   function renderNav() {

&#x20;     const nav = document.getElementById('mainNav');

&#x20;     nav.innerHTML = '';

&#x20;     const portal6eOpen = isNew6ePortalOpen();

&#x20;     document.getElementById('headerCycleBadge').textContent = portal6eOpen ? '6e primaire FWB • Nouvelle aventure' : '5e primaire FWB';



&#x20;     TAB\_META.forEach((tab) => {

&#x20;       const btn = document.createElement('button');

&#x20;       btn.type = 'button';

&#x20;       btn.textContent = tab.label;

&#x20;       const active = state.activeTab === tab.id;

&#x20;       btn.className = 'rounded-xl px-3 py-1.5 text-xs font-bold whitespace-nowrap transition ' +

&#x20;         (active ? 'bg-blue-900 text-white shadow-sm' : 'bg-slate-100 text-slate-700 hover:bg-slate-200');

&#x20;       btn.onclick = () => switchTab(tab.id);

&#x20;       nav.appendChild(btn);

&#x20;     });



&#x20;     const unread = state.adminNotifications.filter((n) => !n.read).length;

&#x20;     const badge = document.getElementById('adminNotifBadge');

&#x20;     badge.textContent = String(unread);

&#x20;     badge.classList.toggle('hidden', unread === 0);

&#x20;   }



&#x20;   function switchTab(tabId) {

&#x20;     state.activeTab = tabId;

&#x20;     saveState();

&#x20;     document.querySelectorAll('.tab-panel').forEach((p) => p.classList.remove('active'));

&#x20;     const el = document.getElementById('tab-' + tabId);

&#x20;     if (el) el.classList.add('active');

&#x20;     renderAll();

&#x20;   }



&#x20;   function submitAccessCode() {

&#x20;     const code = document.getElementById('modalAccessCode').value.trim();

&#x20;     const stu = state.students.find((s) => s.accessCode.toLowerCase() === code.toLowerCase());

&#x20;     if (code === state.visitorCode || stu) {

&#x20;       state.unlockedByCode = true;

&#x20;       saveState();

&#x20;       document.getElementById('accessModal').classList.add('hidden');

&#x20;       switchTab('bulletins');

&#x20;       showToast(stu ? `Portail débloqué pour ${stu.username}.` : 'Code visiteur validé.');

&#x20;     } else {

&#x20;       showToast("Code d'accès invalide.", 'error');

&#x20;     }

&#x20;   }



&#x20;   /\* Connexion \& Inscription \*/

&#x20;   function handleLoginSubmit(e) {

&#x20;     e.preventDefault();

&#x20;     const idVal = document.getElementById('loginIdInput').value.trim().toLowerCase();

&#x20;     const codeVal = document.getElementById('loginCodeInput').value.trim();

&#x20;     const stu = state.students.find((s) =>

&#x20;       (s.username.toLowerCase() === idVal || s.email.toLowerCase() === idVal) \&\&

&#x20;       s.accessCode.toLowerCase() === codeVal.toLowerCase()

&#x20;     );

&#x20;     if (!stu) return showToast('Identifiant ou code invalide.', 'error');

&#x20;     state.unlockedByCode = true;

&#x20;     saveState();

&#x20;     document.getElementById('parentStudentSelect').value = stu.id;

&#x20;     switchTab('vieclasse');

&#x20;     showToast(`Bienvenue ${stu.username}.`);

&#x20;   }



&#x20;   function handleRegisterStudent(e) {

&#x20;     e.preventDefault();

&#x20;     state.pendingRegistrations.unshift({

&#x20;       id: 'pend-' + Date.now(),

&#x20;       username: document.getElementById('regUsername').value.trim(),

&#x20;       email: document.getElementById('regEmail').value.trim(),

&#x20;       guardianEmail: document.getElementById('regGuardianEmail').value.trim(),

&#x20;       date: new Date().toLocaleDateString('fr-BE')

&#x20;     });

&#x20;     saveState();

&#x20;     e.target.reset();

&#x20;     showToast("Demande d'inscription ajoutée à la file Admin.");

&#x20;     renderAll();

&#x20;   }



&#x20;   function approveRegistration(pendId) {

&#x20;     const idx = state.pendingRegistrations.findIndex((p) => p.id === pendId);

&#x20;     if (idx === -1) return;

&#x20;     const pend = state.pendingRegistrations\[idx];

&#x20;     const code = 'PICHU-' + String(Math.floor(1000 + Math.random() \* 9000));

&#x20;     const defStu = getDefaultState().students\[0];

&#x20;     const stu = {

&#x20;       ...defStu,

&#x20;       id: 'stu-' + Date.now(),

&#x20;       username: pend.username,

&#x20;       email: pend.email,

&#x20;       guardianEmail: pend.guardianEmail || '',

&#x20;       accessCode: code,

&#x20;       approved: true,

&#x20;       periods: emptyPeriods(),

&#x20;       remarks: \[], retards: \[], detentions: \[], exclusions: \[], messages: \[], inbox: \[], reminders: \[], drafts: {},

&#x20;       ceb: { decision: '', date: '' }

&#x20;     };

&#x20;     state.students.push(stu);

&#x20;     state.pendingRegistrations.splice(idx, 1);

&#x20;     const mail = dispatchEmail({

&#x20;       to: pend.email,

&#x20;       guardianTo: pend.guardianEmail,

&#x20;       studentId: stu.id,

&#x20;       subject: `Code d'accès Pichueducation (${code})`,

&#x20;       body: `Bonjour ${pend.username},\\nTon code personnel est : ${code}.\\nNe le partage qu'à ton tuteur légal et à l'Admin.`

&#x20;     });

&#x20;     saveState();

&#x20;     renderAll();

&#x20;     openEmailModal(mail);

&#x20;   }



&#x20;   /\* Pichu Guide \& Synthèse \*/

&#x20;   function getNearestEvaluation() {

&#x20;     const today = new Date().toISOString().slice(0, 10);

&#x20;     const sorted = \[...state.journalEvaluations].sort((a, b) => (a.date || '9999-12-31').localeCompare(b.date || '9999-12-31'));

&#x20;     return sorted.find((e) => e.date >= today) || sorted\[0] || null;

&#x20;   }



&#x20;   const FLASHCARDS = \[

&#x20;     \['Français', 'Participe passé avec être : accord avec le sujet.'],

&#x20;     \['Mathématiques', 'Fraction 1/2 = 2/4 = 0,5.'],

&#x20;     \['CEB', 'Décisions : AOA, AOB, AOC ou Non obtenu.']

&#x20;   ];

&#x20;   let fcIdx = 0;

&#x20;   function renderGuide() {

&#x20;     const nearest = getNearestEvaluation();

&#x20;     document.getElementById('guideNearestBanner').textContent = nearest

&#x20;       ? `Évaluation la plus proche présélectionnée : ${nearest.title} (${nearest.subject} — ${nearest.date}).`

&#x20;       : 'Aucune évaluation prévue.';

&#x20;     const \[q, a] = FLASHCARDS\[fcIdx % FLASHCARDS.length];

&#x20;     document.getElementById('flashcardBox').innerHTML = `<div><div class="text-xs font-bold text-blue-900">${q}</div><div class="mt-1">${a}</div></div>`;

&#x20;     document.getElementById('miniGameQuestion').textContent = 'Simplifie 3/6 :';

&#x20;     document.getElementById('miniGameOptions').innerHTML = \['1/2', '2/3'].map((o) =>

&#x20;       `<button type="button" onclick="document.getElementById('miniGameFeedback').textContent = '${o}' === '1/2' ? 'Bravo !' : 'Réessaie.'" class="w-full text-left rounded-lg border bg-white px-3 py-1.5 text-xs font-semibold">${o}</button>`

&#x20;     ).join('');

&#x20;     document.getElementById('journalList').innerHTML = state.journalEvaluations.map((ev) =>

&#x20;       `<div class="rounded-lg bg-white border p-2.5 text-xs"><div class="font-bold">${ev.title}</div><div class="text-slate-500">${ev.subject} • ${ev.date}</div></div>`

&#x20;     ).join('');

&#x20;   }

&#x20;   function nextFlashcard() { fcIdx++; renderGuide(); }



&#x20;   function summonDetentionFromGuide() {

&#x20;     const stu = state.students\[0];

&#x20;     if (!stu) return;

&#x20;     stu.detentions.push({ date: new Date().toLocaleDateString('fr-BE'), motif: 'Convocation automatique Pichu Guide' });

&#x20;     dispatchEmail({

&#x20;       to: stu.email,

&#x20;       guardianTo: stu.guardianEmail,

&#x20;       studentId: stu.id,

&#x20;       subject: 'Convocation en retenue — Pichu Guide',

&#x20;       body: `Bonjour ${stu.username},\\nUne convocation en retenue a été enregistrée via Pichu Guide.`

&#x20;     });

&#x20;     saveState();

&#x20;     renderAll();

&#x20;     showToast('Convocation en retenue enregistrée et envoyée.');

&#x20;   }



&#x20;   function renderSynthese() {

&#x20;     const sel = document.getElementById('syntheseEvalSelect');

&#x20;     const nearest = getNearestEvaluation();

&#x20;     if (!sel.dataset.init || !state.journalEvaluations.some((e) => e.id === sel.value)) {

&#x20;       sel.innerHTML = state.journalEvaluations.map((ev) => `<option value="${ev.id}">${ev.date} — ${ev.subject} : ${ev.title}</option>`).join('');

&#x20;       if (nearest) sel.value = nearest.id;

&#x20;       sel.dataset.init = '1';

&#x20;     }

&#x20;     const chosen = state.journalEvaluations.find((e) => e.id === sel.value) || nearest;

&#x20;     document.getElementById('nearestEvalBadge').textContent = nearest \&\& chosen \&\& nearest.id === chosen.id

&#x20;       ? `Évaluation la plus proche : ${chosen.date}`

&#x20;       : `Choix manuel : ${chosen ? chosen.date : ''}`;

&#x20;     document.getElementById('syntheseOutput').innerHTML = chosen

&#x20;       ? `<div class="font-extrabold text-indigo-950 text-base">${chosen.title} (${chosen.subject})</div>

&#x20;          <p>Fiche de révision générée par Pichu Guide pour le <strong>${chosen.date}</strong> : relire les règles clés, refaire 2 exercices types et vérifier l'orthographe/unités.</p>`

&#x20;       : 'Aucune évaluation.';

&#x20;   }

&#x20;   function generateSyntheseNotes() { renderSynthese(); showToast('Synthèse générée.'); }



&#x20;   /\* Devoirs : remise, analyse anti-IA Pichu Guide, sanctions \& correction Coté / Non coté \*/

&#x20;   function analyzeHomeworkAiRisk(text) {

&#x20;     const clean = (text || '').trim();

&#x20;     const lower = clean.toLowerCase();

&#x20;     const markers = \[

&#x20;       'en tant que modèle de langage', 'bien sûr, voici', 'en conclusion,',

&#x20;       'il est important de noter', 'premièrement,', 'deuxièmement,', 'en résumé,'

&#x20;     ];

&#x20;     let score = 12;

&#x20;     const reasons = \[];

&#x20;     markers.forEach((m) => {

&#x20;       if (lower.includes(m)) {

&#x20;         score += 22;

&#x20;         reasons.push(`expression type IA (« ${m} »)`);

&#x20;       }

&#x20;     });

&#x20;     const sentences = clean.split(/\[.!?]+/).filter((s) => s.trim().length > 0);

&#x20;     if (sentences.length >= 3 \&\& clean.length / sentences.length > 140) {

&#x20;       score += 18;

&#x20;       reasons.push('phrases très longues et uniformes');

&#x20;     }

&#x20;     if (clean.length > 500 \&\& !lower.includes('je ') \&\& !lower.includes("j'")) {

&#x20;       score += 16;

&#x20;       reasons.push('absence de marqueurs personnels');

&#x20;     }

&#x20;     score = Math.min(98, score);

&#x20;     return {

&#x20;       score,

&#x20;       suspected: score >= 55,

&#x20;       reasons: reasons.length ? reasons : \['Style cohérent avec une rédaction élève'],

&#x20;       sanctions: \[

&#x20;         { level: 'Moins sévère', label: 'Avertissement oral + refaire le devoir à la main' },

&#x20;         { level: 'Recommandée', label: 'Refaire le devoir sous surveillance + remarque Pichu Guide', recommended: true },

&#x20;         { level: 'Plus sévère', label: 'Retenue disciplinaire + annulation de la cote' }

&#x20;       ]

&#x20;     };

&#x20;   }



&#x20;   function renderDevoirs() {

&#x20;     const subjSel = document.getElementById('hwSubjectInput');

&#x20;     if (subjSel \&\& !subjSel.innerHTML) {

&#x20;       subjSel.innerHTML = FWB\_SUBJECTS.map((s) => `<option value="${s}">${s}</option>`).join('');

&#x20;     }

&#x20;     const assignBox = document.getElementById('hwAssignStudentsBox');

&#x20;     if (assignBox) {

&#x20;       assignBox.innerHTML = state.students.map((s) =>

&#x20;         `<label class="flex items-center gap-1.5 cursor-pointer"><input type="checkbox" class="hw-stu-chk" value="${s.id}" checked /><span>${s.username}</span></label>`

&#x20;       ).join('');

&#x20;     }

&#x20;     const stuSel = document.getElementById('devoirsStudentSelect');

&#x20;     const curStu = stuSel.value;

&#x20;     stuSel.innerHTML = state.students.map((s) => `<option value="${s.id}">${s.username}</option>`).join('');

&#x20;     if (curStu \&\& state.students.some((s) => s.id === curStu)) stuSel.value = curStu;

&#x20;     const activeStuId = stuSel.value || state.students\[0]?.id;



&#x20;     const canGrade = !!state.adminUnlocked;

&#x20;     document.getElementById('devoirsTeacherBadge').textContent = canGrade

&#x20;       ? 'Mode Admin / Professeur actif ✓'

&#x20;       : 'Débloquez Admin (2202) pour corriger ou sanctionner';



&#x20;     document.getElementById('homeworkList').innerHTML = state.homeworks.map((hw) => {

&#x20;       const sub = (hw.submissions || \[]).find((x) => x.studentId === activeStuId);

&#x20;       const aiHtml = sub \&\& sub.aiAnalysis ? `

&#x20;         <div class="rounded-xl border ${sub.aiAnalysis.suspected ? 'border-red-300 bg-red-50' : 'border-emerald-200 bg-emerald-50'} p-3 text-xs space-y-1.5">

&#x20;           <div class="font-extrabold ${sub.aiAnalysis.suspected ? 'text-red-900' : 'text-emerald-900'}">

&#x20;             ⚡ Pichu Guide Anti-IA : ${sub.aiAnalysis.score}% ${sub.aiAnalysis.suspected ? '(Soupçon IA — Professeur notifié)' : '(RAS)'}

&#x20;           </div>

&#x20;           <div class="text-slate-700">Indices : ${sub.aiAnalysis.reasons.join(', ')}.</div>

&#x20;           ${canGrade \&\& sub.aiAnalysis.suspected ? `

&#x20;             <div class="flex flex-wrap gap-1.5 pt-1">

&#x20;               ${sub.aiAnalysis.sanctions.map((san) => `

&#x20;                 <button type="button" onclick="applyHomeworkSanction('${hw.id}','${activeStuId}','${san.label.replace(/'/g, "\\\\'")}')" class="rounded-lg px-2.5 py-1 text-\[11px] font-bold ${san.recommended ? 'bg-red-700 text-white' : 'bg-white border border-slate-300 text-slate-900'}">

&#x20;                   ${san.recommended ? '⭐ ' : ''}${san.level}

&#x20;                 </button>

&#x20;               `).join('')}

&#x20;             </div>

&#x20;           ` : ''}

&#x20;         </div>

&#x20;       ` : '';



&#x20;       const gradingHtml = canGrade \&\& sub ? `

&#x20;         <div class="rounded-xl border border-indigo-200 bg-indigo-50/50 p-3 text-xs space-y-2">

&#x20;           <div class="font-bold text-indigo-950">Décision du professeur : Coté ou Non coté</div>

&#x20;           <div class="flex flex-wrap items-center gap-2">

&#x20;             <select id="gradeMode-${hw.id}-${activeStuId}" class="rounded-lg border bg-white px-2 py-1">

&#x20;               <option value="cote" ${sub.gradingMode === 'cote' ? 'selected' : ''}>Coté</option>

&#x20;               <option value="non\_cote" ${sub.gradingMode === 'non\_cote' ? 'selected' : ''}>Non coté</option>

&#x20;             </select>

&#x20;             <input id="gradeVal-${hw.id}-${activeStuId}" type="number" min="0" max="20" step="0.5" value="${sub.score ?? 15}" placeholder="/20" class="w-20 rounded-lg border bg-white px-2 py-1" />

&#x20;             <button type="button" onclick="reviewHomeworkSubmission('${hw.id}','${activeStuId}')" class="rounded-lg bg-indigo-700 text-white font-bold px-3 py-1">Valider</button>

&#x20;           </div>

&#x20;         </div>

&#x20;       ` : '';



&#x20;       return `

&#x20;         <div class="pichu-watermark rounded-2xl bg-white border border-slate-200 p-5 space-y-3">

&#x20;           <div class="flex items-center justify-between gap-2">

&#x20;             <span class="rounded-full bg-blue-900 text-white px-3 py-0.5 text-\[11px] font-bold">${hw.subject}</span>

&#x20;             <span class="text-xs text-slate-500">Échéance : ${hw.dueDate}</span>

&#x20;           </div>

&#x20;           <h3 class="font-extrabold text-slate-900">${hw.title}</h3>

&#x20;           <p class="text-xs text-slate-600">${hw.instructions}</p>

&#x20;           <textarea id="hwSubText-${hw.id}" rows="3" placeholder="Rédige ton devoir ici..." class="w-full rounded-xl border border-slate-300 p-2.5 text-sm">${sub ? sub.text : ''}</textarea>

&#x20;           <div class="flex flex-wrap items-center justify-between gap-2">

&#x20;             <button type="button" onclick="submitHomework('${hw.id}')" class="rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-bold px-4 py-2 text-xs">

&#x20;               Remettre le devoir (Analyse IA Pichu Guide)

&#x20;             </button>

&#x20;             ${sub ? `<span class="text-xs font-bold text-slate-700">Statut : ${sub.gradingMode === 'cote' ? `Coté (${sub.score}/20)` : sub.gradingMode === 'non\_cote' ? 'Non coté (validé)' : 'En attente'}</span>` : ''}

&#x20;           </div>

&#x20;           ${aiHtml}

&#x20;           ${gradingHtml}

&#x20;         </div>

&#x20;       `;

&#x20;     }).join('');

&#x20;   }



&#x20;   function handleAssignHomework(e) {

&#x20;     e.preventDefault();

&#x20;     const ids = \[...document.querySelectorAll('.hw-stu-chk:checked')].map((c) => c.value);

&#x20;     const hw = {

&#x20;       id: 'hw-' + Date.now(),

&#x20;       title: document.getElementById('hwTitleInput').value.trim(),

&#x20;       subject: document.getElementById('hwSubjectInput').value,

&#x20;       dueDate: document.getElementById('hwDueDateInput').value,

&#x20;       instructions: document.getElementById('hwInstructionsInput').value.trim(),

&#x20;       assignedStudentIds: ids.length ? ids : state.students.map((s) => s.id),

&#x20;       submissions: \[]

&#x20;     };

&#x20;     state.homeworks.unshift(hw);

&#x20;     e.target.reset();

&#x20;     saveState();

&#x20;     renderDevoirs();

&#x20;     showToast('Devoir publié aux élèves assignés.');

&#x20;   }



&#x20;   function submitHomework(hwId) {

&#x20;     const hw = state.homeworks.find((h) => h.id === hwId);

&#x20;     const stuId = document.getElementById('devoirsStudentSelect').value;

&#x20;     const stu = state.students.find((s) => s.id === stuId);

&#x20;     const text = document.getElementById('hwSubText-' + hwId).value.trim();

&#x20;     if (!hw || !stu || !text) return;



&#x20;     const aiAnalysis = analyzeHomeworkAiRisk(text);

&#x20;     hw.submissions = (hw.submissions || \[]).filter((s) => s.studentId !== stuId);

&#x20;     hw.submissions.push({

&#x20;       studentId: stuId,

&#x20;       text,

&#x20;       submittedAt: new Date().toLocaleString('fr-BE'),

&#x20;       aiAnalysis,

&#x20;       gradingMode: 'pending',

&#x20;       score: null

&#x20;     });



&#x20;     if (aiAnalysis.suspected) {

&#x20;       const msg = `⚠️ Pichu Guide Anti-IA : soupçon IA (${aiAnalysis.score}%) sur le devoir « ${hw.title} » de ${stu.username}.`;

&#x20;       stu.messages.unshift({ from: 'Pichu Guide (Alerte IA)', text: msg, date: new Date().toLocaleDateString('fr-BE') });

&#x20;       pushAdminNotification({

&#x20;         type: 'anti\_ai',

&#x20;         title: `Soupçon IA Devoir — ${stu.username}`,

&#x20;         detail: `${hw.title} (${aiAnalysis.score}%).`,

&#x20;         studentId: stu.id,

&#x20;         recommendedSanction: 'Refaire le devoir sous surveillance + remarque Pichu Guide',

&#x20;         options: \[

&#x20;           'Avertissement oral + refaire le devoir à la main',

&#x20;           'Refaire le devoir sous surveillance + remarque Pichu Guide',

&#x20;           'Retenue disciplinaire + annulation de la cote'

&#x20;         ]

&#x20;       });

&#x20;       dispatchEmail({

&#x20;         to: 'professeur@pichueducation.be',

&#x20;         studentId: stu.id,

&#x20;         subject: `Alerte IA Pichu Guide — Devoir ${hw.title} (${stu.username})`,

&#x20;         body: `${msg}\\n\\nOptions : Moins sévère / Recommandée / Plus sévère.`,

&#x20;         tag: 'Anti-IA'

&#x20;       });

&#x20;       showToast('Devoir remis : soupçon IA détecté, le professeur a reçu une alerte automatique.', 'error');

&#x20;     } else {

&#x20;       showToast('Devoir remis et analysé par Pichu Guide (RAS).');

&#x20;     }

&#x20;     saveState();

&#x20;     renderAll();

&#x20;   }



&#x20;   function applyHomeworkSanction(hwId, stuId, sanctionLabel) {

&#x20;     const stu = state.students.find((s) => s.id === stuId);

&#x20;     const hw = state.homeworks.find((h) => h.id === hwId);

&#x20;     if (!stu || !hw) return;

&#x20;     stu.remarks.unshift({

&#x20;       id: 'rem-' + Date.now(),

&#x20;       category: 'Comportement',

&#x20;       period: 'Bilan final',

&#x20;       date: new Date().toISOString().slice(0, 10),

&#x20;       text: `Sanction appliquée (${hw.title}) : ${sanctionLabel}`

&#x20;     });

&#x20;     if (sanctionLabel.toLowerCase().includes('retenue')) {

&#x20;       stu.detentions.push({ date: new Date().toLocaleDateString('fr-BE'), motif: `Soupçon IA — ${hw.title}` });

&#x20;     }

&#x20;     saveState();

&#x20;     renderAll();

&#x20;     showToast(`Sanction appliquée à ${stu.username}.`);

&#x20;   }



&#x20;   function reviewHomeworkSubmission(hwId, stuId) {

&#x20;     const hw = state.homeworks.find((h) => h.id === hwId);

&#x20;     const stu = state.students.find((s) => s.id === stuId);

&#x20;     const sub = hw?.submissions?.find((s) => s.studentId === stuId);

&#x20;     if (!hw || !stu || !sub) return;

&#x20;     const mode = document.getElementById(`gradeMode-${hwId}-${stuId}`).value;

&#x20;     const val = Number(document.getElementById(`gradeVal-${hwId}-${stuId}`).value);

&#x20;     sub.gradingMode = mode;

&#x20;     if (mode === 'cote') {

&#x20;       sub.score = isNaN(val) ? 15 : val;

&#x20;       stu.periods\['Bilan final'].grades.push({ subject: hw.subject, title: `Devoir : ${hw.title}`, score: sub.score, maxScore: 20 });

&#x20;       pichuGuideAutoComputeBulletin(stu);

&#x20;       showToast(`Devoir coté (${sub.score}/20) et intégré aux moyennes de ${stu.username}.`);

&#x20;     } else {

&#x20;       sub.score = null;

&#x20;       showToast(`Devoir marqué « Non coté » pour ${stu.username}.`);

&#x20;     }

&#x20;     saveState();

&#x20;     renderAll();

&#x20;   }



&#x20;   /\* Pichu Forms + Brouillon + Anti-triche \*/

&#x20;   function renderEvaluations() {

&#x20;     const sel = document.getElementById('evalStudentSelect');

&#x20;     const cur = sel.value;

&#x20;     sel.innerHTML = state.students.map((s) => `<option value="${s.id}">${s.username}</option>`).join('');

&#x20;     if (cur \&\& state.students.some((s) => s.id === cur)) sel.value = cur;



&#x20;     document.getElementById('evaluationsList').innerHTML = state.formEvals.map((ev) => `

&#x20;       <div class="pichu-watermark rounded-2xl bg-white border border-slate-200 p-5 space-y-3" onclick="activeEvalId='${ev.id}';loadDraftForActiveEval();">

&#x20;         <div class="flex items-center justify-between">

&#x20;           <span class="rounded-full bg-purple-50 text-\[#4f46e5] px-3 py-1 text-xs font-bold">${ev.subject}</span>

&#x20;           <span class="text-xs text-slate-500">${ev.authorizedByAdmin ? 'Autorisé Admin ✓' : 'En attente'}</span>

&#x20;         </div>

&#x20;         <h3 class="font-bold text-slate-900">${ev.title}</h3>

&#x20;         ${(ev.questions || \[]).map((q, i) => `

&#x20;           <div class="rounded-xl bg-slate-50 border p-3 text-xs">

&#x20;             <div class="font-semibold mb-1">${i + 1}. ${q.prompt}</div>

&#x20;             ${(q.options || \[]).map((o, idx) => `<label class="flex items-center gap-2 py-0.5"><input type="radio" name="ev-${ev.id}-${q.id}" value="${idx}" /> ${o}</label>`).join('')}

&#x20;           </div>

&#x20;         `).join('')}

&#x20;         <button type="button" onclick="submitEval('${ev.id}')" class="rounded-xl bg-\[#4f46e5] text-white text-xs font-bold px-4 py-2">Terminer \&amp; envoyer au bulletin</button>

&#x20;       </div>

&#x20;     `).join('');

&#x20;     loadDraftForActiveEval();

&#x20;   }



&#x20;   function loadDraftForActiveEval() {

&#x20;     const stu = state.students.find((s) => s.id === document.getElementById('evalStudentSelect')?.value) || state.students\[0];

&#x20;     if (!stu) return;

&#x20;     const key = `${stu.id}::${activeEvalId}`;

&#x20;     document.getElementById('evalDraftTextarea').value = stu.drafts\[key] || '';

&#x20;     document.getElementById('draftSaveStatus').textContent = 'Sauvegardé';

&#x20;   }



&#x20;   function saveEvalDraft() {

&#x20;     const stu = state.students.find((s) => s.id === document.getElementById('evalStudentSelect')?.value) || state.students\[0];

&#x20;     if (!stu) return;

&#x20;     stu.drafts\[`${stu.id}::${activeEvalId}`] = document.getElementById('evalDraftTextarea').value;

&#x20;     saveState();

&#x20;     document.getElementById('draftSaveStatus').textContent = 'Enregistré';

&#x20;   }



&#x20;   function triggerAntiCheatAlert(reason) {

&#x20;     if (state.activeTab !== 'evaluations' \&\& !reason.includes('Simulation')) return;

&#x20;     const cfg = state.antiCheatConfig || { power: 'standard', threshold: 2, autoDetention: false };

&#x20;     antiCheatCount++;

&#x20;     const elCount = document.getElementById('antiCheatAlertCount');

&#x20;     if (elCount) elCount.textContent = `Alertes session : ${antiCheatCount} (Puissance : ${cfg.power.toUpperCase()})`;

&#x20;     const stu = state.students.find((s) => s.id === document.getElementById('evalStudentSelect')?.value) || state.students\[0];



&#x20;     let recommended = 'Avertissement Pichu Guide \& journalisation';

&#x20;     if (cfg.power === 'ultra' || antiCheatCount >= cfg.threshold + 1) {

&#x20;       recommended = 'Annulation de l’évaluation en cours';

&#x20;     } else if (cfg.power === 'strict' || antiCheatCount >= cfg.threshold) {

&#x20;       recommended = 'Retenue disciplinaire (30 min)';

&#x20;     }



&#x20;     if (cfg.autoDetention \&\& antiCheatCount >= cfg.threshold \&\& stu) {

&#x20;       stu.detentions.push({ date: new Date().toLocaleDateString('fr-BE'), motif: `Auto-retenue Anti-triche (${cfg.power})` });

&#x20;     }



&#x20;     pushAdminNotification({

&#x20;       type: 'anticheat',

&#x20;       title: `Anti-triche Pichu Guide \[${cfg.power.toUpperCase()}] — ${stu.username}`,

&#x20;       detail: `${reason} (alerte #${antiCheatCount}, seuil ${cfg.threshold}).`,

&#x20;       studentId: stu.id,

&#x20;       recommendedSanction: recommended,

&#x20;       options: \[

&#x20;         'Avertissement Pichu Guide \& journalisation',

&#x20;         'Retenue disciplinaire (30 min)',

&#x20;         'Annulation de l’évaluation en cours',

&#x20;         'Convocation parents / Direction'

&#x20;       ]

&#x20;     });

&#x20;     renderNav();

&#x20;     showToast(`Pichu Guide \[${cfg.power.toUpperCase()}] a alerté le professeur / Admin.`, 'error');

&#x20;   }



&#x20;   document.addEventListener('visibilitychange', () => {

&#x20;     const cfg = state.antiCheatConfig || { power: 'standard' };

&#x20;     if (document.hidden \&\& state.activeTab === 'evaluations' \&\& cfg.power !== 'doux') {

&#x20;       triggerAntiCheatAlert('Changement d’onglet ou réduction de fenêtre détecté');

&#x20;     }

&#x20;   });



&#x20;   document.addEventListener('copy', (e) => {

&#x20;     if (state.activeTab === 'evaluations' \&\& state.antiCheatConfig?.blockCopy) {

&#x20;       e.preventDefault();

&#x20;       triggerAntiCheatAlert('Tentative de copie bloquée par Pichu Guide');

&#x20;     }

&#x20;   });



&#x20;   function submitEval(evalId) {

&#x20;     const ev = state.formEvals.find((e) => e.id === evalId);

&#x20;     const stu = state.students.find((s) => s.id === document.getElementById('evalStudentSelect').value);

&#x20;     if (!ev || !stu) return;

&#x20;     const choices = (ev.questions || \[]).filter((q) => q.type === 'choice');

&#x20;     let ok = 0;

&#x20;     const answers = choices.map((q) => {

&#x20;       const checked = document.querySelector(`input\[name="ev-${ev.id}-${q.id}"]:checked`);

&#x20;       const val = checked ? Number(checked.value) : -1;

&#x20;       if (val === Number(q.correctIndex)) ok++;

&#x20;       return { prompt: q.prompt, chosen: q.options?.\[val] || 'Sans réponse', correct: val === Number(q.correctIndex) };

&#x20;     });

&#x20;     const score = choices.length ? Math.round((ok / choices.length) \* ev.maxScore) : ev.maxScore;

&#x20;     const pct = Math.round((score / (ev.maxScore || 20)) \* 100);

&#x20;     const draftText = document.getElementById('evalDraftTextarea').value || '';

&#x20;     const subject = FWB\_SUBJECTS.includes(ev.subject) ? ev.subject : 'Mathématiques';



&#x20;     stu.periods\['Période 1'].grades.push({ subject, title: ev.title, score, maxScore: ev.maxScore });

&#x20;     state.evalHistory.unshift({

&#x20;       id: 'hist-' + Date.now(),

&#x20;       studentId: stu.id,

&#x20;       studentName: stu.username,

&#x20;       evalTitle: ev.title,

&#x20;       subject,

&#x20;       score,

&#x20;       maxScore: ev.maxScore,

&#x20;       pct,

&#x20;       answers,

&#x20;       draftText,

&#x20;       date: new Date().toLocaleString('fr-BE')

&#x20;     });

&#x20;     pushAdminNotification({

&#x20;       type: 'completion',

&#x20;       title: `Évaluation terminée — ${stu.username}`,

&#x20;       detail: `${ev.title} (${subject}) : ${score}/${ev.maxScore} (${pct}%).`,

&#x20;       studentId: stu.id

&#x20;     });

&#x20;     saveState();

&#x20;     renderAll();

&#x20;     showToast(`Évaluation terminée (${score}/${ev.maxScore}). Admin notifié automatiquement.`);

&#x20;   }



&#x20;   /\* Bulletins : 6 matières FWB + calcul Pichu Guide \*/

&#x20;   function getSubjectAverage(periodObj, subject) {

&#x20;     const grades = (periodObj.grades || \[]).filter((g) => g.subject === subject);

&#x20;     if (!grades.length) return null;

&#x20;     const sum = grades.reduce((acc, g) => acc + (Number(g.score) / Number(g.maxScore || 20)) \* 20, 0);

&#x20;     return Number((sum / grades.length).toFixed(1));

&#x20;   }



&#x20;   function computeSubjectAveragesForStudent(stu) {

&#x20;     const map = {};

&#x20;     FWB\_SUBJECTS.forEach((subj) => { map\[subj] = \[]; });

&#x20;     PERIODS.forEach((pName) => {

&#x20;       (stu.periods\[pName]?.grades || \[]).forEach((g) => {

&#x20;         const target = FWB\_SUBJECTS.includes(g.subject) ? g.subject : 'Mathématiques';

&#x20;         map\[target].push((Number(g.score) / Number(g.maxScore || 20)) \* 20);

&#x20;       });

&#x20;     });

&#x20;     const result = {};

&#x20;     FWB\_SUBJECTS.forEach((subj) => {

&#x20;       const arr = map\[subj];

&#x20;       result\[subj] = arr.length ? Number((arr.reduce((a, b) => a + b, 0) / arr.length).toFixed(1)) : null;

&#x20;     });

&#x20;     return result;

&#x20;   }



&#x20;   function pichuGuideAutoComputeBulletin(targetStu = null) {

&#x20;     const stu = targetStu || state.students.find((s) => s.id === (document.getElementById('bulletinViewStudentSelect')?.value || document.getElementById('inspectorStudentSelect')?.value)) || state.students\[0];

&#x20;     if (!stu) return;

&#x20;     const avgs = computeSubjectAveragesForStudent(stu);

&#x20;     const present = Object.values(avgs).filter((v) => v !== null);

&#x20;     const globalAvg = present.length ? (present.reduce((a, b) => a + b, 0) / present.length).toFixed(1) : '—';

&#x20;     stu.periods\['Bilan final'].manualAvg = present.length ? Number(globalAvg) : '';

&#x20;     stu.periods\['Bilan final'].comment = `Pichu Guide — Synthèse automatique (moyenne 6 matières : ${globalAvg}/20). Parcours suivi avec régularité.`;

&#x20;     saveState();

&#x20;     renderAll();

&#x20;     showToast(`Pichu Guide a calculé les moyennes (${globalAvg}/20) et rédigé le commentaire de bilan.`);

&#x20;   }



&#x20;   function renderBulletinsTab() {

&#x20;     const sSel = document.getElementById('bulletinViewStudentSelect');

&#x20;     const cur = sSel.value;

&#x20;     sSel.innerHTML = state.students.map((s) => `<option value="${s.id}">${s.username}</option>`).join('');

&#x20;     if (cur \&\& state.students.some((s) => s.id === cur)) sSel.value = cur;

&#x20;     const stu = state.students.find((s) => s.id === sSel.value) || state.students\[0];

&#x20;     const pName = document.getElementById('bulletinViewPeriodSelect').value || 'Période 1';

&#x20;     const pObj = stu.periods\[pName];



&#x20;     const rows = FWB\_SUBJECTS.map((subj) => {

&#x20;       const avg = getSubjectAverage(pObj, subj);

&#x20;       return `<tr class="border-t"><td class="p-3 font-semibold">${subj}</td><td class="p-3 text-right font-extrabold">${avg !== null ? avg + ' / 20' : '—'}</td></tr>`;

&#x20;     }).join('');



&#x20;     document.getElementById('bulletinSubjectsTableWrap').innerHTML = `

&#x20;       <table class="w-full text-sm border border-slate-200 rounded-xl overflow-hidden bg-white">

&#x20;         <thead><tr class="bg-slate-100 text-slate-700"><th class="p-3 text-left">Matière FWB</th><th class="p-3 text-right">Moyenne (${pName})</th></tr></thead>

&#x20;         <tbody>${rows}</tbody>

&#x20;       </table>

&#x20;     `;



&#x20;     const bilanComment = stu.periods\['Bilan final']?.comment || 'Aucun commentaire de bilan rédigé.';

&#x20;     const inspComment = stu.inspectorDecision?.inspectorComment || '';

&#x20;     document.getElementById('bulletinSummaryComment').innerHTML = `

&#x20;       <div class="font-bold text-slate-900">Commentaire de bilan :</div>

&#x20;       <p class="mt-1">${bilanComment}</p>

&#x20;       ${inspComment ? `<div class="mt-2 font-bold text-indigo-950">Inspecteur Pichu :</div><p>${inspComment}</p>` : ''}

&#x20;     `;

&#x20;   }



&#x20;   function printBulletinSheet() {

&#x20;     const stu = state.students.find((s) => s.id === (document.getElementById('bulletinViewStudentSelect')?.value || document.getElementById('bulletinStudentSelect')?.value)) || state.students\[0];

&#x20;     const pName = document.getElementById('bulletinViewPeriodSelect')?.value || document.getElementById('bulletinPeriodSelect')?.value || 'Période 1';

&#x20;     const pObj = stu.periods\[pName];

&#x20;     document.getElementById('printBulletinSheet').innerHTML = `

&#x20;       <div class="flex items-center justify-between border-b-2 border-blue-900 pb-4">

&#x20;         <div class="flex items-center gap-3">

&#x20;           <img src="${LOGO\_SRC}" alt="Logo" class="w-16 h-16 object-contain" onerror="applyLogoFallback(this)" />

&#x20;           <div><h1 class="text-2xl font-black text-blue-950">Bulletin officiel — Pichueducation</h1><div class="text-xs text-slate-600">${pName} • Élève : ${stu.username}</div></div>

&#x20;         </div>

&#x20;         <div class="text-xs">Diffusion : ${pObj.releaseDate || '—'}</div>

&#x20;       </div>

&#x20;       <table class="w-full text-sm border border-slate-300">

&#x20;         <thead><tr class="bg-slate-100"><th class="p-2 text-left">Matière FWB</th><th class="p-2 text-right">Moyenne</th></tr></thead>

&#x20;         <tbody>${FWB\_SUBJECTS.map((subj) => {

&#x20;           const avg = getSubjectAverage(pObj, subj);

&#x20;           return `<tr class="border-t"><td class="p-2">${subj}</td><td class="p-2 text-right font-bold">${avg !== null ? avg + ' / 20' : '—'}</td></tr>`;

&#x20;         }).join('')}</tbody>

&#x20;       </table>

&#x20;     `;

&#x20;     const sheet = document.getElementById('printBulletinSheet');

&#x20;     sheet.classList.add('active-print');

&#x20;     window.print();

&#x20;     sheet.classList.remove('active-print');

&#x20;   }



&#x20;   /\* Historique des évaluations \*/

&#x20;   function renderHistoryTab() {

&#x20;     const sFilter = document.getElementById('historyStudentFilter');

&#x20;     const subjFilter = document.getElementById('historySubjectFilter');

&#x20;     const curS = sFilter.value;

&#x20;     const curSubj = subjFilter.value;

&#x20;     sFilter.innerHTML = `<option value="all">Tous les élèves</option>` + state.students.map((s) => `<option value="${s.id}">${s.username}</option>`).join('');

&#x20;     subjFilter.innerHTML = `<option value="all">Toutes les matières</option>` + FWB\_SUBJECTS.map((m) => `<option value="${m}">${m}</option>`).join('');

&#x20;     if (curS) sFilter.value = curS;

&#x20;     if (curSubj) subjFilter.value = curSubj;



&#x20;     const items = state.evalHistory.filter((h) =>

&#x20;       (sFilter.value === 'all' || h.studentId === sFilter.value) \&\&

&#x20;       (subjFilter.value === 'all' || h.subject === subjFilter.value)

&#x20;     );



&#x20;     document.getElementById('historyList').innerHTML = items.length

&#x20;       ? items.map((h) => `

&#x20;           <div class="rounded-2xl border border-slate-200 bg-white p-4 space-y-2 text-sm">

&#x20;             <div class="flex flex-wrap items-center justify-between gap-2">

&#x20;               <div><strong>${h.evalTitle}</strong> — <span class="text-slate-600">${h.studentName} • ${h.subject}</span></div>

&#x20;               <span class="rounded-full bg-blue-900 text-white px-3 py-1 text-xs font-bold">${h.score}/${h.maxScore} (${h.pct}%)</span>

&#x20;             </div>

&#x20;             <div class="text-xs text-slate-500">${h.date}</div>

&#x20;             ${h.draftText ? `<div class="rounded-xl bg-amber-50 border border-amber-200 p-2.5 text-xs"><strong>Brouillon :</strong> ${h.draftText}</div>` : ''}

&#x20;           </div>

&#x20;         `).join('')

&#x20;       : '<div class="text-sm text-slate-500">Aucune évaluation archivée pour le moment.</div>';

&#x20;   }



&#x20;   /\* Vie de classe \& Discipline \*/

&#x20;   function renderVieClasse() {

&#x20;     const sel = document.getElementById('parentStudentSelect');

&#x20;     const cur = sel.value;

&#x20;     sel.innerHTML = state.students.map((s) => `<option value="${s.id}">${s.username}</option>`).join('');

&#x20;     if (cur \&\& state.students.some((s) => s.id === cur)) sel.value = cur;

&#x20;     const stu = state.students.find((s) => s.id === sel.value) || state.students\[0];



&#x20;     document.getElementById('parentAuthorizationNotice').innerHTML =

&#x20;       `Code personnel : <strong class="font-mono">${stu.accessCode}</strong> • Ne partager qu'au tuteur légal et à l'Admin.`;



&#x20;     document.getElementById('parentEmailsList').innerHTML = (stu.inbox || \[]).map((m) => `

&#x20;       <div class="rounded-xl bg-white border border-blue-200 p-3 flex items-center justify-between gap-2">

&#x20;         <div class="flex items-center gap-2 min-w-0">

&#x20;           <img src="${LOGO\_SRC}" alt="Pichu" class="w-7 h-7 object-contain shrink-0" onerror="applyLogoFallback(this)" />

&#x20;           <div class="truncate"><div class="text-xs font-bold truncate">${m.subject}</div><div class="text-\[11px] text-slate-500">${m.date}</div></div>

&#x20;         </div>

&#x20;         <button type="button" onclick='openEmailModal(${JSON.stringify(m).replace(/'/g, "\&apos;")})' class="rounded-lg bg-blue-900 text-white px-2.5 py-1 text-xs">Lire</button>

&#x20;       </div>

&#x20;     `).join('') || '<div class="text-xs text-slate-500">Aucun courriel.</div>';



&#x20;     document.getElementById('parentRemindersList').innerHTML = (stu.reminders || \[]).map((r) =>

&#x20;       `<div class="rounded-xl bg-white border border-amber-200 p-2.5 text-xs"><strong>${r.evalTitle}</strong> (${r.date}) : ${r.body}</div>`

&#x20;     ).join('') || '<div class="text-xs text-slate-500">Aucun rappel.</div>';



&#x20;     document.getElementById('parentDisciplineBox').innerHTML =

&#x20;       `Retards : <strong>${stu.retards.length}</strong> • Retenues : <strong>${stu.detentions.length}</strong> • Exclusions : <strong>${stu.exclusions.length}</strong>`;



&#x20;     document.getElementById('parentMessagesList').innerHTML = (stu.messages || \[]).map((m) =>

&#x20;       `<div class="rounded-lg bg-slate-50 border p-2"><strong>${m.from}</strong> : ${m.text}</div>`

&#x20;     ).join('');

&#x20;   }



&#x20;   function sendParentMessage(e) {

&#x20;     e.preventDefault();

&#x20;     const stu = state.students.find((s) => s.id === document.getElementById('parentStudentSelect').value);

&#x20;     const txt = document.getElementById('parentMsgInput').value.trim();

&#x20;     if (!stu || !txt) return;

&#x20;     stu.messages.push({ from: 'Famille', text: txt, date: new Date().toLocaleDateString('fr-BE') });

&#x20;     document.getElementById('parentMsgInput').value = '';

&#x20;     saveState();

&#x20;     renderVieClasse();

&#x20;   }



&#x20;   function printDisciplineSheet(kind) {

&#x20;     const stu = state.students.find((s) => s.id === document.getElementById('parentStudentSelect').value) || state.students\[0];

&#x20;     document.getElementById('printDisciplineSheet').innerHTML = `

&#x20;       <div class="flex items-center gap-3 border-b-2 border-slate-900 pb-4">

&#x20;         <img src="${LOGO\_SRC}" alt="Logo" class="w-16 h-16 object-contain" onerror="applyLogoFallback(this)" />

&#x20;         <div><h1 class="text-2xl font-black uppercase">Fiche de ${kind} — Pichueducation</h1><div class="text-xs">Élève : ${stu.username}</div></div>

&#x20;       </div>

&#x20;       <p class="text-sm">Document officiel FWB généré le ${new Date().toLocaleDateString('fr-BE')}.</p>

&#x20;     `;

&#x20;     const sheet = document.getElementById('printDisciplineSheet');

&#x20;     sheet.classList.add('active-print');

&#x20;     window.print();

&#x20;     sheet.classList.remove('active-print');

&#x20;   }



&#x20;   /\* Inspecteur Pichu \*/

&#x20;   function inspectorDraftComment() {

&#x20;     const stu = state.students.find((s) => s.id === document.getElementById('inspectorStudentSelect').value) || state.students\[0];

&#x20;     if (!stu) return;

&#x20;     const avgs = computeSubjectAveragesForStudent(stu);

&#x20;     const present = Object.values(avgs).filter((v) => v !== null);

&#x20;     const globalAvg = present.length ? (present.reduce((a, b) => a + b, 0) / present.length).toFixed(1) : '14.0';

&#x20;     const decision = document.getElementById('inspectorDecisionSelect').value;

&#x20;     const reason = document.getElementById('inspectorReasonInput').value.trim() || 'conformité aux attendus FWB';

&#x20;     document.getElementById('inspectorOfficialComment').value =

&#x20;       `Inspecteur Pichu — Après examen des 6 disciplines FWB (moyenne indicative ${globalAvg}/20) et des travaux remis, je recommande la décision ${decision} en raison de : ${reason}.`;

&#x20;     showToast('Commentaire officiel rédigé par Inspecteur Pichu.');

&#x20;   }



&#x20;   function renderInspectorSection() {

&#x20;     const sel = document.getElementById('inspectorStudentSelect');

&#x20;     if (!sel) return;

&#x20;     const cur = sel.value;

&#x20;     sel.innerHTML = state.students.map((s) => `<option value="${s.id}">${s.username}</option>`).join('');

&#x20;     if (cur \&\& state.students.some((s) => s.id === cur)) sel.value = cur;

&#x20;     const stu = state.students.find((s) => s.id === sel.value) || state.students\[0];

&#x20;     const insp = stu.inspectorDecision || {};



&#x20;     const avgs = computeSubjectAveragesForStudent(stu);

&#x20;     document.getElementById('inspectorSubjectMatrix').innerHTML = FWB\_SUBJECTS.map((subj) => `

&#x20;       <div class="rounded-xl border border-slate-200 bg-slate-50 p-3">

&#x20;         <div class="text-xs font-bold text-slate-800">${subj}</div>

&#x20;         <div class="text-lg font-black text-blue-950 mt-0.5">${avgs\[subj] !== null ? avgs\[subj] + ' / 20' : '—'}</div>

&#x20;       </div>

&#x20;     `).join('');



&#x20;     document.getElementById('inspectorTeacherComment').value = insp.teacherComment || '';

&#x20;     document.getElementById('inspectorOfficialComment').value = insp.inspectorComment || '';

&#x20;     document.getElementById('inspectorDecisionSelect').value = insp.decision || 'AOA';

&#x20;     document.getElementById('inspectorNotifyDateInput').value = insp.notifyDate || '2027-07-06';

&#x20;     document.getElementById('inspectorReasonInput').value = insp.reason || '';

&#x20;     document.getElementById('authAdminCheck').checked = !!insp.adminAuthorized;

&#x20;     document.getElementById('authInspectorCheck').checked = !!insp.inspectorAuthorized;

&#x20;   }



&#x20;   function saveInspectorDecision() {

&#x20;     const stu = state.students.find((s) => s.id === document.getElementById('inspectorStudentSelect').value);

&#x20;     if (!stu) return;

&#x20;     const decision = document.getElementById('inspectorDecisionSelect').value;

&#x20;     const reason = document.getElementById('inspectorReasonInput').value.trim();

&#x20;     const teacherComment = document.getElementById('inspectorTeacherComment').value.trim();

&#x20;     const inspectorComment = document.getElementById('inspectorOfficialComment').value.trim();

&#x20;     const notifyDate = document.getElementById('inspectorNotifyDateInput').value || '2027-07-06';

&#x20;     const adminAuthorized = document.getElementById('authAdminCheck').checked;

&#x20;     const inspectorAuthorized = document.getElementById('authInspectorCheck').checked;



&#x20;     stu.inspectorDecision = {

&#x20;       decision, reason, teacherComment, inspectorComment, notifyDate,

&#x20;       adminAuthorized, inspectorAuthorized, notified: true

&#x20;     };

&#x20;     stu.ceb = { decision, date: notifyDate };

&#x20;     if (inspectorComment) {

&#x20;       stu.remarks.unshift({

&#x20;         id: 'insp-' + Date.now(),

&#x20;         category: 'Inspection',

&#x20;         period: 'Bilan final',

&#x20;         date: notifyDate,

&#x20;         text: `\[Inspecteur Pichu] ${inspectorComment}`

&#x20;       });

&#x20;     }



&#x20;     const dualAuthOk = adminAuthorized \&\& inspectorAuthorized;

&#x20;     dispatchEmail({

&#x20;       to: stu.email,

&#x20;       guardianTo: stu.guardianEmail,

&#x20;       studentId: stu.id,

&#x20;       subject: `Décision de fin d'année (${decision}) — Notification prévue le ${notifyDate}`,

&#x20;       body: \[

&#x20;         `Bonjour ${stu.username},`,

&#x20;         `Décision : ${decision} (notification programmée le ${notifyDate}).`,

&#x20;         `Raison : ${reason || '—'}`,

&#x20;         `Commentaire professeur : ${teacherComment || '—'}`,

&#x20;         `Commentaire Inspecteur Pichu : ${inspectorComment || '—'}`,

&#x20;         `Double autorisation (Admin + Inspecteur Pichu) : ${dualAuthOk ? 'ACCORDÉE — Accès portail 6e débloqué' : 'EN ATTENTE'}`

&#x20;       ].join('\\n'),

&#x20;       tag: 'Décision \& 6e'

&#x20;     });

&#x20;     saveState();

&#x20;     renderAll();

&#x20;     showToast(dualAuthOk

&#x20;       ? `Décision enregistrée et double autorisation accordée pour ${stu.username}.`

&#x20;       : `Décision enregistrée (notification prévue le ${notifyDate}).`);

&#x20;   }



&#x20;   /\* Portail 6e \*/

&#x20;   function renderPortal6e() {

&#x20;     const open = isNew6ePortalOpen();

&#x20;     document.getElementById('portal6eBanner').classList.toggle('hidden', !open);

&#x20;     document.getElementById('portal6eSummary').textContent = 'Portail 6e primaire actif (Nouvelle aventure).';

&#x20;     document.getElementById('portal6eGateNotice').textContent = open

&#x20;       ? 'Portail 6e ouvert.'

&#x20;       : 'Verrouillé jusqu’au 10 juillet 2027 (activez la simulation Admin pour tester).';

&#x20;     const stu = state.students.find((s) => s.id === (document.getElementById('parentStudentSelect')?.value || 'stu-1')) || state.students\[0];

&#x20;     const dualAuthOk = !!(stu.inspectorDecision?.adminAuthorized \&\& stu.inspectorDecision?.inspectorAuthorized);

&#x20;     document.getElementById('portal6eDecisionCard').innerHTML = `

&#x20;       <div class="text-xs font-bold text-indigo-700">Élève : ${stu.username}</div>

&#x20;       <div class="text-3xl font-black text-indigo-950">CEB : ${stu.ceb?.decision || 'Non publiée'}</div>

&#x20;       <div class="text-xs text-slate-500">Date : ${stu.ceb?.date || '—'} • Double autorisation : ${dualAuthOk ? 'Accordée ✓' : 'En attente'}</div>

&#x20;     `;

&#x20;   }



&#x20;   function printCebSheet() {

&#x20;     const stu = state.students.find((s) => s.id === (document.getElementById('parentStudentSelect')?.value || 'stu-1')) || state.students\[0];

&#x20;     document.getElementById('printCebSheet').innerHTML = `

&#x20;       <div class="flex items-center gap-3 border-b-2 border-indigo-800 pb-4">

&#x20;         <img src="${LOGO\_SRC}" alt="Logo" class="w-16 h-16 object-contain" onerror="applyLogoFallback(this)" />

&#x20;         <div><h1 class="text-2xl font-black text-indigo-950">Attestation CEB — 6e primaire</h1><div class="text-xs">${stu.username}</div></div>

&#x20;       </div>

&#x20;       <div class="text-4xl font-black text-center py-6">${stu.ceb?.decision || 'En attente'}</div>

&#x20;     `;

&#x20;     const sheet = document.getElementById('printCebSheet');

&#x20;     sheet.classList.add('active-print');

&#x20;     window.print();

&#x20;     sheet.classList.remove('active-print');

&#x20;   }



&#x20;   /\* Admin \*/

&#x20;   function unlockAdmin() {

&#x20;     if (document.getElementById('adminPinInput').value.trim() === ADMIN\_PIN) {

&#x20;       state.adminUnlocked = true;

&#x20;       saveState();

&#x20;       renderAll();

&#x20;       showToast('Admin déverrouillé.');

&#x20;     } else {

&#x20;       showToast('PIN incorrect.', 'error');

&#x20;     }

&#x20;   }

&#x20;   function switchAdminSection(sec) {

&#x20;     document.querySelectorAll('.admin-sec').forEach((el) => el.classList.add('hidden'));

&#x20;     document.getElementById('admin-sec-' + sec).classList.remove('hidden');

&#x20;     renderAdmin();

&#x20;   }

&#x20;   function markAllAdminNotificationsRead() {

&#x20;     state.adminNotifications.forEach((n) => { n.read = true; });

&#x20;     saveState();

&#x20;     renderAll();

&#x20;   }

&#x20;   function applySanctionToNotif(notifId, sanction) {

&#x20;     const n = state.adminNotifications.find((x) => x.id === notifId);

&#x20;     if (!n) return;

&#x20;     n.sanctionApplied = sanction;

&#x20;     n.read = true;

&#x20;     const stu = state.students.find((s) => s.id === n.studentId);

&#x20;     if (stu) {

&#x20;       if (sanction.includes('Retenue')) stu.detentions.push({ date: new Date().toLocaleDateString('fr-BE'), motif: sanction });

&#x20;       if (sanction.includes('Annulation')) stu.exclusions.push({ date: new Date().toLocaleDateString('fr-BE'), motif: sanction });

&#x20;       dispatchEmail({ to: stu.email, guardianTo: stu.guardianEmail, studentId: stu.id, subject: `Décision Pichu Guide : ${sanction}`, body: `${n.title}\\nSanction appliquée : ${sanction}` });

&#x20;     }

&#x20;     saveState();

&#x20;     renderAll();

&#x20;     showToast(`Sanction appliquée : ${sanction}`);

&#x20;   }



&#x20;   function renderAdminBulletins() {

&#x20;     const sSel = document.getElementById('bulletinStudentSelect');

&#x20;     const gSubj = document.getElementById('gradeSubjectInput');

&#x20;     const cur = sSel.value;

&#x20;     sSel.innerHTML = state.students.map((s) => `<option value="${s.id}">${s.username}</option>`).join('');

&#x20;     if (cur \&\& state.students.some((s) => s.id === cur)) sSel.value = cur;

&#x20;     if (!gSubj.innerHTML) gSubj.innerHTML = FWB\_SUBJECTS.map((m) => `<option value="${m}">${m}</option>`).join('');

&#x20;     const stu = state.students.find((s) => s.id === sSel.value) || state.students\[0];

&#x20;     const pName = document.getElementById('bulletinPeriodSelect').value;

&#x20;     const pObj = stu.periods\[pName];

&#x20;     document.getElementById('bulletinReleaseDateInput').value = pObj.releaseDate || '';

&#x20;     document.getElementById('adminBulletinGradesList').innerHTML = (pObj.grades || \[]).map((g) =>

&#x20;       `<div class="flex justify-between rounded-xl border p-3 text-sm"><span><strong>${g.subject}</strong> — ${g.title}</span><strong>${g.score}/${g.maxScore}</strong></div>`

&#x20;     ).join('') || '<div class="text-xs text-slate-500">Aucune note.</div>';

&#x20;   }

&#x20;   function saveBulletinMeta() {

&#x20;     const stu = state.students.find((s) => s.id === document.getElementById('bulletinStudentSelect').value);

&#x20;     const pName = document.getElementById('bulletinPeriodSelect').value;

&#x20;     if (stu) { stu.periods\[pName].releaseDate = document.getElementById('bulletinReleaseDateInput').value; saveState(); }

&#x20;   }

&#x20;   function handleAddGrade(e) {

&#x20;     e.preventDefault();

&#x20;     const stu = state.students.find((s) => s.id === document.getElementById('bulletinStudentSelect').value);

&#x20;     const pName = document.getElementById('bulletinPeriodSelect').value;

&#x20;     stu.periods\[pName].grades.push({

&#x20;       subject: document.getElementById('gradeSubjectInput').value,

&#x20;       title: document.getElementById('gradeTitleInput').value.trim(),

&#x20;       score: Number(document.getElementById('gradeScoreInput').value),

&#x20;       maxScore: Number(document.getElementById('gradeMaxInput').value) || 20

&#x20;     });

&#x20;     e.target.reset();

&#x20;     saveState();

&#x20;     renderAll();

&#x20;   }



&#x20;   function addMsfQuestion(type) {

&#x20;     state.msfDraft.questions.push({ id: 'dq-' + Date.now(), type, prompt: 'Nouvelle question', options: \['Option A', 'Option B'], correctIndex: 0 });

&#x20;     saveState();

&#x20;     renderAdmin();

&#x20;   }

&#x20;   function publishMsfEvaluation() {

&#x20;     const ev = {

&#x20;       id: 'form-' + Date.now(),

&#x20;       title: state.msfDraft.title || 'Évaluation FWB',

&#x20;       subject: state.msfDraft.subject,

&#x20;       maxScore: state.msfDraft.maxScore,

&#x20;       authorizedByAdmin: true,

&#x20;       questions: JSON.parse(JSON.stringify(state.msfDraft.questions))

&#x20;     };

&#x20;     state.formEvals.unshift(ev);

&#x20;     state.students.forEach((stu) => {

&#x20;       dispatchEmail({

&#x20;         to: stu.email,

&#x20;         guardianTo: stu.guardianEmail,

&#x20;         studentId: stu.id,

&#x20;         subject: `Nouvelle évaluation à étudier : ${ev.title}`,

&#x20;         body: `Bonjour ${stu.username},\\nUne nouvelle évaluation (${ev.subject}) est programmée : ${ev.title}. Consulte la Synthèse Pichu Guide.`

&#x20;       });

&#x20;     });

&#x20;     saveState();

&#x20;     renderAll();

&#x20;     showToast('Évaluation publiée et courriels automatiques envoyés.');

&#x20;   }

&#x20;   function generatePdfFallbackQuiz() { addMsfQuestion('choice'); const b = document.getElementById('msfExtraBox'); b.classList.remove('hidden'); b.textContent = 'Repli local PDF actif : question ajoutée.'; }

&#x20;   function toggleFormsQr() { const b = document.getElementById('msfExtraBox'); b.classList.toggle('hidden'); b.textContent = `QR Code : ${state.visitorCode}`; }

&#x20;   function requestFormsAuthorization() { const b = document.getElementById('msfExtraBox'); b.classList.remove('hidden'); b.textContent = 'Autorisation Admin validée.'; }



&#x20;   function renderReminderRecipients() {

&#x20;     const cfg = state.autoReminderConfig || { enabled: true, daysBefore: 3, lastRun: '' };

&#x20;     const toggle = document.getElementById('autoReminderEnabledToggle');

&#x20;     const daysSel = document.getElementById('autoReminderDaysSelect');

&#x20;     const lastRunEl = document.getElementById('autoReminderLastRun');

&#x20;     if (toggle) toggle.checked = !!cfg.enabled;

&#x20;     if (daysSel) daysSel.value = String(cfg.daysBefore || 3);

&#x20;     if (lastRunEl) lastRunEl.textContent = cfg.lastRun ? `Dernière passe : ${cfg.lastRun}` : 'Jamais exécutée';



&#x20;     const sel = document.getElementById('reminderEvalSelect');

&#x20;     if (!sel.innerHTML) sel.innerHTML = state.journalEvaluations.map((ev) => `<option value="${ev.id}">${ev.date} — ${ev.title}</option>`).join('');

&#x20;     const ev = state.journalEvaluations.find((e) => e.id === sel.value) || state.journalEvaluations\[0];

&#x20;     if (!ev) return;

&#x20;     document.getElementById('reminderRecipientsList').innerHTML = state.students.map((s) => {

&#x20;       const checked = (ev.assignedStudentIds || \[]).includes(s.id);

&#x20;       return `<label class="flex items-center gap-2 rounded-xl border bg-white p-2.5 text-xs font-semibold"><input type="checkbox" ${checked ? 'checked' : ''} onchange="toggleReminderAssignment('${ev.id}','${s.id}',this.checked)" /><span>${s.username}</span></label>`;

&#x20;     }).join('');

&#x20;     const names = state.students.filter((s) => (ev.assignedStudentIds || \[]).includes(s.id)).map((s) => s.username);

&#x20;     document.getElementById('reminderPreviewBox').textContent = `Destinataires exclusifs : ${names.length ? names.join(', ') : 'Aucun'}`;

&#x20;   }



&#x20;   function saveAutoReminderConfig() {

&#x20;     state.autoReminderConfig = {

&#x20;       ...state.autoReminderConfig,

&#x20;       enabled: !!document.getElementById('autoReminderEnabledToggle')?.checked,

&#x20;       daysBefore: Number(document.getElementById('autoReminderDaysSelect')?.value) || 3

&#x20;     };

&#x20;     saveState();

&#x20;     renderReminderRecipients();

&#x20;     showToast('Configuration des rappels automatiques Pichu Guide enregistrée.');

&#x20;   }



&#x20;   function runPichuGuideAutoReminders(manual = false) {

&#x20;     const cfg = state.autoReminderConfig || { enabled: true, daysBefore: 3, sentKeys: \[] };

&#x20;     if (!manual \&\& !cfg.enabled) return;

&#x20;     const now = new Date();

&#x20;     const todayMidnight = new Date(now.getFullYear(), now.getMonth(), now.getDate()).getTime();

&#x20;     const windowMs = (Number(cfg.daysBefore) || 3) \* 86400000;

&#x20;     let sentCount = 0;



&#x20;     state.journalEvaluations.forEach((ev) => {

&#x20;       const evTime = new Date((ev.date || '') + 'T00:00:00').getTime();

&#x20;       const isUpcoming = manual || (!isNaN(evTime) \&\& evTime >= todayMidnight \&\& evTime - todayMidnight <= windowMs);

&#x20;       if (!isUpcoming) return;

&#x20;       const targets = state.students.filter((s) => (ev.assignedStudentIds || \[]).includes(s.id));

&#x20;       targets.forEach((stu) => {

&#x20;         const key = `${ev.id}::${stu.id}::${cfg.daysBefore}`;

&#x20;         if (!manual \&\& (cfg.sentKeys || \[]).includes(key)) return;

&#x20;         const body = `Pichu Guide — Rappel d'étude : « ${ev.title} » (${ev.subject}) prévue le ${ev.date}. Pense à réviser dans l'onglet Synthèse.`;

&#x20;         stu.reminders.unshift({ id: 'auto-rem-' + Date.now() + '-' + stu.id, evalTitle: ev.title, date: ev.date, body });

&#x20;         dispatchEmail({ to: stu.email, guardianTo: stu.guardianEmail, studentId: stu.id, subject: `Rappel Pichu Guide : ${ev.title}`, body, tag: 'Rappel auto' });

&#x20;         if (!(cfg.sentKeys || \[]).includes(key)) cfg.sentKeys.push(key);

&#x20;         sentCount++;

&#x20;       });

&#x20;     });



&#x20;     cfg.lastRun = new Date().toLocaleString('fr-BE');

&#x20;     state.autoReminderConfig = cfg;

&#x20;     saveState();

&#x20;     renderAll();

&#x20;     if (manual) {

&#x20;       showToast(sentCount ? `Pichu Guide a envoyé ${sentCount} rappel(s) d'étude.` : 'Aucun élève assigné trouvé pour les évaluations.');

&#x20;     }

&#x20;   }



&#x20;   function setAntiCheatPower(power) {

&#x20;     const defaults = {

&#x20;       doux: { threshold: 3, blockCopy: false, autoDetention: false },

&#x20;       standard: { threshold: 2, blockCopy: false, autoDetention: false },

&#x20;       strict: { threshold: 2, blockCopy: true, autoDetention: false },

&#x20;       ultra: { threshold: 1, blockCopy: true, autoDetention: true }

&#x20;     };

&#x20;     const preset = defaults\[power] || defaults.standard;

&#x20;     state.antiCheatConfig = { power, ...preset };

&#x20;     saveState();

&#x20;     renderAntiCheatAdmin();

&#x20;     showToast(`Puissance Anti-triche Pichu Guide réglée sur ${power.toUpperCase()}.`);

&#x20;   }



&#x20;   function saveAntiCheatConfig() {

&#x20;     state.antiCheatConfig = {

&#x20;       power: state.antiCheatConfig?.power || 'standard',

&#x20;       threshold: Math.max(1, Number(document.getElementById('antiCheatThresholdInput')?.value) || 2),

&#x20;       blockCopy: !!document.getElementById('antiCheatBlockCopyToggle')?.checked,

&#x20;       autoDetention: !!document.getElementById('antiCheatAutoDetentionToggle')?.checked

&#x20;     };

&#x20;     saveState();

&#x20;     renderAntiCheatAdmin();

&#x20;   }



&#x20;   function renderAntiCheatAdmin() {

&#x20;     const cfg = state.antiCheatConfig || { power: 'standard', threshold: 2, blockCopy: false, autoDetention: false };

&#x20;     const badge = document.getElementById('antiCheatPowerBadge');

&#x20;     if (badge) badge.textContent = `Puissance active : ${cfg.power.toUpperCase()}`;

&#x20;     document.querySelectorAll('\[data-power-btn]').forEach((btn) => {

&#x20;       const active = btn.getAttribute('data-power-btn') === cfg.power;

&#x20;       btn.className = 'rounded-2xl border p-4 text-left transition ' +

&#x20;         (active ? 'border-rose-600 bg-rose-50 ring-2 ring-rose-300' : 'border-slate-200 bg-white hover:bg-slate-50');

&#x20;     });

&#x20;     const th = document.getElementById('antiCheatThresholdInput');

&#x20;     const bc = document.getElementById('antiCheatBlockCopyToggle');

&#x20;     const ad = document.getElementById('antiCheatAutoDetentionToggle');

&#x20;     if (th) th.value = String(cfg.threshold);

&#x20;     if (bc) bc.checked = !!cfg.blockCopy;

&#x20;     if (ad) ad.checked = !!cfg.autoDetention;

&#x20;   }

&#x20;   function toggleReminderAssignment(evalId, stuId, checked) {

&#x20;     const ev = state.journalEvaluations.find((e) => e.id === evalId);

&#x20;     if (!ev) return;

&#x20;     ev.assignedStudentIds = ev.assignedStudentIds || \[];

&#x20;     if (checked \&\& !ev.assignedStudentIds.includes(stuId)) ev.assignedStudentIds.push(stuId);

&#x20;     if (!checked) ev.assignedStudentIds = ev.assignedStudentIds.filter((id) => id !== stuId);

&#x20;     saveState();

&#x20;     renderReminderRecipients();

&#x20;   }

&#x20;   function sendTargetedReminders() {

&#x20;     const ev = state.journalEvaluations.find((e) => e.id === document.getElementById('reminderEvalSelect').value);

&#x20;     const note = document.getElementById('reminderCustomNote').value.trim();

&#x20;     const targets = state.students.filter((s) => (ev?.assignedStudentIds || \[]).includes(s.id));

&#x20;     if (!targets.length) return showToast('Aucun élève assigné.', 'error');

&#x20;     targets.forEach((stu) => {

&#x20;       const body = `Rappel : ${ev.title} (${ev.date}). ${note}`;

&#x20;       stu.reminders.unshift({ id: 'rem-' + Date.now() + '-' + stu.id, evalTitle: ev.title, date: ev.date, body });

&#x20;       dispatchEmail({ to: stu.email, guardianTo: stu.guardianEmail, studentId: stu.id, subject: `Rappel : ${ev.title}`, body });

&#x20;     });

&#x20;     saveState();

&#x20;     renderAll();

&#x20;     showToast(`Rappels envoyés à ${targets.length} élève(s).`);

&#x20;   }



&#x20;   function handleAddRetard(e) {

&#x20;     e.preventDefault();

&#x20;     const stu = state.students.find((s) => s.id === document.getElementById('retardStudentSelect').value);

&#x20;     const excused = document.getElementById('retardExcusedSelect').value === 'true';

&#x20;     stu.retards.push({ date: new Date().toLocaleDateString('fr-BE'), excused, reason: document.getElementById('retardReasonInput').value.trim() || 'Retard' });

&#x20;     if (stu.retards.filter((r) => !r.excused).length >= 3) {

&#x20;       stu.detentions.push({ date: new Date().toLocaleDateString('fr-BE'), motif: 'Escalade automatique ≥ 3 retards' });

&#x20;     }

&#x20;     e.target.reset();

&#x20;     saveState();

&#x20;     renderAll();

&#x20;   }



&#x20;   function toggleSimulateJuly10(checked) { state.simulateJuly10 = checked; saveState(); renderAll(); }

&#x20;   function loadCebForm() {

&#x20;     const stu = state.students.find((s) => s.id === document.getElementById('cebStudentSelect').value) || state.students\[0];

&#x20;     document.getElementById('cebDecisionSelect').value = stu.ceb?.decision || 'AOA';

&#x20;     document.getElementById('cebDateInput').value = stu.ceb?.date || new Date().toISOString().slice(0, 10);

&#x20;   }

&#x20;   function saveCebDecision() {

&#x20;     const stu = state.students.find((s) => s.id === document.getElementById('cebStudentSelect').value);

&#x20;     stu.ceb = { decision: document.getElementById('cebDecisionSelect').value, date: document.getElementById('cebDateInput').value };

&#x20;     dispatchEmail({ to: stu.email, guardianTo: stu.guardianEmail, studentId: stu.id, subject: `CEB : ${stu.ceb.decision}`, body: `Décision officielle CEB : ${stu.ceb.decision}` });

&#x20;     saveState();

&#x20;     renderAll();

&#x20;     showToast('Décision CEB enregistrée.');

&#x20;   }



&#x20;   function renderAdmin() {

&#x20;     document.getElementById('lastUpdatedLabel').textContent = 'Cycle ' + new Date().getFullYear();

&#x20;     const unlocked = state.adminUnlocked;

&#x20;     document.getElementById('adminLockCard').classList.toggle('hidden', unlocked);

&#x20;     document.getElementById('adminDashboard').classList.toggle('hidden', !unlocked);

&#x20;     if (!unlocked) return;



&#x20;     document.getElementById('adminNotificationsList').innerHTML = state.adminNotifications.length

&#x20;       ? state.adminNotifications.map((n) => `

&#x20;           <div class="rounded-xl border p-3.5 text-xs space-y-2 ${n.read ? 'bg-slate-50 border-slate-200' : 'bg-rose-50/70 border-rose-300'}">

&#x20;             <div class="flex items-center justify-between gap-2">

&#x20;               <strong class="text-sm">${n.title}</strong>

&#x20;               <span class="text-slate-500">${n.date}</span>

&#x20;             </div>

&#x20;             <div>${n.detail}</div>

&#x20;             ${n.recommendedSanction ? `

&#x20;               <div class="rounded-lg bg-white border border-rose-200 p-2.5 space-y-1.5">

&#x20;                 <div><strong>Sanction recommandée Pichu Guide :</strong> <span class="text-rose-800 font-bold">${n.recommendedSanction}</span></div>

&#x20;                 ${n.sanctionApplied

&#x20;                   ? `<div class="text-emerald-700 font-bold">Appliquée : ${n.sanctionApplied}</div>`

&#x20;                   : `<div class="flex flex-wrap gap-1.5">${(n.options || \[]).map((opt) => `<button type="button" onclick="applySanctionToNotif('${n.id}','${opt.replace(/'/g, "\\\\'")}')" class="rounded-lg bg-slate-900 text-white px-2.5 py-1 text-\[11px] font-semibold">${opt}</button>`).join('')}</div>`

&#x20;                 }

&#x20;               </div>

&#x20;             ` : ''}

&#x20;           </div>

&#x20;         `).join('')

&#x20;       : '<div class="text-xs text-slate-500">Aucune notification.</div>';



&#x20;     document.getElementById('pendingRegistrationsList').innerHTML = state.pendingRegistrations.length

&#x20;       ? state.pendingRegistrations.map((p) => `<div class="flex justify-between items-center rounded-xl bg-amber-50 border p-3 text-xs"><span><strong>${p.username}</strong> (${p.email})</span><button type="button" onclick="approveRegistration('${p.id}')" class="rounded-lg bg-emerald-600 text-white font-bold px-3 py-1.5">Approuver</button></div>`).join('')

&#x20;       : '<div class="text-xs text-slate-500">Aucune demande en attente.</div>';



&#x20;     document.getElementById('adminStudentsList').innerHTML = state.students.map((s) =>

&#x20;       `<div class="flex justify-between rounded-xl border p-3"><span><strong>${s.username}</strong> • ${s.email}</span><span class="font-mono text-xs">${s.accessCode}</span></div>`

&#x20;     ).join('');



&#x20;     const mSel = document.getElementById('msfSubjectSelect');

&#x20;     if (!mSel.innerHTML) mSel.innerHTML = FWB\_SUBJECTS.map((m) => `<option value="${m}">${m}</option>`).join('');

&#x20;     document.getElementById('msfTitleInput').value = state.msfDraft.title;

&#x20;     document.getElementById('msfQuestionsBuilder').innerHTML = (state.msfDraft.questions || \[]).map((q, i) =>

&#x20;       `<div class="rounded-xl border bg-slate-50 p-3 text-xs"><input type="text" value="${q.prompt}" oninput="state.msfDraft.questions\[${i}].prompt=this.value;saveState();" class="w-full rounded-lg border bg-white px-2.5 py-1.5" /></div>`

&#x20;     ).join('');



&#x20;     renderAdminBulletins();

&#x20;     renderReminderRecipients();

&#x20;     renderAntiCheatAdmin();

&#x20;     document.getElementById('retardStudentSelect').innerHTML = state.students.map((s) => `<option value="${s.id}">${s.username}</option>`).join('');

&#x20;     document.getElementById('adminRetardsList').innerHTML = state.students.map((s) =>

&#x20;       `<div class="rounded-xl border p-3 flex justify-between"><span><strong>${s.username}</strong> — ${s.retards.length} retard(s)</span><span class="text-xs font-bold text-red-700">${s.detentions.length} retenue(s)</span></div>`

&#x20;     ).join('');



&#x20;     document.getElementById('simulateJuly10Toggle').checked = !!state.simulateJuly10;

&#x20;     document.getElementById('july6LockStatus').textContent = new Date() >= new Date(new Date().getFullYear(), 6, 6)

&#x20;       ? 'Verrou du 6 juillet levé.'

&#x20;       : '🔒 Décision de fin d’année verrouillée jusqu’au 6 juillet.';

&#x20;     const cebSel = document.getElementById('cebStudentSelect');

&#x20;     const curCeb = cebSel.value;

&#x20;     cebSel.innerHTML = state.students.map((s) => `<option value="${s.id}">${s.username}</option>`).join('');

&#x20;     if (curCeb \&\& state.students.some((s) => s.id === curCeb)) cebSel.value = curCeb;

&#x20;     loadCebForm();



&#x20;     document.getElementById('adminOutboxList').innerHTML = state.outbox.length

&#x20;       ? state.outbox.map((m) => `<div class="rounded-xl border p-3 flex justify-between items-center text-xs"><div><strong>${m.subject}</strong> — ${m.to}</div><button type="button" onclick='openEmailModal(${JSON.stringify(m).replace(/'/g, "\&apos;")})' class="rounded-lg bg-slate-900 text-white px-3 py-1.5">Aperçu</button></div>`).join('')

&#x20;       : '<div class="text-xs text-slate-500">Outbox vide.</div>';

&#x20;   }



&#x20;   function renderAll() {

&#x20;     renderNav();

&#x20;     renderGuide();

&#x20;     renderSynthese();

&#x20;     renderDevoirs();

&#x20;     renderEvaluations();

&#x20;     renderBulletinsTab();

&#x20;     renderHistoryTab();

&#x20;     renderVieClasse();

&#x20;     renderInspectorSection();

&#x20;     renderPortal6e();

&#x20;     renderAdmin();

&#x20;   }



&#x20;   window.addEventListener('DOMContentLoaded', () => {

&#x20;     runPichuGuideAutoReminders(false);

&#x20;     switchTab(state.activeTab || 'accueil');

&#x20;   });

&#x20; </script>

</body>

</html>

