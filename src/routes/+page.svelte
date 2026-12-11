<script>
	import InteractiveDemo from '#lib/components/InteractiveDemo.svelte';
	import ActionMarquee from '#lib/components/ActionMarquee.svelte';

	const SHEETS_WEBHOOK_URL = 'https://script.google.com/macros/s/AKfycbzuKDK1EKn8-W99ztQR4vM9jLBGLmK3RGOgimjqGnn27TOO5rS5pishjkd8zA0Fnp4XwQ/exec';

	let nome = $state('');
	let email = $state('');
	let escola = $state('');
	let cargo = $state('');
	let website = $state(''); // campo honeypot invisível
	let isSubmitting = $state(false);
	let submitted = $state(false);
	let submitError = $state('');

	async function handleDemoSubmit(e) {
		e.preventDefault();
		if (isSubmitting) return;

		isSubmitting = true;
		submitError = '';
		submitted = false;

		try {
			await fetch(SHEETS_WEBHOOK_URL, {
				method: 'POST',
				mode: 'no-cors',
				headers: {
					'Content-Type': 'text/plain;charset=utf-8'
				},
				body: JSON.stringify({
					nome,
					email,
					escola,
					cargo,
					website
				})
			});

			submitted = true;
			nome = '';
			email = '';
			escola = '';
			cargo = '';
		} catch (err) {
			submitError = 'Não foi possível enviar agora. Tente novamente em instantes.';
		} finally {
			isSubmitting = false;
		}
	}
</script>

<!-- Oversized Hero Section -->
<section class="texture-hero">
	<div class="max-w-[1200px] mx-auto px-page-margin pt-12 pb-16 lg:pt-20 lg:pb-section-lg">
		<div class="grid grid-cols-1 lg:grid-cols-12 gap-gutter-xl items-center">
			<div class="lg:col-span-7 flex flex-col items-start gap-gutter-lg">
				<div class="inline-flex items-center gap-2.5 px-4 py-2 rounded-full bg-ciano-tint border border-cinza-lavanda">
					<span class="w-2.5 h-2.5 rounded-full bg-ciano shrink-0" aria-hidden="true"></span>
					<span class="font-label text-label-md text-escuro">Desenho universal para aprendizagem</span>
				</div>

				<h1 class="font-display text-display-xl-mobile lg:text-display-xl text-light-on-surface text-balance">
					Cada jeito de
					<span class="font-serif italic text-light-primary word-texture-highlight px-1">aprender</span>
					importa.
				</h1>

				<p class="font-body text-body-md text-light-on-surface-variant max-w-prose text-pretty">
					A ClarIA não substitui o caderno — ela requalifica o tempo de tela com atividades em etapas curtas, reforço guiado e acessibilidade desenhada para toda a turma.
				</p>

				<div class="flex flex-wrap items-center gap-gutter-md pt-2">
					<a
						href="#agendar"
						class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-full bg-light-primary text-light-on-primary font-label text-label-lg hover:bg-ameixa focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-light-primary active:scale-[0.98] transition-colors duration-state-change ease-state-change"
					>
						<span class="material-symbols-outlined text-[20px]" aria-hidden="true">calendar_today</span>
						<span>Agendar demonstração</span>
					</a>

					<a
						href="#experimente"
						class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-full bg-lavanda-tint text-light-primary border border-lavanda font-label text-label-lg hover:bg-light-primary-container focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-light-primary active:scale-[0.98] transition-colors duration-state-change ease-state-change"
					>
						<span>Ver como funciona</span>
					</a>
				</div>

				<div class="flex flex-wrap items-center gap-x-6 gap-y-2 pt-4 border-t border-light-outline-variant w-full max-w-xl">
					<div class="flex items-center gap-2 text-light-on-surface">
						<span class="material-symbols-outlined text-[18px] text-light-secondary" aria-hidden="true">verified</span>
						<span class="font-caption text-caption">Alinhada à BNCC e LBI</span>
					</div>
					<div class="flex items-center gap-2 text-light-on-surface">
						<span class="material-symbols-outlined text-[18px] text-violeta" aria-hidden="true">auto_awesome</span>
						<span class="font-caption text-caption">Desenho Universal (UDL)</span>
					</div>
					<div class="flex items-center gap-2 text-light-on-surface">
						<span class="material-symbols-outlined text-[18px] text-light-secondary" aria-hidden="true">visibility</span>
						<span class="font-caption text-caption">Sem anúncios ou excessos</span>
					</div>
				</div>
			</div>

			<div class="lg:col-span-5">
				<div class="relative rounded-xl bg-lavanda-tint texture-grid p-4 border border-lavanda">
					<img
						src="/images/hero-sala.avif"
						alt="Educadora acompanhando estudante em atividade na plataforma ClarIA em sala de aula iluminada"
						class="w-full aspect-[4/3] object-cover rounded-lg"
					/>
					<div class="mt-4 rounded-md bg-light-surface p-4 border border-light-outline-variant flex items-center justify-between gap-4">
						<div class="flex flex-col gap-1 min-w-0">
							<span class="font-label text-label-md text-light-on-surface">Trilha de Leitura Visual</span>
							<span class="font-caption text-caption text-light-on-surface-variant">Etapa 2 de 4 · Ritmo respeitado</span>
						</div>
						<div class="w-20 shrink-0 flex flex-col items-end gap-1.5">
							<span class="font-caption text-caption text-light-on-surface tabular-nums">50%</span>
							<div class="w-full h-2.5 rounded-full bg-light-surface-container overflow-hidden">
								<div class="w-1/2 h-full rounded-full bg-ciano"></div>
							</div>
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>

