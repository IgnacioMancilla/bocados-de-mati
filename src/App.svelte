<script>
  const sabores = [
    { nombre: "Chocolate", emoji: "🍫", color: "from-amber-900 to-amber-700" },
    { nombre: "Con Oreo", emoji: "🍪", color: "from-gray-800 to-gray-600" },
    {
      nombre: "Vainilla con chips",
      emoji: "🧁",
      color: "from-yellow-400 to-yellow-200",
    },
    { nombre: "Marmolado", emoji: "🍰", color: "from-amber-700 to-yellow-300" },
    { nombre: "Frutilla", emoji: "🍓", color: "from-red-500 to-pink-300" },
    { nombre: "Frambuesa", emoji: "🍒", color: "from-rose-600 to-rose-300" },
    { nombre: "Arándano", emoji: "🫐", color: "from-indigo-600 to-purple-400" },
    { nombre: "Plátano", emoji: "🍌", color: "from-yellow-500 to-yellow-200" },
    { nombre: "Naranja", emoji: "🍊", color: "from-orange-500 to-orange-200" },
    { nombre: "Limón", emoji: "🍋", color: "from-lime-500 to-yellow-200" },
  ];

  const galeria = [
    { src: "/images/producto1.jpg", alt: "Budín con Oreo cortado" },
    { src: "/images/producto2.jpg", alt: "Budines de frambuesa" },
    { src: "/images/proceso1.jpg", alt: "Preparando budines artesanales" },
    { src: "/images/proceso2.jpg", alt: "Muffins con M&Ms" },
  ];

  const WHATSAPP = "+56977082796";
  const FACEBOOK = "https://www.facebook.com/profile.php?id=61590721673574";
  const INSTAGRAM = "https://www.instagram.com/bocados_de_mati/";

  function abrirWhatsapp() {
    window.open(
      `https://wa.me/${WHATSAPP.replace(/\D/g, "")}?text=Hola%20Mati!%20Me%20interesa%20pedir%20un%20bud%C3%ADn%20%F0%9F%A7%81`,
      "_blank",
    );
  }
</script>

<!-- ===================== HERO ===================== -->
<section
  class="relative overflow-hidden"
  style="background: linear-gradient(135deg, #fff1e6 0%, #fde8d8 60%, #fcc9a0 100%);"
>
  <div
    class="max-w-6xl mx-auto px-4 py-16 md:py-24 flex flex-col md:flex-row items-center gap-10"
  >
    <!-- Texto -->
    <div class="flex-1 text-center md:text-left z-10">
      <p
        class="uppercase tracking-widest text-amber-700 font-bold text-sm mb-2"
      >
        🧁 Hecho con amor
      </p>
      <h1
        class="font-display text-5xl md:text-7xl text-amber-900 leading-tight mb-4"
      >
        Bocados<br />de Mati
      </h1>
      <p class="text-xl md:text-2xl text-amber-800 font-semibold mb-6">
        Budines artesanales · <span class="text-rose-500">10 sabores</span>
      </p>
      <p class="text-amber-700 text-lg mb-8 max-w-md mx-auto md:mx-0">
        Productos hechos a pedido con ingredientes de calidad, directo desde la
        cocina de Mati hasta tu mesa. 🍫🍓🍋
      </p>
      <div
        class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start"
      >
        <button
          onclick={abrirWhatsapp}
          class="flex items-center justify-center gap-2 bg-green-500 hover:bg-green-600 text-white font-bold py-3 px-8 rounded-full text-lg shadow-lg transition-all hover:scale-105 active:scale-95"
        >
          <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
            <path
              d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"
            />
          </svg>
          Pedir ahora
        </button>
        <a
          href="#productos"
          class="flex items-center justify-center gap-2 border-2 border-amber-700 text-amber-700 hover:bg-amber-700 hover:text-white font-bold py-3 px-8 rounded-full text-lg transition-all hover:scale-105"
        >
          Ver sabores
        </a>
      </div>
    </div>

    <!-- Imagen flyer -->
    <div class="flex-1 flex justify-center z-10">
      <div class="relative">
        <div
          class="absolute -inset-4 rounded-3xl opacity-30"
          style="background: radial-gradient(circle, #f9a825, transparent);"
        ></div>
        <img
          src="/images/flyer.jpg"
          alt="Bocados de Mati - Budines Artesanales"
          class="w-full max-w-sm md:max-w-md rounded-3xl shadow-2xl object-cover relative z-10"
        />
        <!-- Badge precio -->
        <div
          class="absolute -top-4 -right-4 bg-rose-500 text-white font-display rounded-full w-24 h-24 flex flex-col items-center justify-center shadow-xl z-20 rotate-12"
        >
          <span class="text-xs font-bold leading-tight">desde</span>
          <span class="text-xl font-black leading-tight">$5.000</span>
        </div>
      </div>
    </div>
  </div>

  <!-- Wave decorativa -->
  <svg
    class="hero-wave"
    xmlns="http://www.w3.org/2000/svg"
    viewBox="0 0 1440 80"
  >
    <path
      fill="#fff8f0"
      fill-opacity="1"
      d="M0,32L60,37.3C120,43,240,53,360,53.3C480,53,600,43,720,42.7C840,43,960,53,1080,56C1200,59,1320,53,1380,50.7L1440,48L1440,80L1380,80C1320,80,1200,80,1080,80C960,80,840,80,720,80C600,80,480,80,360,80C240,80,120,80,60,80L0,80Z"
    ></path>
  </svg>
