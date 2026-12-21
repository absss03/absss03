<div align="center">

<!-- Day / Night pixel art autumn mountain banner -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-night.gif" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-day.gif" />
  <img width="100%" src="assets/banner-night.gif" alt="Autumn mountain pixel art landscape" />
</picture>

<h1>Abigail Barbieri</h1>
<p><sub>Ingeniería en Computación · Robótica · Sistemas Embebidos · Hardware</sub></p>

<!-- Animated typing subtitle -->
<a href="https://github.com/absss03">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&duration=3200&pause=1000&color=E59A38&center=true&vCenter=true&width=760&lines=Rob%C3%B3tica+Aut%C3%B3noma+%C2%B7+ROS+2+%26+micro-ROS;Sistemas+Embebidos+%C2%B7+ESP32+%C2%B7+FreeRTOS+%C2%B7+C%2FC%2B%2B+%C2%B7+Rust;Physical+AI+%C2%B7+Edge+AI+%C2%B7+Hardware+en+el+mundo+real;Del+c%C3%B3digo+y+el+silicio+al+prototipo+f%C3%ADsico" alt="Typing SVG" />
</a>

<br/>

<!-- Quick contact & profile badges -->
<a href="https://www.linkedin.com/in/abigailbarbieri">
  <img src="https://img.shields.io/badge/LinkedIn-1e3a5f?style=flat-square" alt="LinkedIn" />
</a>
<a href="mailto:barbieriabigailok@gmail.com">
  <img src="https://img.shields.io/badge/Email-barbieriabigailok%40gmail.com-b84a1f?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
</a>
<img src="https://img.shields.io/badge/Bariloche%2C%20Argentina-0f1c33?style=flat-square" alt="Location" />
<img src="https://img.shields.io/badge/Ingl%C3%A9s-C2%20(Cambridge)-2e6152?style=flat-square" alt="English C2" />

</div>

---

### <img src="assets/icons/wave.png" width="20" height="20" align="absmiddle" alt="" /> &nbsp;Sobre mí

Soy **Abigail**, estudiante avanzada (5.º año) de **Ingeniería en Computación** en la **Universidad Nacional de Río Negro** (Bariloche, Argentina).

Busco construir un perfil de ingeniería **multidisciplinario y "todo terreno"**, capaz de atravesar distintas etapas de un desarrollo para llevar una idea **desde el código y el silicio hasta hardware real funcionando en el mundo físico**.

- <img src="assets/icons/bot.png" width="16" height="16" align="absmiddle" alt="" /> **Base actual:** robótica autónoma (**ROS 2**, **Gazebo**, **RViz**, **micro-ROS**) y sistemas embebidos de bajo nivel (**ESP32**, **FreeRTOS**, **C/C++**).
- <img src="assets/icons/cpu.png" width="16" height="16" align="absmiddle" alt="" /> **Hardware digital:** diseño en **Verilog** y **VHDL**, y formación en verificación funcional con **SystemVerilog** y **UVM**.
- <img src="assets/icons/compass.png" width="16" height="16" align="absmiddle" alt="" /> **Hacia dónde voy:** profundizar en **electrónica**, **mecánica** y **diseño 3D/CAD**, junto con **Rust**, **STM32 / RP2350**, **Edge AI** y **Physical AI**, para participar en la fabricación, integración, puesta a punto y puesta en marcha de robots y dispositivos reales.
- <img src="assets/icons/target.png" width="16" height="16" align="absmiddle" alt="" /> **Lo que me mueve:** estar cerca del producto final y ver los proyectos materializados en algo tangible.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/roadmap-night.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/roadmap-day.png" />
    <img width="100%" src="assets/roadmap-night.png" alt="Del silicio al mundo real — notas post-it" />
  </picture>
</div>

---

### <img src="assets/icons/rocket.png" width="20" height="20" align="absmiddle" alt="" /> &nbsp;Proyectos destacados

