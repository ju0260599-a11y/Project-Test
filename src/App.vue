<script setup lang="ts">
import { ref } from 'vue'

type IconName =
  | 'grid'
  | 'box'
  | 'tag'
  | 'report'
  | 'database'
  | 'wallet'
  | 'settings'
  | 'search'
  | 'bell'
  | 'chevron'
  | 'plus'
  | 'dots'

const activeSection = ref('Dashboard')

const navigation: { label: string; icon: IconName }[] = [
  { label: 'Dashboard', icon: 'grid' },
  { label: 'Products', icon: 'box' },
  { label: 'Categories', icon: 'tag' },
  { label: 'Reports', icon: 'report' },
  { label: 'Other data', icon: 'database' },
  { label: 'Finance', icon: 'wallet' },
]

const stats = [
  { label: 'Total Revenue', value: '$84,240', change: '+12.5%', icon: 'wallet', tone: 'purple' },
  { label: 'Total Orders', value: '2,420', change: '+8.2%', icon: 'box', tone: 'blue' },
  { label: 'Active Products', value: '1,205', change: '+4.8%', icon: 'tag', tone: 'orange' },
  { label: 'New Customers', value: '410', change: '+10.1%', icon: 'grid', tone: 'green' },
]

const orders = [
  { id: '#ORD-5721', customer: 'Olivia Martin', product: 'Wireless Headphones', date: 'Nov 20, 2026', amount: '$245.00', status: 'Completed' },
  { id: '#ORD-5720', customer: 'Noah Williams', product: 'Smart Watch X1', date: 'Nov 20, 2026', amount: '$189.50', status: 'Processing' },
  { id: '#ORD-5719', customer: 'Emma Thompson', product: 'USB-C Hub', date: 'Nov 19, 2026', amount: '$78.20', status: 'Completed' },
  { id: '#ORD-5718', customer: 'James Anderson', product: 'Mechanical Keyboard', date: 'Nov 19, 2026', amount: '$132.00', status: 'Pending' },
  { id: '#ORD-5717', customer: 'Sophia Davis', product: 'Portable Speaker', date: 'Nov 18, 2026', amount: '$96.40', status: 'Completed' },
]

const barData = [38, 54, 43, 68, 56, 72, 61, 84, 70, 91, 78, 96]
const barLabels = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']

function selectSection(label: string) {
  activeSection.value = label
}
</script>

