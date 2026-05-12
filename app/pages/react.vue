<script setup lang="ts">
const tabs = [
  {
    id: "rendering",
    label: "Оптимизация рендеринга",
    title: "Оптимизация рендеринга",
    description:
      "Как уменьшать лишние перерисовки и держать компоненты быстрыми без переусложнения кода.",
    bullets: [
      "Замеряй узкие места в React DevTools Profiler до любых правок.",
      "Используй React.memo/useMemo/useCallback только там, где есть реальный выигрыш.",
      "Дроби большие компоненты, чтобы state не тянул каскадные рендеры.",
      "Стабилизируй пропсы и функции, которые уходят в memo-компоненты.",
    ],
    cards: [
      {
        id: "memo",
        title: "React.memo",
        short: "Пропускает рендер, если пропсы не изменились.",
        when: "Для часто рендерящихся дочерних компонентов с одинаковыми пропсами.",
        trap: "Сравнение пропсов тоже стоит ресурсов, не мемоизируй всё подряд.",
        code: `const UserCard = React.memo(function UserCard({ user }) {
  return <div>{user.name}</div>;
});`,
      },
      {
        id: "usememo",
        title: "useMemo",
        short: "Кэширует тяжёлые вычисления между рендерами.",
        when: "Для дорогих фильтраций, сортировок и агрегаций на больших наборах данных.",
        trap: "На простых вычислениях только усложняет компонент.",
        code: `const filtered = useMemo(() => {
  return items.filter((item) => item.active);
}, [items]);`,
      },
      {
        id: "usecallback",
        title: "useCallback",
        short: "Сохраняет ссылку на функцию между рендерами.",
        when: "Когда функция уходит в memo-компонент или зависимости эффектов.",
        trap: "Не превращай в ритуал: добавляй, только когда есть измеримая польза.",
        code: `const onSave = useCallback((payload) => {
  setData((prev) => [...prev, payload]);
}, []);`,
      },
      {
        id: "state-split",
        title: "Декомпозиция state",
        short: "Локализуй состояние ближе к месту использования.",
        when: "Когда один общий state триггерит ререндер половины экрана.",
        trap: "Глобальный state ради удобства часто бьёт по производительности.",
        code: `function Dashboard() {
  return (
    <>
      <FiltersPanel />
      <StatsPanel />
      <OrdersTable />
    </>
  );
}`,
      },
    ],
    mistakes: [
      "Мемоизация до замеров производительности.",
      "Передача новых объектов и функций в пропсы на каждом рендере.",
      "Слишком жирные компоненты с большим количеством state и эффектов.",
    ],
    checklist: [
      "Снять baseline в Profiler.",
      "Внести точечную оптимизацию.",
      "Сравнить результаты после изменений.",
      "Описать в Pull Request, зачем применена оптимизация.",
    ],
    links: [
      {
        title:
          "Оптимизация Frontend приложений (23 совета) | Оптимизация Web, полный курс 2024 [для новичков]",
        href: "https://www.youtube.com/watch?v=2P78umtYK-c&t=1601s",
      },
      {
        title:
          "Оптимизация в React: как и когда использовать memo, useCallback и useMemo",
        href: "https://www.youtube.com/watch?v=BafPMy2H4mg",
      },
    ],
  },
  {
    id: "lists-data",
    label: "Списки и данные",
    title: "Списки, сортировки и большие наборы данных",
    description:
      "Паттерны из видео для случаев, когда интерфейс тормозит на таблицах и длинных списках.",
    bullets: [
      "Для длинных списков используй виртуализацию, чтобы не держать весь DOM сразу.",
      "В сортировке не делай тяжёлые преобразования внутри comparator.",
      "На больших массивах сокращай лишние проходы по данным.",
      "Регулярно чисти мертвый код, чтобы не раздувать bundle.",
    ],
    cards: [
      {
        id: "virtualization",
        title: "Виртуализация",
        short: "Рисуется только видимая часть списка.",
        when: "Когда элементов сотни/тысячи и видна просадка скролла.",
        trap: "Нужны аккуратные размеры элементов и отдельная логика поиска.",
        code: `import { FixedSizeList as List } from "react-window";

<List height={480} itemCount={rows.length} itemSize={52} width="100%">
  {Row}
</List>`,
      },
      {
        id: "sorting",
        title: "Сортировка без лишних преобразований",
        short: "Нормализуй данные до sort, а не внутри sort.",
        when: "Когда сортируешь много записей и есть конвертация дат/чисел.",
        trap: "Comparator вызывается много раз, внутри него нельзя делать тяжелую работу.",
        code: `const normalized = items.map((item) => ({
  ...item,
  ts: Date.parse(item.createdAt),
}));

normalized.sort((a, b) => b.ts - a.ts);`,
      },
      {
        id: "one-pass",
        title: "Один проход вместо цепочки",
        short: "Иногда reduce быстрее и дешевле, чем filter+map+find.",
        when: "На горячих путях и больших наборах данных.",
        trap: "Не жертвуй читаемостью там, где данных мало.",
        code: `const result = items.reduce((acc, item) => {
  if (item.active && item.score > 80) acc.push(item.id);
  return acc;
}, [] as number[]);`,
      },
      {
        id: "knip",
        title: "Knip для неиспользуемого кода",
        short: "Ищет неиспользуемые файлы, экспорты и зависимости.",
        when: "Когда кодовая база растет и нужно держать её в форме.",
        trap: "Сначала проверь отчёт, потом удаляй, не авто-удаляй вслепую.",
        code: `npm i -D knip
npx knip`,
      },
    ],
    mistakes: [
      "Рендерить весь список сразу при больших данных.",
      "Делать Date.parse внутри sort-компаратора.",
      "Склеивать много проходов по массиву без причины.",
    ],
    checklist: [
      "Проверить размер списка и частоту обновления.",
      "Решить, нужна ли виртуализация.",
      "Оптимизировать сортировку и проходы.",
      "Сравнить до/после по времени рендера и скролла.",
    ],
    links: [
      {
        title:
          "Оптимизация Frontend приложений (23 совета) | Оптимизация Web, полный курс 2024 [для новичков]",
        href: "https://www.youtube.com/watch?v=2P78umtYK-c&t=1601s",
      },
    ],
  },
  {
    id: "events-effects",
    label: "События и эффекты",
    title: "События, эффекты и частые вызовы",
    description:
      "Вкладка про то, как не перегружать приложение лишними обработчиками и вызовами функций.",
    bullets: [
      "Всегда чисти подписки и слушатели в cleanup эффекта.",
      "Используй debounce для ввода и throttle для resize/scroll.",
      "Проверяй, что обработчики не пересоздаются без необходимости.",
      "Стабилизируй функции, если они критичны для производительности.",
    ],
    cards: [
      {
        id: "cleanup",
        title: "Cleanup в useEffect",
        short: "Без cleanup обработчики остаются жить после размонтирования.",
        when: "Любые addEventListener, таймеры, подписки, сокеты.",
        trap: "Утечки памяти и повторные срабатывания одного и того же события.",
        code: `useEffect(() => {
  const onResize = () => setWidth(window.innerWidth);
  window.addEventListener("resize", onResize);

  return () => window.removeEventListener("resize", onResize);
}, []);`,
      },
      {
        id: "debounce",
        title: "Debounce",
        short: "Вызывает функцию после паузы в событиях.",
        when: "Поиск, автосохранение, валидация при вводе текста.",
        trap: "Слишком большой таймаут ухудшает UX.",
        code: `const debouncedSearch = useMemo(
  () => debounce((value: string) => fetchUsers(value), 400),
  [],
);`,
      },
      {
        id: "throttle",
        title: "Throttle",
        short: "Ограничивает частоту вызовов до интервала.",
        when: "Scroll/resize/drag события, где нужен постоянный поток обновлений.",
        trap: "Неподходящий интервал делает UI рваным.",
        code: `const onScroll = useMemo(
  () => throttle(() => setScrollY(window.scrollY), 120),
  [],
);`,
      },
    ],
    mistakes: [
      "Не снимать обработчики при размонтировании компонента.",
      "Дёргать API на каждый символ без debounce.",
      "Вешать тяжёлую логику напрямую в scroll/resize.",
    ],
    checklist: [
      "Проверить cleanup всех эффектов с подписками.",
      "Добавить debounce/throttle на горячие события.",
      "Проверить частоту вызовов в DevTools Performance.",
    ],
    links: [
      {
        title:
          "Оптимизация Frontend приложений (23 совета) | Оптимизация Web, полный курс 2024 [для новичков]",
        href: "https://www.youtube.com/watch?v=2P78umtYK-c&t=1601s",
      },
    ],
  },
  {
    id: "loading-ux",
    label: "Загрузка и UX",
    title: "Ленивая загрузка, Web Worker и быстрый UX",
    description:
      "Практики из видео, которые ускоряют первый экран и делают интерфейс отзывчивым для пользователя.",
    bullets: [
      "Lazy-load тяжёлые React-модули через React.lazy + Suspense.",
      "Выноси CPU-heavy задачи в Web Worker.",
      "Используй optimistic update для мгновенной обратной связи.",
      "Мерь perceived performance, а не только миллисекунды сети.",
    ],
    cards: [
      {
        id: "lazy",
        title: "Ленивая загрузка компонентов",
        short: "Компонент грузится только когда реально нужен.",
        when: "Редкие модалки, админ-блоки, тяжёлые отчётные страницы.",
        trap: "Нужен корректный fallback, иначе пользователь видит пустоту.",
        code: `const ChartPanel = React.lazy(() => import("./ChartPanel"));

<Suspense fallback={<Spinner />}>
  <ChartPanel />
</Suspense>`,
      },
      {
        id: "worker",
        title: "Web Worker",
        short: "Тяжелые вычисления уходят из главного потока.",
        when: "Сложные расчеты, парсинг крупных файлов, дорогие трансформации.",
        trap: "Для простых задач издержки на worker не окупаются.",
        code: `const worker = new Worker(new URL("./calc.worker.ts", import.meta.url));
worker.postMessage(data);
worker.onmessage = (event) => setResult(event.data);`,
      },
      {
        id: "optimistic",
        title: "Optimistic update",
        short: "UI обновляется до ответа сервера.",
        when: "Чаты, лайки, todo-операции, где важна мгновенная реакция.",
        trap: "Нужна стратегия отката, если сервер вернул ошибку.",
        code: `setItems((prev) => [...prev, draftItem]);
try {
  await api.createItem(draftItem);
} catch {
  setItems((prev) => prev.filter((item) => item.id !== draftItem.id));
}`,
      },
    ],
    mistakes: [
      "Тянуть весь код приложения на первом экране.",
      "Выполнять тяжёлые вычисления прямо в рендере.",
      "Заставлять пользователя ждать сервер там, где можно показать результат сразу.",
    ],
    checklist: [
      "Проверить стартовый bundle и выделить кандидатов на lazy-load.",
      "Вынести тяжелые вычисления в worker при необходимости.",
      "Добавить optimistic update и rollback-сценарий.",
    ],
    links: [
      {
        title:
          "Оптимизация Frontend приложений (23 совета) | Оптимизация Web, полный курс 2024 [для новичков]",
        href: "https://www.youtube.com/watch?v=2P78umtYK-c&t=1601s",
      },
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
        Раздел React
      </p>
      <h1
        class="mt-3 font-brand text-3xl font-bold leading-tight text-[var(--color-text-dark)] md:text-4xl"
      >
        Учимся делать интерфейсы быстрее и понятнее
      </h1>
      <p
        class="mt-4 max-w-3xl text-base leading-relaxed text-[var(--color-text-gray)]"
      >
        Теперь материал из видео разложен по отдельным React-вкладкам, чтобы каждая тема изучалась как самостоятельный модуль.
      </p>
    </div>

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
        <h2
          class="font-brand text-2xl font-semibold text-[var(--color-text-dark)]"
        >
          {{ activeTab.title }}
        </h2>
        <p class="mt-3 text-base leading-relaxed text-[var(--color-text-gray)]">
          {{ activeTab.description }}
        </p>

        <ul
          class="mt-5 grid gap-3 text-sm leading-relaxed text-[var(--color-text-dark)] md:text-base"
        >
          <li
            v-for="point in activeTab.bullets"
            :key="point"
            class="rounded-xl border border-black/6 bg-gradient-to-r from-[#ffeaf2] via-white to-[#ecffe8] p-4"
          >
            {{ point }}
          </li>
        </ul>

        <section
          v-if="activeTab.links?.length"
          class="mt-8 rounded-2xl border border-black/6 bg-gradient-to-br from-[#fff8fb] via-white to-[#f4fff2] p-5"
        >
          <h3
            class="font-brand text-xl font-semibold text-[var(--color-text-dark)]"
          >
            Полезные ссылки
          </h3>
          <ol class="mt-4 grid gap-3 text-sm md:text-base">
            <li
              v-for="link in activeTab.links"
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

        <div class="mt-8 grid gap-4 lg:grid-cols-2">
          <article
            v-for="card in activeTab.cards"
            :key="card.id"
            class="rounded-2xl border border-black/6 bg-[#fffefe] p-5 shadow-[0_8px_24px_rgb(15_23_42_/_6%)]"
          >
            <h3
              class="font-brand text-xl font-semibold text-[var(--color-text-dark)]"
            >
              {{ card.title }}
            </h3>
            <p
              class="mt-2 text-sm leading-relaxed text-[var(--color-text-gray)] md:text-base"
            >
              {{ card.short }}
            </p>
            <p
              class="mt-3 rounded-xl bg-[#f4fff2] px-3 py-2 text-sm text-black/85"
            >
              <span class="font-semibold">Когда применять:</span>
              {{ card.when }}
            </p>
            <p
              class="mt-2 rounded-xl bg-[#fff4f8] px-3 py-2 text-sm text-black/85"
            >
              <span class="font-semibold">Осторожно:</span>
              {{ card.trap }}
            </p>
            <pre
              class="mt-4 overflow-x-auto rounded-xl border border-black/8 bg-[#111111] p-4 text-xs leading-relaxed text-[#f2f2f2] md:text-sm"
            ><code>{{ card.code }}</code></pre>
          </article>
        </div>

        <div class="mt-8 grid gap-4 lg:grid-cols-2">
          <section class="rounded-2xl border border-black/6 bg-white p-5">
            <h3
              class="font-brand text-xl font-semibold text-[var(--color-text-dark)]"
            >
              Частые ошибки
            </h3>
            <ul
              class="mt-4 grid gap-3 text-sm leading-relaxed text-[var(--color-text-dark)] md:text-base"
            >
              <li
                v-for="item in activeTab.mistakes"
                :key="item"
                class="rounded-xl bg-[#fff6fa] p-3"
              >
                {{ item }}
              </li>
            </ul>
          </section>

          <section class="rounded-2xl border border-black/6 bg-white p-5">
            <h3
              class="font-brand text-xl font-semibold text-[var(--color-text-dark)]"
            >
              Чеклист перед Pull Request (PR)
            </h3>
            <ul
              class="mt-4 grid gap-3 text-sm leading-relaxed text-[var(--color-text-dark)] md:text-base"
            >
              <li
                v-for="item in activeTab.checklist"
                :key="item"
                class="rounded-xl bg-[#f3fff1] p-3"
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
