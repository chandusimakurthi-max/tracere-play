# tracere-play
​A time-travel debugger and interactive sandbox for AI agents — record execution traces, fork at any step with fault injection or prompt edits, and inspect side-by-side diffs with schema &amp; cost gates.
MIT License

Copyright (c) 2026 Simakurthi Chandu

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TraceReplay — Time-Travel Debugger & Sandbox for AI Agents</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            mono: ['JetBrains Mono', 'ui-monospace', 'SFMono-Regular', 'monospace'],
          },
          colors: {
            surface: {
              950: '#070b14',
              900: '#0c1220',
              850: '#111827',
              800: '#162032',
              700: '#1e293b',
            }
          }
        }
      }
    };
  </script>
  <style>
    html, body {
      background-color: #070b14;
      color: #e2e8f0;
      font-family: 'Inter', system-ui, sans-serif;
    }
    .font-mono { font-family: 'JetBrains Mono', ui-monospace, monospace; }
    /* Custom subtle scrollbars */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #0c1220; }
    ::-webkit-scrollbar-thumb { background: #334155; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #475569; }
    .diff-line-add { background: rgba(16, 185, 129, 0.14); border-left: 3px solid #10b981; }
    .diff-line-del { background: rgba(244, 63, 94, 0.14); border-left: 3px solid #f43f5e; }
    .diff-line-mod { background: rgba(245, 158, 11, 0.14); border-left: 3px solid #f59e0b; }
    .glass-card {
      background: rgba(17, 24, 39, 0.9);
      border: 1px solid rgba(51, 65, 85, 0.65);
    }
    @keyframes pulse-ring {
      0% { box-shadow: 0 0 0 0 rgba(99, 102, 241, 0.45); }
      70% { box-shadow: 0 0 0 8px rgba(99, 102, 241, 0); }
      100% { box-shadow: 0 0 0 0 rgba(99, 102, 241, 0); }
    }
    .fork-active-ring { animation: pulse-ring 1.8s infinite; }
    .tab-btn.active {
      background: #4f46e5;
      color: #ffffff;
      border-color: #6366f1;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Top Navigation Header -->
  <header class="sticky top-0 z-40 bg-surface-900/95 backdrop-blur border-b border-slate-800">
    <div class="max-w-7xl mx-auto px-3 sm:px-5 h-14 flex items-center justify-between gap-2">
      <div class="flex items-center gap-2.5 min-w-0">
        <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-indigo-500 to-violet-600 flex items-center justify-center shrink-0 shadow-lg shadow-indigo-950/50">
          <i data-lucide="git-fork" class="w-4 h-4 text-white"></i>
        </div>
        <div class="min-w-0">
          <div class="flex items-center gap-2">
            <h1 class="text-sm sm:text-base font-semibold tracking-tight text-white truncate">TraceReplay</h1>
            <span class="hidden sm:inline-flex items-center px-1.5 py-0.5 rounded text-[10px] font-medium bg-indigo-500/15 text-indigo-300 border border-indigo-500/30">Time-Travel Sandbox</span>
          </div>
          <p class="hidden md:block text-[11px] text-slate-400 truncate">Record • Fork at any step • Side-by-Side Diff</p>
        </div>
      </div>

      <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
        <select id="scenarioSelect" aria-label="Select trace scenario"
          class="bg-surface-850 border border-slate-700 text-xs sm:text-sm text-slate-200 rounded-lg px-2 py-1.5 focus:outline-none focus:ring-2 focus:ring-indigo-500 max-w-[140px] sm:max-w-[210px] truncate">
          <option value="refund">Refund Agent (5 steps)</option>
          <option value="rag_policy">RAG Policy QA (5 steps)</option>
          <option value="rebooking">Flight Rebooking (5 steps)</option>
        </select>

        <input id="importTraceInput" type="file" accept=".json,application/json" class="hidden" />
        <button id="importBtn" type="button" title="Import trace.json"
          class="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-surface-850 hover:bg-slate-800 border border-slate-700 text-xs font-medium text-slate-200 transition">
          <i data-lucide="upload" class="w-3.5 h-3.5"></i>
          <span class="hidden sm:inline">Import</span>
        </button>
        <button id="exportBtn" type="button" title="Download trace.json"
          class="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-indigo-600 hover:bg-indigo-500 border border-indigo-500 text-xs font-medium text-white transition shadow-sm">
          <i data-lucide="download" class="w-3.5 h-3.5"></i>
          <span class="hidden sm:inline">trace.json</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-3 sm:px-5 py-4 space-y-4">

    <!-- KPI Metrics Bar -->
    <section id="kpiStrip" class="grid grid-cols-2 lg:grid-cols-5 gap-2.5">
      <!-- Populated dynamically -->
    </section>

    <!-- Primary Navigation Tabs + Quick Actions -->
    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2.5">
      <div class="inline-flex bg-surface-900 p-1 rounded-xl border border-slate-800 self-start">
        <button data-tab="timeline" class="tab-btn active px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium border border-transparent text-slate-300 hover:text-white transition inline-flex items-center gap-1.5">
          <i data-lucide="clock" class="w-3.5 h-3.5"></i>
          Timeline &amp; Fork
        </button>
        <button data-tab="diff" class="tab-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium border border-transparent text-slate-300 hover:text-white transition inline-flex items-center gap-1.5">
          <i data-lucide="columns-2" class="w-3.5 h-3.5"></i>
          Side-by-Side Diff
          <span id="diffBadge" class="hidden ml-0.5 px-1.5 py-0.2 rounded-full text-[10px] bg-amber-500/20 text-amber-300 border border-amber-500/40">1</span>
        </button>
        <button data-tab="json" class="tab-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium border border-transparent text-slate-300 hover:text-white transition inline-flex items-center gap-1.5">
          <i data-lucide="braces" class="w-3.5 h-3.5"></i>
          trace.json
        </button>
      </div>

      <div class="flex items-center gap-2 flex-wrap">
        <button id="simulateRecordBtn" type="button"
          class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-surface-850 hover:bg-slate-800 border border-slate-700 text-xs font-medium text-emerald-300 transition">
          <i data-lucide="circle-dot" class="w-3.5 h-3.5"></i>
          Record Live Run
        </button>
        <button id="resetForkBtn" type="button"
          class="hidden inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-surface-850 hover:bg-slate-800 border border-slate-700 text-xs font-medium text-slate-300 transition">
          <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
          Reset Fork
        </button>
      </div>
    </div>

    <!-- TAB 1: TIMELINE & FORK -->
    <section id="tab-timeline" class="grid grid-cols-1 lg:grid-cols-12 gap-4">
      <!-- Left Column: Step Execution Timeline -->
      <div class="lg:col-span-5 space-y-3">
        <div class="glass-card rounded-xl p-3.5">
          <div class="flex items-center justify-between mb-3">
            <div>
              <h2 class="text-sm font-semibold text-white flex items-center gap-2">
                <i data-lucide="layers" class="w-4 h-4 text-indigo-400"></i>
                Execution Trace
              </h2>
              <p id="traceMetaSubtitle" class="text-[11px] text-slate-400 mt-0.5 font-mono truncate"></p>
            </div>
            <span id="runStatusPill" class="px-2 py-0.5 rounded-full text-[11px] font-medium bg-emerald-500/15 text-emerald-300 border border-emerald-500/30">
              Recorded
            </span>
          </div>

          <div id="timelineList" class="space-y-2">
            <!-- Step cards rendered here -->
          </div>
        </div>
      </div>

      <!-- Right Column: Step Inspector & Time-Travel Fork Sandbox -->
      <div class="lg:col-span-7 space-y-3">
        <div id="inspectorCard" class="glass-card rounded-xl p-4 space-y-4">
          <!-- Populated dynamically -->
        </div>
      </div>
    </section>

    <!-- TAB 2: SIDE-BY-SIDE DIFF VIEW -->
    <section id="tab-diff" class="hidden space-y-4">
      <!-- Diff Summary Banner -->
      <div id="diffSummaryBanner" class="glass-card rounded-xl p-4">
        <!-- Populated dynamically -->
      </div>

      <!-- Chart + Step Breakdown Row -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
        <div class="lg:col-span-7 glass-card rounded-xl p-4">
          <div class="flex items-center justify-between mb-2">
            <h3 class="text-xs sm:text-sm font-semibold text-white">Per-Step Latency (ms): Original vs. Forked</h3>
            <span class="text-[11px] text-slate-400">Cached steps = 0 ms</span>
          </div>
          <div class="relative h-56 w-full">
            <canvas id="latencyDiffChart"></canvas>
          </div>
        </div>
        <div class="lg:col-span-5 glass-card rounded-xl p-4 flex flex-col justify-between">
          <div>
            <h3 class="text-xs sm:text-sm font-semibold text-white mb-2">Schema &amp; Cost Gate Check</h3>
            <div id="schemaGatePanel" class="space-y-2.5"></div>
          </div>
        </div>
      </div>

      <!-- Side-by-Side Step Diff Cards -->
      <div id="sideBySideDiffList" class="space-y-3">
        <!-- Populated dynamically -->
      </div>
    </section>

    <!-- TAB 3: RAW TRACE.JSON -->
    <section id="tab-json" class="hidden">
      <div class="glass-card rounded-xl p-4 space-y-3">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
          <div>
            <h2 class="text-sm font-semibold text-white flex items-center gap-2">
              <i data-lucide="file-json" class="w-4 h-4 text-indigo-400"></i>
              Portable Trace Artifact (<span class="font-mono text-indigo-300">trace.json</span>)
            </h2>
            <p class="text-[11px] text-slate-400 mt-0.5">Contains original run, fork config, cached vs re-executed steps, token counts, latency, and schema checks.</p>
          </div>
          <div class="flex items-center gap-2">
            <div class="inline-flex bg-surface-900 p-0.5 rounded-lg border border-slate-800">
              <button data-json-view="original" class="json-view-btn px-2.5 py-1 rounded text-[11px] font-medium bg-indigo-600 text-white">Original</button>
              <button data-json-view="forked" class="json-view-btn px-2.5 py-1 rounded text-[11px] font-medium text-slate-400 hover:text-white">Forked</button>
              <button data-json-view="bundle" class="json-view-btn px-2.5 py-1 rounded text-[11px] font-medium text-slate-400 hover:text-white">Full Bundle</button>
            </div>
            <button id="copyJsonBtn" type="button"
              class="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-surface-850 hover:bg-slate-800 border border-slate-700 text-xs font-medium text-slate-200 transition">
              <i data-lucide="copy" class="w-3.5 h-3.5"></i>
              Copy
            </button>
          </div>
        </div>
        <pre id="rawJsonOutput" class="bg-surface-950 border border-slate-800 rounded-lg p-3.5 text-[11px] sm:text-xs font-mono text-slate-300 overflow-x-auto max-h-[540px] leading-relaxed"></pre>
      </div>
    </section>

  </main>

  <!-- Toast Container -->
  <div id="toastContainer" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <script>
    // =========================================================
    // SAMPLE PORTABLE TRACE DATASETS (schema v1.0)
    // =========================================================
    const PRICING_PER_1K = {
      'gpt-4o-mini': { input: 0.00015, output: 0.0006 },
      'gemini-2.5-flash': { input: 0.0003, output: 0.0025 },
      'claude-3.5-sonnet': { input: 0.003, output: 0.015 },
    };

    const REQUIRED_SCHEMA_KEYS = ['decision', 'refund_amount_inr', 'reason', 'confidence', 'requires_human_review'];

    const SCENARIOS = {
      refund: {
        trace_id: 'tr_ref_9a41c8',
        name: 'Customer Refund Agent',
        agent: 'order-support-v2.4',
        model: 'gpt-4o-mini',
        schema_name: 'RefundDecisionV1',
        required_keys: ['decision', 'refund_amount_inr', 'reason', 'confidence', 'requires_human_review'],
        user_query: 'My order #ORD-8821 arrived with a cracked screen. Please issue a full refund of ₹12,499.',
        created_at: '2026-12-29T09:12:04+05:30',
        steps: [
          {
            step: 1,
            type: 'rag_retrieval',
            label: 'Retrieve Refund Policy Chunks',
            system_prompt: 'You are a careful e-commerce refund agent. Verify order status, policy eligibility, and always return valid JSON matching RefundDecisionV1.',
            prompt: 'Query vector DB for: "cracked screen damaged delivery refund policy"',
            retrieved_context: [
              'Policy 4.2: Damaged-on-arrival electronics qualify for a 100% refund if reported within 7 days of delivery.',
              'Policy 4.8: Orders over ₹10,000 require photo verification status = "verified" before automated approval.'
            ],
            tool_name: 'vector_search_policies',
            tool_args: { query: 'damaged delivery refund electronics', top_k: 2 },
            raw_output: {
              matches: [
                { id: 'pol_4_2', score: 0.94, snippet: '100% refund within 7 days for damaged-on-arrival electronics.' },
                { id: 'pol_4_8', score: 0.89, snippet: 'Orders > ₹10,000 need photo verification = verified.' }
              ]
            },
            tokens: { prompt: 185, completion: 74, total: 259 },
            latency_ms: 142,
            cost_usd: 0.000072,
          },
          {
            step: 2,
            type: 'llm_call',
            label: 'Plan Tool Lookup',
            system_prompt: 'You are a careful e-commerce refund agent. Verify order status, policy eligibility, and always return valid JSON matching RefundDecisionV1.',
            prompt: 'Decide which tool to call next for order #ORD-8821.',
            retrieved_context: [],
            tool_name: null,
            tool_args: null,
            raw_output: {
              thought: 'Order amount is ₹12,499 (> ₹10,000). I must fetch order details and check delivery date + photo_verified status.',
              next_tool: 'get_order_status',
              arguments: { order_id: 'ORD-8821' }
            },
            tokens: { prompt: 312, completion: 68, total: 380 },
            latency_ms: 386,
            cost_usd: 0.000088,
          },
          {
            step: 3,
            type: 'tool_call',
            label: 'Call get_order_status API',
            system_prompt: 'You are a careful e-commerce refund agent. Verify order status, policy eligibility, and always return valid JSON matching RefundDecisionV1.',
            prompt: 'Execute external HTTP GET /v2/orders/ORD-8821',
            retrieved_context: [],
            tool_name: 'get_order_status',
            tool_args: { order_id: 'ORD-8821', include_media_check: true },
            raw_output: {
              status: 200,
              order_id: 'ORD-8821',
              amount_inr: 12499,
              delivered_at: '2026-12-26',
              days_since_delivery: 3,
              photo_verified: true,
              payment_method: 'UPI'
            },
            tokens: { prompt: 96, completion: 52, total: 148 },
            latency_ms: 218,
            cost_usd: 0.000046,
          },
          {
            step: 4,
            type: 'llm_call',
            label: 'Evaluate Policy & Draft Reasoning',
            system_prompt: 'You are a careful e-commerce refund agent. Verify order status, policy eligibility, and always return valid JSON matching RefundDecisionV1.',
            prompt: 'Compare order ORD-8821 against Policy 4.2 and 4.8 and decide outcome.',
            retrieved_context: ['Policy 4.2: 7-day window', 'Policy 4.8: photo_verified required > ₹10,000'],
            tool_name: null,
            tool_args: null,
            raw_output: {
              reasoning: 'Reported 3 days post-delivery (within 7-day limit). Photo verification is true. Both policies satisfied — approving full refund of ₹12,499.',
              eligible: true,
              risk_flag: 'none'
            },
            tokens: { prompt: 468, completion: 94, total: 562 },
            latency_ms: 512,
            cost_usd: 0.000127,
          },
          {
            step: 5,
            type: 'final_answer',
            label: 'Emit RefundDecisionV1 JSON',
            system_prompt: 'You are a careful e-commerce refund agent. Verify order status, policy eligibility, and always return valid JSON matching RefundDecisionV1.',
            prompt: 'Serialize final response strictly to RefundDecisionV1 schema.',
            retrieved_context: [],
            tool_name: null,
            tool_args: null,
            raw_output: {
              decision: 'APPROVE_FULL_REFUND',
              refund_amount_inr: 12499,
              reason: 'Damaged on arrival reported within 3 days with verified photo evidence (Policy 4.2 & 4.8).',
              confidence: 0.96,
              requires_human_review: false
            },
            tokens: { prompt: 510, completion: 78, total: 588 },
            latency_ms: 424,
            cost_usd: 0.000123,
          }
        ]
      },

      rag_policy: {
        trace_id: 'tr_rag_4f20b1',
        name: 'RAG Policy QA Agent',
        agent: 'hr-compliance-rag-v1.8',
        model: 'gemini-2.5-flash',
        schema_name: 'PolicyAnswerV1',
        required_keys: ['answer', 'citations', 'confidence', 'needs_escalation'],
        user_query: 'Can an employee carry forward more than 12 earned leaves into the next calendar year?',
        created_at: '2026-12-29T08:41:20+05:30',
        steps: [
          {
            step: 1,
            type: 'rag_retrieval',
            label: 'Hybrid Search HR Handbook',
            system_prompt: 'Answer strictly from retrieved HR policy docs. If sources conflict or are unavailable, set needs_escalation=true and output valid PolicyAnswerV1 JSON.',
            prompt: 'Retrieve chunks for: "earned leave carry forward cap calendar year"',
            retrieved_context: [
              'HR-2026 Sec 3.1: Maximum 12 earned leaves may be carried forward automatically on Jan 1.',
              'HR-2026 Sec 3.4: Excess leaves above 12 are encashed at basic salary rate unless VP approves.'
            ],
            tool_name: 'hybrid_search_docs',
            tool_args: { index: 'hr_handbook_2026', query: 'earned leave carry forward limit', top_k: 2 },
            raw_output: {
              hits: [
                { doc_id: 'HR-2026-3.1', score: 0.95, text: 'Max 12 earned leaves carried forward automatically.' },
                { doc_id: 'HR-2026-3.4', score: 0.87, text: 'Above 12 days are encashed unless VP exception.' }
              ]
            },
            tokens: { prompt: 204, completion: 82, total: 286 },
            latency_ms: 164,
            cost_usd: 0.000266,
          },
          {
            step: 2,
            
