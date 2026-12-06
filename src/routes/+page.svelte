<script>
    import { fly } from 'svelte/transition'
    import { onMount } from 'svelte';
    import { DotLottieSvelte } from "@lottiefiles/dotlottie-svelte";

    let visible = $state(false);

    onMount(() => {
        visible = true;
    })
</script>

{#if visible}
<main class="page">
  <section class="content-box">
    <div class="content">
			<div class="header">
				<h1 transition:fly={{ x: -300, duration: 1500, opacity: 1 }}>
					Runout Ranker
				</h1>
				<div class="gif">
				  <DotLottieSvelte
						src="/animations/wickets.lottie"
						autoplay
						segment={[0, 30]}
					/>
				</div>
			</div>
      <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat</p>
    </div>
  </section>
</main>
{/if}
