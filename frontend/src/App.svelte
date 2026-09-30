<script lang="ts">
  import Login from './lib/Login.svelte'

  let logged = $state(false)
</script>

{#if logged}
  <main class="flex min-h-svh flex-col items-center justify-center gap-4 bg-slate-50 p-4 text-center">
    <h1 class="text-3xl font-semibold tracking-tight text-slate-900">You're in</h1>
    <p class="text-sm text-slate-500">Signed in — dashboard goes here.</p>
    <button
      onclick={() => (logged = false)}
      class="mt-2 rounded-lg border border-slate-300 bg-white px-4 py-2 text-sm font-medium text-slate-700 shadow-sm transition hover:bg-slate-100"
    >
      Sign out
    </button>
  </main>
{:else}
  <Login onsuccess={() => (logged = true)} />
{/if}
