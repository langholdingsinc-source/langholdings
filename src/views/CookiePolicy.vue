<template>
  <div class="policy-page">
    <div class="container">
      <h1>Cookie Notice</h1>
      <p>This Notice is issued by Lang Holdings ("Lang Holdings", "we", "us" and "our").</p>

      <h2>Websites to which this Notice applies</h2>
      <p>This Notice applies to the following websites that are operated or controlled by us: <strong>langholdings.com</strong> (together, the "Sites").</p>

      <h2>What are cookies?</h2>
      <p>Cookies are small text files that may be stored on your device when you visit a website. They are generally used to make websites work, to keep track of your movements within the website, to remember your login details, to remember your preferences and interests, and so on.</p>

      <p>There are different types of cookies. Important characteristics include first/third party, function (essential, analytics, functionality, advertising) and lifespan (session or persistent).</p>

      <h2>Why do we use cookies?</h2>
      <p>We may use cookies to:</p>
      <ul>
        <li>distinguish between visitors;</li>
        <li>improve the use and functionality of our Sites;</li>
        <li>tailor our Sites and products to your needs and preferences; and</li>
        <li>analyse how our Sites are used and compile anonymous and aggregate statistics.</li>
      </ul>

      <h2>Examples of cookies we use</h2>
      <p>An overview of cookies commonly used on our Sites (this is illustrative and may change):</p>
      <table>
        <thead>
          <tr><th>Name</th><th>Origin</th><th>Duration</th><th>Purpose</th></tr>
        </thead>
        <tbody>
          <tr><td>lang_consent</td><td>First-party</td><td>365 days</td><td>Records consent choices for cookie categories</td></tr>
          <tr><td>_ga</td><td>First-party (Google)</td><td>365 days</td><td>Analytics (Google Analytics)</td></tr>
          <tr><td>PREF / YSC</td><td>Third-party (YouTube/Vimeo)</td><td>session / months</td><td>Video player preferences and analytics</td></tr>
        </tbody>
      </table>

      <h2>Third parties</h2>
      <p>Please note we do not control cookies set by third parties. For example, Google Analytics and video providers may set cookies on their own behalf; those providers’ use of cookies is subject to their own policies.</p>

      <h2>How can you control cookies?</h2>
      <p>Most browsers let you manage cookie preferences (accept, reject, or delete cookies). Disabling cookies may impact your experience on our Sites. For more guidance see <a href="http://www.allaboutcookies.org" target="_blank">allaboutcookies.org</a>.</p>

      <p>Last updated: 2025-04-29</p>
    </div>
  </div>
</template>

<script setup>
// Simple static policy page for Lang Holdings. Keep this file under src/views so it is bundled.
</script>

<style scoped>
.policy-page { background:#000; color:#fff; min-height:100vh; padding:120px 20px; }
.container { max-width:900px; margin:0 auto; }
h1 { color:#FFD700; font-family: 'Orbitron', monospace; }
table { width:100%; border-collapse: collapse; margin-top:16px; }
th, td { border:1px solid #333; padding:8px; text-align:left; color:#ccc; }
a { color:#FFD700 }
</style>
