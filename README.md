<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mindful AI</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
        }
        .chat-container {
            height: calc(100vh - 12rem); /* Full height minus footer and header */
            overflow-y: auto;
            scroll-behavior: smooth;
        }
        .message-box {
            max-width: 80%;
            border-radius: 1.25rem;
            padding: 0.75rem 1.25rem;
        }
        .hidden-page {
            display: none;
        }
    </style>
</head>
<body class="flex items-center justify-center min-h-screen bg-gray-100 p-4">

    <!-- Home Page -->
    <div id="home-page" class="w-full max-w-lg flex flex-col items-center text-center p-8 bg-white rounded-3xl shadow-2xl transition-opacity duration-500">
        <h1 class="text-4xl font-extrabold text-blue-800 mb-4">Mindful AI</h1>
        <p class="text-xl text-gray-700 mb-6">Your supportive companion for mental well-being.</p>
        <div class="w-32 h-32 mb-8 flex items-center justify-center">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="w-full h-full text-blue-400">
                <path fill-rule="evenodd" d="M12 2.25c-5.385 0-9.75 4.365-9.75 9.75s4.365 9.75 9.75 9.75 9.75-4.365 9.75-9.75S17.385 2.25 12 2.25zM12.75 6a.75.75 0 00-1.5 0v6l2.25 2.25a.75.75 0 101.06-1.06L12.75 12V6z" clip-rule="evenodd" />
            </svg>
        </div>
        <p class="text-base text-gray-500 mb-8">This is a prototype of an AI chatbot designed to offer a safe space for you to express your feelings and explore self-care ideas. It is not a substitute for professional help.</p>
        <button id="start-chat-btn" class="bg-blue-600 text-white font-semibold py-3 px-8 rounded-full shadow-lg hover:bg-blue-700 transition duration-300 transform hover:scale-105">
            Enter Chat
        </button>
    </div>

    <!-- Chat Interface -->
    <div id="chat-interface" class="bg-white rounded-3xl shadow-2xl w-full max-w-lg flex-col h-[80vh] hidden-page">
        <!-- Navigation Bar -->
        <nav class="bg-blue-600 p-4 rounded-t-3xl flex justify-around">
            <a href="#" id="history-link" class="text-white text-sm font-semibold hover:underline">Chat History</a>
            <a href="#" id="home-link" class="text-white text-sm font-semibold hover:underline">Home</a>
            <a href="#" id="contact-link" class="text-white text-sm font-semibold hover:underline">Contact</a>
        </nav>

        <!-- Chat Header -->
        <div class="bg-white p-4 sm:p-6 border-b border-gray-200 flex items-center justify-between">
            <div class="flex items-center">
                <div class="w-12 h-12 sm:w-16 sm:h-16 rounded-full bg-blue-100 flex items-center justify-center text-blue-500 text-3xl font-bold">
                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="w-8 h-8 sm:w-10 sm:h-10">
                        <path fill-rule="evenodd" d="M12 2.25c-5.385 0-9.75 4.365-9.75 9.75s4.365 9.75 9.75 9.75 9.75-4.365 9.75-9.75S17.385 2.25 12 2.25zM12.75 6a.75.75 0 00-1.5 0v6l2.25 2.25a.75.75 0 101.06-1.06L12.75 12V6z" clip-rule="evenodd" />
                    </svg>
                </div>
                <div class="ml-4">
                    <div class="font-bold text-lg sm:text-xl text-gray-800">Mindful AI</div>
                    <div class="text-green-500 text-sm">Online</div>
                </div>
            </div>
            <!-- Crisis button -->
            <button onclick="showCrisisInfo()" class="bg-red-500 text-white font-semibold py-2 px-4 rounded-full shadow-lg hover:bg-red-600 transition duration-300">
                Crisis
            </button>
        </div>

        <!-- Chat messages container -->
        <div id="chat-messages" class="chat-container flex-grow p-4 sm:p-6 space-y-4 bg-gray-50 overflow-y-auto">
            <!-- Initial chatbot message -->
            <div class="flex justify-start">
                <div class="message-box bg-blue-50 text-gray-800 shadow-md">
                    <p>Hello. I am Mindful AI, a prototype for a supportive AI assistant. I'm here to listen without judgment. How are you feeling today?</p>
                </div>
            </div>
        </div>

        <!-- Chat input area -->
        <div class="p-4 sm:p-6 border-t border-gray-200 bg-white rounded-b-3xl flex items-center space-x-4">
            <textarea id="user-input" rows="1" class="flex-grow resize-none overflow-hidden bg-gray-100 rounded-3xl p-3 sm:p-4 text-gray-700 focus:outline-none focus:ring-2 focus:ring-blue-500 transition duration-200" placeholder="Type your message..."></textarea>
            <button id="send-btn" class="bg-blue-600 text-white w-12 h-12 rounded-full flex items-center justify-center shadow-lg hover:bg-blue-700 transition duration-300">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="w-6 h-6 transform rotate-90">
                    <path d="M3.478 2.405a.75.75 0 00-.926.94l2.432 7.945a.75.75 0 00.926.94l1.386-.395 5.564 3.993a.75.75 0 00.861-1.127l-5.564-3.993 1.386-.395c.571-.163 1.135-.291 1.68-.38l-2.432 7.945a.75.75 0 00.926.94L20.59 12.38a.75.75 0 000-1.385l-17.112-7.85z" />
                </svg>
            </button>
        </div>
    </div>

    <!-- Crisis Information Modal -->
    <div id="crisis-modal" class="fixed inset-0 bg-gray-800 bg-opacity-75 hidden items-center justify-center p-4">
        <div class="bg-white rounded-3xl p-6 sm:p-8 w-full max-w-sm text-center shadow-2xl">
            <div class="text-2xl font-bold text-red-600 mb-4">Immediate Help</div>
            <p class="text-gray-700 mb-6">If you are in immediate danger or need urgent help, please contact a professional right away.</p>
            <a href="https://988lifeline.org/" target="_blank" class="block bg-red-500 text-white font-semibold py-3 px-6 rounded-full mb-3 shadow-lg hover:bg-red-600 transition duration-300">
                Call or Text 988
            </a>
            <p class="text-xs text-gray-500">In the U.S. and Canada, 988 is the Suicide & Crisis Lifeline.</p>
            <button onclick="hideCrisisInfo()" class="mt-6 text-gray-500 hover:text-gray-700 transition duration-200">
                Close
            </button>
        </div>
    </div>

    <script>
        const homePage = document.getElementById('home-page');
        const chatInterface = document.getElementById('chat-interface');
        const startChatBtn = document.getElementById('start-chat-btn');
        const chatMessages = document.getElementById('chat-messages');
        const userInput = document.getElementById('user-input');
        const sendBtn = document.getElementById('send-btn');
        const crisisModal = document.getElementById('crisis-modal');
        const homeLink = document.getElementById('home-link');

        // Function to switch to the chat interface
        function showChatInterface() {
            homePage.classList.add('hidden-page');
            chatInterface.classList.remove('hidden-page');
            chatInterface.classList.add('flex');
        }

        // Function to switch to the home page
        function showHomePage() {
            homePage.classList.remove('hidden-page');
            chatInterface.classList.add('hidden-page');
        }

        // Function to show the crisis modal
        function showCrisisInfo() {
            crisisModal.style.display = 'flex';
        }

        // Function to hide the crisis modal
        function hideCrisisInfo() {
            crisisModal.style.display = 'none';
        }

        /**
         * Adds a message to the chat interface.
         * @param {string} text - The message content.
         * @param {string} sender - 'user' or 'ai'.
         */
        function addMessage(text, sender) {
            const messageDiv = document.createElement('div');
            messageDiv.classList.add('flex', sender === 'user' ? 'justify-end' : 'justify-start');
            messageDiv.innerHTML = `
                <div class="message-box text-sm sm:text-base shadow-lg
                    ${sender === 'user' ? 'bg-blue-500 text-white' : 'bg-gray-200 text-gray-800'}">
                    ${text}
                </div>
            `;
            chatMessages.appendChild(messageDiv);
            chatMessages.scrollTop = chatMessages.scrollHeight; // Auto-scroll to the bottom
        }

        /**
         * Simulates a typing indicator for the AI.
         */
        function showTypingIndicator() {
            const typingDiv = document.createElement('div');
            typingDiv.id = 'typing-indicator';
            typingDiv.classList.add('flex', 'justify-start');
            typingDiv.innerHTML = `
                <div class="message-box bg-gray-200 text-gray-500 italic">
                    <span class="animate-pulse">Mindful AI is typing...</span>
                </div>
            `;
            chatMessages.appendChild(typingDiv);
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }

        /**
         * Removes the typing indicator.
         */
        function removeTypingIndicator() {
            const typingIndicator = document.getElementById('typing-indicator');
            if (typingIndicator) {
                typingIndicator.remove();
            }
        }

        /**
         * Calls the Gemini API to get a response from the AI.
         * @param {string} userMessage - The user's input.
         */
        async function getAiResponse(userMessage) {
            showTypingIndicator(); // Show typing indicator

            // The persona prompt for the chatbot, designed to be supportive and non-diagnostic.
            const personaPrompt = `
                You are a kind, empathetic, and supportive AI chatbot designed for a mental health support prototype. Your purpose is to listen, validate feelings, and provide general, non-diagnostic support. You are not a medical professional. Do not give any medical advice or diagnoses. Always encourage the user to seek help from a qualified professional if their needs are beyond your scope.

                Your persona is that of a calm, compassionate, and understanding friend. Respond in a friendly and conversational tone.

                User message: "${userMessage}"

                Your supportive and empathetic response:
            `;

            let chatHistory = [];
            chatHistory.push({ role: "user", parts: [{ text: personaPrompt }] });

            const payload = { contents: chatHistory };
            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;

            try {
                // Use exponential backoff for retries
                let response;
                let retries = 0;
                const maxRetries = 5;
                let delay = 1000; // 1 second

                while (retries < maxRetries) {
                    response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });

                    if (response.ok) {
                        break;
                    }

                    console.error(`Attempt ${retries + 1} failed with status: ${response.status}. Retrying in ${delay / 1000}s...`);
                    retries++;
                    await new Promise(res => setTimeout(res, delay));
                    delay *= 2; // Exponential backoff
                }

                if (!response.ok) {
                    throw new Error(`API request failed after ${maxRetries} retries with status: ${response.status}`);
                }

                const result = await response.json();

                if (result.candidates && result.candidates.length > 0 &&
                    result.candidates[0].content && result.candidates[0].content.parts &&
                    result.candidates[0].content.parts.length > 0) {
                    const text = result.candidates[0].content.parts[0].text;
                    addMessage(text, 'ai');
                } else {
                    addMessage("I'm sorry, I couldn't generate a response. Please try again.", 'ai');
                }
            } catch (error) {
                console.error("Error calling Gemini API:", error);
                addMessage("I'm having trouble connecting right now. Please try again later.", 'ai');
            } finally {
                removeTypingIndicator(); // Hide typing indicator
            }
        }

        // Function to handle sending a message
        function sendMessage() {
            const message = userInput.value.trim();
            if (message === '') return; // Don't send empty messages

            addMessage(message, 'user');
            userInput.value = ''; // Clear input field
            userInput.style.height = 'auto'; // Reset textarea height
            getAiResponse(message);
        }

        // Event listener for the start chat button
        startChatBtn.addEventListener('click', showChatInterface);

        // Event listener for the send button
        sendBtn.addEventListener('click', sendMessage);

        // Event listener for the Home link
        homeLink.addEventListener('click', showHomePage);

        // Event listener for the Enter key in the textarea
        userInput.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' && !e.shiftKey) {
                e.preventDefault(); // Prevent new line on Enter
                sendMessage();
            }
        });

        // Event listener to auto-resize the textarea
        userInput.addEventListener('input', () => {
            userInput.style.height = 'auto';
            userInput.style.height = userInput.scrollHeight + 'px';
        });
    </script>
</body>
</html>
