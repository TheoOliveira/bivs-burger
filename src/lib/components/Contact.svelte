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

	const whatsappNumber = '+5511999999999';
	const whatsappMessage = encodeURIComponent(
		'Olá BIVS Burger! Gostaria de fazer um pedido ou tirar dúvidas.'
	);
	const whatsappLink = `https://wa.me/${whatsappNumber}?text=${whatsappMessage}`;
</script>

<section bind:this={ref} id="contact" class="w-full py-20 md:py-32 bg-dark-card px-4 md:px-8">
	<div class="container mx-auto">
		<!-- Section header -->
		<div class="text-center mb-16">
			<h2 class="text-4xl md:text-5xl font-black text-white mb-4">Encontre-nos</h2>
			<div class="w-20 h-1 bg-orange mx-auto mt-6 rounded-full" />
		</div>

		<!-- Contact info -->
		<div
			class="max-w-4xl mx-auto grid grid-cols-1 md:grid-cols-3 gap-8 mb-16"
			class:opacity-0={!isVisible}
			class:translate-y-8={!isVisible}
			class:opacity-100={isVisible}
			class:translate-y-0={isVisible}
		>
			<!-- Location -->
			<div class="p-6 md:p-8 rounded-lg bg-dark-bg border border-orange/20 text-center">
				<div class="text-5xl mb-4">📍</div>
				<h3 class="text-xl font-bold text-white mb-3">Localização</h3>
				<p class="text-gray-400">
					Circule pelas principais ruas da região. Acompanhe nossa localização em tempo real no
					WhatsApp.
				</p>
			</div>

			<!-- Phone -->
			<div class="p-6 md:p-8 rounded-lg bg-dark-bg border border-orange/20 text-center">
				<div class="text-5xl mb-4">📞</div>
				<h3 class="text-xl font-bold text-white mb-3">WhatsApp</h3>
				<p class="text-gray-400 mb-4">Faça seus pedidos rapidamente</p>
				<a
					href={whatsappLink}
					target="_blank"
					rel="noopener noreferrer"
					class="inline-block px-4 py-2 bg-orange text-white font-bold rounded hover:bg-orange/90 transition-all duration-300"
				>
					Enviar mensagem
				</a>
			</div>

			<!-- Hours -->
			<div class="p-6 md:p-8 rounded-lg bg-dark-bg border border-orange/20 text-center">
				<div class="text-5xl mb-4">⏰</div>
				<h3 class="text-xl font-bold text-white mb-3">Horário</h3>
				<div class="text-gray-400 text-sm">
					<p>Seg - Sex: 11h às 22h</p>
					<p>Sábado: 11h às 23h</p>
					<p>Domingo: 12h às 22h</p>
				</div>
			</div>
		</div>

		<!-- Main CTA -->
		<div class="max-w-2xl mx-auto text-center">
			<h3 class="text-3xl md:text-4xl font-black text-white mb-6">
				Pronto para saborear o melhor hambúrguer?
			</h3>
			<a
				href={whatsappLink}
				target="_blank"
				rel="noopener noreferrer"
				class="inline-block px-10 py-5 bg-orange text-white font-black text-lg rounded-lg hover:bg-orange/90 transition-all duration-300 transform hover:scale-105 shadow-lg shadow-orange/50"
			>
				💬 Chamar no WhatsApp
			</a>
		</div>
	</div>

	<!-- Footer -->
	<footer class="mt-20 pt-10 border-t border-orange/20">
		<div class="text-center text-gray-500 text-sm">
			<p>&copy; 2024 BIVS Burger. Todos os direitos reservados.</p>
			<p class="mt-2">Feito com ❤️ para os amantes de hambúrguer.</p>
		</div>
	</footer>
</section>
