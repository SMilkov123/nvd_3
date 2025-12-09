<script setup>
import { ref, onMounted, computed, watch } from "vue";
import { Line } from "vue-chartjs";
import ChartService from "../service/chartService";
import { Chart, registerables } from "chart.js";
import { useCoinsStore } from "../store/coinsStore";
Chart.register(...registerables);

// Store
const coinsStore = useCoinsStore();

// Top 4 requested coins
const topCoins = computed(() =>
  coinsStore.coinDataTop50
    .slice()
    .sort((a, b) => Number(b.volumeUsd24Hr) - Number(a.volumeUsd24Hr))
    .slice(0, 4)
);

// Colors
const colors = [
  "rgba(75, 192, 192, 0.5)",
  "rgba(54, 162, 235, 0.5)",
  "rgba(255, 99, 132, 0.5)",
  "rgba(255, 206, 86, 0.5)",
];

// Selected interval
const selectedCoinData = ref("1DAY");

// Results
const chartData = ref({});
const isLoading = ref(false); // ✔ small unique addition

// Chart options
const chartOptions = {
  responsive: true,
  interaction: { mode: "index", intersect: true },
  plugins: {
    tooltip: {
      callbacks: {
        label: ({ parsed }) => `Price: $${formatPrice(parsed.y)}`,
      },
    },
  },
  scales: {
    x: { display: false },
    y: { display: true },
  },
};

// Fetch API data
const fetchChartData = async () => {
  if (!topCoins.value.length) return;

  isLoading.value = true;
  chartData.value = {};

  for (const [index, coin] of topCoins.value.entries()) {
    try {
      const { data } = await ChartService.getChart(
        coin.id,
        selectedCoinData.value
      );

      const points = data?.data ?? [];

      chartData.value[coin.id] = {
        labels: points.map((p) => new Date(p.date).toLocaleString()),
        datasets: [
          {
            label: `${coin.symbol} USD`,
            data: points.map((p) => Number(p.priceUsd)),
            borderWidth: 2,
            fill: true,
            backgroundColor: colors[index],
            borderColor: colors[index].replace("0.5", "1"),
          },
        ],
      };
    } catch (err) {
      console.error(`Chart error for ${coin.id}:`, err);
    }
  }

  isLoading.value = false;
};

// Load when mounted
onMounted(fetchChartData);

// Refresh charts when interval changes
watch(selectedCoinData, fetchChartData);

// Format price
function formatPrice(price) {
  if (price >= 1.01) return price.toFixed(2);

  const decimals = price.toString().split(".")[1] || "";
  const firstNonZero = decimals.search(/[1-9]/);

  if (firstNonZero >= 4) return price.toFixed(8);
  if (firstNonZero >= 2) return price.toFixed(4);
  return price.toFixed(2);
}
</script>

<template>
  <div class="bg-[#1B2028] rounded-[10px] p-[20px] w-[1000px] flex flex-wrap justify-around">

    <h1 class="font-bold text-white w-full text-center mb-4 text-3xl">
      Popular Coins – Chart Overview
    </h1>

    <!-- Interval selector -->
    <div class="w-full flex justify-center mb-6">
      <select
        v-model="selectedCoinData"
        class="p-2 rounded bg-[#11141A] text-white border border-gray-600"
      >
        <option value="1DAY">Last 24 hours (1DAY)</option>
        <option value="7DAY">Past Week (7DAY)</option>
        <option value="1MTH">Past Month (1MTH)</option>
      </select>
    </div>

    <p v-if="isLoading" class="text-white text-center w-full mb-4">
      Updating charts…
    </p>

    <!-- Coin charts -->
    <div v-for="coin in topCoins" :key="coin.id" class="w-[45%] mb-6">
      <h2 class="text-white font-bold text-center mb-2">{{ coin.symbol }} Price</h2>

      <Line
        v-if="chartData[coin.id]?.labels?.length"
        :data="chartData[coin.id]"
        :options="chartOptions"
      />

      <p v-else class="text-white text-center">
        No data available for {{ coin.symbol }}.
      </p>
    </div>

  </div>
</template>
