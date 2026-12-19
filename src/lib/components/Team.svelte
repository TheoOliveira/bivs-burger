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

	const team = [
		{
			name: 'Chef Principal',
			role: 'Mestre dos Hambúrgueres',
			emoji: '👨‍🍳'
		},
		{
			name: 'Gerente',
			role: 'Atendimento ao Cliente',
			emoji: '👨‍💼'
		},
		{
			name: 'Assistente',
			role: 'Qualidade dos Produtos',
			emoji: '👩‍🍳'
		},
		{
			name: 'Motorista',
			role: 'Entregas Rápidas',
			emoji: '👨‍🚗'
		}
	];
</script>

<section bind:this={ref} class="w-full py-20 md:py-32 bg-dark-bg px-4 md:px-8">
	<div class="container mx-auto">
		<!-- Section header -->
		<div class="text-center mb-16">
			<h2 class="text-4xl md:text-5xl font-black text-white mb-4">Nosso Time</h2>
			<p class="text-lg text-gray-400 max-w-2xl mx-auto">
				Uma equipe dedicada a oferecer a melhor experiência culinária
			</p>
			<div class="w-20 h-1 bg-orange mx-auto mt-6 rounded-full" />
		</div>

		<!-- Team grid -->
		<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 md:gap-8">
			{#each team as member, i}
				<div
					class="p-8 rounded-lg bg-dark-card border border-orange/20 hover:border-orange/50 transition-all duration-300 text-center transform hover:scale-105"
					class:opacity-0={!isVisible}
					class:translate-y-8={!isVisible}
					class:opacity-100={isVisible}
					class:translate-y-0={isVisible}
					style={`transition-delay: ${isVisible ? i * 100 : 0}ms`}
				>
					<div class="text-7xl mb-4">{member.emoji}</div>
					<h3 class="text-xl font-bold text-white mb-2">{member.name}</h3>
					<p class="text-gray-400">{member.role}</p>
				</div>
			{/each}
		</div>

		<!-- About text -->
		<div class="mt-20 max-w-3xl mx-auto text-center">
			<p class="text-lg text-gray-300 leading-relaxed">
				Fundado com paixão por hambúrgueres artesanais, o <span class="font-bold text-orange"
					>BIVS Burger</span
				>
				nasceu da visão de levar qualidade e sabor autêntico direto até você. Nossa equipe trabalha diariamente
				para garantir que cada hambúrguer seja uma experiência única e inesquecível.
			</p>
		</div>
	</div>
</section>
