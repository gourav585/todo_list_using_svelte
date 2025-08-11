<script>
	import { createEventDispatcher } from 'svelte';
	export let todo;
	const dispatch = createEventDispatcher();

	function handleDelete() {
		dispatch('deleteTodo', todo.id);
	}

	function handleToggle() {
		dispatch('toggleTodo', todo.id);
	}
</script>

<li class="flex justify-between items-center p-2">
	<div class="flex items-center space-x-2">
		<input type="checkbox" checked={todo.completed} on:change={handleToggle} />
		<span class:line-through={todo.completed}>{todo.text}</span>
	</div>
	<button
		on:click={handleDelete}
		class="text-red-500 font-bold text-lg hover:text-red-700"
	>
		×
	</button>
</li>
