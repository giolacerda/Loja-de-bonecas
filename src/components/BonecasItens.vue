<script lang="ts">
 export default{
    props:{
        detalhesBoneca: {type: Object, required: true}
        
    },
    data() {
        return{
            mostrarDescricao: false
            
        }
    },
    methods: {
        descricaoAmostra() {
            this.mostrarDescricao = !this.mostrarDescricao
        },

        adicionarAoCarrinho() {this.$emit('adicionar-ao-carrinho', this.detalhesBoneca )}
    }
    
 }
</script>

<template>
    <section class="corpo__card">
        <h1 class="nome_Boneca">{{ detalhesBoneca.nome }}</h1>
        <p class="preco__Boneca">{{ detalhesBoneca.preco }}</p>
        <img :src="detalhesBoneca.imagem">

        <div class="botoes__container">

        <button class="botao__Detalhes" @click="descricaoAmostra"> Ver Detalhes </button>
       
        <button class="adicionar__Carrinho" @click="adicionarAoCarrinho"> Adiconar ao Carrinho </button>
        </div>


        
    </section>
   
    <div v-if="mostrarDescricao">
        <p>{{ detalhesBoneca.descricao }}</p>
   
   </div>
</template>