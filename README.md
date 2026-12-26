<h1 align="center">Chaitanya More</h1>

<p align="center">
  <strong>Full-stack developer with a focus on backend engineering</strong><br>
  Pune, India &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/chaitanya-more-472203244/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:chaitanyamore003@gmail.com">Email</a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/u/chaitanyamore003/">LeetCode</a> &nbsp;·&nbsp;
  <a href="https://github.com/chaitanyamore003?tab=repositories">Repositories</a>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=js,nodejs,express,react,postgres,mongodb,java,cpp" width="344" alt="JavaScript, Node.js, Express, React, PostgreSQL, MongoDB, Java and C++">
</p>

I build **REST APIs with Node.js and Express** and **web apps with React**. My favorite backend problems start with a second request, like two people trying to book the same slot or a client retrying a transfer after a timeout.

## Inside [Blissora](https://github.com/chaitanyamore003/Blissora-Full-Stack-Salon-Appointment-Booking-System)'s booking API

**A haircut ends at 10:45. Who's free?** The customer can start another service right away. The stylist needs 15 minutes for cleanup, so their next booking can start at 11:00.

Here's a simplified version of the overlap check for two appointments on the same day.

```js
const overlaps = ([start, end], [from, to]) =>
  start < to && from < end

const next = ["10:45", "11:15"]
overlaps(["10:00", "10:45"], next) // false — customer
overlaps(["10:00", "11:00"], next) // true  — stylist
```

The API locks the customer and staff rows, then rechecks both schedules inside a **TiDB transaction**. If the slot is already taken, it returns `409 Conflict`.

[Read the booking logic](https://github.com/chaitanyamore003/Blissora-Full-Stack-Salon-Appointment-Booking-System/blob/8b789b10e79d04870683d193c9d1ac7f25d6eb92/backend/src/services/appointment.service.js#L385-L504) · [Try Blissora](https://blissora-salon-appointment.vercel.app/)

## More projects

| Project | What I built |
| --- | --- |
| **[Ledger Pro](https://github.com/chaitanyamore003/Ledger-Pro)** · [Demo](https://ledger-pro-eta.vercel.app/) | A double-entry ledger that records both sides of a transfer in one MongoDB transaction. An idempotency key protects against duplicate transfers on retry. |
| **[TaskForge API](https://github.com/chaitanyamore003/taskforge-api)** | A task management API I built at **Axionix Technologies** as a backend intern. It checks project membership and roles using Prisma and PostgreSQL. |
| **[Task Flow](https://github.com/chaitanyamore003/Todo-App-Using-MERN-Stack)** · [Demo](https://todo-app-using-mern-stack-five.vercel.app/) | A MERN workspace with session-based authentication. The focus timer keeps running while you switch between tasks and notes. |
| **[Said Hi](https://github.com/chaitanyamore003/said-hi-ai-chat-app)** | Direct and group chat with Socket.IO, media sharing and automated message archiving. |

Earlier work includes an [Airbnb clone](https://github.com/chaitanyamore003/Airbnb-Clone-using-Nodejs-and-MongoDB) built with Express and EJS, and [2048](https://github.com/chaitanyamore003/2048-game) in vanilla JavaScript.

## Beyond the projects

- I've solved [**330+ problems on LeetCode**](https://leetcode.com/u/chaitanyamore003/), mostly in **C++**. [Browse my solutions](https://github.com/chaitanyamore003/Leetcode-Solutions).
- I'm learning **[Spring Boot](https://github.com/chaitanyamore003/Spring-Boot-Projects)** and studying system design and cloud fundamentals.
- I'm a **B.Tech IT student** at D. Y. Patil University, Pune (**8.56/10 CGPA**) and the **Training & Placement Coordinator** for **200+ students**.
