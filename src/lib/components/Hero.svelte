<script lang="ts">
	import { onMount } from 'svelte';

	let isLoaded = false;

	onMount(() => {
		isLoaded = true;
	});
</script>

<section
	class="relative w-full min-h-screen bg-gradient-to-br from-dark-bg via-dark-bg to-orange/5 flex items-center justify-center overflow-hidden"
>
	<!-- Animated background elements -->
	<div class="absolute inset-0 overflow-hidden">
		<div
			class="absolute top-20 left-10 w-72 h-72 bg-orange opacity-10 rounded-full blur-3xl"
			class:animate-pulse-glow={isLoaded}
		/>
		<div
			class="absolute bottom-20 right-10 w-96 h-96 bg-orange opacity-5 rounded-full blur-3xl"
			class:animate-pulse-glow={isLoaded}
		/>
	</div>

	<!-- Content -->
	<div class="relative z-10 container mx-auto px-4 md:px-8 text-center">
		<div
			class="transform transition-all duration-700 delay-100"
			class:opacity-0={!isLoaded}
			class:translate-y-8={!isLoaded}
			class:opacity-100={isLoaded}
			class:translate-y-0={isLoaded}
		>
			<!-- Logo placeholder -->
			<div class="mb-8 inline-block">
				<div class="w-20 h-20 bg-orange rounded-full flex items-center justify-center">
					<span class="text-3xl font-black text-white">B</span>
				</div>
			</div>

			<h1 class="text-5xl md:text-7xl font-black mb-6 text-white leading-tight">
				BIVS <span class="text-orange">Burger</span>
			</h1>

			<p class="text-xl md:text-2xl text-gray-300 mb-12 max-w-2xl mx-auto">
				O melhor hambúrguer artesanal da cidade direto do nosso food truck
			</p>

			<!-- CTA Buttons -->
			<div class="flex flex-col sm:flex-row gap-4 justify-center mb-16">
				<a
					href="#contact"
					class="inline-block px-8 py-4 bg-orange text-white font-bold rounded-lg hover:bg-orange/90 transition-all duration-300 transform hover:scale-105"
				>
					Encontre nosso caminhão
				</a>
				<a
					href="#products"
					class="inline-block px-8 py-4 border-2 border-orange text-orange font-bold rounded-lg hover:bg-orange/10 transition-all duration-300"
				>
					Ver cardápio
				</a>
			</div>
		</div>

		<!-- Scroll indicator -->
		<div
			class="absolute bottom-10 left-1/2 transform -translate-x-1/2 animate-bounce"
			class:opacity-0={!isLoaded}
		>
			<svg class="w-6 h-6 text-orange" fill="none" stroke="currentColor" viewBox="0 0 24 24">
				<path
					stroke-linecap="round"
					stroke-linejoin="round"
					stroke-width={2}
					d="M19 14l-7 7m0 0l-7-7m7 7V3"
				/>
			</svg>
		</div>
	</div>
</section>

<style>
	:global(.animate-pulse-glow) {
		animation: pulseGlow 2s ease-in-out infinite;
	}

	@keyframes pulseGlow {
		0%,
		100% {
			opacity: 0.1;
		}
		50% {
			opacity: 0.2;
		}
	}
</style>
