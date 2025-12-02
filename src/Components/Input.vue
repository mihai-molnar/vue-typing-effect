<script setup>
import { ref } from 'vue';
const inputRef = ref(null);
const currentValue = ref('');
const left = ref(0);
const top = ref(-40);
const scale = ref(3);
const rotation = ref(0);
const color = ref('#333');

const colors = ['#e74c3c', '#3498db', '#2ecc71', '#9b59b6', '#f39c12', '#1abc9c', '#e91e63', '#00bcd4'];

function getRandomColor() {
  return colors[Math.floor(Math.random() * colors.length)];
}

function getRandomRotation() {
  return (Math.random() - 0.5) * 30; // -15 to +15 degrees
}

function handleInput(event) {
  const newValue = event.target.value;
  currentValue.value = newValue[newValue.length - 1];
  left.value = event.target.selectionStart * 15;
  top.value = -40;
  scale.value = 3;
  rotation.value = getRandomRotation();
  color.value = getRandomColor();
  setTimeout(() => {
    top.value = 8;
    scale.value = 1;
    rotation.value = 0;
  }, 50);
  setTimeout(() => {
    currentValue.value = '';
  }, 300);
}

</script>
<template>
    <div class="container">
      <transition name="slide-fade">
        <div v-if="currentValue && currentValue !== ' '" class="current-char" :style="{ left: `${left}px`, top: `${top}px`, transform: `scale(${scale}) rotate(${rotation}deg)`, color: color }">{{ currentValue }}</div>
      </transition>
        <input 
            ref="inputRef" 
            type="text" 
            placeholder="Type something..." 
            class="typing-input" 
            @input="handleInput"
        />
    </div>
</template>

<style scoped>
.typing-input {
    padding: 10px;
    font-size: 16px;
    border: 1px solid #ccc;
    border-radius: 4px;
    width: 100%;
    box-sizing: border-box;
    outline: none;
    transition: border-color 0.2s ease;
    border: none;
    background: transparent;
    font-family: inherit;
    font-size: 24px;
    line-height: 1.5;
    color: inherit;
    caret-color: #007bff;
    min-height: 24px;
    letter-spacing: 5px;
}
.container {
    position: relative;
    display: inline-block;
    width: 100%;
    min-height: 24px;
}
.current-char {
    position: absolute;
    top: -30px;
    left: 0;
    z-index: 10;
    background: #fff;
    padding: 2px 6px;
    border: 1px solid #eee;
    border-radius: 3px;
    font-size: 24px;
    color: #333;
    box-shadow: 0 1px 3px rgba(0,0,0,0.1);
    transition: top 0.25s ease-out, transform 0.25s ease-out, color 0.25s ease-out;
    transform-origin: center bottom;
    pointer-events: none;
}
</style>