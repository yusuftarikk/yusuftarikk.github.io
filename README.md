# yusuftarikk.github.io
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jane Doe - Data Analyst Portfolio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc; /* slate-50 */
        }
        .hero-bg {
            background-color: #1e293b; /* slate-800 */
        }
        .section-title {
            @apply text-3xl font-bold text-slate-800 mb-8 text-center;
        }
        .skill-badge {
            @apply bg-slate-200 text-slate-700 px-3 py-1 rounded-full text-sm font-medium;
        }
        .project-card {
            @apply bg-white rounded-lg shadow-lg overflow-hidden transform hover:scale-105 transition-transform duration-300;
        }
        nav a:hover {
            color: #38bdf8; /* sky-400 */
        }
    </style>
</head>
<body class="text-slate-600">

    <!-- Header & Navigation -->
    <header class="bg-white/80 backdrop-blur-md sticky top-0 z-50 shadow-sm">
        <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
            <a href="#" class="text-2xl font-bold text-slate-800">Jane Doe</a>
            <div class="hidden md:flex space-x-8">
                <a href="#about" class="hover:text-sky-500 transition-colors">About</a>
                <a href="#skills" class="hover:text-sky-500 transition-colors">Skills</a>
                <a href="#projects" class="hover:text-sky-500 transition-colors">Projects</a>
                <a href="#contact" class="hover:text-sky-500 transition-colors">Contact</a>
            </div>
            <a href="#contact" class="hidden md:inline-block bg-sky-500 text-white font-semibold px-4 py-2 rounded-lg hover:bg-sky-600 transition-colors">Hire Me</a>
            <!-- Mobile Menu Button (optional) -->
            <button id="mobile-menu-btn" class="md:hidden text-slate-800">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7" />
                </svg>
            </button>
        </nav>
        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden">
            <a href="#about" class="block px-6 py-2 text-sm hover:bg-slate-100">About</a>
            <a href="#skills" class="block px-6 py-2 text-sm hover:bg-slate-100">Skills</a>
            <a href="#projects" class="block px-6 py-2 text-sm hover:bg-slate-100">Projects</a>
            <a href="#contact" class="block px-6 py-2 text-sm hover:bg-slate-100">Contact</a>
        </div>
    </header>

    <main>
        <!-- Hero Section -->
        <section id="home" class="hero-bg text-white">
            <div class="container mx-auto px-6 py-24 md:py-32 text-center">
                <div class="max-w-3xl mx-auto">
                    <img src="https://placehold.co/128x128/e2e8f0/334155?text=JD" alt="Jane Doe" class="w-32 h-32 rounded-full mx-auto mb-6 border-4 border-slate-500">
                    <h1 class="text-4xl md:text-6xl font-extrabold leading-tight mb-4">Data Analyst & Storyteller</h1>
                    <p class="text-lg md:text-xl text-slate-300 mb-8">
                        I transform complex datasets into actionable insights, helping businesses make data-driven decisions.
                    </p>
                    <div class="flex justify-center space-x-4">
                        <a href="#projects" class="bg-sky-500 text-white font-semibold px-6 py-3 rounded-lg hover:bg-sky-600 transition-transform transform hover:scale-105">View My Work</a>
                        <a href="#contact" class="bg-slate-700 text-white font-semibold px-6 py-3 rounded-lg hover:bg-slate-600 transition-transform transform hover:scale-105">Get In Touch</a>
                    </div>
                </div>
            </div>
        </section>

        <!-- About Me Section -->
        <section id="about" class="py-20 md:py-28">
            <div class="container mx-auto px-6">
                <div class="max-w-4xl mx-auto text-center">
                    <h2 class="section-title">About Me</h2>
                    <p class="text-lg mb-6">
                        Hello! I'm Jane, a passionate data analyst with a knack for uncovering hidden patterns and telling compelling stories with data. My journey into data began with a fascination for how numbers can explain the world around us. Since then, I've honed my skills in statistical analysis, data visualization, and machine learning.
                    </p>
                    <p class="text-lg">
                        I thrive on challenges and am dedicated to turning raw data into clear, concise, and valuable insights. Whether it's building interactive dashboards or developing predictive models, my goal is always to empower stakeholders with the knowledge they need to succeed.
                    </p>
                </div>
            </div>
        </section>

        <!-- Skills Section -->
        <section id="skills" class="py-20 md:py-28 bg-slate-100">
            <div class="container mx-auto px-6">
                <h2 class="section-title">Technical Skills</h2>
                <div class="max-w-4xl mx-auto grid grid-cols-1 md:grid-cols-2 gap-8">
                    <div class="bg-white p-6 rounded-lg shadow-md">
                        <h3 class="text-xl font-semibold text-slate-800 mb-4">Programming & Databases</h3>
                        <div class="flex flex-wrap gap-2">
                            <span class="skill-badge">Python (Pandas, NumPy)</span>
                            <span class="skill-badge">SQL (PostgreSQL, MySQL)</span>
                            <span class="skill-badge">R</span>
                            <span class="skill-badge">NoSQL (MongoDB)</span>
                        </div>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-md">
                        <h3 class="text-xl font-semibold text-slate-800 mb-4">Data Visualization</h3>
                        <div class="flex flex-wrap gap-2">
                            <span class="skill-badge">Tableau</span>
                            <span class="skill-badge">Power BI</span>
                            <span class="skill-badge">Matplotlib & Seaborn</span>
                            <span class="skill-badge">D3.js</span>
                        </div>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-md">
                        <h3 class="text-xl font-semibold text-slate-800 mb-4">Machine Learning</h3>
                        <div class="flex flex-wrap gap-2">
                            <span class="skill-badge">Scikit-learn</span>
                            <span class="skill-badge">Regression & Classification</span>
                            <span class="skill-badge">Clustering</span>
                            <span class="skill-badge">Natural Language Processing</span>
                        </div>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-md">
                        <h3 class="text-xl font-semibold text-slate-800 mb-4">Tools & Technologies</h3>
                        <div class="flex flex-wrap gap-2">
                            <span class="skill-badge">Excel</span>
                            <span class="skill-badge">Git & GitHub</span>
                            <span class="skill-badge">Jupyter Notebooks</span>
                            <span class="skill-badge">Cloud (AWS S3)</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Projects Section -->
        <section id="projects" class="py-20 md:py-28">
            <div class="container mx-auto px-6">
                <h2 class="section-title">My Projects</h2>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                    
                    <!-- Project 1 -->
                    <div class="project-card">
                        <img src="https://placehold.co/600x400/38bdf8/ffffff?text=Sales+Dashboard" alt="Project 1" class="w-full h-48 object-cover">
                        <div class="p-6">
                            <h3 class="text-xl font-bold text-slate-800 mb-2">Interactive Sales Dashboard</h3>
                            <p class="mb-4">A comprehensive sales dashboard built with Power BI to track KPIs, sales trends, and regional performance. Provides actionable insights for the sales team.</p>
                            <div class="flex flex-wrap gap-2 mb-4">
                                <span class="skill-badge">Power BI</span>
                                <span class="skill-badge">SQL</span>
                                <span class="skill-badge">ETL</span>
                            </div>
                            <a href="#" class="text-sky-500 font-semibold hover:underline">View Details &rarr;</a>
                        </div>
                    </div>

                    <!-- Project 2 -->
                    <div class="project-card">
                        <img src="https://placehold.co/600x400/818cf8/ffffff?text=Customer+Churn" alt="Project 2" class="w-full h-48 object-cover">
                        <div class="p-6">
                            <h3 class="text-xl font-bold text-slate-800 mb-2">Customer Churn Prediction</h3>
                            <p class="mb-4">Developed a machine learning model to predict customer churn, helping the business to proactively retain customers. Achieved 85% accuracy.</p>
                             <div class="flex flex-wrap gap-2 mb-4">
                                <span class="skill-badge">Python</span>
                                <span class="skill-badge">Scikit-learn</span>
                                <span class="skill-badge">Pandas</span>
                            </div>
                            <a href="#" class="text-sky-500 font-semibold hover:underline">View on GitHub &rarr;</a>
                        </div>
                    </div>

                    <!-- Project 3 -->
                    <div class="project-card">
                        <img src="https://placehold.co/600x400/f472b6/ffffff?text=Sentiment+Analysis" alt="Project 3" class="w-full h-48 object-cover">
                        <div class="p-6">
                            <h3 class="text-xl font-bold text-slate-800 mb-2">Social Media Sentiment Analysis</h3>
                            <p class="mb-4">Analyzed Twitter data to gauge public sentiment towards a product launch. Visualized sentiment trends over time to inform marketing strategy.</p>
                            <div class="flex flex-wrap gap-2 mb-4">
                                <span class="skill-badge">Python</span>
                                <span class="skill-badge">NLP</span>
                                <span class="skill-badge">Tableau</span>
                            </div>
                            <a href="#" class="text-sky-500 font-semibold hover:underline">View Report &rarr;</a>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- Contact Section -->
        <section id="contact" class="py-20 md:py-28 bg-slate-800 text-white">
            <div class="container mx-auto px-6">
                <div class="max-w-2xl mx-auto text-center">
                    <h2 class="text-3xl font-bold mb-4">Let's Connect</h2>
                    <p class="mb-8 text-slate-300">I'm currently open to new opportunities and collaborations. Feel free to reach out if you have a project in mind or just want to say hello!</p>
                    <a href="mailto:email@example.com" class="inline-block bg-sky-500 text-white font-bold text-lg px-8 py-4 rounded-lg hover:bg-sky-600 transition-colors">email@example.com</a>
                    <div class="flex justify-center space-x-6 mt-8">
                        <a href="#" class="text-slate-400 hover:text-white">
                            <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path fill-rule="evenodd" d="M16.338 16.338H13.67V12.16c0-.995-.017-2.277-1.387-2.277-1.39 0-1.601 1.086-1.601 2.206v4.248H8.014v-8.59h2.559v1.174h.037c.356-.675 1.227-1.387 2.526-1.387 2.703 0 3.203 1.778 3.203 4.092v4.711zM5.005 6.575a1.548 1.548 0 11-.003-3.096 1.548 1.548 0 01.003 3.096zm-1.28 1.547h2.558v8.59H3.725v-8.59zM17.638 2H6.362A4.362 4.362 0 002 6.362v11.276A4.362 4.362 0 006.362 22h11.276A4.362 4.362 0 0022 17.638V6.362A4.362 4.362 0 0017.638 2z" clip-rule="evenodd" /></svg>
                        </a>
                         <a href="#" class="text-slate-400 hover:text-white">
                             <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path fill-rule="evenodd" d="M12 2C6.477 2 2 6.477 2 12c0 4.418 2.865 8.165 6.839 9.489.5.092.682-.217.682-.482 0-.237-.009-.868-.014-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.531 1.032 1.531 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.031-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.203 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.338 4.695-4.566 4.942.359.308.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.001 10.001 0 0022 12c0-5.523-4.477-10-10-10z" clip-rule="evenodd" /></svg>
                        </a>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400">
        <div class="container mx-auto px-6 py-4 text-center">
            <p>&copy; 2024 Jane Doe. All Rights Reserved.</p>
        </div>
    </footer>

    <script>
        // Simple mobile menu toggle
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');

        mobileMenuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Close mobile menu when a link is clicked
        const mobileMenuLinks = mobileMenu.getElementsByTagName('a');
        for (let link of mobileMenuLinks) {
            link.addEventListener('click', () => {
                mobileMenu.classList.add('hidden');
            });
        }
    </script>

</body>
</html>
