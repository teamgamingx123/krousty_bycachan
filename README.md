<!DOCTYPE html>
<html lang="fr" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>KRYSTY BY CACHAN | Le Croustillant Qui Régale</title>
    <meta name="description" content="Commandez les meilleurs tenders croustillants de Cachan. Livraison rapide, menus exclusifs et défi épicé.">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Alpine.js pour l'interactivité (panier, modales) -->
    <script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3.13.3/dist/cdn.min.js"></script>
    <!-- GSAP pour les animations premium 2026 -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
    <!-- Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;500;700&family=Inter:wght@300;400;600;800&display=swap" rel="stylesheet">
    <!-- Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        krysty: {
                            black: '#050505',
                            dark: '#0a0a0a',
                            gold: '#D4AF37',
                            goldLight: '#F4DF8D',
                            white: '#FAFAFA'
                        }
                    },
                    fontFamily: {
                        display: ['Space Grotesk', 'sans-serif'],
                        body: ['Inter', 'sans-serif']
                    },
                    boxShadow: {
                        'gold': '0 0 20px rgba(212, 175, 55, 0.3)',
                        'gold-hover': '0 0 35px rgba(212, 175, 55, 0.5)',
                        'whatsapp': '0 4px 20px rgba(37, 211, 102, 0.4)'
                    }
                }
            }
        }
    </script>
    <style>
        body { background-color: #050505; color: #FAFAFA; }
        .glass { background: rgba(10, 10, 10, 0.8); backdrop-filter: blur(16px); border-bottom: 1px solid rgba(212, 175, 55, 0.15); }
        .gold-gradient { background: linear-gradient(135deg, #D4AF37 0%, #F4DF8D 50%, #D4AF37 100%); }
        .text-gold-gradient { background: linear-gradient(135deg, #D4AF37 0%, #F4DF8D 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
        .video-overlay { background: linear-gradient(to bottom, rgba(5,5,5,0.4) 0%, rgba(5,5,5,0.7) 60%, #050505 100%); }
        .marquee-container { overflow: hidden; white-space: nowrap; }
        .marquee-content { display: inline-block; animation: marquee 25s linear infinite; }
        @keyframes marquee { 0% { transform: translateX(0); } 100% { transform: translateX(-50%); } }
        .stamp { transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1); }
        .stamp.active { background-color: #D4AF37; color: #050505; transform: scale(1.05); box-shadow: 0 0 15px rgba(212, 175, 55, 0.4); }
        .whatsapp-pulse { animation: pulse-green 2s infinite; }
        @keyframes pulse-green {
            0% { box-shadow: 0 0 0 0 rgba(37, 211, 102, 0.7); }
            70% { box-shadow: 0 0 0 15px rgba(37, 211, 102, 0); }
            100% { box-shadow: 0 0 0 0 rgba(37, 211, 102, 0); }
        }
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #0a0a0a; }
        ::-webkit-scrollbar-thumb { background: #D4AF37; border-radius: 3px; }
    </style>
</head>
<body x-data="krystyApp()" class="font-body antialiased overflow-x-hidden">

    <!-- NAVIGATION -->
    <nav class="fixed w-full z-40 glass transition-all duration-300" :class="{'py-2': scrolled, 'py-4': !scrolled}" @scroll.window="scrolled = (window.pageYOffset > 50)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex justify-between items-center">
            <div class="flex items-center gap-2">
                <span class="text-2xl">🍗</span>
                <span class="font-display font-bold text-xl md:text-2xl tracking-tighter text-white">KRYSTY <span class="text-krysty-gold">BY CACHAN</span></span>
            </div>
            <div class="hidden md:flex items-center gap-8 font-medium text-sm tracking-wide">
                <a href="#menu" class="hover:text-krysty-gold transition-colors">MENU</a>
                <a href="#tiktok" class="hover:text-krysty-gold transition-colors">TIKTOK</a>
                <a href="#livraison" class="hover:text-krysty-gold transition-colors">LIVRAISON</a>
                <a href="#fidelite" class="hover:text-krysty-gold transition-colors">FIDÉLITÉ</a>
            </div>
            <div class="flex items-center gap-4">
                <button @click="cartOpen = true" class="relative p-2 hover:text-krysty-gold transition-colors">
                    <i class="fa-solid fa-bag-shopping text-xl"></i>
                    <span x-show="cart.length > 0" x-transition class="absolute -top-1 -right-1 bg-krysty-gold text-krysty-black text-xs font-bold w-5 h-5 rounded-full flex items-center justify-center" x-text="cart.length"></span>
                </button>
                <button class="md:hidden text-2xl text-white" @click="mobileMenu = !mobileMenu"><i class="fa-solid fa-bars"></i></button>
            </div>
        </div>
        <!-- Mobile Menu -->
        <div x-show="mobileMenu" x-transition class="md:hidden absolute top-full left-0 w-full bg-krysty-dark border-b border-krysty-gold/20 p-4 flex flex-col gap-4 text-center">
            <a href="#menu" @click="mobileMenu = false" class="py-2 hover:text-krysty-gold">MENU</a>
            <a href="#tiktok" @click="mobileMenu = false" class="py-2 hover:text-krysty-gold">TIKTOK</a>
            <a href="#livraison" @click="mobileMenu = false" class="py-2 hover:text-krysty-gold">LIVRAISON</a>
        </div>
    </nav>

    <!-- HERO SECTION -->
    <section class="relative h-screen flex items-center justify-center overflow-hidden">
        <video autoplay loop muted playsinline class="absolute w-full h-full object-cover opacity-70">
            <!-- Remplacer par votre vidéo de tenders/sauce qui coule -->
            <source src="https://assets.mixkit.co/videos/preview/mixkit-fried-chicken-being-prepared-42715-large.mp4" type="video/mp4">
        </video>
        <div class="video-overlay absolute inset-0"></div>
        
        <div class="relative z-10 text-center px-4 max-w-5xl mx-auto gsap-hero">
            <div class="inline-flex items-center gap-2 px-4 py-1.5 border border-krysty-gold/40 rounded-full bg-krysty-black/60 text-krysty-gold text-xs md:text-sm font-bold tracking-widest mb-6 backdrop-blur-md">
                <i class="fa-solid fa-motorcycle"></i> LIVRAISON OFFERTE À CACHAN
            </div>
            <h1 class="font-display font-bold text-5xl md:text-7xl lg:text-8xl leading-[0.9] mb-6">
                <span class="text-white block">LE CROUSTILLANT</span>
                <span class="text-gold-gradient block mt-2">QUI RÉGALE</span>
            </h1>
            <p class="text-gray-300 text-lg md:text-xl max-w-2xl mx-auto mb-8 font-light">
                Tenders croustillants, riz parfumé, sauces secrètes. L'expérience fast-food premium arrive dans ton quartier.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4 justify-center mb-10">
                <a href="#menu" class="gold-gradient text-krysty-black font-bold py-4 px-8 md:px-10 rounded-full text-lg hover:shadow-gold-hover transform hover:scale-105 transition-all duration-300 flex items-center justify-center gap-2">
                    COMMANDER MAINTENANT <i class="fa-solid fa-arrow-right"></i>
                </a>
                <a href="https://wa.me/33671339218?text=Bonjour%20KRYSTY%2C%20je%20souhaite%20passer%20une%20commande." target="_blank" class="border border-white/20 bg-white/5 backdrop-blur-md text-white font-bold py-4 px-8 md:px-10 rounded-full text-lg hover:bg-white/10 transition-all duration-300 flex items-center justify-center gap-2">
                    <i class="fa-brands fa-whatsapp text-green-400"></i> COMMANDER PAR WHATSAPP
                </a>
            </div>

            <!-- STATS TIKTOK EN DIRECT (Homepage Display) -->
            <div class="inline-flex flex-col md:flex-row items-center gap-4 md:gap-8 bg-krysty-black/80 border border-white/10 rounded-2xl px-6 py-4 backdrop-blur-xl gsap-fade">
                <div class="flex items-center gap-2 text-white font-display font-bold text-lg">
                    <i class="fa-brands fa-tiktok text-krysty-gold text-xl"></i> @kroustycachan
                </div>
                <div class="hidden md:block w-px h-6 bg-white/20"></div>
                <div class="flex items-center gap-4 text-sm md:text-base">
                    <div class="flex items-center gap-1.5"><i class="fa-solid fa-user-group text-krysty-gold"></i> <span class="font-bold text-white counter" data-target="71">0</span> <span class="text-gray-400">abonnés</span></div>
                    <div class="flex items-center gap-1.5"><i class="fa-solid fa-heart text-red-500"></i> <span class="font-bold text-white counter" data-target="255">0</span> <span class="text-gray-400">j'aime</span></div>
                </div>
            </div>
        </div>
        
        <div class="absolute bottom-8 left-1/2 transform -translate-x-1/2 animate-bounce">
            <i class="fa-solid fa-chevron-down text-krysty-gold text-2xl"></i>
        </div>
    </section>

    <!-- PRODUITS VEDETTES -->
    <section id="menu" class="py-24 bg-krysty-dark relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16 gsap-fade">
                <h2 class="font-display font-bold text-4xl md:text-5xl mb-4">NOS <span class="text-krysty-gold">INCONTOURNABLES</span></h2>
                <div class="w-24 h-1 gold-gradient mx-auto rounded-full"></div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Product 1 -->
                <div class="group bg-krysty-black border border-white/5 rounded-3xl overflow-hidden hover:border-krysty-gold/50 transition-all duration-500 hover:shadow-gold gsap-fade">
                    <div class="h-64 bg-gray-800 relative overflow-hidden">
                        <div class="absolute inset-0 bg-gradient-to-t from-krysty-black to-transparent z-10"></div>
                        <img src="https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?w=800&auto=format&fit=crop&q=80" alt="Tasty Crousty" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700">
                        <div class="absolute top-4 right-4 z-20 bg-krysty-gold text-krysty-black font-bold px-3 py-1 rounded-full text-xs md:text-sm">BEST-SELLER</div>
                    </div>
                    <div class="p-6 relative z-20 -mt-12">
                        <h3 class="font-display font-bold text-2xl mb-2">👑 TASTY CROUSTY</h3>
                        <p class="text-gray-400 text-sm mb-4">Riz + tenders croustillants + sauce blanche + sauce aigre-douce + oignons frits + persil.</p>
                        <div class="flex justify-between items-center">
                            <span class="text-2xl font-bold text-krysty-gold">9,90 €</span>
                            <button @click="addToCart('Tasty Crousty', 9.90)" class="bg-white text-krysty-black w-12 h-12 rounded-full flex items-center justify-center hover:bg-krysty-gold transition-colors shadow-lg">
                                <i class="fa-solid fa-plus"></i>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Product 2 - Menu Coin d'Afrique (IMAGE OFFICIELLE) -->
                <div class="group bg-krysty-black border border-white/5 rounded-3xl overflow-hidden hover:border-krysty-gold/50 transition-all duration-500 hover:shadow-gold gsap-fade">
                    <div class="h-96 bg-gray-800 relative overflow-hidden">
                        <div class="absolute inset-0 bg-gradient-to-t from-krysty-black to-transparent z-10"></div>
                        <!-- REMPLACER PAR TON IMAGE DE MENU -->
                        <img src="menu-coin-dafrique.jpg" alt="Menus Coin d'Afrique - Algérie, Comores, Tunisie, Maroc" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700">
                        
                        <!-- Badge Premium -->
                        <div class="absolute top-4 left-4 z-20 flex gap-2">
                            <span class="bg-green-600 text-white font-bold px-3 py-1 rounded-full text-xs">🇩🇿 Algérie</span>
                            <span class="bg-blue-600 text-white font-bold px-3 py-1 rounded-full text-xs">🇰🇲 Comores</span>
                        </div>
                        <div class="absolute top-4 right-4 z-20 flex gap-2">
                            <span class="bg-red-600 text-white font-bold px-3 py-1 rounded-full text-xs">🇹🇳 Tunisie</span>
                            <span class="bg-red-700 text-white font-bold px-3 py-1 rounded-full text-xs">🇲🇦 Maroc</span>
                        </div>
                        
                        <!-- Prix à partir de -->
                        <div class="absolute bottom-4 left-4 z-20 bg-krysty-gold text-krysty-black font-bold px-4 py-2 rounded-lg text-lg">
                            À partir de 7,90 €
                        </div>
                    </div>
                    <div class="p-6 relative z-20 -mt-12">
                        <h3 class="font-display font-bold text-2xl mb-2">🌍 MENUS COIN D'AFRIQUE</h3>
                        <p class="text-gray-400 text-sm mb-4">
                            <span class="text-krysty-gold font-bold">Algérie 🇩🇿</span> - Sandwich poulet mariné + frites + boisson<br>
                            <span class="text-krysty-gold font-bold">Comores 🇲</span> - Poulet épicé façon Comores + frites + boisson<br>
                            <span class="text-krysty-gold font-bold">Tunisie 🇳</span> - Sandwich poulet harissa + frites + boisson<br>
                            <span class="text-krysty-gold font-bold">Maroc 🇲🇦</span> - Sandwich poulet aux épices + frites + boisson
                        </p>
                        <div class="flex justify-between items-center">
                            <span class="text-2xl font-bold text-krysty-gold">7,90 € - 8,90 €</span>
                            <button @click="addToCart('Menu Coin d\'Afrique', 7.90)" class="bg-white text-krysty-black w-12 h-12 rounded-full flex items-center justify-center hover:bg-krysty-gold transition-colors shadow-lg">
                                <i class="fa-solid fa-plus"></i>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Product 3 -->
                <div class="group bg-krysty-black border border-white/5 rounded-3xl overflow-hidden hover:border-krysty-gold/50 transition-all duration-500 hover:shadow-gold gsap-fade">
                    <div class="h-64 bg-gray-800 relative overflow-hidden">
                        <div class="absolute inset-0 bg-gradient-to-t from-krysty-black to-transparent z-10"></div>
                        <img src="https://images.unsplash.com/photo-1562967914-608f82659610?w=800&auto=format&fit=crop&q=80" alt="Spicy Challenge" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700">
                        <div class="absolute top-4 right-4 z-20 bg-red-600 text-white font-bold px-3 py-1 rounded-full text-xs md:text-sm animate-pulse">DÉFI</div>
                    </div>
                    <div class="p-6 relative z-20 -mt-12">
                        <h3 class="font-display font-bold text-2xl mb-2">🌶️ SPICY KRYSTY CHALLENGE</h3>
                        <p class="text-gray-400 text-sm mb-4">Défi de piquant niveau 1 à 10. Niveau 10 = Photo au mur + Menu offert si vous finissez sans boire !</p>
                        <div class="flex justify-between items-center">
                            <span class="text-2xl font-bold text-krysty-gold">12,90 €</span>
                            <button @click="addToCart('Spicy Krysty Challenge', 12.90)" class="bg-white text-krysty-black w-12 h-12 rounded-full flex items-center justify-center hover:bg-krysty-gold transition-colors shadow-lg">
                                <i class="fa-solid fa-plus"></i>
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- SECTION TIKTOK OFFICIELLE -->
    <section id="tiktok" class="py-24 bg-krysty-black border-y border-white/5">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row justify-between items-center mb-12 gap-6 gsap-fade">
                <div class="text-center md:text-left">
                    <h2 class="font-display font-bold text-4xl md:text-5xl mb-2">REJOINS LA <span class="text-krysty-gold">COMMUNAUTÉ</span></h2>
                    <p class="text-gray-400">Tague @kroustycachan pour apparaître ici </p>
                </div>
                <a href="https://www.tiktok.com/@kroustycachan" target="_blank" class="bg-black border border-krysty-gold text-krysty-gold font-bold py-4 px-8 rounded-full hover:bg-krysty-gold hover:text-krysty-black transition-all duration-300 flex items-center gap-3 text-lg shadow-gold">
                    <i class="fa-brands fa-tiktok text-2xl"></i> 🎵 Suivre sur TikTok
                </a>
            </div>

            <!-- TikTok Grid Mockup -->
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
                <template x-for="i in 4">
                    <a href="https://www.tiktok.com/@kroustycachan" target="_blank" class="aspect-[9/16] bg-gray-900 rounded-2xl relative overflow-hidden group cursor-pointer border border-white/5 hover:border-krysty-gold transition-all">
                        <img :src="`https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=400&auto=format&fit=crop&q=80&random=${i}`" class="w-full h-full object-cover opacity-60 group-hover:opacity-40 group-hover:scale-105 transition-all duration-500">
                        <div class="absolute inset-0 flex items-center justify-center">
                            <div class="w-16 h-16 bg-white/20 backdrop-blur-md rounded-full flex items-center justify-center group-hover:bg-krysty-gold group-hover:text-krysty-black transition-all">
                                <i class="fa-brands fa-tiktok text-3xl"></i>
                            </div>
                        </div>
                        <div class="absolute bottom-4 left-4 right-4">
                            <div class="flex items-center gap-2 text-sm font-bold text-white drop-shadow-md">
                                <i class="fa-solid fa-heart text-red-500"></i> <span x-text="['120', '85', '210', '340'][i-1]"></span>
                            </div>
                        </div>
                    </a>
                </template>
            </div>
        </div>
    </section>

    <!-- LIVRAISON -->
    <section id="livraison" class="py-24 bg-krysty-dark relative overflow-hidden">
        <div class="absolute top-0 right-0 w-1/2 h-full bg-krysty-gold/5 blur-3xl rounded-full"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="grid md:grid-cols-2 gap-12 items-center">
                <div class="gsap-fade">
                    <h2 class="font-display font-bold text-4xl md:text-5xl mb-6">LIVRAISON <span class="text-krysty-gold">ÉCLAIR</span> ⚡</h2>
                    <p class="text-gray-300 mb-8 text-lg">On arrive chez toi en moins de 30 minutes. Chaud, croustillant, parfaitement emballé.</p>
                    
                    <div class="bg-krysty-black border border-krysty-gold/40 rounded-2xl p-6 mb-8 flex items-center gap-4 shadow-gold">
                        <div class="w-14 h-14 rounded-full bg-krysty-gold/20 flex items-center justify-center text-krysty-gold text-2xl flex-shrink-0">
                            <i class="fa-solid fa-motorcycle"></i>
                        </div>
                        <div>
                            <div class="font-bold text-white text-lg">LIVRAISON OFFERTE</div>
                            <div class="text-krysty-gold font-medium">Pour toute commande à Cachan 🎉</div>
                        </div>
                    </div>

                    <div class="grid grid-cols-2 gap-y-4 gap-x-8">
                        <template x-for="ville in ['Cachan (Gratuit)', 'Villejuif', 'Arcueil', 'Bagneux', 'L\'Haÿ-les-Roses', 'Gentilly']">
                            <div class="flex items-center gap-3 text-gray-300 font-medium">
                                <i class="fa-solid fa-location-dot text-krysty-gold"></i>
                                <span x-text="ville" :class="ville.includes('Cachan') ? 'text-krysty-gold font-bold' : ''"></span>
                            </div>
                        </template>
                    </div>
                </div>
                
                <!-- Map Visual -->
                <div class="relative h-80 md:h-96 bg-gray-900 rounded-3xl border border-white/10 overflow-hidden gsap-fade shadow-2xl">
                    <img src="https://images.unsplash.com/photo-1524661135-423995f22d0b?w=800&auto=format&fit=crop&q=80" class="w-full h-full object-cover opacity-20 grayscale">
                    <div class="absolute inset-0 flex items-center justify-center">
                        <div class="relative text-center">
                            <div class="w-6 h-6 bg-krysty-gold rounded-full animate-ping absolute top-0 left-1/2 -translate-x-1/2"></div>
                            <div class="w-6 h-6 bg-krysty-gold rounded-full relative border-4 border-krysty-black mx-auto mb-4"></div>
                            <div class="bg-krysty-black/90 text-white text-sm px-4 py-2 rounded-full border border-krysty-gold backdrop-blur-md">
                                📍 KRYSTY HQ - Cachan
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- AVIS CLIENTS (Marquee) -->
    <section class="py-12 bg-krysty-gold text-krysty-black overflow-hidden">
        <div class="marquee-container">
            <div class="marquee-content font-display font-bold text-xl md:text-3xl flex gap-12 items-center">
                <span>⭐⭐⭐⭐⭐ "Les meilleurs tenders de Cachan, sans blague !" - Thomas L.</span>
                <span>🔥 "Le Spicy Challenge niveau 8, c'est du sérieux. J'ai adoré." - Sarah M.</span>
                <span>👑 "Livraison ultra rapide et packaging premium. On sent la qualité." - Karim B.</span>
                <span>🌍 "Le menu Comores m'a rappelé la maison. Merci Krysty !" - Amina D.</span>
                <span>⭐⭐⭐⭐⭐ "Les meilleurs tenders de Cachan, sans blague !" - Thomas L.</span>
                <span>🔥 "Le Spicy Challenge niveau 8, c'est du sérieux. J'ai adoré." - Sarah M.</span>
                <span>👑 "Livraison ultra rapide et packaging premium. On sent la qualité." - Karim B.</span>
                <span>🌍 "Le menu Comores m'a rappelé la maison. Merci Krysty !" - Amina D.</span>
            </div>
        </div>
    </section>

    <!-- FIDÉLITÉ & VIRALITÉ -->
    <section id="fidelite" class="py-24 bg-krysty-black">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-2 gap-12">
                <!-- Loyalty -->
                <div class="bg-gradient-to-br from-gray-900 to-black border border-krysty-gold/30 rounded-3xl p-8 relative overflow-hidden gsap-fade">
                    <div class="absolute top-0 right-0 w-32 h-32 bg-krysty-gold/10 rounded-full blur-2xl"></div>
                    <h3 class="font-display font-bold text-3xl mb-2">CARTE DE <span class="text-krysty-gold">FIDÉLITÉ</span></h3>
                    <p class="text-gray-400 mb-6">10 commandes = 1 menu Tasty Crousty offert !</p>
                    
                    <div class="grid grid-cols-5 gap-3 mb-6">
                        <template x-for="i in 10">
                            <div class="stamp aspect-square rounded-lg border border-krysty-gold/30 flex items-center justify-center text-krysty-gold text-xl" :class="{'active': i <= 3}">
                                <i class="fa-solid" :class="i <= 3 ? 'fa-crown' : 'fa-lock'"></i>
                            </div>
                        </template>
                    </div>
                    <div class="w-full bg-gray-800 rounded-full h-2 mb-2">
                        <div class="gold-gradient h-2 rounded-full transition-all duration-1000" style="width: 30%"></div>
                    </div>
                    <p class="text-right text-sm text-krysty-gold font-bold">3 / 10 commandes</p>
                </div>

                <!-- Virality -->
                <div class="flex flex-col justify-center gsap-fade">
                    <h3 class="font-display font-bold text-3xl mb-4">🎁 AIDE-NOUS À <span class="text-krysty-gold">PERCER !</span></h3>
                    <p class="text-gray-300 mb-6">Plus on est nombreux, plus on fait de cadeaux. Partage le site, invite tes amis et gagne des réductions exclusives.</p>
                    <div class="flex flex-col sm:flex-row gap-4">
                        <a href="https://www.tiktok.com/@kroustycachan" target="_blank" class="flex-1 bg-black border border-krysty-gold text-krysty-gold font-bold py-4 px-6 rounded-xl hover:bg-krysty-gold hover:text-krysty-black transition-all flex items-center justify-center gap-2">
                            <i class="fa-brands fa-tiktok text-xl"></i> S'abonner
                        </a>
                        <button class="flex-1 bg-white/5 border border-white/10 text-white font-bold py-4 px-6 rounded-xl hover:bg-white/10 transition-colors flex items-center justify-center gap-2">
                            <i class="fa-solid fa-share-nodes"></i> Partager le site
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- FOOTER & CONTACT -->
    <footer class="bg-krysty-dark border-t border-white/5 pt-16 pb-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-4 gap-12 mb-12">
                <div class="col-span-2">
                    <span class="font-display font-bold text-3xl tracking-tighter text-white">KRYSTY <span class="text-krysty-gold">BY CACHAN</span></span>
                    <p class="text-gray-400 mt-4 max-w-sm">Le croustillant qui régale. Qualité premium, ingrédients frais, livraison rapide dans le 94.</p>
                </div>
                <div>
                    <h4 class="font-bold text-white mb-4">CONTACT DIRECT</h4>
                    <ul class="space-y-4 text-gray-300">
                        <li class="flex items-center gap-3">
                            <i class="fa-solid fa-phone text-krysty-gold"></i> 
                            <a href="tel:+33671339218" class="hover:text-krysty-gold transition-colors">06 71 33 92 18</a>
                        </li>
                        <li class="flex items-center gap-3">
                            <i class="fa-solid fa-envelope text-krysty-gold"></i> 
                            <a href="mailto:kroustybycachan@gmail.com" class="hover:text-krysty-gold transition-colors text-sm">kroustybycachan@gmail.com</a>
                        </li>
                        <li class="flex items-center gap-3">
                            <i class="fa-brands fa-whatsapp text-green-500 text-xl"></i> 
                            <a href="https://wa.me/33671339218?text=Bonjour%20KRYSTY%2C%20je%20souhaite%20passer%20une%20commande." target="_blank" class="hover:text-green-400 transition-colors">Commander sur WhatsApp</a>
                        </li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-bold text-white mb-4">LÉGAL</h4>
                    <ul class="space-y-3 text-gray-400 text-sm">
                        <li><a href="#" class="hover:text-krysty-gold">Mentions légales</a></li>
                        <li><a href="#" class="hover:text-krysty-gold">CGV</a></li>
                        <li><a href="#" class="hover:text-krysty-gold">Politique de confidentialité</a></li>
                    </ul>
                </div>
            </div>
            <div class="border-t border-white/5 pt-8 text-center text-gray-500 text-sm">
                © 2026 Krysty by Cachan. Tous droits réservés. Designé pour régaler.
            </div>
        </div>
    </footer>

    <!-- BOUTON WHATSAPP FLOTTANT GÉANT -->
    <a href="https://wa.me/33671339218?text=Bonjour%20KRYSTY%2C%20je%20souhaite%20passer%20une%20commande." 
       target="_blank" 
       class="fixed bottom-6 right-6 z-50 bg-[#25D366] text-white w-16 h-16 rounded-full flex items-center justify-center text-3xl shadow-whatsapp whatsapp-pulse hover:scale-110 transition-transform duration-300"
       aria-label="Commander sur WhatsApp">
        <i class="fa-brands fa-whatsapp"></i>
    </a>

    <!-- CART DRAWER (Slide-over) -->
    <div x-show="cartOpen" class="relative z-50" aria-labelledby="slide-over-title" role="dialog" aria-modal="true" style="display: none;">
        <div x-show="cartOpen" x-transition:enter="ease-in-out duration-500" x-transition:enter-start="opacity-0" x-transition:enter-end="opacity-100" x-transition:leave="ease-in-out duration-500" x-transition:leave-start="opacity-100" x-transition:leave-end="opacity-0" class="fixed inset-0 bg-black/80 backdrop-blur-sm transition-opacity" @click="cartOpen = false"></div>

        <div class="fixed inset-0 overflow-hidden">
            <div class="absolute inset-0 overflow-hidden">
                <div class="pointer-events-none fixed inset-y-0 right-0 flex max-w-full pl-10">
                    <div x-show="cartOpen" x-transition:enter="transform transition ease-in-out duration-500 sm:duration-700" x-transition:enter-start="translate-x-full" x-transition:enter-end="translate-x-0" x-transition:leave="transform transition ease-in-out duration-500 sm:duration-700" x-transition:leave-start="translate-x-0" x-transition:leave-end="translate-x-full" class="pointer-events-auto w-screen max-w-md">
                        <div class="flex h-full flex-col overflow-y-scroll bg-krysty-dark border-l border-krysty-gold/20 shadow-2xl">
                            <div class="flex-1 overflow-y-auto px-4 py-6 sm:px-6">
                                <div class="flex items-start justify-between">
                                    <h2 class="text-lg font-medium text-white font-display" id="slide-over-title">Votre Panier</h2>
                                    <button @click="cartOpen = false" class="relative rounded-md text-gray-400 hover:text-white focus:outline-none">
                                        <i class="fa-solid fa-xmark text-2xl"></i>
                                    </button>
                                </div>

                                <div class="mt-8">
                                    <div class="flow-root">
                                        <ul role="list" class="-my-6 divide-y divide-white/10">
                                            <template x-if="cart.length === 0">
                                                <li class="py-12 text-center text-gray-400">
                                                    <i class="fa-solid fa-bag-shopping text-4xl mb-3 text-krysty-gold/50"></i><br>
                                                    Votre panier est vide.<br>Ajoutez des tenders ! 🍗
                                                </li>
                                            </template>
                                            <template x-for="(item, index) in cart" :key="index">
                                                <li class="flex py-6">
                                                    <div class="h-24 w-24 flex-shrink-0 overflow-hidden rounded-md border border-white/10 bg-gray-800">
                                                        <img src="https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?w=200&auto=format&fit=crop&q=80" class="h-full w-full object-cover object-center">
                                                    </div>
                                                    <div class="ml-4 flex flex-1 flex-col">
                                                        <div>
                                                            <div class="flex justify-between text-base font-medium text-white">
                                                                <h3 x-text="item.name"></h3>
                                                                <p class="ml-4 text-krysty-gold" x-text="item.price.toFixed(2) + ' €'"></p>
                                                            </div>
                                                        </div>
                                                        <div class="flex flex-1 items-end justify-between text-sm">
                                                            <p class="text-gray-400">Qté 1</p>
                                                            <button @click="removeFromCart(index)" type="button" class="font-medium text-red-400 hover:text-red-300 transition-colors">Supprimer</button>
                                                        </div>
                                                    </div>
                                                </li>
                                            </template>
                                        </ul>
                                    </div>
                                </div>
                            </div>

                            <div class="border-t border-white/10 px-4 py-6 sm:px-6 bg-krysty-black">
                                <div class="flex justify-between text-base font-medium text-white mb-2">
                                    <p>Sous-total</p>
                                    <p class="text-krysty-gold text-xl font-bold" x-text="cartTotal.toFixed(2) + ' €'"></p>
                                </div>
                                <p class="mt-0.5 text-sm text-gray-400 mb-6">Livraison calculée à l'étape suivante. Gratuite à Cachan !</p>
                                <div class="mt-6">
                                    <button @click="alert('Redirection vers le paiement sécurisé Stripe...')" class="w-full flex items-center justify-center rounded-full border border-transparent gold-gradient px-6 py-4 text-base font-bold text-krysty-black shadow-sm hover:shadow-gold-hover transition-all">
                                        COMMANDER ET PAYER <i class="fa-solid fa-lock ml-2"></i>
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- LOGIC -->
    <script>
        function krystyApp() {
            return {
                scrolled: false,
                cartOpen: false,
                mobileMenu: false,
                cart: [],
                get cartTotal() {
                    return this.cart.reduce((total, item) => total + item.price, 0);
                },
                addToCart(name, price) {
                    this.cart.push({ name, price });
                    this.cartOpen = true;
                    if (navigator.vibrate) navigator.vibrate(50);
                },
                removeFromCart(index) {
                    this.cart.splice(index, 1);
                }
            }
        }

        // GSAP Animations
        gsap.registerPlugin(ScrollTrigger);

        gsap.from(".gsap-hero > *", {
            y: 50,
            opacity: 0,
            duration: 1,
            stagger: 0.15,
            ease: "power3.out"
        });

        gsap.utils.toArray('.gsap-fade').forEach(element => {
            gsap.from(element, {
                scrollTrigger: {
                    trigger: element,
                    start: "top 85%",
                    toggleActions: "play none none reverse"
                },
                y: 40,
                opacity: 0,
                duration: 0.8,
                ease: "power2.out"
            });
        });

        // Animation des compteurs TikTok (71 et 255)
        const counters = document.querySelectorAll('.counter');
        counters.forEach(counter => {
            const target = +counter.getAttribute('data-target');
            gsap.to(counter, {
                scrollTrigger: {
                    trigger: counter,
                    start: "top 90%"
                },
                innerText: target,
                duration: 2,
                snap: { innerText: 1 },
                ease: "power1.out",
                onUpdate: function() {
                    this.targets()[0].innerText = Math.ceil(this.targets()[0].innerText).toLocaleString();
                }
            });
        });
    </script>
</body>
</html>
