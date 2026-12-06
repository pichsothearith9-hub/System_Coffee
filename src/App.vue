
<script setup>
import { ref, computed, watch, onMounted } from 'vue'

const STORAGE = {
  products: 'morfork_products_v1',
  orders: 'morfork_orders_v1',
  settings: 'morfork_settings_v1'
}

const defaultProducts = [
  { id: 1, name: 'Milk Coffee', kh: 'កាហ្វេទឹកដោះគោ', category: 'Coffee', price: 2, stock: 50, image: '/images/coffee/0a344cfabbe54777fb3b1ff22405507c.jpg' },
  { id: 2, name: 'Black Coffee', kh: 'កាហ្វេខ្មៅ', category: 'Coffee', price: 1.5, stock: 40, image: '/images/coffee/4a786581ddeebc3bbd948047be06bb26.jpg' },
  { id: 3, name: 'Latte', kh: 'ឡាតេ', category: 'Coffee', price: 2.5, stock: 30, image: '/images/coffee/67acc3b851a4f560f1041ee715f250ad.jpg' },
  { id: 4, name: 'Cappuccino', kh: 'កាពូឈីណូ', category: 'Coffee', price: 2.5, stock: 30, image: '/images/coffee/752262edff041e8a2e77b920309fd6d8.jpg' },
  { id: 5, name: 'Green Tea', kh: 'តែបៃតង', category: 'Tea', price: 1.5, stock: 40, image: '/images/coffee/49183626289fb902b2c3b750e928592e.jpg' },
  { id: 6, name: 'Milk Tea', kh: 'តែទឹកដោះគោ', category: 'Tea', price: 2, stock: 40, image: '/images/coffee/a674bc57c44c4d9836e5a8e369550392.jpg' },
  { id: 7, name: 'Fruit Tea', kh: 'តែផ្លែឈើ', category: 'Tea', price: 2, stock: 35, image: '/images/coffee/ac2649618fddabed4aa0e8c06a170f3e.jpg' }
]

function loadData(key, fallback) {
  try {
    const data = localStorage.getItem(key)
    return data ? JSON.parse(data) : fallback
  } catch {
    return fallback
  }
}

const products = ref(loadData(STORAGE.products, defaultProducts))
const orders = ref(loadData(STORAGE.orders, []))

const settings = ref(loadData(STORAGE.settings, {
  shopName: 'MORFORK COFFEE',
  address: 'Phnom Penh, Cambodia',
  phone: '012 345 678',
  currency: 'USD',
  language: 'English',
  receiptFooter: 'Thank you! Please come again.'
}))

const page = ref('dashboard')
const search = ref('')
const category = ref('All')
const cart = ref([])
const customer = ref('')
const payment = ref('Cash')
const discount = ref(0)

const showProductModal = ref(false)
const showReceipt = ref(false)
const showNotifications = ref(false)
const editingProduct = ref(null)
const selectedOrder = ref(null)

const productForm = ref({
  name: '',
  kh: '',
  category: 'Coffee',
  price: '',
  stock: 20,
  image: ''
})

const stockSearch = ref('')
const orderSearch = ref('')
const reportPeriod = ref('today')
const reportDate = ref(new Date().toISOString().slice(0, 10))

const notificationList = ref(
  loadData('morfork_notifications_v1', [])
)

const categories = ['All', 'Coffee', 'Tea']

const isKhmer = computed(() => settings.value.language === 'Khmer')

const text = (en, kh) => isKhmer.value ? kh : en

watch(products, v => {
  localStorage.setItem(STORAGE.products, JSON.stringify(v))
}, { deep: true })

watch(orders, v => {
  localStorage.setItem(STORAGE.orders, JSON.stringify(v))
}, { deep: true })

watch(settings, v => {
  localStorage.setItem(STORAGE.settings, JSON.stringify(v))
}, { deep: true })

watch(notificationList, v => {
  localStorage.setItem('morfork_notifications_v1', JSON.stringify(v))
}, { deep: true })

const filteredProducts = computed(() => {
  return products.value.filter(p => {
    const matchCategory = category.value === 'All' || p.category === category.value
    const keyword = search.value.toLowerCase()

    const matchSearch =
      p.name.toLowerCase().includes(keyword) ||
      (p.kh || '').toLowerCase().includes(keyword)

    return matchCategory && matchSearch
  })
})

const subtotal = computed(() =>
  cart.value.reduce((sum, item) => sum + item.price * item.qty, 0)
)

const discountPercent = computed(() =>
  Math.min(100, Math.max(0, Number(discount.value) || 0))
)

const discountAmount = computed(() =>
  subtotal.value * discountPercent.value / 100
)

const total = computed(() =>
  Math.max(0, subtotal.value - discountAmount.value)
)

const today = () => new Date().toDateString()

const todayOrders = computed(() =>
  orders.value.filter(o => new Date(o.date).toDateString() === today())
)

const todaySales = computed(() =>
  todayOrders.value.reduce((sum, o) => sum + Number(o.total), 0)
)

const lowStockProducts = computed(() =>
  products.value.filter(p => Number(p.stock) <= 5)
)

const lowStockCount = computed(() => lowStockProducts.value.length)

const totalSales = computed(() =>
  orders.value.reduce((sum, o) => sum + Number(o.total), 0)
)

const totalItemsSold = computed(() =>
  orders.value.reduce((sum, order) =>
    sum + order.items.reduce((s, item) => s + item.qty, 0), 0)
)

