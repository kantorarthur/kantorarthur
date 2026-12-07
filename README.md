<p align="center">
  <a href="https://arthurkantor.com"><img src="assets/banner.svg" width="100%" alt="Arthur Kantor. C++, close to the machine."></a>
</p>

<p align="center">
  <a href="https://arthurkantor.com"><img src="https://img.shields.io/badge/Portfolio-arthurkantor.com-2c416f?style=for-the-badge&labelColor=0c1733" alt="Portfolio: arthurkantor.com"></a>
  <a href="https://github.com/user-attachments/files/35790445/Arthur_Kantor_resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-2c416f?style=for-the-badge&labelColor=0c1733" alt="Resume, PDF"></a>
  <a href="https://www.linkedin.com/in/arthurkantor/"><img src="https://img.shields.io/badge/LinkedIn-arthurkantor-2c416f?style=for-the-badge&labelColor=0c1733" alt="LinkedIn: arthurkantor"></a>
  <a href="mailto:kantorarthur222@gmail.com"><img src="https://img.shields.io/badge/Email-Say_hi-2c416f?style=for-the-badge&labelColor=0c1733" alt="Email"></a>
</p>

## About me

I'm a third-year **Computer Science** student at the **Technical University of Cluj-Napoca**, Romania. I like C++ most in the places where you need to know what the machine does before you know what your code does: **high-frequency trading** and **critical embedded systems**.

