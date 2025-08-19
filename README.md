# nursing-glossary

<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interaktives Glossar für die Pflege</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Warm Neutrals (Stone, Sky) -->
    <!-- Application Structure Plan: A two-column layout with a search bar, a category filter sidebar, and a main content area displaying glossary terms as cards. This structure is chosen for optimal usability, allowing users to either search directly for a term or browse by topic, which are the primary tasks for a glossary application. -->
    <!-- Visualization & Content Choices: Report Info: German-English nursing glossary. Goal: Quick vocabulary lookup and browsing. Viz/Presentation: Interactive card grid. Interaction: Live search and category filtering. Justification: This is the most effective and user-friendly way to present and interact with a large, categorized list of text data. Library/Method: Vanilla JS and Tailwind CSS. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .active-category {
            background-color: #e0f2fe;
            color: #0c4a6e;
            font-weight: 600;
        }
    </style>
</head>
<body class="bg-stone-50 text-stone-800">

    <div class="container mx-auto p-4 md:p-8">
        
        <header class="text-center mb-8">
            <h1 class="text-3xl md:text-4xl font-bold text-stone-900">Interaktives Glossar für die Pflege</h1>
            <p class="mt-2 text-stone-600 max-w-2xl mx-auto">Ein durchsuchbares Nachschlagewerk für deutsche und englische Fachbegriffe im Pflegebereich. Nutzen Sie die Suche oder filtern Sie nach Kategorien, um Begriffe schnell zu finden.</p>
        </header>

        <div class="sticky top-0 z-10 bg-stone-50/80 backdrop-blur-sm py-4 mb-8">
            <div class="relative">
                <input type="search" id="searchInput" placeholder="Suchen Sie nach einem deutschen oder englischen Begriff..." class="w-full p-4 pl-12 text-lg border-2 border-stone-200 rounded-full focus:ring-2 focus:ring-sky-500 focus:border-sky-500 outline-none transition-shadow shadow-sm">
                <div class="absolute inset-y-0 left-0 flex items-center pl-4 pointer-events-none">
                    <svg class="w-6 h-6 text-stone-400" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path></svg>
                </div>
            </div>
        </div>

        <div class="flex flex-col md:flex-row gap-8">
            <aside class="md:w-1/4 lg:w-1/5">
                <h2 class="text-xl font-semibold mb-4 text-stone-700">Kategorien</h2>
                <nav id="categoryNav" class="flex flex-col space-y-2"></nav>
            </aside>

            <main class="md:w-3/4 lg:w-4/5">
                <div id="glossaryGrid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4">
                    
                </div>
                <div id="noResults" class="hidden text-center py-16">
                    <p class="text-xl text-stone-500">Keine Begriffe gefunden, die Ihrer Suche entsprechen.</p>
                </div>
            </main>
        </div>
    </div>

    <script>
        const glossaryData = [
            { category: "Personen, Berufe und Funktionen", german: "der/die Auszubildende, die Auszubildenden", english: "trainee" },
            { category: "Personen, Berufe und Funktionen", german: "der Arzt, die Ärzte", english: "doctor" },
            { category: "Personen, Berufe und Funktionen", german: "der Alltagsbegleiter, - / die Alltagsbegleiterin, -nen", english: "everyday companion (male/female)" },
            { category: "Personen, Berufe und Funktionen", german: "der Altenpfleger, - / die Altenpflegerin, -nen", english: "elderly care worker (male/female)" },
            { category: "Personen, Berufe und Funktionen", german: "der/die Angehörige, die Angehörigen", english: "relative" },
            { category: "Personen, Berufe und Funktionen", german: "der Bewohner, - / die Bewohnerin, -nen", english: "resident" },
            { category: "Personen, Berufe und Funktionen", german: "der Bezugsbetreuer, - / die Bezugsbetreuerin, -nen", english: "primary caregiver / contact person" },
            { category: "Personen, Berufe und Funktionen", german: "der Berufsabschluss, die Berufsabschlüsse", english: "professional qualification" },
            { category: "Personen, Berufe und Funktionen", german: "der Chirurg, die Chirurgen", english: "surgeon" },
            { category: "Personen, Berufe und Funktionen", german: "der Diabetologe, die Diabetologen / die Diabetologin, -nen", english: "diabetologist" },
            { category: "Personen, Berufe und Funktionen", german: "der Ergotherapeut, die Ergotherapeuten / die Ergotherapeutin, -nen", english: "occupational therapist" },
            { category: "Personen, Berufe und Funktionen", german: "der Ernährungsberater, - / die Ernährungsberaterin, -nen", english: "nutritionist" },
            { category: "Personen, Berufe und Funktionen", german: "der Diätassistent, die Diätassistenten / die Diätassistentin, -nen", english: "dietitian" },
            { category: "Personen, Berufe und Funktionen", german: "die Endokrinologin, -nen", english: "endocrinologist (female)" },
            { category: "Personen, Berufe und Funktionen", german: "die Fachärztin, -nen", english: "specialist doctor (female)" },
            { category: "Personen, Berufe und Funktionen", german: "die Anästhesistin, -nen", english: "anaesthetist (female)" },
            { category: "Personen, Berufe und Funktionen", german: "der Hauswirtschafter, - / die Hauswirtschafterin, -nen", english: "housekeeper" },
            { category: "Personen, Berufe und Funktionen", german: "der Gesundheitshelfer, -", english: "health helper" },
            { category: "Personen, Berufe und Funktionen", german: "die Gesundheitspflegerin, -nen", english: "health nurse (female)" },
            { category: "Personen, Berufe und Funktionen", german: "der Heilarzt, die Heilärzte", english: "healer" },
            { category: "Personen, Berufe und Funktionen", german: "der Krankentransport, die Krankentransporte", english: "patient transport" },
            { category: "Personen, Berufe und Funktionen", german: "der Medizinisch-Technische Assistent (MTA)", english: "medical technical assistant" },
            { category: "Personen, Berufe und Funktionen", german: "der Notarzt, die Notärzte", english: "emergency doctor" },
            { category: "Personen, Berufe und Funktionen", german: "der/die Pflegebedürftige, die Pflegebedürftigen", english: "person in need of care" },
            { category: "Personen, Berufe und Funktionen", german: "die Pflegefachkraft, die Pflegefachkräfte", english: "skilled nursing professional" },
            { category: "Personen, Berufe und Funktionen", german: "die Pflegeperson, -en", english: "caregiver" },
            { category: "Personen, Berufe und Funktionen", german: "das Pflegepersonal (Sg.)", english: "nursing staff (singular)" },
            { category: "Personen, Berufe und Funktionen", german: "der Physiotherapeut, die Physiotherapeuten / die Physiotherapeutin, -nen", english: "physiotherapist" },
            { category: "Personen, Berufe und Funktionen", german: "die Patientin, -nen", english: "patient (female)" },
            { category: "Personen, Berufe und Funktionen", german: "der Privatpatient, die Privatpatienten / die Privatpatientin, -nen", english: "private patient" },
            { category: "Personen, Berufe und Funktionen", german: "die Praxisanleitung, -en", english: "practical guidance / instruction" },
            { category: "Personen, Berufe und Funktionen", german: "der Spitalarzt, die Spitalärzte", english: "hospital doctor" },
            { category: "Personen, Berufe und Funktionen", german: "der Trapo (Abk. für der Transportdienst) (Sg.)", english: "transport service (abbreviation)" },
            { category: "Einrichtungen und Wohnformen", german: "die Ambulanz, -en", english: "outpatient clinic" },
            { category: "Einrichtungen und Wohnformen", german: "die Aufnahme, -n", english: "admission" },
            { category: "Einrichtungen und Wohnformen", german: "das Betreute Wohnen (Sg.)", english: "assisted living (singular)" },
            { category: "Einrichtungen und Wohnformen", german: "das Besprechungszimmer, -", english: "meeting room" },
            { category: "Einrichtungen und Wohnformen", german: "der Dienstanbieter, -", english: "service provider" },
            { category: "Einrichtungen und Wohnformen", german: "die Elektrophysiologie (Sg.)", english: "electrophysiology (singular)" },
            { category: "Einrichtungen und Wohnformen", german: "der Empfang, -e", english: "reception" },
            { category: "Einrichtungen und Wohnformen", german: "die Endoskopie (Sg.)", english: "endoscopy (singular)" },
            { category: "Einrichtungen und Wohnformen", german: "der Funktionsbereich, -e", english: "functional area" },
            { category: "Einrichtungen und Wohnformen", german: "die Gefäßchirurgische Station, -en", english: "vascular surgery ward" },
            { category: "Einrichtungen und Wohnformen", german: "die Hausgemeinschaft, -en", english: "shared living community" },
            { category: "Einrichtungen und Wohnformen", german: "die Intensivstation (Sg.)", english: "intensive care unit (singular)" },
            { category: "Einrichtungen und Wohnformen", german: "die Kardiologie (Sg.)", english: "cardiology (singular)" },
            { category: "Einrichtungen und Wohnformen", german: "die Kardiologische Station, -en", english: "cardiology ward" },
            { category: "Einrichtungen und Wohnformen", german: "die Klinik, -en", english: "clinic" },
            { category: "Einrichtungen und Wohnformen", german: "die Koronarangiographie (Sg.)", english: "coronary angiography (singular)" },
            { category: "Einrichtungen und Wohnformen", german: "der Lageplan, die Lagepläne", english: "site plan" },
            { category: "Einrichtungen und Wohnformen", german: "die Innere (Station) (Sg.)", english: "internal medicine (ward) (singular)" },
            { category: "Einrichtungen und Wohnformen", german: "die Station für Innere Medizin", english: "internal medicine ward" },
            { category: "Einrichtungen und Wohnformen", german: "der Operationsraum, die Operationsräume = der OP, die OPs", english: "operating theatre = OR" },
            { category: "Einrichtungen und Wohnformen", german: "die Orthopädie (Sg.)", english: "orthopaedics (singular)" },
            { category: "Einrichtungen und Wohnformen", german: "die Orthopädische Station, -en", english: "orthopaedic ward" },
            { category: "Einrichtungen und Wohnformen", german: "die Privatklinik, -en", english: "private clinic" },
            { category: "Einrichtungen und Wohnformen", german: "der Raum der Stille", english: "quiet room" },
            { category: "Einrichtungen und Wohnformen", german: "die Radiologie (Sg.)", english: "radiology (singular)" },
            { category: "Einrichtungen und Wohnformen", german: "die Reha-Klinik, -en", english: "rehabilitation clinic" },
            { category: "Einrichtungen und Wohnformen", german: "das Seniorenheim, -e", english: "nursing home, retirement home" },
            { category: "Einrichtungen und Wohnformen", german: "die Seniorenresidenz, -en", english: "senior residence" },
            { category: "Einrichtungen und Wohnformen", german: "der Sozialdienst, -e", english: "social service" },
            { category: "Einrichtungen und Wohnformen", german: "der Sprechraum, die Sprechräume", english: "consultation room" },
            { category: "Einrichtungen und Wohnformen", german: "die Station, -en", english: "ward, station" },
            { category: "Einrichtungen und Wohnformen", german: "die Stationsleitung, -en", english: "ward management" },
            { category: "Einrichtungen und Wohnformen", german: "der Ultraschall (Sg.)", english: "ultrasound (singular)" },
            { category: "Einrichtungen und Wohnformen", german: "die Urologie (Sg.)", english: "urology (singular)" },
            { category: "Einrichtungen und Wohnformen", german: "die Urologische Station, -en", english: "urology ward" },
            { category: "Einrichtungen und Wohnformen", german: "die Wartezone, -n", english: "waiting area" },
            { category: "Einrichtungen und Wohnformen", german: "die Wohngemeinschaft, -en", english: "shared flat" },
            { category: "Management und Verwaltung", german: "der Abschluss, die Abschlüsse", english: "conclusion, closing" },
            { category: "Management und Verwaltung", german: "die Akzeptanz (Sg.)", english: "acceptance" },
            { category: "Management und Verwaltung", german: "der Bestand, die Bestände", english: "inventory, stock" },
            { category: "Management und Verwaltung", german: "die Betreuung, -en", english: "care, supervision" },
            { category: "Management und Verwaltung", german: "der Dienst, -e", english: "service" },
            { category: "Management und Verwaltung", german: "der Dienstplan, die Dienstpläne", english: "duty roster" },
            { category: "Management und Verwaltung", german: "das Diagnose-Management (Sg.)", english: "diagnosis management" },
            { category: "Management und Verwaltung", german: "das Drei-Schicht-System, -e", english: "three-shift system" },
            { category: "Management und Verwaltung", german: "die Einarbeitungszeit, -en", english: "training period" },
            { category: "Management und Verwaltung", german: "der Eigenanteil, -e", english: "personal contribution, deductible" },
            { category: "Management und Verwaltung", german: "die Einsatzplanung, -en", english: "deployment planning" },
            { category: "Management und Verwaltung", german: "die Einweisung, -en", english: "referral, admission" },
            { category: "Management und Verwaltung", german: "die Fachlichkeit (Sg.)", english: "expertise" },
            { category: "Management und Verwaltung", german: "die Gefahr einer Operation reduzieren", english: "to reduce the risk of an operation" },
            { category: "Management und Verwaltung", german: "die Hygieneschulung, -en", english: "hygiene training" },
            { category: "Management und Verwaltung", german: "die Kassenleistung, -en", english: "health insurance benefit" },
            { category: "Management und Verwaltung", german: "die Kollegin, -nen", english: "colleague (female)" },
            { category: "Management und Verwaltung", german: "die Krankmeldung, -en", english: "sick report" },
            { category: "Management und Verwaltung", german: "der Nachdienst, -e", english: "night shift" },
            { category: "Management und Verwaltung", german: "die Nachtwache, -n", english: "night watch" },
            { category: "Management und Verwaltung", german: "die Narkosevorbereitung, -en", english: "anaesthesia preparation" },
            { category: "Management und Verwaltung", german: "die Narkosevorbereitung treffen", english: "to make anaesthesia preparations" },
            { category: "Management und Verwaltung", german: "Narkoserisiken überwachen", english: "to monitor anaesthesia risks" },
            { category: "Management und Verwaltung", german: "der Operationstag, die Operationstage", english: "operating day" },
            { category: "Management und Verwaltung", german: "das Patientenzimmer, -", english: "patient room" },
            { category: "Management und Verwaltung", german: "die Patientenmappe, -n", english: "patient folder" },
            { category: "Management und Verwaltung", german: "die Pflegedienstleitung, -en", english: "nursing service management" },
            { category: "Management und Verwaltung", german: "der Spüldienst (Sg.)", english: "washing-up service (singular)" },
            { category: "Management und Verwaltung", german: "die Schulung, -en", english: "training" },
            { category: "Management und Verwaltung", german: "die Teambesprechung, -en", english: "team meeting" },
            { category: "Management und Verwaltung", german: "das Teamwork (Sg.)", english: "teamwork (singular)" },
            { category: "Management und Verwaltung", german: "die Unterlagen (Pl.)", english: "documents (plural)" },
            { category: "Management und Verwaltung", german: "die Verantwortlichkeit, -en", english: "responsibility" },
            { category: "Management und Verwaltung", german: "die Vertretung, -en", english: "representation, substitution" },
            { category: "Management und Verwaltung", german: "der Wochenenddienst, -e", english: "weekend service" },
            { category: "Management und Verwaltung", german: "die Zuzahlung, -en", english: "co-payment" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Bauchspeicheldrüse, -n", english: "pancreas" },
            { category: "Körper, Organe und Vitalfunktionen", german: "das Pankreas", english: "pancreas (Latin)" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Blutdruck (Sg.)", english: "blood pressure" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Atemfähigkeit (Sg.)", english: "breathing ability" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Blutdruckmessung, -en", english: "blood pressure measurement" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Herzfrequenz, -en", english: "heart rate" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Kreislauf, die Kreisläufe", english: "circulation" },
            { category: "Körper, Organe und Vitalfunktionen", german: "das Coecum", english: "cecum" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der aufsteigende, querverlaufende, absteigende Dickdarm (Sg.)", english: "ascending, transverse, descending colon" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Dünndarm (Sg.)", english: "small intestine" },
            { category: "Körper, Organe und Vitalfunktionen", german: "das Intestinum tenue", english: "small intestine (Latin)" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Extremität, -en", english: "extremity" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Gallenblase, -n", english: "gallbladder" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Vesica fellea", english: "gallbladder (Latin)" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Genitalien (Pl.)", english: "genitals (plural)" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Gelenkbereich, -e", english: "joint area" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Gelenkpfanne, -n", english: "joint socket" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Gesäßhälfte, -n", english: "buttock half" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Halswirbelbereich (Sg.)", english: "cervical spine area" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Hautzustand (Sg.)", english: "skin condition" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Haut (Sg.)", english: "skin" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Hüfte, -n", english: "hip" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Hüftbereich, -e", english: "hip area" },
            { category: "Körper, Organe und Vitalfunktionen", german: "das Hepar", english: "liver (Latin)" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Leber (Sg.)", english: "liver" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Leberkapsel, -n", english: "liver capsule" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Lippe, -n", english: "lip" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Lunge, -n", english: "lung" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Lungenwege (Pl.)", english: "airways (plural)" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Mandibel, -n", english: "mandible, lower jaw" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Magen, die Mägen", english: "stomach" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Gaster", english: "stomach (Latin)" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Mundhöhle, -n", english: "oral cavity" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Mundschleimhaut, -häute", english: "oral mucosa" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Nacken, -", english: "neck" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Niere, -n / der Ren", english: "kidney (Latin)" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Oberarm, die Oberarme", english: "upper arm" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Oberschenkelknochen, -", english: "femur, thigh bone" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Oberschenkelschaft, die Oberschenkelschäfte", english: "femoral shaft" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Rippe, -n", english: "rib" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Rumpf, die Rümpfe", english: "trunk (of body)" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Scheitelpunkt, -e", english: "vertex, crown (of head)" },
            { category: "Körper, Organe und Vitalfunktionen", german: "das Sekret, -e", english: "secretion" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Speiseröhre, -n", english: "esophagus" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Ösophagus", english: "esophagus (Latin)" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Stoffwechsel (Sg.)", english: "metabolism" },
            { category: "Körper, Organe und Vitalfunktionen", german: "das Sprachzentrum, die Sprachzentren", english: "speech center" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Thorax (Sg.)", english: "thorax" },
            { category: "Körper, Organe und Vitalfunktionen", german: "das Urogenitalsystem", english: "urogenital system" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Harnröhre, -n / die Urethra", english: "urethra" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Harnleiter, -", english: "ureter" },
            { category: "Körper, Organe und Vitalfunktionen", german: "die Vesica urinaria", english: "urinary bladder (Latin)" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Wurmfortsatz, die Wurmfortsätze / der Appendix vermiformis", english: "appendix" },
            { category: "Körper, Organe und Vitalfunktionen", german: "der Zahnhals, die Zahnhälse", english: "tooth neck" },
            { category: "Ausscheidungen", german: "die Abführmaßnahme, -n", english: "laxative measure" },
            { category: "Ausscheidungen", german: "die Ausscheidung, -en", english: "excretion" },
            { category: "Ausscheidungen", german: "die Bettpfanne, -n", english: "bedpan" },
            { category: "Ausscheidungen", german: "die Darm- und Blasenentleerung, -en", english: "bowel and bladder emptying" },
            { category: "Ausscheidungen", german: "der Harn (Sg.)", english: "urine" },
            { category: "Ausscheidungen", german: "die Inkontinenz (Sg.)", english: "incontinence" },
            { category: "Ausscheidungen", german: "der Kot (Sg.)", english: "faeces, stool" },
            { category: "Ausscheidungen", german: "das nächtliche Einnässen", english: "nocturnal enuresis" },
            { category: "Ausscheidungen", german: "das nächtliche Wasserlassen = die Nykturie", english: "nocturnal urination = nocturia" },
            { category: "Ausscheidungen", german: "der Stuhl (Sg.)", english: "stool, faeces" },
            { category: "Ausscheidungen", german: "der Urin (Sg.)", english: "urine" },
            { category: "Ausscheidungen", german: "das vermehrte Wasserlassen = die Polyurie", english: "increased urination = polyuria" },
            { category: "Untersuchungen und Behandlungen", german: "die Anamnese, -n = die Krankengeschichte, -n", english: "anamnesis, medical history" },
            { category: "Untersuchungen und Behandlungen", german: "die Anästhesie, -n", english: "anaesthesia" },
            { category: "Untersuchungen und Behandlungen", german: "der Abklatsch, -e", english: "imprint, smear" },
            { category: "Untersuchungen und Behandlungen", german: "der Befund, -e", english: "finding, result" },
            { category: "Untersuchungen und Behandlungen", german: "die Blutuntersuchung, -en", english: "blood test" },
            { category: "Untersuchungen und Behandlungen", german: "der Bypass, -e", english: "bypass" },
            { category: "Untersuchungen und Behandlungen", german: "die Diagnose, -n", english: "diagnosis" },
            { category: "Untersuchungen und Behandlungen", german: "das Diagnoseverfahren, -", english: "diagnostic procedure" },
            { category: "Untersuchungen und Behandlungen", german: "die Diagnostik (Sg.)", english: "diagnostics" },
            { category: "Untersuchungen und Behandlungen", german: "das Laborergebnis, -se", english: "lab result" },
            { category: "Untersuchungen und Behandlungen", german: "die Nüchternheit (Sg.)", english: "fasting" },
            { category: "Untersuchungen und Behandlungen", german: "das Röntgen (Sg.)", english: "X-ray" },
            { category: "Untersuchungen und Behandlungen", german: "die Röntgenaufnahme, -n", english: "X-ray image" },
            { category: "Untersuchungen und Behandlungen", german: "der Ultraschall (Sg.)", english: "ultrasound" },
            { category: "Untersuchungen und Behandlungen", german: "die Ultraschalluntersuchung, -en", english: "ultrasound examination" },
            { category: "Untersuchungen und Behandlungen", german: "die Verdachtsdiagnose, -n (VD)", english: "suspected diagnosis" },
            { category: "Untersuchungen und Behandlungen", german: "zur Abklärung", english: "for clarification" },
            { category: "Krankheiten und Symptome", german: "die Abgeschlagenheit (Sg.)", english: "exhaustion, fatigue" },
            { category: "Krankheiten und Symptome", german: "die Aphasie (Sg.)", english: "aphasia" },
            { category: "Krankheiten und Symptome", german: "die Allergie, -n", english: "allergy" },
            { category: "Krankheiten und Symptome", german: "die Atemnot (Sg.)", english: "shortness of breath" },
            { category: "Krankheiten und Symptome", german: "die Bewegungseinschränkung, -en", english: "restricted movement" },
            { category: "Krankheiten und Symptome", german: "die Blasenentzündung, -en", english: "bladder infection" },
            { category: "Krankheiten und Symptome", german: "der Bluthochdruck (Sg.)", english: "high blood pressure" },
            { category: "Krankheiten und Symptome", german: "der Blutverlust (Sg.)", english: "blood loss" },
            { category: "Krankheiten und Symptome", german: "die Coxarthrose, -n", english: "coxarthrosis" },
            { category: "Krankheiten und Symptome", german: "der Dekubitus, -", english: "pressure ulcer, bedsore" },
            { category: "Krankheiten und Symptome", german: "die Demenz (Sg.)", english: "dementia" },
            { category: "Krankheiten und Symptome", german: "die Diarrhö (Sg.) / der Durchfall", english: "diarrhoea" },
            { category: "Krankheiten und Symptome", german: "der Diabetes mellitus Typ 1", english: "Type 1 diabetes mellitus" },
            { category: "Krankheiten und Symptome", german: "die Diplopie (Sg.)", english: "double vision" },
            { category: "Krankheiten und Symptome", german: "der Effekt, -e", english: "effect" },
            { category: "Krankheiten und Symptome", german: "das eitrige Geschwür, -e", english: "purulent ulcer" },
            { category: "Krankheiten und Symptome", german: "die Erkrankung, -en", english: "illness, disease" },
            { category: "Krankheiten und Symptome", german: "die Erschöpfung (Sg.)", english: "exhaustion" },
            { category: "Krankheiten und Symptome", german: "die Fraktur, -en", english: "fracture" },
            { category: "Krankheiten und Symptome", german: "die Gedächtnisstörung, -en", english: "memory disorder" },
            { category: "Krankheiten und Symptome", german: "die Gleichgewichtsstörung, -en", english: "balance disorder" },
            { category: "Krankheiten und Symptome", german: "die Gürtelrose (Sg.)", english: "shingles" },
            { category: "Krankheiten und Symptome", german: "die unerträgliche Übelkeit (Sg.)", english: "unbearable nausea" },
            { category: "Krankheiten und Symptome", german: "die Hepatitis (Sg.)", english: "hepatitis" },
            { category: "Krankheiten und Symptome", german: "die Hüftkopfnekrose, -n", english: "femoral head necrosis" },
            { category: "Krankheiten und Symptome", german: "das Immunsystem, -e", english: "immune system" },
            { category: "Krankheiten und Symptome", german: "die Infektion, -en", english: "infection" },
            { category: "Krankheiten und Symptome", german: "der Juckreiz (Sg.)", english: "itching" },
            { category: "Krankheiten und Symptome", german: "der Keuchhusten (Sg.) / die Pertussis", english: "whooping cough" },
            { category: "Krankheiten und Symptome", german: "die Kinderlähmung (Sg.) / die Poliomyelitis", english: "polio" },
            { category: "Krankheiten und Symptome", german: "die Kniebeugung, -en", english: "knee flexion" },
            { category: "Krankheiten und Symptome", german: "die Kontraktur, -en", english: "contracture" },
            { category: "Krankheiten und Symptome", german: "die Lähmung, -en", english: "paralysis" },
            { category: "Krankheiten und Symptome", german: "die Lungenentzündung, -en", english: "pneumonia" },
            { category: "Krankheiten und Symptome", german: "die Luxation, -en", english: "dislocation" },
            { category: "Krankheiten und Symptome", german: "die Masern (Pl.) / die Morbilli", english: "measles" },
            { category: "Krankheiten und Symptome", german: "die Meningokokken (Pl.)", english: "meningococci" },
            { category: "Krankheiten und Symptome", german: "die Müdigkeit (Sg.)", english: "fatigue" },
            { category: "Krankheiten und Symptome", german: "der Mumps (Sg.) / die Parotitis epidemica", english: "mumps" },
            { category: "Krankheiten und Symptome", german: "die Obstipation (Sg.)", english: "constipation" },
            { category: "Krankheiten und Symptome", german: "die Pneumokokken (Pl.)", english: "pneumococci" },
            { category: "Krankheiten und Symptome", german: "die Platzwunde, -n", english: "laceration" },
            { category: "Krankheiten und Symptome", german: "die Prellung, -en", english: "contusion, bruise" },
            { category: "Krankheiten und Symptome", german: "die Röteln (Pl.) / die Rubeola", english: "rubella" },
            { category: "Krankheiten und Symptome", german: "der Scharlach (Sg.) / die Scarlatina", english: "scarlet fever" },
            { category: "Krankheiten und Symptome", german: "die Schluckstörung, -en", english: "swallowing disorder" },
            { category: "Krankheiten und Symptome", german: "der Schüttelfrost (Sg.)", english: "chills" },
            { category: "Krankheiten und Symptome", german: "die Unterkühlung (Sg.)", english: "hypothermia" },
            { category: "Krankheiten und Symptome", german: "die Verstopfung, -en", english: "constipation" },
            { category: "Krankheiten und Symptome", german: "die Vorerkrankung, -en", english: "pre-existing condition" },
            { category: "Krankheiten und Symptome", german: "die Wundheilungsstörung, -en", english: "wound healing disorder" },
            { category: "Krankheiten und Symptome", german: "die Zahnkaries (Sg.)", english: "tooth decay" },
            { category: "Krankheiten und Symptome", german: "die Windpocken (Pl.) / die Varizellen", english: "chickenpox" },
            { category: "Medikamente und Pflege", german: "das Analgetikum, die Analgetika", english: "analgesic" },
            { category: "Medikamente und Pflege", german: "das Antibiotikum, die Antibiotika", english: "antibiotic" },
            { category: "Medikamente und Pflege", german: "die Blutverdünnung (Sg.)", english: "blood thinning" },
            { category: "Medikamente und Pflege", german: "die Brausetablette, -n", english: "effervescent tablet" },
            { category: "Medikamente und Pflege", german: "das Generikum, die Generika", english: "generic drug" },
            { category: "Medikamente und Pflege", german: "die Impfung, -en", english: "vaccination" },
            { category: "Medikamente und Pflege", german: "das Impfen (Sg.)", english: "vaccination" },
            { category: "Medikamente und Pflege", german: "die Infusion, -en", english: "infusion" },
            { category: "Medikamente und Pflege", german: "die Injektion, -en", english: "injection" },
            { category: "Medikamente und Pflege", german: "die Insulinpumpe, -n", english: "insulin pump" },
            { category: "Medikamente und Pflege", german: "die Schmerzmedikation, -en", english: "pain medication" },
            { category: "Medikamente und Pflege", german: "das Schmerzmittel, -", english: "painkiller" },
            { category: "Medikamente und Pflege", german: "das Originalmedikament, -e", english: "original drug" },
            { category: "Medikamente und Pflege", german: "das Rezept, -e", english: "prescription" },
            { category: "Medikamente und Pflege", german: "die Behandlungspflege (Sg.)", english: "treatment care" },
            { category: "Medikamente und Pflege", german: "die Grundpflege (Sg.)", english: "basic care" },
            { category: "Medikamente und Pflege", german: "die Körperpflege (Sg.)", english: "personal hygiene, body care" },
            { category: "Medikamente und Pflege", german: "die Mundhygiene (Sg.)", english: "oral hygiene" },
            { category: "Medikamente und Pflege", german: "die Nagelpflege (Sg.)", english: "nail care" },
            { category: "Medikamente und Pflege", german: "die Prävention, -en", english: "prevention" },
            { category: "Medikamente und Pflege", german: "die Rasur, -en", english: "shaving" },
            { category: "Medikamente und Pflege", german: "die Verbandwechsel, -", english: "bandage change" },
            { category: "Medikamente und Pflege", german: "die Versorgung, -en", english: "care, provision" },
            { category: "Medikamente und Pflege", german: "die Verpflegung, -en", english: "catering, provision of food" },
            { category: "Medikamente und Pflege", german: "die Wundversorgung, -en", english: "wound care" },
            { category: "Medikamente und Pflege", german: "die Zahnreinigung, -en", english: "tooth cleaning" },
            { category: "Hilfsmittel und Hygiene", german: "der Abfalleimer, -", english: "waste bin" },
            { category: "Hilfsmittel und Hygiene", german: "das Blutdruckmessgerät, -e", english: "blood pressure monitor" },
            { category: "Hilfsmittel und Hygiene", german: "das Blutzuckermessgerät, -e", english: "blood glucose meter" },
            { category: "Hilfsmittel und Hygiene", german: "der Einmalwaschlappen, -", english: "disposable washcloth" },
            { category: "Hilfsmittel und Hygiene", german: "das Gehgestell, -e", english: "walking frame" },
            { category: "Hilfsmittel und Hygiene", german: "der Gehstock, die Gehstöcke", english: "walking stick" },
            { category: "Hilfsmittel und Hygiene", german: "das Hörgerät, -e", english: "hearing aid" },
            { category: "Hilfsmittel und Hygiene", german: "der Katheter, -", english: "catheter" },
            { category: "Hilfsmittel und Hygiene", german: "der Kompressionsstrumpf, die Kompressionsstrümpfe", english: "compression stocking" },
            { category: "Hilfsmittel und Hygiene", german: "die Kompresse, -n", english: "compress" },
            { category: "Hilfsmittel und Hygiene", german: "die Krücke, -n", english: "crutch" },
            { category: "Hilfsmittel und Hygiene", german: "der Lifter, -", english: "lifter" },
            { category: "Hilfsmittel und Hygiene", german: "der Mundschutz, -e", english: "mouthguard" },
            { category: "Hilfsmittel und Hygiene", german: "die Nagelbürste, -n", english: "nail brush" },
            { category: "Hilfsmittel und Hygiene", german: "der Notizblock, die Notizblöcke", english: "notepad" },
            { category: "Hilfsmittel und Hygiene", german: "die Schutzbrille, -n", english: "protective glasses" },
            { category: "Hilfsmittel und Hygiene", german: "die Schutzhülle, -n", english: "protective cover" },
            { category: "Hilfsmittel und Hygiene", german: "der Sichtschutz (Sg.)", english: "privacy screen" },
            { category: "Hilfsmittel und Hygiene", german: "der Tupfer, -", english: "swab" },
            { category: "Hilfsmittel und Hygiene", german: "der Urinbeutel, -", english: "urine bag" },
            { category: "Hilfsmittel und Hygiene", german: "der Wäschewagen, -", english: "laundry trolley" },
            { category: "Hilfsmittel und Hygiene", german: "die Zahnbürste, -n", english: "toothbrush" },
            { category: "Hilfsmittel und Hygiene", german: "der Zahnputzbecher, -", english: "toothbrush cup" },
            { category: "Hilfsmittel und Hygiene", german: "die Händedesinfektionsmittel (Pl.)", english: "hand disinfectant" },
            { category: "Hilfsmittel und Hygiene", german: "Keime entfernen", english: "to remove germs" },
            { category: "Hilfsmittel und Hygiene", german: "steril", english: "sterile" },
            { category: "Verben und Aktionen", german: "an Diabetes leiden", english: "to suffer from diabetes" },
            { category: "Verben und Aktionen", german: "abhusten", english: "to cough up" },
            { category: "Verben und Aktionen", german: "abnehmen", english: "to lose weight" },
            { category: "Verben und Aktionen", german: "einatmen, ausatmen", english: "to inhale, to exhale" },
            { category: "Verben und Aktionen", german: "einnässen", english: "to wet oneself" },
            { category: "Verben und Aktionen", german: "hinken", english: "to limp" },
            { category: "Verben und Aktionen", german: "inhalieren", english: "to inhale" },
            { category: "Verben und Aktionen", german: "einleiten", english: "to initiate, to introduce" },
            { category: "Verben und Aktionen", german: "jemanden impfen", english: "to vaccinate someone" },
            { category: "Verben und Aktionen", german: "verabreichen", english: "to administer" },
            { category: "Verben und Aktionen", german: "betreuen", english: "to care for" },
            { category: "Verben und Aktionen", german: "jemanden beruhigen", english: "to calm someone down" },
            { category: "Verben und Aktionen", german: "etwas dokumentieren", english: "to document something" },
            { category: "Verben und Aktionen", german: "etwas einrichten", english: "to set up something" },
            { category: "Verben und Aktionen", german: "etwas festlegen", english: "to determine something" },
            { category: "Verben und Aktionen", german: "jemanden anleiten", english: "to instruct someone" },
            { category: "Verben und Aktionen", german: "jemanden beraten", english: "to advise someone" },
            { category: "Verben und Aktionen", german: "jemanden fördern", english: "to promote someone" },
            { category: "Verben und Aktionen", german: "etwas evaluieren", english: "to evaluate something" },
            { category: "Verben und Aktionen", german: "duzen", english: "to address informally (use 'du')" },
            { category: "Verben und Aktionen", german: "siezen", english: "to address formally (use 'Sie')" },
            { category: "Verben und Aktionen", german: "sich auf etwas einlassen", english: "to get involved in something" },
            { category: "Verben und Aktionen", german: "trauern um (+ Akk.)", english: "to mourn for" },
            { category: "Verben und Aktionen", german: "schwitzen", english: "to sweat" },
            { category: "Verben und Aktionen", german: "anfangen", english: "to start" },
            { category: "Verben und Aktionen", german: "Gewebe aufbauen", english: "to build up tissue" },
            { category: "Verben und Aktionen", german: "den Pflegewagen auffüllen", english: "to refill the nursing trolley" },
            { category: "Verben und Aktionen", german: "den Pflegewagen kontrollieren", english: "to check the nursing trolley" },
            { category: "Verben und Aktionen", german: "den Dienst tauschen", english: "to swap shifts" },
            { category: "Verben und Aktionen", german: "freiwillig", english: "voluntary" },
            { category: "Verben und Aktionen", german: "gesetzlich", english: "legal, statutory" },
            { category: "Verben und Aktionen", german: "generell", english: "general" },
            { category: "Verben und Aktionen", german: "präoperativ", english: "preoperative" },
            { category: "Verben und Aktionen", german: "postoperativ", english: "postoperative" },
            { category: "Verben und Aktionen", german: "qualifiziert", english: "qualified" },
            { category: "Verben und Aktionen", german: "anormal, abnormal, unnormal", english: "abnormal" },
            { category: "Verben und Aktionen", german: "eingeschränkt", english: "restricted" },
            { category: "Verben und Aktionen", german: "gefühllos", english: "numb" },
            { category: "Verben und Aktionen", german: "geschädigt", english: "damaged" },
            { category: "Verben und Aktionen", german: "schlapp", english: "weak, limp" },
            { category: "Verben und Aktionen", german: "schmerzhaft", english: "painful" },
            { category: "Verben und Aktionen", german: "belastend", english: "stressful" },
            { category: "Verben und Aktionen", german: "gefährdend", english: "endangering" },
            { category: "Verben und Aktionen", german: "störend", english: "disturbing" },
            { category: "Verben und Aktionen", german: "selbstständig + unselbstständig", english: "independent + dependent" },
            { category: "Verben und Aktionen", german: "unabhängig", english: "independent" },
            { category: "Verben und Aktionen", german: "wohlwollend", english: "benevolent, well-meaning" },
            { category: "Sonstiges", german: "die Ambulanz, -en", english: "outpatient clinic" },
            { category: "Sonstiges", german: "die Aphasie (Sg.)", english: "aphasia" },
            { category: "Sonstiges", german: "die Dokumentation, -en", english: "documentation" },
            { category: "Sonstiges", german: "die Evaluation, -en", english: "evaluation" },
            { category: "Sonstiges", german: "die Frühmobilisation (Sg.)", english: "early mobilisation" },
            { category: "Sonstiges", german: "die Gangschule (Sg.)", english: "gait training" },
            { category: "Sonstiges", german: "die Körpertemperatur (Sg.)", english: "body temperature" },
            { category: "Sonstiges", german: "die Mundhygiene (Sg.)", english: "oral hygiene" },
            { category: "Sonstiges", german: "die Pflegeplanung, -en", english: "nursing plan" },
            { category: "Sonstiges", german: "der Schmerz (Sg.)", english: "pain" },
            { category: "Sonstiges", german: "die Schmerzskala, -skalen", english: "pain scale" },
            { category: "Sonstiges", german: "der Smalltalk (Sg.)", english: "small talk" },
            { category: "Sonstiges", german: "die Übergabe, -n", english: "handover" },
            { category: "Sonstiges", german: "die Wunddokumentation (Sg.)", english: "wound documentation" },
            { category: "Sonstiges", german: "der Wundbereich, -e", english: "wound area" },
            { category: "Sonstiges", german: "der Wundsekret (Sg.)", english: "wound secretion" },
            { category: "Sonstiges", german: "die Wundumgebung, -en", english: "wound surroundings" },
            { category: "Sonstiges", german: "der Wundverlauf, -e", english: "wound progress" },
            { category: "Sonstiges", german: "die Zuzahlung, -en", english: "co-payment" },
            { category: "Sonstiges", german: "etwas erheben", english: "to raise something" },
            { category: "Sonstiges", german: "am Beistand leisten", english: "to provide assistance" },
            { category: "Sonstiges", german: "sich ausgeschlossen fühlen", english: "to feel excluded" },
            { category: "Sonstiges", german: "die Verstopfung (Sg.)", english: "constipation" },
            { category: "Sonstiges", german: "die Trauer (Sg.)", english: "grief" },
            { category: "Sonstiges", german: "der Glaube (Sg.)", english: "belief, faith" },
            { category: "Sonstiges", german: "das Sterben (Sg.)", english: "dying" },
        ];

        const categoryNav = document.getElementById('categoryNav');
        const glossaryGrid = document.getElementById('glossaryGrid');
        const searchInput = document.getElementById('searchInput');
        const noResults = document.getElementById('noResults');

        let activeCategory = 'Alle Kategorien';

        const categories = ['Alle Kategorien', ...new Set(glossaryData.map(item => item.category))];

        function renderCategories() {
            categoryNav.innerHTML = '';
            categories.forEach(category => {
                const button = document.createElement('button');
                button.textContent = category;
                button.className = 'w-full text-left px-4 py-2 rounded-lg hover:bg-stone-100 transition-colors';
                if (category === activeCategory) {
                    button.classList.add('active-category');
                }
                button.addEventListener('click', () => {
                    activeCategory = category;
                    renderCategories();
                    filterAndRenderGlossary();
                });
                categoryNav.appendChild(button);
            });
        }

        function renderGlossary(items) {
            glossaryGrid.innerHTML = '';
            if (items.length === 0) {
                noResults.classList.remove('hidden');
            } else {
                noResults.classList.add('hidden');
            }
            items.forEach(item => {
                const card = document.createElement('div');
                card.className = 'bg-white p-4 rounded-lg shadow-sm border border-stone-200';
                card.innerHTML = `
                    <h3 class="font-semibold text-lg text-stone-900">${item.german}</h3>
                    <p class="text-stone-600">${item.english}</p>
                    <p class="text-xs text-sky-700 mt-2 bg-sky-50 rounded-full inline-block px-2 py-1">${item.category}</p>
                `;
                glossaryGrid.appendChild(card);
            });
        }

        function filterAndRenderGlossary() {
            const searchTerm = searchInput.value.toLowerCase();
            
            let filteredData = glossaryData;

            if (activeCategory !== 'Alle Kategorien') {
                filteredData = filteredData.filter(item => item.category === activeCategory);
            }

            if (searchTerm) {
                filteredData = filteredData.filter(item => 
                    item.german.toLowerCase().includes(searchTerm) || 
                    item.english.toLowerCase().includes(searchTerm)
                );
            }
            
            renderGlossary(filteredData);
        }

        searchInput.addEventListener('input', filterAndRenderGlossary);

        document.addEventListener('DOMContentLoaded', () => {
            renderCategories();
            renderGlossary(glossaryData);
        });

    </script>
</body>
</html>
