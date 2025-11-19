<template>
  <div class="container">
    <h1>AWS Cloud Practitioner Daily Quiz</h1>

    <div>
      <label>Your email (optional)</label>
      <input v-model="email" type="email" placeholder="you@example.com" />
    </div>

    <button @click="loadQuestions" :disabled="loading">
      Start Today's Quiz
    </button>

    <div v-if="loading" style="margin-top: 1rem;">Loading...</div>

    <div v-if="questions.length" style="margin-top: 1rem;">
      <div v-for="q in questions" :key="q.id" class="quiz-item">
        <div class="question">{{ q.id }}. {{ q.question }}</div>
        <div>
          <label v-for="(c, idx) in q.choices" :key="idx">
            <input type="radio" :name="`q-${q.id}`" :value="choiceLabel(idx)" @change="selectAnswer(q.id, choiceLabel(idx))" :checked="answers[q.id]===choiceLabel(idx)"/>
            {{ choiceLabel(idx) }}. {{ stripChoicePrefix(c) }}
          </label>
        </div>
      </div>

      <button @click="submitQuiz">Submit Quiz</button>
    </div>

    <div v-if="result" class="result">
      <h2>Result: {{ result.score }}/{{ questions.length }}</h2>
      <div v-for="(d, idx) in result.details" :key="idx">
        <div>{{ idx+1 }}. {{ d.question }}</div>
        <div>Yours: {{ d.userAnswer || '—' }} — Correct: {{ d.correctAnswer }}</div>
      </div>
      <div style="margin-top: 0.5rem; font-size: 0.9rem;">Forwarded: {{ result.forwarded }}</div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  data() {
    return {
      email: '',  // Only email is needed now
      questions: [],
      answers: {},
      loading: false,
      result: null
    }
  },
  methods: {
    choiceLabel(idx) { return ['A','B','C','D'][idx]; },
    stripChoicePrefix(choiceText) { return choiceText.replace(/^[A-Da-d]:\s*/, ''); },
    async loadQuestions() {
      this.loading = true;
      try {
        const resp = await axios.get(`${import.meta.env.VITE_API_BASE || 'http://localhost:4000'}/api/questions`);
        this.questions = resp.data.questions;
      } catch (err) {
        console.error(err);
        alert('Failed to load questions. Is backend running?');
      } finally {
        this.loading = false;
      }
    },
    selectAnswer(qid, choice) {
      this.$set(this.answers, qid, choice);
    },
    async submitQuiz() {
      if (!this.questions.length) { alert('No questions loaded'); return; }
      const details = this.questions.map(q => ({
        question: q.question,
        userAnswer: this.answers[q.id] || null,
        correctAnswer: q.answer
      }));
      const score = details.reduce((s, d) => s + (d.userAnswer === d.correctAnswer ? 1 : 0), 0);

      // Remove webhook, only pass email now
      const payload = { date: new Date().toISOString().slice(0,10), score, details, email: this.email };

      try {
        const resp = await axios.post(`${import.meta.env.VITE_API_BASE || 'http://localhost:4000'}/api/submit`, payload);
        this.result = { score, details, forwarded: resp.data.forwarded };
        alert('Quiz submitted. Score: ' + score);
      } catch (err) {
        console.error(err);
        alert('Failed to submit quiz. Check backend logs.');
      }
    }
  }
}
</script>

<style src="./style.css"></style>
