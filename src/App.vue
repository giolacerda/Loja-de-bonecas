<script lang="ts">
import bonecaHoraDoSuco from '@/assets/imagens/baby-Alive-hora-do-suco.png';
import bonecaMelhoAmiga from '@/assets/imagens/baby-Alive-minha-melhor-amiga.png';
import bonecaPequenosSonhos from '@/assets/imagens/baby-Alive-pequenos-sonhos.png';
import BonecasItens from './components/BonecasItens.vue';

export default {
    data() {
        return {
             carrinho: 0,
            bonecasBabyAlive: [
                {
                    nome: "Baby-Alive Hora Do Suco",
                    descricao: "A boneca Baby Alive Hora do Suco é uma boneca interativa, com cerca de 30 cm, que simula a experiência de cuidar de um bebê: ela “bebe” o suquinho preparado numa máquina de suco de mentirinha e depois faz xixi na fralda. Vem com acessórios como mamadeira/tampa, frutas de plástico, máquina de suco, fralda, roupas divertidas e itens de cabelo. É ideal para crianças a partir de 3 anos, estimulando o faz-de-conta, o cuidado e a coordenação.",
                    preco: "R$ 189,99",
                    imagem: bonecaHoraDoSuco
                },
                {
                    nome: "Baby-Alive Minha Melhor Amiga",
                    descricao: "A boneca Baby Alive Minha Melhor Amiga é uma boneca de cerca de 28 cm, ideal para crianças a partir de 3 anos, feita para brincar de cuidar. A boneca vem com roupas e acessórios variados (como capa, pijama, ou vaga fantasias dependendo da versão), cabelo para pentear com enfeites, e um recurso que permite simular que ela bebe água ou suquinho e depois “molha” a fralda — o que reforça o papel do cuidado e do faz-de-conta.",
                    preco: "R$ 299,99",
                    imagem: bonecaMelhoAmiga
                },
                {
                    nome: "Baby-Alive Pequenos Sonhos",
                    descricao: "A boneca Pequenos Sonhos tem 28 cm, ideal para crianças a partir de 3 anos. Quando você coloca a chupeta na boca da boneca, ela fecha os olhos — o que simula que ela está dormindo. A chupeta fica presa ao pijama para não se perder. Vem acessórios para a brincadeira noturna: marionete de dedo (em formato de estrela ou urso, dependendo da versão), escova de dentes e pasta de dentes de mentirinha. É um brinquedo que incentiva o cuidado, a imaginação e o momento do “boa noite”.",
                    preco: "R$ 209,99",
                    imagem: bonecaPequenosSonhos
                }
            ],
            mensagem: ''
           
        }
    },

    methods: {  
        produtoAdicionado(detalhesBoneca: any) {
            this.carrinho++
            this.mensagem = `${detalhesBoneca.nome} adicionado ao carrinho.`

            setTimeout(() => {
      this.mensagem = ''
    }, 3000)

        }
    },

    components: {BonecasItens}


}

</script>

<template>
<div class="corpo__site">
    <BonecasItens v-for="(item,index) in bonecasBabyAlive"
    :key="index"
    :detalhes-boneca="item"
    @adicionar-ao-carrinho="produtoAdicionado"

    />
</div>

<div v-if="mensagem" class="mensagem-carrinho">
    <h1>{{ mensagem }}</h1>
</div>

</template>