<!-- Interactive Product Preview Section -->
<InteractiveDemo />

<!-- Dark Brand Anchor Section: Methodology / How it Works -->
<section id="como-funciona" class="bg-escuro texture-dots-dark text-dark-on-surface py-section-lg">
	<div class="max-w-[1200px] mx-auto px-page-margin">
		<div class="grid grid-cols-1 lg:grid-cols-12 gap-gutter-xl items-start">
			<div class="lg:col-span-5 flex flex-col items-start gap-gutter-md lg:sticky lg:top-28">
				<h2 class="font-display text-display-lg-mobile lg:text-display-lg text-dark-on-surface text-balance">
					Uma etapa de cada vez, do
					<span class="font-serif italic text-ambar">planejamento</span>
					à sala
				</h2>
				<p class="font-body text-body-md text-dark-on-surface-variant max-w-prose text-pretty">
					A ClarIA apoia professores regentes, equipes de atendimento especializado e coordenação pedagógica com trilhas que respeitam o ritmo de cada turma.
				</p>
				<div class="pt-2">
					<a
						href="#agendar"
						class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-full bg-ciano text-escuro font-label text-label-lg hover:bg-branco-suave focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ciano transition-colors duration-state-change"
					>
						<span>Agendar demonstração</span>
					</a>
				</div>
			</div>

			<div class="lg:col-span-7 flex flex-col gap-gutter-md">
				<div class="p-6 rounded-lg bg-dark-surface-container border border-dark-outline-variant flex items-start gap-5">
					<div class="w-12 h-12 rounded-md bg-lavanda text-escuro flex items-center justify-center shrink-0">
						<span class="material-symbols-outlined text-[24px]" aria-hidden="true">edit_note</span>
					</div>
					<div class="flex flex-col gap-1.5">
						<h3 class="font-title text-title-md text-dark-on-surface">Missões “Da Tela para o Caderno”</h3>
						<p class="font-body text-body-sm text-dark-on-surface-variant text-pretty">
							Ao final de uma microaula de 5 minutos, a ClarIA convida a criança a deixar o aparelho de lado e praticar a escrita ou o desenho no papel.
						</p>
					</div>
				</div>

				<div class="p-6 rounded-lg bg-dark-surface-container border border-dark-outline-variant flex items-start gap-5">
					<div class="w-12 h-12 rounded-md bg-ciano text-escuro flex items-center justify-center shrink-0">
						<span class="material-symbols-outlined text-[24px]" aria-hidden="true">bedtime</span>
					</div>
					<div class="flex flex-col gap-1.5">
						<h3 class="font-title text-title-md text-dark-on-surface">Dose diária com despedida saudável</h3>
						<p class="font-body text-body-sm text-dark-on-surface-variant text-pretty">
							Sem rolagem infinita: quando a atividade do dia termina, a ClarIA encerra a sessão com carinho e incentiva o retorno às brincadeiras.
						</p>
					</div>
				</div>

				<div class="p-6 rounded-lg bg-dark-surface-container border border-dark-outline-variant flex items-start gap-5">
					<div class="w-12 h-12 rounded-md bg-ambar text-escuro flex items-center justify-center shrink-0">
						<span class="material-symbols-outlined text-[24px]" aria-hidden="true">trending_up</span>
					</div>
					<div class="flex flex-col gap-1.5">
						<h3 class="font-title text-title-md text-dark-on-surface">Progresso que só soma, sem punição</h3>
						<p class="font-body text-body-sm text-dark-on-surface-variant text-pretty">
							Zero cronômetros ou perda de vidas. Cada desafio concluído constrói o Álbum de Palavras do estudante e gera dados claros para a professora.
						</p>
					</div>
				</div>

				<div class="p-6 rounded-lg bg-dark-surface-container border border-dark-outline-variant flex items-start gap-5">
					<div class="w-12 h-12 rounded-md bg-violeta text-escuro flex items-center justify-center shrink-0">
						<span class="material-symbols-outlined text-[24px]" aria-hidden="true">auto_fix_high</span>
					</div>
					<div class="flex flex-col gap-1.5">
						<h3 class="font-title text-title-md text-dark-on-surface">Alívio real para a docente</h3>
						<p class="font-body text-body-sm text-dark-on-surface-variant text-pretty">
							A professora envia o conteúdo da semana e a plataforma transforma o material em microaulas acessíveis, eliminando horas de adaptação manual.
						</p>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>

