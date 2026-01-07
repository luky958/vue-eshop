<template>
  <header class="header">
    <div class="logo">
      <img  src="https://img.freepik.com/free-vector/bird-colorful-logo-gradient-vector_343694-1365.jpg?semt=ais_se_enriched&w=740&q=80" alt="">
      <h1>Moj obchod</h1>
    </div>

    <div class="section1"> <button>Home</button> <button>About Us</button> <button>Login</button> <button>Adress</button> </div>
    <div class="search_"> <input  v-model="searchQuery" class ="search" type="text" name="" id="" placeholder="Search"> <button type="submit" class="searchButton">  </button></div>

    <button class="cart-btn" @click="isDrawerOpen = true">
      🛒 ({{ cartCount }})
    </button>
  </header>

  <br>
  <br>
  

  <main class="page">
    <div class="filters">
    <select class="filter" v-model="sortType">
      <option value="">-- Vybrať --</option>
      <option value="az">od A po Z</option>
      <option value="za">od Z po A</option>
      <option value="low">od Najlacnejšieho</option>
      <option value="high">od Najdrahšieho</option>
    </select>

    <select class="category-filter" v-model="selectedCategory">
    <option value="">-- Všetky kategórie --</option>
    <option value="Bunda">Bunda</option>
    <option value="Nohavice">Nohavice</option>
  </select>
    </div>

    <div class="cardStyle">
      <ProductCard
        v-for="product in sortedProducts"
        :key="product.name"
        :product="product"
        @add-to-cart="addToCart"
      />
    </div>
  </main>

  <Drawer v-model:visible="isDrawerOpen" position="right" style="padding: 20px; width: 300px; background-color: white;">
  <h1>Košík</h1>

  <div v-if="cart.length === 0">
    <h3>
      Košík je prázdny
    </h3>
    
  </div>

  <div v-else>
    <div v-for="item in cart" :key="item.name" class="cart-item">
      <strong>{{ item.name }}</strong>
      <div style="display: flex; align-items: center; gap: 5px; margin: 5px 0;">
        <button @click="decrease(item)">-</button>
        <span>{{ item.qty }}</span>
        <button @click="increase(item)">+</button>
      </div>
      <div>{{ (item.price * item.qty).toFixed(2) }} €</div>
      <button @click="remove(item)">❌</button>
      <hr />
    </div>

    
    <div style="margin-top: 10px; text-align: center;">
      <button @click="buyProducts" style="padding: 10px 20px; background: #4caf50; color: white; border: none; cursor: pointer; border-radius: 5px;">
        Kúpiť produkty
      </button>
    </div>
  </div>
</Drawer>

<Toast />

</template>

<script setup>
import { ref, computed } from 'vue'
import Drawer from 'primevue/drawer'
import ProductCard from './components/ProductCard.vue'
import Toast from 'primevue/toast'
import ToastService from 'primevue/toastservice'
import productsData from '../products.json'
import { useToast } from 'primevue/usetoast'

// --- Products
const originalProducts = ref(productsData)
const cart = ref([])
const isDrawerOpen = ref(false)
const sortType = ref('')
const toast = useToast()
const selectedCategory = ref('') 
const searchQuery = ref('') 

const cartCount = computed(() =>
  cart.value.reduce((sum, item) => sum + item.qty, 0)
)

// --- Cart
function addToCart(product) {
  const found = cart.value.find(p => p.name === product.name)
  if (found) {
    found.qty++
  } else {
    cart.value.push({ ...product, qty: 1 })
  }
  isDrawerOpen.value = true 
}

function increase(item) {
  item.qty++
}

function decrease(item) {
  item.qty--
  if (item.qty === 0) remove(item)
}

function remove(item) {
  cart.value = cart.value.filter(p => p !== item)
}

// --- Buy
function buyProducts() {
  if (cart.value.length === 0) return
  toast.add({
    severity: 'success',
    summary: 'Ďakujeme!',
    detail: 'Váš nákup bol dokončený.',
    life: 3000
  })
  cart.value = [] 
}

const sortedProducts = computed(() => {
  
  let items = originalProducts.value.slice()

  // --- CatSorting
  if (selectedCategory.value) {
    items = items.filter(
      product => product.category === selectedCategory.value
    )
  }

  //--- Search
  if (searchQuery.value) {
    const search = searchQuery.value.toLowerCase()
    items = items.filter(
      product =>
        product.name.toLowerCase().includes(search) ||
        product.description.toLowerCase().includes(search)
    )
  }

  // --- Sorting
  switch (sortType.value) {
    case 'az':
      return items.slice().sort((a, b) => a.name.localeCompare(b.name))
    case 'za':
      return items.slice().sort((a, b) => b.name.localeCompare(a.name))
    case 'low':
      return items.slice().sort((a, b) => a.price - b.price)
    case 'high':
      return items.slice().sort((a, b) => b.price - a.price)
    default:
      return items
  }
})

</script>


<style scoped>
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background: white;
  border-bottom: 3px solid #000000;
  padding: 10px 20px;
  display: flex;
  justify-content: space-between;
}
.section1{
 display: flex; justify-content: center; gap: 10px ; padding-right: 250px; padding-left: 250px; 
}
.section1 button{ background-color: white; border: 0px; }
.logo{
  display: flex; align-items: center;
}
.logo img {
  width: 100px;
}

.page {
  margin-top: 80px;
  padding: 20px;
}

.cardStyle {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

.cart-btn {
  font-size: 18px;
}

.cart-item {
  border-bottom: 1px solid #ddd;
  padding: 10px 0;
}
.search{ border: 1px solid black;}

.search_{ display: flex; align-items: center;}

.search_ img{ width: 50px; }

.searchButton{ margin-top:1px ; background-color: white; border: 0px white; }
.filter{
  border-radius: 10px;
  margin-right: 5px;
}

.category-filter{
  border-radius: 10px;
}

</style>
