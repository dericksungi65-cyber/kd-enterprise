<!DOCTYPE html> 
<html lang="en">
<head>
<meta charset="UTF-8">
<title>KD Enterprise</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">

<style>
:root{
  --primary:#ff6600;
  --dark:#0b1c2d;
  --light:#f9f9f9;
  --card:#ffffff;
  --text:#333;
}

body{
  font-family:'Poppins',Arial,sans-serif;
  margin:0;
  background:var(--light);
  color:var(--text);
}

header{
  background:var(--dark);
  color:white;
  padding:30px 20px;
  text-align:center;
}
header h1{margin:0;font-size:2.4em;font-weight:700;}
header p{margin:8px 0 0;color:#cfd6e0;}

.products{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:14px;
  padding:14px;
  max-width:1100px;
  margin:auto;
}

.card{
  background:var(--card);
  border-radius:14px;
  overflow:hidden;
  box-shadow:0 2px 10px rgba(0,0,0,0.08);
  transition:0.25s;
  display:flex;
  flex-direction:column;
}

.card:hover{
  transform:translateY(-3px);
  box-shadow:0 8px 18px rgba(0,0,0,0.12);
}

.card-body{
  padding:12px;
}

.card h3{
  margin:0;
  font-size:1.05em;
  font-weight:700;
}

.price{
  font-weight:700;
  margin:6px 0;
  font-size:0.95em;
}

.actions{
  display:flex;
  gap:8px;
  justify-content:space-between;
  margin-top:10px;
}

.card button{
  background:var(--primary);
  color:white;
  border:none;
  padding:8px 10px;
  border-radius:10px;
  cursor:pointer;
  font-weight:700;
  font-size:0.9em;
}

.card button:hover{
  background:#e55a00;
}

.card a.see{
  background: #0b1c2d;
  color: white;
  padding:8px 10px;
  border-radius:10px;
  font-weight:700;
  font-size:0.9em;
  text-decoration:none;
  display:inline-flex;
  align-items:center;
  justify-content:center;
}

/* FILTER BAR */
.filterBar{
  max-width:1100px;
  margin:20px auto;
  padding:14px;
  background:white;
  border-radius:14px;
  box-shadow:0 2px 10px rgba(0,0,0,0.08);
  display:flex;
  gap:10px;
  flex-wrap:wrap;
  align-items:center;
}

.filterButtons{
  display:flex;
  gap:8px;
  flex-wrap:wrap;
}

.filterBtn{
  padding:8px 12px;
  border:none;
  border-radius:12px;
  background:#ddd;
  font-weight:700;
  cursor:pointer;
}

.filterBtn.active{
  background:var(--primary);
  color:white;
}

#searchInput{
  width:260px;
  padding:10px;
  border-radius:12px;
  border:1px solid #ccc;
}

/* ADMIN BUTTON */
#adminToggleBtn{
  position:fixed;
  bottom:15px;
  right:15px;
  padding:10px 12px;
  border-radius:12px;
  border:none;
  background:var(--dark);
  color:white;
  font-weight:700;
  cursor:pointer;
  z-index:999;
}

/* ADMIN MODAL */
.modal{
  display:none;
  position:fixed;
  top:0; left:0;
  width:100%;
  height:100%;
  background:rgba(0,0,0,0.6);
  justify-content:center;
  align-items:center;
  z-index:1000;
}

.modal-content{
  background:white;
  padding:20px;
  border-radius:14px;
  width:90%;
  max-width:400px;
  box-shadow:0 2px 20px rgba(0,0,0,0.3);
}

.modal-content h2{
  margin-top:0;
  text-align:center;
}

.modal-content input{
  width:100%;
  padding:10px;
  margin:10px 0;
  border-radius:10px;
  border:1px solid #ccc;
}

.modal-content button{
  width:100%;
  padding:10px;
  border:none;
  border-radius:10px;
  background:var(--primary);
  color:white;
  font-weight:700;
  cursor:pointer;
}

.modal-content button:hover{
  background:#e55a00;
}

/* ADMIN PANEL */
#adminPanel{
  max-width:1100px;
  margin:20px auto;
  padding:14px;
  display:none;
  background:white;
  border-radius:12px;
  box-shadow:0 2px 10px rgba(0,0,0,0.08);
}

