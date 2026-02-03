<template>
  <div class="blockbox" v-if="showBlockk" @click="stopTimer">
    <h1>Block Page {{ setDelay }}</h1>
  </div>
</template>

<script>
export default {
  props: ["setDelay"],  
  components: {},
  methods: {
    startTimer(){
      this.timer=setInterval(()=>{
        this.score+=100;
      },100)
    },
    stopTimer(){
      clearInterval(this.timer);
      this.$emit("endGame",this.score);     
    }
  },
  data(){
    return{
      showBlockk:false,
      score:0,
      timer:null,
    }
  },
  mounted(){
    setTimeout(()=>{
      this.showBlockk=true;
      this.startTimer();
    },this.setDelay)
  },
  updated(){
    console.log("updated");    
  },
  unmounted(){
    console.log("unmou");    
  }
};
</script>

<style>
.blockbox{
  width: 500px;
  height: 300px;
  background-color: blueviolet;
  margin: 10px auto;
}
</style>