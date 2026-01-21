<script lang="ts">
	import { onMount } from 'svelte';
	import { fade, fly } from 'svelte/transition';

	const profile = {
		realName: 'Samuel Lucas',
		codeName: 'DevFxx',
		roles: ['Full-Stack Dev', 'DevOps', 'Android Dev'],
		location: 'Rio de Janeiro, BR',
		uptime: '3 Years',
		bio: 'Arquiteto de software focado em segurança ofensiva (Pentest) e construção de sistemas resilientes. Especialista em unir a performance do baixo nível (Go/Java) com a interatividade moderna (SvelteKit).',
		email: 'Samuellucas1pk.com'
	};

	const coreStack = ['SvelteKit', 'Go', 'Java'];

	const arsenal = [
		'HTML5',
		'CSS3',
		'Tailwind CSS',
		'JavaScript',
		'TypeScript',
		'Node.js',
		'Kotlin',
		'Qwik',
		'React',
		'Lua',
		'Docker',
		'Linux',
		'SQL',
		'NoSQL',
		'Redis',
		'Pentest',
		'APIs',
		'SEO',
		'Performance',
		'Responsividade',
		'OnClick'
	];

	const projects = [
		{
			title: 'Protocol_Zero',
			desc: 'API Gateway de alta performance escrita em Go.',
			status: 'DEPLOYED',
			stack: 'Go'
		},
		{
			title: 'Cyber_Dash',
			desc: 'Painel administrativo SvelteKit com dados em tempo real via WebSocket.',
			status: 'DEV',
			stack: 'SvelteKit'
		},
		{
			title: 'Droid_Sec',
			desc: 'App Android nativo (Kotlin) para análise de redes locais.',
			status: 'DEPLOYED',
			stack: 'Kotlin'
		}
	];

	const navLinks = [
		{ name: '~/home', href: '#hero' },
		{ name: '~/about', href: '#about' },
		{ name: '~/stack', href: '#tech' },
		{ name: '~/projects', href: '#projects' }
	];

	let mounted = false;
	let typedText = '';
	const fullText = `> Initiating sequence...\n> User: ${profile.codeName}\n> Status: ONLINE`;

	onMount(() => {
		mounted = true;
		let i = 0;
		const typeWriter = () => {
			if (i < fullText.length) {
				typedText += fullText.charAt(i);
				i++;
				setTimeout(typeWriter, 40);
			}
		};
		typeWriter();
	});
</script>

<svelte:head>
	<title>{profile.codeName} | {profile.roles[0]}</title>
	<meta
		name="description"
		content="Portfólio de {profile.realName} aka {profile.codeName}. Dev Full-Stack, DevOps e Android focado em SvelteKit, Go e Java."
	/>
	<meta
		name="keywords"
		content="SvelteKit, Go, Java, DevOps, Pentest, Fullstack, Developer, Rio de Janeiro"
	/>

	<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png" />
	<link rel="icon" type="image/png" sizes="32x32" href="/favicon-32x32.png" />
	<link rel="icon" type="image/png" sizes="16x16" href="/favicon-16x16.png" />
	<link rel="manifest" href="/site.webmanifest" />

	<meta property="og:title" content="{profile.codeName} // Portfolio" />
	<meta
		property="og:description"
		content="Especialista em SvelteKit, Go e Java. Operando de Rio de Janeiro, BR."
	/>
	<meta property="og:type" content="website" />
	<meta name="theme-color" content="#050505" />
</svelte:head>

<div class="scanlines pointer-events-none fixed inset-0 z-50 opacity-20"></div>

