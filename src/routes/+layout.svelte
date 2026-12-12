<script>
  import "../app.css";
  import "$lib/styles/colors.css";
  import { browser } from "$app/environment";
  import colors from "$lib/values/colors.ts";
  import SnowfallEffect from "$lib/ui/widgets/SnowfallEffect.svelte";

  const IS_SNOWFALL_SEASON = true;
  let snowfallEnabled = $state(
    IS_SNOWFALL_SEASON ? (
      browser ? (
        (localStorage.getItem("snowfall27") ?? "true") === "true"
      ) : true
    ) : null
  );

  $effect(() => {
    if (browser) {
      localStorage.setItem("snowfall27", snowfallEnabled ? "true" : "false");
    }
  });
</script>

<svelte:head>
  <meta name="theme-color" content={colors.surface}>
</svelte:head>

<slot />

{#if snowfallEnabled != null}
  {#if snowfallEnabled}
    <SnowfallEffect />
  {/if}
  
  <div style:text-align="center">
    <button
      on:click={() => snowfallEnabled = !snowfallEnabled}
      style:horizontal-align="center"
      style:border-radius="20px"
      style:opacity="30%">☃️ Tap to {snowfallEnabled ? "disable" : "enable"} snowfall</button>
  </div>
{/if}