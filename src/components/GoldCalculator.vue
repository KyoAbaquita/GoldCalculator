<script setup>
import { ref } from 'vue'

const goldRate = ref(0)
const grams = ref(0)
const ratingCharge = ref(0)

const purities = [
  { label: '24K', factor: 1 },
  { label: '22K', factor: 0.916 },
  { label: '21K', factor: 0.875 },
  { label: '18K', factor: 0.75 },
  { label: '14K', factor: 0.585 },
  { label: '10K', factor: 0.417 },
  { label: '6K', factor: 0.25 }
]

const calculate = (factor) => {
  const base = goldRate.value * grams.value * factor
  const vat = base * 0.12
  return {
    base: base.toFixed(2),
    vat: vat.toFixed(2),
    total: (base + vat + ratingCharge.value).toFixed(2)
  }
}

// Clear all inputs
const clearInputs = () => {
  goldRate.value = 0
  grams.value = 0
  ratingCharge.value = 0
}
</script>

<template>
  <div class="calculator">
    <h2>Gold Price Calculator</h2>

    <div class="inputs">
      <div class="input-group">
        <label for="goldRate">Current Gold Rate</label>
        <input id="goldRate" v-model="goldRate" type="number" placeholder="Enter gold rate" />
      </div>
      <div class="input-group">
        <label for="grams">Number of Grams</label>
        <input id="grams" v-model="grams" type="number" placeholder="Enter grams" />
      </div>
      <div class="input-group">
        <label for="ratingCharge">Rating Charge</label>
        <input id="ratingCharge" v-model="ratingCharge" type="number" placeholder="Enter rating charge" />
      </div>
      <button class="clear-btn" @click="clearInputs">Clear</button>
    </div>

    <div class="cards">
      <div v-for="p in purities" :key="p.label" class="card">
        <h3>{{ p.label }}</h3>
        <div class="price">
          <p>Base: {{ calculate(p.factor).base }}</p>
          <p>VAT (12%): {{ calculate(p.factor).vat }}</p>
          <strong>Total: {{ calculate(p.factor).total }}</strong>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.calculator {
  max-width: 1000px;
  margin: auto;
  padding: 20px;
  font-family: Arial, sans-serif;
  text-align: center;
}

.calculator h2 {
  color: #c9a200;
  margin-bottom: 20px;
}

.inputs {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  justify-content: center;
  flex-wrap: wrap;
  align-items: flex-end;
}

.input-group {
  display: flex;
  flex-direction: column;
  text-align: left;
}

.input-group label {
  margin-bottom: 5px;
  font-weight: bold;
  font-size: 0.9em;
  color: #555;
}

.input-group input {
  padding: 12px;
  border-radius: 6px;
  border: 1px solid #ccc;
  width: 180px;
}

/* Clear button */
.clear-btn {
  padding: 12px 20px;
  border: none;
  border-radius: 6px;
  background: #ff4d4f;
  color: #fff;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.2s;
}

.clear-btn:hover {
  background: #e04344;
}

/* Cards grid */
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 15px;
}

/* Individual card */
.card {
  padding: 20px;
  border-radius: 12px;
  background: #fff;
  border: 2px solid #c9a200;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
  text-align: center;
  transition: transform 0.3s, box-shadow 0.3s;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.25);
}

.card h3 {
  color: #c9a200;
  margin-bottom: 12px;
}

.price p {
  margin: 6px 0;
}

.price strong {
  font-size: 1.2em;
  color: #333;
}
</style>
