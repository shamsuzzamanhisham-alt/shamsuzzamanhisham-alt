<h1 align="center">Shaikh Shamsuzzaman Hisham</h1>

<p align="center">
  Computer Science and Engineering · East West University · Dhaka, Bangladesh
</p>

<p align="center">
  <a href="https://shaikhhisham.netlify.app/"><strong>Portfolio ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/shaikh-hisham2023260179/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="mailto:shamsuzzamanhisham@gmail.com">Email</a>
</p>

<p align="center">
  <a href="#toolbox">Toolbox</a> &nbsp; / &nbsp; <a href="#projects">Projects</a> &nbsp; / &nbsp; <a href="#route-challenge">Route challenge</a> &nbsp; / &nbsp; <a href="#education">Education</a>
</p>

## Toolbox

**Languages**  
<img src="https://skillicons.dev/icons?i=c,cpp,java,python,js,ts" alt="C, C++, Java, Python, JavaScript and TypeScript" height="44">  
C · C++ · Java · Python · JavaScript · TypeScript

**Web development**  
<img src="https://skillicons.dev/icons?i=html,css,react,vite,nodejs,express" alt="HTML, CSS, React, Vite, Node.js and Express" height="44">  
HTML · CSS · React · Vite · Node.js · Express

**Data and development tools**  
<img src="https://skillicons.dev/icons?i=mysql,mongodb,pytorch,git,maven,vscode" alt="MySQL, MongoDB, PyTorch, Git, Maven and VS Code" height="44">  
MySQL · MongoDB · PyTorch · Git · Maven · VS Code

## Projects

### [Online Food Delivery](https://github.com/shamsuzzamanhisham-alt/Online_Food_DeliVary)

I led a four-person team building a storefront, an admin dashboard and a REST API. I worked on authentication, API design and MongoDB integration.

<details>
<summary><strong>Follow an order through the code</strong></summary>

1. The [React storefront](https://github.com/shamsuzzamanhisham-alt/Online_Food_DeliVary/tree/main/Frontend) manages the cart in [StoreContext](https://github.com/shamsuzzamanhisham-alt/Online_Food_DeliVary/blob/main/Frontend/src/context/StoreContext.jsx).
2. The [Express API](https://github.com/shamsuzzamanhisham-alt/Online_Food_DeliVary/tree/main/backend/src) handles orders. The [payment strategy](https://github.com/shamsuzzamanhisham-alt/Online_Food_DeliVary/blob/main/backend/src/strategies/PaymentStrategy.js) separates Stripe checkout from cash on delivery.
3. Staff update order status from the [admin dashboard](https://github.com/shamsuzzamanhisham-alt/Online_Food_DeliVary/tree/main/admin). Customers can track the order.

</details>

### [Personal portfolio](https://github.com/shamsuzzamanhisham-alt/portfilio_hisham)

I built my [portfolio](https://shaikhhisham.netlify.app/) with React and TypeScript. It includes interactive demos and a private editor for previewing changes.

<details>
<summary><strong>Explore the gallery and editor</strong></summary>

- [Project wheel](https://github.com/shamsuzzamanhisham-alt/portfilio_hisham/blob/main/src/ProjectWheel.tsx) · Browse projects by rotating the gallery.
- [Interactive demos](https://github.com/shamsuzzamanhisham-alt/portfilio_hisham/blob/main/src/Playground.tsx) · Try out individual project features in the browser.
- [Content editor](https://github.com/shamsuzzamanhisham-alt/portfilio_hisham/blob/main/src/Studio.tsx) · Preview drafts before publishing.

</details>

<details>
<summary><strong>More projects in Java and algorithms</strong></summary>

- **Career Path Recommender** combines graph traversal, reachability analysis, knapsack optimization and string matching.
- **Media House Production System** is a Java project for which I coordinated a four-person team and integrated changes across Git branches.
- **Dental Management System** is a Java desktop application for clinic workflows.

</details>

## Route challenge

**Which route gets you from A to E fastest?** Each number is a travel time in minutes. Pick a route to reveal its total.

![Three routes from A to E. Direct takes 12 minutes. Via B takes 3 plus 6. Via C and D takes 2 plus 2 plus 3.](./routes.svg)

<details>
<summary><strong>A → E</strong> · Direct</summary>

**12 minutes.** This route has the fewest stops. Can you beat it with a stop along the way?

</details>

<details>
<summary><strong>A → B → E</strong> · One stop</summary>

**3 + 6 = 9 minutes.** You saved three minutes over the direct route. Another route saves two more.

</details>

<details>
<summary><strong>A → C → D → E</strong> · Two stops</summary>

**2 + 2 + 3 = 7 minutes.** You found the fastest route and saved five minutes over the direct trip.

</details>

<details>
<summary>How does City Distance Finder solve this?</summary>

In **City Distance Finder**, I used breadth-first search to find routes with the fewest stops and Floyd–Warshall to compute the shortest distances between all pairs of cities. In this example, the weights represent minutes.

Start with direct travel times, zero on the diagonal and infinity for missing connections. For each intermediate city, check whether going through it shortens a known route.

```python
for k in range(n):
    for i in range(n):
        for j in range(n):
            dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])
```

</details>

## Education

**B.Sc. in Computer Science and Engineering** · East West University  
Expected mid-2027 · **CGPA 3.87/4.00** through Fall 2026

<details>
<summary><strong>Academic honors and competitions</strong></summary>

- Four consecutive semesters with a 4.00 GPA
- 100% Merit Scholarship, Spring 2026
- Dean’s List, Spring 2024 and Spring 2026
- Medha Lalon Scholarship, Spring 2025
- Second place in the Math Olympiad at Search Your Innovation 3.0, 2025

</details>

[Back to top](#shaikh-shamsuzzaman-hisham) · [Get in touch](mailto:shamsuzzamanhisham@gmail.com)
