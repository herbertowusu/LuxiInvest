# <!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>LuxInvest — 1.2% Daily for 30 Days</title>
  <meta name="description" content="Deposit in GHS and earn 1.2% daily for 30 days. Trusted payment options: MTN Mobile Money, Bank Transfer, Card."/>
  <!-- Google font (optional) -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg1: #0b1020;
      --bg2: #2b1f10;
      --gold:#d8b24b;
      --muted:#bdbdbd;
      --card-bg: rgba(255,255,255,0.03);
      --glass: rgba(255,255,255,0.03);
      font-family: 'Inter', system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      min-height:100vh;
      background: linear-gradient(135deg, #071024 0%, #12121a 25%, #22170c 60%, #0b0b0b 100%);
      color:#fff;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      padding:36px;
      display:flex;
      align-items:flex-start;
      justify-content:center;
    }
    .container{
      width:100%;
      max-width:1100px;
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border-radius:14px;
      padding:28px;
      box-shadow: 0 10px 40px rgba(3,3,3,0.6), inset 0 1px 0 rgba(255,255,255,0.02);
      border: 1px solid rgba(216,178,75,0.08);
    }

    header{
      display:flex;
      gap:16px;
      align-items:center;
      margin-bottom:18px;
    }
    .logo{
      width:64px;height:64px;border-radius:10px;
      background: linear-gradient(135deg, rgba(216,178,75,0.18), rgba(216,178,75,0.06));
      display:flex;align-items:center;justify-content:center;font-weight:800;color:var(--gold);
      font-size:24px;border:1px solid rgba(216,178,75,0.12);
    }
    h1{margin:0;font-size:20px;line-height:1;color:var(--gold)}
    p.lead{margin:0;color:var(--muted);font-size:13px}

    .grid{
      display:grid;
      grid-template-columns: 1fr 360px;
      gap:22px;
      margin-top:18px;
    }

    /* Left: plans */
    .plans{
      display:grid;
      grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
      gap:14px;
    }
    .plan{
      background:var(--card-bg);
      border-radius:12px;
      padding:14px;
      border:1px solid rgba(216,178,75,0.06);
      position:relative;overflow:hidden;
    }
    .plan .title{font-weight:700;font-size:16px;color:var(--gold)}
    .plan .amount{font-size:20px;margin-top:8px;font-weight:800}
    .plan .sub{color:var(--muted);font-size:13px;margin-top:6px}
    .plan .cta{
      margin-top:12px;display:flex;gap:8px;
    }
    button.primary{
      background: linear-gradient(90deg, rgba(216,178,75,0.14), rgba(216,178,75,0.08));
      border:1px solid rgba(216,178,75,0.22);
      color:var(--gold);padding:8px 12px;border-radius:8px;font-weight:700;cursor:pointer;
    }
    button.ghost{
      background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted);padding:8px 12px;border-radius:8px;cursor:pointer;
    }

    /* Right: sidebar */
    .sidebar{
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border-radius:12px;padding:18px;border:1px solid rgba(255,255,255,0.03);
    }
    .sidebar h3{margin:0;font-size:16px;color:var(--gold)}
    .calc-row{display:flex;gap:8px;margin-top:12px}
    input[type=number], input[type=text], select{
      width:100%;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:#fff;
      font-size:14px;
    }
    .result{
      margin-top:12px;padding:12px;border-radius:10px;background:linear-gradient(180deg, rgba(216,178,75,0.04), rgba(255,255,255,0.01));border:1px solid rgba(216,178,75,0.06)
    }
    .payments{margin-top:14px;display:flex;flex-direction:column;gap:10px}
    .pay-btn{
      display:flex;align-items:center;gap:12px;padding:10px;border-radius:10px;border:1px solid rgba(255,255,255,0.04);cursor:pointer;background:rgba(0,0,0,0.2)
    }
    .pay-btn img{width:36px;height:36px;object-fit:contain;border-radius:8px}
    .note{font-size:12px;color:var(--muted);margin-top:10px}

    footer{margin-top:18px;color:var(--muted);font-size:13px;text-align:center}

    /* responsive */
    @media (max-width:900px){
      .grid{grid-template-columns:1fr}
      .sidebar{order:2}
    }

    /* small decorative gold shimmer */
    .shimmer{
      position:absolute;right:-40px;top:-40px;width:150px;height:150px;border-radius:50%;
      background: radial-gradient(circle at 30% 30%, rgba(216,178,75,0.16), rgba(216,178,75,0.06) 30%, transparent 50%);
      filter: blur(12px);pointer-events:none;
    }

    table{width:100%;border-collapse:collapse;margin-top:8px}
    th,td{padding:8px;text-align:left;border-bottom:1px solid rgba(255,255,255,0.02);font-size:13px}
    th{color:var(--muted);font-weight:600}
    .small{font-size:12px;color:var(--muted)}
  </style>
