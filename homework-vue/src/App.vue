<template>
  <div>
    <h1>今日行程表</h1>
    
    <!-- 顯示行程表 -->
    <p>
      今日行程：
      1. {{ schedule[0] || "" }}
      2. {{ schedule[1] || "" }}
      3. {{ schedule[2] || "" }}
    </p>

    <div v-if="currentStep < 3">
      <p>今天的第 {{ currentStep + 1 }} 個行程：</p>
      <input v-model="inputText"placeholder="要做什麼呢？">
      <button @click="addSchedule">確定</button>
    </div>

    <div v-else>
      <p>今天也要加油！</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      schedule: ["", "", ""],  
      currentStep: 0,           
      inputText: ""           
    }
  },
  methods: {
    addSchedule() {
      if (this.inputText.trim() !== "") {
        this.schedule[this.currentStep] = this.inputText;
        this.currentStep += 1;
        this.inputText = "";
      }
    }
  }
}
</script>

<style>
h1 {
  color: #42b983;
  font-family: 'Zen Maru Gothic';

}
p{
  font-family: 'Zen Maru Gothic';
}
input {
  padding: 5px;
  margin-right: 5px;
  font-family: 'Zen Maru Gothic';
}
button {
  padding: 5px 10px;
  background-color: #42b983;
  color: white;
  font-family: 'Zen Maru Gothic';
  cursor: pointer;
}
button:hover {
  background-color: #369870;
}
</style>
