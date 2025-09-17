<template>
  <div class="container">
    <h1 class="title">公式小工具</h1>

    <div class="chips">
      <button
        v-for="f in formulas" :key="f.key"
        class="chip" :class="{ active: current === f.key }"
        @click="current = f.key"
      >
        {{ f.label }}
      </button>
    </div>

    <p class="muted">
      提醒：勞保/健保/勞退等比率與級距會調整，本工具提供計算邏輯，實際數值請依最新公告填入。
    </p>

    <div class="grid">
      <!-- 輸入 -->
      <section class="card">
        <h2 class="subtitle">輸入</h2>

        <!-- 毛利率 -->
        <div v-if="current === 'margin'" class="form">
          <label>
            <span>營業收入（Revenue）</span>
            <input type="number" step="0.01" v-model.number="margin.revenue" />
          </label>
          <label>
            <span>銷貨成本（COGS）</span>
            <input type="number" step="0.01" v-model.number="margin.cogs" />
          </label>
        </div>

        <!-- ROAS -->
        <div v-else-if="current === 'roas'" class="form">
          <label>
            <span>廣告花費（Ad Spend）</span>
            <input type="number" step="0.01" v-model.number="roas.spend" />
          </label>
          <label>
            <span>歸因營收（Revenue）</span>
            <input type="number" step="0.01" v-model.number="roas.revenue" />
          </label>
        </div>

        <!-- CPC -->
        <div v-else-if="current === 'cpc'" class="form">
          <label>
            <span>總成本（Cost）</span>
            <input type="number" step="0.01" v-model.number="cpc.cost" />
          </label>
          <label>
            <span>點擊數（Clicks）</span>
            <input type="number" step="1" v-model.number="cpc.clicks" />
          </label>
        </div>

        <!-- 勞健保 -->
        <div v-else-if="current === 'ins'" class="form">
          <label>
            <span>勞保投保薪資（基數）</span>
            <input type="number" step="1" v-model.number="ins.laborBase" />
          </label>
          <label>
            <span>健保投保薪資（基數）</span>
            <input type="number" step="1" v-model.number="ins.healthBase" />
          </label>
          <label>
            <span>勞保 員工自付比率（%）</span>
            <input type="number" step="0.001" v-model.number="ins.laborRateEmp" />
          </label>
          <label>
            <span>就保 員工比率（%）</span>
            <input type="number" step="0.001" v-model.number="ins.unempRateEmp" />
          </label>
          <label>
            <span>健保 員工自付比率（%）</span>
            <input type="number" step="0.001" v-model.number="ins.healthRateEmp" />
          </label>
          <label>
            <span>勞退自提（員工自願，%）</span>
            <input type="number" step="0.1" min="0" max="6" v-model.number="ins.pensionSelfRate" />
          </label>
        </div>

        <!-- 淨領金額 -->
        <div v-else-if="current === 'net'" class="form">
          <label>
            <span>本月薪資（Gross）</span>
            <input type="number" step="1" v-model.number="net.gross" />
          </label>
          <label>
            <span>套用上方「勞健保」設定？</span>
            <select v-model="net.applyIns">
              <option :value="true">是</option>
              <option :value="false">否</option>
            </select>
          </label>
          <label>
            <span>自訂固定扣款 1</span>
            <input type="number" step="1" v-model.number="net.customDeduct1" />
          </label>
          <label>
            <span>自訂固定扣款 2</span>
            <input type="number" step="1" v-model.number="net.customDeduct2" />
          </label>
        </div>
      </section>

      <!-- 結果 -->
      <section class="card">
        <h2 class="subtitle">結果</h2>

        <div v-if="current === 'margin'" class="result">
          <p>毛利（Gross Profit）＝ <b>{{ fmt(marginProfit) }}</b></p>
          <p>毛利率（Gross Margin）＝ <b>{{ pct(marginRate) }}</b></p>
          <small class="muted">毛利 = 營收 − 成本；毛利率 = 毛利 / 營收</small>
        </div>

        <div v-else-if="current === 'roas'" class="result">
          <p>ROAS（回報倍數）＝ <b>{{ roasValue > 0 ? roasValue.toFixed(2) + 'x' : '-' }}</b></p>
          <small class="muted">ROAS = Revenue / Ad Spend</small>
        </div>

        <div v-else-if="current === 'cpc'" class="result">
          <p>CPC（每次點擊成本）＝ <b>{{ cpcValue > 0 ? fmt(cpcValue) : '-' }}</b></p>
          <small class="muted">CPC = Cost / Clicks</small>
        </div>

        <div v-else-if="current === 'ins'" class="result">
          <p>勞保（員工）＝ <b>{{ fmt(laborEmp) }}</b></p>
          <p>就保（員工）＝ <b>{{ fmt(unempEmp) }}</b></p>
          <p>健保（員工）＝ <b>{{ fmt(healthEmp) }}</b></p>
          <p>勞退自提（員工）＝ <b>{{ fmt(pensionSelf) }}</b></p>
          <hr />
          <p>員工合計（不含補充保費）＝ <b>{{ fmt(insTotalEmp) }}</b></p>
        </div>

        <div v-else-if="current === 'net'" class="result">
          <p>本月薪資（Gross）＝ <b>{{ fmt(net.gross) }}</b></p>
          <template v-if="net.applyIns">
            <p>勞保（員工）＝ <b>{{ fmt(laborEmp) }}</b></p>
            <p>就保（員工）＝ <b>{{ fmt(unempEmp) }}</b></p>
            <p>健保（員工）＝ <b>{{ fmt(healthEmp) }}</b></p>
            <p>勞退自提（員工）＝ <b>{{ fmt(pensionSelf) }}</b></p>
          </template>
          <p>自訂扣款 1＝ <b>{{ fmt(net.customDeduct1) }}</b></p>
          <p>自訂扣款 2＝ <b>{{ fmt(net.customDeduct2) }}</b></p>
          <hr />
          <p>淨領（Net）＝ <b>{{ fmt(netValue) }}</b></p>
          <small class="muted">淨領 = Gross −（員工負擔之勞/就/健保與自提勞退）− 自訂扣款。</small>
        </div>
      </section>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, computed } from 'vue'

