<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>The Poetry Club</title>
  <style>
    body{margin:0;font-family:Georgia,serif;background:linear-gradient(135deg,#fff0f5,#f0fff4);color:#333}
    header{text-align:center;padding:20px;background:#fff;box-shadow:0 2px 10px rgba(0,0,0,.08)}
    header h1{margin:0;color:#d96b9a}
    nav{display:flex;justify-content:center;flex-wrap:wrap;gap:10px;padding:10px;background:#fff;position:sticky;top:0;z-index:10}
    nav button{background:#ffe3ee;border:none;padding:10px 14px;border-radius:20px;cursor:pointer;font-weight:bold;color:#444}
    nav button:hover{background:#ffd1e3}
    .container{max-width:900px;margin:auto;padding:15px}
    .card{background:#fff;border-radius:18px;padding:15px;margin:12px 0;box-shadow:0 5px 15px rgba(0,0,0,.08)}
    input,textarea{width:100%;margin:6px 0;padding:10px;border-radius:10px;border:1px solid #ddd}
    button.action{background:#d96b9a;color:#fff;border:none;padding:10px 12px;border-radius:12px;cursor:pointer}
    .poem-title{font-size:1.2rem;color:#c25587;font-weight:bold}
    .small{font-size:.9rem;color:#666}
    .avatar{font-size:2rem;cursor:pointer}
    .hidden{display:none}
    img.post-img{width:100%;border-radius:12px;margin-top:10px}
    .pill{display:inline-block;padding:4px 10px;background:#ffe3ee;border-radius:20px;margin:5px;cursor:pointer}
  </style>
</head>
<body>

<header>
  <h1>🌸 The Poetry Club 🌸</h1>
</header>

<nav>
  <button onclick="show('home')">Home 🏠</button>
  <button onclick="show('write')">Poem ✍️</button>
  <button onclick="show('messages')">Messages 💌</button>
  <button onclick="show('profile')">Profile 🐻</button>
  <button onclick="show('about')">About 🌷</button>
</nav>

<div class="container">

<div class="card">
<b>Active user:</b>
<input id="currentUser" placeholder="Set username" />
<button class="action" onclick="setUser()">Set</button>
</div>

<div id="home">
<h2>🌸 Poems Feed</h2>
<div id="poemList"></div>
</div>

<div id="write" class="hidden">
<div class="card">
<h3>Write your poem ✍️</h3>
<input id="title" placeholder="Title" />
<textarea id="content" placeholder="Your poem..."></textarea>
<input type="file" id="img" accept="image/*" />
<button class="action" onclick="addPoem()">Post 🌸</button>
</div>
</div>

<div id="messages" class="hidden">
<div class="card">
<h3>Messages 💌</h3>
<input id="msgTo" placeholder="Type username..." oninput="suggestUsers(this.value)" />
<div id="suggest"></div>
<textarea id="msgText" placeholder="Message..."></textarea>
<textarea id="msgPoem" placeholder="Optional poem"></textarea>
<button class="action" onclick="sendMsg()">Send</button>
</div>
<div id="msgList"></div>
</div>

<div id="profile" class="hidden">
<div class="card">
<h3>Your Profile 🐻</h3>
<input id="quote" placeholder="Why you love writing" />
<input id="avatar" placeholder="Avatar emoji" />
<button class="action" onclick="saveProfile()">Save</button>
</div>
<div id="profileView"></div>
</div>

<div id="about" class="hidden">
<div class="card">
<h2>About us 🌷</h2>
<p>
🐻 Everyone’s poems deserves to be seen and loved. The Poetry Club is a place where every poem is like a flower — just beautiful 🌸.
</p>
<br/>
<p>
💖 The Poetry Club is a cute and cozy social platform where users can write and share poems, add images, rate poems with stars, leave comments, and send messages to each other. Inspired by flowers, bears, and soft aesthetics, it creates a safe and creative space for everyone’s poetry to be seen and loved.
</p>
</div>
</div>

<script>
let poems=JSON.parse(localStorage.getItem('poems')||'[]');
let profiles=JSON.parse(localStorage.getItem('profiles')||'{}');
let messages=JSON.parse(localStorage.getItem('messages')||'[]');
let currentUser=localStorage.getItem('currentUser')||'';

function save(){
  localStorage.setItem('poems',JSON.stringify(poems));
  localStorage.setItem('profiles',JSON.stringify(profiles));
  localStorage.setItem('messages',JSON.stringify(messages));
  localStorage.setItem('currentUser',currentUser);
}

function setUser(){
  currentUser=document.getElementById('currentUser').value;
  if(!profiles[currentUser]) profiles[currentUser]={followers:[],following:[],posts:[]};
  save();
}

function show(p){
  ['home','write','messages','profile','about'].forEach(x=>document.getElementById(x).classList.add('hidden'));
  document.getElementById(p).classList.remove('hidden');
  if(p==='home')renderPoems();
  if(p==='profile')renderProfile();
  if(p==='messages')renderMessages();
}

function addPoem(){
  let file=document.getElementById('img').files[0];
  let reader=new FileReader();
  reader.onload=e=>{
    poems.unshift({user:currentUser,title:title.value,content:content.value,img:e.target.result,comments:[],ratings:[]});
    if(!profiles[currentUser]) profiles[currentUser]={followers:[],following:[],posts:[]};
    profiles[currentUser].posts.push(title.value);
    save();show('home');
  };
  if(file) reader.readAsDataURL(file);
}

function avg(a){return a.length?(a.reduce((x,y)=>x+y,0)/a.length).toFixed(1):0}
function rate(i,v){poems[i].ratings.push(v);save();renderPoems()}
function comment(i){let t=prompt('Comment');if(t){poems[i].comments.push(t);save();renderPoems()}}

function renderPoems(){
  let d=document.getElementById('poemList');d.innerHTML='';
  poems.forEach((p,i)=>{
    let prof=profiles[p.user]||{followers:[],following:[],posts:[]};
    d.innerHTML+=`
      <div class='card'>
        <div class='avatar'>${prof.avatar||'🐻'}</div>
        <b>${p.title}</b><br/>
        <small>by ${p.user}</small>
        <p>${p.content}</p>
        ${p.img?`<img class='post-img' src='${p.img}'/>`:''}
        <div>⭐ ${avg(p.ratings)}</div>
        <div class='pill' onclick='rate(${i},1)'>1</div>
        <div class='pill' onclick='rate(${i},2)'>2</div>
        <div class='pill' onclick='rate(${i},3)'>3</div>
        <div class='pill' onclick='rate(${i},4)'>4</div>
        <div class='pill' onclick='rate(${i},5)'>5</div>
        <div class='pill' onclick='comment(${i})'>💬 Comment</div>
        ${p.comments.map(c=>`<div class='small'>💬 ${c}</div>`).join('')}
      </div>
    `;
  });
}

function renderProfile(){
  let p=profiles[currentUser]||{followers:[],following:[],posts:[]};
  let d=document.getElementById('profileView');
  d.innerHTML=`
    <div class='card'>
      <div class='avatar'>${p.avatar||'🐻'}</div>
      <h3>${currentUser}</h3>
      <p>${p.quote||''}</p>
      <p>🌸 Posts: ${p.posts.length}</p>
      <p>👥 Followers: ${p.followers.length}</p>
      <p>🌿 Following: ${p.following.length}</p>
    </div>
  `;
}

function suggestUsers(v){
  let s=document.getElementById('suggest');s.innerHTML='';
  Object.keys(profiles).filter(u=>u.toLowerCase().startsWith(v.toLowerCase())).forEach(u=>{
    s.innerHTML+=`<div class='pill' onclick="msgTo.value='${u}'">${u}</div>`;
  });
}

function sendMsg(){
  messages.push({from:currentUser,to:msgTo.value,text:msgText.value,poem:msgPoem.value});
  save();renderMessages();
}

function renderMessages(){
  let d=document.getElementById('msgList');d.innerHTML='';
  messages.filter(m=>m.to===currentUser||m.from===currentUser).forEach(m=>{
    d.innerHTML+=`<div class='card'>💌 ${m.from} → ${m.to}<br/>${m.text}<br/>${m.poem||''}</div>`;
  });
}

show('home');
</script>

</body>
</html>
