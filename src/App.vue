<template>
    <div class="draggable-header"></div>
      <div class="tabs">
        <button class="tab" :class="{ active: activeTab === 'page1' }" @click="activeTab = 'page1'">
          Tab 1
        </button>
        <button class="tab" :class="{ active: activeTab === 'page2' }" @click="activeTab = 'page2'">
          Tab 2
        </button>
        <button class="tab" :class="{ active: activeTab === 'page3' }" @click="activeTab = 'page3'">
          Tab 3
        </button>
      </div>
      <div class="tab-content">
        <Page1 v-if="activeTab === 'page1'" />
        <Page2 v-if="activeTab === 'page2'" />
        <Page3 v-if="activeTab === 'page3'" />
      </div>
</template>


<script setup lang="ts">
import HelloWorld from './components/HelloWorld.vue'
import { ref } from 'vue'
import Page1 from './components/Page1.vue'
import Page2 from './components/Page2.vue'
import Page3 from './components/Page3.vue'

const activeTab = ref('page1')
</script>

<style>
.tabs {
  display: flex;
  gap: 1em;
  background: #b82222;
  padding: 10px;
}

.tab {
  padding: 0.5em 1em;
  cursor: pointer;
  background: #331991;
  border: none;
  border-radius: 4px;
}

.tab.active {
  background: #2480aa;
  font-weight: bold;
}

.tab-content {
  padding: 1em;
  background: #29AF1CFF;
  border: 1px solid #cc0891;
  margin-top: 1em;
  height: 100%;
}

.draggable-header {
  -webkit-app-region: drag;
  background-color: aquamarine;
  height: 5%;
  margin-bottom: 1em;
}
</style>

<!-- <style>
.flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}

.logo.electron:hover {
  filter: drop-shadow(0 0 2em #9FEAF9);
}

.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}

.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}

.draggable-header {
  -webkit-app-region: drag;
  height: 5vh;
  width: 100%;
  background-color: aquamarine;
}

.no-drag {
  -webkit-app-region: no-drag;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1em;
  font-size: 1.2em;
}
</style> -->