<!-- For Schools & Educators Section with Oversized Stats -->
<section id="para-escolas" class="max-w-[1200px] mx-auto px-page-margin py-section-lg">
	<div class="grid grid-cols-1 lg:grid-cols-12 gap-gutter-xl items-center">
		<div class="lg:col-span-6">
			<div class="rounded-xl bg-ciano-tint p-3 border border-cinza-lavanda">
				<img
					src="/images/teacher-laptop.avif"
					alt="Coordenadora pedagógica analisando o progresso individual dos alunos no painel da ClarIA"
					class="w-full aspect-[16/10] object-cover rounded-lg"
				/>
			</div>
		</div>

		<div class="lg:col-span-6 flex flex-col items-start gap-gutter-md">
			<h2 class="font-headline text-headline-lg-mobile lg:text-headline-lg text-light-on-surface text-balance">
				Visibilidade real para
				<span class="font-serif italic text-light-primary word-texture-highlight px-1">coordenação</span>
				e docentes
			</h2>
			<p class="font-body text-body-md text-light-on-surface-variant max-w-prose text-pretty">
				Acompanhe quais adaptações funcionam melhor para cada turma sem aumentar a carga burocrática do professor. Tudo organizado por etapa, disciplina e competência da BNCC.
			</p>

			<div class="grid grid-cols-1 sm:grid-cols-3 gap-gutter-md w-full pt-6 border-t border-light-outline-variant">
				<div class="p-4 rounded-md bg-lavanda-tint flex flex-col gap-1">
					<span class="font-oversized text-oversized-stat-mobile lg:text-oversized-stat text-light-primary tabular-nums">
						3–5
					</span>
					<span class="font-caption text-caption text-light-on-surface-variant">Minutos por etapa</span>
				</div>
				<div class="p-4 rounded-md bg-ciano-tint flex flex-col gap-1">
					<span class="font-oversized text-oversized-stat-mobile lg:text-oversized-stat text-light-primary tabular-nums">
						100%
					</span>
					<span class="font-caption text-caption text-light-on-surface-variant">Alinhada à BNCC</span>
				</div>
				<div class="p-4 rounded-md bg-ambar-tint flex flex-col gap-1">
					<span class="font-oversized text-oversized-stat-mobile lg:text-oversized-stat text-light-primary tabular-nums">
						7d
					</span>
					<span class="font-caption text-caption text-light-on-surface-variant">Para implantação</span>
				</div>
			</div>
		</div>
	</div>
</section>

<!-- Dark Word Carousel Transition Band -->
<ActionMarquee />

