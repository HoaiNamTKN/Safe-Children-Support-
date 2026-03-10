 <!DOCTYPE html><html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SafeSpace 3.0 - Nền tảng bảo vệ trẻ em</title><style>
:root{
--main:#4a6cf7;
--bg:#f4f6fb;
--card:#ffffff;
--danger:#ff4d4f;
--success:#2ecc71;
--text:#333;
}

body.dark{
--bg:#0f172a;
--card:#1e293b;
--text:#e2e8f0;
}

*{box-sizing:border-box}

body{
font-family:Arial, Helvetica, sans-serif;
background:var(--bg);
margin:0;
color:var(--text);
transition:0.3s;
}

header{
background:var(--main);
color:white;
padding:16px;
text-align:center;
position:sticky;
top:0;
}

.toggle{
position:absolute;
right:20px;
top:20px;
background:white;
color:black;
padding:6px 10px;
border-radius:6px;
cursor:pointer;
font-size:13px;
}

.container{
width:94%;
max-width:1100px;
margin:auto;
margin-top:20px;
}

.grid{
display:grid;
grid-template-columns:2fr 1fr;
gap:20px;
}

.card{
background:var(--card);
padding:18px;
margin-bottom:20px;
border-radius:12px;
box-shadow:0 4px 12px rgba(0,0,0,0.08);
}

h3{margin-top:0}

textarea,input,select{
width:100%;
padding:10px;
margin-top:8px;
border-radius:6px;
border:1px solid #ccc;
font-size:14px;
}

button{
background:var(--main);
color:white;
border:none;
padding:10px 16px;
border-radius:8px;
margin-top:10px;
cursor:pointer;
}

button:hover{opacity:0.9}

.sos{
background:var(--danger);
margin-left:10px;
}

.post{
border-bottom:1px solid #ddd;
padding:14px 0;
}

.post-title{font-weight:bold;font-size:16px}

.tag{
display:inline-block;
background:#e6ecff;
padding:4px 8px;
border-radius:6px;
font-size:12px;
margin-right:4px;
margin-top:4px;
}

.warning{
color:var(--danger);
font-weight:bold;
font-size:13px;
}

.tools{
margin-top:6px;
font-size:13px;
}

.comment{
margin-left:10px;
font-size:14px;
margin-top:4px;
color:#555;
}

.ai-box{
background:#eef2ff;
padding:12px;
border-radius:8px;
margin-top:10px;
}

.notice{
background:#fff4e5;
padding:10px;
border-radius:8px;
font-size:13px;
}

.stats div{
margin-bottom:8px;
font-size:14px;
}

.resource a{
display:block;
margin:6px 0;
text-decoration:none;
color:var(--main);
}

.footer{
text-align:center;
padding:15px;
font-size:13px;
color:#555;
}

@media(max-width:800px){
.grid{grid-template-columns:1fr}
}

</style></head><body><header>
<h2>🛡 SafeSpace 3.0</h2>
<p>Mạng xã hội hỗ trợ và bảo vệ trẻ em trên Internet</p>
<div class="toggle" onclick="toggleMode()">🌙 Dark mode</div>
</header><div class="container"><div class="card">
<div class="notice">
Nếu bạn đang gặp nguy hiểm hãy gọi <b>111</b> hoặc nói với cha mẹ / thầy cô.
<button class="sos" onclick="sos()">SOS</button>
</div>
</div><div class="card" id="loginBox">
<h3>Đăng nhập</h3>
<input id="username" placeholder="Tên của bạn">
<select id="role">
<option value="user">Người dùng</option>
<option value="admin">Quản trị viên</option>
</select>
<button onclick="login()">Vào SafeSpace</button>
</div><div id="app" style="display:none"><div class="grid"><div><div class="card">
<h3>Chia sẻ câu chuyện</h3>
<input id="title" placeholder="Tiêu đề"><select id="category">
<option value="Bị bắt nạt">Bị bắt nạt</option>
<option value="Bị đe doạ">Bị đe doạ</option>
<option value="Bị dụ dỗ">Bị dụ dỗ</option>
<option value="Tâm sự">Tâm sự</option>
<option value="Khác">Khác</option>
</select><textarea id="content" rows="4" placeholder="Bạn có thể chia sẻ điều đang khiến bạn lo lắng..."></textarea><label>
<input type="checkbox" id="anonymous"> Đăng ẩn danh
</label><button onclick="addPost()">Đăng bài</button>

