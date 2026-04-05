<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RENTAL PAGE</title>
<style>
body {font-family: Arial, sans-serif; margin:0; background:#0f172a; color:#fff;}
header {background:#020617; padding:20px; text-align:center; font-size:28px; font-weight:bold;}
.section {padding:20px;}
.card {background:#1e293b; padding:15px; margin:15px 0; border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.5);} 
button {background:#22c55e; border:none; padding:10px 15px; border-radius:8px; cursor:pointer; color:#000; font-weight:bold;}
img {width:100%; border-radius:10px; margin-bottom:10px;}
footer {background:#020617; padding:20px; text-align:center;}
</style>
<script>
function bookNow(item) {
  let message = `Booking Request:%0AItem: ${item}%0AContact: 8286538777`;
  window.open(`https://wa.me/918286538777?text=${message}`, '_blank');
}
</script>
</head>
<body>
<header>🚗 RENTAL PAGE</header>

<div class="section">
<h2>Cars</h2>

<div class="card">
<img src="https://source.unsplash.com/400x200/?mahindra-thar"/>
<h3>Mahindra Thar (Black)</h3>
<p>12 hrs: ₹3500 → Offer ₹3000 (150km)</p>
<p>24 hrs: ₹5000 → Offer ₹4500 (300km)</p>
<button onclick="bookNow('Mahindra Thar')">Book Now</button>
</div>

<div class="card">
<img src="https://source.unsplash.com/400x200/?maruti-swift"/>
<h3>Maruti Swift</h3>
<p>12 hrs: ₹2000 → Offer ₹1699</p>
<p>24 hrs: ₹3000 → Offer ₹2500</p>
<button onclick="bookNow('Maruti Swift')">Book Now</button>
</div>

<div class="card">
<img src="https://source.unsplash.com/400x200/?maruti-ertiga"/>
<h3>Maruti Ertiga</h3>
<p>12 hrs: ₹2500 → Offer ₹2000</p>
<p>24 hrs: ₹3000 → Offer ₹2699</p>
<button onclick="bookNow('Maruti Ertiga')">Book Now</button>
</div>

<div class="card">
<img src="https://source.unsplash.com/400x200/?toyota-car"/>
<h3>Toyota Urban Cruiser Taisor S Plus (Red)</h3>
<p>12 hrs: ₹2500 → Offer ₹1800</p>
<p>24 hrs: ₹3000 → Offer ₹2200</p>
<button onclick="bookNow('Toyota Taisor')">Book Now</button>
</div>

</div>

<div class="section">
<h2>Bikes</h2>

<div class="card">
<img src="https://source.unsplash.com/400x200/?royal-enfield"/>
<h3>Royal Enfield</h3>
<p>12 hrs: ₹1000</p>
<p>24 hrs: ₹1699</p>
<button onclick="bookNow('Royal Enfield')">Book Now</button>
</div>

<div class="card">
<img src="https://source.unsplash.com/400x200/?pulsar-bike"/>
<h3>NS Pulsar</h3>
<p>12 hrs: ₹900</p>
<p>24 hrs: ₹1499</p>
<button onclick="bookNow('NS Pulsar')">Book Now</button>
</div>

<div class="card">
<img src="https://source.unsplash.com/400x200/?gt650"/>
<h3>Royal Enfield GT 650</h3>
<p>12 hrs: ₹2500</p>
<p>24 hrs: ₹3500</p>
<button onclick="bookNow('GT 650')">Book Now</button>
</div>

<div class="card">
<img src="https://source.unsplash.com/400x200/?yamaha-mt15"/>
<h3>MT 15</h3>
<p>12 hrs: ₹1000</p>
<p>24 hrs: ₹1499</p>
<button onclick="bookNow('MT 15')">Book Now</button>
</div>

</div>

<div class="section">
<h2>Cameras</h2>

<div class="card">
<img src="https://source.unsplash.com/400x200/?camera"/>
<h3>Nikon Z50</h3>
<p>Half Day: ₹650</p>
<p>Full Day: ₹1100</p>
<button onclick="bookNow('Nikon Z50')">Book Now</button>
</div>

</div>

<div class="section">
<h2>Payment</h2>
<p>Pay via UPI (PhonePe / Google Pay)</p>
<p>After payment, booking details will be shared on WhatsApp.</p>
</div>

<footer>
<p>Contact: 8286538777</p>
<p>📍 Location: Karur</p>
</footer>

</body>
</html>