const filteredStock = computed(() =>
  products.value.filter(p =>
    p.name.toLowerCase().includes(stockSearch.value.toLowerCase())
  )
)

const filteredOrders = computed(() =>
  orders.value.filter(o =>
    o.id.toLowerCase().includes(orderSearch.value.toLowerCase()) ||
    o.customer.toLowerCase().includes(orderSearch.value.toLowerCase())
  )
)

const reportOrders = computed(() => {
  return orders.value.filter(order => {
    const d = new Date(order.date)
    const now = new Date()

    if (reportPeriod.value === 'today') {
      return d.toDateString() === now.toDateString()
    }

    if (reportPeriod.value === 'week') {
      const start = new Date()
      start.setDate(now.getDate() - 6)
      start.setHours(0, 0, 0, 0)
      return d >= start && d <= now
    }

    if (reportPeriod.value === 'month') {
      return d.getMonth() === now.getMonth() &&
        d.getFullYear() === now.getFullYear()
    }

    return d.toISOString().slice(0, 10) === reportDate.value
  })
})

const reportSales = computed(() =>
  reportOrders.value.reduce((sum, o) => sum + Number(o.total), 0)
)

const reportCount = computed(() => reportOrders.value.length)

const reportAverage = computed(() =>
  reportCount.value ? reportSales.value / reportCount.value : 0
)

const reportItems = computed(() => {
  const result = {}

  reportOrders.value.forEach(order => {
    order.items.forEach(item => {
      result[item.name] = (result[item.name] || 0) + item.qty
    })
  })

  return Object.entries(result)
    .map(([name, qty]) => ({ name, qty }))
    .sort((a, b) => b.qty - a.qty)
})

function money(value) {
  const amount = Number(value) || 0
  return settings.value.currency === 'KHR'
    ? amount.toLocaleString('en-US') + '៛'
    : '$' + amount.toFixed(2)
}

function formatDate(value) {
  return new Date(value).toLocaleString(
    settings.value.language === 'Khmer' ? 'km-KH' : 'en-US'
  )
}

function notify(title, message, type = 'info') {
  notificationList.value.unshift({
    id: Date.now() + Math.random(),
    title,
    message,
    type,
    date: new Date().toISOString(),
    read: false
  })

  notificationList.value = notificationList.value.slice(0, 50)
}

const unreadCount = computed(() =>
  notificationList.value.filter(n => !n.read).length
)

function markNotificationsRead() {
  notificationList.value.forEach(n => n.read = true)
}

function addToCart(product) {
  if (product.stock <= 0) {
    alert(text('Product is out of stock!', 'ផលិតផលនេះអស់ស្តុកហើយ!'))
    return
  }

  const existing = cart.value.find(item => item.id === product.id)

  if (existing) {
    if (existing.qty >= product.stock) {
      alert(text('Not enough stock!', 'ស្តុកមិនគ្រប់គ្រាន់ទេ!'))
      return
    }
    existing.qty++
  } else {
    cart.value.push({ ...product, qty: 1 })
  }
}

function changeQty(item, amount) {
  const product = products.value.find(p => p.id === item.id)

  if (!product) return

  if (amount > 0 && item.qty >= product.stock) {
    alert(text('Not enough stock!', 'ស្តុកមិនគ្រប់គ្រាន់ទេ!'))
    return
  }

  item.qty += amount

  if (item.qty <= 0) {
    cart.value = cart.value.filter(p => p.id !== item.id)
  }
}

function clearCart() {
  cart.value = []
  customer.value = ''
  discount.value = 0
  payment.value = 'Cash'
}

function checkout() {
  if (!cart.value.length) {
    alert(text('Please add products first!', 'សូមជ្រើសរើសផលិតផលជាមុន!'))
    return
  }

  for (const item of cart.value) {
    const product = products.value.find(p => p.id === item.id)

    if (!product || product.stock < item.qty) {
      alert(text('Stock changed. Please check your cart.', 'ស្តុកបានផ្លាស់ប្តូរ សូមពិនិត្យកន្ត្រក!'))
      return
    }
  }

  const order = {
    id: 'MF-' + Date.now().toString().slice(-8),
    date: new Date().toISOString(),
    customer: customer.value.trim() || 'Walk-in Customer',
    items: cart.value.map(item => ({
      id: item.id,
      name: item.name,
      price: item.price,
      qty: item.qty,
      image: item.image
    })),
    subtotal: subtotal.value,
    discountPercent: discountPercent.value,
    discount: discountAmount.value,
    total: total.value,
    payment: payment.value,
    status: 'Paid'
  }

  orders.value.unshift(order)

  cart.value.forEach(item => {
    const product = products.value.find(p => p.id === item.id)
    if (product) {
      product.stock -= item.qty

      if (product.stock <= 5) {
        notify(
          'Low stock alert',
          product.name + ' has only ' + product.stock + ' left.',
          'warning'
        )
      }
    }
  })

  notify('New order', 'Order ' + order.id + ' has been completed.', 'success')

  selectedOrder.value = order
  clearCart()
  showReceipt.value = true
}

function openReceipt(order) {
  selectedOrder.value = order
  showReceipt.value = true
}

function printReceipt() {
  window.print()
}

function resetProductForm() {
  productForm.value = {
    name: '',
    kh: '',
    category: 'Coffee',
    price: '',
    stock: 20,
    image: ''
  }

  editingProduct.value = null
}

