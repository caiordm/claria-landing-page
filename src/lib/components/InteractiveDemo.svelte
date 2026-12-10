<script>
	const profiles = {
		visual: {
			label: 'Apoio visual',
			note: 'Enunciado objetivo em uma única frase, contraste suave e zero distrações periféricas.',
			stepLabel: 'Etapa 2 de 4',
			progress: '50%',
			instruction: 'Escolha a imagem que combina com a palavra:',
			word: 'Sol',
			correct: 'sol'
		},
		foco: {
			label: 'Foco guiado',
			note: 'Bloco curto com foco único na tela e retorno imediato sem punição por tempo.',
			stepLabel: 'Etapa 3 de 4',
			progress: '75%',
			instruction: 'Toque no objeto usado para ler histórias:',
			word: 'Livro',
			correct: 'livro'
		},
		leitura: {
			label: 'Leitura acessível',
			note: 'Espaçamento ampliado, apoio visual direto e associação clara entre palavra e imagem.',
			stepLabel: 'Etapa 1 de 4',
			progress: '25%',
			instruction: 'Qual imagem representa a palavra abaixo?',
			word: 'Nuvem',
			correct: 'nuvem'
		}
	};

	const profileOrder = ['visual', 'foco', 'leitura'];

	const options = [
		{ id: 'sol', label: 'Sol', icon: 'light_mode', badgeBg: 'bg-ambar-tint', hoverBg: 'hover:bg-ambar-tint' },
		{ id: 'nuvem', label: 'Nuvem', icon: 'cloud', badgeBg: 'bg-ciano-tint', hoverBg: 'hover:bg-ciano-tint' },
		{ id: 'livro', label: 'Livro', icon: 'menu_book', badgeBg: 'bg-lavanda-tint', hoverBg: 'hover:bg-lavanda-tint' }
	];

	let activeProfile = $state('visual');
	let selectedOption = $state(null);

	let currentData = $derived(profiles[activeProfile]);
	let isCorrect = $derived(selectedOption !== null && selectedOption === currentData.correct);

	let feedbackMessage = $derived.by(() => {
		if (selectedOption === null) return 'Toque em uma opção para testar o retorno visual.';
		if (isCorrect) return 'Muito bem! Associação concluída com clareza.';
		return 'Quase lá — observe a palavra acima e tente outra opção.';
	});

	function selectProfile(key) {
		activeProfile = key;
		selectedOption = null;
	}

	function handleOptionClick(optionId) {
		selectedOption = optionId;
	}

	function handleNextStep() {
		const nextIdx = (profileOrder.indexOf(activeProfile) + 1) % profileOrder.length;
		selectProfile(profileOrder[nextIdx]);
	}
</script>