</div><div class="card">
<h3>Bài viết cộng đồng</h3>
<input id="search" placeholder="Tìm bài viết" oninput="renderPosts()">
<div id="posts"></div>
</div></div><div><div class="card">
<h3>💬 AI hỗ trợ tâm lý</h3>
<textarea id="aiInput" rows="3" placeholder="Bạn muốn chia sẻ điều gì?"></textarea>
<button onclick="askAI()">Gửi</button>
<div id="aiResponse" class="ai-box"></div>
</div><div class="card stats">
<h3>📊 Thống kê cộng đồng</h3>
<div id="totalPosts"></div>
<div id="bullyPosts"></div>
<div id="dangerPosts"></div>
<div id="aiWarnings"></div>
</div><div class="card resource">
<h3>📚 Tài nguyên hỗ trợ</h3>
<a href="#">📞 Tổng đài bảo vệ trẻ em 111</a>
<a href="#">🛡 Kỹ năng an toàn trên mạng</a>
<a href="#">⚠ Nhận biết kẻ dụ dỗ trẻ em</a>
</div><div class="card" id="adminPanel" style="display:none">
<h3>🧑‍⚖️ Quản trị</h3>
<button onclick="exportData()">Xuất báo cáo</button>
<div id="adminPosts"></div>
</div></div></div></div></div><div class="footer">
SafeSpace 3.0 © 2026 | Công nghệ vì sự an toàn của trẻ em
</div><script>

let posts = JSON.parse(localStorage.getItem("posts") || "[]")
let currentUser = null
let role = "user"

function toggleMode(){
 document.body.classList.toggle("dark")
}

function sos(){
 alert("Hãy gọi ngay Tổng đài bảo vệ trẻ em 111 hoặc tìm người lớn gần nhất.")
}

function login(){

let name=document.getElementById("username").value.trim()
role=document.getElementById("role").value

if(!name){alert("Vui lòng nhập tên");return}

currentUser=name

document.getElementById("loginBox").style.display="none"
document.getElementById("app").style.display="block"

if(role==="admin"){
 document.getElementById("adminPanel").style.display="block"
}

renderPosts()
renderAdmin()
updateStats()
}

function detectDanger(text){

let keywords=["đe doạ","bắt cóc","theo dõi","gặp riêng","cho tiền"]

for(let k of keywords){
 if(text.toLowerCase().includes(k)){
 return true
 }
}

return false
}

function renderPosts(){

let box=document.getElementById("posts")
let keyword=document.getElementById("search").value.toLowerCase()

box.innerHTML=""

let filtered=posts.filter(p=>
 p.title.toLowerCase().includes(keyword)||
 p.content.toLowerCase().includes(keyword)
)

if(filtered.length===0){
 box.innerHTML="<p>Chưa có bài viết nào.</p>"
 return
}

filtered.forEach((p,index)=>{

let commentsHTML=""

if(p.comments){
 p.comments.forEach(c=>{
 commentsHTML+=`<div class='comment'>💬 ${c}</div>`
 })
}

let warning=p.danger?"<div class='warning'>⚠ AI cảnh báo nguy cơ</div>":""

box.innerHTML+=`
<div class="post">
<div class="post-title">${p.title}</div>
${warning}
<p>${p.content}</p>

<div>
<span class="tag">${p.category}</span>
<span class="tag">${p.author}</span>
</div>

<div class="tools">
👍 ${p.likes||0}
<button onclick="likePost(${index})">Thích</button>
<button onclick="reportPost()">Báo cáo</button>
</div>

<input placeholder="Viết bình luận" onkeydown="addComment(event,${index},this)">
${commentsHTML}

</div>
`

})
}

