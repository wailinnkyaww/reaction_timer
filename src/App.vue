<template>
  <h1>How can you fast!!</h1>
  <button @click="play" :disabled="isplaying">Play</button>
  <div v-if="isplaying"><BlockBox :setDelay="delay" @endGame="endGame" /></div>  
  <div v-if="end" ><ShowResult :score="score"/></div>
</template>

<script>
import HelloWorld from "./components/HelloWorld.vue";
import ShowResult from "./components/ShowResult.vue";
import BlockBox from "./components/BlockBox.vue";
export default {
  name: "App",
  components: {
    HelloWorld,
    ShowResult,
    BlockBox,
  },
  data() {
    return { isplaying: false, delay: null, score: 0, end:false };
  },
  methods: {
    play() {
      this.isplaying = true;
      this.delay = 2000 + Math.random() * 5000;
    },
    endGame(score) {
      this.score = score;
      this.isplaying=false;
      this.end=true;
    },
  },
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