<template>
  <div class="app-shell">
    <aside class="sidebar">
      <button class="brand" aria-label="Go to dashboard" @click="selectSection('Dashboard')">
        <span class="brand-mark">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M5 5.5A2.5 2.5 0 0 1 7.5 3h9A2.5 2.5 0 0 1 19 5.5v13a2.5 2.5 0 0 1-2.5 2.5h-9A2.5 2.5 0 0 1 5 18.5v-13Z" />
            <path d="M8.5 7.5h7M8.5 11.5h7M8.5 15.5h4" />
          </svg>
        </span>
        <span>Vertex</span>
      </button>

      <nav class="navigation" aria-label="Main navigation">
        <button
          v-for="item in navigation"
          :key="item.label"
          class="nav-item"
          :class="{ active: activeSection === item.label }"
          @click="selectSection(item.label)"
        >
          <svg v-if="item.icon === 'grid'" viewBox="0 0 24 24" aria-hidden="true">
            <rect x="3" y="3" width="7" height="7" rx="2" /><rect x="14" y="3" width="7" height="7" rx="2" />
            <rect x="3" y="14" width="7" height="7" rx="2" /><rect x="14" y="14" width="7" height="7" rx="2" />
          </svg>
          <svg v-else-if="item.icon === 'box'" viewBox="0 0 24 24" aria-hidden="true">
            <path d="m4 7 8-4 8 4-8 4-8-4Z" /><path d="m4 7 8 4 8-4v10l-8 4-8-4V7Z" /><path d="M12 11v10" />
          </svg>
          <svg v-else-if="item.icon === 'tag'" viewBox="0 0 24 24" aria-hidden="true">
            <path d="M20 13 11 22l-9-9V4h9l9 9Z" /><circle cx="7" cy="7" r="1.5" />
          </svg>
          <svg v-else-if="item.icon === 'report'" viewBox="0 0 24 24" aria-hidden="true">
            <path d="M4 20V10M10 20V4M16 20v-7M22 20H2" />
          </svg>
          <svg v-else-if="item.icon === 'database'" viewBox="0 0 24 24" aria-hidden="true">
            <ellipse cx="12" cy="5" rx="8" ry="3" /><path d="M4 5v7c0 1.7 3.6 3 8 3s8-1.3 8-3V5M4 12v7c0 1.7 3.6 3 8 3s8-1.3 8-3v-7" />
          </svg>
          <svg v-else viewBox="0 0 24 24" aria-hidden="true">
            <rect x="2" y="5" width="20" height="14" rx="3" /><path d="M16 10h6v4h-6a2 2 0 1 1 0-4Z" />
          </svg>
          <span>{{ item.label }}</span>
        </button>
      </nav>

      <button class="nav-item settings" @click="selectSection('Settings')">
        <svg viewBox="0 0 24 24" aria-hidden="true">
          <circle cx="12" cy="12" r="3" /><path d="M19.4 15a1.7 1.7 0 0 0 .3 1.9l.1.1-1.8 1.8-.1-.1a1.7 1.7 0 0 0-1.9-.3 1.7 1.7 0 0 0-1 1.6v.2h-2.6V20a1.7 1.7 0 0 0-1-1.6 1.7 1.7 0 0 0-1.9.3l-.1.1L7.6 17l.1-.1A1.7 1.7 0 0 0 8 15a1.7 1.7 0 0 0-1.6-1H6v-2.6h.4A1.7 1.7 0 0 0 8 10a1.7 1.7 0 0 0-.3-1.9l-.1-.1 1.8-1.8.1.1a1.7 1.7 0 0 0 1.9.3 1.7 1.7 0 0 0 1-1.6v-.2h2.6V5a1.7 1.7 0 0 0 1 1.6 1.7 1.7 0 0 0 1.9-.3l.1-.1L19.8 8l-.1.1a1.7 1.7 0 0 0-.3 1.9 1.7 1.7 0 0 0 1.6 1h.2v2.6H21a1.7 1.7 0 0 0-1.6 1.4Z" />
        </svg>
        <span>Settings</span>
      </button>
    </aside>

    <main class="main-content">
      <header class="topbar">
        <div>
          <p class="eyebrow">Workspace</p>
          <h1>{{ activeSection }}</h1>
        </div>
        <div class="topbar-actions">
          <label class="search-box">
            <svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="11" cy="11" r="6" /><path d="m16 16 5 5" /></svg>
            <input type="search" placeholder="Search anything" aria-label="Search" />
          </label>
          <button class="icon-button" aria-label="Notifications">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M18 8a6 6 0 0 0-12 0c0 7-3 7-3 9h18c0-2-3-2-3-9ZM10 21h4" /></svg>
            <span class="notification-dot"></span>
          </button>
          <button class="profile-button" aria-label="Open profile">
            <span class="avatar">AM</span>
            <span class="profile-copy"><strong>Alex Morgan</strong><small>Administrator</small></span>
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="m7 9 5 5 5-5" /></svg>
          </button>
        </div>
      </header>

      <template v-if="activeSection === 'Dashboard'">
        <section class="welcome-row">
          <div>
            <h2>Good morning, Alex!</h2>
            <p>Here’s what’s happening with your store today.</p>
          </div>
          <button class="primary-button">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 5v14M5 12h14" /></svg>
            Add new
          </button>
        </section>

        <section class="stats-grid" aria-label="Business statistics">
          <article v-for="stat in stats" :key="stat.label" class="stat-card">
            <div class="stat-top">
              <span class="stat-icon" :class="stat.tone">
                <svg v-if="stat.icon === 'wallet'" viewBox="0 0 24 24" aria-hidden="true"><rect x="2" y="5" width="20" height="14" rx="3" /><path d="M16 10h6v4h-6a2 2 0 1 1 0-4Z" /></svg>
                <svg v-else-if="stat.icon === 'box'" viewBox="0 0 24 24" aria-hidden="true"><path d="m4 7 8-4 8 4-8 4-8-4ZM4 7v10l8 4 8-4V7M12 11v10" /></svg>
                <svg v-else-if="stat.icon === 'tag'" viewBox="0 0 24 24" aria-hidden="true"><path d="M20 13 11 22l-9-9V4h9l9 9Z" /><circle cx="7" cy="7" r="1.5" /></svg>
                <svg v-else viewBox="0 0 24 24" aria-hidden="true"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2M9 11a4 4 0 1 0 0-8 4 4 0 0 0 0 8ZM22 21v-2a4 4 0 0 0-3-3.87M16 3.13a4 4 0 0 1 0 7.75" /></svg>
              </span>
              <button class="dots-button" aria-label="More options">
                <svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="5" cy="12" r="1" /><circle cx="12" cy="12" r="1" /><circle cx="19" cy="12" r="1" /></svg>
              </button>
            </div>
            <p>{{ stat.label }}</p>
            <div class="stat-bottom"><strong>{{ stat.value }}</strong><span>{{ stat.change }}</span></div>
          </article>
        </section>

        <section class="analytics-grid">
          <article class="card revenue-card">
            <div class="card-header">
              <div><h3>Revenue Overview</h3><p>Monthly revenue performance</p></div>
              <button class="period-button">This year <svg viewBox="0 0 24 24" aria-hidden="true"><path d="m7 9 5 5 5-5" /></svg></button>
            </div>
            <div class="chart-summary">
              <strong>$84,240</strong><span><b>+12.5%</b> vs last year</span>
            </div>
            <div class="bar-chart" aria-label="Monthly revenue chart">
              <div v-for="(value, index) in barData" :key="barLabels[index]" class="bar-column">
                <div class="bar-track"><div class="bar-fill" :style="{ height: value + '%' }"></div></div>
                <span>{{ barLabels[index] }}</span>
              </div>
            </div>
          </article>

          <article class="card category-card">
            <div class="card-header">
              <div><h3>Sales by Category</h3><p>Revenue distribution</p></div>
              <button class="dots-button" aria-label="More options">
                <svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="5" cy="12" r="1" /><circle cx="12" cy="12" r="1" /><circle cx="19" cy="12" r="1" /></svg>
              </button>
            </div>
            <div class="donut-wrap">
              <div class="donut"><div><strong>$84.2K</strong><span>Total sales</span></div></div>
            </div>
            <div class="category-list">
              <div><span><i class="purple-dot"></i>Electronics</span><strong>42%</strong></div>
              <div><span><i class="blue-dot"></i>Fashion</span><strong>28%</strong></div>
              <div><span><i class="orange-dot"></i>Home &amp; Living</span><strong>18%</strong></div>
              <div><span><i class="green-dot"></i>Other</span><strong>12%</strong></div>
            </div>
          </article>
        </section>

        <section class="card orders-card">
          <div class="card-header">
            <div><h3>Recent Orders</h3><p>Latest customer purchases</p></div>
            <button class="view-button">View all <svg viewBox="0 0 24 24" aria-hidden="true"><path d="m9 18 6-6-6-6" /></svg></button>
          </div>
          <div class="table-wrap">
            <table>
              <thead><tr><th>Order ID</th><th>Customer</th><th>Product</th><th>Date</th><th>Amount</th><th>Status</th><th></th></tr></thead>
              <tbody>
                <tr v-for="order in orders" :key="order.id">
                  <td><strong>{{ order.id }}</strong></td>
                  <td>{{ order.customer }}</td>
                  <td>{{ order.product }}</td>
                  <td>{{ order.date }}</td>
                  <td><strong>{{ order.amount }}</strong></td>
                  <td><span class="status" :class="order.status.toLowerCase()">{{ order.status }}</span></td>
                  <td><button class="dots-button" aria-label="Order options"><svg viewBox="0 0 24 24"><circle cx="5" cy="12" r="1" /><circle cx="12" cy="12" r="1" /><circle cx="19" cy="12" r="1" /></svg></button></td>
                </tr>
              </tbody>
            </table>
          </div>
        </section>
      </template>

      <template v-else>
        <section class="placeholder-page">
          <div class="placeholder-icon">
            <svg v-if="activeSection === 'Products'" viewBox="0 0 24 24"><path d="m4 7 8-4 8 4-8 4-8-4ZM4 7v10l8 4 8-4V7M12 11v10" /></svg>
            <svg v-else-if="activeSection === 'Categories'" viewBox="0 0 24 24"><path d="M20 13 11 22l-9-9V4h9l9 9Z" /><circle cx="7" cy="7" r="1.5" /></svg>
            <svg v-else-if="activeSection === 'Finance'" viewBox="0 0 24 24"><rect x="2" y="5" width="20" height="14" rx="3" /><path d="M16 10h6v4h-6a2 2 0 1 1 0-4Z" /></svg>
            <svg v-else viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="3" /><path d="M8 8h8M8 12h8M8 16h5" /></svg>
          </div>
          <h2>{{ activeSection }}</h2>
          <p>This section is ready for you to build next.</p>
          <button class="primary-button" @click="selectSection('Dashboard')">Back to dashboard</button>
        </section>
      </template>
    </main>
  </div>
</template>
