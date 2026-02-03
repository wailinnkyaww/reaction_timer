<template>
  <h1> Result is {{ score }}</h1>
  <div v-if="score<250"><p>You are so fast</p></div>
  <div v-else-if="score>250 && score<500">Normal</div>
  <div v-else>Too slow Try Again !!</div>
</template>

<script>
export default {
props:['score']
}
</script>

<style>

</style>