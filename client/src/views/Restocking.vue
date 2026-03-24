<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Set a budget and get smart restocking recommendations based on demand gaps.</p>
    </div>

    <div class="card budget-section">
      <label class="budget-label" for="budget-slider">
        Budget: <strong>{{ formatCurrency(budget) }}</strong>
      </label>
      <input
        id="budget-slider"
        type="range"
        :min="1000"
        :max="50000"
        :step="500"
        v-model.number="budget"
        class="budget-slider"
      />
      <div class="budget-range-labels">
        <span>{{ formatCurrency(1000) }}</span>
        <span>{{ formatCurrency(50000) }}</span>
      </div>
    </div>

    <div v-if="loading" class="loading">Loading recommendations...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <div v-if="orderPlaced" class="success-message">
        Order <strong>{{ orderPlaced.order_number }}</strong> has been placed successfully.
        Expected delivery: <strong>{{ orderPlaced.expected_delivery }}</strong>.
      </div>

      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-label">Items to Restock</div>
          <div class="stat-value">{{ itemCount }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Total Cost</div>
          <div class="stat-value">{{ formatCurrency(totalCost) }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Remaining Budget</div>
          <div class="stat-value">{{ formatCurrency(remainingBudget) }}</div>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommendations ({{ recommendations.length }})</h3>
        </div>
        <div class="table-container" v-if="recommendations.length">
          <table>
            <thead>
              <tr>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Demand Gap</th>
                <th>Unit Cost</th>
                <th>Recommended Qty</th>
                <th>Line Total</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="rec in recommendations" :key="rec.item_sku">
                <td><strong>{{ rec.item_sku }}</strong></td>
                <td>{{ rec.item_name }}</td>
                <td>{{ rec.demand_gap }}</td>
                <td>{{ formatCurrency(rec.unit_cost) }}</td>
                <td>{{ rec.recommended_qty }}</td>
                <td><strong>{{ formatCurrency(rec.line_total) }}</strong></td>
              </tr>
            </tbody>
          </table>
        </div>
        <div v-else class="empty-state">
          No recommendations available for the current budget.
        </div>
      </div>

      <div class="actions" v-if="!orderPlaced">
        <button
          class="btn-primary"
          :disabled="!recommendations.length || submitting"
          @click="placeOrder"
        >
          {{ submitting ? 'Placing Order...' : 'Place Order' }}
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const loading = ref(true)
    const error = ref(null)
    const budget = ref(10000)
    const recommendations = ref([])
    const totalCost = ref(0)
    const remainingBudget = ref(0)
    const submitting = ref(false)
    const orderPlaced = ref(null)

    let debounceTimer = null

    const itemCount = computed(() => recommendations.value.length)

    const formatCurrency = (value) => {
      return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(value)
    }

    const fetchRecommendations = async () => {
      try {
        loading.value = true
        error.value = null
        const data = await api.getRestockingRecommendations(budget.value)
        recommendations.value = data.recommendations
        totalCost.value = data.total_cost
        remainingBudget.value = data.remaining_budget
      } catch (err) {
        error.value = 'Failed to load recommendations: ' + err.message
      } finally {
        loading.value = false
      }
    }

    const debouncedFetch = () => {
      if (debounceTimer) {
        clearTimeout(debounceTimer)
      }
      debounceTimer = setTimeout(() => {
        fetchRecommendations()
      }, 300)
    }

    // Watch budget changes and debounce the API call
    watch(budget, () => {
      debouncedFetch()
    })

    const placeOrder = async () => {
      try {
        submitting.value = true
        const orderData = {
          items: recommendations.value.map(r => ({
            item_sku: r.item_sku,
            item_name: r.item_name,
            quantity: r.recommended_qty,
            unit_cost: r.unit_cost
          })),
          budget: budget.value
        }
        const response = await api.submitRestockingOrder(orderData)
        orderPlaced.value = response
      } catch (err) {
        error.value = 'Failed to place order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    onMounted(fetchRecommendations)

    return {
      loading,
      error,
      budget,
      recommendations,
      totalCost,
      remainingBudget,
      submitting,
      orderPlaced,
      itemCount,
      formatCurrency,
      placeOrder
    }
  }
}
</script>

<style scoped>
.budget-section {
  margin-bottom: 24px;
}

.budget-label {
  display: block;
  font-size: 0.95rem;
  color: #0f172a;
  margin-bottom: 12px;
}

.budget-slider {
  width: 100%;
  accent-color: #2563eb;
  cursor: pointer;
}

.budget-range-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.85rem;
  color: #64748b;
  margin-top: 4px;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
  margin-bottom: 24px;
}

.stat-card {
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  padding: 24px;
}

.stat-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
}

.stat-label {
  font-size: 0.85rem;
  color: #64748b;
  margin-bottom: 8px;
}

.empty-state {
  padding: 32px;
  text-align: center;
  color: #64748b;
  font-size: 0.95rem;
}

.actions {
  margin-top: 20px;
  display: flex;
  justify-content: flex-end;
}

.btn-primary {
  background: #2563eb;
  color: white;
  border-radius: 8px;
  padding: 12px 24px;
  border: none;
  cursor: pointer;
  font-weight: 600;
  font-size: 0.95rem;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.success-message {
  background: #d1fae5;
  color: #065f46;
  padding: 16px;
  border-radius: 8px;
  border: 1px solid #a7f3d0;
  margin-bottom: 24px;
}
</style>
