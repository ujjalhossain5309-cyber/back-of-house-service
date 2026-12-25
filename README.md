# back-of-house-service<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Back of House Service | Hospitality Staffing</title>
  <style>
    :root {
      --navy: #0b1628;
      --navy-light: #152540;
      --gold: #d6b676;
      --gold-soft: #ead6ab;
      --text: #f5f7fa;
      --muted: #b8c2d1;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, sans-serif; }
    body { background: var(--navy); color: var(--text); line-height: 1.6; }
    header {
      padding: 20px 6%; display: flex; justify-content: space-between; align-items: center;
      border-bottom: 1px solid rgba(214, 182, 118, 0.25); position: sticky; top: 0; background: var(--navy);
    }
    .brand { color: var(--gold); font-weight: 700; letter-spacing: 0.08em; font-size: 1.1rem; }
    .hero { padding: 64px 6% 48px; max-width: 960px; }
    .hero h1 { font-size: clamp(2rem, 4vw, 3.2rem); color: var(--gold-soft); margin-bottom: 14px; }
    .hero p { color: var(--muted); max-width: 680px; margin-bottom: 24px; }
    .tabs { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 28px; }
    .tab {
      background: var(--navy-light); color: var(--text); border: 1px solid rgba(214,182,118,0.35);
      padding: 10px 18px; border-radius: 999px; cursor: pointer; font-weight: 600;
    }
    .tab.active { background: var(--gold); color: var(--navy); border-color: var(--gold); }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 20px; padding: 0 6% 48px; }
    .card {
      background: var(--navy-light); border: 1px solid rgba(214,182,118,0.25);
      border-radius: 14px; padding: 24px;
    }
    .card h3 { color: var(--gold); margin-bottom: 8px; }
    .card p { color: var(--muted); font-size: 0.95rem; margin-bottom: 16px; }
    .btn {
      display: inline-block; background: var(--gold); color: var(--navy); font-weight: 700;
      padding: 11px 18px; border-radius: 8px; text-decoration: none; border: none; cursor: pointer;
    }
    .inquiry { padding: 0 6% 72px; max-width: 720px; }
    .inquiry h2 { color: var(--gold-soft); margin-bottom: 14px; }
    form { display: grid; gap: 14px; background: var(--navy-light); padding: 24px; border-radius: 14px; border: 1px solid rgba(214,182,118,0.25); }
    input, select, textarea {
      width: 100%; padding: 12px; border-radius: 8px; border: 1px solid rgba(214,182,118,0.3);
      background: var(--navy); color: var(--text);
    }
    .actions { display: flex; flex-wrap: wrap; gap: 12px; }
    .btn-outline { background: transparent; color: var(--gold); border: 1px solid var(--gold); }
    footer { text-align: center; padding: 28px 6%; color: var(--muted); border-top: 1px solid rgba(214,182,118,0.2); font-size: 0.9rem; }
  </style>