- I read philosophy, and built [ubermenschs.com](https://ubermenschs.com) to practice it every day
- I speak English and Romanian

## <img src="assets/libra.svg" width="44" align="center" alt="Libra"> Implied Volatility Estimator

<a href="assets/implied-volatility.svg"><img src="assets/implied-volatility-small.svg" width="380" align="right" alt="Call price by volatility tested. The search goes up in steps of 0.05, comes back in steps of 0.01 and matches the contract price at 0.20."></a>

When you buy a call option, its price implies a volatility that nobody shows you. This multithreaded C++26 program estimates it with Monte Carlo simulation, in about **0.037 seconds per contract**.


- **No shared generator state:** every thread owns a `std::philox4x32` generator with its own seed
- **No locks:** each thread writes its payoff sum to its own slot
- **Measured, not assumed:** my simple core pinning made it slower (41.8 ms against 37.5 ms), so I left it out

[Code](https://github.com/kantorarthur/Monte_Carlo_Implied_Volatility_Estimator) · [My study notes on Black-Scholes and Monte Carlo (in Romanian)](https://github.com/kantorarthur/Monte_Carlo_Black_Scholes_Study_Papers)

<br clear="right">

## <img src="assets/lyra.svg" width="44" align="center" alt="Lyra"> The Rime of the Ancient Mariner

<a href="https://www.youtube.com/watch?v=5DbbJfZq_Qg"><img src="assets/mariner.webp" width="380" align="right" alt="The mariner's ship in a night storm, with the lighthouse beam behind it"></a>

Iron Maiden's song led me to Coleridge's poem, and the poem became my university graphics project: a story-driven 3D game in **C++17 and OpenGL 4.1**.

<details>
<summary><b>What's in the renderer</b></summary>
<br>

- **Sea and sky:** Gerstner waves with Fresnel reflections, height fog, instanced rain, procedural lightning
- **Light:** Blinn-Phong with directional, point and spot lights, shadow mapping with PCF, a volumetric lighthouse beam
- **Characters:** skeletal animation, with models built and exported through Blender Python scripts
- **Libraries:** GLFW, GLEW, GLM, tinyobjloader, stb_image, stb_easy_font

</details>

[Code](https://github.com/kantorarthur/rime_of_the_ancient_mariner_game) · [Watch the gameplay](https://www.youtube.com/watch?v=5DbbJfZq_Qg)

<br clear="right">

## More projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><img src="assets/aquila.svg" width="40" align="center" alt="Aquila"> <a href="https://ubermenschs.com">ubermenschs.com</a></h3>
      <p><a href="https://ubermenschs.com"><img src="assets/philosophers.webp" width="280" alt="Painting of two philosophers with their books"></a></p>
      <p>A web app for daily philosophical practice. C++20 REST API on Redis, with Web Push reminders and a rate limiter.</p>
      <p><b>93 / 117 / 135 ms</b> at p50 / p95 / p99, over 1,000 HTTPS requests from Romania to Frankfurt, each on a new TLS connection.</p>
      <p><code>C++20</code> <code>Crow</code> <code>Redis</code> <code>React</code> <code>TypeScript</code></p>
      <p><sub>Aquila, for Zarathustra's eagle</sub></p>
    </td>
    <td width="50%" valign="top">
      <h3><img src="assets/gemini.svg" width="40" align="center" alt="Gemini"> <a href="https://github.com/kantorarthur/Cache_Controller_with_Snoopy_Coherence_for_a_Dual-Core_System_VHDL">Dual-core cache controller</a></h3>
      <p><a href="https://github.com/kantorarthur/Cache_Controller_with_Snoopy_Coherence_for_a_Dual-Core_System_VHDL"><img src="assets/cache-viewer.webp" width="280" alt="The step-by-step viewer: two cores, their caches and the shared bus"></a></p>
      <p>Two cores with private write-back caches, kept consistent by the MSI snoopy protocol. It runs on a Basys 3 FPGA and has a step-by-step viewer.</p>
      <p><b>7 scenarios</b> in a self-checking testbench.</p>
      <p><code>VHDL</code> <code>Vivado</code> <code>C++17</code> <code>Dear ImGui</code></p>
      <p><sub>Gemini, for the two cores</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><img src="assets/pleiades.svg" width="40" align="center" alt="Pleiades"> <a href="https://github.com/kantorarthur/alexa_plus_errand_crew_six_agentic_AI_workflow">Errand Crew</a></h3>
      <p><a href="https://github.com/kantorarthur/alexa_plus_errand_crew_six_agentic_AI_workflow"><img src="assets/errand-crew.webp" width="280" alt="Errand Crew checking four shops in parallel"></a></p>
      <p>Amazon Developer Hackathon entry. You ask for a product out loud; a planner, four shop agents and a judge find the cheapest one across four Romanian shops.</p>
      <p>About <b>$0.01</b> per search, <b>91</b> automated tests. <a href="https://www.youtube.com/watch?v=wEPq4M-xuaM">Watch the demo</a></p>
      <p><code>Python</code> <code>asyncio</code> <code>FastMCP</code> <code>Anthropic API</code> <code>Kernel</code></p>
      <p><sub>The Pleiades, for the six agents</sub></p>
    </td>
    <td width="50%" valign="top">
      <h3><img src="assets/cassiopeia.svg" width="40" align="center" alt="Cassiopeia"> <a href="https://github.com/kantorarthur/MIPS32_CPU">MIPS32 processor</a></h3>
      <p><a href="https://github.com/kantorarthur/MIPS32_CPU"><img src="assets/mips-datapath.webp" width="280" alt="Datapath of the pipelined MIPS32 processor"></a></p>
      <p>A 32-bit processor in two versions, single-cycle and 5-stage pipeline, with a demo program written in its own instruction set.</p>
      <p>Developed and tested on a <b>Nexys A7</b> board.</p>
      <p><code>VHDL</code> <code>Vivado</code> <code>FPGA</code></p>
      <p><sub>Cassiopeia, five stars for five stages. Datapath diagram from the Computer Architecture course.</sub></p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><img src="assets/hydra.svg" width="40" align="center" alt="Hydra"> <a href="https://github.com/kantorarthur/clients-queue-simulation-application">Queue management simulation</a></h3>
      <p>A supermarket checkout, simulated live. Every queue runs on its own thread, and clients go to the shortest queue or the shortest wait.</p>
      <p><code>Java</code> <code>Multithreading</code> <code>Swing</code></p>
      <p><sub>Hydra, the longest constellation, for the longest queue</sub></p>
    </td>
  </tr>
</table>

## Tech stack

| Main language | C++ (11, 14, 17, 20, 23, 26) |
|---|---|
| **Also** | C, Python, Java SQL, VHDL, x86 Assembly |
| **Build and test** | CMake, GCC 16.1, Google Test, Docker, Git, Linux |
| **Backend and network** | REST APIs, HTTP, TCP/IP, UDP, Redis, Render |
| **AI** | Anthropic API, Kernel API, Claude Code, Local Models such as QWEN |
| **Editors and hardware** | Neovim, VS Code, IntelliJ, Vivado |

## Get in touch
[kantorarthur222@gmail.com](mailto:kantorarthur222@gmail.com) or [LinkedIn](https://www.linkedin.com/in/arthurkantor/).

<img src="assets/footer.svg" width="100%" alt="">