function addPost(){

let title=document.getElementById("title").value.trim()
let content=document.getElementById("content").value.trim()
let category=document.getElementById("category").value
let anonymous=document.getElementById("anonymous").checked

if(!title||!content){alert("Vui lòng nhập nội dung");return}

let banned=["giết","tự tử"]

for(let w of banned){
 if(content.includes(w)){
 alert("Nội dung cần được kiểm duyệt.")
 return
 }
}

let author=anonymous?"Ẩn danh":currentUser

let danger=detectDanger(content)

posts.unshift({
 title,
 content,
 category,
 author,
 likes:0,
 comments:[],
 danger
})

localStorage.setItem("posts",JSON.stringify(posts))

renderPosts()
renderAdmin()
updateStats()

}

function likePost(i){
 posts[i].likes++
 localStorage.setItem("posts",JSON.stringify(posts))
 renderPosts()
}

function reportPost(){
 alert("Bài viết đã được báo cáo cho quản trị viên.")
}

function addComment(e,index,input){

if(e.key==='Enter'){

 let text=input.value.trim()

 if(!text)return

 posts[index].comments.push(currentUser+": "+text)

 localStorage.setItem("posts",JSON.stringify(posts))

 renderPosts()
 renderAdmin()

}
}

function renderAdmin(){

let box=document.getElementById("adminPosts")
if(!box) return

box.innerHTML=""

posts.forEach((p,i)=>{

let warn=p.danger?"⚠":""

box.innerHTML+=`
<div class="post">
<b>${warn} ${p.title}</b>
<p>${p.content}</p>
<button onclick="deletePost(${i})">Xoá</button>
</div>
`

})

}

function deletePost(i){

if(confirm("Xoá bài viết này?")){

 posts.splice(i,1)
 localStorage.setItem("posts",JSON.stringify(posts))

 renderPosts()
 renderAdmin()
 updateStats()

}
}

function updateStats(){

let bully=posts.filter(p=>p.category==="Bị bắt nạt").length
let danger=posts.filter(p=>p.category==="Bị dụ dỗ"||p.category==="Bị đe doạ").length
let aiWarn=posts.filter(p=>p.danger).length

 document.getElementById("totalPosts").innerText="Tổng bài viết: "+posts.length
 document.getElementById("bullyPosts").innerText="Bài về bắt nạt: "+bully
 document.getElementById("dangerPosts").innerText="Bài nguy cơ cao: "+danger
 document.getElementById("aiWarnings").innerText="AI cảnh báo: "+aiWarn

}

function askAI(){

let input=document.getElementById("aiInput").value.toLowerCase()

let response="Mình rất tiếc khi bạn đang gặp khó khăn. Hãy nói với cha mẹ, thầy cô hoặc gọi 111 để được giúp đỡ."

if(input.includes("bắt nạt")){
 response="Nếu bạn bị bắt nạt, hãy lưu lại bằng chứng và báo cho cha mẹ hoặc thầy cô."
}

if(input.includes("đe doạ")){
 response="Nếu ai đó đe doạ bạn, hãy ngừng liên lạc và báo cho người lớn đáng tin cậy."
}

if(input.includes("dụ")){
 response="Không nên gặp người lạ quen qua mạng. Hãy nói với cha mẹ ngay."
}

if(input.includes("buồn")){
 response="Mình rất tiếc khi bạn đang buồn. Bạn có thể chia sẻ thêm, mọi người luôn sẵn sàng lắng nghe."
}

 document.getElementById("aiResponse").innerText=response

}

function exportData(){

let data=JSON.stringify(posts,null,2)

let blob=new Blob([data],{type:"application/json"})
let url=URL.createObjectURL(blob)

let a=document.createElement("a")
a.href=url
a.download="safespace_report.json"
a.click()

URL.revokeObjectURL(url)

}

</script></body>
</html>
