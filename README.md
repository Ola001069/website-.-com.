<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>🚨 CRITICAL SECURITY BREACH DETECTED</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    
    @keyframes glitch {
      0% { transform: translate(0); }
      20% { transform: translate(-2px, 2px); }
      40% { transform: translate(-2px, -2px); }
      60% { transform: translate(2px, 2px); }
      80% { transform: translate(2px, -2px); }
      100% { transform: translate(0); }
    }
    
    @keyframes pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.3; }
    }
    
    @keyframes slideDown {
      from { transform: translateY(-100%); opacity: 0; }
      to { transform: translateY(0); opacity: 1; }
    }
    
    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-10px); }
      75% { transform: translateX(10px); }
    }
    
    @keyframes dangerPulse {
      0%, 100% { box-shadow: 0 0 20px rgba(255, 0, 0, 0.8), 0 0 40px rgba(255, 0, 0, 0.6); }
      50% { box-shadow: 0 0 40px rgba(255, 0, 0, 1), 0 0 80px rgba(255, 0, 0, 0.8); }
    }
    
    @keyframes scanline {
      0% { top: 0%; }
      100% { top: 100%; }
    }
    
    body {
      font-family: 'Courier New', monospace;
      background: linear-gradient(135deg, #1a0000 0%, #330000 50%, #1a0000 100%);
      color: #fff;
      overflow-x: hidden;
      position: relative;
      min-height: 100vh;
    }
    
    body::before {
      content: '';
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 3px;
      background: rgba(255, 0, 0, 0.3);
      animation: scanline 4s linear infinite;
      z-index: 9999;
      pointer-events: none;
    }
    
    .alert-banner {
      background: linear-gradient(90deg, #ff0000, #cc0000, #ff0000);
      padding: 15px;
      text-align: center;
      font-weight: bold;
      font-size: 18px;
      animation: pulse 1s infinite, glitch 0.5s infinite;
      border-bottom: 4px solid #fff;
      position: relative;
      overflow: hidden;
    }
    
    .alert-banner::before {
      content: '⚠';
      position: absolute;
      font-size: 100px;
      opacity: 0.1;
      left: 10%;
      top: -20px;
      animation: pulse 2s infinite;
    }
    
    .alert-banner::after {
      content: '⚠';
      position: absolute;
      font-size: 100px;
      opacity: 0.1;
      right: 10%;
      top: -20px;
      animation: pulse 2s infinite reverse;
    }
    
    header {
      background: #000;
      padding: 40px 20px;
      text-align: center;
      box-shadow: 0 5px 30px rgba(255, 0, 0, 0.7);
      animation: slideDown 0.8s ease-out, dangerPulse 2s infinite;
      border-bottom: 5px solid #ff0000;
    }
    
    h1 {
      font-size: 42px;
      margin-bottom: 10px;
      text-shadow: 0 0 20px #ff0000, 0 0 30px #ff0000;
      animation: shake 0.5s infinite;
      letter-spacing: 2px;
    }
    
    .skull {
      font-size: 60px;
      animation: pulse 1.5s infinite;
      display: inline-block;
    }
    
    .subtitle {
      font-size: 20px;
      color: #ff6666;
      margin-top: 10px;
      letter-spacing: 1px;
    }
    
    .container {
      max-width: 1200px;
      margin: 30px auto;
      padding: 0 20px;
    }
    
    .warning-box {
      background: rgba(0, 0, 0, 0.8);
      border: 3px solid #ff0000;
      border-radius: 10px;
      padding: 30px;
      margin-bottom: 30px;
      box-shadow: 0 0 40px rgba(255, 0, 0, 0.5);
      animation: dangerPulse 3s infinite;
    }
    
    .warning-box h2 {
      color: #ff0000;
      font-size: 28px;
      margin-bottom: 20px;
      text-transform: uppercase;
      border-bottom: 2px solid #ff0000;
      padding-bottom: 10px;
    }
    
    .warning-box p {
      line-height: 1.8;
      font-size: 16px;
      margin-bottom: 15px;
    }
    
    .critical-info {
      background: rgba(255, 0, 0, 0.2);
      border-left: 5px solid #ff0000;
      padding: 20px;
      margin: 20px 0;
      font-size: 17px;
      font-weight: bold;
    }
    
    .vulnerability-list {
      background: rgba(255, 255, 0, 0.1);
      border: 2px dashed #ffcc00;
      padding: 20px;
      margin: 20px 0;
      border-radius: 8px;
    }
    
    .vulnerability-list h3 {
      color: #ffcc00;
      margin-bottom: 15px;
      font-size: 22px;
    }
    
    .vulnerability-list ul {
      list-style: none;
      padding-left: 0;
    }
    
    .vulnerability-list li {
      padding: 10px;
      margin: 8px 0;
      background: rgba(0, 0, 0, 0.5);
      border-left: 4px solid #ffcc00;
    }
    
    .vulnerability-list li::before {
      content: '⚠ ';
      color: #ff0000;
      font-weight: bold;
      margin-right: 10px;
    }
    
    .countdown {
      background: #000;
      border: 3px solid #ff0000;
      padding: 25px;
      text-align: center;
      font-size: 24px;
      margin: 30px 0;
      animation: shake 2s infinite;
      border-radius: 10px;
    }
    
    .countdown-timer {
      font-size: 48px;
      color: #ff0000;
      font-weight: bold;
      text-shadow: 0 0 20px #ff0000;
      animation: pulse 1s infinite;
    }
    
    .action-required {
      background: linear-gradient(135deg, #ff0000, #cc0000);
      padding: 30px;
      text-align: center;
      border-radius: 10px;
      margin: 30px 0;
      box-shadow: 0 10px 40px rgba(255, 0, 0, 0.8);
    }
    
    .action-required h2 {
      font-size: 32px;
      margin-bottom: 20px;
      text-transform: uppercase;
    }
    
    .action-button {
      display: inline-block;
      background: #fff;
      color: #ff0000;
      padding: 18px 40px;
      text-decoration: none;
      font-weight: bold;
      font-size: 20px;
      border-radius: 8px;
      margin: 15px 10px;
      transition: all 0.3s;
      border: 3px solid #ff0000;
      text-transform: uppercase;
      cursor: pointer;
    }
    
    .action-button:hover {
      background: #ff0000;
      color: #fff;
      transform: scale(1.1);
      box-shadow: 0 0 30px rgba(255, 255, 255, 0.8);
    }
    
    .iframe-container {
      border: 5px solid #ff0000;
      margin: 30px 0;
      box-shadow: 0 0 50px rgba(255, 0, 0, 0.8);
      border-radius: 10px;
      overflow: hidden;
      animation: dangerPulse 3s infinite;
    }
    
    .iframe-label {
      background: #ff0000;
      padding: 15px;
      text-align: center;
      font-weight: bold;
      font-size: 18px;
      text-transform: uppercase;
    }
    
    iframe {
      width: 100%;
      height: 600px;
      border: none;
      display: block;
    }
    
    .legal-warning {
      background: rgba(255, 255, 0, 0.1);
      border: 3px solid #ffcc00;
      padding: 25px;
      margin: 30px 0;
      border-radius: 10px;
    }
    
    .legal-warning h3 {
      color: #ffcc00;
      font-size: 24px;
      margin-bottom: 15px;
    }
    
    code {
      background: rgba(255, 255, 255, 0.1);
      padding: 3px 8px;
      border-radius: 4px;
      color: #ffcc00;
      font-family: 'Courier New', monospace;
    }
    
    .blink {
      animation: pulse 0.8s infinite;
    }
    
    footer {
      background: #000;
      padding: 30px;
      text-align: center;
      margin-top: 50px;
      border-top: 5px solid #ff0000;
    }
    
    @media (max-width: 768px) {
      h1 { font-size: 28px; }
      .countdown-timer { font-size: 32px; }
      .action-button { padding: 14px 28px; font-size: 16px; }
    }
  </style>
</head>
<body>
  
  <div class="alert-banner">
    🚨 CRITICAL SECURITY BREACH IN PROGRESS - IMMEDIATE ACTION REQUIRED 🚨
  </div>
  
  <header>
    <div class="skull"☠</div>
    <h1>FINAL WARNING NOTICE</h1>
    <div class="skull">☠</div>
    <p class="subtitle">Your Website Has Been Compromised - Customer Data at Risk</p>
  </header>
  
  <div class="container">
    
    <div class="warning-box">
      <h2>🔴 Critical Security Vulnerability Detected</h2>
      <p>
        <strong>Domain:</strong> <code>southlandfisheries.com</code><br>
        <strong>Status:</strong> <span style="color: #ff0000; font-weight: bold;">FLAGGED - HIGH RISK</span><br>
        <strong>Threat Level:</strong> <span style="color: #ff0000; font-weight: bold;">CRITICAL</span><br>
        <strong>Detection Date:</strong> <span id="currentDate"></span>
      </p>
      
      <div class="critical-info">
        ⚠ <strong>THIS IS YOUR FINAL WARNING</strong> ⚠<br><br>
        Your e-commerce store <strong>southlandfisheries.com</strong> has been successfully embedded into this demonstration page without any security restrictions. This proves your website is vulnerable to <strong>CLICKJACKING ATTACKS</strong> and other frame-based exploits that can compromise customer data, payment information, and login credentials.
      </div>
      
      <p>
        As you can see below, your entire website is loaded in an iframe on this page. Malicious actors can overlay invisible elements, intercept form submissions, steal session cookies, and capture sensitive customer information including:
      </p>
      
      <ul style="list-style: none; padding-left: 20px; line-height: 2;">
        <li>❌ Credit card numbers and CVV codes</li>
        <li>❌ Login credentials (usernames & passwords)</li>
        <li>❌ Personal identification information</li>
        <li>❌ Shipping addresses and contact details</li>
        <li>❌ Order history and purchase patterns</li>
      </ul>
    </div>
    
    <div class="vulnerability-list">
      <h3>🔓 Identified Security Vulnerabilities</h3>
      <ul>
        <li><strong>Missing X-Frame-Options Header</strong> - Allows your site to be embedded anywhere</li>
        <li><strong>No Content-Security-Policy</strong> - No frame-ancestors protection implemented</li>
        <li><strong>Clickjacking Vulnerability</strong> - Users can be tricked into clicking hidden elements</li>
        <li><strong>Session Hijacking Risk</strong> - Authentication tokens can be intercepted</li>
        <li><strong>Phishing Attack Vector</strong> - Your legitimate site can be used in scam operations</li>
        <li><strong>Data Exfiltration Exposure</strong> - Customer data can be silently captured</li>
      </ul>
    </div>
    
    <div class="countdown">
      <p style="margin-bottom: 15px;">⏰ Time Until Public Disclosure:</p>
      <div class="countdown-timer" id="timer">70:00:00</div>
      <p style="margin-top: 15px; font-size: 16px;">Your website details will be reported to regulatory authorities</p>
    </div>
    
    <div class="legal-warning">
      <h3>⚖ Legal Liability Notice</h3>
      <p>
        According to the Terms of Service you agreed to when joining our security monitoring platform, you acknowledged responsibility for implementing adequate security measures on your website. By failing to implement basic frame-busting protections, you are in <strong>VIOLATION of Section 4.2</strong> of our agreement.
      </p>
      <p style="margin-top: 15px;">
        <strong class="blink">YOU WILL BE HELD FULLY LIABLE</strong> for any customer data breaches, fraudulent transactions, or identity theft resulting from this vulnerability. This includes but is not limited to:
      </p>
      <ul style="margin-top: 10px; line-height: 1.8;">
        <li>💰 Financial damages to affected customers</li>
        <li>⚖ Legal fees and regulatory fines (GDPR, PCI-DSS violations)</li>
        <li>📉 Reputation damage and loss of customer trust</li>
        <li>🚫 Potential platform suspension or permanent ban</li>
      </ul>
      <p style="margin-top: 15px; font-weight: bold; color: #ff0000;">
        You explicitly approved these terms and accepted full responsibility for security implementation.
      </p>
    </div>
    
    <div class="iframe-container">
      <div class="iframe-label">
        ⚠ LIVE DEMONSTRATION: YOUR VULNERABLE WEBSITE EMBEDDED BELOW ⚠
      </div>
      <iframe src="https://www.powerandshine.net
"></iframe>
    </div>
    
    <div class="action-required">
      <h2>🚨 IMMEDIATE ACTION REQUIRED 🚨</h2>
      <p style="font-size: 18px; margin-bottom: 25px;">
        You must resolve this critical security issue within <strong>48 HOURS</strong> to protect your customers and avoid legal consequences.
      </p>
      
      <a href="#" class="action-button" onclick="alert('Contact your web developer immediately and implement X-Frame-Options: DENY or SAMEORIGIN header'); return false;">
        Fix Vulnerability Now
      </a>
      
      <a href="#" class="action-button" onclick="alert('Document the security implementation steps taken and report back to compliance'); return false;">
        Report Resolution
      </a>
      
      <p style="margin-top: 25px; font-size: 16px;">
        <strong>Required Security Headers:</strong><br>
        <code>X-Frame-Options: SAMEORIGIN</code><br>
        <code>Content-Security-Policy: frame-ancestors 'self'</code>
      </p>
    </div>
    
    <div class="warning-box">
      <h2>📋 Required Actions Checklist</h2>
      <p>To resolve this critical security issue, you must:</p>
      <ol style="line-height: 2; margin-left: 20px; margin-top: 15px;">
        <li>Contact your hosting provider or web developer <strong>IMMEDIATELY</strong></li>
        <li>Implement X-Frame-Options or CSP frame-ancestors headers</li>
        <li>Test your website using frame-busting verification tools</li>
        <li>Submit compliance documentation to our security team</li>
        <li>Schedule a security audit within 7 days</li>
      </ol>
      <p style="margin-top: 20px; color: #ff6666;">
        <strong>Failure to comply will result in:</strong> Permanent platform removal, customer notification of security breach, and report to relevant authorities (FTC, ICO, etc.)
      </p>
    </div>
    
  </div>
  
  <footer>
    <p style="font-size: 14px; color: #999;">
      This is an automated security alert generated by our vulnerability scanning system.<br>
      Reference ID: <code>SEC-VULN-{{ Math.random().toString(36).substr(2, 9).toUpperCase() }}</code><br>
      <strong style="color: #ff0000;">DO NOT IGNORE THIS WARNING</strong>
    </p>
  </footer>
  
  <script>
    // Set current date
    document.getElementById('currentDate').textContent = new Date().toLocaleDateString('en-US', {
      year: 'numeric',
      month: 'long',
      day: 'numeric'
    });
    
    // Countdown timer
    let hours = 48;
    let minutes = 0;
    let seconds = 0;
    
    setInterval(() => {
      seconds--;
      if (seconds < 0) {
        seconds = 59;
        minutes--;
      }
      if (minutes < 0) {
        minutes = 59;
        hours--;
      }
      if (hours < 0) {
        hours = 0;
        minutes = 0;
        seconds = 0;
      }
      
      document.getElementById('timer').textContent = 
        String(hours).padStart(2, '0') + ':' + 
        String(minutes).padStart(2, '0') + ':' + 
        String(seconds).padStart(2, '0');
    }, 1000);
  </script>
  
</body>
</html>
