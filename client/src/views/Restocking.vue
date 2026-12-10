<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="successOrder" class="success-banner" role="status">
      <span>{{ t('restocking.success', { number: successOrder.order_number, date: formatDate(successOrder.expected_delivery) }) }}</span>
      <router-link to="/orders" class="success-link">{{ t('restocking.viewOrders') }}</router-link>
    </div>

    <div class="card">
      <div class="card-header">
        <h3 class="card-title">{{ t('restocking.budget') }}</h3>
        <span class="budget-value">{{ formatMoney(budget) }}</span>
      </div>
      <input
        v-model.number="budget"
        type="range"
        min="0"
        max="500000"
        step="5000"
        class="budget-slider"
        :aria-label="t('restocking.budget')"
      />
      <div class="slider-scale">
        <span>{{ formatMoney(0) }}</span>
        <span>{{ formatMoney(500000) }}</span>
      </div>
      <p class="hint">{{ t('restocking.budgetHint') }}</p>
    </div>

    <div class="card">
      <div class="card-header">
        <h3 class="card-title">{{ t('restocking.recommendations') }}</h3>
        <button class="btn-primary" :disabled="items.length === 0 || loading" @click="showConfirm = true">
          {{ t('restocking.placeOrder') }}
        </button>
      </div>

      <div v-if="loading && !hasLoaded" class="loading">{{ t('common.loading') }}</div>
      <div v-else-if="error" class="error">{{ error }}</div>
      <template v-else>
        <p v-if="items.length === 0" class="empty-state">{{ t('restocking.empty') }}</p>
        <div v-else :class="['table-container', { stale: loading }]">
          <table>
            <thead>
              <tr>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.name') }}</th>
                <th>{{ t('restocking.table.trend') }}</th>
                <th class="num">{{ t('restocking.table.growth') }}</th>
                <th class="num">{{ t('restocking.table.quantity') }}</th>
                <th class="num">{{ t('restocking.table.unitCost') }}</th>
                <th class="num">{{ t('restocking.table.lineCost') }}</th>
                <th class="num">{{ t('restocking.table.leadTime') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in items" :key="item.item_sku">
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td>
                  <span :class="['badge', trendClass(item.trend)]">{{ trendLabel(item.trend) }}</span>
                </td>
                <td class="num">{{ formatGrowth(item.growth_pct) }}</td>
                <td class="num">{{ item.quantity.toLocaleString() }}</td>
                <td class="num">{{ formatMoney(item.unit_cost, 2) }}</td>
                <td class="num">{{ formatMoney(item.total_cost) }}</td>
                <td class="num">{{ t('restocking.days', { count: item.lead_time_days }) }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="summary-grid">
          <div class="summary-item">
            <span class="summary-label">{{ t('restocking.summary.totalCost') }}</span>
            <span class="summary-value">{{ formatMoney(totalCost) }}</span>
          </div>
          <div class="summary-item">
            <span class="summary-label">{{ t('restocking.summary.remainingBudget') }}</span>
            <span class="summary-value">{{ formatMoney(remainingBudget) }}</span>
          </div>
          <div class="summary-item">
            <span class="summary-label">{{ t('restocking.summary.leadTime') }}</span>
            <span class="summary-value">{{ t('restocking.days', { count: leadTime }) }}</span>
          </div>
        </div>
      </template>
    </div>

    <!-- Confirmation step before the order is sent -->
    <div v-if="showConfirm" class="modal-overlay" @click.self="closeConfirm">
      <div class="modal" role="dialog" aria-modal="true" :aria-label="t('restocking.confirmTitle')">
        <div class="modal-header">
          <h3 class="card-title">{{ t('restocking.confirmTitle') }}</h3>
        </div>
        <p class="hint">{{ t('restocking.confirmDescription') }}</p>
        <div class="modal-list">
          <div v-for="item in items" :key="item.item_sku" class="modal-row">
            <span>{{ item.item_name }} ({{ item.item_sku }})</span>
            <span class="modal-row-meta">{{ item.quantity.toLocaleString() }} x {{ formatMoney(item.unit_cost, 2) }} = {{ formatMoney(item.total_cost) }}</span>
          </div>
        </div>
        <div class="summary-grid">
          <div class="summary-item">
            <span class="summary-label">{{ t('restocking.summary.totalCost') }}</span>
            <span class="summary-value">{{ formatMoney(totalCost) }}</span>
          </div>
          <div class="summary-item">
            <span class="summary-label">{{ t('restocking.summary.leadTime') }}</span>
            <span class="summary-value">{{ t('restocking.days', { count: leadTime }) }}</span>
          </div>
        </div>
        <div v-if="submitError" class="error">{{ submitError }}</div>
        <div class="modal-actions">
          <button class="btn-secondary" :disabled="submitting" @click="closeConfirm">{{ t('common.cancel') }}</button>
          <button class="btn-primary" :disabled="submitting" @click="submitOrder">
            {{ submitting ? t('restocking.submitting') : t('restocking.confirm') }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onBeforeUnmount } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'
import { formatCurrencyWithDecimals } from '../utils/currency'

const { t, currentCurrency, currentLocale } = useI18n()

const budget = ref(50000)
const items = ref([])
const totalCost = ref(0)
const remainingBudget = ref(0)
const leadTime = ref(0)
const loading = ref(false)
const hasLoaded = ref(false)
const error = ref(null)

const showConfirm = ref(false)
const submitting = ref(false)
const submitError = ref(null)
const successOrder = ref(null)

// Budget amounts are USD from the API; convert for display via the currency util
const formatMoney = (amount, decimals = 0) =>
  formatCurrencyWithDecimals(amount, currentCurrency.value, decimals)

const formatGrowth = (pct) => {
  const n = Number(pct)
  if (isNaN(n)) return '-'
  return `${n > 0 ? '+' : ''}${n.toFixed(1)}%`
}

const trendLabel = (trend) => {
  const key = `trends.${trend}`
  const label = t(key)
  // t() returns the key when missing; fall back to the raw value
  return label === key ? trend : label
}

const trendClass = (trend) =>
  ['increasing', 'decreasing', 'stable'].includes(trend) ? trend : 'stable'

const formatDate = (value) => {
  const d = new Date(value)
  if (isNaN(d.getTime())) return value
  return d.toLocaleDateString(currentLocale.value === 'ja' ? 'ja-JP' : 'en-US', {
    year: 'numeric', month: 'short', day: 'numeric'
  })
}

// Guards against out-of-order responses while the slider is dragged
let requestId = 0

const loadRecommendations = async () => {
  const myId = ++requestId
  loading.value = true
  error.value = null
  try {
    const data = await api.getRestockRecommendations(budget.value)
    if (myId !== requestId) return
    items.value = data.items || []
    totalCost.value = data.total_cost ?? 0
    remainingBudget.value = data.remaining_budget ?? 0
    leadTime.value = data.lead_time_days ?? 0
  } catch (err) {
    if (myId !== requestId) return
    error.value = t('restocking.loadError')
    items.value = []
    console.error(err)
  } finally {
    if (myId === requestId) {
      loading.value = false
      hasLoaded.value = true
    }
  }
}

// Debounce slider changes (~300ms)
let debounceTimer = null
watch(budget, () => {
  clearTimeout(debounceTimer)
  debounceTimer = setTimeout(loadRecommendations, 300)
})

const closeConfirm = () => {
  if (submitting.value) return
  showConfirm.value = false
  submitError.value = null
}

const submitOrder = async () => {
  submitting.value = true
  submitError.value = null
  try {
    const order = await api.createRestockOrder({
      budget: budget.value,
      items: items.value.map(i => ({ item_sku: i.item_sku, quantity: i.quantity }))
    })
    successOrder.value = order
    showConfirm.value = false
  } catch (err) {
    submitError.value = t('restocking.submitError')
    console.error(err)
  } finally {
    submitting.value = false
  }
}

onMounted(loadRecommendations)
onBeforeUnmount(() => clearTimeout(debounceTimer))
</script>

<style scoped>
.budget-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
}

.budget-slider {
  width: 100%;
  accent-color: #0f172a;
}

.slider-scale {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #64748b;
}

.hint {
  margin-top: 0.5rem;
  font-size: 0.813rem;
  color: #64748b;
}

.empty-state {
  color: #64748b;
  font-size: 0.875rem;
  padding: 0.5rem 0;
}

.num {
  text-align: right;
}

.stale {
  opacity: 0.6;
}

.summary-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: 1rem;
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #e2e8f0;
}

.summary-item {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.summary-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.summary-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
}

.btn-primary,
.btn-secondary {
  padding: 0.5rem 1rem;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  border: 1px solid #0f172a;
}

.btn-primary {
  background: #0f172a;
  color: white;
}

.btn-secondary {
  background: white;
  color: #0f172a;
  border-color: #e2e8f0;
}

.btn-primary:disabled,
.btn-secondary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.success-banner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding: 0.75rem 1rem;
  margin-bottom: 1.25rem;
  background: #f0fdf4;
  border: 1px solid #bbf7d0;
  border-radius: 8px;
  color: #166534;
  font-size: 0.875rem;
}

.success-link {
  color: #166534;
  font-weight: 600;
  text-decoration: underline;
}

.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal {
  background: white;
  border-radius: 10px;
  border: 1px solid #e2e8f0;
  padding: 1.5rem;
  width: 90%;
  max-width: 640px;
  max-height: 85vh;
  overflow-y: auto;
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
}

.modal-header {
  margin-bottom: 0.5rem;
}

.modal-list {
  margin-top: 0.75rem;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
}

.modal-row {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  padding: 0.5rem 0.75rem;
  font-size: 0.875rem;
  color: #334155;
  border-bottom: 1px solid #f1f5f9;
}

.modal-row:last-child {
  border-bottom: none;
}

.modal-row-meta {
  color: #64748b;
  white-space: nowrap;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 0.75rem;
  margin-top: 1rem;
}
</style>
