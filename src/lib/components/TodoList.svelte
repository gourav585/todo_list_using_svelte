<script>
	import TodoItem from './TodoItem.svelte';
	import { createEventDispatcher } from 'svelte';

	export let todos = [];
	const dispatch = createEventDispatcher();

	function handleToggle(e) {
		dispatch('toggleTodo', e.detail);
	}

	function handleDelete(e) {
		dispatch('deleteTodo', e.detail);
	}
</script>

<ul class="w-80 bg-white shadow rounded divide-y divide-gray-200">
	{#each todos as todo (todo.id)}
		<TodoItem
			{todo}
			on:toggleTodo={handleToggle}
			on:deleteTodo={handleDelete}
		/>
	{/each}
</ul>
