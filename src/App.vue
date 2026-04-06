<script setup>
import { ref } from 'vue'
let acoes = ref([
  { id: 1, nome: 'Novo', tipo: 'novo' },
  { id: 2, nome: 'Editar', tipo: 'editar' },
  { id: 3, nome: 'Salvar', tipo: 'salvar' },
  { id: 4, nome: 'Cancelar', tipo: 'cancelar' },
  { id: 5, nome: 'Excluir', tipo: 'excluir' },
])
import ButtonChild from './components/ButtonChild.vue';

function cliqueBotao (mensagem) {
  alert(`Clicado no botão ${mensagem}!`);
}
</script>

<template>
  <div class="container">
    <div>
      <ButtonChild :basic="'btn'" :tipo="'salvar'">Salvar</ButtonChild>
      <ButtonChild :basic="'btn'" :tipo="'cancelar'">Cancelar</ButtonChild>
    </div>
    <div>
      <ButtonChild :basic="'btn'" :tipo="'alerta'">Alerta</ButtonChild>
    </div>
    <div>
      <ButtonChild v-for="acao in acoes" :key="acao.id"
      :basic="'btn'"
      :tipo="acao.tipo"
      @clique="cliqueBotao(acao.nome)"
      >
        {{ acao.nome }}

      </ButtonChild>
    </div>
  </div>

</template>

<style scoped></style>
