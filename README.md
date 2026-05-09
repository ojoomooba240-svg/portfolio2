<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Eatery Portfolio | Clean Style</title>
    <style>
        body { font-family: 'Georgia', serif; background: #fff; color: #111; margin: 0; }
        .nav { padding: 30px; display: flex; justify-content: space-between; border-bottom: 1px solid #eee; }
        .section { display: flex; align-items: center; padding: 80px; flex-wrap: wrap; }
        .text-area { flex: 1; min-width: 300px; padding-right: 50px; }
        .img-area { flex: 1; min-width: 300px; height: 500px; background: #f4f4f4; border-radius: 5px; }
        .btn-black { background: #000; color: #fff; padding: 20px 40px; text-decoration: none; display: inline-block; margin-top: 20px; font-family: sans-serif; text-transform: uppercase; letter-spacing: 2px; }
        .bank-overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(255,255,255,0.95); display: none; align-items: center; justify-content: center; text-align: center; }
    </style>
</head>
<body>
    <div class="nav">
        <strong>CHICKEN & CO.</strong>
        <span>SAGAMU, OGUN STATE</span>
    </div>

    <div class="section">
        <div class="text-area">
            <h1 style="font-size: 4rem;">The Chicken Pie.</h1>
            <p style="font-size: 1.2rem; line-height: 1.8;">Our legendary golden crust, handcrafted daily. A Sagamu favorite that defines the Chicken & CO experience. Perfectly seasoned, always fresh.</p>
            <div style="font-size: 2rem; margin: 20px 0;">₦1,200</div>
            <a href="#" class="btn-black" onclick="document.getElementById('pay').style.display='flex'">Transfer & Order</a>
        </div>
        <img src="https://images.unsplash.com/photo-1628191010210-a59de33e5941?auto=format&fit=crop&w=600&q=80" class="img-area">
    </div>

    <div id="pay" class="bank-overlay">
        <div>
            <h2>Direct Bank Transfer</h2>
            <p>ZENITH BANK | 1022334455</p>
            <p>CHICKEN & CO EATERY</p>
            <a href="https://wa.me/2348102780392" class="btn-black">I Have Paid (Send Receipt)</a>
            <br><br>
            <a href="#" onclick="document.getElementById('pay').style.display='none'">Cancel</a>
        </div>
    </div>
</body>
</html>