function openAddProduct() {
  resetProductForm()
  showProductModal.value = true
}

function editProduct(product) {
  editingProduct.value = product.id

  productForm.value = {
    name: product.name,
    kh: product.kh || '',
    category: product.category,
    price: product.price,
    stock: product.stock,
    image: product.image || ''
  }

  showProductModal.value = true
}

function saveProduct() {
  const form = productForm.value

  if (!form.name.trim() || Number(form.price) <= 0) {
    alert(text('Enter a valid name and price.', 'សូមបញ្ចូលឈ្មោះ និងតម្លៃត្រឹមត្រូវ!'))
    return
  }

  if (Number(form.stock) < 0) {
    alert('Stock cannot be negative.')
    return
  }

  const data = {
    name: form.name.trim(),
    kh: form.kh.trim(),
    category: form.category,
    price: Number(form.price),
    stock: Number(form.stock),
    image: form.image.trim()
  }

  if (editingProduct.value) {
    const index = products.value.findIndex(p => p.id === editingProduct.value)

    if (index !== -1) {
      products.value[index] = {
        ...products.value[index],
        ...data
      }
    }

    notify('Product updated', data.name + ' was updated.', 'success')
  } else {
    products.value.push({
      id: Date.now(),
      ...data
    })

    notify('Product added', data.name + ' was added.', 'success')
  }

  showProductModal.value = false
  resetProductForm()
}

function deleteProduct(id) {
  const product = products.value.find(p => p.id === id)

  if (!product) return

  if (!confirm(text('Delete this product?', 'តើអ្នកចង់លុបផលិតផលនេះមែនទេ?'))) return

  products.value = products.value.filter(p => p.id !== id)
  cart.value = cart.value.filter(p => p.id !== id)

  notify('Product deleted', product.name + ' was deleted.', 'warning')
}

function adjustStock(product, amount) {
  const nextStock = Number(product.stock) + Number(amount)

  if (nextStock < 0) {
    alert('Stock cannot be negative.')
    return
  }

  product.stock = nextStock

  notify(
    'Stock updated',
    product.name + ' stock is now ' + product.stock + '.',
    'success'
  )
}

function exportCSV() {
  const rows = [
    ['Order ID', 'Date', 'Customer', 'Payment', 'Subtotal', 'Discount', 'Total', 'Status']
  ]

  reportOrders.value.forEach(o => {
    rows.push([
      o.id,
      formatDate(o.date),
      o.customer,
      o.payment,
      o.subtotal,
      o.discount,
      o.total,
      o.status
    ])
  })

  const csv = rows.map(row =>
    row.map(value => '"' + String(value ?? '').replaceAll('"', '""') + '"').join(',')
  ).join('\n')

  const blob = new Blob(['\uFEFF' + csv], {
    type: 'text/csv;charset=utf-8;'
  })

  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')

  link.href = url
  link.download = 'morfork-sales-report.csv'
  link.click()

  URL.revokeObjectURL(url)
}

function saveSettings() {
  localStorage.setItem(STORAGE.settings, JSON.stringify(settings.value))
  alert(text('Settings saved successfully!', 'រក្សាទុកការកំណត់បានជោគជ័យ!'))
}

function backupData() {
  const backup = {
    products: products.value,
    orders: orders.value,
    settings: settings.value,
    notifications: notificationList.value
  }

  const blob = new Blob(
    [JSON.stringify(backup, null, 2)],
    { type: 'application/json' }
  )

  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = 'morfork-backup-' + new Date().toISOString().slice(0, 10) + '.json'
  link.click()
  URL.revokeObjectURL(url)
}

function restoreBackup(event) {
  const file = event.target.files?.[0]
  if (!file) return

  const reader = new FileReader()

  reader.onload = () => {
    try {
      const data = JSON.parse(reader.result)

      if (!Array.isArray(data.products) || !Array.isArray(data.orders)) {
        throw new Error('Invalid backup')
      }

      if (!confirm('Replace current data with this backup?')) return

      products.value = data.products
      orders.value = data.orders
      settings.value = { ...settings.value, ...(data.settings || {}) }
      notificationList.value = data.notifications || []

      alert('Backup restored successfully!')
    } catch {
      alert('Invalid backup file.')
    }
  }

  reader.readAsText(file)
  event.target.value = ''
}

function resetDemoData() {
  if (!confirm('Reset all products and orders to demo data?')) return

  products.value = JSON.parse(JSON.stringify(defaultProducts))
  orders.value = []
  notificationList.value = []
  clearCart()

  notify('System reset', 'Demo data has been restored.', 'info')
}

onMounted(() => {
  // Initial low-stock notifications
  if (lowStockProducts.value.length) {
    // Notifications are also checked whenever checkout or stock changes.
  }
})
</script>

