<script>
	import Header from '$lib/components/Header.svelte';
	import TodoList from '$lib/components/TodoList.svelte';
	import Footer from '$lib/components/Footer.svelte';

	let todos = [];

	function addTodo(text) {
		todos = [...todos, { id: Date.now(), text, completed: false }];
	}

	function toggleTodo(id) {
		todos = todos.map(t => t.id === id ? { ...t, completed: !t.completed } : t);
	}

	function deleteTodo(id) {
		todos = todos.filter(t => t.id !== id);
	}
</script>

<main class="min-h-screen bg-gray-100 flex flex-col items-center p-6">
	<Header on:addTodo={(e) => addTodo(e.detail)} />
	<TodoList {todos} on:toggleTodo={(e) => toggleTodo(e.detail)} on:deleteTodo={(e) => deleteTodo(e.detail)} />
	<Footer />
</main>

<TodoList {todos}
	on:toggleTodo={(e) => toggleTodo(e.detail)}
	on:deleteTodo={(e) => deleteTodo(e.detail)} />

