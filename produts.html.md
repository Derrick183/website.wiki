``<!DOCTYPE html>
<html>
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>Products - My Website</title>
	<link rel="stylesheet" href="style.css">
</head>
<style>
	h2 {
		color: rgb(248, 4, 4);
		text-decoration: antiquewhite;
	}
.products {
	display: flex;
	flex-wrap: wrap;
	justify-content: space-around;
	flex-direction: row;
}
.product {
	width: 300px;
	margin: 20px;
	text-align: center;
	box-shadow: 0px 0px 5px rgba(0, 0, 0, 0.2);
	padding: 10px;
}	

.product img {
	width: 100%;
	height: auto;
	margin-bottom: 10px;
}

.product h3 {
	font-size: 1.5em;
	margin-bottom: 10px;
}

.product p {
	margin-bottom: 10px;
}

.price {
	font-weight: bold;
	color: green;
}

button {
	background-color: green;
	color: white
}
</style>
<body>
	<header>
			<h2>Our Products</h2>
			<div class="product">
				<img src="download.jpg" alt="Product 1">
				<h3>software programming</h3>
				<p>WE DEVELOP AND CREATE SOFTWARES</p>
				<p class="price"> ush </p>
				<button>Add to Cart</button>
			</div>
			<div class="product">
				<img src="images.jpg" alt="Product 2">
				<h3>Website design</h3>
				<p>We design business personal , company ,and organisational websites </p>
				<p class="price">burgaining</p>
				<button>Add to Cart</button>
			</div>
			<div class="product">
				<img src="graphic.jpg" alt="Product 3">
				<h3>Graphic design</h3>
				<p>We design ,logos ,banners, video editing, photo editing, and many more</p>
				<p class="price">$199.99</p>
				<button>Add to Cart</button>
			</div>
		</section>
	</main>
	<footer>
		<p>&copy; 2023 All rights rerserved</p>
	</footer>
</body>
</html>
