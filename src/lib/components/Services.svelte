<script lang="ts">
	import { onMount } from 'svelte';

	let isVisible = false;
	let ref: HTMLElement;

	onMount(() => {
		const observer = new IntersectionObserver(
			([entry]) => {
				if (entry.isIntersecting) {
					isVisible = true;
				}
			},
			{ threshold: 0.1 }
		);

		observer.observe(ref);

		return () => observer.disconnect();
	});

	const services = [
		{
			icon: '🚚',
			title: 'Entrega Rápida',
			description: 'Localização em tempo real do nosso caminhão'
		},
		{
			icon: '📱',
			title: 'Pedidos Online',
			description: 'Faça seu pedido pelo WhatsApp com facilidade'
		},
		{
			icon: '⭐',
			title: 'Qualidade Premium',
			description: 'Ingredientes frescos e receita artesanal'
		},
		{
			icon: '💰',
			title: 'Preço Justo',
			description: 'Melhor custo-benefício da região'
		}
	];
</script>

<section bind:this={ref} class="w-full py-20 md:py-32 bg-dark-bg px-4 md:px-8">
	<div class="container mx-auto">
		<!-- Section header -->
		<div class="text-center mb-16">
			<h2 class="text-4xl md:text-5xl font-black text-white mb-4">Por que escolher</h2>
			<h3 class="text-3xl md:text-4xl text-orange">BIVS Burger?</h3>
			<div class="w-20 h-1 bg-orange mx-auto mt-6 rounded-full" />
		</div>

		<!-- Services grid -->
		<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 md:gap-8">
			{#each services as service, i}
				<div
					class="p-6 md:p-8 rounded-lg bg-dark-card border border-orange/20 hover:border-orange/50 transition-all duration-300 transform"
					class:opacity-0={!isVisible}
					class:translate-y-8={!isVisible}
					class:opacity-100={isVisible}
					class:translate-y-0={isVisible}
					style={`transition-delay: ${isVisible ? i * 100 : 0}ms`}
				>
					<div class="text-5xl mb-4">{service.icon}</div>
					<h3 class="text-xl font-bold text-white mb-3">{service.title}</h3>
					<p class="text-gray-400">{service.description}</p>
				</div>
			{/each}
		</div>
	</div>
</section>
