``<!DOCTYPE html>
<html>
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>Contact Us - My Website</title>
	<link rel="stylesheet" href="style.css">
</head>
<body>
	<main>
		<section><h2>Contact Us</h2>
			<p>You can contact us in the following ways:</p>
			<ul>
				<li><strong>WhatsApp:</strong> <a href="https://wa.me/+256-773326371">+256-773326371</a></li>
				<li><strong>Call:</strong> <a href="tel:+256-773326371">+256-773326371</a></li>
				<li><strong>Email:</strong> <a href="mailto:info@mywebsite.com">info@mywebsite.com</a></li>
				<li><strong>Helpline:</strong> <a href="tel:+256740757539">+256740757539</a></li>
			</ul>
			<p>Alternatively, you can fill out the form below to send us a message:</p>

			<form action="submit-form.php" method="post">
				<label for="name">Name:</label>
				<input type="text" id="name" name="name" required>
				<label for="email">Email:</label>
				<input type="email" id="email" name="email" required>
				<label for="subject">Subject:</label>
				<input type="text" id="subject" name="subject" required>
				<label for="message">Message:</label>
				<textarea id="message" name="message" required></textarea>
				<button type="submit">Submit</button>
			</form>
		</section>
	</main>
	<footer>
		<p>&copy; 2023 ifotech uganda</p>
	</footer>
</body>
</html>
