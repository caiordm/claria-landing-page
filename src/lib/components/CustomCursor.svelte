<script>
	import { onMount } from 'svelte';

	let cursorEl = $state(null);
	let mouseX = -100;
	let mouseY = -100;
	let currentX = -100;
	let currentY = -100;
	let rafId = null;
	let isVisible = $state(false);
	let isDemo = $state(false);
	let isHovering = $state(false);
	let isPressed = $state(false);
	let enabled = $state(false);

	function render() {
		if (!cursorEl) return;
		const dx = mouseX - currentX;
		const dy = mouseY - currentY;
		currentX += dx * 0.25;
		currentY += dy * 0.25;
		const offset = isDemo ? 28 : 11;
		cursorEl.style.transform = `translate3d(${currentX - offset}px, ${currentY - offset}px, 0)`;

		if (Math.abs(dx) > 0.2 || Math.abs(dy) > 0.2) {
			rafId = window.requestAnimationFrame(render);
		} else {
			rafId = null;
		}
	}

	onMount(() => {
		if (!window.matchMedia('(hover: hover) and (pointer: fine)').matches) return;

		enabled = true;
		document.body.classList.add('has-custom-cursor');

		const handleMouseMove = (e) => {
			mouseX = e.clientX;
			mouseY = e.clientY;

			if (!isVisible) {
				currentX = mouseX;
				currentY = mouseY;
				isVisible = true;
			}

			if (!rafId) {
				rafId = window.requestAnimationFrame(render);
			}

			const demoSection = document.getElementById('experimente');
			isDemo = Boolean(demoSection && demoSection.contains(e.target));

			const interactive = e.target.closest('a, button, summary, select, input');
			isHovering = Boolean(interactive);
		};

		const handleMouseLeave = () => {
			isVisible = false;
		};

		const handleMouseDown = () => {
			isPressed = true;
		};

		const handleMouseUp = () => {
			isPressed = false;
		};

		document.addEventListener('mousemove', handleMouseMove, { passive: true });
		document.addEventListener('mouseleave', handleMouseLeave, { passive: true });
		document.addEventListener('mousedown', handleMouseDown, { passive: true });
		document.addEventListener('mouseup', handleMouseUp, { passive: true });

		return () => {
			document.body.classList.remove('has-custom-cursor');
			document.removeEventListener('mousemove', handleMouseMove);
			document.removeEventListener('mouseleave', handleMouseLeave);
			document.removeEventListener('mousedown', handleMouseDown);
			document.removeEventListener('mouseup', handleMouseUp);
			if (rafId) window.cancelAnimationFrame(rafId);
		};
	});
</script>

{#if enabled}
	<div
		bind:this={cursorEl}
		id="claria-cursor"
		aria-hidden="true"
		class:is-visible={isVisible}
		class:is-demo={isDemo}
		class:is-hovering={isHovering}
		class:is-pressed={isPressed}
	>
		<div class="cursor-dot"></div>
		<div class="cursor-hand-badge">
			<svg
				width="28"
				height="28"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2.1"
				stroke-linecap="round"
				stroke-linejoin="round"
			>
				<path d="M18 11V6a2 2 0 0 0-2-2 2 2 0 0 0-2 2v0"></path>
				<path d="M14 10V4a2 2 0 0 0-2-2 2 2 0 0 0-2 2v6"></path>
				<path d="M10 10.5V6a2 2 0 0 0-2-2 2 2 0 0 0-2 2v8"></path>
				<path
					d="M18 8a2 2 0 1 1 4 0v6a8 8 0 0 1-8 8h-2c-2.8 0-4.5-.86-5.99-2.34l-3.6-3.6a2 2 0 0 1 2.83-2.82L7 15"
				></path>
			</svg>
		</div>
	</div>
{/if}