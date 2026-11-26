<script>
	import { page } from "$app/state";

	const isNotFound = $derived(page.status === 404);
	const title = $derived(isNotFound ? "Stránka sa nenašla" : "Niečo sa pokazilo");
	const message = $derived(
		isNotFound
			? "Táto stránka neexistuje. Možno bol model presunutý na iné poschodie alebo je odkaz nesprávny."
			: page.error?.message || "Nastala neočakávaná chyba. Skúste to prosím o chvíľu znova."
	);
</script>

<svelte:head>
	<title>{page.status} – {title}</title>
</svelte:head>

<div class="py-16">
	<div class="flex min-h-[50vh] flex-col items-center justify-center text-center">
		<svg
			xmlns="http://www.w3.org/2000/svg"
			width="64"
			height="64"
			viewBox="0 0 24 24"
			fill="none"
			stroke="currentColor"
			stroke-width="1.5"
			stroke-linecap="round"
			stroke-linejoin="round"
			class="mb-6 text-aviation-accent"
			aria-hidden="true"
		>
			<path
				d="M17.8 19.2 16 11l3.5-3.5C21 6 21.5 4 21 3c-1-.5-3 0-4.5 1.5L13 8 4.8 6.2c-.5-.1-.9.1-1.1.5l-.3.5c-.2.5-.1 1 .3 1.3L9 12l-2 3H4l-1 1 3 2 2 3 1-1v-3l3-2 3.5 5.3c.3.4.8.5 1.3.3l.5-.2c.4-.3.6-.7.5-1.2z"
			/>
		</svg>

		<p class="text-7xl font-black tracking-tighter text-aviation-blue/10">{page.status}</p>

		<h2 class="mt-2 text-3xl font-black uppercase tracking-tighter text-aviation-blue">
			{title}
		</h2>

		<p class="mt-4 max-w-md text-slate-500">{message}</p>

		<a
			href="/"
			class="mt-10 inline-flex items-center gap-2 rounded-xl bg-aviation-blue px-6 py-3 font-bold text-white shadow-lg transition-colors duration-300 hover:bg-aviation-accent"
		>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				width="20"
				height="20"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
				aria-hidden="true"
			>
				<line x1="19" y1="12" x2="5" y2="12" />
				<polyline points="12 19 5 12 12 5" />
			</svg>
			Späť na zbierku
		</a>
	</div>
</div>