const formulas = [
  { key: 'margin', label: '毛利率' },
  { key: 'roas',   label: 'ROAS' },
  { key: 'cpc',    label: 'CPC' },
  { key: 'ins',    label: '勞健保' },
  { key: 'net',    label: '淨領金額' },
]
const current = ref<'margin' | 'roas' | 'cpc' | 'ins' | 'net'>('margin')

// 毛利率
const margin = reactive({ revenue: 100000, cogs: 65000 })
const marginProfit = computed(() => Math.max(0, (margin.revenue || 0) - (margin.cogs || 0)))
const marginRate = computed(() => (margin.revenue > 0 ? marginProfit.value / margin.revenue : 0))

// ROAS
const roas = reactive({ spend: 10000, revenue: 35000 })
const roasValue = computed(() => (roas.spend > 0 ? roas.revenue / roas.spend : 0))

// CPC
const cpc = reactive({ cost: 5000, clicks: 1234 })
const cpcValue = computed(() => (cpc.clicks > 0 ? cpc.cost / cpc.clicks : 0))

// 勞健保
const ins = reactive({
  laborBase: 30000,
  healthBase: 30000,
  laborRateEmp: 2.4,
  unempRateEmp: 0.2,
  healthRateEmp: 1.5,
  pensionSelfRate: 3,
})
const laborEmp    = computed(() => round2((ins.laborBase  || 0) * pct(ins.laborRateEmp)))
const unempEmp    = computed(() => round2((ins.laborBase  || 0) * pct(ins.unempRateEmp)))
const healthEmp   = computed(() => round2((ins.healthBase || 0) * pct(ins.healthRateEmp)))
const pensionSelf = computed(() => round2((ins.laborBase  || 0) * pct(ins.pensionSelfRate)))
const insTotalEmp = computed(() => round2(laborEmp.value + unempEmp.value + healthEmp.value + pensionSelf.value))

// 淨領
const net = reactive({
  gross: 50000,
  applyIns: true,
  customDeduct1: 0,
  customDeduct2: 0,
})
const netValue = computed(() => {
  const base = Number(net.gross) || 0
  const insPart = net.applyIns ? insTotalEmp.value : 0
  const custom = (Number(net.customDeduct1) || 0) + (Number(net.customDeduct2) || 0)
  return round2(base - insPart - custom)
})

// helpers
function pct(p: number) { return (Number(p) || 0) / 100 }
function round2(n: number){ return Math.round((Number(n)||0) * 100) / 100 }
function fmt(n: number){
  const v = Number(n)||0
  return v.toLocaleString('zh-Hant-TW', { minimumFractionDigits: 2, maximumFractionDigits: 2 })
}
</script>

<style scoped>
:root { --gap: 12px; --radius: 14px; }
.container { max-width: 980px; margin: 28px auto; padding: 0 16px; font-family: ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Noto Sans TC", Arial; }
.title { font-size: 22px; font-weight: 800; margin: 0 0 14px; }
.subtitle { font-size: 16px; font-weight: 700; margin: 0 0 12px; }

.chips { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 8px; }
.chip { padding: 8px 12px; border-radius: 999px; border: 1px solid #d1d5db; background: #fff; cursor: pointer; }
.chip.active { background: #111827; color: #fff; border-color: #111827; }

.grid { display: grid; grid-template-columns: 1fr 1fr; gap: var(--gap); }
@media (max-width: 720px) { .grid { grid-template-columns: 1fr; } }

.card { background: #fff; border: 1px solid #e5e7eb; border-radius: var(--radius); padding: 16px; box-shadow: 0 1px 2px rgba(0,0,0,.04); }
.form { display: grid; gap: 10px; }
label { display: grid; gap: 6px; font-size: 12px; color: #374151; }
input, select {
  padding: 10px 12px; border: 1px solid #d1d5db; border-radius: 10px; font-size: 14px; outline: none;
}
input:focus, select:focus { border-color: #6366f1; box-shadow: 0 0 0 3px rgba(99,102,241,.15); }
.result { background: #f9fafb; border: 1px dashed #d1d5db; border-radius: 12px; padding: 12px; }
hr { border: none; border-top: 1px dashed #e5e7eb; margin: 10px 0; }
.muted { color: #6b7280; font-size: 12px; }
</style>
