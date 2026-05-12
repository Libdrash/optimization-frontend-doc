<template>
  <div class="min-h-screen bg-[var(--color-bg)] text-[var(--color-text-dark)]">
    <NuxtRouteAnnouncer />
    <div class="ambient-bg" aria-hidden="true">
      <div class="orb orb-pink" />
      <div class="orb orb-green" />
    </div>

    <header
      class="sticky top-0 z-30 border-b border-black/5 bg-white/75 backdrop-blur"
    >
      <div
        class="mx-auto flex w-full max-w-6xl items-center justify-between gap-4 px-5 py-4 md:px-8"
      >
        <NuxtLink
          to="/react"
          class="font-brand text-2xl font-bold tracking-tight"
        >
          Frontes Optima
        </NuxtLink>

        <nav class="flex items-center gap-2" aria-label="Основная навигация">
          <NuxtLink to="/react" class="nav-link" active-class="nav-link-active">
            React
          </NuxtLink>
          <NuxtLink to="/vue" class="nav-link" active-class="nav-link-active">
            Vue
          </NuxtLink>
          <NuxtLink
            to="/common"
            class="nav-link"
            active-class="nav-link-active"
          >
            Общее
          </NuxtLink>
        </nav>
      </div>
    </header>

    <main class="mx-auto w-full max-w-6xl px-5 pb-16 pt-8 md:px-8 md:pt-10">
      <NuxtPage />
    </main>
  </div>
</template>
