<p align="center">
  <img src="./chaitanya.svg" width="580" alt="Chaitanya More">
  <br>
  <b>Full-stack developer &nbsp;·&nbsp; Backend Developer Intern at Axionix Technologies</b>
  <br>
  <samp>Pune, India &nbsp;/&nbsp; B.Tech IT ’27 &nbsp;/&nbsp; open to backend &amp; full-stack roles</samp>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/chaitanya-more-472203244/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:chaitanyamore003@gmail.com">Email</a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/u/chaitanyamore003/">LeetCode</a> &nbsp;·&nbsp;
  <a href="https://github.com/chaitanyamore003?tab=repositories">Repositories</a>
</p>

<p align="center">
  <i>My favourite testing tool is a second browser tab.</i>
</p>

## Selected work

<samp>01 &nbsp; / &nbsp; BOOKING SYSTEMS</samp>

### Blissora

I built a salon booking app where customers can choose a stylist, reserve a time and pay through Razorpay in test mode. I ran over 150 checks on scheduling and availability alone.

**Two tabs can both be right about a slot being free.** Only one should get to book it.

```diff
  10:30 slot  /  same stylist
+ Tab A       /  held for payment
- Tab B       /  409 Conflict
```

The API locks the customer and stylist rows, then checks both schedules again inside a TiDB transaction. If the first customer leaves checkout, the hold expires after 15 minutes or at the appointment time, whichever comes first.

[Read the booking logic ↗](https://github.com/chaitanyamore003/Blissora-Full-Stack-Salon-Appointment-Booking-System/blob/8b789b10e79d04870683d193c9d1ac7f25d6eb92/backend/src/services/appointment.service.js#L385-L504) &nbsp; · &nbsp; [Repository](https://github.com/chaitanyamore003/Blissora-Full-Stack-Salon-Appointment-Booking-System) &nbsp; · &nbsp; [Live demo](https://blissora-salon-appointment.vercel.app/)

---

<samp>02 &nbsp; / &nbsp; TRANSACTIONS</samp>

### Ledger Pro

A transfer goes through, but the connection drops before you see the confirmation. **What happens when you hit retry?**

I use an idempotency key to recognise a retry and prevent a second transfer. A single MongoDB transaction records both the debit and the credit.

[Repository ↗](https://github.com/chaitanyamore003/Ledger-Pro) &nbsp; · &nbsp; [Live demo](https://ledger-pro-eta.vercel.app/)

---

<samp>03 &nbsp; / &nbsp; BACKEND INTERNSHIP</samp>

### TaskForge &nbsp; · &nbsp; Axionix Technologies

I built a task management API with Node.js, Express, Prisma and PostgreSQL. I wrote the project membership and role checks, then added filtering, pagination and reports grouped by task status and priority.

[Explore the API ↗](https://github.com/chaitanyamore003/taskforge-api)

## Project index

**[Said Hi](https://github.com/chaitanyamore003/said-hi-ai-chat-app)** &nbsp; / &nbsp; Direct and group chat with Socket.IO, message archiving and AI-assisted replies. [Demo ↗](https://said-hi-ai-powered-group-chat.vercel.app/)

**[Task Flow](https://github.com/chaitanyamore003/Todo-App-Using-MERN-Stack)** &nbsp; / &nbsp; A React workspace that keeps your focus timer running as you switch between tasks and notes. [Demo ↗](https://todo-app-using-mern-stack-five.vercel.app/)

**[ExpenseFlow](https://github.com/chaitanyamore003/ExpenseFlow---AI-Powered-Expense-Tracker)** &nbsp; / &nbsp; Gemini categorises transactions for spending reports. Cashfree handles subscriptions. [Demo ↗](https://frontend-seven-dusky-4x47zr7zuo.vercel.app/)

**[Rate It](https://github.com/chaitanyamore003/Rate-It--Online-Rating-Platform)** &nbsp; / &nbsp; A PostgreSQL constraint limits each customer to one rating per store. [Demo ↗](https://rate-it-online-rating-platform.vercel.app/)

<details>
<summary>Earlier work</summary>

I built an [Airbnb clone](https://github.com/chaitanyamore003/Airbnb-Clone-using-Nodejs-and-MongoDB) with Express, EJS and MongoDB, and wrote the tile-merging logic for [2048](https://github.com/chaitanyamore003/2048-game) in vanilla JavaScript.

</details>

## Beyond the code

I study Information Technology at **D. Y. Patil University, Pune** (8.56/10 CGPA). As Training & Placement Coordinator, I help **200+ students** navigate recruitment across **15+ companies**.

I’m learning [Spring Boot](https://github.com/chaitanyamore003/Spring-Boot-Projects) and studying system design. Most of my [algorithm practice](https://github.com/chaitanyamore003/Leetcode-Solutions) is in C++.

<p align="center">
  <samp><a href="https://leetcode.com/u/chaitanyamore003/">LeetCode ↗</a> &nbsp; / &nbsp; 336 solved &nbsp; / &nbsp; 82-day best streak</samp>
</p>