<!-- UDL Principles Section -->
<section id="udl" class="bg-light-surface-container py-section-lg border-b border-light-outline-variant">
	<div class="max-w-[1200px] mx-auto px-page-margin">
		<div class="max-w-2xl mb-12 flex flex-col gap-3">
			<h2 class="font-display text-display-lg-mobile lg:text-display-lg text-light-on-surface text-balance">
				Construída sobre os pilares do
				<span class="font-serif italic text-light-primary bg-lavanda px-3 py-0.5 rounded-sm inline-block">
					UDL
				</span>
			</h2>
			<p class="font-body text-body-lg text-light-on-surface-variant text-pretty">
				O Desenho Universal para a Aprendizagem parte de um princípio simples: quando o ambiente é flexível, toda a turma aprende melhor.
			</p>
		</div>

		<div class="grid grid-cols-1 md:grid-cols-3 gap-4 md:gap-gutter-lg items-stretch">
			<article class="h-full flex flex-col justify-between gap-4 md:gap-6 p-5 sm:p-6 md:p-8 rounded-xl bg-lavanda-tint border border-lavanda">
				<div class="flex flex-col gap-3 md:gap-4">
					<div class="w-10 h-10 md:w-12 md:h-12 rounded-md bg-light-primary text-light-on-primary flex items-center justify-center shrink-0">
						<span class="material-symbols-outlined text-[20px] md:text-[24px]" aria-hidden="true">visibility</span>
					</div>
					<h3 class="font-headline text-xl md:text-headline-sm text-light-on-surface">Múltiplos meios de representação</h3>
					<p class="font-body text-sm sm:text-base md:text-body-md text-light-on-surface-variant text-pretty">
						O mesmo conteúdo pode ser explorado por texto limpo, imagem associativa ou apoio sonoro, respeitando como cada estudante compreende melhor.
					</p>
				</div>
				<span class="font-label text-label-md text-light-primary">O quê da aprendizagem</span>
			</article>

			<article class="h-full flex flex-col justify-between gap-4 md:gap-6 p-5 sm:p-6 md:p-8 rounded-xl bg-ciano-tint border border-cinza-lavanda">
				<div class="flex flex-col gap-3 md:gap-4">
					<div class="w-10 h-10 md:w-12 md:h-12 rounded-md bg-light-primary text-light-on-primary flex items-center justify-center shrink-0">
						<span class="material-symbols-outlined text-[20px] md:text-[24px]" aria-hidden="true">touch_app</span>
					</div>
					<h3 class="font-headline text-xl md:text-headline-sm text-light-on-surface">Múltiplos meios de ação</h3>
					<p class="font-body text-sm sm:text-base md:text-body-md text-light-on-surface-variant text-pretty">
						Respostas por toque, seleção visual ou etapas guiadas reduzem barreiras motoras e de escrita para que o aluno mostre o que sabe.
					</p>
				</div>
				<span class="font-label text-label-md text-light-primary">Como da aprendizagem</span>
			</article>

			<article class="h-full flex flex-col justify-between gap-4 md:gap-6 p-5 sm:p-6 md:p-8 rounded-xl bg-ambar-tint border border-cinza-lavanda">
				<div class="flex flex-col gap-3 md:gap-4">
					<div class="w-10 h-10 md:w-12 md:h-12 rounded-md bg-light-primary text-light-on-primary flex items-center justify-center shrink-0">
						<span class="material-symbols-outlined text-[20px] md:text-[24px]" aria-hidden="true">favorite</span>
					</div>
					<h3 class="font-headline text-xl md:text-headline-sm text-light-on-surface">Múltiplos meios de engajamento</h3>
					<p class="font-body text-sm sm:text-base md:text-body-md text-light-on-surface-variant text-pretty">
						Metas curtas, zero cronômetro punitivo e retorno gentil mantêm a motivação sem gerar sobrecarga ou frustração.
					</p>
				</div>
				<span class="font-label text-label-md text-light-primary">Porquê da aprendizagem</span>
			</article>
		</div>
	</div>
</section>

