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

	const products = [
		{
			name: 'BIVS Clássico',
			description: 'Hambúrguer 180g, queijo, alface, tomate e maionese especial',
			price: 'R$ 32,00',
			image: '/images/burger1.jpg'
		},
		{
			name: 'BIVS Premium',
			description: 'Hambúrguer 200g, bacon, queijo cheddar, cebola roxa e molho especial',
			price: 'R$ 42,00',
			image: '/images/burger4.jpg'
		},
		{
			name: 'BIVS Duplo',
			description: 'Dois hambúrgueres 150g, dois queijos, bacon, e todos os acompanhamentos',
			price: 'R$ 48,00',
			image: '/images/burger1.jpg'
		},
		{
			name: 'BIVS Vegetariano',
			description: 'Burger de grão de bico, alface, tomate, cebola roxa e maionese de alho',
			price: 'R$ 35,00',
			image: '/images/burger4.jpg'
		},
		{
			name: 'Batata Frita Premium',
			description: 'Batata crocante com tempero especial e maionese da casa',
			price: 'R$ 15,00',
			image: '/images/burger1.jpg'
		},
		{
			name: 'Refrigerante',
			description: 'Refrigerante gelado de marca premium',
			price: 'R$ 8,00',
			image: '/images/burger4.jpg'
		}
	];
</script>

<section bind:this={ref} id="products" class="w-full py-20 md:py-32 bg-dark-card px-4 md:px-8">
	<div class="container mx-auto">
		<!-- Section header -->
		<div class="text-center mb-16">
			<h2 class="text-4xl md:text-5xl font-black text-white mb-4">Nosso Cardápio</h2>
			<div class="w-20 h-1 bg-orange mx-auto mt-6 rounded-full" />
		</div>

		<!-- Products grid -->
		<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 md:gap-8">
			{#each products as product, i}
				<div
					class="rounded-lg bg-dark-bg border border-orange/20 hover:border-orange/50 transition-all duration-300 transform hover:scale-105 hover:shadow-lg hover:shadow-orange/20 overflow-hidden"
					class:opacity-0={!isVisible}
					class:translate-y-8={!isVisible}
					class:opacity-100={isVisible}
					class:translate-y-0={isVisible}
					style={`transition-delay: ${isVisible ? i * 80 : 0}ms`}
				>
					<img src={product.image} alt={product.name} class="w-full h-48 object-cover" />
					<div class="p-6 md:p-8">
						<h3 class="text-2xl font-bold text-white mb-3">{product.name}</h3>
						<p class="text-gray-400 mb-6 text-sm">{product.description}</p>
						<div class="flex justify-between items-center">
							<span class="text-2xl font-black text-orange">{product.price}</span>
							<button
								class="px-4 py-2 bg-orange text-white font-bold rounded hover:bg-orange/90 transition-all duration-300"
							>
								Pedir
							</button>
						</div>
					</div>
				</div>
			{/each}
		</div>

		<!-- CTA -->
		<div class="mt-16 text-center">
			<p class="text-lg text-gray-400 mb-6">Deseja saber mais sobre nossos produtos?</p>
			<a
				href="#contact"
				class="inline-block px-8 py-4 bg-orange text-white font-bold rounded-lg hover:bg-orange/90 transition-all duration-300 transform hover:scale-105"
			>
				Fale conosco no WhatsApp
			</a>
		</div>
	</div>
</section>
