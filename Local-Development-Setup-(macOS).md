<h1 align="center">🤖 nrobo</h1>
<h3 align="center">NextGen Test Automation Framework – YAML-Driven, Pytest-Powered, CI-Ready</h3>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.8%2B-blue.svg" alt="Python Versions">
  <img src="https://img.shields.io/pypi/v/nrobo.svg" alt="PyPI version">
  <img src="https://img.shields.io/github/license/pancht/nrobo.svg" alt="MIT License">
  <img src="https://img.shields.io/badge/pytest-compatible-brightgreen.svg" alt="Pytest Compatible">
  <img src="https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white" alt="Pre-commit Enabled">
</p>

<hr>

<h2>🚀 Features</h2>
<ul>
  <li><b>PyTest-Powered Engine</b> – built on the robust Pytest foundation</li>
  <li><b>Modular Architecture</b> – decoupled loader, executor, and reporter components</li>
  <li><b>YAML-Based Test Suites</b> – easy to read and write tests</li>
  <li><b>Browser Automation</b> – Chrome, Firefox, Edge, Grid support via Selenium</li>
  <li><b>Allure + HTML Reporting</b> – built-in with screenshots and logs</li>
  <li><b>Data-Driven Testing</b> – reuse test logic across datasets</li>
  <li><b>Security Scanned</b> – integrates Bandit and pip-audit</li>
  <li><b>CI/CD Friendly</b> – ready for GitHub Actions pipelines</li>
</ul>

<hr>

<h2>🔧 Local Development Setup (macOS)</h2>

<ol>
  <li><b>Clone the Repository</b><br>
    <code>git clone https://github.com/pancht/nrobo.git</code><br>
    <code>cd nrobo</code>
  </li>

  <li><b>Create a Virtual Environment</b><br>
    <code>python3 -m venv venv</code><br>
    <code>source venv/bin/activate</code>
  </li>

  <li><b>Install Dependencies</b><br>
    <code>pip install -r requirements.txt</code><br>
    <code>pip install -e .</code> <small>(for editable dev)</small>
  </li>

  <li><b>Install Dev Tools & Pre-commit</b><br>
    <code>pip install pre-commit</code><br>
    <code>pre-commit install</code>
    <p>Pre-commit will auto-format and lint your code on every commit ✅</p>
    <code>pre-commit run --all-files</code>
  </li>

  <li><b>Install Allure CLI (for reports)</b><br>
    <code>brew install allure</code><br>
    <code>allure --version</code>
  </li>
</ol>

<hr>

<h2>🧪 Run Tests</h2>

<p>Via Pytest:</p>
<code>pytest --nrobo-suite=suites/sample_login.yaml</code>

<p>Or via CLI:</p>
<code>nrobo run --suite suites/sample_login.yaml</code>

<hr>

<h2>📊 Allure Reports</h2>

<p>After test execution:</p>
<code>allure serve allure-results/</code>

<hr>

<h2>📦 Pre-commit Config (Already Included)</h2>

<pre><code>
- black
- flake8
- isort
</code></pre>

<p>Enforces auto-formatting, linting, and import sorting on each commit.</p>

<hr>

<h2>👥 Contribute</h2>
<ol>
  <li>Fork the repo</li>
  <li>Create a feature branch</li>
  <li>Add tests and docs</li>
  <li>Run <code>pre-commit run --all-files</code></li>
  <li>Open a pull request 🚀</li>
</ol>

<hr>

<p align="center">
  Built with ❤️ by <a href="https://github.com/pancht">pancht</a>
</p>
