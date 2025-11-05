<script setup>
import { ref, computed } from 'vue'

const questions = ref([
  {
	question: 'Primeira mulher presidente da APA, criou a psicologia do self. Pesquisou memória e associação. Pesquisou memória e associações. - Foi impedida de receber doutorado em Harvard',
	answer: 1,
	options: [
		'Karen Horney',
		'Mary Whiton Calkins',
		'Margaret Floy Washburn'
	],
	selected: null
  },
  {
	question: 'Quem eu sou? - Primeira mulher doutora em psicologia nos EUA. - Estudei comportamento animal. - Escrevi *The Animal Mind*. - Trabalhei no funcionalismo e no behaviorismo comparativo',
	answer: 1,
	options: [
		'Christine Ladd-Franklin',
		'Margaret Floy Washburn',
		'Leta Stetter Hollingworth'
	],
	selected: null
  },






  
  {
	question: 'Quem eu sou? - Defendi a capacidade intelectual das mulheres. - Pesquisei superdotação. - Refutei o mito de que o ciclo menstrual afeta inteligência. - Atuei na psicologia educacional',
	answer: 2,
	options: [
		'Mary Whiton Calkins',
		'Margaret Floy Washburn',
		'Leta Stetter Hollingworth'
	],
	selected: null
  },
  {
	question: 'Quem eu sou? - Filha de Freud, mas com trajetória própria. - Criei a psicanálise infantil. - Estudei os mecanismos de defesa do ego. - Cuidei de crianças em instituições durante a guerra',
	answer: 2,
	options: [
		'Christine Ladd-Franklin',
		'Karen Horney',
		'Anna Freud'
	],
	selected: null
  },
  {
	question: 'Quem eu sou? - Psicanalista crítica de Freud. -Propus a ideia de inveja do útero. - Mostrei a importância do contexto social e cultural. - Sou pioneira na psicologia feminina',
	answer: 1,
	options: [
		'Christine Ladd-Franklin',
		'Karen Horney',
		'Leta Stetter Hollingworth'
	],
	selected: null
  },
  {
	question: 'Quem eu sou? - Fundador do primeiro laboratório depsicologia (1879). - Defendi a psicologia como ciência experimental. - Estudei processos de consciência imediata. - Pioneiro do estruturalismo',
	answer: 0,
	options: [
		'Wilhelm Wundt',
		'William James',
		'John B. Watson'
	],
	selected: null
  },
  {
	question: 'Quem eu sou? - Escrevi *Princípios de Psicologia*. -Defendi o funcionalismo. - Estudei hábitos, emoçõese fluxo de consciência. - Pai da psicologia americana',
	answer: 1,
	options: [
		'B. F. Skinner',
		'William James',
		'John B. Watson'
	],
	selected: null
  },
  {
	question: 'Quem eu sou? - Fundador do behaviorismo. -Defendi o estudo apenas do comportamento observável. - Experimento com o "pequeno Albert". -Afirmei: "Dê-me uma dúzia de crianças e farei delas oque quiser."',
	answer: 2,
	options: [
		'Alfred Adler',
		'Lev Vygotsky',
		'John B. Watson'
	],
	selected: null
  },
  {
	question: 'Quem eu sou? - Behaviorista radical. - Criei a caixa de condicionamento. - Estudei reforço positivo e negativo. - Escrevi *Walden Two*',
	answer: 0,
	options: [
		'B. F. Skinner',
		'William James',
		'Alfred Adler'
	],
	selected: null
  },
  {
	question: 'Quem eu sou? - Fundador da psicanálise. - Teoria do inconsciente, sonhos e repressão. - Conceitos: Id,Ego e Superego. - Interpretei sintomas como expressões de desejos inconscientes.',
	answer: 2,
	options: [
		'a gente precisa mesmo ',
		'colocar outras opções nesse?',
		'Sigmund Freud'
	],
	selected: null
  },
  {
	question: 'Quem eu sou? - Rompi com Freud. - Criei a psicologia analítica. - Conceitos: inconsciente coletivo, arquétipos. - Tipos psicológicos(introvertido/extrovertido).',
	answer: 0,
	options: [
		'Carl Jung',
		'Sigmund Freud',
		'Alfred Adler'
	],
	selected: null
  },{
	question: 'Quem eu sou? - Fundador da psicologia individual. -Conceito de "complexo de inferioridade". - Ênfase no sentimento de comunidade. - Valorizei a motivaçãosocial.',
	answer: 1,
	options: [
		'B. F. Skinner',
		'Alfred Adler',
		'Lev Vygotsky'
	],
	selected: null
  },{
	question: 'Quem eu sou? - Fisiologista russo. - Descobri o condicionamento clássico. - Experimento com cães e campainha. - Estudei reflexos condicionados.',
	answer: 1,
	options: [
		'Jean Piaget',
		'Ivan Pavlov',
		'Carl Jung'
	],
	selected: null
  },{
	question: 'Quem eu sou? - Behaviorista radical. - Criei a caixa de condicionamento. - Estudei reforço positivo e negativo. - Escrevi *Walden Two*',
	answer: 0,
	options: [
		'B. F. Skinner',
		'William James',
		'Alfred Adler'
	],
	selected: null
  },{
	question: 'Quem eu sou? - Psicólogo russo. - Estudei a importância da cultura e da linguagem. - Conceito de Zona de Desenvolvimento Proximal. - Valorizei a interação social no aprendizado',
	answer: 0,
	options: [
		'Lev Vygotsky',
		' B. F. Skinner',
		'Wilhelm Wundt'
	],
	selected: null
  },






  
  {
	question: 'Quem eu sou? - Matemática e psicóloga. - Criei teoria da visão das cores. - Lutei contra a exclusão feminina na ciência. - Meu doutorado só foi reconhecido anos depois',
	answer: 0,
	options: [
		'Christine Ladd-Franklin',
		'Karen Horney',
		'Anna Freud'
	],
	selected: null
  }
])

