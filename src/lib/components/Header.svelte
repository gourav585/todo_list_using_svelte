<script>
	import { createEventDispatcher } from 'svelte';
	const dispatch = createEventDispatcher();
	let text = '';

	function handleKeyDown(e) {
		if (e.key === 'Enter' && text.trim()) {
			dispatch('addTodo', text.trim());
			text = '';
		}
	}
</script>

<header class="mb-4">
	<h1 class="text-4xl font-bold text-red-500 mb-4">todos</h1>
	<input
		type="text"
		bind:value={text}
		on:keydown={handleKeyDown}
		placeholder="What needs to be done?"
		class="border border-gray-300 rounded p-2 w-80 shadow"
	/>
</header>
