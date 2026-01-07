<template>
  <div class="card">
    <h3>{{ product.name }}</h3>
    <p>{{ product.description }}</p>

    <img :src="product.imgUrl" alt="" />

    <strong>{{ product.price }} {{ product.currency }}</strong>

    <button :class="{ added: isAdded }"  @click="add">
      {{ isAdded ? 'Added!' : 'Add to cart' }} 
    </button>
  </div>
</template>

<script setup>
  import { ref } from 'vue'
  const isAdded = ref(false) 
const props = defineProps({
  product: Object
})

const emit = defineEmits(['add-to-cart'])

function add() {
  emit('add-to-cart', props.product)
  isAdded.value = true

  setTimeout(() => {
    isAdded.value = false
  }, 1000)
}


</script>

<style scoped>
.card {
  border: 3px solid rgb(19, 156, 146);
  border-radius: 20px;
  padding: 10px;
  width: 200px;
}

.card img {
  width: 100%;
}

button {
  margin-top: 10px;
  background-color: red;
  border: 0px;
  border-radius: 10px;
  margin-left: 10px;
  color: white;
  cursor: pointer;
  transition: background-color 0.3s;
}
button.added {
  background-color: green;
}
</style>