const quizCompleted = ref(false)
const currentQuestion = ref(0)
const score = computed(() => {
	let value = 0
	questions.value.map(q => {
		if (q.selected != null && q.answer == q.selected) {
			console.log('correct');
			value++
		}
	})
	return value
})

const getCurrentQuestion = computed(() => {
	let question = questions.value[currentQuestion.value]
	question.index = currentQuestion.value
	return question
})

const SetAnswer = (e) => {
	questions.value[currentQuestion.value].selected = e.target.value
	e.target.value = null
}

const NextQuestion = () => {
	if (currentQuestion.value < questions.value.length - 1) {
		currentQuestion.value++
		return
	}
	
	quizCompleted.value = true
}
</script>

<template>
	<main class="app">
		<h1>Quiz de phep?</h1>
		
		<section class="quiz" v-if="!quizCompleted">
			<div class="quiz-info">
				<span class="question">{{ getCurrentQuestion.question }}</span>
				<span class="score">Score {{ score }}/{{ questions.length }}</span>
			</div>
			
			<div class="options">
				<label 
					v-for="(option, index) in getCurrentQuestion.options" 
					:for="'option' + index" 
					:class="`option ${
						getCurrentQuestion.selected == index 
							? index == getCurrentQuestion.answer 
								? 'correct' 
								: 'wrong'
							: ''
					} ${
						getCurrentQuestion.selected != null &&
						index != getCurrentQuestion.selected
							? 'disabled'
							: ''
					}`">
					<input 
						type="radio" 
						:id="'option' + index" 
						:name="getCurrentQuestion.index" 
						:value="index" 
						v-model="getCurrentQuestion.selected" 
						:disabled="getCurrentQuestion.selected"
						@change="SetAnswer" 
					/>
					<span>{{ option }}</span>
				</label>
			</div>
			
			<button 
				@click="NextQuestion" 
				:disabled="!getCurrentQuestion.selected">
				{{ 
					getCurrentQuestion.index == questions.length - 1 
						? 'Terminar' 
						: getCurrentQuestion.selected == null
							? 'Selecionar opção'
							: 'Próxima questão'
				}}
			</button>
		</section>

		<section v-else>
			<h2>Você terminou o quiz!</h2>
			<p>Sua pontuação é: {{ score }}/{{ questions.length }}</p>
		</section>
	</main>
</template>

<style>
* {
	margin: 0;
	padding: 0;
	box-sizing: border-box;
	font-family: 'Montserrat', sans-serif;
}

body {
	background-color: #271c36;
	color: #FFF;
}

.app {
	display: flex;
	flex-direction: column;
	align-items: center;
	padding: 2rem;
	height: 100vh;
}

h1 {
	font-size: 2rem;
	margin-bottom: 2rem;
}

.quiz {
	background-color: #382a4b;
	padding: 1rem;
	width: 100%;
	max-width: 640px;
}

.quiz-info {
	display: flex;
	justify-content: space-between;
	margin-bottom: 1rem;
}

.quiz-info .question {
	color: #8F8F8F;
	font-size: 1.25rem;
}

.quiz-info.score {
	color: #FFF;
	font-size: 1.25rem;
}

.options {
	margin-bottom: 1rem;
}

.option {
	padding: 1rem;
	display: block;
	background-color: #271c36;
	margin-bottom: 0.5rem;
	border-radius: 0.5rem;
	cursor: pointer;
}

.option:hover {
	background-color: #2d213f;
}

.option.correct {
	background-color: #2cce7d;
}

.option.wrong {
	background-color: #ff5a5f;
}

.option:last-of-type {
	margin-bottom: 0;
}

.option.disabled {
	opacity: 0.5;
}

.option input {
	display: none;
}

button {
	appearance: none;
	outline: none;
	border: none;
	cursor: pointer;
	padding: 0.5rem 1rem;
	background-color: #2cce7d;
	color: #2d213f;
	font-weight: 700;
	text-transform: uppercase;
	font-size: 1.2rem;
	border-radius: 0.5rem;
}

button:disabled {
	opacity: 0.5;
}

h2 {
	font-size: 2rem;
	margin-bottom: 2rem;
	text-align: center;
}

p {
	color: #8F8F8F;
	font-size: 1.5rem;
	text-align: center;
}
</style>
