<script>
	/**
	 * Secondary CTA - shared @alpha/ui glass (same as Alpha Team).
	 */
	import GlassButton from '@alpha/ui/GlassButton.svelte';

	let { children, class: className = '', ...rest } = $props();
</script>

<GlassButton class="btn-glass {className}" {...rest}>
	{@render children()}
</GlassButton>
