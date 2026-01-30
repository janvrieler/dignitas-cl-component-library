<template>
  <button class="border blink">Vervang mij</button>
</template>

<style scoped>
.blink {
  animation: blink 0.1s 100000 alternate;
}

@keyframes blink {
  from {
    background-color: purple;
    color: yellow;
    height: 4rem;
    width: 10rem;
  }
  to {
    background-color: yellow;
    color: purple;
    height: 4rem;
    width: 12rem;
  }
}
</style>
