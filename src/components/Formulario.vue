<script setup>
const props = defineProps(["cadastraTarefa", "tarefaTemp", "trocarFiltro", "editaTarefaTemp"]);
</script>

<template>
	<form @submit.prevent="props.cadastraTarefa" action="">
		<div class="row">
			<div class="col">
				<input
					:value="props.tarefaTemp"
					@change="props.editaTarefaTemp"
					required
					type="text"
					class="form-control"
					placeholder="Digite uma tarefa"
				/>
			</div>
			<div class="col-md-2">
				<button type="submit" class="btn btn-primary">Adicionar</button>
			</div>
			<div class="col-md-2">
				<select
					@change="props.trocarFiltro"
					class="form-select rounded-3 shadow-sm border-primary"
				>
					<option value="todas">Todas tarefas</option>
					<option value="pendentes">Pendentes</option>
					<option value="concluidas">Concluídas</option>
				</select>
			</div>
		</div>
	</form>
</template>