<!-- FAQ Section -->
<section id="duvidas" class="max-w-[1200px] mx-auto px-page-margin py-section-lg">
	<div class="grid grid-cols-1 lg:grid-cols-12 gap-gutter-xl items-start">
		<div class="lg:col-span-4 flex flex-col gap-3">
			<h2 class="font-headline text-headline-lg-mobile lg:text-headline-lg text-light-on-surface text-balance">
				Perguntas frequentes
			</h2>
			<p class="font-body text-body-md text-light-on-surface-variant text-pretty">
				Respostas diretas sobre implantação, abordagem UDL e suporte para sua equipe.
			</p>
		</div>

		<div class="lg:col-span-8">
			<div class="flex flex-col gap-3">
				<details class="group rounded-md bg-light-surface border border-light-outline-variant p-5" open>
					<summary
						class="flex items-center justify-between gap-4 cursor-pointer list-none focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-light-primary rounded-sm"
					>
						<span class="font-title text-title-md text-light-on-surface">
							Como a ClarIA aplica o Desenho Universal para a Aprendizagem (UDL)?
						</span>
						<span
							class="material-symbols-outlined text-light-on-surface-variant group-open:rotate-180 transition-transform duration-surface-enter"
							aria-hidden="true"
						>
							expand_more
						</span>
					</summary>
					<div class="pt-3">
						<p class="font-body text-body-md text-light-on-surface-variant text-pretty">
							As atividades oferecem instruções literais em etapas curtas, apoio visual consistente e opção de leitura em áudio, permitindo que cada estudante acesse o conteúdo pelo caminho que funciona melhor para si.
						</p>
					</div>
				</details>

				<details class="group rounded-md bg-light-surface border border-light-outline-variant p-5">
					<summary
						class="flex items-center justify-between gap-4 cursor-pointer list-none focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-light-primary rounded-sm"
					>
						<span class="font-title text-title-md text-light-on-surface">
							A plataforma é alinhada à BNCC e ao PEI?
						</span>
						<span
							class="material-symbols-outlined text-light-on-surface-variant group-open:rotate-180 transition-transform duration-surface-enter"
							aria-hidden="true"
						>
							expand_more
						</span>
					</summary>
					<div class="pt-3">
						<p class="font-body text-body-md text-light-on-surface-variant text-pretty">
							Sim. Todas as trilhas seguem os objetivos da BNCC e geram registros individuais que facilitam a construção e o acompanhamento do Plano Educacional Individualizado (PEI).
						</p>
					</div>
				</details>

				<details class="group rounded-md bg-light-surface border border-light-outline-variant p-5">
					<summary
						class="flex items-center justify-between gap-4 cursor-pointer list-none focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-light-primary rounded-sm"
					>
						<span class="font-title text-title-md text-light-on-surface">
							Quanto tempo leva para implantar na escola?
						</span>
						<span
							class="material-symbols-outlined text-light-on-surface-variant group-open:rotate-180 transition-transform duration-surface-enter"
							aria-hidden="true"
						>
							expand_more
						</span>
					</summary>
					<div class="pt-3">
						<p class="font-body text-body-md text-light-on-surface-variant text-pretty">
							Em até 7 dias úteis sua escola recebe os acessos, a oficina de formação inicial para professores e o acompanhamento da nossa equipe pedagógica.
						</p>
					</div>
				</details>

				<details class="group rounded-md bg-light-surface border border-light-outline-variant p-5">
					<summary
						class="flex items-center justify-between gap-4 cursor-pointer list-none focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-light-primary rounded-sm"
					>
						<span class="font-title text-title-md text-light-on-surface">
							Funciona em tablets e computadores que a escola já possui?
						</span>
						<span
							class="material-symbols-outlined text-light-on-surface-variant group-open:rotate-180 transition-transform duration-surface-enter"
							aria-hidden="true"
						>
							expand_more
						</span>
					</summary>
					<div class="pt-3">
						<p class="font-body text-body-md text-light-on-surface-variant text-pretty">
							Sim. A ClarIA roda direto no navegador em notebooks, Chromebooks, desktops e tablets, sem exigir instalação complexa.
						</p>
					</div>
				</details>
			</div>
		</div>
	</div>
</section>

