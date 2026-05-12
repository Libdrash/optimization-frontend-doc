<script setup lang="ts">
const usefulLinks = [
  {
    title:
      "Оптимизация Frontend приложений (23 совета) | Оптимизация Web, полный курс 2024 [для новичков]",
    href: "https://www.youtube.com/watch?v=2P78umtYK-c&t=1601s",
  },
  {
    title: "Preload, prefetch и другие теги (Habr)",
    href: "https://habr.com/ru/articles/445264/",
  },
  {
    title: "Lighthouse в Chrome DevTools",
    href: "https://developer.chrome.com/docs/lighthouse/overview",
  },
  {
    title: "Web.dev: как работать с изображениями в web",
    href: "https://web.dev/learn/images",
  },
];

const tabs = [
  {
    id: "assets",
    label: "Ассеты",
    title: "Картинки, SVG, шрифты, анимации",
    description:
      "Всё, что уменьшает вес фронта ещё до запуска JavaScript и ускоряет первую загрузку.",
    bullets: [
      "Переводи изображения в WebP/AVIF и дополнительно сжимай.",
      "Для простых анимаций выбирай Lottie вместо GIF/видео.",
      "Шрифты подключай в WOFF2 и удаляй редко используемые гарнитуры.",
      "SVG-иконки прогоняй через SVGO (ручной или автоматический пайплайн).",
    ],
    quickStart: [
      "Собери список самых тяжелых изображений и сожми их в первую очередь.",
      "Проверь шрифты: сколько реально используется на странице.",
      "Добавь автоматическое сжатие SVG в процесс сборки.",
    ],
    pitfalls: [
      "Оставлять PNG/JPEG для всего подряд без причины.",
      "Тянуть несколько шрифтов ради 1-2 надписей.",
      "Использовать GIF там, где можно Lottie или CSS-анимацию.",
    ],
  },
  {
    id: "loading-network",
    label: "Загрузка и сеть",
    title: "Приоритеты загрузки и сетевые оптимизации",
    description:
      "Управление тем, что и когда должен скачать браузер, чтобы UI показывался быстрее.",
    bullets: [
      "Для неключевых изображений используй loading=\"lazy\".",
      "Критичные ресурсы грузи через preload, второстепенные через prefetch.",
      "Для script применяй defer/async, чтобы не блокировать HTML-парсинг.",
      "Для тяжёлых API-запросов обсуждай уменьшение payload и формат передачи.",
    ],
    quickStart: [
      "Найди и пометь hero-ресурсы на preload.",
      "Проверь сторонние скрипты и проставь defer там, где возможно.",
      "Замерь waterfall до/после правок в Network.",
    ],
    pitfalls: [
      "Проставить preload всем ресурсам и перегрузить сеть.",
      "Оставлять блокирующие script в head без необходимости.",
      "Не отслеживать фактический порядок загрузки в DevTools.",
    ],
  },
  {
    id: "code-architecture",
    label: "Код и архитектура",
    title: "Чистота кодовой базы и стоимость вычислений",
    description:
      "Техники, которые сокращают лишние вычисления и удерживают проект компактным.",
    bullets: [
      "Удаляй неиспользуемый код и файлы (например, через knip).",
      "Проверяй более легковесные альтернативы библиотек.",
      "На больших данных уменьшай число проходов по массивам/объектам.",
      "В сортировках нормализуй данные заранее, не внутри comparator.",
    ],
    quickStart: [
      "Запусти knip и выпиши безопасные удаления.",
      "Проверь топ-5 тяжелых зависимостей в bundle analyzer.",
      "Вынеси горячие преобразования данных в отдельные утилиты.",
    ],
    pitfalls: [
      "Оптимизировать микрокейсы ценой читаемости всего проекта.",
      "Смешивать сложные преобразования прямо в JSX/шаблонах.",
      "Дублировать логику вместо общего утилитарного слоя.",
    ],
  },
  {
    id: "diagnostics",
    label: "Диагностика",
    title: "Проверка гипотез и контроль результата",
    description:
      "Оптимизация без замеров часто обманчива, поэтому фокус на инструментах контроля.",
    bullets: [
      "Регулярно запускай Lighthouse и фиксируй проблемные метрики.",
      "Смотри в DevTools неиспользуемый CSS/JS и избыточные ресурсы.",
      "После каждой правки делай повторный замер и сравнивай с baseline.",
      "Документируй в задачах, какие оптимизации дали реальный эффект.",
    ],
    quickStart: [
      "Сними baseline перед серией оптимизаций.",
      "Привяжи отчёты Lighthouse к PR/задачам.",
      "Фиксируй только измеримые улучшения в changelog.",
    ],
    pitfalls: [
      "Опираться только на субъективное " + '"стало быстрее"' + ".",
      "Сравнивать замеры на разных условиях сети/железа.",
      "Править всё подряд без приоритизации по влиянию.",
    ],
  },
];

