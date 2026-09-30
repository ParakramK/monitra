<script lang="ts">
  import { Eye, EyeOff, Lock, LogIn, Mail } from "@lucide/svelte";

  let { onsuccess }: { onsuccess: () => void } = $props();
  let show = $state(false);
</script>

<div
  class="min-h-svh flex items-center justify-center bg-linear-to-br from-indigo-50 via-white to-violet-50 p-4"
>
  <div
    class="w-full max-w-md rounded-2xl border border-slate-200 bg-white p-8 shadow-xl"
  >
    <div class="mb-8 flex flex-col items-center text-center">
      <div
        class="mb-4 flex h-12 w-12 items-center justify-center rounded-xl bg-linear-to-br from-indigo-500 to-violet-600 text-white shadow-lg shadow-indigo-500/30"
      >
        <Lock size={22} />
      </div>
      <h1 class="text-2xl font-semibold tracking-tight text-slate-900">
        Welcome back
      </h1>
      <p class="mt-1 text-sm text-slate-500">
        Sign in to your account to continue
      </p>
    </div>

    <form
      class="space-y-5"
      onsubmit={(e) => {
        e.preventDefault();
        // no auth API exists yet — fake success; swap for POST /api/auth/login when backend is ready
        onsuccess();
      }}
    >
      <div>
        <label
          for="email"
          class="mb-1.5 block text-sm font-medium text-slate-700">Email</label
        >
        <div class="relative">
          <Mail
            size={16}
            class="pointer-events-none absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400"
          />
          <input
            id="email"
            name="email"
            type="email"
            required
            autocomplete="email"
            placeholder="you@example.com"
            class="w-full rounded-lg border border-slate-300 bg-slate-50 py-2.5 pl-10 pr-4 text-sm text-slate-900 placeholder-slate-400 outline-none transition focus:border-indigo-500 focus:bg-white focus:ring-4 focus:ring-indigo-500/10"
          />
        </div>
      </div>

      <div>
        <div class="mb-1.5 flex items-center justify-between">
          <label for="password" class="block text-sm font-medium text-slate-700"
            >Password</label
          >
          <a
            href="#forgot"
            class="text-xs font-medium text-indigo-600 hover:text-indigo-500"
            >Forgot password?</a
          >
        </div>
        <div class="relative">
          <Lock
            size={16}
            class="pointer-events-none absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400"
          />
          <input
            id="password"
            name="password"
            type={show ? "text" : "password"}
            required
            minlength="8"
            autocomplete="current-password"
            placeholder="••••••••"
            class="w-full rounded-lg border border-slate-300 bg-slate-50 py-2.5 pl-10 pr-11 text-sm text-slate-900 placeholder-slate-400 outline-none transition focus:border-indigo-500 focus:bg-white focus:ring-4 focus:ring-indigo-500/10"
          />
          <button
            type="button"
            onclick={() => (show = !show)}
            aria-label={show ? "Hide password" : "Show password"}
            class="absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 transition hover:text-slate-600"
          >
            {#if show}<EyeOff size={16} />{:else}<Eye size={16} />{/if}
          </button>
        </div>
      </div>

      <button
        type="submit"
        class="flex w-full items-center justify-center gap-2 rounded-lg bg-indigo-600 px-4 py-2.5 text-sm font-semibold text-white shadow-lg shadow-indigo-500/25 transition hover:bg-indigo-500 focus:ring-4 focus:ring-indigo-500/30 active:scale-[0.98]"
      >
        <LogIn size={16} />
        Sign in
      </button>
    </form>
  </div>
</div>