#adminPanel input{
  padding:8px;
  margin:6px;
  border-radius:8px;
  border:1px solid #ccc;
}
#adminPanel button{
  padding:8px 10px;
  border-radius:8px;
  border:none;
  background:var(--primary);
  color:white;
  font-weight:700;
  cursor:pointer;
}
#adminPanel button:hover{ background:#e55a00; }

.adminGrid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
  gap:10px;
}

.logoutBtn{
  background:#c00;
  margin-top:10px;
}

/* RATING SECTION */
.ratingWrap{
  max-width:1100px;
  margin:20px auto;
  padding:20px;
  background:white;
  border-radius:14px;
  box-shadow:0 2px 10px rgba(0,0,0,0.08);
}

.ratingWrap h2{
  margin-top:0;
}

.ratingRow{
  display:flex;
  gap:10px;
  align-items:center;
  flex-wrap:wrap;
}

.emojiBtn{
  border:1px solid #ddd;
  background:white;
  padding:10px 12px;
  border-radius:12px;
  cursor:pointer;
  font-size:18px;
  transition:0.2s;
}

.emojiBtn.active{
  border-color:var(--primary);
  box-shadow:0 0 0 4px rgba(255,102,0,0.18);
}

#ratingMsg{
  margin-top:10px;
  font-weight:700;
  color:var(--dark);
}

#commentsList{
  margin-top:14px;
}

.commentItem{
  border:1px solid #ddd;
  padding:10px;
  border-radius:12px;
  margin:8px 0;
  background:#fafafa;
}

.commentItem small{
  color:#777;
}

textarea{
  width:100%;
  padding:10px;
  border-radius:12px;
  border:1px solid #ccc;
  margin-top:10px;
  resize:none;
}

/* PAYMENT SECTION */
.payment{
  max-width:1100px;
  margin:40px auto 20px;
  padding:20px;
  background:white;
  border-radius:14px;
  box-shadow:0 2px 10px rgba(0,0,0,0.08);
}

.payment h2{margin-top:0;}
.payment p{margin:6px 0;}

.about{
  max-width:1100px;
  margin:20px auto 40px;
  padding:20px;
  background:#0b1c2d;
  color:white;
  border-radius:14px;
}

/* =========================
   THANK YOU POPUP (ANIMATED)
========================= */
#thankYouPopup{
  display:none;
  position:fixed;
  top:0; left:0;
  width:100%;
  height:100%;
  background:rgba(0,0,0,0.6);
  justify-content:center;
  align-items:center;
  z-index:9999;
  animation: fadeIn 0.3s ease;
}

.popupBox{
  background:white;
  padding:22px 26px;
  border-radius:16px;
  text-align:center;
  box-shadow:0 0 20px rgba(0,0,0,0.35);
  transform: scale(0.8);
  animation: popIn 0.3s ease forwards;
}

@keyframes fadeIn{
  from {opacity:0;}
  to {opacity:1;}
}

@keyframes popIn{
  from {transform: scale(0.8); opacity:0;}
  to {transform: scale(1); opacity:1;}
}
</style>
</head>

<body>

<header>
  <h1>KD Enterprise</h1>
  <p>Electronics & Phone Accessories – Moshi KCMC</p>
</header>

<!-- ADMIN BUTTON -->
<button id="adminToggleBtn" onclick="openAdminModal()">Admin</button>

<!-- SEARCH & FILTER -->
<div class="filterBar">
  <div class="filterButtons">
    <button class="filterBtn active" onclick="filterProducts('All')">All</button>
    <button class="filterBtn" onclick="filterProducts('Phone Accessories')">Phone Accessories</button>
    <button class="filterBtn" onclick="filterProducts('Electronics')">Electronics</button>
    <button class="filterBtn" onclick="filterProducts('Furniture')">Furniture</button>
  </div>

  <input
    id="searchInput"
    type="text"
    placeholder="Search products..."
    oninput="applyFilters()"
  >
</div>

<div class="products" id="products"></div>

