<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Казка-квест: Куди піде зайчик?</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Comic Sans MS', 'Chalkboard SE', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
            color: #2d3748;
        }

        .game-container {
            background-color: rgba(255, 255, 255, 0.95);
            border-radius: 30px;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.12);
            max-width: 650px;
            width: 100%;
            padding: 35px 30px;
            text-align: center;
            border: 6px solid #fff;
            position: relative;
            overflow: hidden;
            transition: transform 0.3s ease;
        }

        .header-title {
            font-size: 1.5rem;
            color: #4a5568;
            margin-bottom: 15px;
            font-weight: bold;
            letter-spacing: 0.5px;
        }

        .step-badge {
            display: inline-block;
            background-color: #fefcbf;
            color: #975a16;
            padding: 6px 16px;
            border-radius: 20px;
            font-size: 0.95rem;
            font-weight: bold;
            margin-bottom: 20px;
            border: 2px solid #f6e05e;
        }

        .emoji-stage {
            font-size: 5.5rem;
            line-height: 1.2;
            margin: 15px 0 25px;
            padding: 20px;
            background: linear-gradient(180deg, #ebf8ff 0%, #e6fffa 100%);
            border-radius: 25px;
            border: 3px dashed #81e6d9;
            user-select: none;
            animation: bounceIn 0.6s ease;
        }

        .story-text {
            font-size: 1.35rem;
            line-height: 1.6;
            color: #2d3748;
            margin-bottom: 30px;
            padding: 0 10px;
            min-height: 105px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .choices-container {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .choice-btn {
            background: linear-gradient(135deg, #48bb78 0%, #38a169 100%);
            color: white;
            border: none;
            border-radius: 20px;
            padding: 18px 25px;
            font-size: 1.25rem;
            font-family: inherit;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 6px 0 #276749, 0 10px 15px rgba(0, 0, 0, 0.1);
            transition: all 0.15s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }

        .choice-btn:nth-child(2) {
            background: linear-gradient(135deg, #4299e1 0%, #3182ce 100%);
            box-shadow: 0 6px 0 #2b6cb0, 0 10px 15px rgba(0, 0, 0, 0.1);
        }

        .choice-btn:hover {
            transform: translateY(-2px);
            filter: brightness(1.05);
        }

        .choice-btn:active {
            transform: translateY(4px);
            box-shadow: 0 2px 0 #276749;
        }

        .choice-btn:nth-child(2):active {
            box-shadow: 0 2px 0 #2b6cb0;
        }

        .restart-btn {
            background: linear-gradient(135deg, #ed8936 0%, #dd6b20 100%);
            box-shadow: 0 6px 0 #9c4221, 0 10px 15px rgba(0, 0, 0, 0.1);
            margin-top: 10px;
        }

        .restart-btn:active {
            box-shadow: 0 2px 0 #9c4221;
        }

        @keyframes bounceIn {
            0% {
                opacity: 0;
                transform: scale(0.8);
            }
            60% {
                opacity: 1;
                transform: scale(1.05);
            }
            100% {
                transform: scale(1);
            }
        }

        .fade-in {
            animation: fadeIn 0.4s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @media (max-width: 480px) {
            .game-container {
                padding: 25px 20px;
            }
            .emoji-stage {
                font-size: 4rem;
                padding: 15px;
            }
            .story-text {
                font-size: 1.15rem;
            }
            .choice-btn {
                font-size: 1.1rem;
                padding: 15px 20px;
            }
        }
    </style>
</head>
<body>

    <div class="game-container">
        <div class="header-title">✨ Казка-квест: Куди піде зайчик? ✨</div>
        <div id="step-badge" class="step-badge">Крок 1 з 4</div>
        
        <div id="emoji-stage" class="emoji-stage">🐰🌲☀️</div>
        
        <div id="story-text" class="story-text">
            Завантаження казки...
        </div>
        
        <div id="choices-container" class="choices-container">
            <!-- Кнопки вибору з'являться тут -->
        </div>
    </div>

    <script>
        // Сюжетне дерево казки (4 кроки: Початок -> Поворот 1 -> Поворот 2 -> Добра фінальна розв'язка)
        const storyNodes = {
            start: {
                step: "Початок пригоди • Крок 1 з 4",
                emoji: "🐰🌲☀️",
                text: "Одного сонячного ранку маленьке Зайченя прокинулося на затишній галявині чарівного лісу. Воно потягнулося, поворушило вушками і вирішило вирушити на прогулянку, щоб знайти нових друзів. Куди ж воно пострибає спочатку?",
                choices: [
                    { text: "Піти до веселого струмочка 🌊", next: "stream" },
                    { text: "Зазирнути у старе дупло 🌳", next: "hollow" }
                ]
            },

            // ГІЛКА 1: СТРУМОЧОК
            stream: {
                step: "Пригода біля води • Крок 2 з 4",
                emoji: "🐰🌊🐸",
                text: "Струмочок весело дзюрчав, переливаючись на сонечку. На великому гладенькому камінці сиділо зелене Жабеня і сумно дивилося у воду, бо загубило свій улюблений листочок-човник. Як вчинить Зайченя?",
                choices: [
                    { text: "Допомогти знайти листочок 🍃", next: "stream_help" },
                    { text: "Запропонувати пострибати наперегони 🤸", next: "stream_race" }
                ]
            },
            stream_help: {
                step: "Добра справа • Крок 3 з 4",
                emoji: "🐰🍃⛵",
                text: "Зайченя швидко знайшло великий дубовий листочок під кущем і подарувало його Жабеняті. Радісне Жабеня посадило друга поруч, і вони разом попливли по струмочку до Малинової галявини. Що вони там зроблять?",
                choices: [
                    { text: "Назбирати солодких ягід для всіх 🍓", next: "end_berries" },
                    { text: "Влаштувати веселий лісовий концерт 🎶", next: "end_concert" }
                ]
            },
            stream_race: {
                step: "Веселі змагання • Крок 3 з 4",
                emoji: "🐰💨🐸",
                text: "Зайченя і Жабеня так весело стрибали вздовж берега, що розсмішили навіть сонного Бобра! Бобер виліз із хатинки та показав їм таємну стежку до Поляни сонячних зайчиків. Що друзі зроблять далі?",
                choices: [
                    { text: "Покликати інших звірят погратися 🦊", next: "end_play" },
                    { text: "Спекти разом морквяний пиріг 🥕", next: "end_pie" }
                ]
            },

            // ГІЛКА 2: ДУПЛО
            hollow: {
                step: "Таємниця дерева • Крок 2 з 4",
                emoji: "🐰🌳🐿️",
                text: "Зайченя обережно зазирнуло у велике дупло старого дуба. Там сиділо пухнасте Білченя і намагалося дотягнутися до високої гілки, де висів золотий горішок. Як Зайченя допоможе?",
                choices: [
                    { text: "Підсадити Білченя на спинку 🤝", next: "hollow_boost" },
                    { text: "Покликати на допомогу Їжачка 🦔", next: "hollow_hedgehog" }
                ]
            },
            hollow_boost: {
                step: "Командна робота • Крок 3 з 4",
                emoji: "🐿️✨🌰",
                text: "Зайченя підставило спинку, Білченя спритно підстрибнуло і дістало чарівний горішок! Коли горішок розкрився, з нього посипалися блискучі зірочки, що вказали шлях до Квіткового пагорба. Що зроблять друзі?",
                choices: [
                    { text: "Сплести віночки для лісових мешканців 🌼", next: "end_flowers" },
                    { text: "Влаштувати чаювання з медом та морквою 🍯", next: "end_tea" }
                ]
            },
            hollow_hedgehog: {
                step: "Вірні помічники • Крок 3 з 4",
                emoji: "🐰🦔🐿️",
                text: "Прибіг добрий Їжачок, і втрьох друзі легко струсили горішок прямо на м'який мох. Вони так здружилися, що вирішили разом прикрасити лісову галявину до свята Літа. Чим вони її прикрасять?",
                choices: [
                    { text: "Різнокольоровими лісовими ягодами та шишками 🍒", next: "end_berries" },
                    { text: "Чарівними світлячками та квітами ✨", next: "end_flowers" }
                ]
            },

            // ДОБРІ ФІНАЛЬНІ РОЗВ'ЯЗКИ (КРОК 4)
            end_berries: {
                step: "Щасливий фінал • Крок 4 з 4",
                emoji: "🐰🐸🐿️🍓",
                text: "Звірята зібрали цілий кошик солодкої малини та суниць і пригостили всіх мешканців лісу. Зайченя зрозуміло: коли ділишся радістю з друзями, світ навколо стає вдвічі смачнішим і добрішим! Кінець казки.",
                isEnd: true
            },
            end_concert: {
                step: "Щасливий фінал • Крок 4 з 4",
                emoji: "🐰🎶🐸🐦",
                text: "Жабеня заквакало басом, пташки підхопили мелодію, а Зайченя весело відбивало ритм лапками! Весь чарівний ліс танцював і радів, бо справжня дружба народжує найкращу музику. Кінець казки.",
                isEnd: true
            },
            end_play: {
                step: "Щасливий фінал • Крок 4 з 4",
                emoji: "🐰🦊🦔🎈",
                text: "На галявину збіглися Лисеня, Їжачок і Білченя — вони весь день грали в хованки та сміялися. Зайченя засинало ввечері щасливим, знаючи, що в цьому лісі в нього тепер багато вірних друзів! Кінець казки.",
                isEnd: true
            },
            end_pie: {
                step: "Щасливий фінал • Крок 4 з 4",
                emoji: "🐰🦫🥕🎂",
                text: "Друзі разом замісили тісто, додали солодкої моркви і спекли величезний ароматний пиріг. За одним столом зібрався весь ліс, адже разом будь-яка справа вдається на славу! Кінець казки.",
                isEnd: true
            },
            end_flowers: {
                step: "Щасливий фінал • Крок 4 з 4",
                emoji: "🐰🌼🐿️✨",
                text: "Галявина засяяла яскравими барвами, а кожен лісовий мешканець отримав у подарунок гарний віночок. Зайченя усміхнулося: творити красу й добро разом із друзями — найбільше диво! Кінець казки.",
                isEnd: true
            },
            end_tea: {
                step: "Щасливий фінал • Крок 4 з 4",
                emoji: "🐰🐿️🍯☕",
                text: "Друзі заварили запашний чай із м'яти, дістали солодкий мед і хрустку морквинку. Під теплими променями сонця вони довго розповідали історії, радіючи своїй новій міцній дружбі! Кінець казки.",
                isEnd: true
            }
        };

        // Елементи інтерфейсу
        const stepBadgeEl = document.getElementById('step-badge');
        const emojiStageEl = document.getElementById('emoji-stage');
        const storyTextEl = document.getElementById('story-text');
        const choicesContainerEl = document.getElementById('choices-container');

        // Функція відображення поточного кроку казки
        function renderNode(nodeKey) {
            const node = storyNodes[nodeKey];
            if (!node) return;

            // Оновлюємо індикатор кроку
            stepBadgeEl.textContent = node.step;

            // Перезапускаємо анімацію для емодзі-сцени
            emojiStageEl.style.animation = 'none';
            emojiStageEl.offsetHeight; // тригер перемальовування
            emojiStageEl.style.animation = 'bounceIn 0.6s ease';
            emojiStageEl.textContent = node.emoji;

            // Оновлюємо текст з плавною появою
            storyTextEl.classList.remove('fade-in');
            void storyTextEl.offsetWidth;
            storyTextEl.classList.add('fade-in');
            storyTextEl.textContent = node.text;

            // Очищаємо попередні кнопки
            choicesContainerEl.innerHTML = '';

            // Якщо це фінал — показуємо кнопку початку нової гри
            if (node.isEnd) {
                const restartBtn = document.createElement('button');
                restartBtn.className = 'choice-btn restart-btn fade-in';
                restartBtn.innerHTML = '🔄 Прочитати казку ще раз';
                restartBtn.onclick = () => renderNode('start');
                choicesContainerEl.appendChild(restartBtn);
            } else {
                // Інакше створюємо 2 кнопки вибору дій
                node.choices.forEach((choice, index) => {
                    const btn = document.createElement('button');
                    btn.className = 'choice-btn fade-in';
                    btn.style.animationDelay = `${index * 0.1}s`;
                    btn.textContent = choice.text;
                    btn.onclick = () => renderNode(choice.next);
                    choicesContainerEl.appendChild(btn);
                });
            }
        }

        // Запуск гри при завантаженні сторінки
        window.onload = () => {
            renderNode('start');
        };
    </script>
</body>
</html>
