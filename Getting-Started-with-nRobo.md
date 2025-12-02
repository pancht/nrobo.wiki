<h1 align="center">🤖 nrobo</h1>
<h3 align="center">NextGen Test Automation Framework – YAML-Driven, Pytest-Powered, CI-Ready</h3>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.8%2B-blue.svg" alt="Python Versions">
  <img src="https://img.shields.io/pypi/v/nrobo.svg" alt="PyPI version">
  <img src="https://img.shields.io/github/license/pancht/nrobo.svg" alt="MIT License">
  <img src="https://img.shields.io/badge/pytest-compatible-brightgreen.svg" alt="Pytest Compatible">
  <img src="https://img.shields.io/badge/built%20with-love-red.svg" alt="Built with love">
</p>

---

<p align="center">
  🔍 <b>nrobo</b> is a modern test automation framework designed for fast authoring, clean architecture, and rich reporting.<br>
  It brings the power of <code>pytest</code> with a plug-and-play YAML interface, ideal for automation engineers and QA teams.<br>
  ✅ Scalable • 🧩 Modular • 🧪 Reliable • 🧠 Easy to Extend
</p>

---

<h1 data-start="208" data-end="239">🚀 Getting Started with nRobo</h1>
<p data-start="241" data-end="417">Welcome to <strong data-start="252" data-end="261">nRobo</strong> – a Smart Test Runner built on top of Pytest, designed to help you create and run automated tests with a standardized project structure and rich reporting.</p>
<p data-start="419" data-end="493">This guide will help you set up and run your first test suite using nRobo.</p>
<hr data-start="495" data-end="498">
<h2 data-start="500" data-end="519">🧱 Prerequisites</h2>
<ul data-start="521" data-end="677">
<li data-start="521" data-end="538">
<p data-start="523" data-end="538">Python <strong data-start="530" data-end="538">>=3.10</strong></p>
</li>
<li data-start="539" data-end="623">
<p data-start="541" data-end="623"><a data-start="541" data-end="577" class="decorated-link cursor-pointer" rel="noopener" target="_new">pipx<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a> <em data-start="578" data-end="614">(recommended for global CLI tools)</em> or <code data-start="618" data-end="623">pip</code></p>
</li>
<li data-start="624" data-end="677">
<p data-start="626" data-end="677">Chrome / Firefox / Edge browser (for browser tests)</p>
</li>
</ul>

