<script setup lang="ts">
  import { ref } from 'vue';
  import { Link, useForm, usePage } from '@inertiajs/vue3';
  import adminReportRoutes from '@/routes/admin/report';
  import authRoutes from '@/routes/auth';
  import { home } from '@/routes';
  import loginRoutes from '@/routes/login';
  import registerRoutes from '@/routes/register';
  import reportRoutes from '@/routes/report';
  import type { Auth } from '@/types/auth';

  const page = usePage<{ auth: Auth }>();
  const logoutForm = useForm({});
  const isMenuOpen = ref(false);

  const logoUrl = '/images/logo-web.png';

  function logout(): void {
    logoutForm.post(authRoutes.logout().url);
  }
</script>

<template>
  <header class="border-b border-slate-200 bg-white/90">
    <nav
      class="mx-auto flex max-w-7xl flex-wrap items-center justify-between gap-3 px-4 py-3 sm:gap-4 sm:px-8 sm:py-4"
      aria-label="Navigasi utama"
    >
      <Link class="flex min-w-0 items-center gap-2 sm:gap-3" :href="home().url">
        <img
          class="h-12 w-12 shrink-0 bg-white object-contain p-0.5 sm:h-16 sm:w-16"
          :src="logoUrl"
          alt="Logo Fakultas Vokasi UNESA"
        />
        <span class="min-w-0 leading-tight">
          <span class="block text-sm font-bold text-slate-900">
            Lost &amp; Found
          </span>
          <span class="block text-xs text-slate-500">
            Fakultas Vokasi UNESA
          </span>
        </span>
      </Link>

      <button
        class="inline-flex h-10 w-10 items-center justify-center rounded-lg text-slate-700 hover:bg-slate-100 md:hidden"
        type="button"
        aria-controls="primary-navigation"
        :aria-expanded="isMenuOpen"
        :aria-label="isMenuOpen ? 'Tutup menu navigasi' : 'Buka menu navigasi'"
        @click="isMenuOpen = !isMenuOpen"
      >
        <svg
          v-if="!isMenuOpen"
          class="h-6 w-6"
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
          aria-hidden="true"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M4 6h16M4 12h16M4 18h16"
          />
        </svg>
        <svg
          v-else
          class="h-6 w-6"
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
          aria-hidden="true"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M6 18 18 6M6 6l12 12"
          />
        </svg>
        <span class="sr-only">
          {{ isMenuOpen ? 'Tutup menu navigasi' : 'Buka menu navigasi' }}
        </span>
      </button>

      <div
        id="primary-navigation"
        class="w-full flex-col items-stretch gap-1 text-sm md:flex md:w-auto md:flex-row md:items-center md:gap-2"
        :class="isMenuOpen ? 'flex' : 'hidden'"
      >
        <template v-if="page.props.auth.user">
          <Link
            class="w-full rounded-lg px-3 py-2 text-slate-700 hover:bg-slate-100 md:w-auto"
            :href="reportRoutes.index().url"
            @click="isMenuOpen = false"
          >
            Laporan
          </Link>
          <Link
            class="w-full rounded-lg px-3 py-2 text-slate-700 hover:bg-slate-100 md:w-auto"
            :href="reportRoutes.mine().url"
            @click="isMenuOpen = false"
          >
            Laporan saya
          </Link>
          <Link
            class="w-full rounded-lg px-3 py-2 text-slate-700 hover:bg-slate-100 md:w-auto"
            :href="reportRoutes.create().url"
            @click="isMenuOpen = false"
          >
            Buat laporan
          </Link>
          <Link
            v-if="page.props.auth.user.role === 'admin'"
            class="w-full rounded-lg px-3 py-2 text-slate-700 hover:bg-slate-100 md:w-auto"
            :href="adminReportRoutes.index().url"
            @click="isMenuOpen = false"
          >
            Panel admin
          </Link>
          <span class="hidden px-2 text-slate-500 sm:inline">
            {{ page.props.auth.user.name }}
          </span>
          <button
            class="w-full rounded-lg bg-red-600 px-3 py-2 text-left text-slate-100 hover:bg-red-700 disabled:opacity-50 md:w-auto"
            :disabled="logoutForm.processing"
            type="button"
            @click="
              isMenuOpen = false;
              logout();
            "
          >
            Keluar
          </button>
        </template>
        <template v-else>
          <Link
            class="w-full rounded-lg px-3 py-2 text-slate-700 hover:bg-slate-100 md:w-auto"
            :href="loginRoutes.create().url"
            @click="isMenuOpen = false"
          >
            Masuk
          </Link>
          <Link
            class="w-full rounded-lg bg-orange-600 px-3 py-2 font-medium text-white hover:bg-orange-700 md:w-auto"
            :href="registerRoutes.create().url"
            @click="isMenuOpen = false"
          >
            Daftar
          </Link>
        </template>
      </div>
    </nav>
  </header>
</template>
