<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";

const router = useRouter();

const username = ref("");
const password = ref("");
const tip = ref("");
const tipColor = ref("#c62828");

const users = [
  { role: "admin", username: "admin", password: "admin" },
  { role: "user", username: "admin1", password: "admin1" }
];

function handleSubmit() {
  const matchedUser = users.find(
    (user) =>
      user.username === username.value.trim() &&
      user.password === password.value.trim()
  );

  if (!matchedUser) {
    tipColor.value = "#c62828";
    tip.value = "用户名或密码错误，请重新输入。";
    return;
  }

  localStorage.setItem("role", matchedUser.role);
  localStorage.setItem("username", matchedUser.username);

  tipColor.value = "#2e7d32";
  tip.value = "登录成功，正在进入主页...";

  window.setTimeout(() => {
    router.push("/home");
  }, 300);
}
</script>

<template>
  <main class="panel">
    <form class="login-form" @submit.prevent="handleSubmit">
      <input
        v-model="username"
        class="field"
        type="text"
        name="username"
        placeholder="用户名"
      />
      <input
        v-model="password"
        class="field"
        type="password"
        name="password"
        placeholder="密码"
      />
      <button class="btn" type="submit">登录</button>
      <p class="tip" :style="{ color: tipColor }">{{ tip }}</p>
    </form>
  </main>
</template>