const activeTabId = ref(tabs[0].id);
const activeTab = computed(
  () => tabs.find((tab) => tab.id === activeTabId.value) ?? tabs[0],
);
</script>

<template>
  <section class="space-y-6">
    <div class="content-card p-6 md:p-8">
      <p
        class="text-xs font-semibold uppercase tracking-[0.22em] text-[var(--color-text-gray)]"
      >
        Раздел Общее
      </p>
      <h1
        class="mt-3 font-brand text-3xl font-bold text-[var(--color-text-dark)]"
      >
        Общая база фронтенд-оптимизации
      </h1>
      <p
        class="mt-4 max-w-3xl text-base leading-relaxed text-[var(--color-text-gray)]"
      >
        Полезные ссылки закреплены сверху для всех тем, а ниже можно переключать вкладки и изучать каждую область отдельно.
      </p>
    </div>

    <section class="content-card rounded-2xl border border-black/6 bg-gradient-to-br from-[#fff8fb] via-white to-[#f3fff1] p-5 md:p-6">
      <h2 class="font-brand text-xl font-semibold text-[var(--color-text-dark)]">
        Полезные ссылки
      </h2>
      <ol class="mt-4 grid gap-3 text-sm md:text-base">
        <li
          v-for="link in usefulLinks"
          :key="link.href"
          class="rounded-xl border border-black/6 bg-white/90 p-4"
        >
          <a
            :href="link.href"
            target="_blank"
            rel="noreferrer"
            class="font-semibold leading-relaxed text-[var(--color-text-dark)] underline decoration-[#33f511] decoration-2 underline-offset-4 transition hover:text-black"
          >
            {{ link.title }}
          </a>
        </li>
      </ol>
    </section>

    <div class="content-card p-4 md:p-6">
      <div class="mb-5 flex flex-wrap gap-2 border-b border-black/5 pb-4">
        <button
          v-for="tab in tabs"
          :key="tab.id"
          type="button"
          class="rounded-full px-4 py-2 text-sm font-semibold transition"
          :class="[
            activeTabId === tab.id
              ? 'bg-[var(--color-green-fresh)] text-black shadow-[0_8px_18px_rgb(51_245_17_/_26%)]'
              : 'bg-black/5 text-[var(--color-text-gray)] hover:bg-black/10 hover:text-black',
          ]"
          @click="activeTabId = tab.id"
        >
          {{ tab.label }}
        </button>
      </div>

      <article class="rounded-2xl border border-black/5 bg-white p-5 md:p-7">
        <h2 class="font-brand text-2xl font-semibold text-[var(--color-text-dark)]">
          {{ activeTab.title }}
        </h2>
        <p class="mt-3 text-base leading-relaxed text-[var(--color-text-gray)]">
          {{ activeTab.description }}
        </p>

        <ul class="mt-5 grid gap-3 text-sm leading-relaxed text-[var(--color-text-dark)] md:text-base">
          <li
            v-for="point in activeTab.bullets"
            :key="point"
            class="rounded-xl border border-black/6 bg-gradient-to-r from-[#ffeaf2] via-white to-[#ecffe8] p-4"
          >
            {{ point }}
          </li>
        </ul>

        <div class="mt-8 grid gap-4 lg:grid-cols-2">
          <section class="rounded-2xl border border-black/6 bg-white p-5">
            <h3 class="font-brand text-xl font-semibold text-[var(--color-text-dark)]">
              Быстрый старт
            </h3>
            <ul class="mt-4 grid gap-3 text-sm leading-relaxed text-[var(--color-text-dark)] md:text-base">
              <li
                v-for="item in activeTab.quickStart"
                :key="item"
                class="rounded-xl bg-[#f3fff1] p-3"
              >
                {{ item }}
              </li>
            </ul>
          </section>

          <section class="rounded-2xl border border-black/6 bg-white p-5">
            <h3 class="font-brand text-xl font-semibold text-[var(--color-text-dark)]">
              Частые ошибки
            </h3>
            <ul class="mt-4 grid gap-3 text-sm leading-relaxed text-[var(--color-text-dark)] md:text-base">
              <li
                v-for="item in activeTab.pitfalls"
                :key="item"
                class="rounded-xl bg-[#fff6fa] p-3"
              >
                {{ item }}
              </li>
            </ul>
          </section>
        </div>
      </article>
    </div>
  </section>
</template>