<!-- RATING + COMMENTS -->
<div class="ratingWrap">
  <h2>Rate KD Enterprise</h2>

  <div class="ratingRow">
    <button class="emojiBtn" onclick="selectRating(5)">😍 Very Satisfied</button>
    <button class="emojiBtn" onclick="selectRating(4)">🙂 Satisfied</button>
    <button class="emojiBtn" onclick="selectRating(3)">😐 Neutral</button>
    <button class="emojiBtn" onclick="selectRating(2)">😕 Unsatisfied</button>
    <button class="emojiBtn" onclick="selectRating(1)">😡 Very Unsatisfied</button>
  </div>

  <div id="ratingMsg">No rating yet.</div>

  <textarea id="reviewComment" rows="4" placeholder="Write your comment..."></textarea>
  <button style="margin-top:10px;background:var(--primary);color:white;border:none;padding:10px 12px;border-radius:12px;font-weight:700;cursor:pointer;" onclick="submitReview()">Submit Review</button>

  <div id="commentsList"></div>
</div>

<!-- THANK YOU POPUP -->
<div id="thankYouPopup">
  <div class="popupBox">
    <h2>KD Says</h2>
    <p>Thank you for rating 🙏</p>
  </div>
</div>

<!-- ADMIN MODAL -->
<div id="adminModal" class="modal">
  <div class="modal-content">
    <h2>Admin Login</h2>
    <input type="text" id="adminUser" placeholder="Admin Username">
    <input type="password" id="adminPass" placeholder="Admin Password">
    <button onclick="adminLogin()">Login</button>
  </div>
</div>

<!-- ADMIN PANEL -->
<div id="adminPanel">
  <h2>Admin Panel</h2>
  <p>Logged in as <strong>KD</strong></p>

  <div class="adminGrid">
    <input id="newName" placeholder="Name">
    <input id="newPrice" placeholder="Price">
    <input id="newCategory" placeholder="Category">
    <input id="newDesc" placeholder="Description">
    <input id="newImg" placeholder="Image URL">
    <button onclick="addProduct()">Add Product</button>
  </div>

  <hr>

  <h3>Products List</h3>
  <div id="adminList"></div>

  <button class="logoutBtn" onclick="logout()">Logout</button>
</div>

<script>
const SHEET_URL = "https://script.google.com/macros/s/AKfycbw05pfEQ69JKC56uWm1VuPfOG9DVCzfOC0xj7aTBMa0NnzFs1FrwmAyh_IWj7jT232myg/exec";
const REVIEWS_URL = "https://script.google.com/macros/s/AKfycbzOCr7mkxq4ZEoC9wes4J0mOi6klrWDUab9Eb8R9_EjASdKqNMXlo0aTzMBBjIFT9FcHw/exec";

let products = [];
let currentCategory = "All";
let selectedRating = 0;

/* ADMIN LOGIN DETAILS */
const ADMIN_USER = "KD";
const ADMIN_PASS = "KD123";

/* GOOGLE DRIVE IMAGE NORMALIZER */
function normalizeImageURL(url){
  if(!url) return "";
  url = url.trim();
  if(url.includes("drive.google.com")){
    const m = url.match(/id=([a-zA-Z0-9_-]+)/) || url.match(/\/d\/([a-zA-Z0-9_-]+)/);
    if(m) return `https://drive.google.com/uc?export=view&id=${m[1]}`;
  }
  return url;
}

/* FILTER LOGIC */
function applyFilters(){
  const search = document.getElementById("searchInput").value.toLowerCase();
  const filtered = products.filter(p => {
    const name = (p["Name"] || "").toLowerCase();
    const desc = (p["Description"] || "").toLowerCase();
    const cat  = (p["Category"] || "").toLowerCase();

    const matchesSearch = name.includes(search) || desc.includes(search);
    const matchesCategory = currentCategory === "All" || cat === currentCategory.toLowerCase();

    return matchesSearch && matchesCategory;
  });

  renderProducts(filtered);
}

function filterProducts(category){
  currentCategory = category;
  document.querySelectorAll(".filterBtn").forEach(b => b.classList.remove("active"));
  event.target.classList.add("active");
  applyFilters();
}

