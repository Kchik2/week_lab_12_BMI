<!--The job of this component is to be a FORMMMMMMM-->
<script setup>
//Imports ref for reactive data
import {ref} from 'vue'

//Define height and weight data to interact with form and get values
const height = ref(0)
const weight = ref(0)
//Define emits
const emit = defineEmits(['stats-entered'])

function statsEntered() {
//Emit height and weight data to send to parent app
  emit('stats-entered', height.value, weight.value)

}
</script>

<template>
  <div class="card-body">
    <h2> Enter your height and weight </h2>
    <!--Form that has 2 inputs. Once for height and the other one for weight.
        This inputs are chained with v-model to the reactive data declare above.-->
    <label>Height in meters:</label>
    <input v-model="height"/>

    <br>

    <label>Weight in kilograms:</label>
    <input v-model="weight"/>

    <br>
    <!--Listener that once the button is clicked. It will call the statsEntered method that emits the data
    on the inputs to the parent app.-->
    <button v-on:click="statsEntered">Calculate</button>
  </div>
</template>

<style scoped>

</style>