</section>

<!-- ===================== NOSOTROS ===================== -->
<section class="py-14 px-4 bg-amber-50">
  <div class="max-w-4xl mx-auto text-center">
    <span class="text-4xl">👩‍🍳</span>
    <h2 class="font-display text-3xl md:text-4xl text-amber-900 mt-3 mb-5">
      ¿Quiénes somos?
    </h2>
    <p class="text-amber-800 text-lg leading-relaxed max-w-2xl mx-auto">
      Somos <strong>Bocados de Mati</strong>, un emprendimiento familiar de
      repostería artesanal. Cada budín es preparado con ingredientes frescos,
      recetas propias y —lo más importante— ¡mucho amor! Trabajamos
      <strong>a pedido</strong> para garantizarte frescura en cada mordida. 🧁
    </p>
    <div class="mt-10 grid grid-cols-1 sm:grid-cols-3 gap-6">
      {#each [{ icon: "🌿", titulo: "100% Artesanal", desc: "Sin conservantes. Hecho en casa con amor." }, { icon: "📦", titulo: "A pedido", desc: "Lo preparamos especialmente para vos." }, { icon: "🚀", titulo: "Envío disponible", desc: "Coordinamos entrega o retiro." }] as item}
        <div class="bg-white rounded-2xl p-6 shadow-md border border-amber-100">
          <div class="text-4xl mb-3">{item.icon}</div>
          <h3 class="font-bold text-amber-900 text-lg">{item.titulo}</h3>
          <p class="text-amber-700 mt-1 text-sm">{item.desc}</p>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- ===================== PRODUCTOS ===================== -->
<section id="productos" class="py-16 px-4" style="background: #fff8f0;">
  <div class="max-w-6xl mx-auto">
    <div class="text-center mb-12">
      <h2 class="font-display text-3xl md:text-5xl text-amber-900 mb-3">
        Nuestros Sabores
      </h2>
      <p class="text-amber-700 text-lg">
        10 variedades disponibles · Productos a pedido
      </p>
      <div class="w-24 h-1 bg-amber-400 rounded-full mx-auto mt-4"></div>
    </div>

    <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-4">
      {#each sabores as s}
        <div
          class="product-card bg-white rounded-2xl overflow-hidden shadow-md border border-amber-100 cursor-pointer"
          role="button"
          tabindex="0"
          onclick={abrirWhatsapp}
          onkeydown={(e) => e.key === "Enter" && abrirWhatsapp()}
        >
          <div
            class="h-24 bg-gradient-to-br {s.color} flex items-center justify-center text-5xl"
          >
            {s.emoji}
          </div>
          <div class="p-3 text-center">
            <p class="font-bold text-amber-900 text-sm leading-tight">
              {s.nombre}
            </p>
            <p class="text-xs text-amber-600 mt-1">$5.000</p>
          </div>
        </div>
      {/each}
    </div>

    <div class="mt-10 text-center">
      <div
        class="inline-flex items-center gap-3 bg-amber-100 border border-amber-300 rounded-2xl px-6 py-4"
      >
        <span class="text-2xl">📋</span>
        <div class="text-left">
          <p class="font-bold text-amber-900">Productos a pedido</p>
          <p class="text-amber-700 text-sm">
            Escríbenos y coordinamos tu pedido 🍰
          </p>
        </div>
        <button
          onclick={abrirWhatsapp}
          class="bg-green-500 hover:bg-green-600 text-white font-bold py-2 px-5 rounded-full text-sm transition-all hover:scale-105 ml-2"
        >
          Pedir
        </button>
      </div>
    </div>
  </div>
</section>

<!-- ===================== GALERIA ===================== -->
<section class="py-16 px-4 bg-amber-50">
  <div class="max-w-5xl mx-auto">
    <div class="text-center mb-10">
      <h2 class="font-display text-3xl md:text-4xl text-amber-900 mb-2">
        Nuestros Productos
      </h2>
      <p class="text-amber-700">Fotos reales de nuestra cocina 📸</p>
      <div class="w-24 h-1 bg-rose-400 rounded-full mx-auto mt-4"></div>
    </div>
    <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
      {#each galeria as foto}
        <div
          class="product-card rounded-2xl overflow-hidden shadow-lg aspect-square"
        >
          <img
            src={foto.src}
            alt={foto.alt}
            class="w-full h-full object-cover"
            loading="lazy"
          />
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- ===================== CTA ===================== -->
<section
  class="py-16 px-4"
  style="background: linear-gradient(135deg, #5c2d0e 0%, #8b4513 100%);"
>
  <div class="max-w-3xl mx-auto text-center text-white">
    <div class="text-6xl mb-4">🧁</div>
    <h2 class="font-display text-3xl md:text-5xl mb-4">
      ¿Antojo de algo dulce?
    </h2>
    <p class="text-amber-200 text-lg mb-8">
      Escríbenos hoy y preparamos tu pedido especial.<br />
      ¡Regalos, eventos, o simplemente para consentirte! 💝
    </p>
    <button
      onclick={abrirWhatsapp}
      class="inline-flex items-center gap-3 bg-green-500 hover:bg-green-400 text-white font-bold py-4 px-10 rounded-full text-xl shadow-2xl transition-all hover:scale-105 active:scale-95"
    >
      <svg class="w-7 h-7" fill="currentColor" viewBox="0 0 24 24">
        <path
          d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"
        />
      </svg>
      Escribir a Mati
    </button>
  </div>
</section>

<!-- ===================== FOOTER ===================== -->
<footer class="bg-amber-900 text-amber-100 py-10 px-4 text-center">
  <div class="font-display text-2xl mb-2">Bocados de Mati</div>
  <p class="text-amber-300 mb-1">Budines artesanales hechos con amor 🧁</p>
  <p class="text-amber-400 text-sm">
    📱 +56 9 7708 2796 &nbsp;|&nbsp; Productos a pedido
  </p>
  <p class="text-amber-600 text-xs mt-4">
    © 2026 Bocados de Mati · Todos los derechos reservados
  </p>
</footer>

<!-- ===================== BURBUJAS FLOTANTES ===================== -->
<div class="fixed bottom-6 right-6 flex flex-col items-center gap-3 z-50">
  <!-- Tooltip Instagram -->
  <div class="group relative">
    <div
      class="absolute right-16 top-1/2 -translate-y-1/2 bg-white text-pink-600 font-bold text-sm px-3 py-1.5 rounded-xl shadow-lg whitespace-nowrap opacity-0 group-hover:opacity-100 transition-opacity pointer-events-none border border-pink-100"
    >
      ¡Síguenos en Instagram! 🩷
      <div
        class="absolute right-0 top-1/2 -translate-y-1/2 translate-x-2 w-2 h-2 bg-white rotate-45 border-r border-t border-pink-100"
      ></div>
    </div>
    <a
      href={INSTAGRAM}
      target="_blank"
      rel="noopener noreferrer"
      class="bubble-instagram flex items-center justify-center w-14 h-14 rounded-full shadow-2xl text-white transition-transform hover:scale-110 active:scale-95"
      style="background: linear-gradient(135deg, #f09433, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888);"
      aria-label="Instagram de Bocados de Mati"
    >
      <svg class="w-7 h-7" fill="currentColor" viewBox="0 0 24 24">
        <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zM12 0C8.741 0 8.333.014 7.053.072 2.695.272.273 2.69.073 7.052.014 8.333 0 8.741 0 12c0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98C8.333 23.986 8.741 24 12 24c3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98C15.668.014 15.259 0 12 0zm0 5.838a6.162 6.162 0 100 12.324 6.162 6.162 0 000-12.324zM12 16a4 4 0 110-8 4 4 0 010 8zm6.406-11.845a1.44 1.44 0 100 2.881 1.44 1.44 0 000-2.881z"/>
      </svg>
    </a>
  </div>

  <!-- Tooltip Facebook -->
  <div class="group relative">
    <div
      class="absolute right-16 top-1/2 -translate-y-1/2 bg-white text-blue-700 font-bold text-sm px-3 py-1.5 rounded-xl shadow-lg whitespace-nowrap opacity-0 group-hover:opacity-100 transition-opacity pointer-events-none border border-blue-100"
    >
      ¡Síguenos en Facebook! 💙
      <div
        class="absolute right-0 top-1/2 -translate-y-1/2 translate-x-2 w-2 h-2 bg-white rotate-45 border-r border-t border-blue-100"
      ></div>
    </div>
    <a
      href={FACEBOOK}
      target="_blank"
      rel="noopener noreferrer"
      class="bubble-facebook flex items-center justify-center w-14 h-14 rounded-full shadow-2xl text-white transition-transform hover:scale-110 active:scale-95"
      style="background: linear-gradient(135deg, #1877f2, #0a5fc4);"
      aria-label="Facebook de Bocados de Mati"
    >
      <svg class="w-7 h-7" fill="currentColor" viewBox="0 0 24 24">
        <path
          d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"
        />
      </svg>
    </a>
  </div>

  <!-- Tooltip WhatsApp -->
  <div class="group relative">
    <div
      class="absolute right-16 top-1/2 -translate-y-1/2 bg-white text-green-700 font-bold text-sm px-3 py-1.5 rounded-xl shadow-lg whitespace-nowrap opacity-0 group-hover:opacity-100 transition-opacity pointer-events-none border border-green-100"
    >
      ¡Escríbenos por WhatsApp! 💚
      <div
        class="absolute right-0 top-1/2 -translate-y-1/2 translate-x-2 w-2 h-2 bg-white rotate-45 border-r border-t border-green-100"
      ></div>
    </div>
    <button
      onclick={abrirWhatsapp}
      class="bubble-whatsapp flex items-center justify-center w-14 h-14 rounded-full shadow-2xl text-white transition-transform hover:scale-110 active:scale-95"
      style="background: linear-gradient(135deg, #25d366, #128c4f);"
      aria-label="WhatsApp de Bocados de Mati"
    >
      <svg class="w-7 h-7" fill="currentColor" viewBox="0 0 24 24">
        <path
          d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"
        />
      </svg>
    </button>
  </div>
</div>
