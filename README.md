<p align="center">
  <img src="dark_mode.svg" width="100%" alt="ASCII portrait of Utkarsh Raj with GitHub stats">
</p>

<p align="center">
  <a href="https://utkarshraj.app"><img src="header.svg" width="100%" alt="Utkarsh Raj, CSE student, VIT Vellore 2028"></a>
</p>

<p align="center">
  Third-year B.Tech CSE student at VIT Vellore (class of 2028), <b>looking for a software internship</b>.<br>
  I build web apps, database systems and computer vision projects.
</p>

<p align="center">
  <a href="https://utkarshraj.app"><img src="https://img.shields.io/badge/Portfolio-utkarshraj.app-1f7a54?style=flat-square&labelColor=19221b" alt="Portfolio"></a>
  <a href="https://utkarshraj.app/Utkarsh_Raj_Resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-1f7a54?style=flat-square&labelColor=19221b" alt="Resume"></a>
  <a href="https://www.linkedin.com/in/utkarshsingh9508"><img src="https://img.shields.io/badge/LinkedIn-utkarshsingh9508-1f7a54?style=flat-square&labelColor=19221b" alt="LinkedIn"></a>
  <a href="mailto:utkarshsingh9449@gmail.com"><img src="https://img.shields.io/badge/Email-utkarshsingh9449-1f7a54?style=flat-square&labelColor=19221b" alt="Email"></a>
</p>

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/utkarsh9508/LibraryManagementSystem"><img src="https://raw.githubusercontent.com/utkarsh9508/utkarsh-portfolio/main/src/assets/project-library.webp" alt="Library system dashboard with loans, fines and the SQL behind the page"></a>
      <h3><a href="https://github.com/utkarsh9508/LibraryManagementSystem">Library Management System</a></h3>
      <p>A library app where the database enforces the lending rules, so two librarians can't issue the same copy.</p>
      <p><b>13 tables · 13 triggers · 94 automated checks</b></p>
      <p><code>Flask</code> <code>MySQL</code> <code>SQLite</code> · Solo</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/harshvgolhani/Compiler-Design-Project"><img src="https://raw.githubusercontent.com/utkarsh9508/utkarsh-portfolio/main/src/assets/project-sheetguard.webp" alt="SheetGuard dependency graph with spreadsheet errors outlined"></a>
      <h3><a href="https://github.com/harshvgolhani/Compiler-Design-Project">SheetGuard</a></h3>
      <p>A Google Sheets add-on that checks formulas the way a compiler checks code, then explains the bugs.</p>
      <p><b>131 automated tests · 5 execution engines</b></p>
      <p><code>Python</code> <code>JavaScript</code> <code>Apps Script</code> · Team of 3</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/utkarsh9508/human-activity-recognition"><img src="https://raw.githubusercontent.com/utkarsh9508/utkarsh-portfolio/main/src/assets/project-activity.webp" alt="Stick figures doing a jumping jack, drawn from synthetic motion data"></a>
      <h3><a href="https://github.com/utkarsh9508/human-activity-recognition">Human Activity Recognition</a></h3>
      <p>A webcam pipeline that trains graph neural networks on body movement, with a coach that counts reps.</p>
      <p><b>33 body joints · 8 activities · 3 models to compare</b></p>
      <p><code>PyTorch</code> <code>MediaPipe</code> <code>OpenCV</code> · Solo</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/utkarsh9508/thermal-person-detection"><img src="https://raw.githubusercontent.com/utkarsh9508/utkarsh-portfolio/main/src/assets/project-thermal.webp" alt="Simulated heat image with two warm shapes outlined"></a>
      <h3><a href="https://github.com/utkarsh9508/thermal-person-detection">Thermal Person Detection</a></h3>
      <p>Finds people and estimates their distance from a heat sensor, so it works without light.</p>
      <p><b>32×24 sensor · results over UART every 2 seconds</b></p>
      <p><code>Python</code> <code>OpenCV</code> <code>Raspberry Pi</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/utkarsh9508/SpectraMPMC"><img src="https://raw.githubusercontent.com/utkarsh9508/SpectraMPMC/main/server/public/spectra.jpg" width="230" alt="Spectra smartwatch logo"></a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/utkarsh9508/SpectraMPMC">Spectra Smartwatch</a></h3>
      <p>An ESP8266 smartwatch that sends its readings to a web dashboard, where an AI assistant answers questions about them.</p>
      <p><b>New readings every second · typed or spoken questions</b></p>
      <p><code>Arduino C++</code> <code>Node.js</code> <code>Gemini API</code> · Team of 2</p>
    </td>
  </tr>
</table>

<br>

<details>
<summary><b>How I solved the hard parts</b></summary>

- **Library, double-issued books:** a stored procedure checks every rule in one transaction, locking the member and the free copies with `SELECT ... FOR UPDATE`. The app's MySQL user can't write loans directly.
- **SheetGuard, circular references:** a dependency graph finds cycles with Tarjan's algorithm and orders recalculation with a topological sort. Tests check that five execution engines give the same results.
- **Activity recognition, ambiguous poses:** one pose can belong to several actions, so an ST-GCN learns movement over time, with a CNN-LSTM baseline to compare against. Accuracy results aren't published yet.

</details>

## Tech stack

<table>
  <tr>
    <td><b>Languages</b></td>
    <td><img src="https://skillicons.dev/icons?i=python,js,cpp,java,c" alt="Python, JavaScript, C++, Java, C"></td>
  </tr>
  <tr>
    <td><b>Web</b></td>
    <td><img src="https://skillicons.dev/icons?i=react,html,css,tailwind,nodejs,flask" alt="React, HTML, CSS, Tailwind CSS, Node.js, Flask"></td>
  </tr>
  <tr>
    <td><b>Databases</b></td>
    <td><img src="https://skillicons.dev/icons?i=mysql,sqlite" alt="MySQL, SQLite"></td>
  </tr>
  <tr>
    <td><b>Machine learning and vision</b></td>
    <td><img src="https://skillicons.dev/icons?i=pytorch,opencv" alt="PyTorch, OpenCV"></td>
  </tr>
  <tr>
    <td><b>Hardware and tools</b></td>
    <td><img src="https://skillicons.dev/icons?i=raspberrypi,arduino,git,github,vscode" alt="Raspberry Pi, Arduino, Git, GitHub, VS Code"></td>
  </tr>
</table>

<p>
  <img src="https://github-readme-stats.shion.dev/api/top-langs/?username=utkarsh9508&layout=compact&langs_count=6&hide_border=true&bg_color=0f1713&title_color=7fcfa3&text_color=e8ece8" alt="Languages used most in my repositories">
</p>

**Fundamentals:** data structures and algorithms, DBMS, operating systems, computer networks, OOP

Currently practising DSA and learning cloud computing.

## Beyond code

- **5th place, HackBattle** (IEEE-CS, graVITas'26)
- **Board Member / Co-Secretary, The WhiteHats Club:** helping run CTFs, hackathons and coding sessions
