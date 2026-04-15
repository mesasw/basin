<script>
  import "../app.css";
  import { page } from '$app/stores';

  $: isActive = (path) => $page.url.pathname === path;

  const navItemClass = "group relative flex items-center justify-center w-full h-12";
  const iconContainer = "transition-all duration-300 z-10";
</script>

<main class="flex flex-row h-screen w-screen bg-[#0d0f0e] text-emerald-50/90 font-sans overflow-hidden">
  
  <div class="flex-1 h-full overflow-y-auto selection:bg-emerald-500/30">
    <slot />
  </div>

  <aside class="w-16 h-full flex flex-col items-center">
    
    <div class="w-full h-24 mb-6 flex items-center justify-center relative">
      <div class="absolute right-4 whitespace-nowrap font-mono font-black text-[14px] tracking-[0.5em] uppercase pointer-events-none select-none">
        <span class="text-emerald-400 drop-shadow-[0_0_10px_rgba(52,211,153,0.4)]">[LOGO]</span>
        <span class="text-emerald-50/20">BASIN</span>
      </div>
    </div>

    <nav class="w-full flex-1 bg-[#131614] border-l border-t border-emerald-900/20 flex flex-col items-center shadow-2xl rounded-tl-2xl">
      
      <div class="flex flex-col items-center gap-4 w-full px-2 pt-4">
        
        <div class="flex flex-col items-center gap-2 w-full">
          <a href="/" class={navItemClass}>
            {#if isActive('/')}
              <div class="absolute right-[-8px] w-1 h-8 bg-emerald-400 rounded-l-full shadow-[0_0_15px_rgba(52,211,153,0.6)]" />
            {/if}
            <div class="{iconContainer} {isActive('/') ? 'text-emerald-400 scale-110' : 'text-emerald-900 group-hover:text-emerald-500'}">
              <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M6 2 3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4Z"/><path d="M3 6h18"/><path d="M16 10a4 4 0 0 1-8 0"/></svg>
            </div>
          </a>

          <a href="/news" class={navItemClass}>
            {#if isActive('/news')}
              <div class="absolute right-[-8px] w-1 h-8 bg-emerald-400 rounded-l-full shadow-[0_0_15px_rgba(52,211,153,0.6)]" />
            {/if}
            <div class="{iconContainer} {isActive('/news') ? 'text-emerald-400 scale-110' : 'text-emerald-900 group-hover:text-emerald-500'}">
              <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 11a9 9 0 0 1 9 9"/><path d="M4 4a16 16 0 0 1 16 16"/><circle cx="5" cy="19" r="1"/></svg>
            </div>
          </a>
        </div>

        <div class="w-8 h-[1px] bg-emerald-900/30 my-2" />

        <div class="flex flex-col items-center gap-2 w-full">
          <a href="/library" class={navItemClass}>
            {#if isActive('/library')}
              <div class="absolute right-[-8px] w-1 h-8 bg-emerald-400 rounded-l-full shadow-[0_0_15px_rgba(52,211,153,0.6)]" />
            {/if}
            <div class="{iconContainer} {isActive('/library') ? 'text-emerald-400 scale-110' : 'text-emerald-900 group-hover:text-emerald-500'}">
              <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="7" height="7" x="3" y="3" rx="1"/><rect width="7" height="7" x="14" y="3" rx="1"/><rect width="7" height="7" x="14" y="14" rx="1"/><rect width="7" height="7" x="3" y="14" rx="1"/></svg>
            </div>
          </a>

          <a href="/screenshots" class={navItemClass}>
            {#if isActive('/screenshots')}
              <div class="absolute right-[-8px] w-1 h-8 bg-emerald-400 rounded-l-full shadow-[0_0_15px_rgba(52,211,153,0.6)]" />
            {/if}
            <div class="{iconContainer} {isActive('/screenshots') ? 'text-emerald-400 scale-110' : 'text-emerald-900 group-hover:text-emerald-500'}">
              <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14.5 4h-5L7 7H4a2 2 0 0 0-2 2v9a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V9a2 2 0 0 0-2-2h-3l-2.5-3Z"/><circle cx="12" cy="13" r="3"/></svg>
            </div>
          </a>

          <a href="/achievements" class={navItemClass}>
            {#if isActive('/achievements')}
              <div class="absolute right-[-8px] w-1 h-8 bg-emerald-400 rounded-l-full shadow-[0_0_15px_rgba(52,211,153,0.6)]" />
            {/if}
            <div class="{iconContainer} {isActive('/achievements') ? 'text-emerald-400 scale-110' : 'text-emerald-900 group-hover:text-emerald-500'}">
              <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M6 9H4.5a2.5 2.5 0 0 1 0-5H6"/><path d="M18 9h1.5a2.5 2.5 0 0 0 0-5H18"/><path d="M4 22h16"/><path d="M10 14.66V17c0 .55-.47.98-.97 1.21C7.85 18.75 7 20.24 7 22"/><path d="M14 14.66V17c0 .55.47.98.97 1.21C16.15 18.75 17 20.24 17 22"/><path d="M18 2H6v7a6 6 0 0 0 12 0V2Z"/></svg>
            </div>
          </a>

          <a href="/friends" class={navItemClass}>
            {#if isActive('/friends')}
              <div class="absolute right-[-8px] w-1 h-8 bg-emerald-400 rounded-l-full shadow-[0_0_15px_rgba(52,211,153,0.6)]" />
            {/if}
            <div class="{iconContainer} {isActive('/friends') ? 'text-emerald-400 scale-110' : 'text-emerald-900 group-hover:text-emerald-500'}">
              <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M22 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
            </div>
          </a>
        </div>
      </div>

      <div class="mt-auto flex flex-col items-center gap-4 w-full pb-6">
        <a href="/profile" class={navItemClass}>
          {#if isActive('/profile')}
            <div class="absolute right-[-8px] w-1 h-8 bg-emerald-400 rounded-l-full shadow-[0_0_15px_rgba(52,211,153,0.6)]" />
          {/if}
          <div class="w-7 h-7 rounded-full border-2 transition-all duration-300 {isActive('/profile') ? 'border-emerald-400 bg-emerald-400/20' : 'border-emerald-900 group-hover:border-emerald-600'} overflow-hidden" />
        </a>
        
        <a href="/admin" class="group relative flex items-center justify-center w-full h-12 transition-all duration-500 hover:rotate-90">
          <div class="text-emerald-900 group-hover:text-emerald-400">
            <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>
          </div>
        </a>
      </div>
    </nav>
  </aside>
</main>
