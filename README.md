<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>No Sweat™ Support Portal</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #0b1220;
    color: white;
}

header {
    background: #121a2f;
    padding: 16px;
    font-size: 26px;
    font-weight: bold;
    text-align: center;
}

nav {
    display: flex;
    gap: 10px;
    padding: 15px;
    justify-content: center;
    flex-wrap: wrap;
}

button, a.nav-btn {
    padding: 10px 18px;
    background: #4da3ff;
    border: none;
    cursor: pointer;
    font-weight: bold;
    color: black;
    text-decoration: none;
}

button:hover, a.nav-btn:hover {
    opacity: 0.85;
}

.page {
    display: none;
    padding: 30px;
    max-width: 900px;
    margin: auto;
}

.page.active {
    display: block;
}

label {
    display: block;
    margin-top: 15px;
}

input, select, textarea {
    width: 100%;
    padding: 10px;
    margin-top: 5px;
    background: #10182e;
    color: white;
    border: 1px solid #2b3b66;
}

textarea {
    height: 120px;
}

.policy-section {
    margin-bottom: 30px;
}

.policy-section h3 {
    margin-top: 25px;
    color: #4da3ff;
}

hr {
    border-color: #2b3b66;
    margin: 30px 0;
}
</style>
</head>

<body>

<header>No Sweat™</header>

<nav>
    <button onclick="openPage('support')">Server Support</button>
    <a class="nav-btn" href="https://discord.gg/p3xhNvT7KG" target="_blank">Discord Link</a>
    <button onclick="openPage('notice')">Notice</button>
    <button onclick="openPage('hr')">Usernames & HR</button>
    <button onclick="openPage('rules')">Rules & Policies</button>
</nav>

<!-- SERVER SUPPORT -->
<div id="support" class="page active">
    <h2>Server Support</h2>
    <button onclick="openPage('reportStaff')">Report Staff</button>
    <button onclick="openPage('reportMember')">Report Member</button>
    <button onclick="openPage('appeal')">Appeal</button>
</div>

<!-- REPORT STAFF -->
<div id="reportStaff" class="page">
<h2>Report Staff</h2>
<form onsubmit="sendStaff(event)">
<label>Your Discord Username</label><input id="rs_user" required>
<label>Your Discord ID</label><input id="rs_id" required>
<label>Staff Username</label><input id="rs_staff" required>
<label>Reason for Report</label><textarea id="rs_reason" required></textarea>
<label>Do you have proof?</label>
<select id="rs_proof"><option>No</option><option>Yes</option></select>
<label>Proof Link (if yes)</label><input id="rs_link">
<button type="submit">Submit Report</button>
</form>
</div>

<!-- REPORT MEMBER -->
<div id="reportMember" class="page">
<h2>Report Member</h2>
<form onsubmit="sendMember(event)">
<label>Your Discord Username</label><input id="rm_user" required>
<label>Your Discord ID</label><input id="rm_id" required>
<label>Member Username</label><input id="rm_member" required>
<label>Reason for Report</label><textarea id="rm_reason" required></textarea>
<label>Do you have proof?</label>
<select id="rm_proof"><option>No</option><option>Yes</option></select>
<label>Proof Link (if yes)</label><input id="rm_link">
<button type="submit">Submit Report</button>
</form>
</div>

<!-- APPEAL -->
<div id="appeal" class="page">
<h2>Appeal</h2>
<form onsubmit="sendAppeal(event)">
<label>Your Discord Username</label><input id="a_discord" required>
<label>Your Fortnite Username</label><input id="a_fortnite" required>
<label>What are you appealing?</label><input id="a_what" required>
<label>Appealing from</label>
<select id="a_from">
    <option>Discord</option>
    <option>Fortnite</option>
</select>
<label>Why should we revoke it?</label>
<textarea id="a_reason" required></textarea>
<button type="submit">Submit Appeal</button>
</form>
</div>

<!-- NOTICE -->
<div id="notice" class="page">
<h2>NOTICE</h2>
<p>
If you have recently been kicked from the Discord server for any reason,
please wait <strong>24 hours</strong> before attempting to rejoin.
<br><br>
Rejoining too soon may result in a ban.
</p>
</div>

