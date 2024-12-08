<!DOCTYPE html>
<html lang="en">
<head>
   <meta charset="UTF-8">
   <title>Z-Captcha Wiki</title>
</head>
<body>
   <h1>🛡️ Z-Captcha Wiki</h1>

   <h2>📘 Table of Contents</h2>
   <ul>
       <li><a href="#overview">Project Overview</a></li>
       <li><a href="#architecture">System Architecture</a></li>
       <li><a href="#installation">Installation Guide</a></li>
       <li><a href="#configuration">Configuration</a></li>
       <li><a href="#security">Security Mechanisms</a></li>
       <li><a href="#troubleshooting">Troubleshooting</a></li>
   </ul>

   <h2 id="overview">🌟 Project Overview</h2>
   <p>Z-Captcha is an advanced, open-source CAPTCHA system designed to provide robust protection against automated bot attacks while maintaining a smooth user experience.</p>

   <h2 id="architecture">🏗️ System Architecture</h2>
   <h3>Components</h3>
   <ul>
       <li><strong>Frontend</strong>
           <ul>
               <li>Interactive CAPTCHA interface</li>
               <li>Dynamic difficulty rendering</li>
               <li>Client-side validation</li>
           </ul>
       </li>
       <li><strong>Backend</strong>
           <ul>
               <li>CAPTCHA generation</li>
               <li>Code verification</li>
               <li>Security mechanisms</li>
           </ul>
       </li>
       <li><strong>Configuration Management</strong>
           <ul>
               <li>JSON-based settings</li>
               <li>Dynamic difficulty levels</li>
               <li>Security threshold configurations</li>
           </ul>
       </li>
   </ul>

   <h2 id="installation">🔧 Installation Guide</h2>
   <h3>Prerequisites</h3>
   <pre><code>
- PHP 7.4+
- Web Server (Apache/Nginx)
- PHP GD Extension
- Modern Web Browser
   </code></pre>

   <h3>Deployment Steps</h3>
   <ol>
       <li>Clone Repository
           <pre><code>git clone https://github.com/yourusername/z-captcha.git</code></pre>
       </li>
       <li>Configure Web Server
           <ul>
               <li>Point document root to project directory</li>
               <li>Enable PHP sessions</li>
               <li>Configure HTTPS</li>
           </ul>
       </li>
       <li>Set Permissions
           <pre><code>
chmod 755 backend/
chmod 644 config/config.json
chmod 600 config/banned.json
           </code></pre>
       </li>
   </ol>

   <h2 id="configuration">⚙️ Configuration Guide</h2>
   <h3>config.json Structure</h3>
   <pre><code>{
   "captcha_settings": {
       "difficulty_levels": {
           "easy": { "length": 4, "noise_level": 1, "complexity": 3 },
           "medium": { "length": 5, "noise_level": 2, "complexity": 2 },
           "hard": { "length": 6, "noise_level": 3, "complexity": 1 }
       },
       "timeout_seconds": 30,
       "max_attempts": 3,
       "max_refresh_attempts": 3
   },
   "security": {
       "block_duration": 300,
       "verification_cookie_duration": 3600
   },
   "redirect": {
       "success_url": "../return.html",
       "default_url": "../index.php"
   }
}</code></pre>

   <h2 id="security">🔒 Security Mechanisms</h2>
   <ul>
       <li>Adaptive Difficulty Generation</li>
       <li>IP-Based Temporary Blocking</li>
       <li>Session-Based Verification</li>
       <li>Secure Cookie Management</li>
       <li>Time-Limited CAPTCHA Tokens</li>
   </ul>

   <h2 id="troubleshooting">🚨 Common Issues</h2>
   <table>
       <thead>
           <tr>
               <th>Issue</th>
               <th>Solution</th>
           </tr>
       </thead>
       <tbody>
           <tr>
               <td>GD Extension Not Loaded</td>
               <td>Enable in php.ini or reinstall PHP with GD support</td>
           </tr>
           <tr>
               <td>CAPTCHA Not Generating</td>
               <td>Check file permissions, verify background images exist</td>
           </tr>
           <tr>
               <td>Session Issues</td>
               <td>Ensure session.save_path is writable</td>
           </tr>
       </tbody>
   </table>

   <h2>🤝 Contributing Guidelines</h2>
   <ol>
       <li>Fork the repository</li>
       <li>Create a feature branch</li>
       <li>Commit changes with descriptive messages</li>
       <li>Push to your branch</li>
       <li>Create a Pull Request</li>
   </ol>

   <hr>
   <footer>
       <p>© 2024 Z-Captcha Open Source Project</p>
       <p>Maintained by SpeX</p>
   </footer>
</body>
</html>