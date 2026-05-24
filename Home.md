
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Project Wiki - Welcome</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f6f8fa;
            color: #24292f;
        }

        .wiki-card {
            transition: all 0.3s ease;
            border: 1px solid #d0d7de;
        }

        .wiki-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
            border-color: #0969da;
        }

        .gradient-text {
            background: linear-gradient(90deg, #0969da, #54aeff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .search-input:focus {
            box-shadow: 0 0 0 3px rgba(9, 105, 218, 0.3);
            border-color: #0969da;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f1f1; 
        }
        ::-webkit-scrollbar-thumb {
            background: #c1c1c1; 
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #a8a8a8; 
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- Header / Navigation -->
    <header class="bg-white border-b border-gray-200 sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16 items-center">
                <div class="flex items-center gap-3">
                    <i class="fa-brands fa-github text-3xl text-gray-800"></i>
                    <span class="font-bold text-xl tracking-tight">Awesome Project <span class="text-gray-400 font-normal">/ Wiki</span></span>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="#" class="text-gray-500 hover:text-gray-900 font-medium transition">Home</a>
                    <a href="#getting-started" class="text-gray-500 hover:text-gray-900 font-medium transition">Getting Started</a>
                    <a href="#api-reference" class="text-gray-500 hover:text-gray-900 font-medium transition">API Reference</a>
                    <a href="#community" class="text-gray-500 hover:text-gray-900 font-medium transition">Community</a>
                </div>
                <div class="flex items-center gap-4">
                    <button id="theme-toggle" class="p-2 rounded-full hover:bg-gray-100 text-gray-500 transition" title="Toggle Theme">
                        <i class="fa-solid fa-moon"></i>
                    </button>
                    <a href="https://github.com" target="_blank" class="bg-gray-900 hover:bg-gray-700 text-white px-4 py-2 rounded-md text-sm font-medium transition flex items-center gap-2">
                        <i class="fa-brands fa-github"></i> View Repo
                    </a>
                </div>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="bg-white border-b border-gray-200 py-16 lg:py-24">
        <div class="max-w-4xl mx-auto px-4 text-center">
            <div class="inline-block mb-4 px-3 py-1 rounded-full bg-blue-50 text-blue-600 text-xs font-semibold uppercase tracking-wide">
                Documentation v2.0
            </div>
            <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight mb-6">
                Welcome to the <span class="gradient-text">Knowledge Base</span>
            </h1>
            <p class="text-lg md:text-xl text-gray-600 mb-10 max-w-2xl mx-auto leading-relaxed">
                Everything you need to know about building, deploying, and scaling with our platform. 
                Start your journey below or search for specific topics.
            </p>
            
            <!-- Search Bar -->
            <div class="relative max-w-xl mx-auto group">
                <div class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none">
                    <i class="fa-solid fa-search text-gray-400 group-focus-within:text-blue-500 transition"></i>
                </div>
                <input type="text" id="search-input" 
                    class="search-input block w-full pl-12 pr-4 py-4 border border-gray-300 rounded-lg leading-5 bg-white placeholder-gray-400 focus:outline-none focus:placeholder-gray-300 transition duration-150 ease-in-out sm:text-sm shadow-sm" 
                    placeholder="Search documentation (e.g., 'installation', 'api keys')...">
                <div class="absolute inset-y-0 right-0 pr-3 flex items-center pointer-events-none">
                    <span class="text-gray-400 text-xs border border-gray-300 rounded px-2 py-1">Ctrl K</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Main Content Grid -->
    <main class="flex-grow max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 w-full">
        
        <!-- Quick Start Cards -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 mb-16" id="card-grid">
            
            <!-- Card 1: Getting Started -->
            <div class="wiki-card bg-white rounded-xl p-6 cursor-pointer" onclick="window.location.href='#install'">
                <div class="w-12 h-12 bg-green-100 rounded-lg flex items-center justify-center mb-4 text-green-600">
                    <i class="fa-solid fa-rocket text-xl"></i>
                </div>
                <h3 class="text-lg font-bold text-gray-900 mb-2">Getting Started</h3>
                <p class="text-gray-500 text-sm mb-4">New here? Follow our quick start guide to get your first project up and running in minutes.</p>
                <div class="flex items-center text-blue-600 text-sm font-medium">
                    Read Guide <i class="fa-solid fa-arrow-right ml-2 text-xs"></i>
                </div>
            </div>

            <!-- Card 2: Installation -->
            <div class="wiki-card bg-white rounded-xl p-6 cursor-pointer" onclick="window.location.href='#install'">
                <div class="w-12 h-12 bg-blue-100 rounded-lg flex items-center justify-center mb-4 text-blue-600">
                    <i class="fa-solid fa-download text-xl">
                </div>
                <h3 class="text-lg font-bold text-gray-900 mb-2">Installation</h3>
                <p class="text-gray-500 text-sm mb-4">Detailed instructions for installing the CLI, SDKs, and dependencies for various environments.</p>
                <div class="flex items-center text-blue-600 text-sm font-medium">
                    View Steps <i class="fa-solid fa-arrow-right ml-2 text-xs"></i>
                </div>
            </div>

            <!-- Card 3: Core Concepts -->
            <div class="wiki-card bg-white rounded-xl p-6 cursor-pointer" onclick="window.location.href='#concepts'">
                <div class="w-12 h-12 bg-purple-100 rounded-lg flex items-center justify-center mb-4 text-purple-600">
                    <i class="fa-solid fa-layer-group text-xl"></i>
                </div>
                <h3 class="text-lg font-bold text-gray-900 mb-2">Core Concepts</h3>
                <p class="text-gray-500 text-sm mb-4">Understand the architecture, data flow, and key terminology used throughout the system.</p>
                <div class="flex items-center text-blue-600 text-sm font-medium">
                    Learn More <i class="fa-solid fa-arrow-right ml-2 text-xs"></i>
                </div>
            </div>

            <!-- Card 4: API Reference -->
            <div class="wiki-card bg-white rounded-xl p-6 cursor-pointer" onclick="window.location.href='#api'">
                <div class="w-12 h-12 bg-orange-100 rounded-lg flex items-center justify-center mb-4 text-orange-600">
                    <i class="fa-solid fa-code text-xl"></i>
                </div>
                <h3 class="text-lg font-bold text-gray-900 mb-2">API Reference</h3>
                <p class="text-gray-500 text-sm mb-4">Comprehensive documentation for REST endpoints, GraphQL schemas, and SDK methods.</p>
                <div class="flex items-center text-blue-600 text-sm font-medium">
                    Browse API <i class="fa-solid fa-arrow-right ml-2 text-xs"></i>
                </div>
            </div>

            <!-- Card 5: Tutorials -->
            <div class="wiki-card bg-white rounded-xl p-6 cursor-pointer" onclick="window.location.href='#tutorials'">
                <div class="w-12 h-12 bg-pink-100 rounded-lg flex items-center justify-center mb-4 text-pink-600">
                    <i class="fa-solid fa-book-open text-xl"></i>
                </div>
                <h3 class="text-lg font-bold text-gray-900 mb-2">Tutorials</h3>
                <p class="text-gray-500 text-sm mb-4">Step-by-step guides for common use cases, from authentication to advanced deployment.</p>
                <div class="flex items-center text-blue-600 text-sm font-medium">
                    Start Learning <i class="fa-solid fa-arrow-right ml-2 text-xs"></i>
                </div>
            </div>

            <!-- Card 6: Community & Support -->
            <div class="wiki-card bg-white rounded-xl p-6 cursor-pointer" onclick="window.location.href='#support'">
                <div class="w-12 h-12 bg-gray-100 rounded-lg flex items-center justify-center mb-4 text-gray-600">
                    <i class="fa-solid fa-users text-xl"></i>
                </div>
                <h3 class="text-lg font-bold text-gray-900 mb-2">Community</h3>
                <p class="text-gray-500 text-sm mb-4">Join our Discord, check out GitHub issues, or contact support for help.</p>
                <div class="flex items-center text-blue-600 text-sm font-medium">
                    Get Help <i class="fa-solid fa-arrow-right ml-2 text-xs"></i>
                </div>
            </div>
        </div>

        <!-- Recent Updates Section -->
        <div class="bg-white border border-gray-200 rounded-xl overflow-hidden">
            <div class="px-6 py-4 border-b border-gray-200 bg-gray-50 flex justify-between items-center">
                <h2 class="text-lg font-bold text-gray-900">Recent Updates</h2>
                <a href="#" class="text-sm text-blue-600 hover:underline">View Changelog</a>
            </div>
            <div class="divide-y divide-gray-200">
                <div class="p-6 hover:bg-gray-50 transition">
                    <div class="flex items-start justify-between">
                        <div>
                            <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-green-100 text-green-800 mb-2">
                                New Feature
                            </span>
                            <h4 class="text-base font-semibold text-gray-900">Added WebSocket Support for Real-time Data</h4>
                            <p class="mt-1 text-sm text-gray-500">You can now subscribe to live events using the new WS client. Check the API reference for connection details.</p>
                        </div>
                        <span class="text-xs text-gray-400 whitespace-nowrap ml-4">2 days ago</span>
                    </div>
                </div>
                <div class="p-6 hover:bg-gray-50 transition">
                    <div class="flex items-start justify-between">
                        <div>
                            <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-yellow-100 text-yellow-800 mb-2">
                                Improvement
                            </span>
                            <h4 class="text-base font-semibold text-gray-900">Improved Error Handling in SDK v2.1</h4>
                            <p class="mt-1 text-sm text-gray-500">Errors now return standardized codes and human-readable messages across all languages.</p>
                        </div>
                        <span class="text-xs text-gray-400 whitespace-nowrap ml-4">1 week ago</span>
                    </div>
                </div>
                <div class="p-6 hover:bg-gray-50 transition">
                    <div class="flex items-start justify-between">
                        <div>
                            <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-red-100 text-red-800 mb-2">
                                Breaking Change
                            </span>
                            <h4 class="text-base font-semibold text-gray-900">Deprecation of Legacy Auth Endpoints</h4>
                            <p class="mt-1 text-sm text-gray-500">The /v1/auth/login endpoint will be removed on June 1st. Please migrate to OAuth2 flows.</p>
                        </div>
                        <span class="text-xs text-gray-400 whitespace-nowrap ml-4">2 weeks ago</span>
                    </div>
                </div>
            </div>
        </div>

    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-gray-200 mt-auto">
        <div class="max-w-7xl mx-auto py-12 px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div class="col-span-1 md:col-span-1">
                    <div class="flex items-center gap-2 mb-4">
                        <i class="fa-brands fa-github text-xl text-gray-800"></i>
                        <span class="font-bold text-gray-900">Awesome Project</span>
                    </div>
                    <p class="text-gray-500 text-sm">
                        Building the future of open source documentation, one page at a time.
                    </p>
                </div>
                <div>
                    <h3 class="text-sm font-semibold text-gray-400 tracking-wider uppercase mb-4">Resources</h3>
                    <ul class="space-y-3">
                        <li><a href="#" class="text-base text-gray-500 hover:text-gray-900">Documentation</a></li>
                        <li><a href="#" class="text-base text-gray-500 hover:text-gray-900">API Status</a></li>
                        <li><a href="#" class="text-base text-gray-500 hover:text-gray-900">Community Forum</a></li>
                    </ul>
                </div>
                <div>
                    <h3 class="text-sm font-semibold text-gray-400 tracking-wider uppercase mb-4">Legal</h3>
                    <ul class="space-y-3">
                        <li><a href="#" class="text-base text-gray-500 hover:text-gray-900">Privacy Policy</a></li>
                        <li><a href="#" class="text-base text-gray-500 hover:text-gray-900">Terms of Service</a></li>
                        <li><a href="#" class="text-base text-gray-500 hover:text-gray-900">License</a></li>
                    </ul>
                </div>
                <div>
                    <h3 class="text-sm font-semibold text-gray-400 tracking-wider uppercase mb-4">Connect</h3>
                    <div class="flex space-x-4">
                        <a href="#" class="text-gray-400 hover:text-gray-500">
                            <i class="fa-brands fa-twitter text-xl"></i>
                        </a>
                        <a href="#" class="text-gray-400 hover:text-gray-500">
                            <i class="fa-brands fa-github text-xl"></i>
                        </a>
                        <a href="#" class="text-gray-400 hover:text-gray-500">
                            <i class="fa-brands fa-discord text-xl"></i>
                        </a>
                    </div>
                </div>
            </div>
            <div class="mt-8 border-t border-gray-200 pt-8 flex justify-between items-center">
                <p class="text-base text-gray-400">&copy; 2026 Awesome Project Inc. All rights reserved.</p>
                <div class="flex items-center gap-2 text-sm text-gray-500">
                    <span class="w-2 h-2 rounded-full bg-green-500"></span>
                    Systems Operational
                </div>
            </div>
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>
