<p align="center">
  <img src="./chaitanya.svg" width="580" alt="Chaitanya More">
  <br>
  <b>Full-stack developer &nbsp;·&nbsp; Backend Developer Intern at Axionix Technologies</b>
  <br>
  <samp>Pune, India &nbsp;/&nbsp; B.Tech IT ’27 &nbsp;/&nbsp; open to backend &amp; full-stack roles</samp>
</p>

<p align="center">
  <a href="https://chaitanyamore.is-a.dev/"><b>chaitanyamore.is-a.dev ↗</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/chaitanya-more-472203244/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:chaitanyamore003@gmail.com">Email</a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/u/chaitanyamore003/">LeetCode</a> &nbsp;·&nbsp;
  <a href="https://github.com/chaitanyamore003?tab=repositories">Repositories</a>
</p>

<p align="center">
  <i>My favourite testing tool is a second browser tab.</i>
</p>

## Selected work

<a href="https://github.com/chaitanyamore003/Blissora-Full-Stack-Salon-Appointment-Booking-System"><img src="./figures/blissora.svg" width="100%" alt="Blissora · Salon bookings. Two tabs, one appointment."></a>

**Both tabs show 10:30 as free. Both are right.** In Blissora, I lock the customer and stylist rows, then recheck both schedules inside a TiDB transaction. One request holds the slot for payment. The other gets `409 Conflict`.

**[Live demo ↗](https://blissora-salon-appointment.vercel.app/)** &nbsp;·&nbsp; [Read the booking logic](https://github.com/chaitanyamore003/Blissora-Full-Stack-Salon-Appointment-Booking-System/blob/8b789b10e79d04870683d193c9d1ac7f25d6eb92/backend/src/services/appointment.service.js#L385-L504) &nbsp;·&nbsp; [Repository](https://github.com/chaitanyamore003/Blissora-Full-Stack-Salon-Appointment-Booking-System)

<details>
<summary><b>What if the first customer closes the tab?</b></summary>

The hold expires after 15 minutes or when the appointment starts, whichever comes first. A hold placed at 10:24 for a 10:30 appointment lasts six minutes.

I ran **150+ scheduling and availability checks**. The demo uses Razorpay in test mode.

</details>

<a href="https://github.com/chaitanyamore003/Ledger-Pro"><img src="./figures/ledger.svg" width="100%" alt="Ledger Pro · Double-entry ledger. One transfer, even on retry."></a>

**The transfer went through. The response never arrived.** In Ledger Pro, an idempotency key keeps a retry from moving the money twice. A single MongoDB transaction records both the debit and the credit.

**[Live demo ↗](https://ledger-pro-eta.vercel.app/)** &nbsp;·&nbsp; [Ledger Pro source](https://github.com/chaitanyamore003/Ledger-Pro)

<a href="https://github.com/chaitanyamore003/taskforge-api"><img src="./figures/taskforge.svg" width="100%" alt="TaskForge API · Axionix Technologies. Who can edit this task?"></a>

**Signed in doesn’t mean authorised.** At **Axionix Technologies**, I built TaskForge to check project membership and role before allowing edits. I also added pagination, filters and reports by task status and priority.

**[Explore TaskForge ↗](https://github.com/chaitanyamore003/taskforge-api)** &nbsp;·&nbsp; `Node.js` `Express` `Prisma` `PostgreSQL`

## More projects

**[Said Hi](https://github.com/chaitanyamore003/said-hi-ai-chat-app)** &nbsp;·&nbsp; [Demo ↗](https://said-hi-ai-powered-group-chat.vercel.app/)  
Direct and group chats over **Socket.IO**, with message archiving and AI reply suggestions.

**[Task Flow](https://github.com/chaitanyamore003/Todo-App-Using-MERN-Stack)** &nbsp;·&nbsp; [Demo ↗](https://todo-app-using-mern-stack-five.vercel.app/)  
A **React** workspace where the focus timer keeps running as you switch between tasks and notes.

**[ExpenseFlow](https://github.com/chaitanyamore003/ExpenseFlow---AI-Powered-Expense-Tracker)** &nbsp;·&nbsp; [Demo ↗](https://frontend-seven-dusky-4x47zr7zuo.vercel.app/)  
**Gemini** sorts transactions into spending categories. **Cashfree** handles subscriptions.

**[Rate It](https://github.com/chaitanyamore003/Rate-It--Online-Rating-Platform)** &nbsp;·&nbsp; [Demo ↗](https://rate-it-online-rating-platform.vercel.app/)  
A **PostgreSQL** constraint gives each customer one rating per store, even across two tabs.

<details>
<summary>Earlier projects</summary>

I built an [Airbnb clone](https://github.com/chaitanyamore003/Airbnb-Clone-using-Nodejs-and-MongoDB) with Express, EJS and MongoDB, and wrote the tile-merging logic for [2048](https://github.com/chaitanyamore003/2048-game) in vanilla JavaScript.

</details>

## LeetCode

<a href="https://leetcode.com/u/chaitanyamore003/"><img src="./figures/practice.svg" width="100%" alt="336 problems solved · 189 easy, 137 medium, 10 hard · 82-day best streak · 1,400 contest rating"></a>

I solve most problems in **C++**. I earned LeetCode’s **200 Days Badge** in 2026.

**[Browse my solutions ↗](https://github.com/chaitanyamore003/Leetcode-Solutions)** &nbsp;·&nbsp; [LeetCode profile](https://leetcode.com/u/chaitanyamore003/)

## Beyond the code

I study **Information Technology at D. Y. Patil University, Pune** (B.Tech ’27, **8.56/10 CGPA**). As Training & Placement Coordinator, I help **200+ students** navigate recruitment at **15+ companies**.

I’m learning **[Spring Boot](https://github.com/chaitanyamore003/Spring-Boot-Projects)** and studying system design.

---

<p align="center">
  <b>Found a way to book that slot twice?</b><br>
  <a href="mailto:chaitanyamore003@gmail.com">Send me the steps ↗</a> &nbsp;·&nbsp;
  <a href="https://chaitanyamore.is-a.dev/">Visit my portfolio ↗</a>
</p>
