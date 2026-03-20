<script setup>
import { computed, nextTick, onMounted, ref, watch } from "vue";
import { useRouter } from "vue-router";

const router = useRouter();
const currentUserRole = localStorage.getItem("role") || "";
const isAdmin = currentUserRole === "admin";

const tickets = ref([
  {
    id: "001",
    project: "Road Project A",
    overtime: true,
    hours: 3.5,
    created_at: "2024-04-10 10:30"
  },
  {
    id: "002",
    project: "Bridge Maintenance B",
    overtime: false,
    hours: 2,
    created_at: "2024-04-09 13:00"
  },
  {
    id: "003",
    project: "Pipeline Fix C",
    overtime: true,
    hours: 4.5,
    created_at: "2024-04-08 08:00"
  },
  {
    id: "004",
    project: "Bridge Maintenance B",
    overtime: true,
    hours: 3,
    created_at: "2024-04-07 16:45"
  },
  {
    id: "005",
    project: "Tunnel Cleaning D",
    overtime: false,
    hours: 8.1,
    created_at: "2024-04-03 11:43"
  }
]);

const chartRef = ref(null);

const barData = computed(() =>
  tickets.value.map((item) => ({
    label: `${item.id} ${item.project}`,
    value: Number(item.hours)
  }))
);

function formatOvertime(value) {
  return value ? "Yes" : "No";
}

function formatHours(value) {
  return Number(value).toFixed(1);
}

function deleteTicket(id) {
  if (!isAdmin) {
    return;
  }
  tickets.value = tickets.value.filter((item) => item.id !== id);
}

function drawBarChart() {
  const canvas = chartRef.value;
  if (!canvas) {
    return;
  }
  const ctx = canvas.getContext("2d");
  const width = canvas.width;
  const height = canvas.height;
  const padding = { top: 20, right: 20, bottom: 85, left: 42 };
  const chartWidth = width - padding.left - padding.right;
  const chartHeight = height - padding.top - padding.bottom;
  const labels = barData.value.map((item) => item.label);
  const values = barData.value.map((item) => item.value);
  const maxValue = values.length ? Math.max(...values) : 1;

  ctx.clearRect(0, 0, width, height);
  ctx.fillStyle = "#fbfdff";
  ctx.fillRect(0, 0, width, height);

  ctx.strokeStyle = "#8ba2b8";
  ctx.lineWidth = 1.5;
  ctx.beginPath();
  ctx.moveTo(padding.left, padding.top);
  ctx.lineTo(padding.left, padding.top + chartHeight);
  ctx.lineTo(padding.left + chartWidth, padding.top + chartHeight);
  ctx.stroke();

  const stepCount = 5;
  ctx.font = "14px Segoe UI, Arial";
  ctx.fillStyle = "#385166";
  for (let i = 0; i <= stepCount; i += 1) {
    const value = (maxValue / stepCount) * i;
    const y = padding.top + chartHeight - (chartHeight * i) / stepCount;
    ctx.strokeStyle = "#dde5ee";
    ctx.beginPath();
    ctx.moveTo(padding.left, y);
    ctx.lineTo(padding.left + chartWidth, y);
    ctx.stroke();
    ctx.fillText(value.toFixed(1), 6, y + 4);
  }

  if (!labels.length) {
    ctx.fillStyle = "#6f8092";
    ctx.font = "16px Segoe UI, Arial";
    ctx.fillText("No Data", padding.left + chartWidth / 2 - 30, padding.top + chartHeight / 2);
    return;
  }

  const barGap = 18;
  const barWidth = Math.max(36, (chartWidth - barGap * (labels.length - 1)) / labels.length);
  const totalBarsWidth = barWidth * labels.length + barGap * (labels.length - 1);
  let x = padding.left + (chartWidth - totalBarsWidth) / 2;

  labels.forEach((label, index) => {
    const barHeight = (values[index] / maxValue) * chartHeight;
    const y = padding.top + chartHeight - barHeight;

    ctx.fillStyle = "rgba(74, 137, 194, 0.78)";
    ctx.fillRect(x, y, barWidth, barHeight);
    ctx.strokeStyle = "rgba(31, 63, 87, 0.95)";
    ctx.strokeRect(x, y, barWidth, barHeight);

    const shortLabel = label.length > 14 ? `${label.slice(0, 12)}...` : label;
    ctx.fillStyle = "#243b4e";
    ctx.font = "13px Segoe UI, Arial";
    ctx.textAlign = "center";
    ctx.fillText(shortLabel, x + barWidth / 2, padding.top + chartHeight + 18);
    ctx.fillText(values[index].toFixed(1), x + barWidth / 2, y - 6);
    x += barWidth + barGap;
  });

  ctx.textAlign = "left";
}

function logout() {
  localStorage.removeItem("role");
  localStorage.removeItem("username");
  router.push("/login");
}

onMounted(async () => {
  if (!currentUserRole) {
    router.replace("/login");
    return;
  }
  await nextTick();
  drawBarChart();
});

watch(
  () => tickets.value,
  async () => {
    await nextTick();
    drawBarChart();
  },
  { deep: true }
);
</script>

<template>
  <main class="home-panel">
    <div class="home-header">
      <h1 class="title">Tasks</h1>
      <button class="logout-btn" type="button" @click="logout">退出登录</button>
    </div>
    <section class="layout">
      <div>
        <table aria-label="工单列表">
          <thead>
            <tr>
              <th>ID</th>
              <th>Project</th>
              <th>Overtime</th>
              <th>Hours</th>
              <th>Created At</th>
              <th v-if="isAdmin" class="actions">Action</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="ticket in tickets" :key="ticket.id">
              <td>{{ ticket.id }}</td>
              <td>{{ ticket.project }}</td>
              <td>{{ formatOvertime(ticket.overtime) }}</td>
              <td>{{ formatHours(ticket.hours) }}</td>
              <td>{{ ticket.created_at }}</td>
              <td v-if="isAdmin" class="actions">
                <button class="delete-btn" type="button" @click="deleteTicket(ticket.id)">Delete</button>
              </td>
            </tr>
          </tbody>
        </table>
        <p class="empty-tip" :hidden="tickets.length !== 0">当前没有工单数据。</p>
      </div>

      <div class="chart-card">
        <h2 class="chart-title">Project Hours Distribution</h2>
        <canvas
          ref="chartRef"
          id="barChart"
          width="560"
          height="360"
          aria-label="项目工时分布柱状图"
        ></canvas>
      </div>
    </section>
  </main>
</template>