<!-- HR -->
<div id="hr" class="page">
<h2>Usernames & HR</h2>
<ul style="list-style:none; padding-left:0; font-size:18px;">
    <li><strong>ᴍʀ ғʟᴏᴘ ツ</strong> — Founder</li>
    <li><strong>RealKingPlayz200</strong> — Co-Founder</li>
    <li><strong>PkPlay_Keyboard</strong> — Director</li>
</ul>
</div>

<!-- RULES -->
<div id="rules" class="page">
<h2>No Sweat Community Policy</h2>

<p><strong>Play with integrity. Respect your teammates. Represent the clan professionally.</strong></p>

<h3>Purpose</h3>
<p>No Sweat exists to provide a competitive yet respectful environment for Fortnite players.</p>

<h3>Communication Standards</h3>
<p>Harassment, hate speech, threats, spam, or offensive content is prohibited.</p>

<h3>Competitive Conduct</h3>
<p>Cheating, exploiting, account sharing, griefing, or leaking internal information is prohibited.</p>

<h3>Staff Authority</h3>
<p>Staff decisions are final. Circumventing moderation or impersonating staff is prohibited.</p>

<hr>

<h2>No Sweat Enforcement & Punishment Policy</h2>

<p><strong>Enforcement actions include:</strong></p>
<ul>
    <li>Warning</li>
    <li>Timeout</li>
    <li>Suspension</li>
    <li>Kick</li>
    <li>Permanent Ban</li>
</ul>

<p>Staff may bypass steps based on severity. Appeals must be respectful and include new evidence.</p>

<p><strong>No Sweat — fair play, fair enforcement.</strong></p>
</div>

<script>
function openPage(id){
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    document.getElementById(id).classList.add('active');
}

function sendWebhook(url, embed){
    fetch(url,{
        method:'POST',
        headers:{'Content-Type':'application/json'},
        body:JSON.stringify({embeds:[embed]})
    });
}

function sendStaff(e){
    e.preventDefault();
    sendWebhook(
        "https://discord.com/api/webhooks/1455711665021517896/K1B0BhRi9FnJo7qMlPYND1E5hL96w3ahWvk1zlCc9xl72eyjPg4isaeSRVQJWsd9GyCu",
        {title:"🚨 Staff Report",fields:[
            {name:"Reporter",value:rs_user.value},
            {name:"Reporter ID",value:rs_id.value},
            {name:"Staff Member",value:rs_staff.value},
            {name:"Reason",value:rs_reason.value},
            {name:"Proof",value:rs_proof.value==="Yes"?rs_link.value:"None"}
        ]}
    );
    alert("Report submitted.");
}

function sendMember(e){
    e.preventDefault();
    sendWebhook(
        "https://discord.com/api/webhooks/1455712264848933130/-_hJWooa5iWmj3V0KOgIaGCnZJJChn13EaN4E3QUmlESmiYGOXrJKDrEH-n_hVRI2Ikx",
        {title:"🚨 Member Report",fields:[
            {name:"Reporter",value:rm_user.value},
            {name:"Reporter ID",value:rm_id.value},
            {name:"Member",value:rm_member.value},
            {name:"Reason",value:rm_reason.value},
            {name:"Proof",value:rm_proof.value==="Yes"?rm_link.value:"None"}
        ]}
    );
    alert("Report submitted.");
}

function sendAppeal(e){
    e.preventDefault();
    sendWebhook(
        "https://discord.com/api/webhooks/1455712462602113157/uqsgAWuorzZfW2_fo2MxOQ7PAOk23VIdpfEPInlUoTyaAOet4n2YvkQoMz5rhZuckOL2",
        {title:"📄 Appeal Submitted",fields:[
            {name:"Discord Username",value:a_discord.value},
            {name:"Fortnite Username",value:a_fortnite.value},
            {name:"Appeal For",value:a_what.value},
            {name:"Platform",value:a_from.value},
            {name:"Reason",value:a_reason.value}
        ]}
    );
    alert("Appeal submitted.");
}
</script>

</body>
</html>
