<script>
    import { fly } from 'svelte/transition'
    import { onMount } from 'svelte';
    import { DotLottieSvelte } from "@lottiefiles/dotlottie-svelte";

    let visible = $state(false);

    onMount(() => {
        visible = true;
    })
</script>

<style>
.page {
    min-height: 100vh;
    padding: 36px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.content-box {
    width: 100%;
    min-height: calc(100vh - 72px);
    border-radius: 7px;

    display: flex;
    align-items: center;
    justify-content: center;
}

.content {
    width: 65%;
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    gap: 10px;
}

.header {
    width: 80%;
    margin: 0;
    padding: 12px 12px;
    display: flex;
    flex-direction: row;
    flex-wrap: nowrap;
}

h1 {
    width: 80%;
    margin: 0;
    padding: 0;
    display: flex;
    align-items: center;     /* Centers vertically */
    justify-content: center; /* Centers horizontally */
    font-size: clamp(24px, 4vw, 48px);
    font-weight: 600;
}

.gif {
    width: 20%;
    min-height: 0;
    overflow: hidden;
    transform: scaleX(-1) scale(2.5);
    aspect-ratio: 1 / 1;
}

p {
    width: 75%;
    margin: 0;
    padding: 10px;
    border: 10px solid white;
    border-radius: 7px;
    font-size: clamp(14px, 2vw, 20px);
}

@media (max-width: 600px) {
    .page {
        padding: 20px;
    }

    .content-box {
        min-height: calc(100vh - 40px);
    }

    .content {
        width: 100%;
    }

    .header {
        width: 100%;
        padding: 8px;
    }

    h1 {
        font-size: clamp(24px, 7vw, 36px);
    }

    .gif {
        transform: scaleX(-1) scale(2);
    }

    p {
        width: 100%;
        padding: 8px;
        border-width: 7px;
        font-size: clamp(14px, 3.8vw, 18px);
    }
}
</style>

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
