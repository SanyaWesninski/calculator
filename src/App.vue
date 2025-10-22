<template>
  <div class="calculator">
    <div class="title">Калькулятор</div>
    <input v-model="display" readonly />
    <div class="buttons">
      <button @click="input('7')">7</button>
      <button @click="input('8')">8</button>
      <button @click="input('9')">9</button>
      <button @click="input('+')">+</button>

      <button @click="input('4')">4</button>
      <button @click="input('5')">5</button>
      <button @click="input('6')">6</button>
      <button @click="input('-')">−</button>

      <button @click="input('1')">1</button>
      <button @click="input('2')">2</button>
      <button @click="input('3')">3</button>
      <button @click="input('*')">×</button>

      <button @click="clear">C</button>
      <button @click="input('0')">0</button>
      <button @click="calculate" class="equals">=</button>
      <button @click="input('/')">/</button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const display = ref('0')

function clear() {
  display.value = '0'
}

function input(char) {
  if (display.value === 'Error') {
    display.value = char
  } else if (display.value === '0' && char !== '0') {
    display.value = char
  } else if (display.value === '0' && char === '0') {
    return
  } else {
    const lastChar = display.value.slice(-1)
    const ops = ['+', '-', '*', '/']
    if (ops.includes(char) && ops.includes(lastChar)) {
      display.value = display.value.slice(0, -1) + char
    } else if (ops.includes(char)) {
      display.value += ` ${char} `
    } else {
      display.value += char
    }
  }
}

function calculate() {
  if (display.value === '0' || display.value === 'Error') return

  const expr = display.value.trim()
  const tokens = expr.split(/([+\-*/])/).map(t => t.trim()).filter(t => t)

  if (tokens.length === 0 || tokens.length % 2 === 0) {
    display.value = 'Error'
    setTimeout(clear, 1000)
    return
  }

  try {
    const nums = []
    const ops = []
    for (let i = 0; i < tokens.length; i++) {
      if (i % 2 === 0) {
        const num = parseInt(tokens[i])
        if (isNaN(num)) throw new Error('Invalid number')
        nums.push(num)
      } else {
        ops.push(tokens[i])
      }
    }

    for (let i = 0; i < ops.length; i++) {
      if (ops[i] === '*' || ops[i] === '/') {
        const a = nums[i]
        const b = nums[i + 1]
        let res
        if (ops[i] === '*') {
          res = a * b
        } else {
          if (b === 0) throw new Error('Division by zero')
          res = Math.floor(a / b)
        }
        nums.splice(i, 2, res)
        ops.splice(i, 1)
        i--
      }
    }

    let result = nums[0]
    for (let i = 0; i < ops.length; i++) {
      if (ops[i] === '+') result += nums[i + 1]
      else if (ops[i] === '-') result -= nums[i + 1]
    }

    display.value = String(result)
  } catch (e) {
    display.value = 'Error'
    setTimeout(clear, 1000)
  }
}
</script>

<style scoped>
.calculator {
  background: #f5f5f5;
  padding: 20px;
  border-radius: 16px;
  width: 280px;
  font-family: 'Segoe UI', system-ui, sans-serif;
  color: #333;
  border: 1px solid #e0e0e0;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.06);
  display: flex;
  flex-direction: column;
  align-items: center;
}

.title {
  font-size: 20px;
  font-weight: 600;
  margin-bottom: 16px;
  color: #495057;
  letter-spacing: 0.5px;
}

.calculator input {
  width: 100%;
  height: 60px;
  background: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 12px;
  font-size: 24px;
  text-align: right;
  padding: 0 20px;
  color: #333;
  outline: none;
  box-sizing: border-box;
  margin-bottom: 12px;
  font-family: monospace;
  box-shadow: inset 0 1px 2px rgba(0,0,0,0.03);
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
  width: 100%;
}

.buttons button {
  height: 60px;
  border: 1px solid #e0e0e0;
  border-radius: 12px;
  background: #ffffff;
  color: #495057;
  font-size: 20px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.15s ease;
}

.buttons button:hover {
  background: #f8f9fa;
  border-color: #d0d0d0;
}

.buttons button:active {
  transform: scale(0.98);
  background: #f1f3f5;
}

.equals {
  background: #f8f9fa;
  color: #0d6efd;
  font-weight: 600;
}

.equals:hover {
  background: #e9ecef;
}
</style>