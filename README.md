<p align="center">
  <img src="assets/terminal.svg" width="100%" alt="Terminal: Shayan Debroy, Software Engineer at BrowserStack. Playwright on iOS, distributed systems and infrastructure, agents and MCP servers for developer tooling. Click any command below to run it.">
</p>

<details open>
<summary><code><b>$ explain playwright-on-ios</b></code> &nbsp;how a test script taps a real iPhone</summary>
<br>

Playwright drives browsers that it ships itself, on a computer. A real iPhone runs Apple's Safari, which doesn't understand Playwright's messages. At BrowserStack I built the piece in the middle: a proxy that translates between the two, so the same test script works on a phone in your hand.

```mermaid
sequenceDiagram
    participant T as Your test
    participant P as Proxy
    participant S as Safari on a real iPhone
    T->>P: page.tap("Sign in")
    Note over P: Translate the Playwright message
    P->>S: The same action, in terms the phone understands
    S-->>P: What happened on screen
    Note over P: Translate the reply back
    P-->>T: Done, next step
```

The test never knows there is a translator. [Try it from the docs](https://www.browserstack.com/docs/automate/playwright/playwright-ios).

</details>

<details>
<summary><code><b>$ run flood-simulator</b></code> &nbsp;raise a river and see what goes under</summary>
<br>

FloodSafeGIS predicts which land floods as a river rises. The maps below are the model's own predictions. Open them in order and watch the water spread.

<details>
<summary><code>water level 96.95</code> &nbsp;river inside its banks</summary>
<p><img src="assets/flood-96.95.png" width="420" alt="Predicted flooding at water level 96.95: 4.7% of the map is water"><br><sub>4.7% of this map is predicted to be under water.</sub></p>
</details>

<details>
<summary><code>water level 99.45</code> &nbsp;old channels start filling</summary>
<p><img src="assets/flood-99.45.png" width="420" alt="Predicted flooding at water level 99.45: 6.5% of the map is water"><br><sub>6.5% of this map is predicted to be under water.</sub></p>
</details>

<details>
<summary><code>water level 100.7</code> &nbsp;low ground goes under</summary>
<p><img src="assets/flood-100.7.png" width="420" alt="Predicted flooding at water level 100.7: 10.7% of the map is water"><br><sub>10.7% of this map is predicted to be under water.</sub></p>
</details>

<details>
<summary><code>water level 102.7</code> &nbsp;a quarter of the map is water</summary>
<p><img src="assets/flood-102.7.png" width="420" alt="Predicted flooding at water level 102.7: 25.7% of the map is water"><br><sub>25.7% of this map is predicted to be under water.</sub></p>
</details>

**How it works**

```mermaid
flowchart LR
    A[Flood data] --> B[Kafka] --> C[(PostgreSQL)] --> D[Flood map in the browser]
```

The usual way to get these maps is HEC-RAS, a physics simulation that takes time to run. Our model learned to predict the result directly: it agrees with HEC-RAS at an 88% Dice score and runs 95% faster. It won Smart India Hackathon 2023.

[Open the live app](https://floodsafegis-bghb.vercel.app/) · [Code](https://github.com/Agneeshz/floodsafegis)

</details>

<details>
<summary><code><b>$ inspect inference-gateway</b></code> &nbsp;go as fast as an AI provider allows, never faster</summary>
<br>

AI providers cap how many requests you can send per minute. Send too few and you waste capacity you could use. Send too many and you get rejected. This gateway queues the work and sends it right at the limit, even when the limit changes while it's running.

```mermaid
flowchart LR
    A[Your app] -->|submit work| B[Queue per model]
    B --> C{Room under the limit?}
    C -->|yes| D[AI provider]
    C -->|not yet| B
    D -->|failed| E[Wait, then retry]
    E --> B
    D -->|done| F[Result]
```

In this test I cut the blue model's limit partway through, then restored it. Blue follows its limit down and back up, and orange never notices.

<img src="assets/gateway-limits.svg" width="100%" alt="Chart: model A's request rate drops when its limit is cut and recovers when it is restored, while model B stays steady">

It also sustained 999,378 requests a second against a simulated provider, with none lost.

[Code and full reports](https://github.com/shayan-cyber/inference-gateway) · [Why it's built this way](https://github.com/shayan-cyber/inference-gateway/blob/HEAD/docs/DESIGN.md)

</details>

<details>
<summary><code><b>$ npm install react-ola-maps-wrapper</b></code> &nbsp;put a map in your React app</summary>
<br>

Ola Maps has a JavaScript SDK, but using it in React means managing the map's setup by hand. This package turns it into one component:

```jsx
import MapContainer from "react-ola-maps-wrapper";

<MapContainer
  apiKey="YOUR_OLA_MAPS_KEY"
  width="100%"
  height="400px"
  center={{ latitude: 12.93, longitude: 77.61 }}
  zoom={12}
  markers={[{ latitude: 12.93, longitude: 77.61 }]}
/>
```

Markers can be your own React components, with popups and dragging.

[npm](https://www.npmjs.com/package/react-ola-maps-wrapper) · [Code](https://github.com/shayan-cyber/react-ola-maps-wrapper)

</details>

<details>
<summary><code><b>$ open code-together</b></code> &nbsp;write code with friends in the same room</summary>
<br>

Share a link, and everyone gets the same editor, a whiteboard, chat and a voice call. I built it with [Apara Biswas](https://github.com/algo-geek) and [Diya Karmakar](https://github.com/diyakarmakar779).

<img src="https://i.imgur.com/2NQ0lFY.png" width="100%" alt="CodeTogether screenshot">

[Open the app](https://code-together-eight.vercel.app/) · [Code](https://github.com/shayan-cyber/DotSlashProj)

</details>

<br>

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" height="28" alt="TypeScript" title="TypeScript">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="28" alt="Python" title="Python">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" height="28" alt="Java" title="Java">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/ruby/ruby-original.svg" height="28" alt="Ruby" title="Ruby">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rails/rails-plain.svg" height="28" alt="Rails" title="Rails">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" height="28" alt="React" title="React">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" height="28" alt="Node.js" title="Node.js">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/spring/spring-original.svg" height="28" alt="Spring" title="Spring">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" height="28" alt="PostgreSQL" title="PostgreSQL">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redis/redis-original.svg" height="28" alt="Redis" title="Redis">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" height="28" alt="Docker" title="Docker">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/kubernetes/kubernetes-original.svg" height="28" alt="Kubernetes" title="Kubernetes">&nbsp;&nbsp;
</p>

<p align="center">
  <a href="https://shayandebroy.in/">Website</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/shayan-debroy/">LinkedIn</a>
</p>
