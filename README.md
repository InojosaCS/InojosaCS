[![Cristian Inojosa · Backend engineer in Madrid, Spain. An animated Madrid skyline at sunset.](./madrid.svg)](https://inojosacs.github.io/)

I build AI agents for healthcare as a full stack engineer at **Milu Health**. Previously, I designed event-driven microservices with Node.js, Kafka, and AWS Lambda on the API Integrations team at **Pearl AI**.

[Portfolio](https://inojosacs.github.io/) · [LinkedIn](https://www.linkedin.com/in/cristian-inojosa/) · [Contest notebook](https://github.com/InojosaCS/cp-book)

### Take a drive through Puerto Ordaz

I built **Wayana**, a 3D game set in Puerto Ordaz, Venezuela. Race down Avenida Loefling, pick up passengers in Villa Colombia, or take charge of the city budget. It runs in your browser.

[**Play in English**](https://inojosacs.github.io/wayana/en/) · [**Jugar en español**](https://inojosacs.github.io/wayana/) · [Source](https://github.com/InojosaCS/Wayana-source)

### A puzzle for the road

You have `n` distinct points on a map. Can you tell in **O(n)** time whether two straight lines can cover them all?

<details>
<summary>Give me a hint</summary>

Pick any three points. If two lines cover all the points, at least two of those three must share a line.

</details>

<details>
<summary>Show me the solution</summary>

Two or fewer points always fit. Otherwise, choose any three points. Two must share a line if a solution exists, so try each pair as the first line. Set aside every point on that line and check whether the rest lie on one line.

There are only three candidate lines, and checking each takes linear time. [See my C++ solution](https://github.com/InojosaCS/Codeforces_AC/blob/master/codeforces/961/D.cpp) or [browse more problems](https://github.com/InojosaCS/Codeforces_AC).

</details>
