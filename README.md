<p align="center">
  <a href="https://arthurkantor.com"><img src="assets/banner.svg" width="100%" alt="Arthur Kantor. C++, close to the machine."></a>
</p>

<p align="center">
  <a href="https://arthurkantor.com"><img src="assets/btn-portfolio.svg" height="32" alt="Portfolio: arthurkantor.com"></a>
  <a href="https://github.com/user-attachments/files/35790445/Arthur_Kantor_resume.pdf"><img src="assets/btn-resume.svg" height="32" alt="Resume, PDF"></a>
  <a href="https://www.linkedin.com/in/arthurkantor/"><img src="https://cdn.jsdelivr.net/npm/devicon@2.18.0/icons/linkedin/linkedin-original.svg" height="32" alt="LinkedIn"><img src="assets/btn-linkedin.svg" height="32" alt="in/arthurkantor"></a>
  <a href="mailto:kantorarthur222@gmail.com"><img src="assets/btn-email.svg" height="32" alt="Email me"></a>
</p>

</p>

## About me

I'm a third-year **Computer Science** student at the **Technical University of Cluj-Napoca**, Romania. I like C++ most in the places where you need to know what the machine does before you know what your code does: **high-frequency trading** and **critical embedded systems**.

- I read philosophy, and built [ubermenschs.com](https://ubermenschs.com) to practice it every day
- Online Portfolio: [arthurkantor.com](https://arthurkantor.com)
- I'm currently based in Cluj-Napoca, Romania.

# Projects

### <a href="https://arthurkantor.com"><img src="assets/ursa-major.svg" width="44" align="center" alt="Ursa Major"> Online portfolio</a>

My projects, awards and CV on one page, under a night sky whose constellations draw themselves as you scroll: [arthurkantor.com](https://arthurkantor.com).

### <a href="https://github.com/kantorarthur/AGENTCode-IDE"><img src="assets/orion.svg" width="44" align="center" alt="Orion"> AGENTCode IDE (C++23, Rust, Tauri, React, TypeScript)</a>

An open-source, AI agent-friendly desktop IDE. Run coding agents on **open-source models** (Qwen, DeepSeek, Llama) through Ollama, LM Studio or OpenCode, and **watch their workflow** step by step.

<p align="center">
  <a href="https://github.com/kantorarthur/AGENTCode-IDE"><img src="assets/agentcode.webp" width="600" alt="AGENTCode: five agents on one project, the Reviewer's chat with the files it changed, and every agent's status on the right"></a>
</p>

- **Very easy to use:** deploy an agent, give it a task, read its diff and accept it
- **Every agent in its own git worktree:** agents never touch each other's files or yours
- **Checked before you accept:** an agent's changes are built and tested first

[Code](https://github.com/kantorarthur/AGENTCode-IDE) · [agentcode.win](https://agentcode.win)

###  <a href="https://github.com/kantorarthur/Monte_Carlo_Implied_Volatility_Estimator"><img src="assets/libra.svg" width="44" align="center" alt="Libra"> Implied Volatility Estimator (C++26 using Monte Carlo simulation)

When you buy a call option, its price implies a volatility that nobody shows you. This multithreaded C++26 program estimates it with Monte Carlo simulation, in about **0.037 seconds per contract**.

<p align="center">
  <a href="https://github.com/kantorarthur/Monte_Carlo_Implied_Volatility_Estimator"><img src="assets/implied-volatility.svg" width="600" alt="The program raises volatility in steps of 0.05, steps back by 0.01, and stops within 0.15 of the contract price. Median runtime: 60.3 ms with 4 threads, 41.8 ms with 10 pinned threads, 37.5 ms with 10 threads."></a>
</p>


- **No shared generator state:** every thread owns a `std::philox4x32` generator with its own seed
- **No locks:** each thread writes its payoff sum to its own slot
- **Measured:** my simple core pinning made it slower (41.8 ms against 37.5 ms), so I left it out

[Code](https://github.com/kantorarthur/Monte_Carlo_Implied_Volatility_Estimator) · [My study notes on Black-Scholes and Monte Carlo (in Romanian)](https://github.com/kantorarthur/Monte_Carlo_Black_Scholes_Study_Papers)

## More projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><img src="assets/pleiades.svg" width="40" align="center" alt="Pleiades"> <a href="https://github.com/kantorarthur/alexa_plus_errand_crew_six_agentic_AI_workflow">Errand Crew</a></h3>
      <p><a href="https://github.com/kantorarthur/alexa_plus_errand_crew_six_agentic_AI_workflow"><img src="assets/errand-crew.webp" width="280" alt="Errand Crew checking four shops in parallel"></a></p>
      <p>Amazon Developer Hackathon entry. You ask for a product out loud; a planner, four shop agents and a judge find the cheapest one across four Romanian shops.</p>
      <p>About <b>$0.01</b> per search, <b>91</b> automated tests. <a href="https://www.youtube.com/watch?v=wEPq4M-xuaM">Watch the demo</a></p>
      <p><code>Python</code> <code>asyncio</code> <code>FastMCP</code> <code>Anthropic API</code> <code>Kernel.sh</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><img src="assets/gemini.svg" width="40" align="center" alt="Gemini"> <a href="https://github.com/kantorarthur/Cache_Controller_with_Snoopy_Coherence_for_a_Dual-Core_System_VHDL">Dual-core cache controller</a></h3>
      <p><a href="https://github.com/kantorarthur/Cache_Controller_with_Snoopy_Coherence_for_a_Dual-Core_System_VHDL"><img src="assets/cache-viewer.webp" width="280" alt="The step-by-step viewer: two cores, their caches and the shared bus"></a></p>
      <p>Two cores with private write-back caches, kept consistent by the MSI snoopy protocol. It runs on a Basys 3 FPGA and has a step-by-step viewer.</p>
      <p><b>7 scenarios</b> in a self-checking testbench.</p>
      <p><code>VHDL</code> <code>Vivado</code> <code>C++17</code> <code>Dear ImGui</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><img src="assets/lyra.svg" width="40" align="center" alt="Lyra"> <a href="https://github.com/kantorarthur/rime_of_the_ancient_mariner_game">The Rime of the Ancient Mariner</a></h3>
      <p><a href="https://www.youtube.com/watch?v=5DbbJfZq_Qg"><img src="assets/mariner.webp" width="280" alt="The mariner's ship in a night storm, with the lighthouse beam behind it"></a></p>
      <p>Iron Maiden's song led me to Coleridge's poem, and the poem became my university graphics project: a story-driven 3D game.</p>
      <p>Gerstner waves, shadow mapping, a volumetric lighthouse beam, skeletal animation. <a href="https://www.youtube.com/watch?v=5DbbJfZq_Qg">Watch the gameplay</a></p>
      <p><code>C++17</code> <code>OpenGL 4.1</code> <code>GLSL</code> <code>Blender</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><img src="assets/cassiopeia.svg" width="40" align="center" alt="Cassiopeia"> <a href="https://github.com/kantorarthur/MIPS32_CPU">MIPS32 processor</a></h3>
      <p><a href="https://github.com/kantorarthur/MIPS32_CPU"><img src="assets/mips-datapath.webp" width="280" alt="Datapath of the pipelined MIPS32 processor"></a></p>
      <p>A 32-bit processor in two versions, single-cycle and 5-stage pipeline, with a demo program written in its own instruction set.</p>
      <p>Developed and tested on a <b>Nexys A7</b> board.</p>
      <p><code>VHDL</code> <code>Vivado</code> <code>FPGA</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><img src="assets/aquila.svg" width="40" align="center" alt="Aquila"> <a href="https://ubermenschs.com">ubermenschs.com</a></h3>
      <p><a href="https://ubermenschs.com"><img src="assets/philosophers.webp" width="280" alt="Painting of two philosophers with their books"></a></p>
      <p>A web app for daily philosophical practice: a C++20 REST API on Redis and a React + TypeScript frontend.</p>
      <p><b>93 / 117 / 135 ms</b> at p50 / p95 / p99, over 1,000 HTTPS requests from Romania to Frankfurt, each on a new TLS connection.</p>
      <p><code>C++20</code> <code>Crow</code> <code>Redis</code> <code>React</code> <code>TypeScript</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><img src="assets/hydra.svg" width="40" align="center" alt="Hydra"> <a href="https://github.com/kantorarthur/clients-queue-simulation-application">Queue management simulation</a></h3>
      <p>A supermarket checkout, simulated live. Every queue runs on its own thread, and clients go to the shortest queue or the shortest wait.</p>
      <p><code>Java</code> <code>Multithreading</code> <code>Swing</code></p>
    </td>
  </tr>
</table>

## Tech stack

| Main languages | C++ (11, 14, 17, 20, 23, 26), C, Python, VHDL |
|---|---|
| **Also** | Java, SQL, x86 Assembly |
| **Build and test** | CMake, GCC 16.1, Google Test, Docker, Git, Linux |
| **Backend and network** | REST APIs, HTTP, TCP/IP, UDP, Redis, Render |
| **AI** | Anthropic API, Kernel API, Claude Code, Local Models such as QWEN |
| **Editors and hardware** | Neovim, VS Code, IntelliJ, Vivado |

## Get in touch
[kantorarthur222@gmail.com](mailto:kantorarthur222@gmail.com) or [LinkedIn](https://www.linkedin.com/in/arthurkantor/).
