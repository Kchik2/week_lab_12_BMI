<script setup>
//Imports the component app
import BodyMassIndexForm from './components/BodyMassIndexForm.vue'

import {ref} from 'vue'

// bmi reactive data that will store the result from the calculateBMI function.
//I was thinking to make a computed property but it was too late.
const bmi = ref(0)

//Calculates the BMI for an user
//In this case, this function is used with emit values from a child component.
//The values that the function receive are given by emit.
function calculateBMI(height, weight) {
  bmi.value = weight / (height * height)
  //Fix the decimals into 2
  bmi.value = bmi.value.toFixed(2)
}

</script>

<template>
  <div id="application" class="card">
    <div class="card-body">
  <h1>Body Mass Index calculator</h1>
<!--Implementing child component into parent app. I aggregate a v-on to listen to the event stats-entered emit.
If stats-entered changes, parent will execute the calculateBMI function!-->
  <BodyMassIndexForm v-on:stats-entered="calculateBMI"></BodyMassIndexForm>
    </div>

<!-- To practice conditional rendering. I made two divs. If the bmi is 0: Meaning that the app has not
being used. The program will show up an animated placeholder. Else, the program will render a paragraph
with the results from calculateBMI.

    As I do not have validation, this conditional is not right, as people can place negative values and such
    the program will just render anything as long as BMI is not 0-->
<div v-if="bmi !== 0" class="card-body">
  <p>Your BMI is: {{ bmi }}</p>
  </div>
    <div v-else class="card-body">
      <p class="card-text placeholder-glow">
      <span class="placeholder col-7"></span>
      </p>
    </div>
  </div>
</template>


<style scoped>
#application {
  background-color: lightblue;
}
</style>