<!-- Final Conversion / Schedule Demo Section -->
<section id="agendar" class="max-w-[1200px] mx-auto px-page-margin pb-section-lg">
	<div class="rounded-xl bg-lavanda-tint texture-grid border border-lavanda p-6 sm:p-10 lg:p-12">
		<div class="grid grid-cols-1 lg:grid-cols-12 gap-gutter-xl items-start">
			<div class="lg:col-span-5 flex flex-col gap-gutter-md">
				<h2 class="font-headline text-headline-lg-mobile lg:text-headline-lg text-light-on-surface text-balance">
					Agende uma
					<span class="font-serif italic text-light-primary word-texture-highlight px-1">demonstração</span>
					para a sua escola
				</h2>
				<p class="font-body text-body-md text-light-on-surface-variant text-pretty">
					Em uma conversa de 25 minutos, mostramos as trilhas da Educação Infantil e Fundamental I na prática e avaliamos um piloto gratuito para a sua equipe.
				</p>

				<div class="flex flex-col gap-3 pt-2">
					<div class="flex items-center gap-3">
						<span class="material-symbols-outlined text-[20px] text-light-primary" aria-hidden="true">check_circle</span>
						<span class="font-body text-body-md text-light-on-surface">Apresentação ao vivo com a equipe ClarIA</span>
					</div>
					<div class="flex items-center gap-3">
						<span class="material-symbols-outlined text-[20px] text-light-primary" aria-hidden="true">check_circle</span>
						<span class="font-body text-body-md text-light-on-surface">
							Proposta de Escola Parceira Piloto para sua turma
						</span>
					</div>
				</div>
			</div>

			<div class="lg:col-span-7">
				<form onsubmit={handleDemoSubmit} class="rounded-lg bg-light-surface border border-light-outline-variant p-6 sm:p-8 flex flex-col gap-5">
					<div class="grid grid-cols-1 sm:grid-cols-2 gap-gutter-md">
						<!-- Campo invisível para filtrar bots -->
						<input
							type="text"
							name="website"
							bind:value={website}
							tabindex="-1"
							autocomplete="off"
							class="hidden"
							aria-hidden="true"
						/>
						<label class="flex flex-col gap-1.5">
							<span class="font-label text-label-md text-light-on-surface">Nome completo</span>
							<input
								type="text"
								required
								bind:value={nome}
								placeholder="Ex.: Mariana Silva"
								class="w-full px-5 py-3 rounded-md bg-light-surface border border-light-outline-variant sm:text-body-md  text-light-on-surface placeholder:text-light-on-surface-variant focus:border-light-primary focus:ring-2 focus:ring-lavanda focus:outline-none transition-colors duration-state-change"
							/>
						</label>

						<label class="flex flex-col gap-1.5">
							<span class="font-label text-label-md text-light-on-surface">E-mail institucional</span>
							<div class="relative flex items-center">
								<span
									aria-hidden="true"
									class="material-symbols-outlined text-[20px] text-light-on-surface-variant absolute left-4 pointer-events-none"
								>
									mail
								</span>
								<input
									type="email"
									required
									bind:value={email}
									placeholder="coordenacao@escola.edu.br"
									inputmode="email"
									class="w-full pl-12 pr-5 py-3 rounded-md bg-light-surface border border-light-outline-variant sm:text-body-md  text-light-on-surface placeholder:text-light-on-surface-variant focus:border-light-primary focus:ring-2 focus:ring-lavanda focus:outline-none transition-colors duration-state-change"
								/>
							</div>
						</label>
					</div>

					<div class="grid grid-cols-1 sm:grid-cols-2 gap-gutter-md">
						<label class="flex flex-col gap-1.5">
							<span class="font-label text-label-md text-light-on-surface">Nome da escola ou rede</span>
							<input
								type="text"
								required
								bind:value={escola}
								placeholder="Ex.: Colégio Horizonte"
								class="w-full px-5 py-3 rounded-md bg-light-surface border border-light-outline-variant sm:text-body-md  text-light-on-surface placeholder:text-light-on-surface-variant focus:border-light-primary focus:ring-2 focus:ring-lavanda focus:outline-none transition-colors duration-state-change"
							/>
						</label>

						<label class="flex flex-col gap-1.5">
							<span class="font-label text-label-md text-light-on-surface">Cargo</span>
							<input
								type="text"
								required
								bind:value={cargo}
								placeholder="Ex.: Coordenador Pedagógico"
								class="w-full px-5 py-3 rounded-md bg-light-surface border border-light-outline-variant sm:text-body-md  text-light-on-surface placeholder:text-light-on-surface-variant focus:border-light-primary focus:ring-2 focus:ring-lavanda focus:outline-none transition-colors duration-state-change"
							/>
						</label>
					</div>

					<div class="pt-2 flex flex-wrap items-center justify-between gap-4">
						<button
							type="submit"
							disabled={isSubmitting}
							class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-full bg-light-primary text-light-on-primary font-label text-label-lg hover:bg-ameixa disabled:opacity-60 disabled:cursor-not-allowed focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-light-primary active:scale-[0.98] transition-colors duration-state-change ease-state-change"
						>
							<span>{isSubmitting ? 'Enviando...' : 'Agendar demonstração'}</span>
						</button>
						<span class="font-caption text-caption text-light-on-surface-variant">
							Retornamos em até 1 dia útil.
						</span>
					</div>

					{#if submitError}
						<div class="p-4 rounded-md bg-ambar-tint border border-light-primary text-light-on-surface" role="alert">
							<p class="font-body text-body-md">{submitError}</p>
						</div>
					{/if}

					{#if submitted}
						<div class="p-4 rounded-md bg-ciano-tint border border-light-primary text-light-on-surface" role="status">
							<p class="font-body text-body-md">
								Recebemos seu pedido! Nossa equipe enviará as opções de horário para o seu e-mail institucional.
							</p>
						</div>
					{/if}
				</form>
			</div>
		</div>
	</div>
</section>