<section id="experimente" class="max-w-[1200px] mx-auto px-page-margin py-section-sm lg:py-section-lg">
	<div class="rounded-xl bg-light-surface-container texture-dots border border-cinza-lavanda p-4 sm:p-8 lg:p-12">
		<div class="grid grid-cols-1 lg:grid-cols-12 gap-6 sm:gap-gutter-xl items-center">
			<div class="lg:col-span-5 flex flex-col items-start gap-3 sm:gap-gutter-md min-w-0">
				<h2 class="font-headline text-headline-lg-mobile lg:text-headline-lg text-light-on-surface text-balance">
					Experimente uma etapa
					<span class="font-serif italic text-light-primary bg-ambar px-2.5 py-0.5 rounded-sm inline-block">
						na prática
					</span>
				</h2>

				<p class="font-body text-base sm:text-body-md text-light-on-surface-variant max-w-prose text-pretty">
					Seguindo os princípios do Desenho Universal para a Aprendizagem, a ClarIA oferece múltiplos caminhos para o mesmo objetivo. Escolha um modo de apoio abaixo e teste ao lado.
				</p>

				<div class="flex flex-wrap gap-2 sm:gap-2.5 pt-1 sm:pt-2" role="group" aria-label="Selecionar modo de apoio">
					{#each profileOrder as key (key)}
						{@const isActive = activeProfile === key}
						<button
							type="button"
							aria-pressed={isActive}
							onclick={() => selectProfile(key)}
							class={isActive
								? 'inline-flex items-center gap-1.5 sm:gap-2 px-3.5 sm:px-4 py-1.5 sm:py-2 rounded-full bg-light-primary text-light-on-primary font-label text-label-md focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-light-primary transition-colors duration-state-change'
								: 'inline-flex items-center gap-1.5 sm:gap-2 px-3.5 sm:px-4 py-1.5 sm:py-2 rounded-full bg-light-surface text-light-on-surface border border-light-outline-variant font-label text-label-md hover:bg-light-primary-container focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-light-primary transition-colors duration-state-change'}
						>
							{#if isActive}
								<span class="material-symbols-outlined text-[16px] sm:text-[18px]" aria-hidden="true">check</span>
							{/if}
							<span>{profiles[key].label}</span>
						</button>
					{/each}
				</div>

				<div class="p-4 sm:p-5 rounded-md bg-light-surface border border-light-outline-variant w-full">
					<p class="font-caption text-caption text-light-on-surface-variant text-pretty">
						<strong class="text-light-on-surface font-medium">Modo ativo:</strong>
						{currentData.note}
					</p>
				</div>
			</div>

			<!-- Interactive ClarIA Activity Card -->
			<div class="lg:col-span-7 min-w-0">
				<div class="rounded-lg bg-light-surface border border-light-outline-variant p-4 sm:p-8 shadow-sm">
					<!-- Em coluna no mobile para não espremer textos lado a lado -->
					<div class="flex flex-col items-start gap-2 sm:flex-row sm:items-center sm:justify-between sm:gap-4 mb-4">
						<span class="font-label text-label-md text-light-on-surface-variant tabular-nums">
							{currentData.stepLabel}
						</span>
						<span class="inline-flex items-center gap-1.5 px-3 py-1 sm:px-3.5 sm:py-1.5 rounded-full bg-ambar-tint text-escuro font-label text-label-md shrink-0">
							<span class="material-symbols-outlined text-[16px]" aria-hidden="true">wb_sunny</span>
							<span>Sem cronômetro</span>
						</span>
					</div>

					<div class="w-full h-2.5 sm:h-3 rounded-full bg-light-surface-container mb-5 sm:mb-6 overflow-hidden">
						<div
							class="h-full rounded-full bg-violeta transition-all duration-surface-enter"
							style="width: {currentData.progress}"
						></div>
					</div>

					<div class="mb-5 sm:mb-6">
						<p class="font-body text-base sm:text-body-md text-light-on-surface-variant mb-1.5 sm:mb-2 text-pretty">
							{currentData.instruction}
						</p>
						<h3 class="font-headline text-headline-md sm:text-headline-lg text-light-on-surface">
							{currentData.word}
						</h3>
					</div>

					<!-- 3 quadradinhos compactos lado a lado no mobile e cards amplos no desktop -->
					<div class="grid grid-cols-3 gap-2 sm:gap-gutter-md mb-5 sm:mb-6">
						{#each options as option (option.id)}
							{@const isSelected = selectedOption === option.id}
							{@const selectedCorrect = isSelected && option.id === currentData.correct}
							{@const selectedWrong = isSelected && option.id !== currentData.correct}

							<button
								type="button"
								onclick={() => handleOptionClick(option.id)}
								class="min-w-0 aspect-square sm:aspect-auto flex flex-col items-center justify-center gap-1.5 sm:gap-3 p-2.5 sm:p-5 rounded-sm sm:rounded-md border-2 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-light-primary transition-colors duration-state-change {selectedCorrect
									? 'border-success bg-ciano-tint'
									: selectedWrong
										? 'border-light-primary bg-lavanda-tint'
										: `border-light-outline-variant bg-light-surface hover:border-light-primary ${option.hoverBg}`}"
							>
								<div class="w-10 h-10 sm:w-14 sm:h-14 rounded-full {option.badgeBg} flex items-center justify-center text-escuro shrink-0">
									<span class="material-symbols-outlined text-[22px] sm:text-[32px]" aria-hidden="true">{option.icon}</span>
								</div>
								<span class="font-label text-xs sm:text-label-lg text-light-on-surface truncate max-w-full">
									{option.label}
								</span>
							</button>
						{/each}
					</div>

					<!-- Em coluna no mobile para dar respiro ao texto de retorno e ao botão -->
					<div class="flex flex-col items-stretch gap-3 sm:flex-row sm:items-center sm:justify-between sm:gap-4 pt-4 border-t border-light-outline-variant">
						<p class="font-body text-sm sm:text-body-md text-light-on-surface-variant text-pretty" aria-live="polite">
							{feedbackMessage}
						</p>

						<button
							type="button"
							onclick={handleNextStep}
							class={isCorrect
								? 'w-full sm:w-auto justify-center sm:justify-start inline-flex items-center gap-2 px-5 sm:px-6 py-2.5 rounded-full bg-success text-on-success ring-4 ring-ciano-tint sm:scale-[1.04] font-label text-label-md focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-success transition-all duration-surface-enter shrink-0'
								: 'w-full sm:w-auto justify-center sm:justify-start inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-light-primary text-light-on-primary font-label text-label-md hover:bg-ameixa focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-light-primary transition-all duration-surface-enter shrink-0'}
						>
							{#if isCorrect}
								<span class="material-symbols-outlined text-[18px]" aria-hidden="true">check_circle</span>
								<span>Acertou! Próxima etapa</span>
							{:else}
								<span>Próxima etapa</span>
							{/if}
							<span class="material-symbols-outlined text-[18px]" aria-hidden="true">arrow_forward</span>
						</button>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>