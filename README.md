[asd.txt](https://github.com/user-attachments/files/22233664/asd.txt)
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>İbrahim Nuray - Matematik Özel Ders Öğretmeni</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
        }
        
        /* Kart ve butonlara şık geçişler */
        .hover-effect {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .hover-effect:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
        }
        
        /* WhatsApp butonu için sabitleme */
        .whatsapp-fixed {
            position: fixed;
            bottom: 20px;
            right: 20px;
            z-index: 100;
        }

        /* Başlık arka planı için gradyan */
        .header-bg {
            background: linear-gradient(135deg, #1f2937 0%, #111827 100%);
        }
    </style>
</head>
<body class="bg-gray-900 text-gray-100">

    <div class="container mx-auto p-4 md:p-8">

        <!-- Header Bölümü - Yeni Tasarım (Logo Alanı) -->
        <header class="text-center py-12 header-bg rounded-2xl shadow-lg mb-12">
            <div class="flex flex-col items-center">
                <!-- Logo -->
                <img src="uploaded:Matematik öğretmeni.png" alt="İbrahim Nuray Logo" class="w-48 h-auto mb-4">
                <h1 class="text-4xl font-extrabold text-cyan-400 mt-4 mb-2">İbrahim Nuray</h1>
                <p class="text-xl text-gray-400">Matematik Özel Ders Öğretmeni</p>
            </div>
        </header>

        <!-- İçerik Bölümü -->
        <main class="space-y-12">

            <!-- Hakkımda Bölümü - Güncellenmiş Stil -->
            <section id="hakkimda" class="bg-gray-800 p-8 rounded-2xl shadow-md hover-effect">
                <h2 class="text-3xl font-bold mb-4 text-cyan-400 text-center">Hakkımda</h2>
                <p class="leading-relaxed text-gray-300 text-lg">
                    Matematik, sadece sayıları ve denklemleri değil, aynı zamanda analitik düşünceyi ve problem çözme becerisini geliştiren evrensel bir dildir. 5 yılı aşkın süreli deneyimimle bu alandaki tutkumu öğrencilerimle paylaşıyorum. Her öğrencinin öğrenme hızı ve stili farklıdır. Bu nedenle derslerimde, kişiye özel bir yaklaşımla, matematiğin korkulan bir ders olmaktan çıkıp keyifli ve anlaşılır bir hale gelmesini sağlıyorum.
                    <br><br>
                    Amacım, öğrencilerimin sadece sınavlarında başarılı olmalarını değil, aynı zamanda matematiğe karşı sağlam bir temel oluşturmalarını sağlamaktır. Onlara doğru soruları sormayı, eleştirel düşünmeyi ve en karmaşık problemleri bile mantıksal adımlarla çözebilmeyi öğretiyorum. Birlikte çalışarak, matematiğin kapısını aralıyor ve bu bilimin sunduğu sınırsız olasılıkları keşfediyoruz.
                </p>
            </section>

            <!-- Eğitim ve Uzmanlık - Yeni Stil -->
            <section id="egitim">
                <h2 class="text-center text-2xl font-bold mb-6 text-gray-100">Eğitim ve Uzmanlık</h2>
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                    <div class="bg-gray-800 p-6 rounded-2xl shadow-md flex flex-col items-center text-center hover-effect">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10 text-cyan-400 mb-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.467 9.5 4.5 7 4.5 3.5 4.5 2 6.5 2 9s1.5 4.5 5 4.5c2.5 0 3.832-.967 5-1.753m0 0C13.168 18.533 14.5 19.5 17 19.5 20.5 19.5 22 17.5 22 15s-1.5-4.5-5-4.5c-2.5 0-3.832.967-5 1.753z" />
                        </svg>
                        <h3 class="font-semibold text-lg text-cyan-200">Lisans</h3>
                        <p class="text-sm text-gray-400">Ege Üniversitesi Matematik Bölümü</p>
                    </div>
                    <div class="bg-gray-800 p-6 rounded-2xl shadow-md flex flex-col items-center text-center hover-effect">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10 text-cyan-400 mb-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.467 9.5 4.5 7 4.5 3.5 4.5 2 6.5 2 9s1.5 4.5 5 4.5c2.5 0 3.832-.967 5-1.753m0 0C13.168 18.533 14.5 19.5 17 19.5 20.5 19.5 22 17.5 22 15s-1.5-4.5-5-4.5c-2.5 0-3.832.967-5 1.753z" />
                        </svg>
                        <h3 class="font-semibold text-lg text-cyan-200">Yüksek Lisans</h3>
                        <p class="text-sm text-gray-400">Ege Üniversitesi Fen Bilimleri Enstitüsü</p>
                    </div>
                    <div class="bg-gray-800 p-6 rounded-2xl shadow-md flex flex-col items-center text-center hover-effect">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10 text-cyan-400 mb-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.467 9.5 4.5 7 4.5 3.5 4.5 2 6.5 2 9s1.5 4.5 5 4.5c2.5 0 3.832-.967 5-1.753m0 0C13.168 18.533 14.5 19.5 17 19.5 20.5 19.5 22 17.5 22 15s-1.5-4.5-5-4.5c-2.5 0-3.832.967-5 1.753z" />
                        </svg>
                        <h3 class="font-semibold text-lg text-cyan-200">Formasyon</h3>
                        <p class="text-sm text-gray-400">Dokuz Eylül Üniversitesi</p>
                    </div>
                    <div class="bg-gray-800 p-6 rounded-2xl shadow-md flex flex-col items-center text-center hover-effect">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10 text-cyan-400 mb-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2m-4 0V3m0 2H9m1.5 0v2m0 0h-4m0 0v-2m1 0h2m-1 0h1m2 0h-2m2 0h-2m-2-2V3m0 2h-4" />
                        </svg>
                        <h3 class="font-semibold text-lg text-cyan-200">Deneyim</h3>
                        <p class="text-sm text-gray-400">5+ yıl</p>
                    </div>
                </div>
            </section>
            
            <!-- Ders Verdiğim Gruplar - Yeni Stil -->
            <section id="dersler">
                <h2 class="text-center text-2xl font-bold mb-6 text-gray-100">Ders Verdiğim Gruplar</h2>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                    <div class="bg-gray-800 p-6 rounded-2xl shadow-md hover-effect">
                        <h3 class="font-bold text-xl text-cyan-400 mb-2">Ortaokul Düzeyi (5-8)</h3>
                        <p class="text-sm text-gray-300">
                            Ortaokul müfredatına uygun olarak, öğrencilerin temel matematik bilgilerini sağlamlaştırıyor, analitik düşünme becerilerini geliştiriyorum.
                        </p>
                    </div>
                    <div class="bg-gray-800 p-6 rounded-2xl shadow-md hover-effect">
                        <h3 class="font-bold text-xl text-cyan-400 mb-2">LGS Hazırlık</h3>
                        <p class="text-sm text-gray-300">
                            Liseye Geçiş Sınavı'na özel olarak, konuları temelden alarak bol soru çözümü ve sınav stratejileriyle başarıyı hedefliyoruz.
                        </p>
                    </div>
                    <div class="bg-gray-800 p-6 rounded-2xl shadow-md hover-effect">
                        <h3 class="font-bold text-xl text-cyan-400 mb-2">Lise Ara Sınıflar</h3>
                        <p class="text-sm text-gray-300">
                            Lise müfredatındaki konuları detaylı bir şekilde işleyerek, öğrencilerin dersteki başarılarını artırmayı ve eksiklerini gidermeyi amaçlıyoruz.
                        </p>
                    </div>
                    <div class="bg-gray-800 p-6 rounded-2xl shadow-md hover-effect">
                        <h3 class="font-bold text-xl text-cyan-400 mb-2">YKS Hazırlık</h3>
                        <p class="text-sm text-gray-300">
                            Üniversiteye girişin en önemli adımı olan YKS için, kapsamlı bir hazırlık programıyla öğrencilerimin hedeflerine ulaşmasını sağlıyorum.
                        </p>
                    </div>
                </div>
                <p class="mt-8 text-lg md:text-xl font-bold text-blue-300 text-center">
                    Tüm dersler, Türkiye'nin her yerinden ulaşabileceğiniz online platformlar üzerinden de verilmektedir.
                </p>
                <p class="mt-2 text-base italic text-gray-400 text-center">
                    Düzenli sınav takipleri yaparak ve hedefe ulaşmak için sıkı çalışarak öğrencilerime rehberlik ediyorum.
                </p>
            </section>

            <!-- Öğrenci Koçluğu - Yeni Bölüm -->
            <section id="ogrenci-koclugu" class="bg-gray-800 p-8 rounded-2xl shadow-md hover-effect">
                <h2 class="text-2xl font-bold mb-6 text-cyan-400">Öğrenci Koçluğu</h2>
                <p class="leading-relaxed text-gray-300 text-lg">
                    Akademik başarı, sadece ders notlarından ibaret değildir. Öğrencilerin motivasyonunu yüksek tutmak, zamanı etkili yönetmek ve doğru hedefler belirlemek de en az matematik kadar önemlidir. Öğrenci koçluğu hizmetimle, öğrencilerimin bu alanda kendilerini geliştirmelerine yardımcı oluyorum.
                    <br><br>
                    Birlikte, ders çalışma programı oluşturma, sınav kaygısıyla başa çıkma, motivasyon kaynaklarını bulma ve verimli öğrenme tekniklerini uygulama gibi konularda çalışıyoruz. Bu süreçte öğrencilerim hem akademik hedeflerine odaklanıyor hem de kendilerine olan güvenlerini artırıyorlar.
                </p>
            </section>

            <!-- İletişim - Yeni Stil -->
            <section id="iletisim" class="bg-gray-800 p-8 rounded-2xl shadow-md hover-effect">
                <h2 class="text-2xl font-bold mb-6 text-cyan-400">İletişim</h2>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                    <a href="tel:05413735328" class="flex items-center justify-center p-4 rounded-lg bg-gray-700 text-gray-200 hover:bg-gray-600 transition-colors">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2 text-cyan-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                        </svg>
                        <span class="font-medium">0541 373 53 28</span>
                    </a>
                    <a href="https://wa.me/905413735328" target="_blank" class="flex items-center justify-center p-4 rounded-lg bg-green-500 text-white hover:bg-green-600 transition-colors">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M12.04 2.87c-5.06 0-9.17 4.11-9.17 9.17 0 1.54.43 3.01 1.25 4.31l-.9 3.29 3.37-.88a9.12 9.12 0 004.88 1.33h.07c5.06 0 9.17-4.11 9.17-9.17 0-5.06-4.11-9.17-9.17-9.17zm.07 16.63h-.07c-1.35 0-2.65-.36-3.79-1.05l-.27-.16-2.73.71.72-2.67-.17-.28a7.65 7.65 0 01-1.18-3.95c0-4.22 3.44-7.66 7.67-7.66s7.66 3.44 7.66 7.66c0 4.23-3.44 7.67-7.66 7.67zM17.44 14.8c-.24-.12-.49-.18-.75-.24-.26-.06-.52-.09-.78-.12-.26-.03-1.57-.6-1.81-.69-.24-.09-.41-.14-.59.14-.18.28-.69.86-.85 1.03-.16.18-.32.2-.59.06-.27-.14-1.14-.42-2.17-1.34-1.61-1.42-2.69-3.21-2.99-3.73-.3-.52-.03-.8-.21-.99-.18-.18-.41-.24-.62-.3-.21-.06-.45-.1-.7-.05-.24-.05-.48.06-.72.3-.24.24-.91.88-.91 2.14 0 1.25.93 2.45 1.06 2.61.13.16 1.83 2.8 4.41 3.93 2.58 1.14 2.58 1.34 3.02 1.34.44 0 1.44-.45 1.66-1.02.22-.57.22-.9.15-1.02-.07-.12-.24-.18-.5-.3z" />
                        </svg>
                        <span class="font-medium">WhatsApp</span>
                    </a>
                    <a href="mailto:ibrahimnuray7@gmail.com" class="flex items-center justify-center p-4 rounded-lg bg-gray-700 text-gray-200 hover:bg-gray-600 transition-colors">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2 text-cyan-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8m-16 4.5h.01M3 15v-4.5h18V15a2 2 0 01-2 2H5a2 2 0 01-2-2z" />
                        </svg>
                        <span class="font-medium">E-posta</span>
                    </a>
                </div>
            </section>
        </main>

        <!-- WhatsApp Sabit Butonu -->
        <a href="https://wa.me/905413735328" target="_blank" class="whatsapp-fixed bg-green-500 hover:bg-green-600 text-white p-4 rounded-full shadow-lg">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" viewBox="0 0 24 24" fill="currentColor">
                <path d="M12.04 2.87c-5.06 0-9.17 4.11-9.17 9.17 0 1.54.43 3.01 1.25 4.31l-.9 3.29 3.37-.88a9.12 9.12 0 004.88 1.33h.07c5.06 0 9.17-4.11 9.17-9.17 0-5.06-4.11-9.17-9.17-9.17zm.07 16.63h-.07c-1.35 0-2.65-.36-3.79-1.05l-.27-.16-2.73.71.72-2.67-.17-.28a7.65 7.65 0 01-1.18-3.95c0-4.22 3.44-7.66 7.67-7.66s7.66 3.44 7.66 7.66c0 4.23-3.44 7.67-7.66 7.67zM17.44 14.8c-.24-.12-.49-.18-.75-.24-.26-.06-.52-.09-.78-.12-.26-.03-1.57-.6-1.81-.69-.24-.09-.41-.14-.59.14-.18.28-.69.86-.85 1.03-.16.18-.32.2-.59.06-.27-.14-1.14-.42-2.17-1.34-1.61-1.42-2.69-3.21-2.99-3.73-.3-.52-.03-.8-.21-.99-.18-.18-.41-.24-.62-.3-.21-.06-.45-.1-.7-.05-.24-.05-.48.06-.72.3-.24.24-.91.88-.91 2.14 0 1.25.93 2.45 1.06 2.61.13.16 1.83 2.8 4.41 3.93 2.58 1.14 2.58 1.34 3.02 1.34.44 0 1.44-.45 1.66-1.02.22-.57.22-.9.15-1.02-.07-.12-.24-.18-.5-.3z" />
            </svg>
        </a>

        <!-- Footer -->
        <footer class="mt-8 text-center text-gray-500 text-sm py-4">
            &copy; 2025 İbrahim Nuray. Tüm hakları saklıdır.
        </footer><img width="500" height="500" alt="Matematik öğretmeni" src="https://github.com/user-attachments/assets/f71c9407-4584-4d77-8045-954ffffde691" />

    </div>
</body>
</html>
