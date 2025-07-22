<script setup lang="js">
import { ref } from 'vue'

const arr = ref([])
const target = ref(0)
const currentStep = ref(0)
const currentIndex = ref(-1)
const currentValue = ref(0)
const found = ref(-1)
const sortedArray = ref(true)
const isBinarySearch = ref(false)
const binaryMin = ref(0)
const binaryMax = ref(arr.value.length - 1)


function generateArray() {
  found.value = -1
  currentStep.value = 0
  currentIndex.value = -1
  let newArray = new Set()
  while (newArray.size < 15) {
    newArray.add(Math.floor(Math.random() * 100))
  }
  if (sortedArray.value) {
    newArray = [...newArray].sort((a, b) => a - b)
  }
  arr.value = [...newArray]
  binaryMin.value = 0
  binaryMax.value = arr.value.length - 1
}

function simpleSearch() {
  if (currentStep.value >= arr.value.length) {
    return
  }
    currentStep.value++
    currentIndex.value++
    currentValue.value = arr.value[currentIndex.value]  
    if (currentValue.value === target.value) {
      found.value = currentStep.value
    }
}

function binarySearch() {
  if (currentStep.value >= arr.value.length) {
    return
  }
    currentIndex.value = Math.floor((binaryMin.value + binaryMax.value) / 2)
    currentValue.value = arr.value[currentIndex.value]
    currentStep.value++ 
    if (currentValue.value === target.value) {
      found.value = currentIndex.value
    }
    else if (currentValue.value < target.value) {
      binaryMin.value = currentIndex.value + 1
    }
    else {
      binaryMax.value = currentIndex.value - 1
    }
}

function resetSearch(value) {
  currentStep.value = 0
  currentIndex.value = -1
  currentValue.value = 0
  found.value = -1
  isBinarySearch.value = value
}

function inputTarget(event) {
  target.value = Number(event.target.value)
  currentStep.value = 0
  currentIndex.value = -1
  currentValue.value = 0
  found.value = -1
  binaryMin.value = 0
  binaryMax.value = arr.value.length - 1
  console.log(target.value)
}

</script>

<template>
  <h3>Binary Search - Двоичный поиск</h3>
  <div class="flex flex-col gap-6">
    <div class="flex gap-8 border rounded-md flex-items-center p-2">
      <div class="flex gap-8">
        <label class="flex gap-2 flex-items-center flex-justify-center">
          <input @click="sortedArray = true" type="radio" value="true" name="array" checked />
          <span>Sorted</span>
        </label>
        <label class="flex gap-2 flex-items-center flex-justify-center">
          <input @click="sortedArray = false" type="radio" value="false" name="array" />
          <span>Unsorted</span>
        </label>
        <button @click="generateArray()">Сгенерировать</button>
      </div>        
    </div>
    <div class="flex gap-16 p-2 border rounded-md">
      <label class="flex gap-2 flex-items-center flex-justify-center">
        <input @click="resetSearch(true)" type="radio" value="true" name="search" />
        <span>Бинарный поиск</span>
      </label>
      <label class="flex gap-2 flex-items-center flex-justify-center">
        <input @click="resetSearch(false)" type="radio" value="false" name="search" checked />
        <span>Поиск перебором</span>
      </label>
    </div>
    <div class="flex flex-items-center flex-justify-center border rounded-md p-2">
      <span class="flex flex-col gap-2">
        <div class="flex flex-justify-center flex-items-center gap-2">
          <span 
            v-for="(item, index) in arr" 
            :key="index" 
            class="index"
            :class="{active: isBinarySearch && (index <= binaryMax && index >= binaryMin)}">
            {{ index }}
          </span>
        </div>
        <div class="flex flex-justify-center flex-items-center gap-2">
          <span 
            v-for="(item, index) in arr" 
            :key="index" 
            class="number" 
            :class="{active: currentIndex === index, found: item === target}">
            {{ item }}
          </span>
        </div>
      </span>
    </div>
    <div v-if="!isBinarySearch" class="flex gap-4 flex-justify-between">
      <div class="flex flex-grow-2 flex-items-baseline flex-justify-center gap-2 border rounded-md p-2">
        <input :value="target" type="text" @input="inputTarget($event)" class="border rounded-md p-1"/>
        <button @click="simpleSearch()" class="btn" :disabled="found !== -1">Поиск</button>
      </div>
      <div class="flex flex-col flex-grow-3 gap-2 border rounded-md p-2">
        <span>Текущий <span class="font-bold text-blue-500">шаг</span>: {{ currentStep }}</span>
        <span>Текущий <span class="font-bold text-green-500">индекс</span>: {{ currentIndex }}</span>
        <span>Текущее <span class="font-bold text-red-500">значение</span>: {{ currentValue }}</span>
        <span>Найдено: {{ found > -1 ? 'Да' : 'Нет' }}</span>
      </div>
    </div>
    <div v-if="isBinarySearch" class="flex gap-4 flex-justify-between">
      <div class="grid grid-auto-rows-3 gap-8 border rounded-md p-2">
        <input v-model="target" type="text" @input="inputTarget($event)" class="grid-row-start-0 grid-row-end-2 border rounded-md p-1 h-8"/>
        <button @click="binarySearch()" class="btn grid-row-start-0 grid-row-end-2 h-8 flex" :disabled="found !== -1">Поиск</button>
        <ol class="list-decimal grid-row-start-2 grid-row-end-3 flex-self-stretch font-size-3 h-a">
          <li>Выберите средний элемент (индекс <code>{{ Math.floor((binaryMin + binaryMax) / 2) }}</code>)</li>
          <li>Сравните со значением, которое мы ищем, если элемент найден, то поиск завершён</li>
          <li>Если искомое значение больше, то левая граница двигается вправо</li>
          <li>Если искомое значение меньше, то правая граница двигается влево</li>
          <li>Если левая граница == правой, то элемент не найден</li>
          <li>Иначе, повторите шаги 1-4</li>
        </ol>
      </div>
      <div class="flex flex-col flex-justify-start flex-grow-3 border rounded-md p-2">
        <span>Текущий <span class="font-bold text-blue-500">шаг</span>: {{ currentStep }}</span> 
        <span>Текущий <span class="font-bold text-green-500">индекс</span>: {{ currentIndex }}</span>
        <span>Текущее <span class="font-bold text-red-500">значение</span>: {{ currentValue }}</span>
        <span>Левая граница: {{ binaryMin }}</span>
        <span>Правая граница: {{ binaryMax }}</span>
        <span class="mb-6">Найдено: {{ found > -1 ? 'Да' : 'Нет' }}</span>
      </div>
    </div>
  </div>
</template>
<style scoped>
.btn {
  padding: 2px 4px;
  border-radius: 5px;
  margin: 2px;
  border: 1px solid #fff;
  cursor: pointer;
  background-color: #1d76fa;
  color: white;
}
.number {
  padding: 2px 4px;
  border-radius: 50%;
  margin: 2px;
  border: 1px solid #ccc;
  width: 35px;
  height: 35px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-weight: bold;
}
.index {
  padding: 2px 4px;
  margin: 2px;
  width: 35px;
  height: 20px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 12px;
}
.index.active {
  background-color: #d3fd71;
  color: black;
  border-color: #d3fd71;
}
.number.active {
  background-color: #44baff;
  color: white;
  border-color: #44baff;
}
.number.found.active {
  background-color: #10cc6e9f;
  color: white;
  border-color: #21ff289f;
}
</style>

