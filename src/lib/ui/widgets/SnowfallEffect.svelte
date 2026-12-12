<script>
  import { onMount } from "svelte";
  import { randomNum, randomize } from "$lib/utils.ts";

  let {
    count = 50
  } = $props();

  const shapes = ["❄️"]; // "❆", "❅"
  const portion = $derived(100 / count);
  let snowflakes = $state([]);

  onMount(() => {
    snowflakes = Array.from({ length: count }, (_, i) => ({
      shape: randomize(shapes),
      opacity: Math.min(100, randomNum(60, 100)) + "%",
      scale: randomNum(50, 125) + "%",
      verticalPosition: randomNum(-20, -5) + "vh",
      horizontalPosition: randomNum(i * portion, i * portion + portion - 1) + "%",
      delay: (randomNum(0, 1000) / 100).toFixed(2) + "s",
      fallDuration: randomNum(10, 15) + "s",
      windDuration: randomNum(4, 10) + "s",
      windDistance: (randomize([-1, 1]) * randomNum(30, 80)) + "px"
    }));
  });
</script>

<div class="snowfall-effect" aria-hidden="true">
  {#each snowflakes as snowflake}
    <div
      class="snowflake-anchor"
      style:scale={snowflake.scale}
      style:top={snowflake.verticalPosition}
      style:--left={snowflake.horizontalPosition}
      style:--delay={snowflake.delay}
      style:--fall-duration={snowflake.fallDuration}
      style:--wind-duration={snowflake.windDuration}
      style:--wind-distance={snowflake.windDistance}
    >
      <div
        class="snowflake"
        style:--opacity={snowflake.opacity}
        style:--delay={snowflake.delay}
        style:--fall-duration={snowflake.fallDuration}
      >
        {snowflake.shape}
      </div>
    </div>
  {/each}
</div>

<style>
  .snowflake-anchor {
    color: #fff;
    text-shadow: 0 0 5px #eeeeee;
    font-size: 1.5rem;
    position: fixed;
    z-index: 900;
    left: var(--left);
    user-select: none;
    pointer-events: none;

    animation-name: wind-animation;
    animation-duration: var(--wind-duration);
    animation-delay: var(--delay);
    animation-timing-function: ease-in-out;
    animation-iteration-count: infinite;
    animation-play-state: running;
  }

  .snowflake {
    animation-name: fall-animation;
    animation-duration: var(--fall-duration);
    animation-delay: var(--delay);
    animation-timing-function: linear;
    animation-iteration-count: infinite;
    animation-play-state: running;
  }

  @keyframes fall-animation {
    0% {
      transform: translateY(0) rotate(0deg);
      opacity: 0;
    }
    10% {
      opacity: var(--opacity);
    }
    90% {
      opacity: var(--opacity);
    }
    100% {
      transform: translateY(130vh) rotate(360deg);
      opacity: 0;
    }
  }

  @keyframes wind-animation {
    0%, 100% {
      transform: translateX(0);
    }
    50% {
      transform: translateX(var(--wind-distance));
    }
  }

  
  :global(body) {
    background: linear-gradient(
      125deg,
      #200019 0%,
      #4a2843 35%,
      #200019 65%,
      #3b1c35 100%
    );
    background-size: 260% 260%;
    animation: body-snow-wind 14s ease-in-out infinite;
  }

  @keyframes body-snow-wind {
    0% {
      background-position: 0% 25%;
    }
    50% {
      background-position: 100% 75%;
    }
    100% {
      background-position: 0% 25%;
    }
  }
</style>