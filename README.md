# prepositions-of-time--.[prepositions .html](https://github.com/user-attachments/files/23638562/prepositions.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Time Prepositions Game (IN, ON, AT, SINCE, FOR)</title>
    <!-- Include Tailwind CSS CDN for modern, responsive styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'primary': '#4f46e5', // Indigo 600
                        'secondary': '#f97316', // Orange 500
                        'accent': '#10b981', // Emerald 500
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                }
            }
        }
    </script>
    <style>
        /* Custom styles for the game */
        .tab-button.active {
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1), 0 1px 3px rgba(0, 0, 0, 0.08);
            transform: translateY(-2px);
            border-bottom: 4px solid var(--tw-color-secondary);
        }
        .draggable {
            cursor: grab;
            transition: transform 0.2s;
            /* Ensure draggable elements are visible and easy to select */
            z-index: 10; 
        }
        .dropzone {
            border: 2px dashed #9ca3af;
            min-height: 4rem;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 0.5rem;
            border-radius: 0.5rem;
            transition: border-color 0.2s, background-color 0.2s;
            /* Ensure the dropped preposition is centered */
            position: relative;
        }
        .dropzone.drag-over {
            border-color: #f97316;
            background-color: #fff7ed; /* Orange 50 */
        }
        /* Class for the modal feedback message */
        .feedback-modal {
            transition: opacity 0.3s ease-in-out;
        }
    </style>
