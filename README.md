<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nexus HR Solutions | Growing Talent, Nurturing Success</title>
    <!-- Tailwind CSS for clean, modern styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        darkGreen: '#14532d',  /* Primary Dark Green */
                        brandGreen: '#22c55e', /* Vibrant Logo Green */
                        lightGreen: '#f0fdf4'  /* Light Background Accent */
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-white text-gray-800 font-sans tracking-wide">

    <!-- Top Branding / Logo Header -->
    <div class="bg-white py-6 text-center border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 flex flex-col items-center justify-center">
            <!-- References your actual logo file -->
            <img src="Copilot_20260608_111446.png" alt="Nexus HR Solutions Logo" class="h-24 object-contain mb-2">
        </div>
    </div>

    <!-- Navigation Bar -->
    <header class="bg-darkGreen text-white sticky top-0 z-50 shadow-md">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-14 flex items-center justify-center">
            <nav class="flex space-x-6 lg:space-x-8 text-sm font-medium">
                <a href="#home" class="hover:text-brandGreen transition">Home</a>
                <a href="#business-owners" class="hover:text-brandGreen transition">For Business Owners</a>
                <a href="#freshers" class="hover:text-brandGreen transition">For Fresher Students</a>
                <a href="#about" class="hover:text-brandGreen transition">Why Nexus</a>
                <a href="#contact" class="hover:text-brandGreen transition">Contact</a>
            </nav>
        </div>
    </header>

    <!-- Hero Section (Dual Approach Layout) -->
    <section id="home" class="relative bg-gradient-to-b from-lightGreen via-emerald-50/30 to-white py-20 px-4">
        <div class="max-w-5xl mx-auto text-center space-y-6">
            <h1 class="text-4xl md:text-5xl lg:text-6xl font-black text-darkGreen leading-tight">
                Nexus HR Solutions:<br class="hidden md:inline"> Growing Talent, Nurturing Success.
            </h1>
            <p class="text-xl text-gray-600 max-w-3xl mx-auto font-medium">
                A Dual Approach for Business Growth and Career Opportunities.
            </p>

            <!-- Dual Pathways Grid -->
            <div class="grid md:grid-cols-2 gap-8 pt-10 max-w-4xl mx-auto">
                
                <!-- Card 1: For Business Owners -->
                <div class="bg-white p-8 rounded-2xl shadow-xl border border-gray-100 flex flex-col justify-between text-left hover:scale-[1.02] transition duration-300">
                    <div>
                        <div class="w-12 h-12 bg-emerald-100 text-darkGreen rounded-xl flex items-center justify-center text-xl font-bold mb-4">💼</div>
                        <span class="text-xs font-bold tracking-widest text-brandGreen uppercase block mb-1">For Business Owners</span>
                        <h3 class="text-2xl font-bold text-darkGreen mb-3">Optimized Workforce, Simplified Compliance.</h3>
                        <p class="text-gray-600 text-sm leading-relaxed">Streamline your HR infrastructure, protect your business with bulletproof legal compliance, and source premium industry talent.</p>
                    </div>
                    <div class="pt-6">
                        <a href="#business-owners" class="inline-block w-full text-center bg-darkGreen text-white px-5 py-3 rounded-xl font-semibold hover:bg-opacity-90 transition">Learn More</a>
                    </div>
                </div>

                <!-- Card 2: For Fresher Students -->
                <div class="bg-white p-8 rounded-2xl shadow-xl border border-gray-100 flex flex-col justify-between text-left hover:scale-[1.02] transition duration-300">
                    <div>
                        <div class="w-12 h-12 bg-emerald-100 text-darkGreen rounded-xl flex items-center justify-center text-xl font-bold mb-4">🎓</div>
                        <span class="text-xs font-bold tracking-widest text-brandGreen uppercase block mb-1">For Fresher Students</span>
                        <h3 class="text-2xl font-bold text-darkGreen mb-3">Start Your Career, Build Your Future.</h3>
                        <p class="text-gray-600 text-sm leading-relaxed">Bridge the gap between campus and corporate. Access direct corporate placements, mock interviews, and resume building.</p>
                    </div>
                    <div class="pt-6">
                        <a href="#freshers" class="inline-block w-full text-center bg-brandGreen text-white px-5 py-3 rounded-xl font-semibold hover:bg-opacity-90 transition">Find Opportunities</a>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- Detailed Section: Corporate Services -->
    <section id="business-owners" class="py-20 bg-white border-t border-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="mb-12">
                <span class="text-brandGreen font-bold text-sm tracking-wider uppercase">Enterprise Division</span>
                <h2 class="text-3xl md:text-4xl font-bold text-darkGreen mt-1">Corporate HR Ecosystem Solutions</h2>
            </div>
            
            <div class="grid md:grid-cols-3 gap-8">
                <div class="bg-lightGreen p-6 rounded-xl">
                    <h4 class="font-bold text-lg text-darkGreen mb-2">End-to-End Recruitment</h4>
                    <p class="text-gray-600 text-sm">We handle everything from sourcing profiles to final technical evaluations, ensuring cultural and skill fits.</p>
                </div>
                <div class="bg-lightGreen p-6 rounded-xl">
                    <h4 class="font-bold text-lg text-darkGreen mb-2">Compliance & Policy Structuring</h4>
                    <p class="text-gray-600 text-sm">Drafting solid company handbooks, managing regular internal audits, and staying in line with labor laws.</p>
                </div>
                <div class="bg-lightGreen p-6 rounded-xl">
                    <h4 class="font-bold text-lg text-darkGreen mb-2">Performance Architecture</h4>
                    <p class="text-gray-600 text-sm">Setting up scalable KPI metrics, corporate appraisal pathways, and specialized training frameworks.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Detailed Section: Fresher Support -->
    <section id="freshers" class="py-20 bg-lightGreen">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="mb-12 text-center md:text-left">
                <span class="text-brandGreen font-bold text-sm tracking-wider uppercase">Campus-to-Corporate</span>
                <h2 class="text-3xl md:text-4xl font-bold text-darkGreen mt-1">Accelerate Your Professional Launch</h2>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
                <div class="bg-white p-6 rounded-xl shadow-sm border border-emerald-100">
                    <div class="text-2xl mb-2">📝</div>
                    <h4 class="font-bold text-darkGreen mb-1">Resume Polishing</h4>
                    <p class="text-gray-600 text-xs">Transform generic student resumes into high-impact, ATS-optimized corporate CVs.</p>
                </div>
                <div class="bg-white p-6 rounded-xl shadow-sm border border-emerald-100">
                    <div class="text-2xl mb-2">🗣️</div>
                    <h4 class="font-bold text-darkGreen mb-1">Mock Interviews</h4>
                    <p class="text-gray-600 text-xs">Live simulator sessions with seasoned HR directors to conquer verbal anxiety.</p>
                </div>
                <div class="bg-white p-6 rounded-xl shadow-sm border border-emerald-100">
                    <div class="text-2xl mb-2">🎯</div>
                    <h4 class="font-bold text-darkGreen mb-1">Direct Placement</h4>
                    <p class="text-gray-600 text-xs">Exclusive entry-level job portals linked to our premium verified enterprise partners.</p>
                </div>
                <div class="bg-white p-6 rounded-xl shadow-sm border border-emerald-100">
                    <div class="text-2xl mb-2">🚀</div>
                    <h4 class="font-bold text-darkGreen mb-1">Skill Upskilling</h4>
                    <p class="text-gray-600 text-xs">Short, intensive modules focused on corporate etiquette, presentation, and emails.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact & Onboarding Form -->
    <section id="contact" class="py-20 max-w-4xl mx-auto px-4">
        <div class="bg-white rounded-2xl shadow-2xl border border-gray-100 p-8 md:p-12">
            <div class="text-center mb-10">
                <h2 class="text-3xl font-bold text-darkGreen mb-2">Get Connected With Nexus</h2>
                <p class="text-gray-600 text-sm">Tell us who you are, and our respective specialized division will instantly reach out.</p>
            </div>
            
            <form action="#" class="space-y-6">
                <div class="grid md:grid-cols-2 gap-6">
                    <div>
                        <label class="block text-xs font-bold text-darkGreen tracking-wider uppercase mb-2">Full Name / Org Name</label>
                        <input type="text" required class="w-full px-4 py-3 border border-gray-200 rounded-lg focus:outline-none focus:border-brandGreen bg-gray-50 transition">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-darkGreen tracking-wider uppercase mb-2">Email Address</label>
                        <input type="email" required class="w-full px-4 py-3 border border-gray-200 rounded-lg focus:outline-none focus:border-brandGreen bg-gray-50 transition">
                    </div>
                </div>
                <div>
                    <label class="block text-xs font-bold text-darkGreen tracking-wider uppercase mb-2">I am signing up as a:</label>
                    <select class="w-full px-4 py-3 border border-gray-200 rounded-lg focus:outline-none focus:border-brandGreen bg-gray-50 transition">
                        <option>Business Owner / Corporate Representative</option>
                        <option>Fresher Student / Job Seeker</option>
                    </select>
                </div>
                <div>
                    <label class="block text-xs font-bold text-darkGreen tracking-wider uppercase mb-2">How can we support you?</label>
                    <textarea rows="4" required class="w-full px-4 py-3 border border-gray-200 rounded-lg focus:outline-none focus:border-brandGreen bg-gray-50 transition" placeholder="Briefly describe what you're looking for..."></textarea>
                </div>
                <button type="submit" class="w-full bg-darkGreen hover:bg-opacity-95 text-white font-bold py-4 rounded-lg shadow-lg transition">Submit Inquiry</button>
            </form>
        </div>
    </section>

    <!-- Bottom Contact Info Strip -->
    <footer class="bg-darkGreen text-emerald-100 py-12 border-t border-emerald-900">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-3 gap-8 text-center text-sm">
            <div class="flex flex-col items-center space-y-1">
                <span class="font-bold text-white uppercase text-xs tracking-wider">Contact Us For:</span>
                <p class="text-base text-brandGreen font-semibold">+90 (923) 456 9890</p>
            </div>
            <div class="flex flex-col items-center space-y-1">
                <span class="font-bold text-white uppercase text-xs tracking-wider">Email Queries</span>
                <p class="text-base text-brandGreen font-semibold">nexushrsolution@nexushrsolutions.com</p>
            </div>
            <div class="flex flex-col items-center space-y-1">
                <span class="font-bold text-white uppercase text-xs tracking-wider">Official Web</span>
                <p class="text-base text-brandGreen font-semibold">nexushrsolutions.com</p>
            </div>
        </div>
        <div class="text-center text-xs text-emerald-300/60 mt-8">
            &copy; 2026 Nexus HR Solutions. All rights reserved.
        </div>
    </footer>

</body>
</html>
