<script lang="ts">
    import { HouseIcon, MailIcon, MaximizeIcon, WalletIcon } from "@lucide/svelte";
    import { openURL, toggleFullscreen } from "src/ts/globalApi.svelte";
    import { isTauri } from "src/ts/platform"

</script>
<svelte:head>
    <script async defer src="https://buttons.github.io/buttons.js"></script>
</svelte:head>

<div class="flex gap-2 items-center mt-2">
  {#if !isTauri}
    <a class="github-button mt-4" href="https://github.com/kwaroran/risuAI" data-color-scheme="no-preference: dark; light: dark; dark: dark;" data-size="large" data-show-count="true" aria-label="Star kwaroran/risuAI on GitHub">Star</a>
  {:else}
    <button aria-label="Open GitHub" onclick={() => {
      openURL("https://github.com/kwaroran/risuAI")
    }}>
      <img src={`${import.meta.env.BASE_URL}icon/github-mark-white.svg`} width="24" alt="github" />
    </button>
  {/if}
  <button aria-label="Open RisuAI website" class="text-textcolor" onclick={() => {
    openURL("https://risuai.net/")
  }}>
    <HouseIcon size={24} />
  </button>
  <button aria-label="Open Patreon" class="text-textcolor" onclick={() => {
    openURL("https://www.patreon.com/RisuAI")
  }}>
    <WalletIcon size={24} />
  </button>
  <button aria-label="Send email" class="text-textcolor" onclick={() => {
    openURL("mailto:risuai@proton.me")
  }}>
    <MailIcon size={24} />
  </button>
  {#if !isTauri}
    <button aria-label="Toggle fullscreen" class="text-textcolor" onclick={() => {
      toggleFullscreen()
    }}>
      <MaximizeIcon size={24} />
    </button>
  {/if}
</div>