</head>
<body class="bg-gray-50 min-h-screen p-4 sm:p-8 font-sans">

    <!-- Main Container -->
    <div class="max-w-4xl mx-auto bg-white shadow-2xl rounded-xl overflow-hidden">

        <!-- Header -->
        <header class="bg-primary p-6 text-white text-center rounded-t-xl">
            <h1 class="text-3xl sm:text-4xl font-extrabold mb-1">The Time Master ⏰</h1>
            <p class="text-lg opacity-90">Master Time Prepositions (IN, ON, AT, SINCE, FOR) with interactive games!</p>
        </header>

        <!-- Navigation Bar -->
        <nav class="flex justify-around bg-gray-100 p-2 sm:p-4 border-b border-gray-200">
            <button id="tab-btn-rules" onclick="showTab('rules')" class="tab-button active flex-1 text-center py-3 px-2 mx-1 rounded-lg text-primary hover:bg-primary hover:text-white transition duration-300 font-semibold text-sm sm:text-base border-b-4 border-secondary bg-white">
                📚 Rules
            </button>
            <button id="tab-btn-match" onclick="showTab('match')" class="tab-button flex-1 text-center py-3 px-2 mx-1 rounded-lg text-primary hover:bg-primary hover:text-white transition duration-300 font-semibold text-sm sm:text-base">
                🕹️ Game 1: Match
            </button>
            <button id="tab-btn-quiz" onclick="showTab('quiz')" class="tab-button flex-1 text-center py-3 px-2 mx-1 rounded-lg text-primary hover:bg-primary hover:text-white transition duration-300 font-semibold text-sm sm:text-base">
                🧠 Game 2: Quiz
            </button>
        </nav>

        <!-- Tab Content -->
        <main class="p-4 sm:p-8">

            <!-- Tab 1: Rules and Explanation -->
            <section id="tab-rules" class="tab-content">
                <h2 class="text-2xl font-bold text-primary mb-4 border-b pb-2">Quick Prepositions Guide (IN, ON, AT, SINCE, FOR)</h2>
                <div class="grid md:grid-cols-5 gap-6">

                    <!-- IN -->
                    <div class="bg-indigo-50 p-4 rounded-lg shadow-md col-span-1">
                        <h3 class="text-xl font-bold text-primary mb-2">IN (Large Periods)</h3>
                        <ul class="list-disc ml-5 space-y-1 text-gray-700 text-sm">
                            <li>**Months/Seasons:** <span class="font-medium">in June</span>, in Winter.</li>
                            <li>**Years/Centuries:** <span class="font-medium">in 2025</span>, in the 18th century.</li>
                            <li>**Parts of Day:** <span class="font-medium">in the morning</span> (but *at night*).</li>
                        </ul>
                    </div>

                    <!-- ON -->
                    <div class="bg-orange-50 p-4 rounded-lg shadow-md col-span-1">
                        <h3 class="text-xl font-bold text-secondary mb-2">ON (Specific Days/Dates)</h3>
                        <ul class="list-disc ml-5 space-y-1 text-gray-700 text-sm">
                            <li>**Days:** <span class="font-medium">on Monday</span>, on Friday.</li>
                            <li>**Full Dates:** <span class="font-medium">on June 14th</span>, on Oct. 31st.</li>
                            <li>**Holidays with "Day":** <span class="font-medium">on Christmas Day</span>.</li>
                        </ul>
                    </div>

                    <!-- AT -->
                    <div class="bg-emerald-50 p-4 rounded-lg shadow-md col-span-1">
                        <h3 class="text-xl font-bold text-accent mb-2">AT (Specific Points)</h3>
                        <ul class="list-disc ml-5 space-y-1 text-gray-700 text-sm">
                            <li>**Clock Time:** <span class="font-medium">at 7:30 pm</span>, at noon.</li>
                            <li>**Specific Moments:** <span class="font-medium">at midnight</span>, at sunrise.</li>
                            <li>**Holidays:** <span class="font-medium">at Christmas</span> (without "Day").</li>
                        </ul>
                    </div>

                    <!-- SINCE -->
                    <div class="bg-red-50 p-4 rounded-lg shadow-md col-span-1">
                        <h3 class="text-xl font-bold text-red-600 mb-2">SINCE (Starting Point)</h3>
                        <ul class="list-disc ml-5 space-y-1 text-gray-700 text-sm">
                            <li>**Definition:** Marks the beginning of a period up to now.</li>
                            <li>**Usage:** Always with a *specific* point in the past.</li>
                            <li>**Examples:** <span class="font-medium">since 2010</span>, since last Tuesday.</li>
                        </ul>
                    </div>
                    
                    <!-- FOR -->
                    <div class="bg-yellow-50 p-4 rounded-lg shadow-md col-span-1">
                        <h3 class="text-xl font-bold text-yellow-700 mb-2">FOR (Duration)</h3>
                        <ul class="list-disc ml-5 space-y-1 text-gray-700 text-sm">
                            <li>**Definition:** Expresses the length of time.</li>
                            <li>**Usage:** Always with a *period* of time/duration.</li>
                            <li>**Examples:** <span class="font-medium">for three weeks</span>, for a long time.</li>
                        </ul>
                    </div>

                </div>
                <div class="mt-6 p-4 bg-yellow-100 border-l-4 border-yellow-500 text-yellow-800 rounded-lg">
                    💡 **Tip!** IN, ON, AT are often used for general time. SINCE and FOR are used exclusively with perfect tenses (e.g., Present Perfect Continuous).
                </div>
            </section>

            <!-- Tab 2: Matching Game (Match) -->
            <section id="tab-match" class="tab-content hidden">
                <h2 class="text-2xl font-bold text-secondary mb-4 border-b pb-2">Game 1: Drag and Match! (10 Sentences)</h2>
                <p class="mb-4 text-gray-600">Drag the blue preposition to the correct gray time phrase. You need 10 matches total to finish!</p>

                <div class="flex flex-wrap justify-center gap-4 mb-8" id="match-draggables">
                    <!-- Draggable prepositions will be generated here by JS -->
                </div>

                <div id="match-dropzones" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
                    <!-- Dropzones will be generated here by JS -->
                </div>

                <div class="flex justify-center mt-8">
                    <button onclick="checkMatchGame()" class="bg-accent text-white py-3 px-8 rounded-full font-bold text-lg hover:bg-green-600 transition duration-300 shadow-lg">
                        Check Answers
                    </button>
                    <button onclick="resetMatchGame()" class="bg-gray-300 text-gray-800 py-3 px-6 rounded-full font-bold text-lg hover:bg-gray-400 transition duration-300 ml-4">
                        Reset Game
                    </button>
                </div>
                <div id="match-feedback" class="mt-4 text-center font-semibold text-xl"></div>
            </section>

            <!-- Tab 3: Quiz Game (Quiz) -->
            <section id="tab-quiz" class="tab-content hidden">
                <h2 class="text-2xl font-bold text-accent mb-4 border-b pb-2">Game 2: Test Your Knowledge! (10 Questions)</h2>
                <p class="mb-6 text-gray-600">Select the correct preposition (IN, ON, AT, SINCE, or FOR) for each sentence.</p>

                <div id="quiz-container" class="space-y-6">
                    <!-- Quiz questions will be generated here by JS -->
                </div>

                <div class="flex justify-center mt-8">
                    <button onclick="checkQuiz()" class="bg-primary text-white py-3 px-8 rounded-full font-bold text-lg hover:bg-indigo-600 transition duration-300 shadow-lg">
                        Finish Quiz
                    </button>
                </div>
                <div id="quiz-results" class="mt-4 p-4 bg-gray-100 rounded-lg hidden">
                    <h3 class="text-xl font-bold text-center mb-2">Your Score: <span id="quiz-score" class="text-secondary">0/0</span></h3>
                    <p id="quiz-summary" class="text-center text-gray-700"></p>
                </div>
            </section>

        </main>
    </div>

    <!-- Feedback Modal (Replaces alert()) -->
    <div id="feedback-modal" class="fixed inset-0 bg-gray-900 bg-opacity-75 flex items-center justify-center p-4 z-50 feedback-modal opacity-0 pointer-events-none" aria-modal="true" role="dialog">
        <div class="bg-white rounded-xl p-6 w-full max-w-sm shadow-2xl transform scale-95 transition-transform duration-300" id="modal-content-container">
            <div class="flex justify-between items-center border-b pb-3 mb-4">
                <h3 class="text-2xl font-bold text-primary" id="modal-title">Result!</h3>
                <button onclick="closeModal()" class="text-gray-400 hover:text-gray-600 text-3xl leading-none">&times;</button>
            </div>
            <p id="modal-message" class="text-lg text-gray-700 mb-6">Test message.</p>
            <div class="flex justify-end">
                <button onclick="closeModal()" class="bg-primary text-white py-2 px-6 rounded-full font-semibold hover:bg-indigo-600">OK</button>
            </div>
        </div>
    </div>


    <!-- JavaScript Logic -->
    <script>
        // --- TAB FUNCTIONALITY ---
        function showTab(tabName) {
            // Hide all tab contents
            document.querySelectorAll('.tab-content').forEach(tab => {
                tab.classList.add('hidden');
            });

            // Deactivate all tab buttons
            document.querySelectorAll('.tab-button').forEach(btn => {
                btn.classList.remove('active');
                btn.style.borderBottom = ''; 
                btn.classList.remove('bg-white'); 
            });

            // Show selected tab content
            document.getElementById(`tab-${tabName}`).classList.remove('hidden');

            // Activate selected tab button
            const activeBtn = document.getElementById(`tab-btn-${tabName}`);
            activeBtn.classList.add('active');
            activeBtn.classList.add('bg-white'); 
        }

        // --- MODAL FUNCTIONALITY ---
        const modal = document.getElementById('feedback-modal');
        const modalMessage = document.getElementById('modal-message');
        const modalTitle = document.getElementById('modal-title');
        const modalContainer = document.getElementById('modal-content-container');

        function showModal(title, message, isSuccess = true) {
            modalTitle.textContent = title;
            modalMessage.innerHTML = message;
            
            // Dynamic modal styling based on success/failure
            const actionButton = modalContainer.querySelector('button');
            
            actionButton.classList.remove('bg-secondary', 'hover:bg-red-600', 'bg-primary', 'hover:bg-indigo-600');
            modalTitle.classList.remove('text-secondary', 'text-primary');

            if (isSuccess) {
                modalTitle.classList.add('text-primary');
                actionButton.classList.add('bg-primary', 'hover:bg-indigo-600');
            } else {
                modalTitle.classList.add('text-secondary');
                actionButton.classList.add('bg-secondary', 'hover:bg-red-600');
            }

            modal.classList.remove('opacity-0', 'pointer-events-none');
            modalContainer.classList.remove('scale-95');
            modalContainer.classList.add('scale-100');
        }

        function closeModal() {
            modal.classList.add('opacity-0', 'pointer-events-none');
            modalContainer.classList.remove('scale-100');
            modalContainer.classList.add('scale-95');
        }

        // --- GAME 1: MATCHING (DRAG AND DROP) ---

        // 10 sentences using IN, ON, AT, SINCE, and FOR (2 of each)
        const matchData = [
            // AT (2)
            { id: 1, preposition: 'AT', phrase: '7:00 PM', correct: 'AT' },
            { id: 2, preposition: 'AT', phrase: 'midnight', correct: 'AT' },
            // ON (2)
            { id: 3, preposition: 'ON', phrase: 'Tuesday', correct: 'ON' },
            { id: 4, preposition: 'ON', phrase: 'July 4th', correct: 'ON' },
            // IN (2)
            { id: 5, preposition: 'IN', phrase: 'June', correct: 'IN' },
            { id: 6, preposition: 'IN', phrase: 'the 20th century', correct: 'IN' },
            // SINCE (2) - Start Point
            { id: 7, preposition: 'SINCE', phrase: '2010', correct: 'SINCE' },
            { id: 8, preposition: 'SINCE', phrase: 'last Monday', correct: 'SINCE' },
            // FOR (2) - Duration
            { id: 9, preposition: 'FOR', phrase: 'three weeks', correct: 'FOR' },
            { id: 10, preposition: 'FOR', phrase: 'a long time', correct: 'FOR' },
        ];

        let currentMatches = {}; // To track which preposition is in which dropzone

        function generateMatchElements() {
            const draggablesContainer = document.getElementById('match-draggables');
            const dropzonesContainer = document.getElementById('match-dropzones');
            draggablesContainer.innerHTML = '';
            dropzonesContainer.innerHTML = '';
            currentMatches = {};

            // 1. Generate Draggable Prepositions
            const prepositions = [...new Set(matchData.map(item => item.preposition))].sort(() => Math.random() - 0.5);
            
            // We need 10 draggable items total, 2 of each: AT, ON, IN, SINCE, FOR
            const prepCounts = { 'AT': 2, 'ON': 2, 'IN': 2, 'SINCE': 2, 'FOR': 2 };

            prepositions.forEach((prep) => {
                let count = prepCounts[prep] || 0; 
                for (let i = 0; i < count; i++) {
                    const prepElement = document.createElement('div');
                    prepElement.id = `drag-${prep}-${i}`;
                    prepElement.className = 'draggable bg-primary text-white p-3 rounded-full shadow-md font-bold text-lg min-w-[5rem] text-center';
                    prepElement.textContent = prep;
                    prepElement.setAttribute('draggable', true);
                    prepElement.dataset.preposition = prep;
                    prepElement.addEventListener('dragstart', handleDragStart);
                    draggablesContainer.appendChild(prepElement);
                }
            });

            // 2. Generate Time Dropzones
            // Shuffle the dropzones
            const shuffledMatchData = matchData.sort(() => Math.random() - 0.5);

            shuffledMatchData.forEach(item => {
                const dropzoneWrapper = document.createElement('div');
                // Updated grid to handle 10 items better (now 3 columns)
                dropzoneWrapper.className = 'flex flex-col space-y-2'; 
                dropzoneWrapper.dataset.correctPrep = item.correct;
                dropzoneWrapper.id = `dropzone-wrapper-${item.id}`;

                const phraseElement = document.createElement('p');
                phraseElement.className = 'text-base font-medium text-gray-800 bg-gray-200 p-3 rounded-lg flex-1';
                phraseElement.innerHTML = `<span class="text-secondary font-extrabold mr-1">...</span> ${item.phrase}`;

                const dropzoneElement = document.createElement('div');
                dropzoneElement.className = 'dropzone';
                dropzoneElement.dataset.id = item.id;
                dropzoneElement.addEventListener('dragover', handleDragOver);
                dropzoneElement.addEventListener('dragleave', handleDragLeave);
                dropzoneElement.addEventListener('drop', handleDrop);

                // Group phrase and dropzone for better layout
                const contentDiv = document.createElement('div');
                contentDiv.className = 'flex flex-row items-center space-x-3';
                contentDiv.appendChild(dropzoneElement);
                contentDiv.appendChild(phraseElement);

                dropzoneWrapper.appendChild(contentDiv);
                dropzonesContainer.appendChild(dropzoneWrapper);
            });
            document.getElementById('match-feedback').textContent = '';
        }

        // Drag and Drop Event Listeners
        let draggedElement = null;

        function handleDragStart(e) {
            draggedElement = e.target;
            e.dataTransfer.setData('text/plain', e.target.dataset.preposition);
            setTimeout(() => e.target.classList.add('opacity-50'), 0);
        }

        function handleDragOver(e) {
            e.preventDefault(); // Allows the drop
            e.currentTarget.classList.add('drag-over');
        }

        function handleDragLeave(e) {
            e.currentTarget.classList.remove('drag-over');
        }

        function handleDrop(e) {
            e.preventDefault();
            e.currentTarget.classList.remove('drag-over');

            const dropzone = e.currentTarget;
            const dropzoneId = dropzone.dataset.id;

            // 1. If dropzone already has a preposition, move it back to the draggable container
            if (dropzone.children.length > 0) {
                const currentPrep = dropzone.children[0];
                document.getElementById('match-draggables').appendChild(currentPrep);
                delete currentMatches[dropzoneId];
                currentPrep.classList.remove('opacity-0'); // Restore visibility
                // Restore original size/style
                currentPrep.classList.remove('min-w-[4rem]', 'text-base', 'py-2');
                currentPrep.classList.add('min-w-[5rem]', 'text-lg', 'py-3');
            }

            // 2. Move the new preposition to the dropzone
            dropzone.appendChild(draggedElement);
            draggedElement.classList.remove('opacity-50');
            
            // Adjust the style of the placed item to fit better in the dropzone 
            draggedElement.classList.remove('min-w-[5rem]', 'text-lg', 'py-3');
            draggedElement.classList.add('min-w-[4rem]', 'text-base', 'py-2');
            
            // 3. Register the new position
            currentMatches[dropzoneId] = draggedElement.dataset.preposition;
        }

        function checkMatchGame() {
            let correctCount = 0;
            const dropzoneWrappers = document.querySelectorAll('#match-dropzones > div');
            
            dropzoneWrappers.forEach(wrapper => {
                const dropzone = wrapper.querySelector('.dropzone');
                const correctPrep = wrapper.dataset.correctPrep;
                const dropzoneId = dropzone.dataset.id;
                const placedPrep = currentMatches[dropzoneId];
                
                // Clear previous styles
                wrapper.classList.remove('bg-red-100', 'bg-green-100');

                if (placedPrep) {
                    if (placedPrep === correctPrep) {
                        correctCount++;
                        wrapper.classList.add('bg-green-100');
                    } else {
                        wrapper.classList.add('bg-red-100');
                    }
                } else {
                    wrapper.classList.add('bg-red-100'); // Mark as incorrect if empty
                }
            });

            const feedback = document.getElementById('match-feedback');
            const totalItems = dropzoneWrappers.length;
            const message = `You got ${correctCount} out of ${totalItems} correct!`;
            
            feedback.textContent = message;
            feedback.classList.remove('text-red-600', 'text-green-600');
            feedback.classList.add(correctCount === totalItems ? 'text-green-600' : 'text-red-600');

            if (correctCount === totalItems) {
                showModal('Congratulations!', 'You matched all the prepositions correctly! You are a Time Master.', true);
            } else {
                 showModal('Keep Trying', `You still have ${totalItems - correctCount} prepositions left. Review your answers marked in red.`, false);
            }
        }

        function resetMatchGame() {
            generateMatchElements(); // Regenerate all elements
            document.getElementById('match-feedback').textContent = '';
            document.querySelectorAll('#match-dropzones > div').forEach(wrapper => {
                wrapper.classList.remove('bg-red-100', 'bg-green-100');
            });
            showModal('Game Reset', 'The draggable elements and dropzones have been reset. Start again!', true);
        }

        // --- GAME 2: QUIZ (TRIVIA) ---

        // 10 questions using IN, ON, AT, SINCE, and FOR
        const quizQuestions = [
            {
                question: "The shop closes early ___ Christmas Eve.",
                options: ["in", "on", "at", "since", "for"],
                answer: "on"
            },
            {
                question: "The children play outside ___ the summer.",
                options: ["in", "on", "at", "since", "for"],
                answer: "in"
            },
            {
                question: "We'll see the fireworks display ___ 11:30 PM.",
                options: ["in", "on", "at", "since", "for"],
                answer: "at"
            },
            {
                question: "I usually wake up early ___ the morning.",
                options: ["in", "on", "at", "since", "for"],
                answer: "in"
            },
            {
                question: "She left for her trip ___ Monday.",
                options: ["in", "on", "at", "since", "for"],
                answer: "on"
            },
            {
                question: "The meeting is scheduled ___ noon.",
                options: ["in", "on", "at", "since", "for"],
                answer: "at"
            },
            {
                question: "He has been working on this project ___ two years.",
                options: ["in", "on", "at", "since", "for"],
                answer: "for"
            },
            {
                question: "They have lived in the city ___ they were children.",
                options: ["in", "on", "at", "since", "for"],
                answer: "since"
            },
            {
                question: "We haven't spoken ___ last December.",
                options: ["in", "on", "at", "since", "for"],
                answer: "since"
            },
             {
                question: "The conference lasted ___ three days.",
                options: ["in", "on", "at", "since", "for"],
                answer: "for"
            }
        ];

        function generateQuiz() {
            const container = document.getElementById('quiz-container');
            container.innerHTML = '';
            document.getElementById('quiz-results').classList.add('hidden');

            quizQuestions.forEach((q, index) => {
                const questionElement = document.createElement('div');
                questionElement.className = 'bg-white p-5 rounded-xl shadow-lg border border-gray-200';
                // Create a single array of unique options for the current question
                const uniqueOptions = [...new Set(q.options)]; 
                
                questionElement.innerHTML = `
                    <p class="text-lg font-semibold mb-3 text-gray-800">${index + 1}. ${q.question.replace('___', '<span class="text-secondary font-extrabold">___</span>')}</p>
                    <div class="flex flex-wrap gap-2" data-answer="${q.answer}" data-question-index="${index}">
                        ${uniqueOptions.map(option => `
                            <button 
                                class="quiz-option bg-gray-100 text-gray-800 py-2 px-4 rounded-full font-medium hover:bg-gray-200 transition duration-150 border border-gray-300"
                                onclick="selectOption(this, ${index})"
                                data-value="${option}"
                            >
                                ${option.toUpperCase()}
                            </button>
                        `).join('')}
                    </div>
                    <div class="feedback-msg mt-3 font-medium hidden"></div>
                `;
                container.appendChild(questionElement);
            });
        }

        function selectOption(button, questionIndex) {
            const optionsDiv = button.closest('[data-answer]');
            const allOptions = optionsDiv.querySelectorAll('.quiz-option');
            
            // Remove previous selection styles and feedback
            allOptions.forEach(opt => {
                opt.classList.remove('bg-primary', 'bg-accent', 'bg-secondary', 'text-white', 'border-4', 'border-primary', 'border-accent', 'border-secondary');
                opt.classList.add('bg-gray-100', 'text-gray-800', 'border-gray-300');
            });
            optionsDiv.closest('div').querySelector('.feedback-msg').classList.add('hidden');

            // Apply selection style
            button.classList.remove('bg-gray-100', 'text-gray-800');
            button.classList.add('bg-primary', 'text-white');
            
            // Save the selection
            optionsDiv.dataset.selected = button.dataset.value;
        }

        function checkQuiz() {
            let score = 0;
            const totalQuestions = quizQuestions.length;
            const containers = document.querySelectorAll('#quiz-container > div');

            containers.forEach(container => {
                const optionsDiv = container.querySelector('[data-answer]');
                const correctAnswer = optionsDiv.dataset.answer;
                const selectedAnswer = optionsDiv.dataset.selected;
                const feedbackMsg = container.querySelector('.feedback-msg');
                const allOptions = optionsDiv.querySelectorAll('.quiz-option');

                // Show feedback message
                feedbackMsg.classList.remove('hidden');
                feedbackMsg.classList.remove('text-green-600', 'text-red-600');
                
                // Clear all button styles
                allOptions.forEach(opt => {
                    opt.classList.remove('bg-primary', 'text-white', 'border-4', 'border-red-500', 'border-green-500', 'bg-secondary', 'bg-accent');
                    opt.classList.add('bg-gray-100', 'text-gray-800');
                });

                if (selectedAnswer) {
                    if (selectedAnswer === correctAnswer) {
                        score++;
                        feedbackMsg.textContent = 'Correct!';
                        feedbackMsg.classList.add('text-green-600');
                        // Highlight the correct option
                        allOptions.forEach(opt => {
                             if (opt.dataset.value === correctAnswer) {
                                opt.classList.remove('bg-gray-100', 'text-gray-800');
                                opt.classList.add('bg-accent', 'text-white', 'border-4', 'border-green-500');
                            }
                        });

                    } else {
                        feedbackMsg.textContent = `Incorrect. The correct answer is "${correctAnswer.toUpperCase()}".`;
                        feedbackMsg.classList.add('text-red-600');
                        // Highlight the incorrect selection (red) and the correct one (green)
                         allOptions.forEach(opt => {
                             if (opt.dataset.value === selectedAnswer) {
                                opt.classList.remove('bg-primary', 'text-white', 'bg-gray-100', 'text-gray-800');
                                opt.classList.add('bg-secondary', 'text-white', 'border-4', 'border-red-500');
                            }
                            if (opt.dataset.value === correctAnswer) {
                                opt.classList.remove('bg-gray-100', 'text-gray-800');
                                opt.classList.add('bg-accent', 'text-white', 'border-4', 'border-green-500');
                            }
                        });
                    }
                } else {
                    feedbackMsg.textContent = `You didn't answer. The correct answer is "${correctAnswer.toUpperCase()}".`;
                    feedbackMsg.classList.add('text-red-600');
                     // Highlight the correct option
                     allOptions.forEach(opt => {
                        if (opt.dataset.value === correctAnswer) {
                            opt.classList.remove('bg-gray-100', 'text-gray-800');
                            opt.classList.add('bg-accent', 'text-white', 'border-4', 'border-green-500');
                        }
                    });
                }
            });

            // Update results summary
            document.getElementById('quiz-score').textContent = `${score}/${totalQuestions}`;
            const summaryText = document.getElementById('quiz-summary');
            document.getElementById('quiz-results').classList.remove('hidden');

            let finalMessage = '';
            if (score === totalQuestions) {
                finalMessage = 'Congratulations! You have an excellent command of all the prepositions.';
            } else if (score >= totalQuestions / 2) {
                finalMessage = 'Good job! You are very close to perfection. Review the incorrect answers.';
            } else {
                finalMessage = 'Keep practicing. I recommend you go back to the "Rules" tab to review IN, ON, AT, SINCE, and FOR.';
            }
            summaryText.textContent = finalMessage;
            
            showModal('Quiz Finished', `You got ${score} out of ${totalQuestions} correct answers. ${finalMessage}`, score === totalQuestions);
        }

        // Initialization when the page loads
        window.onload = function() {
            // Generate game content
            generateMatchElements();
            generateQuiz();

            // Ensure the Rules tab is active initially
            showTab('rules'); 
        };
    </script>
</body>
</html>
