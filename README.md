<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mathématiques SN - 4e secondaire (Version simplifiée)</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        /* Tous les styles précédents, sans les parties login */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: #f5f7fa;
            color: #333;
            line-height: 1.6;
        }
        
        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px;
        }
        
        header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 40px 20px;
            text-align: center;
            margin-bottom: 30px;
            border-radius: 15px;
            color: white;
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
        }
        
        h1 {
            font-size: 2.8em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }
        
        .subtitle {
            font-size: 1.2em;
            opacity: 0.9;
        }
        
        .stats-header {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 20px;
            flex-wrap: wrap;
        }
        
        .stat-badge {
            background: rgba(255,255,255,0.2);
            padding: 10px 25px;
            border-radius: 30px;
            font-weight: bold;
            backdrop-filter: blur(5px);
            border: 1px solid rgba(255,255,255,0.3);
            transition: transform 0.3s;
            cursor: pointer;
        }
        
        .stat-badge:hover {
            transform: translateY(-3px);
            background: rgba(255,255,255,0.3);
        }
        
        /* Menu avec 4 grosses cases */
        .menu-cases {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 25px;
            margin: 40px 0;
            padding: 20px 0;
        }
        
        .menu-case {
            background: white;
            border-radius: 15px;
            padding: 35px 20px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
            border: 2px solid;
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        }
        
        .menu-case:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 30px rgba(0,0,0,0.15);
        }
        
        .menu-case.accueil {
            border-color: #3498db;
            background: linear-gradient(135deg, #fff, #ebf5ff);
        }
        .menu-case.accueil .case-icon { color: #3498db; }
        .menu-case.accueil:hover { background: #3498db; }
        
        .menu-case.fiches {
            border-color: #e74c3c;
            background: linear-gradient(135deg, #fff, #ffe9e7);
        }
        .menu-case.fiches .case-icon { color: #e74c3c; }
        .menu-case.fiches:hover { background: #e74c3c; }
        
        .menu-case.exercices {
            border-color: #2ecc71;
            background: linear-gradient(135deg, #fff, #e1f9e9);
        }
        .menu-case.exercices .case-icon { color: #2ecc71; }
        .menu-case.exercices:hover { background: #2ecc71; }
        
        .menu-case.examen {
            border-color: #f39c12;
            background: linear-gradient(135deg, #fff, #fff0d9);
        }
        .menu-case.examen .case-icon { color: #f39c12; }
        .menu-case.examen:hover { background: #f39c12; }
        
        .menu-case:hover {
            border-color: white;
        }
        
        .menu-case:hover .case-icon,
        .menu-case:hover .case-titre,
        .menu-case:hover .case-desc {
            color: white !important;
        }
        
        .case-icon {
            font-size: 4em;
            margin-bottom: 15px;
            transition: color 0.3s;
        }
        
        .case-titre {
            font-size: 1.8em;
            font-weight: bold;
            margin-bottom: 10px;
            color: #2c3e50;
        }
        
        .case-desc {
            color: #7f8c8d;
            font-size: 1em;
            transition: color 0.3s;
        }
        
        .content {
            background: white;
            padding: 30px;
            border-radius: 15px;
            border: 1px solid #e9ecef;
            min-height: 500px;
            margin-top: 30px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
        }
        
        /* Barre de progression */
        .progress-container {
            background: #f8f9fa;
            border-radius: 10px;
            padding: 20px;
            margin-bottom: 30px;
        }
        
        .progress-stats {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
        }
        
        .progress-bar {
            width: 100%;
            height: 20px;
            background: #e9ecef;
            border-radius: 10px;
            overflow: hidden;
        }
        
        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #3498db, #2ecc71);
            width: 0%;
            transition: width 0.5s;
            position: relative;
        }
        
        .progress-fill::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
            animation: shimmer 2s infinite;
        }
        
        @keyframes shimmer {
            0% { transform: translateX(-100%); }
            100% { transform: translateX(100%); }
        }
        
        .stats-card {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 30px;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 20px;
        }
        
        .stat-item {
            text-align: center;
            padding: 15px;
            background: rgba(255,255,255,0.1);
            border-radius: 10px;
            backdrop-filter: blur(5px);
        }
        
        .stat-number {
            font-size: 2.2em;
            font-weight: bold;
        }
        
        /* Badges */
        .badges-container {
            display: flex;
            flex-wrap: wrap;
            gap: 25px;
            justify-content: center;
            margin: 30px 0;
        }
        
        .badge-card {
            width: 180px;
            height: 220px;
            perspective: 1000px;
            cursor: pointer;
        }
        
        .badge-inner {
            position: relative;
            width: 100%;
            height: 100%;
            text-align: center;
            transition: transform 0.8s;
            transform-style: preserve-3d;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
        }
        
        .badge-card:hover .badge-inner {
            transform: rotateY(180deg);
        }
        
        .badge-front, .badge-back {
            position: absolute;
            width: 100%;
            height: 100%;
            backface-visibility: hidden;
            border-radius: 20px;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            color: white;
        }
        
        .badge-front {
            background: linear-gradient(145deg, #667eea, #764ba2);
        }
        
        .badge-back {
            background: linear-gradient(145deg, #2ecc71, #27ae60);
            transform: rotateY(180deg);
        }
        
        .badge-icon {
            font-size: 4em;
            margin-bottom: 15px;
            filter: drop-shadow(0 5px 15px rgba(0,0,0,0.3));
        }
        
        .badge-name {
            font-size: 1.3em;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .badge-points {
            font-size: 1.1em;
            margin-top: 10px;
            background: rgba(255,255,255,0.2);
            padding: 5px 15px;
            border-radius: 20px;
        }
        
        .badge-back p {
            font-size: 0.9em;
            margin: 5px 0;
        }
        
        .badge-unlocked {
            opacity: 0.6;
            filter: grayscale(0.5);
        }
        
        .badge-unlocked .badge-front {
            background: linear-gradient(145deg, #95a5a6, #7f8c8d);
        }
        
        /* Fiches */
        .fiches-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 25px;
            margin-top: 20px;
        }
        
        .fiche {
            background: white;
            border: 1px solid #e9ecef;
            border-radius: 15px;
            padding: 25px;
            transition: all 0.3s;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
        }
        
        .fiche:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
        }
        
        .fiche h4 {
            color: #3498db;
            margin-bottom: 20px;
            font-size: 1.3em;
            border-left: 5px solid #3498db;
            padding-left: 15px;
        }
        
        .formula-card {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            padding: 15px;
            border-radius: 10px;
            margin: 10px 0;
            font-family: 'Courier New', monospace;
            font-size: 1.1em;
            text-align: center;
        }
        
        .example-box {
            background: #f8f9fa;
            border-left: 4px solid #2ecc71;
            padding: 15px;
            margin: 10px 0;
            border-radius: 5px;
        }
        
        /* Questions */
        .questions-container {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        
        .question-card {
            background: white;
            border: 1px solid #e9ecef;
            border-radius: 12px;
            overflow: hidden;
        }
        
        .question-header {
            padding: 20px;
            cursor: pointer;
            background: linear-gradient(135deg, #f8f9fa, white);
        }
        
        .question-main {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .question-text {
            font-weight: 600;
            color: #2c3e50;
            flex: 1;
            font-size: 1.1em;
        }
        
        .toggle-icon {
            color: #3498db;
            font-size: 1.2em;
            margin-left: 15px;
        }
        
        .module-tag {
            display: inline-block;
            padding: 5px 12px;
            background: linear-gradient(135deg, #3498db, #2980b9);
            color: white;
            border-radius: 20px;
            font-size: 0.8em;
            margin-right: 10px;
            font-weight: bold;
        }
        
        .difficulty-tag {
            display: inline-block;
            padding: 3px 10px;
            border-radius: 15px;
            font-size: 0.75em;
            font-weight: bold;
            margin-left: 10px;
        }
        
        .difficulty-Facile {
            background: #d4edda;
            color: #155724;
        }
        
        .difficulty-Moyen {
            background: #fff3cd;
            color: #856404;
        }
        
        .difficulty-Difficile {
            background: #f8d7da;
            color: #721c24;
        }
        
        .answer-content {
            padding: 25px;
            background: linear-gradient(135deg, #f0f7ff, #e8f4fd);
            border-top: 3px solid #3498db;
            display: none;
        }
        
        .answer-content.show {
            display: block;
            animation: slideDown 0.3s;
        }
        
        @keyframes slideDown {
            from { opacity: 0; transform: translateY(-10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .btn {
            background: linear-gradient(135deg, #3498db, #2980b9);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 600;
            transition: all 0.3s;
            margin: 5px;
            box-shadow: 0 5px 15px rgba(52,152,219,0.3);
        }
        
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(52,152,219,0.4);
        }
        
        .back-button {
            display: inline-block;
            margin-bottom: 20px;
            color: #3498db;
            cursor: pointer;
            font-weight: 600;
            padding: 8px 15px;
            border-radius: 20px;
            transition: all 0.3s;
        }
        
        .back-button:hover {
            background: #f0f7ff;
            transform: translateX(-5px);
        }
        
        .pagination {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-top: 30px;
            flex-wrap: wrap;
        }
        
        .page-btn {
            width: 40px;
            height: 40px;
            border: 1px solid #dee2e6;
            background: white;
            cursor: pointer;
            border-radius: 50%;
            transition: all 0.3s;
        }
        
        .page-btn:hover {
            background: #3498db;
            color: white;
            transform: scale(1.1);
        }
        
        .page-btn.active {
            background: #3498db;
            color: white;
        }
        
        footer {
            margin-top: 50px;
            text-align: center;
            padding: 30px;
            color: #7f8c8d;
        }
        
        @media (max-width: 768px) {
            .menu-cases {
                grid-template-columns: repeat(2, 1fr);
            }
            h1 {
                font-size: 2em;
            }
        }
        
        @media (max-width: 480px) {
            .menu-cases {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>📐 Mathématiques SN 4e secondaire</h1>
            <div class="subtitle">150 exercices corrigés - Badges et progression locale</div>
            <div class="stats-header">
                <span class="stat-badge" onclick="showSection('accueil')">📊 Accueil</span>
                <span class="stat-badge" onclick="showSection('badges')">🏆 Badges</span>
                <span class="stat-badge" onclick="startRandomMode()">🎲 Aléatoire</span>
            </div>
        </header>

        <!-- 4 grosses cases -->
        <div class="menu-cases">
            <div class="menu-case accueil" onclick="showSection('accueil')">
                <div class="case-icon">🏠</div>
                <div class="case-titre">Accueil</div>
                <div class="case-desc">Tableau de bord</div>
            </div>
            <div class="menu-case fiches" onclick="showSection('fiches')">
                <div class="case-icon">📚</div>
                <div class="case-titre">Fiches</div>
                <div class="case-desc">25 fiches</div>
            </div>
            <div class="menu-case exercices" onclick="showSection('exercices')">
                <div class="case-icon">✏️</div>
                <div class="case-titre">Exercices</div>
                <div class="case-desc">150 questions</div>
            </div>
            <div class="menu-case examen" onclick="showSection('examen')">
                <div class="case-icon">📋</div>
                <div class="case-titre">Examen</div>
                <div class="case-desc">Mode chrono</div>
            </div>
        </div>

        <div class="content" id="content"></div>

        <footer>
            <p>© 2024 - Collectionne les badges en révisant !</p>
        </footer>
    </div>

    <script>
        // ==================== SYSTÈME DE PROGRESSION LOCALE (localStorage) ====================
        let userProgress = JSON.parse(localStorage.getItem('mathProgress')) || {
            completedExercises: [],
            totalPoints: 0,
            badges: [],
            streak: 0
        };

        // ==================== BADGES ====================
        const badges = [
            { id: 1, name: "Débutant", icon: "fas fa-seedling", condition: "5 exercices", points: 50, color: "linear-gradient(145deg, #2ecc71, #27ae60)", description: "Commence ton aventure mathématique" },
            { id: 2, name: "Apprenti", icon: "fas fa-book-open", condition: "20 exercices", points: 200, color: "linear-gradient(145deg, #3498db, #2980b9)", description: "Tu progresses sérieusement" },
            { id: 3, name: "Expert", icon: "fas fa-crown", condition: "50 exercices", points: 500, color: "linear-gradient(145deg, #f1c40f, #f39c12)", description: "La maîtrise est en marche" },
            { id: 4, name: "Master", icon: "fas fa-chess-queen", condition: "100 exercices", points: 1000, color: "linear-gradient(145deg, #e74c3c, #c0392b)", description: "Tu domines les maths !" },
            { id: 5, name: "Rapide", icon: "fas fa-bolt", condition: "Mode chrono", points: 150, color: "linear-gradient(145deg, #f39c12, #e67e22)", description: "Réponse éclair !" },
            { id: 6, name: "Persévérant", icon: "fas fa-fire", condition: "7 jours de suite", points: 300, color: "linear-gradient(145deg, #e67e22, #d35400)", description: "Rien ne t'arrête" },
            { id: 7, name: "Polyvalent", icon: "fas fa-bullseye", condition: "Tous les modules", points: 400, color: "linear-gradient(145deg, #9b59b6, #8e44ad)", description: "Touche-à-tout génial" },
            { id: 8, name: "Champion", icon: "fas fa-trophy", condition: "Tous les badges", points: 1000, color: "linear-gradient(145deg, #f1c40f, #e67e22)", description: "Le légendaire !" }
        ];

        // ==================== 150 EXERCICES SIMULÉS ====================
        const questions = [];
        for (let i = 1; i <= 150; i++) {
            let module;
            if (i <= 30) module = "Fonctions quadratiques";
            else if (i <= 60) module = "Trigonométrie";
            else if (i <= 80) module = "Vecteurs";
            else if (i <= 100) module = "Systèmes d'équations";
            else if (i <= 115) module = "Inéquations";
            else if (i <= 130) module = "Statistiques";
            else if (i <= 140) module = "Probabilités";
            else module = "Géométrie";
            
            let difficulte = "Moyen";
            if (i % 3 === 0) difficulte = "Facile";
            else if (i % 3 === 1) difficulte = "Difficile";
            
            questions.push({
                id: i,
                module: module,
                difficulte: difficulte,
                question: `Question ${i} : ${module} - Énoncé de l'exercice ?`,
                answer: `Réponse détaillée pour la question ${i}`,
                explanation: `Explication complète.`,
                points: difficulte === "Facile" ? 10 : difficulte === "Moyen" ? 20 : 30
            });
        }

        // ==================== 25 FICHES SIMULÉES ====================
        const fiches = [];
        for (let i = 1; i <= 25; i++) {
            fiches.push({
                titre: `Fiche ${i} : Notion importante`,
                contenu: `
                    <div class="formula-card">Formule clé</div>
                    <p>Explication détaillée de la notion.</p>
                    <div class="example-box"><strong>Exemple :</strong> Application concrète.</div>
                `
            });
        }

        // ==================== FONCTIONS PRINCIPALES ====================
        function showSection(section) {
            const content = document.getElementById('content');
            let html = '<div class="back-button" onclick="showMenu()">← Retour au menu principal</div>';
            
            switch(section) {
                case 'accueil':
                    html += generateAccueil();
                    break;
                case 'fiches':
                    html += generateFiches();
                    break;
                case 'exercices':
                    html += generateExercices();
                    break;
                case 'examen':
                    html += generateExamen();
                    break;
                case 'badges':
                    html += generateBadges();
                    break;
            }
            
            content.innerHTML = html;
            updateProgress();
        }

        function generateAccueil() {
            const completedCount = userProgress.completedExercises.length;
            const totalPoints = userProgress.totalPoints;
            const progress = (completedCount / questions.length) * 100;
            
            // Compter par module (pour affichage)
            const modules = {};
            questions.forEach(q => {
                modules[q.module] = (modules[q.module] || 0) + 1;
            });
            
            return `
                <h2>🏠 Tableau de bord</h2>
                
                <div class="progress-container">
                    <div class="progress-stats">
                        <span>Progression globale</span>
                        <span>${completedCount}/${questions.length} exercices (${Math.round(progress)}%)</span>
                    </div>
                    <div class="progress-bar">
                        <div class="progress-fill" style="width: ${progress}%"></div>
                    </div>
                </div>
                
                <div class="stats-card">
                    <div class="stat-item">
                        <div class="stat-number">${totalPoints}</div>
                        <div>Points totaux</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">${userProgress.badges.length}</div>
                        <div>Badges débloqués</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">${userProgress.streak}</div>
                        <div>Jours de suite</div>
                    </div>
                </div>
                
                <div class="badges-container" style="justify-content: flex-start;">
                    ${badges.slice(0, 4).map(b => `
                        <div class="badge-card ${userProgress.badges.includes(b.id) ? '' : 'badge-unlocked'}" style="width: 120px; height: 150px;">
                            <div class="badge-inner">
                                <div class="badge-front" style="background: ${b.color};">
                                    <i class="${b.icon} badge-icon" style="font-size: 2.5em;"></i>
                                    <div class="badge-name" style="font-size: 1em;">${b.name}</div>
                                </div>
                            </div>
                        </div>
                    `).join('')}
                </div>
                
                <h3>📊 Progression par module</h3>
                <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px;">
                    ${Object.entries(modules).map(([module, count]) => {
                        const moduleQuestions = questions.filter(q => q.module === module);
                        const moduleCompleted = moduleQuestions.filter(q => userProgress.completedExercises.includes(q.id)).length;
                        const moduleProgress = (moduleCompleted / moduleQuestions.length) * 100;
                        return `
                            <div style="background: #f8f9fa; padding: 15px; border-radius: 10px;">
                                <strong>${module}</strong>
                                <div style="margin-top: 10px;">
                                    <div style="display: flex; justify-content: space-between; font-size: 0.9em;">
                                        <span>${moduleCompleted}/${moduleQuestions.length}</span>
                                        <span>${Math.round(moduleProgress)}%</span>
                                    </div>
                                    <div style="width: 100%; height: 6px; background: #e9ecef; border-radius: 3px; margin-top: 5px;">
                                        <div style="width: ${moduleProgress}%; height: 100%; background: #3498db; border-radius: 3px;"></div>
                                    </div>
                                </div>
                            </div>
                        `;
                    }).join('')}
                </div>
            `;
        }

        function generateFiches() {
            return `
                <h2>📚 25 Fiches de révision</h2>
                <div class="fiches-grid">
                    ${fiches.map(fiche => `
                        <div class="fiche">
                            <h4>${fiche.titre}</h4>
                            <div class="fiche-content">${fiche.contenu}</div>
                        </div>
                    `).join('')}
                </div>
            `;
        }

        function generateExercices() {
            // Afficher les 20 premières questions avec pagination simple
            return `
                <h2>📝 150 exercices avec corrigés</h2>
                <div class="questions-container">
                    ${questions.slice(0, 20).map(q => `
                        <div class="question-card" data-id="${q.id}">
                            <div class="question-header" onclick="toggleAnswer(${q.id})">
                                <div class="question-main">
                                    <span class="question-text">
                                        <span class="module-tag">${q.module}</span>
                                        <span class="difficulty-tag difficulty-${q.difficulte}">${q.difficulte}</span>
                                        ${q.question}
                                        ${userProgress.completedExercises.includes(q.id) ? '✅' : ''}
                                    </span>
                                    <span class="toggle-icon" id="icon-${q.id}">▼</span>
                                </div>
                            </div>
                            <div class="answer-content" id="answer-${q.id}">
                                <div class="answer-text"><strong>Réponse:</strong> ${q.answer}</div>
                                <div class="explanation"><strong>Explication:</strong> ${q.explanation}</div>
                                <button class="btn mark-correct" onclick="markAsCorrect(${q.id}, ${q.points})">
                                    ✅ Marquer comme réussi (+${q.points} points)
                                </button>
                            </div>
                        </div>
                    `).join('')}
                </div>
                <div class="pagination">
                    ${Array.from({ length: 8 }, (_, i) => `
                        <button class="page-btn ${i === 0 ? 'active' : ''}" onclick="alert('Page ${i+1} (simulation)')">${i+1}</button>
                    `).join('')}
                </div>
            `;
        }

        function generateExamen() {
            return `
                <h2>📋 Examen blanc - Mode chronométré</h2>
                <p>Fonctionnalité à venir : 40 questions en temps limité.</p>
                <button class="btn" onclick="alert('Démarrage de l\'examen (simulation)')">Commencer l'examen</button>
            `;
        }

        function generateBadges() {
            return `
                <h2>🏆 Collection de badges</h2>
                <p style="text-align: center; margin-bottom: 30px;">Passe la souris sur un badge pour voir sa description !</p>
                
                <div class="badges-container">
                    ${badges.map(b => `
                        <div class="badge-card ${userProgress.badges.includes(b.id) ? '' : 'badge-unlocked'}">
                            <div class="badge-inner">
                                <div class="badge-front" style="background: ${b.color};">
                                    <i class="${b.icon} badge-icon"></i>
                                    <div class="badge-name">${b.name}</div>
                                    <div class="badge-points">+${b.points} pts</div>
                                </div>
                                <div class="badge-back">
                                    <p><strong>${b.condition}</strong></p>
                                    <p>${b.description}</p>
                                    ${userProgress.badges.includes(b.id) ? '<p>✅ Débloqué !</p>' : '<p>🔒 À débloquer</p>'}
                                </div>
                            </div>
                        </div>
                    `).join('')}
                </div>
                
                <div class="stats-card" style="margin-top: 40px;">
                    <div class="stat-item">
                        <div class="stat-number">${userProgress.badges.length}/8</div>
                        <div>Badges débloqués</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">${userProgress.totalPoints}</div>
                        <div>Points totaux</div>
                    </div>
                </div>
            `;
        }

        function showMenu() {
            document.getElementById('content').innerHTML = `
                <h2>Bienvenue sur votre plateforme de révision !</h2>
                <div class="stats-card" style="margin-top: 20px;">
                    <div class="stat-item">
                        <div class="stat-number">${questions.length}</div>
                        <div>Exercices</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">25</div>
                        <div>Fiches</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">8</div>
                        <div>Badges</div>
                    </div>
                </div>
                <p style="text-align: center; margin: 30px;">Choisissez une section dans le menu ci-dessus !</p>
            `;
        }

        function toggleAnswer(id) {
            const answer = document.getElementById(`answer-${id}`);
            const icon = document.getElementById(`icon-${id}`);
            if (answer) {
                answer.classList.toggle('show');
                if (icon) icon.textContent = answer.classList.contains('show') ? '▲' : '▼';
            }
        }

        function markAsCorrect(id, points) {
            if (userProgress.completedExercises.includes(id)) {
                alert('Déjà complété !');
                return;
            }

            userProgress.completedExercises.push(id);
            userProgress.totalPoints += points;
            
            // Vérifier les badges
            checkBadges();
            
            // Sauvegarder
            localStorage.setItem('mathProgress', JSON.stringify(userProgress));
            
            alert(`✅ +${points} points! Total: ${userProgress.totalPoints} points`);
            
            // Recharger la section pour mettre à jour l'affichage
            showSection('exercices');
        }

        function checkBadges() {
            const count = userProgress.completedExercises.length;
            
            if (count >= 5 && !userProgress.badges.includes(1)) {
                userProgress.badges.push(1);
                userProgress.totalPoints += 50;
                alert('🏆 Badge débloqué: Débutant! +50 points');
            }
            if (count >= 20 && !userProgress.badges.includes(2)) {
                userProgress.badges.push(2);
                userProgress.totalPoints += 200;
                alert('🏆 Badge débloqué: Apprenti! +200 points');
            }
            if (count >= 50 && !userProgress.badges.includes(3)) {
                userProgress.badges.push(3);
                userProgress.totalPoints += 500;
                alert('🏆 Badge débloqué: Expert! +500 points');
            }
            if (count >= 100 && !userProgress.badges.includes(4)) {
                userProgress.badges.push(4);
                userProgress.totalPoints += 1000;
                alert('🏆 Badge débloqué: Master! +1000 points');
            }
            // Autres badges simulés (mode chrono, etc.) à implémenter si souhaité
        }

        function updateProgress() {
            // Met à jour l'affichage des stats dans le header si besoin
            const statBadges = document.querySelectorAll('.stat-badge');
            if (statBadges[0]) {
                const progress = Math.round((userProgress.completedExercises.length / questions.length) * 100);
                statBadges[0].innerHTML = `📊 ${progress}% complété`;
            }
        }

        function startRandomMode() {
            // Simple simulation : choisit 10 questions aléatoires
            const randomIds = [];
            while (randomIds.length < 10) {
                const rand = Math.floor(Math.random() * questions.length) + 1;
                if (!randomIds.includes(rand)) randomIds.push(rand);
            }
            const randomQuestions = questions.filter(q => randomIds.includes(q.id));
            
            let html = '<h2>🎲 Mode aléatoire - 10 questions</h2><div class="questions-container">';
            randomQuestions.forEach(q => {
                html += `
                    <div class="question-card">
                        <div class="question-header" onclick="toggleAnswer(${q.id})">
                            <div class="question-main">
                                <span class="question-text">${q.question}</span>
                                <span class="toggle-icon" id="icon-${q.id}-random">▼</span>
                            </div>
                        </div>
                        <div class="answer-content" id="answer-${q.id}-random">
                            <div class="answer-text"><strong>Réponse:</strong> ${q.answer}</div>
                            <div class="explanation"><strong>Explication:</strong> ${q.explanation}</div>
                        </div>
                    </div>
                `;
            });
            html += '</div><div class="back-button" onclick="showMenu()">← Retour</div>';
            document.getElementById('content').innerHTML = html;
        }

        // Initialisation
        window.onload = () => {
            showMenu();
            updateProgress();
        };
    </script>
</body>
</html>
