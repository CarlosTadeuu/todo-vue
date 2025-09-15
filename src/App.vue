<script setup>
import {reactive} from "vue";
import Cabecalho from "./components/Cabecalho.vue";
import Formulario from "./components/Formulario.vue";
import ListaDeTarefas from "./components/ListaDeTarefas.vue";

const estado = reactive({
	filtro: "todas",
	tarefaTemp: "",
	tarefa: [
		{
			titulo: "Estudar CSS",
			concluida: false,
		},
		{
			titulo: "Estudar Vue.js",
			concluida: true,
		},
		{
			titulo: "Estudar JavaScript",
			concluida: false,
		},
	],
});
const getTarefasPendentes = () => {
	return estado.tarefa.filter((tarefa) => !tarefa.concluida);
};
const getTarefasConcluidas = () => {
	return estado.tarefa.filter((tarefa) => tarefa.concluida);
};
const getTarefasFiltradas = () => {
	const {filtro} = estado;
	switch (filtro) {
		case "pendentes":
			return getTarefasPendentes();
		case "concluidas":
			return getTarefasConcluidas();
		default:
			return estado.tarefa;
	}
};
const cadastraTarefa = () => {
	const tarefaNova = {
		titulo: estado.tarefaTemp,
		concluida: false,
	};
	estado.tarefa.push(tarefaNova);
	estado.tarefaTemp = "";
};
</script>

<template>
	<div class="container">
		<Cabecalho :tarefas-pendentes="getTarefasPendentes().length" />
		<Formulario
			:tarefa-temp="estado.tarefaTemp"
			:edita-tarefa-temp="(e) => (estado.tarefaTemp = e.target.value)"
			:cadastra-tarefa="cadastraTarefa"
			:trocar-filtro="(e) => (estado.filtro = e.target.value)"
		/>
		<ListaDeTarefas :tarefas="getTarefasFiltradas()" :filtro-ativo="estado.filtro" />
	</div>
</template>
