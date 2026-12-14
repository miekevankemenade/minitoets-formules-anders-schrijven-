<!DOCTYPE html>
<html lang="nl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Oefentoets: Formules Anders Schrijven (met Spellingcontrole & Cijfer)</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            background-color: #f1f5f9;
            font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
        }
        .math-font {
            font-family: "Times New Roman", Times, serif;
            font-style: italic;
        }
        .custom-shadow {
            box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.05), 0 2px 4px -2px rgb(0 0 0 / 0.05);
        }
    </style>
</head>
<body class="py-6 px-4 md:py-12 md:px-8 text-slate-800 animate-fadeIn">

    <div class="max-w-3xl mx-auto">
        
        <!-- Header Card -->
        <div class="bg-white rounded-2xl p-6 md:p-8 mb-8 custom-shadow border border-slate-200/80">
            <div class="flex items-center gap-4 mb-4">
                <div class="bg-indigo-600 text-white p-3 rounded-xl shadow-md shadow-indigo-200">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
                    </svg>
                </div>
                <div>
                    <span class="text-xs font-semibold uppercase tracking-wider text-indigo-600 bg-indigo-50 px-2.5 py-1 rounded-full">Interactieve Toets</span>
                    <h1 class="text-2xl md:text-3xl font-bold text-slate-900 mt-1">Formules Anders Schrijven</h1>
                </div>
            </div>
            
            <p class="text-slate-600 leading-relaxed mb-4 text-sm md:text-base">
                Welkom bij deze officiële oefentoets! Je gaat leren hoe je een formule andersom opschrijft. 
                Wat links en rechts van de is-gelijk (<span class="math-font text-lg font-bold">=</span>) staat, mag je in zijn geheel verwisselen. De berekening zelf verandert niet!
            </p>

            <div class="bg-indigo-50/70 border-l-4 border-indigo-500 p-4 rounded-r-xl mb-4">
                <h3 class="font-bold text-indigo-950 text-xs md:text-sm mb-1">📋 Toetsregels voor leerlingen:</h3>
                <ul class="text-xs text-indigo-900 list-disc list-inside space-y-1">
                    <li>Schrijf de <strong>volledige nieuwe formule</strong> op (inclusief het <span class="math-font font-bold">=</span>-teken).</li>
                    <li>Gebruik <strong class="text-sm">×</strong>, <strong class="text-sm">x</strong> of <strong class="text-sm">*</strong> voor vermenigvuldigen.</li>
                    <li>🔄 <strong>Volledig flexibel:</strong> Je mag de volgorde rond het <span class="math-font font-bold">×</span>-teken (keer) én rond het <span class="math-font font-bold">+</span>-teken (plus) zelf bepalen (bijv. <code>kosten = 15 + aantal uren × 8</code> is ook helemaal goed!).</li>
                    <li>✨ <strong>Spaties overbodig:</strong> Je mag spaties gebruiken, maar alles zonder spaties aan elkaar schrijven (zoals <code>aantaluren</code> of <code>uren×8</code>) mag nu ook!</li>
                    <li>⚠️ <strong>Let op:</strong> Zodra je een vraag controleert, wordt deze <strong>vergrendeld</strong>. Je kunt je antwoord daarna niet meer aanpassen!</li>
                </ul>
            </div>

            <!-- Global Progress Bar -->
            <div class="mt-6 pt-4 border-t border-slate-100">
                <div class="flex justify-between items-center text-xs font-semibold text-slate-500 mb-2">
                    <span>Voortgang & Vergrendeling</span>
                    <span id="progress-text">0 van de 10 ingeleverd</span>
                </div>
                <div class="w-full bg-slate-100 h-2.5 rounded-full overflow-hidden">
                    <div id="progress-bar" class="bg-indigo-600 h-full w-0 transition-all duration-300 rounded-full"></div>
                </div>
            </div>
        </div>

        <!-- Questions Container -->
        <div class="space-y-6">
            
            <!-- Vraag 1 -->
            <div class="bg-white rounded-2xl p-6 custom-shadow border border-slate-200/80 transition-all duration-200" id="card-1">
                <div class="flex items-center justify-between mb-3">
                    <div class="flex items-center gap-3 flex-wrap">
                        <span class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-100 text-slate-700 font-bold text-sm" id="badge-1">1</span>
                        <span class="text-xs font-semibold text-indigo-600 bg-indigo-50 px-2 py-0.5 rounded">Klusjesman</span>
                        <span class="eindterm" title="Eindterm uit de syllabus centraal examen" style="display:inline-block;font-size:12px;font-weight:700;color:#5E0696;background:#DDFBFF;border-radius:12px;padding:3px 10px;margin:4px 0">WI/K/4.4 · gelijkwaardige formules: een woordformule anders schrijven · kerndoel 12</span>
                    </div>
                    <span id="status-1" class="hidden text-xs font-bold px-2.5 py-1 rounded-full"></span>
                </div>
                <div class="bg-slate-50 border-l-2 border-slate-300 p-3 rounded-r-lg mb-4 text-xs text-slate-600 italic">
                    📍 Een klusjesman vraagt een vast bedrag van € 15 aan voorrijkosten en daarnaast € 8 per gewerkt uur. De formule hiervoor is:
                </div>
                <div class="bg-slate-50 rounded-xl p-4 mb-4 text-center border border-slate-100">
                    <span class="math-font text-xl text-slate-900">aantal uren × 8 + 15 = kosten</span>
                </div>
                <div class="flex flex-col md:flex-row gap-3">
                    <input type="text" id="input-1" placeholder="Schrijf de formule andersom op..." oninput="updateProgressBar()"
                        class="flex-1 px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:border-indigo-500 focus:ring-2 focus:ring-indigo-100 font-medium transition duration-150">
                    <button id="btn-check-1" onclick="checkIndividual(1)" class="bg-slate-800 hover:bg-slate-900 text-white px-6 py-3 rounded-xl font-medium text-sm transition shrink-0">Controleer & Vergrendel</button>
                    <button id="btn-tip-1" onclick="toggleHint(1)" class="text-slate-500 hover:text-slate-800 hover:bg-slate-50 px-3 py-3 rounded-xl border border-dashed border-slate-200 text-xs font-medium shrink-0">Tip?</button>
                </div>
                <p id="hint-1" class="hidden mt-3 text-xs text-amber-700 bg-amber-50 p-3 rounded-lg border border-amber-100">💡 <strong>Tip:</strong> Begin met <code>kosten = ...</code>. Je mag de vermenigvuldiging én de plus omdraaien (bijv. <code>15 + ...</code>).</p>
                <div id="feedback-1" class="hidden mt-3 text-xs p-3 rounded-lg border"></div>
            </div>

            <!-- Vraag 2 -->
            <div class="bg-white rounded-2xl p-6 custom-shadow border border-slate-200/80 transition-all duration-200" id="card-2">
                <div class="flex items-center justify-between mb-3">
                    <div class="flex items-center gap-3 flex-wrap">
                        <span class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-100 text-slate-700 font-bold text-sm" id="badge-2">2</span>
                        <span class="text-xs font-semibold text-indigo-600 bg-indigo-50 px-2 py-0.5 rounded">Bioscoop</span>
                        <span class="eindterm" title="Eindterm uit de syllabus centraal examen" style="display:inline-block;font-size:12px;font-weight:700;color:#5E0696;background:#DDFBFF;border-radius:12px;padding:3px 10px;margin:4px 0">WI/K/4.4 · gelijkwaardige formules: een woordformule anders schrijven · kerndoel 12</span>
                    </div>
                    <span id="status-2" class="hidden text-xs font-bold px-2.5 py-1 rounded-full"></span>
                </div>
                <div class="bg-slate-50 border-l-2 border-slate-300 p-3 rounded-r-lg mb-4 text-xs text-slate-600 italic">
                    📍 Een ticket voor de bioscoop kost € 12,50 per persoon. Om het totale bedrag uit te rekenen, gebruik je deze formule:
                </div>
                <div class="bg-slate-50 rounded-xl p-4 mb-4 text-center border border-slate-100">
                    <span class="math-font text-xl text-slate-900">aantal personen × 12.50 = bedrag</span>
                </div>
                <div class="flex flex-col md:flex-row gap-3">
                    <input type="text" id="input-2" placeholder="Schrijf de formule andersom op..." oninput="updateProgressBar()"
                        class="flex-1 px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:border-indigo-500 focus:ring-2 focus:ring-indigo-100 font-medium transition duration-150">
                    <button id="btn-check-2" onclick="checkIndividual(2)" class="bg-slate-800 hover:bg-slate-900 text-white px-6 py-3 rounded-xl font-medium text-sm transition shrink-0">Controleer & Vergrendel</button>
                    <button id="btn-tip-2" onclick="toggleHint(2)" class="text-slate-500 hover:text-slate-800 hover:bg-slate-50 px-3 py-3 rounded-xl border border-dashed border-slate-200 text-xs font-medium shrink-0">Tip?</button>
                </div>
                <p id="hint-2" class="hidden mt-3 text-xs text-amber-700 bg-amber-50 p-3 rounded-lg border border-amber-100">💡 <strong>Tip:</strong> Begin met <code>bedrag = ...</code>. Je mag ook <code>12.50 × aantal personen</code> schrijven.</p>
                <div id="feedback-2" class="hidden mt-3 text-xs p-3 rounded-lg border"></div>
            </div>

            <!-- Vraag 3 -->
            <div class="bg-white rounded-2xl p-6 custom-shadow border border-slate-200/80 transition-all duration-200" id="card-3">
                <div class="flex items-center justify-between mb-3">
                    <div class="flex items-center gap-3 flex-wrap">
                        <span class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-100 text-slate-700 font-bold text-sm" id="badge-3">3</span>
                        <span class="text-xs font-semibold text-indigo-600 bg-indigo-50 px-2 py-0.5 rounded">Fruitwinkel</span>
                        <span class="eindterm" title="Eindterm uit de syllabus centraal examen" style="display:inline-block;font-size:12px;font-weight:700;color:#5E0696;background:#DDFBFF;border-radius:12px;padding:3px 10px;margin:4px 0">WI/K/4.4 · gelijkwaardige formules: een woordformule anders schrijven · kerndoel 12</span>
                    </div>
                    <span id="status-3" class="hidden text-xs font-bold px-2.5 py-1 rounded-full"></span>
                </div>
                <div class="bg-slate-50 border-l-2 border-slate-300 p-3 rounded-r-lg mb-4 text-xs text-slate-600 italic">
                    📍 Bij de groenteman kost een zak biologische appels € 2,00 voor de luxe papieren verpakking plus € 4,00 per kilogram appels. Dit geeft de formule:
                </div>
                <div class="bg-slate-50 rounded-xl p-4 mb-4 text-center border border-slate-100">
                    <span class="math-font text-xl text-slate-900">gewicht × 4 + 2 = prijs</span>
                </div>
                <div class="flex flex-col md:flex-row gap-3">
                    <input type="text" id="input-3" placeholder="Schrijf de formule andersom op..." oninput="updateProgressBar()"
                        class="flex-1 px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:border-indigo-500 focus:ring-2 focus:ring-indigo-100 font-medium transition duration-150">
                    <button id="btn-check-3" onclick="checkIndividual(3)" class="bg-slate-800 hover:bg-slate-900 text-white px-6 py-3 rounded-xl font-medium text-sm transition shrink-0">Controleer & Vergrendel</button>
                    <button id="btn-tip-3" onclick="toggleHint(3)" class="text-slate-500 hover:text-slate-800 hover:bg-slate-50 px-3 py-3 rounded-xl border border-dashed border-slate-200 text-xs font-medium shrink-0">Tip?</button>
                </div>
                <p id="hint-3" class="hidden mt-3 text-xs text-amber-700 bg-amber-50 p-3 rounded-lg border border-amber-100">💡 <strong>Tip:</strong> Begin met <code>prijs = ...</code>. Je mag de vermenigvuldiging en de plus omdraaien (bijv. <code>2 + ...</code>).</p>
                <div id="feedback-3" class="hidden mt-3 text-xs p-3 rounded-lg border"></div>
            </div>

            <!-- Vraag 4 -->
            <div class="bg-white rounded-2xl p-6 custom-shadow border border-slate-200/80 transition-all duration-200" id="card-4">
                <div class="flex items-center justify-between mb-3">
                    <div class="flex items-center gap-3 flex-wrap">
                        <span class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-100 text-slate-700 font-bold text-sm" id="badge-4">4</span>
                        <span class="text-xs font-semibold text-indigo-600 bg-indigo-50 px-2 py-0.5 rounded">Tijd Omrekenen</span>
                        <span class="eindterm" title="Eindterm uit de syllabus centraal examen" style="display:inline-block;font-size:12px;font-weight:700;color:#5E0696;background:#DDFBFF;border-radius:12px;padding:3px 10px;margin:4px 0">WI/K/4.4 · gelijkwaardige formules: een woordformule anders schrijven · kerndoel 12</span>
                    </div>
                    <span id="status-4" class="hidden text-xs font-bold px-2.5 py-1 rounded-full"></span>
                </div>
                <div class="bg-slate-50 border-l-2 border-slate-300 p-3 rounded-r-lg mb-4 text-xs text-slate-600 italic">
                    📍 Er zitten exact 60 minuten in één uur. Om uren om te rekenen naar minuten, gebruik je deze eenvoudige formule:
                </div>
                <div class="bg-slate-50 rounded-xl p-4 mb-4 text-center border border-slate-100">
                    <span class="math-font text-xl text-slate-900">tijd × 60 = minuten</span>
                </div>
                <div class="flex flex-col md:flex-row gap-3">
                    <input type="text" id="input-4" placeholder="Schrijf de formule andersom op..." oninput="updateProgressBar()"
                        class="flex-1 px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:border-indigo-500 focus:ring-2 focus:ring-indigo-100 font-medium transition duration-150">
                    <button id="btn-check-4" onclick="checkIndividual(4)" class="bg-slate-800 hover:bg-slate-900 text-white px-6 py-3 rounded-xl font-medium text-sm transition shrink-0">Controleer & Vergrendel</button>
                    <button id="btn-tip-4" onclick="toggleHint(4)" class="text-slate-500 hover:text-slate-800 hover:bg-slate-50 px-3 py-3 rounded-xl border border-dashed border-slate-200 text-xs font-medium shrink-0">Tip?</button>
                </div>
                <p id="hint-4" class="hidden mt-3 text-xs text-amber-700 bg-amber-50 p-3 rounded-lg border border-amber-100">💡 <strong>Tip:</strong> Begin met <code>minuten = ...</code>. Je mag ook <code>60 × tijd</code> invullen.</p>
                <div id="feedback-4" class="hidden mt-3 text-xs p-3 rounded-lg border"></div>
            </div>

            <!-- Vraag 5 -->
            <div class="bg-white rounded-2xl p-6 custom-shadow border border-slate-200/80 transition-all duration-200" id="card-5">
                <div class="flex items-center justify-between mb-3">
                    <div class="flex items-center gap-3 flex-wrap">
                        <span class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-100 text-slate-700 font-bold text-sm" id="badge-5">5</span>
                        <span class="text-xs font-semibold text-indigo-600 bg-indigo-50 px-2 py-0.5 rounded">Planken Meten</span>
                        <span class="eindterm" title="Eindterm uit de syllabus centraal examen" style="display:inline-block;font-size:12px;font-weight:700;color:#5E0696;background:#DDFBFF;border-radius:12px;padding:3px 10px;margin:4px 0">WI/K/4.4 · gelijkwaardige formules: een woordformule anders schrijven · kerndoel 12</span>
                    </div>
                    <span id="status-5" class="hidden text-xs font-bold px-2.5 py-1 rounded-full"></span>
                </div>
                <div class="bg-slate-50 border-l-2 border-slate-300 p-3 rounded-r-lg mb-4 text-xs text-slate-600 italic">
                    📍 Een timmerman meet houten balken op in meters. Hij rekent dit makkelijk om naar centimeters (cm) met de volgende formule:
                </div>
                <div class="bg-slate-50 rounded-xl p-4 mb-4 text-center border border-slate-100">
                    <span class="math-font text-xl text-slate-900">lengte × 100 = cm</span>
                </div>
                <div class="flex flex-col md:flex-row gap-3">
                    <input type="text" id="input-5" placeholder="Schrijf de formule andersom op..." oninput="updateProgressBar()"
                        class="flex-1 px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:border-indigo-500 focus:ring-2 focus:ring-indigo-100 font-medium transition duration-150">
                    <button id="btn-check-5" onclick="checkIndividual(5)" class="bg-slate-800 hover:bg-slate-900 text-white px-6 py-3 rounded-xl font-medium text-sm transition shrink-0">Controleer & Vergrendel</button>
                    <button id="btn-tip-5" onclick="toggleHint(5)" class="text-slate-500 hover:text-slate-800 hover:bg-slate-50 px-3 py-3 rounded-xl border border-dashed border-slate-200 text-xs font-medium shrink-0">Tip?</button>
                </div>
                <p id="hint-5" class="hidden mt-3 text-xs text-amber-700 bg-amber-50 p-3 rounded-lg border border-amber-100">💡 <strong>Tip:</strong> Begin met <code>cm = ...</code>. Je mag ook <code>100 × lengte</code> gebruiken.</p>
                <div id="feedback-5" class="hidden mt-3 text-xs p-3 rounded-lg border"></div>
            </div>

            <!-- Vraag 6 -->
            <div class="bg-white rounded-2xl p-6 custom-shadow border border-slate-200/80 transition-all duration-200" id="card-6">
                <div class="flex items-center justify-between mb-3">
                    <div class="flex items-center gap-3 flex-wrap">
                        <span class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-100 text-slate-700 font-bold text-sm" id="badge-6">6</span>
                        <span class="text-xs font-semibold text-indigo-600 bg-indigo-50 px-2 py-0.5 rounded">Autoverhuur</span>
                        <span class="eindterm" title="Eindterm uit de syllabus centraal examen" style="display:inline-block;font-size:12px;font-weight:700;color:#5E0696;background:#DDFBFF;border-radius:12px;padding:3px 10px;margin:4px 0">WI/K/4.4 · gelijkwaardige formules: een woordformule anders schrijven · kerndoel 12</span>
                    </div>
                    <span id="status-6" class="hidden text-xs font-bold px-2.5 py-1 rounded-full"></span>
                </div>
                <div class="bg-slate-50 border-l-2 border-slate-300 p-3 rounded-r-lg mb-4 text-xs text-slate-600 italic">
                    📍 Een verhuurbedrijf vraagt een vaste huur van € 20 per dag, plus € 0,15 voor elke gereden kilometer. Om de ritprijs te berekenen, geldt de formule:
                </div>
                <div class="bg-slate-50 rounded-xl p-4 mb-4 text-center border border-slate-100">
                    <span class="math-font text-xl text-slate-900">aantal km × 0.15 + 20 = ritprijs</span>
                </div>
                <div class="flex flex-col md:flex-row gap-3">
                    <input type="text" id="input-6" placeholder="Schrijf de formule andersom op..." oninput="updateProgressBar()"
                        class="flex-1 px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:border-indigo-500 focus:ring-2 focus:ring-indigo-100 font-medium transition duration-150">
                    <button id="btn-check-6" onclick="checkIndividual(6)" class="bg-slate-800 hover:bg-slate-900 text-white px-6 py-3 rounded-xl font-medium text-sm transition shrink-0">Controleer & Vergrendel</button>
                    <button id="btn-tip-6" onclick="toggleHint(6)" class="text-slate-500 hover:text-slate-800 hover:bg-slate-50 px-3 py-3 rounded-xl border border-dashed border-slate-200 text-xs font-medium shrink-0">Tip?</button>
                </div>
                <p id="hint-6" class="hidden mt-3 text-xs text-amber-700 bg-amber-50 p-3 rounded-lg border border-amber-100">💡 <strong>Tip:</strong> Begin met <code>ritprijs = ...</code>. Je mag de vermenigvuldiging en de plus omdraaien (bijv. <code>20 + ...</code>).</p>
                <div id="feedback-6" class="hidden mt-3 text-xs p-3 rounded-lg border"></div>
            </div>

            <!-- Vraag 7 -->
            <div class="bg-white rounded-2xl p-6 custom-shadow border border-slate-200/80 transition-all duration-200" id="card-7">
                <div class="flex items-center justify-between mb-3">
                    <div class="flex items-center gap-3 flex-wrap">
                        <span class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-100 text-slate-700 font-bold text-sm" id="badge-7">7</span>
                        <span class="text-xs font-semibold text-indigo-600 bg-indigo-50 px-2 py-0.5 rounded">Tanken</span>
                        <span class="eindterm" title="Eindterm uit de syllabus centraal examen" style="display:inline-block;font-size:12px;font-weight:700;color:#5E0696;background:#DDFBFF;border-radius:12px;padding:3px 10px;margin:4px 0">WI/K/4.4 · gelijkwaardige formules: een woordformule anders schrijven · kerndoel 12</span>
                    </div>
                    <span id="status-7" class="hidden text-xs font-bold px-2.5 py-1 rounded-full"></span>
                </div>
                <div class="bg-slate-50 border-l-2 border-slate-300 p-3 rounded-r-lg mb-4 text-xs text-slate-600 italic">
                    📍 Een liter benzine kost bij de pomp momenteel € 1,82. Het totale bedrag van de tankbeurt bereken je zo:
                </div>
                <div class="bg-slate-50 rounded-xl p-4 mb-4 text-center border border-slate-100">
                    <span class="math-font text-xl text-slate-900">liter × 1.82 = totaalbedrag</span>
                </div>
                <div class="flex flex-col md:flex-row gap-3">
                    <input type="text" id="input-7" placeholder="Schrijf de formule andersom op..." oninput="updateProgressBar()"
                        class="flex-1 px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:border-indigo-500 focus:ring-2 focus:ring-indigo-100 font-medium transition duration-150">
                    <button id="btn-check-7" onclick="checkIndividual(7)" class="bg-slate-800 hover:bg-slate-900 text-white px-6 py-3 rounded-xl font-medium text-sm transition shrink-0">Controleer & Vergrendel</button>
                    <button id="btn-tip-7" onclick="toggleHint(7)" class="text-slate-500 hover:text-slate-800 hover:bg-slate-50 px-3 py-3 rounded-xl border border-dashed border-slate-200 text-xs font-medium shrink-0">Tip?</button>
                </div>
                <p id="hint-7" class="hidden mt-3 text-xs text-amber-700 bg-amber-50 p-3 rounded-lg border border-amber-100">💡 <strong>Tip:</strong> Begin met <code>totaalbedrag = ...</code>. Je mag ook <code>1.82 × liter</code> gebruiken.</p>
                <div id="feedback-7" class="hidden mt-3 text-xs p-3 rounded-lg border"></div>
            </div>

            <!-- Vraag 8 -->
            <div class="bg-white rounded-2xl p-6 custom-shadow border border-slate-200/80 transition-all duration-200" id="card-8">
                <div class="flex items-center justify-between mb-3">
                    <div class="flex items-center gap-3 flex-wrap">
                        <span class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-100 text-slate-700 font-bold text-sm" id="badge-8">8</span>
                        <span class="text-xs font-semibold text-indigo-600 bg-indigo-50 px-2 py-0.5 rounded">Vakantieuren</span>
                        <span class="eindterm" title="Eindterm uit de syllabus centraal examen" style="display:inline-block;font-size:12px;font-weight:700;color:#5E0696;background:#DDFBFF;border-radius:12px;padding:3px 10px;margin:4px 0">WI/K/4.4 · gelijkwaardige formules: een woordformule anders schrijven · kerndoel 12</span>
                    </div>
                    <span id="status-8" class="hidden text-xs font-bold px-2.5 py-1 rounded-full"></span>
                </div>
                <div class="bg-slate-50 border-l-2 border-slate-300 p-3 rounded-r-lg mb-4 text-xs text-slate-600 italic">
                    📍 Een dag heeft exact 24 uur. Om te weten hoeveel uren je weg bent geweest op een vakantie van meerdere dagen, gebruik je deze formule:
                </div>
                <div class="bg-slate-50 rounded-xl p-4 mb-4 text-center border border-slate-100">
                    <span class="math-font text-xl text-slate-900">dagen × 24 = uren</span>
                </div>
                <div class="flex flex-col md:flex-row gap-3">
                    <input type="text" id="input-8" placeholder="Schrijf de formule andersom op..." oninput="updateProgressBar()"
                        class="flex-1 px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:border-indigo-500 focus:ring-2 focus:ring-indigo-100 font-medium transition duration-150">
                    <button id="btn-check-8" onclick="checkIndividual(8)" class="bg-slate-800 hover:bg-slate-900 text-white px-6 py-3 rounded-xl font-medium text-sm transition shrink-0">Controleer & Vergrendel</button>
                    <button id="btn-tip-8" onclick="toggleHint(8)" class="text-slate-500 hover:text-slate-800 hover:bg-slate-50 px-3 py-3 rounded-xl border border-dashed border-slate-200 text-xs font-medium shrink-0">Tip?</button>
                </div>
                <p id="hint-8" class="hidden mt-3 text-xs text-amber-700 bg-amber-50 p-3 rounded-lg border border-amber-100">💡 <strong>Tip:</strong> Begin met <code>uren = ...</code>. Je mag ook <code>24 × dagen</code> gebruiken.</p>
                <div id="feedback-8" class="hidden mt-3 text-xs p-3 rounded-lg border"></div>
            </div>

            <!-- Vraag 9 -->
            <div class="bg-white rounded-2xl p-6 custom-shadow border border-slate-200/80 transition-all duration-200" id="card-9">
                <div class="flex items-center justify-between mb-3">
                    <div class="flex items-center gap-3 flex-wrap">
                        <span class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-100 text-slate-700 font-bold text-sm" id="badge-9">9</span>
                        <span class="text-xs font-semibold text-indigo-600 bg-indigo-50 px-2 py-0.5 rounded">Bijles</span>
                        <span class="eindterm" title="Eindterm uit de syllabus centraal examen" style="display:inline-block;font-size:12px;font-weight:700;color:#5E0696;background:#DDFBFF;border-radius:12px;padding:3px 10px;margin:4px 0">WI/K/4.4 · gelijkwaardige formules: een woordformule anders schrijven · kerndoel 12</span>
                    </div>
                    <span id="status-9" class="hidden text-xs font-bold px-2.5 py-1 rounded-full"></span>
                </div>
                <div class="bg-slate-50 border-l-2 border-slate-300 p-3 rounded-r-lg mb-4 text-xs text-slate-600 italic">
                    📍 Een bijlesdocent rekent een vast administratief tarief (het basisbedrag) plus € 20 per lesuur. De berekening voor de factuur is:
                </div>
                <div class="bg-slate-50 rounded-xl p-4 mb-4 text-center border border-slate-100">
                    <span class="math-font text-xl text-slate-900">basisbedrag + uren × 20 = factuur</span>
                </div>
                <div class="flex flex-col md:flex-row gap-3">
                    <input type="text" id="input-9" placeholder="Schrijf de formule andersom op..." oninput="updateProgressBar()"
                        class="flex-1 px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:border-indigo-500 focus:ring-2 focus:ring-indigo-100 font-medium transition duration-150">
                    <button id="btn-check-9" onclick="checkIndividual(9)" class="bg-slate-800 hover:bg-slate-900 text-white px-6 py-3 rounded-xl font-medium text-sm transition shrink-0">Controleer & Vergrendel</button>
                    <button id="btn-tip-9" onclick="toggleHint(9)" class="text-slate-500 hover:text-slate-800 hover:bg-slate-50 px-3 py-3 rounded-xl border border-dashed border-slate-200 text-xs font-medium shrink-0">Tip?</button>
                </div>
                <p id="hint-9" class="hidden mt-3 text-xs text-amber-700 bg-amber-50 p-3 rounded-lg border border-amber-100">💡 <strong>Tip:</strong> Begin met <code>factuur = ...</code>. Je mag ook <code>uren × 20 + basisbedrag</code> of <code>20 × uren + basisbedrag</code> schrijven.</p>
                <div id="feedback-9" class="hidden mt-3 text-xs p-3 rounded-lg border"></div>
            </div>

            <!-- Vraag 10 -->
            <div class="bg-white rounded-2xl p-6 custom-shadow border border-slate-200/80 transition-all duration-200" id="card-10">
                <div class="flex items-center justify-between mb-3">
                    <div class="flex items-center gap-3 flex-wrap">
                        <span class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-100 text-slate-700 font-bold text-sm" id="badge-10">10</span>
                        <span class="text-xs font-semibold text-indigo-600 bg-indigo-50 px-2 py-0.5 rounded">Rekenraadsel</span>
                        <span class="eindterm" title="Eindterm uit de syllabus centraal examen" style="display:inline-block;font-size:12px;font-weight:700;color:#5E0696;background:#DDFBFF;border-radius:12px;padding:3px 10px;margin:4px 0">WI/K/4.4 · gelijkwaardige formules: een woordformule anders schrijven · kerndoel 12</span>
                    </div>
                    <span id="status-10" class="hidden text-xs font-bold px-2.5 py-1 rounded-full"></span>
                </div>
                <div class="bg-slate-50 border-l-2 border-slate-300 p-3 rounded-r-lg mb-4 text-xs text-slate-600 italic">
                    📍 In een spannend rekenspelletje vermenigvuldig je een geheim getal met 3 dat daarna 4 van af wordt getrokken om de uitkomst te krijgen:
                </div>
                <div class="bg-slate-50 rounded-xl p-4 mb-4 text-center border border-slate-100">
                    <span class="math-font text-xl text-slate-900">getal × 3 - 4 = uitkomst</span>
                </div>
                <div class="flex flex-col md:flex-row gap-3">
                    <input type="text" id="input-10" placeholder="Schrijf de formule andersom op..." oninput="updateProgressBar()"
                        class="flex-1 px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:border-indigo-500 focus:ring-2 focus:ring-indigo-100 font-medium transition duration-150">
                    <button id="btn-check-10" onclick="checkIndividual(10)" class="bg-slate-800 hover:bg-slate-900 text-white px-6 py-3 rounded-xl font-medium text-sm transition shrink-0">Controleer & Vergrendel</button>
                    <button id="btn-tip-10" onclick="toggleHint(10)" class="text-slate-500 hover:text-slate-800 hover:bg-slate-50 px-3 py-3 rounded-xl border border-dashed border-slate-200 text-xs font-medium shrink-0">Tip?</button>
                </div>
                <p id="hint-10" class="hidden mt-3 text-xs text-amber-700 bg-amber-50 p-3 rounded-lg border border-amber-100">💡 <strong>Tip:</strong> Begin met <code>uitkomst = ...</code>. Je mag ook <code>3 × getal - 4</code> invullen (min omdraaien kan niet!).</p>
                <div id="feedback-10" class="hidden mt-3 text-xs p-3 rounded-lg border"></div>
            </div>

        </div>

        <!-- Submission and Score Panel -->
        <div class="mt-8 mb-16 text-center">
            <button id="btn-submit-all" onclick="checkAll()" class="bg-indigo-600 hover:bg-indigo-700 active:scale-95 text-white font-bold text-lg px-8 py-4 rounded-2xl shadow-lg hover:shadow-indigo-500/20 transition duration-150 w-full md:w-auto">
                Alles inleveren & Cijfer berekenen
            </button>

            <!-- Score display -->
            <div id="score-card" class="hidden mt-8 bg-white border border-slate-200 rounded-3xl p-6 md:p-8 custom-shadow animate-slideUp">
                <h2 class="text-xl md:text-2xl font-bold text-slate-900 mb-2">Jouw Toetsresultaat</h2>
                
                <div class="flex flex-col items-center justify-center my-6">
                    <span class="text-xs uppercase font-bold text-slate-400 tracking-widest mb-1">Eindcijfer</span>
                    <div id="grade-badge" class="w-32 h-32 rounded-full flex items-center justify-center text-4xl font-black text-white shadow-lg transition duration-300">
                        1.0
                    </div>
                </div>

                <div class="grid grid-cols-3 gap-4 max-w-md mx-auto mb-6 text-center">
                    <div class="bg-emerald-50 border border-emerald-100 p-3 rounded-xl">
                        <span class="block text-xs text-emerald-600 font-bold uppercase">Perfect</span>
                        <span id="score-perfect" class="text-lg font-extrabold text-emerald-800">0</span>
                    </div>
                    <div class="bg-amber-50 border border-amber-100 p-3 rounded-xl">
                        <span class="block text-xs text-amber-600 font-bold uppercase">Met typfout</span>
                        <span id="score-spelling" class="text-lg font-extrabold text-amber-800">0</span>
                    </div>
                    <div class="bg-rose-50 border border-rose-100 p-3 rounded-xl">
                        <span class="block text-xs text-rose-600 font-bold uppercase">Niet juist</span>
                        <span id="score-incorrect" class="text-lg font-extrabold text-rose-800">0</span>
                    </div>
                </div>

                <p id="feedback-message" class="text-slate-600 font-medium max-w-md mx-auto text-sm leading-relaxed mb-6"></p>
                
                <button onclick="resetQuiz()" class="bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-sm px-6 py-2.5 rounded-xl transition">
                    Opnieuw proberen (Reset)
                </button>
            </div>
        </div>

    </div>

    <!-- Logic Script -->
    <script>
        // Intelligent structure parser allowing both addition and multiplication commutativity!
        const targetPatterns = {
            1: [
                ["kosten", "=", "aantal", "uren", "×", "8", "+", "15"],
                ["kosten", "=", "8", "×", "aantal", "uren", "+", "15"],
                ["kosten", "=", "15", "+", "aantal", "uren", "×", "8"],
                ["kosten", "=", "15", "+", "8", "×", "aantal", "uren"]
            ],
            2: [
                ["bedrag", "=", "aantal", "personen", "×", "12.50"],
                ["bedrag", "=", "12.50", "×", "aantal", "personen"]
            ],
            3: [
                ["prijs", "=", "gewicht", "×", "4", "+", "2"],
                ["prijs", "=", "4", "×", "gewicht", "+", "2"],
                ["prijs", "=", "2", "+", "gewicht", "×", "4"],
                ["prijs", "=", "2", "+", "4", "×", "gewicht"]
            ],
            4: [
                ["minuten", "=", "tijd", "×", "60"],
                ["minuten", "=", "60", "×", "tijd"]
            ],
            5: [
                ["cm", "=", "lengte", "×", "100"],
                ["cm", "=", "100", "×", "lengte"]
            ],
            6: [
                ["ritprijs", "=", "aantal", "km", "×", "0.15", "+", "20"],
                ["ritprijs", "=", "0.15", "×", "aantal", "km", "+", "20"],
                ["ritprijs", "=", "20", "+", "aantal", "km", "×", "0.15"],
                ["ritprijs", "=", "20", "+", "0.15", "×", "aantal", "km"]
            ],
            7: [
                ["totaalbedrag", "=", "liter", "×", "1.82"],
                ["totaalbedrag", "=", "1.82", "×", "liter"]
            ],
            8: [
                ["uren", "=", "dagen", "×", "24"],
                ["uren", "=", "24", "×", "dagen"]
            ],
            9: [
                ["factuur", "=", "basisbedrag", "+", "uren", "×", "20"],
                ["factuur", "=", "basisbedrag", "+", "20", "×", "uren"],
                ["factuur", "=", "uren", "×", "20", "+", "basisbedrag"],
                ["factuur", "=", "20", "×", "uren", "+", "basisbedrag"]
            ],
            10: [
                ["uitkomst", "=", "getal", "×", "3", "-", "4"],
                ["uitkomst", "=", "3", "×", "getal", "-", "4"]
            ]
        };

        const correctOptionsHelp = {
            1: ["kosten = aantal uren × 8 + 15", "kosten = 15 + aantal uren × 8", "kosten = 8 × aantal uren + 15", "kosten = 15 + 8 × aantal uren"],
            2: ["bedrag = aantal personen × 12.50", "bedrag = 12.50 × aantal personen"],
            3: ["prijs = gewicht × 4 + 2", "prijs = 2 + gewicht × 4", "prijs = 4 × gewicht + 2", "prijs = 2 + 4 × gewicht"],
            4: ["minuten = tijd × 60", "minuten = 60 × tijd"],
            5: ["cm = lengte × 100", "cm = 100 × lengte"],
            6: ["ritprijs = aantal km × 0.15 + 20", "ritprijs = 20 + aantal km × 0.15", "ritprijs = 0.15 × aantal km + 20", "ritprijs = 20 + 0.15 × aantal km"],
            7: ["totaalbedrag = liter × 1.82", "totaalbedrag = 1.82 × liter"],
            8: ["uren = dagen × 24", "uren = 24 × dagen"],
            9: ["factuur = basisbedrag + uren × 20", "factuur = uren × 20 + basisbedrag", "factuur = basisbedrag + 20 × uren", "factuur = 20 × uren + basisbedrag"],
            10: ["uitkomst = getal × 3 - 4", "uitkomst = 3 × getal - 4"]
        };

        const locked = {}; // Stores whether a question is locked
        const userResults = {}; // Stores evaluation results per question

        // Levenshtein Distance Calculator to analyze spelling mistakes
        function getLevenshteinDistance(a, b) {
            const matrix = [];
            for (let i = 0; i <= a.length; i++) matrix[i] = [i];
            for (let j = 0; j <= b.length; j++) matrix[0][j] = j;

            for (let i = 1; i <= a.length; i++) {
                for (let j = 1; j <= b.length; j++) {
                    matrix[i][j] = Math.min(
                        matrix[i - 1][j] + 1, 
                        matrix[i][j - 1] + 1, 
                        matrix[i - 1][j - 1] + (a[i - 1] === b[j - 1] ? 0 : 1) 
                    );
                }
            }
            return matrix[a.length][b.length];
        }

        // Standardizes decimals and multiplier characters
        function cleanString(str) {
            let s = str.toLowerCase().trim();
            s = s.replace(/,/g, '.'); // Convert Dutch commas to decimal dots
            s = s.replace(/&times;/g, '×').replace(/\*/g, '×');
            
            // Replace letter 'x' with '×' when acting as operator (adjacent to numbers or standalone)
            s = s.replace(/(\d)x/g, '$1×');
            s = s.replace(/x(\d)/g, '×$1');
            s = s.replace(/\bx\b/g, '×');
            s = s.replace(/ x /g, '×');
            return s;
        }

        // Advanced Tokenizer to isolate operators, numbers and variables, with support for spaceless "aantal" inputs
        function tokenize(str) {
            let clean = cleanString(str);
            
            // If "aantal" is directly attached to another word (spacial tolerance), insert a space
            clean = clean.replace(/\baantal([a-z]+)/g, 'aantal $1');
            
            const regex = /[a-z]+|[0-9]+(?:\.[0-9]+)?|[=+\-×]/g;
            return clean.match(regex) || [];
        }

        function compareNumericTokens(user, target) {
            if (user === target) return true;
            if (!isNaN(user) && !isNaN(target)) {
                return parseFloat(user) === parseFloat(target);
            }
            return false;
        }

        // Intelligently verifies input against a single pattern
        function verifySinglePattern(userTokens, target) {
            if (userTokens.length !== target.length) {
                return { isCorrect: false, hasSpellingErrors: false, spellingErrors: [] };
            }

            let spellingErrors = [];
            let isCorrect = true;

            for (let i = 0; i < target.length; i++) {
                const targetTok = target[i];
                const userTok = userTokens[i];

                const isOperatorOrNum = /[=+\-×]/.test(targetTok) || !isNaN(targetTok);

                if (isOperatorOrNum) {
                    if (!userTok || !compareNumericTokens(userTok, targetTok)) {
                        isCorrect = false;
                        break;
                    }
                } else {
                    if (!userTok) {
                        isCorrect = false;
                        break;
                    }
                    // It is a text variable
                    const dist = getLevenshteinDistance(userTok, targetTok);
                    let maxAllowed = 0;
                    
                    if (targetTok.length >= 8) maxAllowed = 3;      
                    else if (targetTok.length >= 5) maxAllowed = 2; 
                    else if (targetTok.length >= 3) maxAllowed = 1; 
                    else maxAllowed = 0;                            

                    if (dist === 0) {
                        // Perfect match
                    } else if (dist <= maxAllowed) {
                        // Acceptable typo: flag it but count it as correct
                        spellingErrors.push({ user: userTok, target: targetTok });
                    } else {
                        isCorrect = false;
                        break;
                    }
                }
            }

            return {
                isCorrect: isCorrect,
                hasSpellingErrors: spellingErrors.length > 0,
                spellingErrors: spellingErrors
            };
        }

        // Wrapper checking against all mathematically equivalent valid formats
        function verifyAnswer(userInput, id) {
            const userTokens = tokenize(userInput);
            const patterns = targetPatterns[id];

            let bestResult = null;

            for (const pattern of patterns) {
                const result = verifySinglePattern(userTokens, pattern);
                if (result.isCorrect) {
                    // Check if this pattern matches better (e.g., has fewer spelling mistakes)
                    if (!bestResult || result.spellingErrors.length < bestResult.spellingErrors.length) {
                        bestResult = result;
                    }
                }
            }

            if (bestResult) {
                return bestResult;
            } else {
                return { isCorrect: false, hasSpellingErrors: false, spellingErrors: [] };
            }
        }

        // Keep track of answered/locked items to draw progress
        function updateProgressBar() {
            let answeredCount = 0;
            for (let i = 1; i <= 10; i++) {
                if (locked[i] || document.getElementById(`input-${i}`).value.trim() !== "") {
                    answeredCount++;
                }
            }
            const progressPercent = (answeredCount / 10) * 100;
            document.getElementById('progress-bar').style.width = `${progressPercent}%`;
            document.getElementById('progress-text').innerText = `${answeredCount} van de 10 actief of afgerond`;
        }

        function toggleHint(id) {
            const hintBox = document.getElementById(`hint-${id}`);
            hintBox.classList.toggle('hidden');
        }

        // Locks inputs to strictly enforce: "leerlingen mogen de vragen niet verbeteren"
        function lockCard(id) {
            locked[id] = true;
            document.getElementById(`input-${id}`).disabled = true;
            document.getElementById(`input-${id}`).classList.add('bg-slate-100', 'text-slate-500', 'cursor-not-allowed');
            
            // Disable buttons
            const checkBtn = document.getElementById(`btn-check-${id}`);
            if (checkBtn) {
                checkBtn.disabled = true;
                checkBtn.classList.remove('bg-slate-800', 'hover:bg-slate-900');
                checkBtn.classList.add('bg-slate-200', 'text-slate-400', 'cursor-not-allowed');
                checkBtn.innerHTML = `
                    <span class="flex items-center gap-1.5 justify-center">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
                        </svg>
                        Ingeleverd
                    </span>
                `;
            }

            const tipBtn = document.getElementById(`btn-tip-${id}`);
            if (tipBtn) {
                tipBtn.disabled = true;
                tipBtn.classList.add('opacity-40', 'cursor-not-allowed');
            }

            const badge = document.getElementById(`badge-${id}`);
            if (badge) {
                badge.classList.remove('bg-slate-100', 'text-slate-700');
                badge.classList.add('bg-indigo-600', 'text-white');
            }
        }

        // Grade calculation & card feedback updates
        function checkIndividual(id) {
            const inputField = document.getElementById(`input-${id}`);
            const statusBadge = document.getElementById(`status-${id}`);
            const card = document.getElementById(`card-${id}`);
            const feedback = document.getElementById(`feedback-${id}`);

            const val = inputField.value.trim();
            if (val === "") {
                statusBadge.innerText = "Vul eerst iets in!";
                statusBadge.className = "text-xs font-bold px-2.5 py-1 rounded-full bg-amber-100 text-amber-800 animate-pulse";
                statusBadge.classList.remove('hidden');
                return;
            }

            // Lock this card immediately so they cannot make modifications!
            lockCard(id);

            const result = verifyAnswer(val, id);
            userResults[id] = result;

            statusBadge.classList.remove('hidden', 'bg-amber-100', 'text-amber-800', 'animate-pulse');
            feedback.classList.remove('hidden', 'bg-emerald-50', 'text-emerald-800', 'border-emerald-100', 'bg-amber-50', 'text-amber-800', 'border-amber-100', 'bg-rose-50', 'text-rose-800', 'border-rose-100');

            if (result.isCorrect && !result.hasSpellingErrors) {
                // Perfect Match
                statusBadge.innerText = "Helemaal goed! ✓";
                statusBadge.className = "text-xs font-bold px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-800";
                card.classList.add('border-emerald-300', 'bg-emerald-50/10');
                feedback.innerHTML = "🎉 <strong>Perfect!</strong> Je hebt de formule foutloos omgedraaid.";
                feedback.classList.add('bg-emerald-50', 'text-emerald-800', 'border-emerald-200', 'hidden'); 
            } 
            else if (result.isCorrect && result.hasSpellingErrors) {
                // Correct, but with spelling errors (approved, we do not penalize spelling!)
                statusBadge.innerText = "Goedgekeurd! ⚠️";
                statusBadge.className = "text-xs font-bold px-2.5 py-1 rounded-full bg-amber-100 text-amber-800";
                card.classList.add('border-amber-300', 'bg-amber-50/10');
                
                let spellingAlerts = result.spellingErrors.map(err => `schreef <strong>"${err.user}"</strong> i.p.v. <strong>"${err.target}"</strong>`).join(" en ");
                feedback.innerHTML = `⚠️ <strong>Goedgekeurd!</strong> De formule klopt wiskundig, maar let op de schrijffout: je ${spellingAlerts}.`;
                feedback.classList.add('bg-amber-50', 'text-amber-800', 'border-amber-200');
                feedback.classList.remove('hidden');
            } 
            else {
                // Incorrect
                statusBadge.innerText = "Niet juist ✕";
                statusBadge.className = "text-xs font-bold px-2.5 py-1 rounded-full bg-rose-100 text-rose-800";
                card.classList.add('border-rose-300', 'bg-rose-50/10');
                
                let optionsText = correctOptionsHelp[id].map(opt => `<code class="font-bold">${opt}</code>`).join(" <span class='text-rose-400'>of</span> ");
                feedback.innerHTML = `✕ <strong>Helaas niet juist.</strong> Correcte manieren om de formule op te schrijven zijn:<br><div class="bg-rose-100/40 p-3 rounded-xl mt-2 space-y-1 text-rose-950 text-sm border border-rose-200/50">${optionsText}</div>`;
                feedback.classList.add('bg-rose-50', 'text-rose-800', 'border-rose-200');
                feedback.classList.remove('hidden');
            }

            updateProgressBar();
            
            // Check if all 10 items are locked, then automatically show the score
            let allLocked = true;
            for (let i = 1; i <= 10; i++) {
                if (!locked[i]) allLocked = false;
            }
            if (allLocked) {
                renderFinalGrade();
            }
        }

        // Submits the whole test, locks everything, and displays the grade
        function checkAll() {
            let totalAnswered = 0;
            for (let i = 1; i <= 10; i++) {
                const val = document.getElementById(`input-${i}`).value.trim();
                if (val !== "") {
                    totalAnswered++;
                }
            }

            // Ask confirmation if they haven't filled in all fields
            if (totalAnswered < 10) {
                const proceed = confirm(`Je hebt pas ${totalAnswered} van de 10 vragen ingevuld. Onbeantwoorde vragen worden direct fout gerekend en vergrendeld. Weet je zeker dat je wilt inleveren?`);
                if (!proceed) return;
            }

            for (let i = 1; i <= 10; i++) {
                checkIndividual(i);
            }

            renderFinalGrade();
        }

        // Dutch Grading system calculation
        function renderFinalGrade() {
            let perfectCount = 0;
            let spellingCount = 0;
            let incorrectCount = 0;

            for (let i = 1; i <= 10; i++) {
                const res = userResults[i];
                if (!res) {
                    incorrectCount++;
                } else if (res.isCorrect && !res.hasSpellingErrors) {
                    perfectCount++;
                } else if (res.isCorrect && res.hasSpellingErrors) {
                    spellingCount++;
                } else {
                    incorrectCount++;
                }
            }

            const totalCorrect = perfectCount + spellingCount; 
            
            // Dutch formula: Grade = 1.0 + (TotalCorrect / 10) * 9.0
            const grade = 1.0 + (totalCorrect * 0.9);
            const roundedGrade = Math.min(Math.max(grade, 1.0), 10.0).toFixed(1);

            const scoreCard = document.getElementById('score-card');
            const gradeBadge = document.getElementById('grade-badge');
            const feedbackMessage = document.getElementById('feedback-message');

            document.getElementById('score-perfect').innerText = perfectCount;
            document.getElementById('score-spelling').innerText = spellingCount;
            document.getElementById('score-incorrect').innerText = incorrectCount;

            // Apply Dutch grading color thresholds
            gradeBadge.classList.remove('bg-emerald-600', 'bg-teal-500', 'bg-rose-500');
            if (parseFloat(roundedGrade) >= 7.5) {
                gradeBadge.classList.add('bg-emerald-600');
                feedbackMessage.innerHTML = "🎉 <strong>Uitstekend gedaan!</strong> Je snapt de wiskundige regels van het formules omdraaien perfect. Ga zo door!";
            } else if (parseFloat(roundedGrade) >= 5.5) {
                gradeBadge.classList.add('bg-teal-500');
                feedbackMessage.innerHTML = "👍 <strong>Voldoende!</strong> Je hebt de regels goed begrepen. Kijk nog eens naar de rode vragen of je spelling-waarschuwingen om te zien wat je nog kunt aanscherpen.";
            } else {
                gradeBadge.classList.add('bg-rose-500');
                feedbackMessage.innerHTML = "💪 <strong>Niet opgeven!</strong> Je hebt het principe waarschijnlijk wel begrepen, maar let goed op de volgorde van de getallen of tekens. Probeer het gerust opnieuw!";
            }

            gradeBadge.innerText = roundedGrade;
            scoreCard.classList.remove('hidden');
            scoreCard.scrollIntoView({ behavior: 'smooth' });

            // Hide main submit-all button once submitted
            document.getElementById('btn-submit-all').classList.add('hidden');
        }

        // Complete reset for retry
        function resetQuiz() {
            for (let i = 1; i <= 10; i++) {
                locked[i] = false;
                delete userResults[i];

                const inputField = document.getElementById(`input-${i}`);
                inputField.disabled = false;
                inputField.value = "";
                inputField.className = "flex-1 px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:border-indigo-500 focus:ring-2 focus:ring-indigo-100 font-medium transition duration-150";

                const statusBadge = document.getElementById(`status-${i}`);
                statusBadge.classList.add('hidden');

                const card = document.getElementById(`card-${i}`);
                card.className = "bg-white rounded-2xl p-6 custom-shadow border border-slate-200/80 transition-all duration-200";

                const feedback = document.getElementById(`feedback-${i}`);
                feedback.classList.add('hidden');

                const hint = document.getElementById(`hint-${i}`);
                hint.classList.add('hidden');

                const badge = document.getElementById(`badge-${i}`);
                badge.className = "w-8 h-8 flex items-center justify-center rounded-full bg-slate-100 text-slate-700 font-bold text-sm";

                const checkBtn = document.getElementById(`btn-check-${i}`);
                checkBtn.disabled = false;
                checkBtn.className = "bg-slate-800 hover:bg-slate-900 text-white px-6 py-3 rounded-xl font-medium text-sm transition shrink-0";
                checkBtn.innerText = "Controleer & Vergrendel";

                const tipBtn = document.getElementById(`btn-tip-${i}`);
                tipBtn.disabled = false;
                tipBtn.className = "text-slate-500 hover:text-slate-800 hover:bg-slate-50 px-3 py-3 rounded-xl border border-dashed border-slate-200 text-xs font-medium shrink-0";
            }

            document.getElementById('score-card').classList.add('hidden');
            document.getElementById('btn-submit-all').classList.remove('hidden');
            updateProgressBar();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }
    </script>
</body>
</html>
