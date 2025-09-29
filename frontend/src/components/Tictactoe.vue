<script setup>
import { ref } from "vue";

const board = ref(Array(9).fill(""));
const currentPlayer = ref("X");
const winner = ref("");

const winningCombos = [
  [0, 1, 2],
  [3, 4, 5],
  [6, 7, 8],
  [0, 3, 6],
  [1, 4, 7],
  [2, 5, 8],
  [0, 4, 8],
  [2, 4, 6],
];

const checkWinner = () => {
  for (let combo of winningCombos) {
    const [a, b, c] = combo;
    if (
      board.value[a] &&
      board.value[a] === board.value[b] &&
      board.value[a] === board.value[c]
    )
      return (winner.value = board.value[a]);
  }
};

const handleClick = (index) => {
  if (board.value[index] || winner.value) return;

  board.value[index] = currentPlayer.value;
  checkWinner();
  if (!winner.value) {
    currentPlayer.value = currentPlayer.value === "X" ? "O" : "X";
  }
};
</script>

<template>
  <div>
    <h2 v-if="winner">Winner: {{ winner }}</h2>
    <h2 v-else-if="board.every((cell) => cell)">Draw</h2>
    <div
      style="
        display: grid;
        grid-template-columns: repeat(3, 100px);
        gap: 10px;
        justify-content: center;
      "
    >
      <button
        v-for="(cell, index) in board"
        :key="index"
        @click="handleClick(index)"
        style="width: 100px; height: 100px; font-size: 2rem"
      >
        {{ cell }}
      </button>
    </div>
  </div>
</template>
