[index.html](https://github.com/user-attachments/files/29510736/index.html)
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ramranris Hospital</title>
    <style>
        /* ===== ГЛОБАЛЬНЫЕ ===== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', -apple-system, BlinkMacSystemFont, 'Helvetica Neue', sans-serif;
        }

        body {
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: #0a0e12;
            padding: 24px;
            position: relative;
        }

        /* Декоративный фон */
        body::before {
            content: '';
            position: fixed;
            top: -30%;
            left: -20%;
            width: 70%;
            height: 80%;
            background: radial-gradient(circle, rgba(40, 80, 120, 0.08) 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
            z-index: 0;
        }

        body::after {
            content: '';
            position: fixed;
            bottom: -30%;
            right: -20%;
            width: 60%;
            height: 70%;
            background: radial-gradient(circle, rgba(20, 60, 100, 0.06) 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
            z-index: 0;
        }

        .app {
            max-width: 880px;
            width: 100%;
            background: rgba(18, 26, 34, 0.92);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border-radius: 48px;
            box-shadow: 
                0 30px 80px rgba(0, 0, 0, 0.6),
                0 10px 30px rgba(0, 0, 0, 0.3),
                inset 0 1px 0 rgba(255, 255, 255, 0.05);
            padding: 32px 32px 36px;
            position: relative;
            z-index: 1;
            border: 1px solid rgba(255, 255, 255, 0.06);
            transition: all 0.3s;
        }

        /* ===== ШАПКА ===== */
        .hospital-header {
            text-align: center;
            padding: 18px 10px 20px;
            border-bottom: 2px solid rgba(60, 120, 180, 0.15);
            margin-bottom: 26px;
            position: relative;
        }

        .hospital-header h1 {
            font-size: 3.6rem;
            font-weight: 800;
            letter-spacing: 1.5px;
            background: linear-gradient(145deg, #5a8db5, #89b8d9, #b0d4e8);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: none;
            line-height: 1.1;
        }

        .hospital-header .subtitle {
            font-size: 1.05rem;
            color: #7a9bb5;
            font-weight: 300;
            letter-spacing: 4px;
            margin-top: 2px;
            text-transform: uppercase;
        }

        /* ===== МОТИВИРУЮЩАЯ ПОДПИСЬ ===== */
        .motto-block {
            background: linear-gradient(135deg, #1a2a38 0%, #2a4a5e 100%);
            border-radius: 60px;
            padding: 14px 28px;
            margin: 16px auto 18px;
            display: inline-block;
            width: auto;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
            transition: 0.3s;
            border: 1px solid rgba(255, 255, 255, 0.06);
        }

        .motto-block:hover {
            transform: scale(1.02);
            box-shadow: 0 12px 40px rgba(0, 0, 0, 0.5);
        }

        .motto-block p {
            color: #d4e8f5;
            font-size: 1.25rem;
            font-weight: 600;
            letter-spacing: 1.2px;
            text-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
        }

        .motto-block span {
            font-weight: 300;
            opacity: 0.8;
        }

        /* ===== ПОИСК ===== */
        .search-section {
            margin: 18px 0 24px;
        }.search-box {
            display: flex;
            gap: 14px;
            flex-wrap: wrap;
            align-items: center;
        }

        .search-box input {
            flex: 2;
            min-width: 220px;
            padding: 17px 26px;
            border: 2px solid rgba(60, 120, 180, 0.2);
            border-radius: 60px;
            font-size: 1.1rem;
            background: rgba(10, 18, 26, 0.8);
            color: #d4e8f5;
            backdrop-filter: blur(4px);
            transition: 0.3s;
            outline: none;
            box-shadow: inset 0 2px 6px rgba(0,0,0,0.3);
        }

        .search-box input:focus {
            border-color: #4a8db5;
            box-shadow: 0 0 0 5px rgba(60, 120, 180, 0.1), inset 0 2px 8px rgba(0,0,0,0.3);
            background: rgba(15, 25, 35, 0.9);
        }

        .search-box input::placeholder {
            color: #5a7a92;
            font-weight: 300;
        }

        .search-box button {
            padding: 17px 44px;
            background: linear-gradient(145deg, #1a3a4e, #2a5a72);
            color: #d4e8f5;
            border: 1px solid rgba(255, 255, 255, 0.06);
            border-radius: 60px;
            font-size: 1.1rem;
            font-weight: 700;
            cursor: pointer;
            transition: 0.25s;
            box-shadow: 0 8px 28px rgba(0, 0, 0, 0.3);
            letter-spacing: 0.8px;
            display: flex;
            align-items: center;
            gap: 8px;
            white-space: nowrap;
        }

        .search-box button:hover {
            transform: translateY(-2px) scale(1.02);
            box-shadow: 0 14px 40px rgba(0, 0, 0, 0.4);
            background: linear-gradient(145deg, #2a4a62, #3a6a86);
            border-color: rgba(255, 255, 255, 0.1);
        }

        .search-box button:active {
            transform: scale(0.96);
        }

        .hint {
            margin-top: 14px;
            font-size: 0.92rem;
            color: #5a7a92;
            opacity: 0.85;
            display: flex;
            align-items: center;
            gap: 8px;
            flex-wrap: wrap;
        }

        .hint .badge-icon {
            background: rgba(60, 120, 180, 0.1);
            padding: 3px 16px;
            border-radius: 60px;
            font-size: 0.8rem;
            color: #8ab0cc;
            border: 1px solid rgba(60, 120, 180, 0.1);
        }

        /* ===== РЕЗУЛЬТАТЫ ===== */
        .results {
            margin-top: 28px;
            border-top: 2px solid rgba(60, 120, 180, 0.08);
            padding-top: 24px;
            min-height: 120px;
        }

        .result-card {
            background: rgba(10, 18, 26, 0.7);
            backdrop-filter: blur(6px);
            border-radius: 28px;
            padding: 22px 28px;
            margin-bottom: 18px;
            border-left: 8px solid #3a7a9a;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
            transition: 0.3s;
            border: 1px solid rgba(255, 255, 255, 0.04);
        }

        .result-card:hover {
            background: rgba(15, 28, 38, 0.85);
            box-shadow: 0 12px 40px rgba(0, 0, 0, 0.25);
            transform: translateY(-2px);
            border-color: rgba(60, 120, 180, 0.15);
        }

        .result-card h3 {
            font-size: 1.55rem;
            color: #b0d4e8;
            margin-bottom: 6px;
            font-weight: 700;
        }

        .result-card .disease-tag {
            font-weight: 600;
            color: #8ab0cc;
            background: rgba(60, 120, 180, 0.1);
            padding: 4px 18px;
            border-radius: 30px;
            display: inline-block;
            font-size: 0.9rem;
            letter-spacing: 0.3px;
            border: 1px solid rgba(60, 120, 180, 0.08);
        }

        .result-card .meds-block {
            margin-top: 14px;
            background: rgba(10, 20, 30, 0.6);
            padding: 14px 20px;
            border-radius: 20px;font-size: 1rem;
            border: 1px solid rgba(60, 120, 180, 0.06);
            color: #b0c8d8;
        }

        .result-card .meds-block strong {
            color: #8ab8d8;
            font-weight: 700;
            display: block;
            margin-bottom: 4px;
        }

        .no-result {
            text-align: center;
            padding: 34px 16px;
            color: #5a7a92;
            font-size: 1.1rem;
            background: rgba(10, 18, 26, 0.4);
            backdrop-filter: blur(4px);
            border-radius: 40px;
            border: 1px dashed rgba(60, 120, 180, 0.1);
        }

        .no-result .big-icon {
            font-size: 2.8rem;
            display: block;
            margin-bottom: 8px;
            opacity: 0.4;
        }

        /* ===== ФУТЕР ===== */
        .footer-note {
            margin-top: 32px;
            font-size: 0.8rem;
            color: #4a6a80;
            text-align: center;
            border-top: 1px solid rgba(60, 120, 180, 0.06);
            padding-top: 22px;
            display: flex;
            justify-content: center;
            gap: 16px;
            flex-wrap: wrap;
        }

        .footer-note .badge {
            background: rgba(60, 120, 180, 0.06);
            padding: 4px 18px;
            border-radius: 60px;
            color: #6a8aa2;
            font-size: 0.75rem;
            font-weight: 500;
            border: 1px solid rgba(60, 120, 180, 0.05);
        }

        .footer-note .badge.warning {
            background: rgba(180, 120, 40, 0.08);
            color: #a0884a;
            border-color: rgba(180, 120, 40, 0.08);
        }

        /* ===== АДАПТИВ ===== */
        @media (max-width: 600px) {
            .app {
                padding: 20px 16px 28px;
                border-radius: 32px;
            }
            .hospital-header h1 {
                font-size: 2.4rem;
            }
            .motto-block p {
                font-size: 1rem;
            }
            .search-box input {
                min-width: 100%;
                font-size: 1rem;
            }
            .search-box button {
                width: 100%;
                justify-content: center;
                padding: 16px;
            }
            .result-card {
                padding: 18px 18px;
            }
            .result-card h3 {
                font-size: 1.25rem;
            }
        }

        @media (max-width: 420px) {
            .hospital-header h1 {
                font-size: 1.8rem;
            }
            .motto-block {
                padding: 10px 16px;
            }
            .motto-block p {
                font-size: 0.9rem;
            }
        }
    </style>
</head>
<body>

<div class="app">
    <div class="hospital-header">
        <h1>ramranris Hospital</h1>
        <div class="subtitle">digital health assistant</div>
    </div>

    <div style="text-align: center;">
        <div class="motto-block">
            <p>Всё излечимо — главное начать сейчас</p>
        </div>
    </div>

    <div class="search-section">
        <div class="search-box">
            <input 
                type="text" 
                id="symptomInput" 
                placeholder="Что болит? Например: голова, кашель, депрессия..." 
                autofocus
            />
            <button id="searchBtn">Найти</button>
        </div>
        <div class="hint">
            <span>Введи симптом — получишь вероятный диагноз и рекомендации</span>
            <span class="badge-icon">быстрый подбор</span>
        </div>
    </div>

    <div class="results" id="resultsContainer">
        <!-- динамика -->
    </div>

    <div class="footer-note">
        <span class="badge warning">Не заменяет консультацию врача</span>
        <span class="badge">заботимся о здоровье</span>
        <span class="badge"> для точного результата запишитесь к врачу</span>
    </div>
</div>

<script>
    (function() {
        const diseaseDB = [
            {keywords: ['голова', 'головная боль', 'мигрень', 'давит', 'пульсирует'],
                disease: 'Головная боль напряжения / мигрень',
                medicines: 'Парацетамол, Ибупрофен, спазмолитики (Но-шпа). При мигрени — триптаны (только по назначению врача). Отдых, тёмная комната.'
            },
            {
                keywords: ['кашель', 'сухой кашель', 'влажный', 'кашляю', 'першит'],
                disease: 'Острый бронхит / трахеит',
                medicines: 'Муколитики (АЦЦ, Амброксол), ингаляции с физраствором, обильное тёплое питьё. При сухом кашле — противокашлевые (по назначению).'
            },
            {
                keywords: ['температура', 'жар', 'озноб', 'лихорадка', 'высокая'],
                disease: 'ОРВИ / грипп / инфекция',
                medicines: 'Жаропонижающие (Парацетамол, Нурофен), витамин С, обильное питьё, постельный режим. При гриппе — противовирусные (по рекомендации).'
            },
            {
                keywords: ['горло', 'боль в горле', 'красное', 'глотать', 'ангина'],
                disease: 'Фарингит / тонзиллит',
                medicines: 'Полоскания (соль+сода, ромашка), спреи (Тантум Верде, Гексорал), пастилки. При бактериальной ангине — антибиотики (только по рецепту!).'
            },
            {
                keywords: ['насморк', 'заложен', 'сопли', 'нос', 'ринит'],
                disease: 'Ринит / синусит',
                medicines: 'Солевые спреи для промывания, сосудосуживающие (не более 5 дней). При аллергии — антигистаминные (Лоратадин, Зодак).'
            },
            {
                keywords: ['живот', 'болит живот', 'спазм', 'тошнота', 'рвота', 'желудок', 'боль в желудке'],
                disease: 'Гастрит / функциональная диспепсия / пищевое отравление',
                medicines: 'Антациды (Маалокс, Ренни), спазмолитики (Дюспаталин), диета №1. При рвоте — регидратация, сорбенты (активированный уголь, Смекта). При отравлении — промывание желудка (по показаниям).'
            },
            {
                keywords: ['рвота', 'тошнота', 'рвет', 'вырвало', 'отравление'],
                disease: 'Пищевое отравление / гастроэнтерит',
                medicines: 'Обильное питьё (регидрон), сорбенты (Смекта, активированный уголь), при тошноте — Метоклопрамид (по назначению). При обезвоживании — срочно к врачу!'
            },
            {
                keywords: ['депрессия', 'апатия', 'нежелание жить', 'тоска', 'пустота', 'безнадежность', 'суицид'],
                disease: 'Депрессивное расстройство / тревожно-депрессивное состояние',
                medicines: 'НЕОТЛОЖНАЯ КОНСУЛЬТАЦИЯ ПСИХИАТРА ИЛИ ПСИХОТЕРАПЕВТА! При суицидальных мыслях — немедленно позвонить по телефону доверия: 8-800-2000-122 (Россия). Антидепрессанты (СИОЗС) — только по рецепту.'
            },
            {
                keywords: ['апатия', 'безразличие', 'не хочу', 'нет сил', 'усталость хроническая'],
                disease: 'Апатия / астенический синдром',
                medicines: 'Консультация невролога или психотерапевта. Адаптогены (женьшень, элеутерококк), витамины группы В, режим сна, лёгкая физическая активность. Исключить органические причины (щитовидная железа, анемия).'
            },
            {
                keywords: ['давление', 'гипертония', 'гипотония', 'скачет'],
                disease: 'Артериальная гипертензия / гипотензия',
                medicines: 'Только под контролем врача! При гипертонии — ингибиторы АПФ, бета-блокаторы. Не занимайтесь самолечением!'
            },
            {
                keywords: ['спина', 'поясница', 'люмбаго', 'прострел'],
                disease: 'Остеохондроз / мышечный спазм',
                medicines: 'НПВП (Диклофенак, Мелоксикам), миорелаксанты, согревающие мази, покой, лёгкая гимнастика после стихания боли.'
            },
            {
                keywords: ['сустав', 'колено', 'артрит', 'артроз', 'суставы'],
                disease: 'Артрит / артроз',medicines: 'НПВП (Ибупрофен, Нимесил), хондропротекторы, компрессы. При воспалении — кортикостероиды (по назначению врача).'
            },
            {
                keywords: ['аллергия', 'сыпь', 'зуд', 'чихаю', 'краснота', 'пятна'],
                disease: 'Аллергическая реакция',
                medicines: 'Антигистаминные (Лоратадин, Цетиризин, Эриус), местные мази (Фенистил), энтеросорбенты (активированный уголь).'
            },
            {
                keywords: ['уши', 'ухо', 'стреляет', 'отит'],
                disease: 'Отит (воспаление уха)',
                medicines: 'Противовоспалительные капли (Отипакс), согревающий компресс, при боли — НПВП. Обязательно показаться ЛОРу!'
            }
        ];

        const resultsContainer = document.getElementById('resultsContainer');
        const searchInput = document.getElementById('symptomInput');
        const searchBtn = document.getElementById('searchBtn');

        function performSearch() {
            const query = searchInput.value.trim().toLowerCase();
            if (!query) {
                resultsContainer.innerHTML = `
                    <div class="no-result">
                        <span class="big-icon">⌨</span>
                        Напишите, что вас беспокоит<br>
                        <span style="font-size:0.9rem;opacity:0.7;">например: боль в горле, температура, депрессия</span>
                    </div>
                `;
                return;
            }

            const matched = diseaseDB.filter(item => 
                item.keywords.some(kw => query.includes(kw) || kw.includes(query))
            );

            if (matched.length === 0) {
                resultsContainer.innerHTML = `
                    <div class="no-result">
                        <span class="big-icon">⊙</span>
                        К сожалению совпадений не найдено :( <br>
                        <span style="font-size:0.9rem;opacity:0.7;">
                            Попробуйте другие слова. Например: <strong>голова, живот, кашель, депрессия, рвота</strong>
                        </span>
                    </div>
                `;
                return;
            }

            const limited = matched.slice(0, 4);
            let html = '';
            limited.forEach(item => {
                html += `
                    <div class="result-card">
                        <h3>${item.disease}</h3>
                        <div class="disease-tag">вероятный диагноз</div>
                        <div class="meds-block">
                            <strong>Рекомендации и лекарства:</strong>
                            ${item.medicines}
                        </div>
                    </div>
                `;
            });

            if (matched.length > 4) {
                html += `
                    <div class="no-result" style="padding:14px;font-size:0.95rem;background:transparent;border:none;">
                        Найдено ещё ${matched.length - 4} вариантов. Уточните симптомы для точного подбора.
                    </div>
                `;
            }

            resultsContainer.innerHTML = html;
        }

        searchBtn.addEventListener('click', performSearch);
        searchInput.addEventListener('keydown', (e) => {
            if (e.key === 'Enter') {
                e.preventDefault();
                performSearch();
            }
        });

        window.addEventListener('load', () => {
            resultsContainer.innerHTML = `
                <div class="no-result" style="background:transparent;padding:20px 0;border:none;">
                    <span class="big-icon">⚕</span>
                    <span style="font-size:1.2rem;font-weight:500;">Опишите симптомы — мы поможем</span><br>
                    <span style="font-size:0.95rem;opacity:0.7;">Введите симптом в строку выше</span>
                </div>
            `;
            if (searchInput) setTimeout(() => searchInput.focus(), 300);
        });

    })();</script>

</body>
</html>