</head>
<body>
  <header>
    <div class="brand">BACK OF HOUSE SERVICE</div>
    <a class="btn" href="#inquiry">Request Staff</a>
  </header>

  <section class="hero">
    <h1>Reliable Hospitality Staffing for 3★ &amp; 5★ Properties</h1>
    <p>Flexible banquet waiters, service crews, and stewarding teams across Abu Dhabi and the UAE—available on daily, weekly, monthly, and yearly contracts.</p>
    <div class="tabs" id="shiftTabs">
      <button class="tab active" data-shift="Daily">Daily Shifts</button>
      <button class="tab" data-shift="Weekly">Weekly Rosters</button>
      <button class="tab" data-shift="Monthly">Monthly Partnerships</button>
      <button class="tab" data-shift="Yearly">Yearly Contracts</button>
    </div>
  </section>

  <section class="grid">
    <div class="card">
      <h3>Banquet &amp; Waiter Staff</h3>
      <p id="waiterDesc">On-demand coverage for weddings, galas, conferences, and fine-dining service surges.</p>
      <button class="btn quote-btn" data-role="Banquet & Waiter Staff">Get Quote</button>
    </div>
    <div class="card">
      <h3>Stewarding &amp; Sanitation</h3>
      <p id="stewardDesc">Vetted kitchen utility and sanitation crews keeping back-of-house operations spotless.</p>
      <button class="btn quote-btn" data-role="Stewarding & Sanitation">Get Quote</button>
    </div>
  </section>

  <section class="inquiry" id="inquiry">
    <h2>Staffing Inquiry</h2>
    <form id="quoteForm">
      <input type="text" id="hotel" placeholder="Hotel / Property Name (e.g., 5-Star or 3-Star)" required />
      <select id="role">
        <option value="Banquet & Waiter Staff">Banquet &amp; Waiter Staff</option>
        <option value="Stewarding & Sanitation">Stewarding &amp; Sanitation</option>
      </select>
      <select id="contract">
        <option value="Daily">Daily</option>
        <option value="Weekly">Weekly</option>
        <option value="Monthly">Monthly</option>
        <option value="Yearly">Yearly</option>
      </select>
      <textarea id="notes" rows="3" placeholder="Headcount, shift dates, or special requirements"></textarea>
      <div class="actions">
        <button type="button" class="btn" id="waBtn">Send via WhatsApp</button>
        <button type="button" class="btn btn-outline" id="mailBtn">Send via Email</button>
      </div>
    </form>
  </section>

  <footer>
    Back of House Service · WhatsApp: 0568075309 · Email: ujjalhussain137@gmail.com
  </footer>

  <script>
    const notesByShift = {
      Daily: {
        w: "Instant daily coverage for banquets, sudden occupancy spikes, and last-minute call-outs.",
        s: "Same-day stewarding support for high-volume kitchen and dishwashing peaks."
      },
      Weekly: {
        w: "Rotational weekly banquet and dining crews for busy event weeks.",
        s: "Scheduled weekly utility teams maintaining steady back-of-house hygiene."
      },
      Monthly: {
        w: "Dedicated monthly F&B service staff integrated into your property's workflow.",
        s: "Consistent monthly stewarding rosters with predictable labor planning."
      },
      Yearly: {
        w: "Long-term annual staffing contracts for flagship 3★ and 5★ hospitality operations.",
        s: "Year-round stewarding partnerships built for continuity and compliance."
      }
    };
    let activeShift = "Daily";
    document.querySelectorAll(".tab").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".tab").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        activeShift = btn.dataset.shift;
        document.getElementById("contract").value = activeShift;
        document.getElementById("waiterDesc").textContent = notesByShift[activeShift].w;
        document.getElementById("stewardDesc").textContent = notesByShift[activeShift].s;
      });
    });
    document.querySelectorAll(".quote-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        document.getElementById("role").value = btn.dataset.role;
        document.getElementById("inquiry").scrollIntoView({ behavior: "smooth" });
      });
    });
    function buildMessage() {
      const hotel = document.getElementById("hotel").value || "Hotel Inquiry";
      const role = document.getElementById("role").value;
      const contract = document.getElementById("contract").value;
      const notes = document.getElementById("notes").value;
      return `Hello Back of House Service, inquiry from ${hotel}. Role: ${role}, Contract: ${contract}. Notes: ${notes}`;
    }
    document.getElementById("waBtn").addEventListener("click", () => {
      const msg = encodeURIComponent(buildMessage());
      window.open(`https://wa.me/971568075309?text=${msg}`, "_blank");
    });
    document.getElementById("mailBtn").addEventListener("click", () => {
      const subject = encodeURIComponent("Back of House Service - Staffing Inquiry");
      const body = encodeURIComponent(buildMessage());
      window.location.href = `mailto:ujjalhussain137@gmail.com?subject=${subject}&body=${body}`;
    });
  </script>
</body>
</html>