<template>
  <div class="app-shell">
    <!-- SIDEBAR -->
    <aside class="sidebar">
      <div class="brand">
          <img style="width: 50px;height: 50px;object-fit: cover;border-radius: 100%;" src="https://i.pinimg.com/1200x/ea/b0/f3/eab0f3e3925897aa35fc4d8bc64beb84.jpg" alt="">
        <div>
          <h2>MORRDORK</h2>
          <span>COFFEE HOUSE</span>
        </div>
      </div>

      <div class="nav-heading">{{ text('MAIN MENU', 'ម៉ឺនុយមេ') }}</div>

      <button
        v-for="item in [
          { id: 'dashboard', en: 'Dashboard', kh: 'ផ្ទាំងគ្រប់គ្រង' },
          { id: 'pos', en: 'Point of Sale', kh: 'ប្រព័ន្ធលក់' },
          { id: 'products', en: 'Products', kh: 'ផលិតផល' },
          { id: 'inventory', en: 'Inventory', kh: 'គ្រប់គ្រងស្តុក' },
          { id: 'orders', en: 'Orders', kh: 'ការបញ្ជាទិញ' },
          { id: 'reports', en: 'Sales Reports', kh: 'របាយការណ៍លក់' }
        ]"
        :key="item.id"
        class="nav-link"
        :class="{ active: page === item.id }"
        @click="page = item.id"
      >
        <span class="nav-indicator"></span>
        {{ text(item.en, item.kh) }}
      </button>

      <div class="nav-heading secondary-heading">{{ text('SYSTEM', 'ប្រព័ន្ធ') }}</div>

      <button
        class="nav-link"
        :class="{ active: page === 'settings' }"
        @click="page = 'settings'"
      >
        <span class="nav-indicator"></span>
        {{ text('Settings', 'ការកំណត់') }}
      </button>

      <div class="sidebar-bottom">
        <div class="profile">
            <img style="width: 50px;height: 50px;border-radius: 100%;object-fit: cover;" src="../public/images/coffee/DSC02504 copy copy.jpg" alt="">
          <div>
            <strong>PICH SOTHEARITH</strong>
            <span>{{ text('Administrator', 'អ្នកគ្រប់គ្រង') }}</span>
          </div>
        </div>
        <div class="sidebar-copy">© 2026 MORFORK COFFEE</div>
      </div>
    </aside>

    <!-- MAIN -->
    <main class="main-area">

      <header class="topbar">
        <div class="page-title">
          <span>MORFORK COFFEE /</span>
          <h1>
            {{
              ({
                dashboard: text('Dashboard', 'ផ្ទាំងគ្រប់គ្រង'),
                pos: text('Point of Sale', 'ប្រព័ន្ធលក់'),
                products: text('Products', 'ផលិតផល'),
                inventory: text('Inventory', 'គ្រប់គ្រងស្តុក'),
                orders: text('Orders', 'ការបញ្ជាទិញ'),
                reports: text('Sales Reports', 'របាយការណ៍លក់'),
                settings: text('Settings', 'ការកំណត់')
              })[page]
            }}
          </h1>
        </div>

        <div class="top-actions">
          <button class="notification-button" @click="showNotifications = !showNotifications">
            Notifications
            <span v-if="unreadCount" class="notification-count">{{ unreadCount }}</span>
          </button>

          <select v-model="settings.language" class="language-select">
            <option value="English">English</option>
            <option value="Khmer">ខ្មែរ</option>
          </select>

          <div class="manager-label">
            <span class="online-dot"></span>
            MANAGER
          </div>
        </div>

        <div v-if="showNotifications" class="notification-dropdown">
          <div class="notification-head">
            <strong>{{ text('Notifications', 'ការជូនដំណឹង') }}</strong>
            <button @click="markNotificationsRead">{{ text('Mark all read', 'អានទាំងអស់') }}</button>
          </div>

          <div v-for="n in notificationList.slice(0, 12)" :key="n.id" class="notification-item">
            <span :class="['notification-dot', n.type]"></span>
            <div>
              <strong>{{ n.title }}</strong>
              <p>{{ n.message }}</p>
              <small>{{ formatDate(n.date) }}</small>
            </div>
          </div>

          <p v-if="!notificationList.length" class="empty-state">No notifications yet.</p>
        </div>
      </header>

      <!-- DASHBOARD -->
      <section v-if="page === 'dashboard'" class="page-content">
        <div class="welcome-row">
          <div>
            <h2>{{ text('Welcome back!', 'សូមស្វាគមន៍មកវិញ!') }}</h2>
            <p>{{ text('Here is what is happening in your coffee shop today.', 'នេះជាស្ថានភាពហាងកាហ្វេរបស់អ្នកថ្ងៃនេះ។') }}</p>
          </div>
          <button class="brown-button" @click="page = 'pos'">+ {{ text('New Sale', 'ការលក់ថ្មី') }}</button>
        </div>

        <div class="stats-grid">
          <div class="stat-card">
            <span>{{ text("TODAY'S SALES", 'ចំណូលថ្ងៃនេះ') }}</span>
            <h2>{{ money(todaySales) }}</h2>
            <small>{{ todayOrders.length }} {{ text('completed orders', 'ការបញ្ជាទិញ') }}</small>
          </div>

          <div class="stat-card">
            <span>{{ text("TODAY'S ORDERS", 'ការបញ្ជាទិញថ្ងៃនេះ') }}</span>
            <h2>{{ todayOrders.length }}</h2>
            <small>{{ text('Total transactions', 'ប្រតិបត្តិការសរុប') }}</small>
          </div>

          <div class="stat-card">
            <span>{{ text('TOTAL PRODUCTS', 'ផលិតផលសរុប') }}</span>
            <h2>{{ products.length }}</h2>
            <small>{{ text('Available products', 'ផលិតផលក្នុងហាង') }}</small>
          </div>

          <div class="stat-card warning-card">
            <span>{{ text('LOW STOCK', 'ស្តុកជិតអស់') }}</span>
            <h2>{{ lowStockCount }}</h2>
            <small>{{ text('Products need restocking', 'ផលិតផលត្រូវបន្ថែមស្តុក') }}</small>
          </div>
        </div>

        <div class="dashboard-grid">
          <div class="panel">
            <div class="panel-heading">
              <div>
                <h3>{{ text('Recent Orders', 'ការបញ្ជាទិញថ្មីៗ') }}</h3>
                <p>{{ text('Latest transactions', 'ប្រតិបត្តិការថ្មីៗ') }}</p>
              </div>
              <button class="text-button" @click="page = 'orders'">{{ text('View all', 'មើលទាំងអស់') }}</button>
            </div>

            <div class="table-scroll">
              <table>
                <thead>
                  <tr>
                    <th>ORDER ID</th>
                    <th>CUSTOMER</th>
                    <th>DATE</th>
                    <th>TOTAL</th>
                    <th>STATUS</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="o in orders.slice(0, 6)" :key="o.id">
                    <td class="bold-cell">{{ o.id }}</td>
                    <td>{{ o.customer }}</td>
                    <td>{{ formatDate(o.date) }}</td>
                    <td>{{ money(o.total) }}</td>
                    <td><span class="status-label">{{ o.status }}</span></td>
                  </tr>
                  <tr v-if="!orders.length">
                    <td colspan="5" class="empty-state">No orders available.</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <div class="panel">
            <div class="panel-heading">
              <div>
                <h3>{{ text('Stock Alerts', 'ការជូនដំណឹងស្តុក') }}</h3>
                <p>{{ text('Products running low', 'ផលិតផលស្តុកតិច') }}</p>
              </div>
            </div>

            <div v-for="p in lowStockProducts" :key="p.id" class="stock-alert">
              <div>
                <strong>{{ p.name }}</strong>
                <span>{{ p.category }}</span>
              </div>
              <span class="stock-number">{{ p.stock }} left</span>
            </div>

            <p v-if="!lowStockCount" class="empty-state">All products have sufficient stock.</p>
            <button class="outline-button full-button" @click="page = 'inventory'">Manage Inventory</button>
          </div>
        </div>

        <div class="panel summary-panel">
          <div class="panel-heading">
            <div>
              <h3>{{ text('Business Overview', 'ទិដ្ឋភាពទូទៅ') }}</h3>
              <p>{{ text('All-time performance', 'លទ្ធផលសរុប') }}</p>
            </div>
          </div>

          <div class="overview-grid">
            <div>
              <span>Total Revenue</span>
              <strong>{{ money(totalSales) }}</strong>
            </div>
            <div>
              <span>Total Orders</span>
              <strong>{{ orders.length }}</strong>
            </div>
            <div>
              <span>Items Sold</span>
              <strong>{{ totalItemsSold }}</strong>
            </div>
            <div>
              <span>Average Order</span>
              <strong>{{ money(orders.length ? totalSales / orders.length : 0) }}</strong>
            </div>
          </div>
        </div>
      </section>

      <!-- POS -->
      <section v-if="page === 'pos'" class="page-content pos-page">
        <div class="pos-products">
          <div class="section-title">
            <div>
              <h2>{{ text('Drinks Menu', 'ម៉ឺនុយភេសជ្ជៈ') }}</h2>
              <p>{{ text('Choose your favorite drink', 'ជ្រើសរើសភេសជ្ជៈដែលអ្នកចូលចិត្ត') }}</p>
            </div>
            <input v-model="search" class="search-input" placeholder="Search products...">
          </div>

          <div class="category-tabs">
            <button
              v-for="c in categories"
              :key="c"
              :class="{ selected: category === c }"
              @click="category = c"
            >{{ c }}</button>
          </div>

          <div class="drink-grid">
            <button
              v-for="p in filteredProducts"
              :key="p.id"
              class="drink-card"
              :disabled="p.stock <= 0"
              @click="addToCart(p)"
            >
              <div class="drink-image">
                <img v-if="p.image" :src="p.image" :alt="p.name" @error="$event.target.style.display='none'">
                <span v-if="!p.image">NO IMAGE</span>
              </div>

              <div class="drink-details">
                <span class="drink-category">{{ p.category }}</span>
                <h3>{{ isKhmer && p.kh ? p.kh : p.name }}</h3>
                <div class="drink-bottom">
                  <strong>{{ money(p.price) }}</strong>
                  <span :class="p.stock <= 5 ? 'out-stock' : 'in-stock'">{{ p.stock }} left</span>
                </div>
              </div>
            </button>

            <p v-if="!filteredProducts.length" class="empty-state">No products found.</p>
          </div>
        </div>

        <aside class="cart-panel">
          <div class="cart-heading">
            <div>
              <h2>{{ text('Current Order', 'ការបញ្ជាទិញ') }}</h2>
              <p>{{ cart.length }} {{ text('items', 'មុខទំនិញ') }}</p>
            </div>
            <button class="text-button" @click="clearCart">Clear</button>
          </div>

          <label class="field-label">{{ text('Customer Name', 'ឈ្មោះអតិថិជន') }}</label>
          <input v-model="customer" class="form-input" placeholder="Walk-in customer">

          <div class="cart-items">
            <div v-for="item in cart" :key="item.id" class="cart-row">
              <img v-if="item.image" :src="item.image" alt="" @error="$event.target.style.display='none'">
              <div class="cart-item-info">
                <strong>{{ item.name }}</strong>
                <span>{{ money(item.price) }}</span>
                <div class="quantity-control">
                  <button @click="changeQty(item, -1)">−</button>
                  <span>{{ item.qty }}</span>
                  <button @click="changeQty(item, 1)">+</button>
                </div>
              </div>
              <strong>{{ money(item.price * item.qty) }}</strong>
            </div>

            <div v-if="!cart.length" class="cart-empty">
              <h3>Your cart is empty</h3>
              <p>Select drinks to start an order.</p>
            </div>
          </div>

          <div class="cart-checkout">
            <label class="field-label">{{ text('Discount (%)', 'បញ្ចុះតម្លៃ (%)') }}</label>
            <input v-model.number="discount" type="number" min="0" max="100" class="form-input">

            <label class="field-label">{{ text('Payment Method', 'វិធីទូទាត់') }}</label>
            <select v-model="payment" class="form-input">
              <option value="Cash">Cash</option>
              <option value="KHQR / ABA">KHQR / ABA</option>
              <option value="Bank Card">Bank Card</option>
            </select>

            <div class="total-row">
              <span>Subtotal</span>
              <strong>{{ money(subtotal) }}</strong>
            </div>

            <div class="total-row">
              <span>Discount</span>
              <strong>-{{ money(discountAmount) }}</strong>
            </div>

            <div class="grand-total">
              <span>Total</span>
              <strong>{{ money(total) }}</strong>
            </div>

            <button class="checkout-button" :disabled="!cart.length" @click="checkout">
              COMPLETE PAYMENT
            </button>
          </div>
        </aside>
      </section>

      <!-- PRODUCTS -->
      <section v-if="page === 'products'" class="page-content">
        <div class="section-title">
          <div>
            <h2>{{ text('Product Management', 'គ្រប់គ្រងផលិតផល') }}</h2>
            <p>{{ text('Manage your coffee shop products', 'គ្រប់គ្រងផលិតផលក្នុងហាង') }}</p>
          </div>
          <button class="brown-button" @click="openAddProduct">+ Add Product</button>
        </div>

        <div class="stats-grid product-stats">
          <div class="stat-card">
            <span>TOTAL PRODUCTS</span>
            <h2>{{ products.length }}</h2>
          </div>
          <div class="stat-card">
            <span>COFFEE</span>
            <h2>{{ products.filter(p => p.category === 'Coffee').length }}</h2>
          </div>
          <div class="stat-card">
            <span>TEA</span>
            <h2>{{ products.filter(p => p.category === 'Tea').length }}</h2>
          </div>
          <div class="stat-card">
            <span>LOW STOCK</span>
            <h2>{{ lowStockCount }}</h2>
          </div>
        </div>

        <div class="panel">
          <div class="panel-heading">
            <div>
              <h3>Product List</h3>
              <p>{{ products.length }} registered products</p>
            </div>
          </div>

          <div class="table-scroll">
            <table>
              <thead>
                <tr>
                  <th>PRODUCT</th>
                  <th>CATEGORY</th>
                  <th>PRICE</th>
                  <th>STOCK</th>
                  <th>ACTION</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="p in products" :key="p.id">
                  <td>
                    <div class="product-table-name">
                      <img v-if="p.image" :src="p.image" alt="" @error="$event.target.style.display='none'">
                      <div>
                        <strong>{{ p.name }}</strong>
                        <small>{{ p.kh }}</small>
                      </div>
                    </div>
                  </td>
                  <td>{{ p.category }}</td>
                  <td>{{ money(p.price) }}</td>
                  <td><span :class="p.stock <= 5 ? 'stock-danger' : ''">{{ p.stock }}</span></td>
                  <td class="action-cell">
                    <button class="edit-button" @click="editProduct(p)">Edit</button>
                    <button class="delete-button" @click="deleteProduct(p.id)">Delete</button>
                  </td>
                </tr>
                <tr v-if="!products.length">
                  <td colspan="5" class="empty-state">No products available.</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- INVENTORY -->
      <section v-if="page === 'inventory'" class="page-content">
        <div class="section-title">
          <div>
            <h2>Inventory Management</h2>
            <p>Track and manage your product stock.</p>
          </div>
        </div>

        <div class="stats-grid">
          <div class="stat-card">
            <span>TOTAL PRODUCTS</span>
            <h2>{{ products.length }}</h2>
          </div>
          <div class="stat-card">
            <span>TOTAL STOCK UNITS</span>
            <h2>{{ products.reduce((s, p) => s + Number(p.stock), 0) }}</h2>
          </div>
          <div class="stat-card warning-card">
            <span>LOW STOCK PRODUCTS</span>
            <h2>{{ lowStockCount }}</h2>
          </div>
          <div class="stat-card">
            <span>OUT OF STOCK</span>
            <h2>{{ products.filter(p => p.stock === 0).length }}</h2>
          </div>
        </div>

        <div class="panel">
          <div class="panel-heading">
            <div>
              <h3>Stock Control</h3>
              <p>Increase or decrease product quantities.</p>
            </div>
            <input v-model="stockSearch" class="search-input" placeholder="Search product...">
          </div>

          <div class="table-scroll">
            <table>
              <thead>
                <tr>
                  <th>PRODUCT</th>
                  <th>CATEGORY</th>
                  <th>AVAILABLE STOCK</th>
                  <th>STOCK STATUS</th>
                  <th>ADJUSTMENT</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="p in filteredStock" :key="p.id">
                  <td><strong>{{ p.name }}</strong></td>
                  <td>{{ p.category }}</td>
                  <td>{{ p.stock }}</td>
                  <td>
                    <span v-if="p.stock === 0" class="stock-danger">Out of stock</span>
                    <span v-else-if="p.stock <= 5" class="stock-danger">Low stock</span>
                    <span v-else class="status-label">In stock</span>
                  </td>
                  <td class="adjustment-actions">
                    <button @click="adjustStock(p, -1)">−</button>
                    <button @click="adjustStock(p, 1)">+</button>
                    <button class="add-stock-button" @click="adjustStock(p, 10)">+10 Stock</button>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- ORDERS -->
      <section v-if="page === 'orders'" class="page-content">
        <div class="section-title">
          <div>
            <h2>Order History</h2>
            <p>View all transactions and print receipts.</p>
          </div>
          <input v-model="orderSearch" class="search-input" placeholder="Search order or customer...">
        </div>

        <div class="stats-grid">
          <div class="stat-card">
            <span>TOTAL ORDERS</span>
            <h2>{{ orders.length }}</h2>
          </div>
          <div class="stat-card">
            <span>TODAY'S ORDERS</span>
            <h2>{{ todayOrders.length }}</h2>
          </div>
          <div class="stat-card">
            <span>TODAY'S SALES</span>
            <h2>{{ money(todaySales) }}</h2>
          </div>
          <div class="stat-card">
            <span>ALL-TIME SALES</span>
            <h2>{{ money(totalSales) }}</h2>
          </div>
        </div>

        <div class="panel">
          <div class="table-scroll">
            <table>
              <thead>
                <tr>
                  <th>ORDER ID</th>
                  <th>CUSTOMER</th>
                  <th>DATE</th>
                  <th>PAYMENT</th>
                  <th>TOTAL</th>
                  <th>STATUS</th>
                  <th>RECEIPT</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="o in filteredOrders" :key="o.id">
                  <td class="bold-cell">{{ o.id }}</td>
                  <td>{{ o.customer }}</td>
                  <td>{{ formatDate(o.date) }}</td>
                  <td>{{ o.payment }}</td>
                  <td>{{ money(o.total) }}</td>
                  <td><span class="status-label">{{ o.status }}</span></td>
                  <td><button class="text-button" @click="openReceipt(o)">View Receipt</button></td>
                </tr>
                <tr v-if="!filteredOrders.length">
                  <td colspan="7" class="empty-state">No orders found.</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- REPORTS -->
      <section v-if="page === 'reports'" class="page-content">
        <div class="section-title">
          <div>
            <h2>Sales Reports</h2>
            <p>Analyze your coffee shop performance.</p>
          </div>
          <button class="brown-button" @click="exportCSV">Export CSV</button>
        </div>

        <div class="report-filters">
          <select v-model="reportPeriod" class="form-input">
            <option value="today">Today</option>
            <option value="week">Last 7 Days</option>
            <option value="month">This Month</option>
            <option value="custom">Choose Date</option>
          </select>
          <input v-if="reportPeriod === 'custom'" v-model="reportDate" type="date" class="form-input">
        </div>

        <div class="stats-grid">
          <div class="stat-card">
            <span>TOTAL REVENUE</span>
            <h2>{{ money(reportSales) }}</h2>
          </div>
          <div class="stat-card">
            <span>ORDERS</span>
            <h2>{{ reportCount }}</h2>
          </div>
          <div class="stat-card">
            <span>AVERAGE ORDER</span>
            <h2>{{ money(reportAverage) }}</h2>
          </div>
          <div class="stat-card">
            <span>ITEMS SOLD</span>
            <h2>{{ reportOrders.reduce((s, o) => s + o.items.reduce((a, i) => a + i.qty, 0), 0) }}</h2>
          </div>
        </div>

        <div class="panel">
          <div class="panel-heading">
            <div>
              <h3>Best Selling Products</h3>
              <p>Products sold in the selected period.</p>
            </div>
          </div>

          <div class="table-scroll">
            <table>
              <thead>
                <tr><th>PRODUCT</th><th>QUANTITY SOLD</th></tr>
              </thead>
              <tbody>
                <tr v-for="item in reportItems" :key="item.name">
                  <td>{{ item.name }}</td>
                  <td>{{ item.qty }}</td>
                </tr>
                <tr v-if="!reportItems.length">
                  <td colspan="2" class="empty-state">No sales data available.</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <div class="panel">
          <div class="panel-heading">
            <div>
              <h3>Sales Transactions</h3>
              <p>Transactions included in this report.</p>
            </div>
          </div>
          <div class="table-scroll">
            <table>
              <thead>
                <tr><th>ORDER ID</th><th>DATE</th><th>CUSTOMER</th><th>PAYMENT</th><th>TOTAL</th></tr>
              </thead>
              <tbody>
                <tr v-for="o in reportOrders" :key="o.id">
                  <td>{{ o.id }}</td>
                  <td>{{ formatDate(o.date) }}</td>
                  <td>{{ o.customer }}</td>
                  <td>{{ o.payment }}</td>
                  <td>{{ money(o.total) }}</td>
                </tr>
                <tr v-if="!reportOrders.length">
                  <td colspan="5" class="empty-state">No transactions in this period.</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- SETTINGS -->
      <section v-if="page === 'settings'" class="page-content">
        <div class="section-title">
          <div>
            <h2>System Settings</h2>
            <p>Configure your coffee shop information.</p>
          </div>
        </div>

        <div class="panel settings-panel">
          <h3>Shop Information</h3>

          <div class="settings-grid">
            <label>
              Shop Name
              <input v-model="settings.shopName" class="form-input">
            </label>

            <label>
              Phone Number
              <input v-model="settings.phone" class="form-input">
            </label>

            <label>
              Shop Address
              <input v-model="settings.address" class="form-input">
            </label>

            <label>
              Currency
              <select v-model="settings.currency" class="form-input">
                <option value="USD">USD ($)</option>
                <option value="KHR">KHR (៛)</option>
              </select>
            </label>

            <label>
              Language
              <select v-model="settings.language" class="form-input">
                <option value="English">English</option>
                <option value="Khmer">Khmer</option>
              </select>
            </label>

            <label>
              Receipt Footer
              <input v-model="settings.receiptFooter" class="form-input">
            </label>
          </div>

          <button class="brown-button settings-save" @click="saveSettings">Save Settings</button>
        </div>

        <div class="panel">
          <h3>Data Management</h3>
          <p class="settings-description">Export your data to keep a backup, or restore it on this browser.</p>

          <div class="data-actions">
            <button class="outline-button" @click="backupData">Download Backup</button>
            <label class="outline-button file-label">
              Restore Backup
              <input type="file" accept=".json,application/json" @change="restoreBackup">
            </label>
            <button class="danger-button" @click="resetDemoData">Reset Demo Data</button>
          </div>
        </div>

        <div class="panel">
          <h3>System Information</h3>
          <div class="system-info">
            <p><span>Application</span><strong>MORFORK COFFEE POS</strong></p>
            <p><span>Version</span><strong>1.0.0</strong></p>
            <p><span>Technology</span><strong>Vue 3 + JavaScript</strong></p>
            <p><span>Data Storage</span><strong>Browser LocalStorage</strong></p>
          </div>
        </div>
      </section>

    </main>

    <!-- PRODUCT MODAL -->
    <div v-if="showProductModal" class="modal-overlay">
      <div class="modal-box">
        <div class="modal-heading">
          <div>
            <h2>{{ editingProduct ? 'Edit Product' : 'Add New Product' }}</h2>
            <p>Enter product information below.</p>
          </div>
          <button class="modal-close" @click="showProductModal = false">×</button>
        </div>

        <div class="modal-form">
          <label>
            Product Name (English)
            <input v-model="productForm.name" class="form-input" placeholder="Enter product name">
          </label>

          <label>
            Product Name (Khmer)
            <input v-model="productForm.kh" class="form-input" placeholder="បញ្ចូលឈ្មោះផលិតផល">
          </label>

          <label>
            Category
            <select v-model="productForm.category" class="form-input">
              <option value="Coffee">Coffee</option>
              <option value="Tea">Tea</option>
            </select>
          </label>

          <label>
            Price
            <input v-model.number="productForm.price" class="form-input" type="number" min="0.01" step="0.01">
          </label>

          <label>
            Stock Quantity
            <input v-model.number="productForm.stock" class="form-input" type="number" min="0">
          </label>

          <label>
            Product Image Path
            <input v-model="productForm.image" class="form-input" placeholder="/images/coffee/product.jpg">
          </label>
        </div>

        <div class="modal-actions">
          <button class="outline-button" @click="showProductModal = false">Cancel</button>
          <button class="brown-button" @click="saveProduct">{{ editingProduct ? 'Update Product' : 'Save Product' }}</button>
        </div>
      </div>
    </div>

    <!-- RECEIPT -->
    <div v-if="showReceipt && selectedOrder" class="modal-overlay receipt-overlay">
      <div class="receipt-box" id="receipt">
        <div class="receipt-top">
          <h2>{{ settings.shopName }}</h2>
          <p>{{ settings.address }}</p>
          <p>{{ settings.phone }}</p>
          <h3>PAYMENT RECEIPT</h3>
        </div>

        <div class="receipt-divider"></div>

        <div class="receipt-meta">
          <p><span>Order ID</span><strong>{{ selectedOrder.id }}</strong></p>
          <p><span>Customer</span><strong>{{ selectedOrder.customer }}</strong></p>
          <p><span>Date</span><strong>{{ formatDate(selectedOrder.date) }}</strong></p>
          <p><span>Payment</span><strong>{{ selectedOrder.payment }}</strong></p>
        </div>

        <div class="receipt-divider"></div>

        <div class="receipt-table">
          <div v-for="item in selectedOrder.items" :key="item.id" class="receipt-item">
            <span>{{ item.name }} × {{ item.qty }}</span>
            <strong>{{ money(item.price * item.qty) }}</strong>
          </div>
        </div>

        <div class="receipt-divider"></div>

        <div class="receipt-summary">
          <p><span>Subtotal</span><strong>{{ money(selectedOrder.subtotal) }}</strong></p>
          <p><span>Discount</span><strong>-{{ money(selectedOrder.discount) }}</strong></p>
          <p class="receipt-grand-total"><span>TOTAL</span><strong>{{ money(selectedOrder.total) }}</strong></p>
        </div>

        <div class="receipt-divider"></div>

        <div class="receipt-thanks">
          {{ settings.receiptFooter }}
          <p>Thank you for choosing MORFORK COFFEE!</p>
        </div>

        <div class="receipt-actions no-print">
          <button class="brown-button" @click="printReceipt">Print Receipt</button>
          <button class="outline-button" @click="showReceipt = false">Close</button>
        </div>
      </div>
    </div>

  </div>
</template>
