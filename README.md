<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Shop</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

body{
    background:#f8fbff;
    color:#333;
}

/* Header */
header{
    background:#fff;
    padding:20px 8%;
    display:flex;
    justify-content:space-between;
    align-items:center;
    box-shadow:0 2px 10px rgba(0,0,0,.05);
    position:sticky;
    top:0;
}

.logo{
    font-size:28px;
    font-weight:700;
    color:#6EC1FF;
}

nav a{
    text-decoration:none;
    color:#444;
    margin-left:25px;
    font-weight:500;
}

.cart-btn{
    background:#FFAFCC;
    color:white;
    padding:10px 20px;
    border-radius:30px;
}

/* Hero */
.hero{
    min-height:80vh;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    background:linear-gradient(135deg,#DFF4FF,#FFC8DD);
    padding:50px 20px;
}

.hero-content h1{
    font-size:55px;
    margin-bottom:15px;
}

.hero-content p{
    font-size:20px;
    margin-bottom:30px;
}

.shop-btn{
    display:inline-block;
    padding:15px 35px;
    background:#6EC1FF;
    color:white;
    text-decoration:none;
    border-radius:40px;
    font-weight:600;
    transition:.3s;
}

.shop-btn:hover{
    transform:translateY(-3px);
}

/* Categories */
.section{
    padding:80px 8%;
}

.title{
    text-align:center;
    margin-bottom:40px;
    font-size:36px;
}

.categories{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
    gap:20px;
}

.category{
    background:white;
    padding:30px;
    border-radius:20px;
    text-align:center;
    box-shadow:0 5px 20px rgba(0,0,0,.05);
}

.category h3{
    margin-top:10px;
}

/* Products */
.products{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:25px;
}

.product{
    background:white;
    border-radius:20px;
    overflow:hidden;
    box-shadow:0 5px 20px rgba(0,0,0,.06);
}

.product img{
    width:100%;
    height:250px;
    object-fit:cover;
}

.product-info{
    padding:20px;
}

.price{
    color:#ff5c8a;
    font-size:22px;
    font-weight:700;
    margin:10px 0;
}

.buy-btn{
    width:100%;
    padding:12px;
    border:none;
    background:#6EC1FF;
    color:white;
    border-radius:12px;
    cursor:pointer;
}

/* Footer */
footer{
    background:#fff;
    text-align:center;
    padding:30px;
    margin-top:50px;
}
</style>
</head>

<body>

<header>
    <div class="logo">My Shop</div>

    <nav>
        <a href="#">หน้าแรก</a>
        <a href="#">สินค้า</a>
        <a href="#">โปรโมชั่น</a>
        <a href="#">ติดต่อ</a>
    </nav>

    <a href="#" class="cart-btn">🛒 ตะกร้า</a>
</header>

<section class="hero">
    <div class="hero-content">
        <h1>ยินดีต้อนรับสู่ My Shop</h1>
        <p>ช้อปง่าย ส่งไว ราคาดีที่สุด</p>
        <a href="#" class="shop-btn">เลือกซื้อสินค้า</a>
    </div>
</section>

<section class="section">
    <h2 class="title">หมวดหมู่สินค้า</h2>

    <div class="categories">
        <div class="category">
            <h1>👕</h1>
            <h3>เสื้อผ้า</h3>
        </div>

        <div class="category">
            <h1>👟</h1>
            <h3>รองเท้า</h3>
        </div>

        <div class="category">
            <h1>⌚</h1>
            <h3>นาฬิกา</h3>
        </div>

        <div class="category">
            <h1>🎁</h1>
            <h3>ของขวัญ</h3>
        </div>
    </div>
</section>

<section class="section">
    <h2 class="title">สินค้าขายดี</h2>

    <div class="products">

        <div class="product">
            <img src="https://picsum.photos/400/300?1">
            <div class="product-info">
                <h3>สินค้า A</h3>
                <div class="price">฿299</div>
                <button class="buy-btn">เพิ่มลงตะกร้า</button>
            </div>
        </div>

        <div class="product">
            <img src="https://picsum.photos/400/300?2">
            <div class="product-info">
                <h3>สินค้า B</h3>
                <div class="price">฿399</div>
                <button class="buy-btn">เพิ่มลงตะกร้า</button>
            </div>
        </div>

        <div class="product">
            <img src="https://picsum.photos/400/300?3">
            <div class="product-info">
                <h3>สินค้า C</h3>
                <div class="price">฿499</div>
                <button class="buy-btn">เพิ่มลงตะกร้า</button>
            </div>
        </div>

    </div>
</section>

<footer>
    © 2026 My Shop | All Rights Reserved
</footer>

</body>
</html>