/* FETCH PRODUCTS */
function fetchProducts(){
  fetch(`${SHEET_URL}?products=true`)
    .then(r=>r.json())
    .then(d=>{
      products=d;
      renderProducts(products);
      renderAdminList(products);
      applyFilters();
    })
    .catch(e=>console.error(e));
}

/* CUSTOMER VIEW */
function renderProducts(prods){
  const c=document.getElementById("products");
  c.innerHTML="";

  prods.forEach(p=>{
    const img=normalizeImageURL(p["Image URL"]);

    c.innerHTML+=`
      <div class="card">
        <div class="card-body">
          <h3>${p["Name"]}</h3>
          <p class="price">${p["Price"] || "N/A"} TZS</p>
          <p>${p["Description"] || ""}</p>

          <div class="actions">
            <a class="see" href="${img}" target="_blank">See Product</a>
            <button onclick="order('${p["Name"]}','${p["Price"]}')">
              Order Now
            </button>
          </div>
        </div>
      </div>`;
  });
}

/* ADMIN LIST */
function renderAdminList(prods){
  const list = document.getElementById("adminList");
  list.innerHTML="";

  prods.forEach((p,i)=>{
    list.innerHTML += `
      <div style="border:1px solid #ccc; padding:10px; margin:8px; border-radius:10px;">
        <div class="adminGrid">
          <input id="aName_${i}" value="${p["Name"]}">
          <input id="aPrice_${i}" value="${p["Price"]}">
          <input id="aCat_${i}" value="${p["Category"]}">
          <input id="aDesc_${i}" value="${p["Description"]}">
          <input id="aImg_${i}" value="${p["Image URL"]}">
        </div>
        <div style="margin-top:10px;">
          <button onclick="updateProduct(${i})">Save</button>
          <button onclick="deleteProduct(${i})" style="background:#c00;">Delete</button>
        </div>
      </div>
    `;
  });
}

/* WHATSAPP ORDER */
function order(name,price){
  const msg = `Hey KD I would like to order ${name} priced at ${price} TZS`;
  window.open("https://wa.me/255748814017?text="+encodeURIComponent(msg));
}

/* ADMIN LOGIN */
function openAdminModal(){
  document.getElementById("adminModal").style.display = "flex";
}

function adminLogin(){
  const user = document.getElementById("adminUser").value;
  const pass = document.getElementById("adminPass").value;

  if(user === ADMIN_USER && pass === ADMIN_PASS){
    sessionStorage.setItem("adminLogged", "true");
    document.getElementById("adminModal").style.display = "none";
    showAdminPanel();
  } else {
    alert("Wrong username or password");
  }
}

function showAdminPanel(){
  document.getElementById("adminPanel").style.display = "block";
  document.getElementById("adminToggleBtn").style.display = "none";
}

function logout(){
  sessionStorage.removeItem("adminLogged");
  document.getElementById("adminPanel").style.display = "none";
  document.getElementById("adminToggleBtn").style.display = "block";
}

/* AUTO LOGIN IF SESSION ACTIVE */
if(sessionStorage.getItem("adminLogged") === "true"){
  showAdminPanel();
}

/* ADD PRODUCT */
function addProduct(){
  const data = {
    Name: document.getElementById("newName").value,
    Price: document.getElementById("newPrice").value,
    Category: document.getElementById("newCategory").value,
    Description: document.getElementById("newDesc").value,
    "Image URL": document.getElementById("newImg").value
  };

  fetch(`${SHEET_URL}?addProduct=true`, {
    method:"POST",
    body: JSON.stringify(data)
  }).then(()=>fetchProducts());
}

/* UPDATE PRODUCT */
function updateProduct(i){
  const data = {
    index: i,
    Name: document.getElementById(`aName_${i}`).value,
    Price: document.getElementById(`aPrice_${i}`).value,
    Category: document.getElementById(`aCat_${i}`).value,
    Description: document.getElementById(`aDesc_${i}`).value,
    "Image URL": document.getElementById(`aImg_${i}`).value
  };

  fetch(`${SHEET_URL}?updateProduct=true`, {
    method:"POST",
    body: JSON.stringify(data)
  }).then(()=>fetchProducts());
}