| Proyecto | Área | Descripción | Stack |
| :--- | :--- | :--- | :--- |
| **[`caid_bot_firmware`](https://github.com/absss03/caid_bot_firmware)** | Embebidos · Control | Firmware **dual-core** para ESP32: *Core 0* gestiona comunicaciones **micro-ROS** por Wi-Fi y *Core 1* ejecuta el lazo de control **PID**, sincronizados con mutex y colas de FreeRTOS. Drivers propios para PWM (`LEDC`), encoders (`PCNT`), servos y ultrasonido. | `C` `ESP-IDF` `FreeRTOS` `micro-ROS` |
| **[`tp2-ros2-packages`](https://github.com/absss03/tp2-ros2-packages)** | Robótica Autónoma | Navegación autónoma en laberinto sobre **ROS 2 Jazzy**, Gazebo Harmonic y RViz2. Incluye fusión sensorial con **EKF** (`robot_localization`: odometría de ruedas + IMU), grilla de ocupación y lógica *wall-following*. | `ROS 2` `Python` `Gazebo` `EKF` |
| **[`potenciometro`](https://github.com/absss03/potenciometro)** | micro-ROS · IoT | TP integrador (Fundación Fulgor): nodo **micro-ROS** en ESP32 que muestrea un potenciómetro por ADC y publica posición y voltaje por Wi-Fi hacia ROS 2, con monitor en Python y logging a CSV. | `C` `ESP32` `micro-ROS` `Python` |
| **[`verilog`](https://github.com/absss03/verilog)** | Diseño Digital | Colección de módulos en Verilog (ALU, sumadores, contadores, FSMs) culminando en la **memoria de programa de un procesador monociclo tipo RISC-V**, unidad de control y cargador dinámico de instrucciones en C. | `Verilog` `C` `RISC-V` |
| **[`vhdl`](https://github.com/absss03/vhdl)** | Diseño Digital | Implementaciones y testbenches de circuitos combinacionales y secuenciales en VHDL para laboratorio universitario. | `VHDL` `Testbenches` |
| **[`resistron`](https://github.com/absss03/resistron)** | Edge AI · Electrónica | Clasificador de resistencias en tiempo real a partir de cámara usando **TensorFlow.js** directamente en el navegador. | `TensorFlow.js` `HTML/JS` |
| **[`investigacion-computacion-cuantica`](https://github.com/absss03/investigacion-computacion-cuantica)** | Investigación | Estudio de **estados de Bell** comparando simulación vs. ejecución en hardware cuántico real. | `Python` `Jupyter` |

---

### <img src="assets/icons/briefcase.png" width="20" height="20" align="absmiddle" alt="" /> &nbsp;Experiencia y recorrido

<table>
  <tr>
    <td valign="top" width="50%">
      <img src="assets/icons/satellite.png" width="16" height="16" align="absmiddle" alt="" /> <strong>INVAP</strong><br/>
      <sub>Pasante de Ingeniería en Computación · <i>Jul 2025 – Presente</i></sub>
      <ul>
        <li>Modelado de procesos de ingeniería complejos con notación <b>BPMN</b>.</li>
        <li>Desarrollo de aplicaciones internas en <b>Python</b> para necesidades técnicas específicas.</li>
        <li>Investigación en <b>automatización de diseño CAD mecánico</b> asistida por IA.</li>
      </ul>
    </td>
    <td valign="top" width="50%">
      <img src="assets/icons/bot.png" width="16" height="16" align="absmiddle" alt="" /> <strong>Fundación Fulgor</strong><br/>
      <sub>Becaria de Grado en Robótica · <i>May 2025 – Presente</i></sub>
      <ul>
        <li>Formación en sistemas embebidos, acondicionamiento de señales y teoría de control (UTN FRC).</li>
        <li>Simulaciones de navegación autónoma integrando sensores y actuadores en <b>ROS 2</b>, Gazebo y RViz.</li>
        <li>Formación continua en verificación funcional de hardware (<b>SystemVerilog / UVM</b>).</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">
      <img src="assets/icons/rocket.png" width="16" height="16" align="absmiddle" alt="" /> <strong>Desafío CANSAT 2026 (UNRN)</strong><br/>
      <sub>Taller práctico de microsatélites · <i>Actualidad</i></sub>
      <ul>
        <li>Participación activa en el diseño, manufactura y ensamblaje de un microsatélite.</li>
        <li>Formación teórico-práctica en cohetería amateur, construcción y ensayos.</li>
      </ul>
    </td>
    <td valign="top" width="50%">
      <img src="assets/icons/wrench.png" width="16" height="16" align="absmiddle" alt="" /> <strong>Docencia &amp; Soporte Técnico</strong><br/>
      <sub>Esc. Técnica Los Andes · Devekids · Mexicano Café</sub>
      <ul>
        <li>Clases prácticas de programación (<b>C</b>, Python) y proyectos con <b>Arduino</b> y Tinkercad.</li>
        <li>Instalación de red (<b>Starlink / Ethernet</b>) y troubleshooting técnico in-situ y remoto.</li>
      </ul>
    </td>
  </tr>
</table>

---

### <img src="assets/icons/toolbox.png" width="20" height="20" align="absmiddle" alt="" /> &nbsp;Stack técnico

**Robótica &amp; Simulación**
<p>
  <img alt="ROS 2" src="https://img.shields.io/badge/-ROS_2-22314E?style=flat-square&logo=ros&logoColor=white" />
  <img alt="micro-ROS" src="https://img.shields.io/badge/-micro--ROS-00979D?style=flat-square&logo=ros&logoColor=white" />
  <img alt="Gazebo" src="https://img.shields.io/badge/-Gazebo-F58113?style=flat-square" />
  <img alt="RViz2" src="https://img.shields.io/badge/-RViz2-3B5998?style=flat-square" />
</p>

**Sistemas Embebidos &amp; Hardware**
<p>
  <img alt="ESP32" src="https://img.shields.io/badge/-ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" />
  <img alt="ESP-IDF" src="https://img.shields.io/badge/-ESP--IDF-C62828?style=flat-square&logo=espressif&logoColor=white" />
  <img alt="STM32" src="https://img.shields.io/badge/-STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" />
  <img alt="RP2350" src="https://img.shields.io/badge/-RP2350-C51A4A?style=flat-square&logo=raspberrypi&logoColor=white" />
  <img alt="Raspberry Pi" src="https://img.shields.io/badge/-Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white" />
  <img alt="Arduino" src="https://img.shields.io/badge/-Arduino-00878F?style=flat-square&logo=arduino&logoColor=white" />
  <img alt="Proteus" src="https://img.shields.io/badge/-Proteus-1E56A0?style=flat-square" />
  <img alt="Altium" src="https://img.shields.io/badge/-Altium-A5915F?style=flat-square" />
  <img alt="CMake" src="https://img.shields.io/badge/-CMake-064F8C?style=flat-square&logo=cmake&logoColor=white" />
  <img alt="Simulink" src="https://img.shields.io/badge/-Simulink-D95319?style=flat-square" />
  <img alt="FreeRTOS" src="https://img.shields.io/badge/-FreeRTOS-4A90D9?style=flat-square" />
</p>

**Diseño &amp; Verificación Digital**
<p>
  <img alt="Verilog" src="https://img.shields.io/badge/-Verilog-2E6152?style=flat-square" />
  <img alt="VHDL" src="https://img.shields.io/badge/-VHDL-1E4D40?style=flat-square" />
  <img alt="SystemVerilog" src="https://img.shields.io/badge/-SystemVerilog-3D5A80?style=flat-square" />
  <img alt="UVM" src="https://img.shields.io/badge/-UVM-4F6F91?style=flat-square" />
  <img alt="Vivado" src="https://img.shields.io/badge/-Vivado-E01933?style=flat-square&logo=amd&logoColor=white" />
  <img alt="RISC-V" src="https://img.shields.io/badge/-RISC--V-283272?style=flat-square&logo=riscv&logoColor=white" />
</p>

**Diseño 3D, CAD &amp; Manufactura**
<p>
  <img alt="Siemens NX" src="https://img.shields.io/badge/-Siemens_NX-009999?style=flat-square&logo=siemens&logoColor=white" />
  <img alt="Fusion 360" src="https://img.shields.io/badge/-Fusion_360-0696D7?style=flat-square&logo=autodesk&logoColor=white" />
  <img alt="UltiMaker Cura" src="https://img.shields.io/badge/-UltiMaker_Cura-1565C0?style=flat-square" />
</p>

**Lenguajes**
<p>
  <img alt="C" src="https://img.shields.io/badge/-C-A8B9CC?style=flat-square&logo=c&logoColor=1c2433" />
  <img alt="C++" src="https://img.shields.io/badge/-C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
  <img alt="Rust" src="https://img.shields.io/badge/-Rust-CE422B?style=flat-square&logo=rust&logoColor=white" />
  <img alt="Python" src="https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="Java" src="https://img.shields.io/badge/-Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img alt="Bash" src="https://img.shields.io/badge/-Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" />
  <img alt="PowerShell" src="https://img.shields.io/badge/-PowerShell-5391FE?style=flat-square" />
</p>

**IA &amp; Herramientas**
<p>
  <img alt="Ollama" src="https://img.shields.io/badge/-Ollama-334155?style=flat-square&logo=ollama&logoColor=white" />
  <img alt="MCP" src="https://img.shields.io/badge/-MCP-1f2937?style=flat-square&logo=modelcontextprotocol&logoColor=white" />
  <img alt="Jupyter" src="https://img.shields.io/badge/-Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" />
  <img alt="Linux" src="https://img.shields.io/badge/-Linux-E9A825?style=flat-square&logo=linux&logoColor=1c2433" />
  <img alt="Git" src="https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white" />
  <img alt="VS Code" src="https://img.shields.io/badge/-VS_Code-007ACC?style=flat-square" />
  <img alt="TensorFlow.js" src="https://img.shields.io/badge/-TensorFlow.js-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" />
</p>

<br/>

<div align="center">
  <table>
    <tr>
      <td align="center" width="38%">
        <img src="koi/koi.gif" width="210" alt="Mi koi diario" /><br/>
        <sub>Mi koi <i>asagi</i> diario — generado vía GitHub Actions</sub>
      </td>
      <td valign="middle" width="62%">
        <h4><img src="assets/icons/leaf.png" width="18" height="18" align="absmiddle" alt="" /> &nbsp;Ahora mismo estoy profundizando en...</h4>
        <ul>
          <li><b>Physical AI &amp; Edge AI:</b> llevar modelos livianos al borde e integrarlos con sensores y actuadores reales.</li>
          <li><b>Embebidos modernos:</b> consolidar <b>Rust</b>, <b>STM32</b> y <b>RP2350</b> junto a ESP32 / FreeRTOS.</li>
          <li><b>Electrónica, mecánica y diseño 3D/CAD:</b> pasar del esquemático y la pieza impresa al robot ensamblado.</li>
          <li><b>Verificación digital:</b> <b>SystemVerilog</b> y metodología <b>UVM</b>.</li>
        </ul>
      </td>
    </tr>
  </table>
</div>

<br/>

<!-- Matching day / night pixel art autumn footer -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-night.png" />
  <source media="(prefers-color-scheme: light)" srcset="assets/footer-day.png" />
  <img width="100%" src="assets/footer-night.png" alt="Autumn treeline pixel art footer" />
</picture>
