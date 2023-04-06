## ``<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en">
<head>
  <meta charset="UTF-8">
  <title>About Us</title>
</head>
<style>
/* Default styles */
body {
	font-family: Arial, sans-serif;
	margin: 0;
	padding: 0;
}
header {
	background-color: hsl(0, 8%, 95%);
	color: #fc0808;
	padding: 20px;
}
nav {
	display: flex;
	flex-direction: row;
	justify-content: space-between;
	align-items: center;
}
nav ul {
	list-style: none;
	display: flex;
	flex-direction: row;
}
nav ul li {
	margin-right: 20px;
}
nav ul li:last-child {
	margin-right: 0;
}
nav a {
	color: #1111db;
	text-decoration: none;
	background-color: #f1f1f5;
}
main {
	padding: 20px;
}
section {
	margin-bottom: 20px;
}
h1, h2, h4, h5, h6 {
	margin: 0;
	color: #f70909;
}
h3 {
	color: #1708e6;
}
p {text-align: center;
color: #333;
word-spacing: 1.5cap;}

button {
	background-color: #333;
	color: #fff;
	padding: 10px;
	border: none;
	border-radius: 5px;
	cursor: pointer;
}
footer {
	background-color: #333;
	color: #fff;
	padding: 20px;
	text-align: center;
}

/* Media queries for responsive design */
@media only screen and (max-width: 768px) {
	nav {
		flex-direction: column;
	}
	nav ul {
		flex-direction: column;
	}
	nav ul li {
		margin-right: 0;
		margin-bottom: 10px;
		background-color: #1708e6;
	}
	header {
		padding: 10px;
	}
	main {
		padding: 10px;
	}
}
</style>
<body>
  <header>
    <h1>About Us</h1>
  </header>
  <section>
    <h2>Who We Are</h2>
    <p>             We are a team of passionate individuals dedicated to providing high-quality products and services to our customers. Our mission is to make a positive impact on people's lives by creating innovative solutions that meet their needswas, founded in Kabale  in 2012 by dynamic IT professionals and Computer engineers under registrar of companies No. 152279 with a practical approach to customer service.

        We have the capacity to manage large scale IT projects while also focusing on service and maintenance of IT Equipment. Our priority is you; with an eye for smart and affordable technology we can provide you with the best equipment and the best custom software as for your business or organization.
        
        Today, we are privileged to connect with thousands of customers every year with exceptional products and over 500 customers enjoying our Computer Networks and Security, software development services, Computer Hardware repair and Maintenance in East Africa.
        
        ifotech was founded in Kabale 2012 by dynamic IT professionals and Computer engineers under registrar of companies No. 152279 with a practical approach to customer service.
        
        We have the capacity to manage large scale IT projects while also focusing on service and maintenance of IT Equipment. Our priority is you; with an eye for smart and affordable technology we can provide you with the best equipment and the best custom software as for your business or organization.
        
        Today, we are privileged to connect with thousands of customers every year with exceptional products and over 500 customers enjoying our Computer Networks and Security, software development services, Computer Hardware repair and Maintenance in East Africa..</p>
  </section>
  <section>
    <h2>Our Team</h2>
    <ul>
      <li>Atuhire Derick - CEO</li>
	  <img src="CEO.jpg" alt="CEO ">,
      <li>WETWORTH MILLER - CTO</li>
      <li>WILLIAM FITCHINER - CFO</li>
      <li>SARAH LEE - COO</li>
    </ul>
  </section>
  <footer>
    <p>&copy; 2023 ifotech. All rights reserved.</p>
  </footer>
</body>
</html>