/* DELETE PRODUCT */
function deleteProduct(i){
  fetch(`${SHEET_URL}?deleteProduct=true`, {
    method:"POST",
    body: JSON.stringify({ index: i })
  }).then(()=>fetchProducts());
}

/* =========================
   RATING + COMMENTS SYSTEM
========================== */

function selectRating(r){
  selectedRating = r;
  document.querySelectorAll(".emojiBtn").forEach(b => b.classList.remove("active"));
  document.querySelectorAll(".emojiBtn")[5-r].classList.add("active");
}

function getEmojiText(r){
  if(r==5) return "😍 Very Satisfied";
  if(r==4) return "🙂 Satisfied";
  if(r==3) return "😐 Neutral";
  if(r==2) return "😕 Unsatisfied";
  return "😡 Very Unsatisfied";
}

function submitReview(){
  const comment = document.getElementById("reviewComment").value.trim();
  if(selectedRating===0){
    alert("Please select a rating first.");
    return;
  }
  if(comment===""){
    alert("Please write a comment.");
    return;
  }

  const data = {
    Rating: selectedRating,
    RatingEmoji: getEmojiText(selectedRating),
    Comment: comment,
    Date: new Date().toLocaleString()
  };

  fetch(`${REVIEWS_URL}?addReview=true`, {
    method:"POST",
    body: JSON.stringify(data)
  }).then(()=>{
    document.getElementById("reviewComment").value="";
    selectedRating=0;
    document.querySelectorAll(".emojiBtn").forEach(b => b.classList.remove("active"));

    showThankYou();
    loadSummary();
    loadComments();
  });
}

function showThankYou(){
  const popup = document.getElementById("thankYouPopup");
  popup.style.display = "flex";

  setTimeout(()=>{
    popup.style.display = "none";
  }, 3000);
}

function loadSummary(){
  fetch(`${REVIEWS_URL}?summary=true`)
    .then(r=>r.json())
    .then(data=>{
      if(!data.count){
        document.getElementById("ratingMsg").innerText = "No rating yet.";
        return;
      }
      document.getElementById("ratingMsg").innerText = `${data.emoji} Average: ${data.avg.toFixed(1)} ⭐ (${data.count} ratings)`;
    });
}

function loadComments(){
  fetch(`${REVIEWS_URL}?reviews=true`)
    .then(r=>r.json())
    .then(data=>{
      const list = document.getElementById("commentsList");
      list.innerHTML = "";
      if(!data.length){
        list.innerHTML = "<p>No comments yet.</p>";
        return;
      }
      data.slice(-5).reverse().forEach(r=>{
        list.innerHTML += `
          <div class="commentItem">
            <strong>${r.RatingEmoji}</strong>
            <p>${r.Comment}</p>
            <small>${r.Date}</small>
          </div>
        `;
      });
    });
}

/* INITIAL LOAD */
fetchProducts();
loadSummary();
loadComments();
</script>

<!-- PAYMENT INFORMATION -->
<div class="payment">
  <h2>Payment Information</h2>
  <div class="adminGrid">
    <div>
      <h3>Tigo Pesa (Lipa Namba)</h3>
      <p><strong>Merchant Number:</strong> 44257855</p>
      <p><strong>Name:</strong> DERICK DANIEL SUNGI</p>
    </div>

    <div>
      <h3>CRDB Bank (Merchant)</h3>
      <p><strong>Merchant Number:</strong> 11607142</p>
      <p><strong>Name:</strong> DERICK DANIEL SUNGI</p>
    </div>
  </div>

  <p style="margin-top:14px;color:#555;font-size:0.9em;">
    After payment, please send confirmation via WhatsApp.
  </p>
</div>

<!-- ABOUT KD ENTERPRISE -->
<div class="about">
  <h2>About KD Enterprise</h2>
  <p>
    KD Enterprise is a local business dealing in electronics, phone accessories,
    and furniture, providing reliable products at affordable prices. We focus on
    fast communication, honest pricing, and customer satisfaction.
  </p>

  <p>
    Orders are handled directly via WhatsApp to ensure quick response and clear
    communication with our customers.
  </p>

  <p style="margin-bottom:0;">
    <strong>CEO:</strong> Derick Daniel Sungi
  </p>
</div>

</body>
</html>