<div class="flex min-h-screen flex-col font-mono text-gray-300">
	<header
		class="fixed top-0 z-40 w-full border-b border-red-900/20 bg-[#050505]/80 backdrop-blur-md"
	>
		<div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-6">
			<div
				class="group cursor-pointer text-xl font-bold tracking-tighter transition-colors hover:text-red-500"
			>
				<span class="text-red-500 transition-colors group-hover:text-white">&lt;</span>
				{profile.codeName}
				<span class="text-red-500 transition-colors group-hover:text-white">/&gt;</span>
			</div>

			<nav class="hidden gap-8 text-xs font-bold md:flex" aria-label="Navegação Principal">
				{#each navLinks as link}
					<a
						href={link.href}
						class="relative py-1 transition-colors duration-300 before:absolute before:bottom-0 before:left-0 before:h-[1px] before:w-0 before:bg-red-500 before:transition-all hover:text-white hover:before:w-full"
					>
						{link.name}
					</a>
				{/each}
			</nav>

			<div
				class="animate-pulse border border-red-900 bg-red-900/10 px-2 py-0.5 text-[10px] text-red-500"
			>
				SYS.ONLINE
			</div>
		</div>
	</header>

	<main class="flex-grow pt-16">
		<section id="hero" class="relative flex min-h-[85vh] items-center justify-center px-6">
			<div
				class="absolute inset-0 z-0 opacity-[0.03]"
				style="background-image: linear-gradient(#ef4444 1px, transparent 1px), linear-gradient(90deg, #ef4444 1px, transparent 1px); background-size: 50px 50px;"
			></div>

			<div class="z-10 w-full max-w-4xl space-y-8">
				{#if mounted}
					<div
						class="h-24 text-sm leading-relaxed font-bold whitespace-pre-line text-red-500 md:h-32 md:text-xl"
						in:fade={{ duration: 1000 }}
					>
						{typedText}<span class="animate-pulse">_</span>
					</div>

					<div in:fly={{ y: 20, duration: 800, delay: 1000 }} class="space-y-4">
						<h1 class="text-4xl font-bold tracking-tight text-white md:text-7xl">
							BUILDING <span class="bg-red-900/10 px-2 text-red-600">SECURE</span><br />
							FUTURE SYSTEMS
						</h1>

						<div
							class="flex flex-wrap gap-3 text-xs font-bold tracking-widest text-gray-500 uppercase md:text-sm"
						>
							{#each profile.roles as role}
								<span
									class="cursor-default border border-gray-800 px-3 py-1 transition-colors hover:border-red-500 hover:text-red-500"
								>
									[{role}]
								</span>
							{/each}
						</div>
					</div>

					<div in:fly={{ y: 20, duration: 800, delay: 1400 }} class="pt-8">
						<a
							href="#projects"
							class="group inline-flex items-center gap-2 bg-red-600 px-8 py-3 font-bold text-black transition-all duration-300 hover:bg-white"
						>
							<span>EXPLORE_DATA</span>
							<svg
								class="h-4 w-4 transition-transform group-hover:translate-x-1"
								fill="none"
								stroke="currentColor"
								viewBox="0 0 24 24"
								><path
									stroke-linecap="round"
									stroke-linejoin="round"
									stroke-width="2"
									d="M14 5l7 7m0 0l-7 7m7-7H3"
								></path></svg
							>
						</a>
					</div>
				{/if}
			</div>
		</section>

		<section id="about" class="border-t border-gray-900 bg-zinc-900/30 px-6 py-24">
			<div class="mx-auto grid max-w-5xl items-start gap-16 md:grid-cols-[1.5fr_1fr]">
				<div class="space-y-8">
					<header>
						<h2 class="flex items-center gap-3 text-2xl font-bold text-white">
							<span class="text-sm text-red-500">01.</span> /USER_INFO
						</h2>
						<div class="mt-2 h-1 w-20 bg-red-600"></div>
					</header>

					<div class="space-y-4 text-sm leading-relaxed text-gray-400 md:text-base">
						<p>
							Identificado como <strong class="text-white">{profile.realName}</strong>.
							{profile.bio}
						</p>
						<p>
							Minha filosofia é simples: código limpo, infraestrutura imutável e segurança desde a
							primeira linha.
						</p>
					</div>

					<div
						class="group relative overflow-hidden border border-gray-800 bg-black p-6 font-mono text-xs shadow-2xl"
					>
						<div class="absolute top-0 right-0 p-2 text-[10px] opacity-50">bash</div>
						<div class="space-y-2">
							<div class="flex gap-2">
								<span class="text-red-500">root@devfxx:~$</span>
								<span class="text-white">uptime -p</span>
							</div>
							<div class="pl-4 text-green-500">up {profile.uptime}</div>

							<div class="flex gap-2 pt-2">
								<span class="text-red-500">root@devfxx:~$</span>
								<span class="text-white">cat /etc/location</span>
							</div>
							<div class="pl-4 text-yellow-500">"{profile.location}"</div>
						</div>
						<div
							class="absolute -inset-1 bg-red-500/20 opacity-0 blur-xl transition-opacity duration-500 group-hover:opacity-20"
						></div>
					</div>
				</div>

				<div class="group relative">
					<div
						class="relative aspect-[4/5] overflow-hidden border border-gray-800 bg-zinc-900 grayscale transition-all duration-500 hover:grayscale-0"
					>
						<div
							class="absolute inset-0 flex items-center justify-center bg-[url('https://www.transparenttextures.com/patterns/carbon-fibre.png')] text-gray-700"
						>
							<span class="text-xs tracking-widest">[ IMAGE_PLACEHOLDER ]</span>
						</div>
						<div
							class="absolute inset-0 bg-red-500/10 opacity-0 mix-blend-overlay transition-opacity group-hover:opacity-100"
						></div>
					</div>
					<div
						class="absolute -top-2 -right-2 h-6 w-6 border-t-2 border-r-2 border-red-500 transition-all group-hover:-top-3 group-hover:-right-3"
					></div>
					<div
						class="absolute -bottom-2 -left-2 h-6 w-6 border-b-2 border-l-2 border-red-500 transition-all group-hover:-bottom-3 group-hover:-left-3"
					></div>
				</div>
			</div>
		</section>

		<section id="tech" class="relative overflow-hidden px-6 py-24">
			<div
				class="pointer-events-none absolute top-40 -right-20 rotate-90 text-[15rem] font-bold text-white opacity-[0.02] select-none"
			>
				STACK
			</div>

			<div class="mx-auto max-w-6xl space-y-16">
				<div class="space-y-8">
					<h2 class="flex items-center gap-3 text-2xl font-bold text-white">
						<span class="text-sm text-red-500">02.</span> /MAIN_WEAPONS (FOCUS)
					</h2>
					<div class="grid grid-cols-1 gap-6 md:grid-cols-3">
						{#each coreStack as tech}
							<div
								class="group border border-red-900/30 bg-gradient-to-br from-zinc-900 to-black p-6 transition-all duration-300 hover:-translate-y-1 hover:border-red-500"
							>
								<div
									class="mb-2 text-4xl font-bold text-red-500 opacity-20 transition-opacity group-hover:opacity-100"
								>
									{tech.charAt(0)}
								</div>
								<h3 class="mb-2 text-xl font-bold text-white">{tech}</h3>
								<div
									class="h-0.5 w-0 bg-red-500 transition-all duration-500 ease-out group-hover:w-full"
								></div>
							</div>
						{/each}
					</div>
				</div>

				<div class="space-y-6">
					<h3 class="text-sm font-bold tracking-widest text-gray-500 uppercase">
						/FULL_ARSENAL_LOADED
					</h3>
					<div class="flex flex-wrap gap-3">
						{#each arsenal as tech}
							<div class="group relative cursor-default">
								<div
									class="absolute inset-0 bg-red-600 opacity-0 blur transition-opacity group-hover:opacity-20"
								></div>
								<div
									class="relative border border-gray-800 bg-[#0a0a0a] px-4 py-2 text-sm text-gray-300 transition-colors hover:border-red-500/50 hover:text-white"
								>
									<span class="mr-2 text-red-500 opacity-50 group-hover:opacity-100">></span>{tech}
								</div>
							</div>
						{/each}
					</div>
				</div>
			</div>
		</section>

		<section id="projects" class="border-t border-gray-900 bg-zinc-900/20 px-6 py-24">
			<div class="mx-auto max-w-6xl">
				<h2 class="mb-12 flex items-center gap-3 text-2xl font-bold text-white">
					<span class="text-sm text-red-500">03.</span> /DEPLOYMENTS
				</h2>

				<div class="grid gap-8 md:grid-cols-3">
					{#each projects as project}
						<article
							class="group relative flex flex-col overflow-hidden border border-gray-800 bg-black p-8 transition-all duration-300 hover:border-red-500/30"
						>
							<div
								class="absolute inset-0 bg-gradient-to-b from-transparent to-red-900/5 opacity-0 transition-opacity group-hover:opacity-100"
							></div>

							<div class="relative z-10">
								<div class="mb-6 flex items-start justify-between">
									<div
										class="icon-code text-4xl font-bold text-gray-800 transition-colors group-hover:text-red-900/40"
									>
										&lt;/&gt;
									</div>
									<span
										class="border border-gray-700 px-2 py-1 text-[10px] font-bold text-gray-400 transition-colors group-hover:border-red-500 group-hover:text-red-500"
									>
										{project.status}
									</span>
								</div>

								<h3
									class="mb-3 text-xl font-bold text-white transition-colors group-hover:text-red-400"
								>
									{project.title}
								</h3>

								<p class="mb-6 text-sm leading-relaxed text-gray-400">
									{project.desc}
								</p>

								<ul class="mt-auto flex gap-4 font-mono text-xs text-gray-500">
									<li>#{project.stack}</li>
								</ul>
							</div>
						</article>
					{/each}
				</div>
			</div>
		</section>
	</main>

	<footer class="border-t border-red-900/20 py-8 text-center font-mono text-xs text-gray-600">
		<p>
			<span class="text-red-500">DevFxx</span>_SYSTEM // 2026
			<br class="md:hidden" />
			Powered by <span class="text-white">SvelteKit</span> +
			<span class="text-white">Caffeine</span>
		</p>
	</footer>
</div>

<style>
	.icon-code {
		font-family: 'Fira Code', monospace;
	}
</style>
