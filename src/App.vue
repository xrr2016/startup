<script setup lang="ts">
import { ref } from "vue";
import { invoke } from "@tauri-apps/api/core";
import { Button, ButtonGroup, Table } from "@arco-design/web-vue";

async function saveConfig() {
  await invoke("save_config");
}

async function deleteConfig() {
  await invoke("delete_config");
}

async function restartComputer() {
  await invoke("restart_computer");
}

const columns = [
  {
    title: "启动顺序",
    dataIndex: "order",
  },
  {
    title: "启动项",
    dataIndex: "name",
  },
  {
    title: "启动延迟",
    dataIndex: "delay",
  },
];

const data = ref([
  {
    key: "1",
    order: "1",
    name: "Jane Doe",
    delay: 2,
  },
  {
    key: "2",
    order: "2",
    name: "Alisa Ross",
    delay: 4,
  },
  {
    key: "3",
    order: "3",
    name: "Kevin Sandra",
    delay: 6,
  },
]);

const handleChange = (_data) => {
  console.log(_data);
  data.value = _data;
};
</script>

<template>
  <header class="header">
    <h1>Startup</h1>
    <div class="header-buttons">
      <Button size="small" type="outline" @click="saveConfig">保存配置</Button>
      <Button size="small" type="outline" status="danger" @click="deleteConfig">删除配置</Button>
      <Button size="small" type="outline" status="warning" @click="restartComputer"
        >重启电脑</Button
      >
    </div>
  </header>
  <main class="container">
    <Table
      :columns="columns"
      :data="data"
      @change="handleChange"
      :pagination="false"
      :draggable="{ type: 'handle', width: 40 }"
    />

    <Button class="add-btn" long type="primary" status="success" @click="saveConfig"
      >添加启动项</Button
    >
  </main>
</template>

<style>
:root {
  font-family: Inter, Avenir, Helvetica, Arial, sans-serif;
  font-size: 16px;
  line-height: 24px;
  font-weight: 400;
  color: #0f0f0f;
  background-color: #f6f6f6;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  -webkit-text-size-adjust: 100%;
}

.header {
  padding: 12px;
  display: flex;
  align-items: center;

  .header-buttons {
    display: flex;
    gap: 12px;
    margin-left: auto;
  }
}

.container {
  margin: 0;
  padding: 12px;

  .add-btn {
    margin-top: 12px;
  }
}

@media (prefers-color-scheme: dark) {
  :root {
    color: #f6f6f6;
    background-color: #2f2f2f;
  }
}
</style>
