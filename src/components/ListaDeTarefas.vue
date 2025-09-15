<script setup>
const props = defineProps(["tarefas", "filtroAtivo"]);
</script>

<template>
	<div
		v-if="props.tarefas.length === 0 && props.filtroAtivo === 'pendentes'"
		class="alert alert-success mt-4"
	>
		🎉 Parabéns! Você não tem nenhuma tarefa pendente.
	</div>
	<ul class="list-group mt-4">
		<li class="list-group-item" v-for="tarefa in props.tarefas" :key="tarefa.titulo">
			<input
				@change="(e) => (tarefa.concluida = e.target.checked)"
				:checked="tarefa.concluida"
				:id="tarefa.titulo"
				type="checkbox"
			/>
			<label :class="{done: tarefa.concluida}" class="ms-3" :for="tarefa.titulo">
				{{ tarefa.titulo }}
			</label>
		</li>
	</ul>
</template>

<style scoped>
.done {
	text-decoration: line-through;
}
</style>