<hr data-start="679" data-end="682">
<h2 data-start="684" data-end="702">📦 Installation</h2>
<p data-start="704" data-end="737">Install nRobo globally using pip:</p>
<pre class="overflow-visible!" data-start="739" data-end="768"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip install nrobo
</span></span></code></div></div></pre>
<p data-start="770" data-end="851">Or install in an isolated environment using <a data-start="814" data-end="850" class="decorated-link cursor-pointer" rel="noopener" target="_new">pipx<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a>:</p>
<pre class="overflow-visible!" data-start="853" data-end="883"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pipx install nrobo
</span></span></code></div></div></pre>
<hr data-start="885" data-end="888">
<h2 data-start="890" data-end="920">🏁 Initialize a New Project</h2>
<p data-start="922" data-end="980">Run the following command to scaffold a new nRobo project:</p>
<pre class="overflow-visible!" data-start="982" data-end="1021"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>nrobo init --app my_project
</span></span></code></div></div></pre>
<p data-start="1023" data-end="1114">This will create a standardized project structure with sample test files and configuration.</p>
<p data-start="1116" data-end="1180">✅ Once done, you’ll see a message confirming the initialization.</p>
<hr data-start="1182" data-end="1185">
<h2 data-start="1187" data-end="1210">📁 Project Structure</h2>
<p data-start="1212" data-end="1251">Here’s a snapshot of what gets created:</p>
<pre class="overflow-visible!" data-start="1253" data-end="1487"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>my_project/
├── tests/
│   └── test_sample.py
├── suites/
│   └── sample_suite.yml
├── configs/
│   └── .env
├── common/
│   ├── helpers/
│   └── utils/
└── project_structure.md   ← 📘 </span><span><span class="hljs-keyword">Start</span></span><span> here </span><span><span class="hljs-keyword">to</span></span><span> understand the layout
</span></span></code></div></div></pre>
<p data-start="1489" data-end="1586">📘 Make sure to read through <code data-start="1518" data-end="1540">project_structure.md</code> to understand how the framework is organized.</p>
<hr data-start="1588" data-end="1591">
<h2 data-start="1593" data-end="1612">🧪 Running Tests</h2>
<p data-start="1614" data-end="1654">To run your tests using a defined suite:</p>
<pre class="overflow-visible!" data-start="1656" data-end="1694"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>nrobo --suite sample_suite
</span></span></code></div></div></pre>
<p data-start="1696" data-end="1741">You can also specify additional options like:</p>
<pre class="overflow-visible!" data-start="1743" data-end="1828"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>nrobo --suite smoke_suite regression_suite --browser chrome --no-headless
</span></span></code></div></div></pre>
<hr data-start="1830" data-end="1833">
<h2 data-start="1835" data-end="1850">📊 Reporting</h2>
<p data-start="1852" data-end="1882">nRobo automatically generates:</p>
<ul data-start="1884" data-end="2009">
<li data-start="1884" data-end="1918">
<p data-start="1886" data-end="1918">✅ <strong data-start="1888" data-end="1904">Test Summary</strong> (in terminal)</p>
</li>
<li data-start="1919" data-end="1970">
<p data-start="1921" data-end="1970">📄 <strong data-start="1924" data-end="1939">HTML Report</strong> (<code data-start="1941" data-end="1969">test_artifacts/html_report</code>)</p>
</li>
<li data-start="1971" data-end="2009">
<p data-start="1973" data-end="2009">🧪 <strong data-start="1976" data-end="1993">Allure Report</strong> (if configured)</p>
</li>
</ul>
<hr data-start="2011" data-end="2014">
<h2 data-start="2016" data-end="2039">🛠️ Useful CLI Flags</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Flag | Description
-- | --
--init | Initializes the project with starter files
--suite | One or more YAML suite files to run
--browser | Browser to use (chrome, firefox, edge, etc.)
--no-headless | Run in headed mode
--debug | Print verbose logs
--coverage | Generate coverage report
clean | Clean test_artifacts directory
--version | Show installed version

</div></div>
<hr data-start="2723" data-end="2726">
<h2 data-start="2728" data-end="2742">🧹 Clean Up</h2>
<p data-start="2744" data-end="2771">To clean up test artifacts:</p>
<pre class="overflow-visible!" data-start="2773" data-end="2796"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>nrobo clean
</span></span></code></div></div></pre>
<hr data-start="2798" data-end="2801">
<h2 data-start="2803" data-end="2819">📚 Learn More</h2>
<ul data-start="2821" data-end="2955">
<li data-start="2821" data-end="2860">
<p data-start="2823" data-end="2860"><a data-start="2823" data-end="2860" class="decorated-link cursor-pointer" rel="noopener">Writing Suites<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="2861" data-end="2906">
<p data-start="2863" data-end="2906"><a data-start="2863" data-end="2906" class="decorated-link cursor-pointer" rel="noopener">Project Structure<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="2907" data-end="2955">
<p data-start="2909" data-end="2955"><a data-start="2909" data-end="2955" class="decorated-link cursor-pointer" rel="noopener">Advanced Configuration<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
</ul>
<hr data-start="2957" data-end="2960">
<p data-start="2962" data-end="3060">Have questions? <a data-start="2978" data-end="3037" class="decorated-link cursor-pointer" rel="noopener" target="_new">Create an issue<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a> or join the community!</p>
<p data-start="3062" data-end="3078">Happy Testing 🚀</p>