</head>
<body>
  <div class="container" role="main" aria-label="Investment landing">
    <header>
      <div class="logo">LV</div>
      <div>
        <h1>LuxInvest — Earn 1.2% daily (30 days)</h1>
        <p class="lead">Deposits in Ghana Cedi (GHS) — daily compounded returns. Pick a plan or enter any amount.</p>
      </div>
    </header>

    <div class="grid">
      <main>
        <div style="position:relative;" aria-hidden="true">
          <div class="shimmer" style=""></div>
        </div>

        <section class="plans" aria-label="Investment plans">
          <!-- Plans will be injected by JS -->
        </section>

        <section style="margin-top:18px;">
          <h3 style="color:var(--gold);margin:0 0 8px 0">30-day growth example (1.2% daily compound)</h3>
          <div class="small">Formula: A = P × (1 + 0.012)<sup>30</sup></div>
          <table aria-label="Plan results table">
            <thead><tr><th>Initial (GHS)</th><th>Final after 30 days (GHS)</th><th>Profit (GHS)</th></tr></thead>
            <tbody id="results-table"></tbody>
          </table>
        </section>

      </main>

      <aside class="sidebar" aria-label="Calculator and payments">
        <h3>Quick calculator</h3>
        <div class="calc-row" style="margin-top:10px">
          <input id="custom-amount" type="number" min="1" step="0.01" placeholder="Amount (GHS)" aria-label="Amount in Ghana cedi">
        </div>
        <div style="display:flex;gap:8px;margin-top:10px">
          <button id="calc-btn" class="primary">Calculate</button>
          <button id="fill-100" class="ghost">Set 100 GHS</button>
        </div>

        <div class="result" id="calc-result" aria-live="polite" hidden>
          <div><strong>Total after 30 days:</strong> <span id="total-val">—</span> GHS</div>
          <div class="small"><strong>Profit:</strong> <span id="profit-val">—</span> GHS</div>
          <div class="small">Daily rate: 1.2% | Compounded daily for 30 days.</div>
        </div>

        <div style="margin-top:18px">
          <h3 style="margin:0">Payment options</h3>
          <div class="note">Pick a payment method to proceed. (These buttons are UI placeholders — integrate your preferred gateway.)</div>

          <div class="payments">
            <div class="pay-btn" id="pay-momo" title="Pay with MTN Mobile Money">
              <img src="https://upload.wikimedia.org/wikipedia/commons/0/0f/MTN_logo.png" alt="MTN logo (placeholder)">
              <div>
                <strong>MTN Mobile Money</strong>
                <div class="small">Pay directly via MoMo (GHS)</div>
              </div>
            </div>

            <div class="pay-btn" id="pay-card" title="Pay with Card">
              <img src="https://upload.wikimedia.org/wikipedia/commons/5/50/Mastercard_logo.svg" alt="Card logo (placeholder)">
              <div>
                <strong>Card (Flutterwave / Paystack)</strong>
                <div class="small">Visa / MasterCard / Mobile money via gateway</div>
              </div>
            </div>

            <div class="pay-btn" id="pay-bank" title="Bank transfer">
              <img src="https://upload.wikimedia.org/wikipedia/commons/3/36/Bank_icon.png" alt="Bank icon (placeholder)">
              <div>
                <strong>Bank Transfer</strong>
                <div class="small">Manual transfer — upload proof or notify support</div>
              </div>
            </div>
          </div>

          <div class="note">
            Integration tips:
            <ul style="margin:8px 0 0 18px;color:var(--muted);font-size:13px">
              <li>MTN MoMo: Use the MoMo API to initiate pay requests or display a MoMo number for manual transfer.</li>
              <li>Card: Integrate Flutterwave or Paystack for card + mobile money on web. Use server-side callbacks for payment verification.</li>
              <li>Bank Transfer: Provide account details and require upload of transfer proof or admin verification step.</li>
            </ul>
          </div>
        </div>

      </aside>
    </div>

    <footer>
      <div class="small">Important: Investing carries risk. This site is a demonstration template. Ensure you add KYC/AML, clear T&Cs, and legal disclosures before accepting deposits.</div>
    </footer>
  </div>

  <script>
    // Configuration
    const DAILY_RATE = 0.012; // 1.2%
    const DAYS = 30;
    const PRESET_AMOUNTS = [50,100,150,200,300,500,1000];

    // Compound calculation
    function computeAfterDays(principal, dailyRate=DAILY_RATE, days=DAYS){
      const A = principal * Math.pow(1 + dailyRate, days);
      const profit = A - principal;
      return { total: round2(A), profit: round2(profit) };
    }
    function round2(x){ return Math.round((x + Number.EPSILON) * 100) / 100; }

    // Inject plans UI
    const plansContainer = document.querySelector('.plans');
    const resultsTableBody = document.getElementById('results-table');
    PRESET_AMOUNTS.forEach(amount => {
      const {total, profit} = computeAfterDays(amount);
      // Plan card
      const div = document.createElement('div');
      div.className = 'plan';
      div.innerHTML = `
        <div class="title">Initial:  GHS</div>
        <div class="amount"> GHS</div>
        <div class="sub">Profit:  GHS • 1.2% daily ×  days</div>
        <div class="cta">
          <button class="primary" data-amount="">Deposit  GHS</button>
          <button class="ghost" data-view="">View schedule</button>
        </div>
      `;
      plansContainer.appendChild(div);

      // Table row
      const tr = document.createElement('tr');
      tr.innerHTML = `<td></td><td><strong></strong></td><td></td>`;
      resultsTableBody.appendChild(tr);
    });

    // Calculator logic
    const customAmountInput = document.getElementById('custom-amount');
    const calcBtn = document.getElementById('calc-btn');
    const calcResult = document.getElementById('calc-result');
    const totalVal = document.getElementById('total-val');
    const profitVal = document.getElementById('profit-val');
    const fill100 = document.getElementById('fill-100');

    calcBtn.addEventListener('click', ()=>{
      const val = parseFloat(customAmountInput.value);
      if(!val || val <= 0){ alert('Enter a valid amount in GHS'); return; }
      const res = computeAfterDays(val);
      totalVal.textContent = res.total.toFixed(2);
      profitVal.textContent = res.profit.toFixed(2);
      calcResult.hidden = false;
      // Optionally prefill deposit handler or start checkout
    });

    fill100.addEventListener('click', ()=>{
      customAmountInput.value = 100;
    });

    // Plan deposit button handlers (UI -> shows calculator + prefill)
    document.querySelectorAll('.plan .primary').forEach(btn => {
      btn.addEventListener('click', (e)=>{
        const amount = Number(e.currentTarget.dataset.amount);
        customAmountInput.value = amount;
        const res = computeAfterDays(amount);
        totalVal.textContent = res.total.toFixed(2);
        profitVal.textContent = res.profit.toFixed(2);
        calcResult.hidden = false;
        // Scroll to sidebar (mobile friendly)
        document.querySelector('.sidebar').scrollIntoView({behavior:'smooth'});
      });
    });

    // View schedule: show day-by-day table in modal (simple prompt for demo)
    document.querySelectorAll('.plan .ghost').forEach(btn => {
      btn.addEventListener('click', (e)=>{
        const start = Number(e.currentTarget.dataset.view);
        const days = DAYS;
        let lines = `Day\tBalance (GHS)\n`;
        for(let d=1; d<=days; d++){
          const bal = round2(start * Math.pow(1 + DAILY_RATE, d));
          lines += `\t\n`;
          if(d >= 60) break;
        }
        // For demo we use prompt-like display — replace with modal as needed.
        const w = window.open("", "_blank", "width=420,height=600");
        w.document.title = `Schedule for  GHS`;
        w.document.body.style.background = '#071024'; w.document.body.style.color = '#fff'; w.document.body.style.fontFamily = 'Inter, Arial, sans-serif';
        const pre = w.document.createElement('pre'); pre.style.whiteSpace='pre-wrap'; pre.style.padding='12px'; pre.style.fontSize='13px';
        pre.textContent = lines;
        w.document.body.appendChild(pre);
      });
    });

    // Payment UI placeholders
    document.getElementById('pay-momo').addEventListener('click', ()=>{
      // Example placeholder behavior:
      const val = parseFloat(customAmountInput.value);
      if(!val || val <= 0){ alert('Please enter or select an amount first.'); return; }
      alert('Proceeding to MTN Mobile Money flow (placeholder).\nImplement MoMo API call on server to request payment or show merchant number for manual transfer.');
      // TODO: Replace with real MoMo SDK/API integration:
      //  - Initiate a collection request (STK push) or show MoMo number / QR
      //  - Verify callback on server, then mark deposit as received
    });
    document.getElementById('pay-card').addEventListener('click', ()=>{
      const val = parseFloat(customAmountInput.value);
      if(!val || val <= 0){ alert('Please enter or select an amount first.'); return; }
      alert('Proceeding to Card payment (placeholder).\nIntegrate Flutterwave or Paystack on the backend and use client redirect or inline payments.');
      // Example integration notes:
      //  - Create payment intent on server with amount & reference
      //  - Use Flutterwave/Paystack JS widget to complete card/mobile money payment
      //  - On success, verify server-side and credit user
    });
    document.getElementById('pay-bank').addEventListener('click', ()=>{
      const val = parseFloat(customAmountInput.value);
      if(!val || val <= 0){ alert('Please enter or select an amount first.'); return; }
      alert('Show bank details (placeholder).\nProvide account details and require users to upload proof of transfer for manual verification.');
    });

    // Accessibility: keyboard focus style
    document.addEventListener('keydown', (e)=>{
      if(e.key === 'Tab') document.body.classList.add('show-focus');
    });

    // End of script
  </script>
</body>
</html>