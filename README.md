# Navvy-travels-<!DOCTYPE html><html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NAVVY Travels</title>
<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600&family=Lato&display=swap" rel="stylesheet">
<style>
/* Global Styles */
body {
    margin: 0;
    font-family: 'Lato', sans-serif;
    background-color: #F5F5F5;
    color: #333;
}
h1, h2, h3 {
    font-family: 'Playfair Display', serif;
    color: #1F3B57;
    margin: 0.5em 0;
}
a {
    text-decoration: none;
    color: inherit;
}
button {
    background-color: #6CA0DC;
    color: #fff;
    border: none;
    padding: 0.8em 1.5em;
    border-radius: 5px;
    cursor: pointer;
    font-weight: bold;
}
button:hover {
    background-color: #5B8CC7;
}
.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 1em 2em;
}
/* Hero Section */
.hero {
    background: url('https://images.unsplash.com/photo-1507525428034-b723cf961d3e?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&w=1080') center/cover no-repeat;
    color: #fff;
    height: 80vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
}
.hero h1 {
    font-size: 3em;
}
.hero p {
    font-size: 1.2em;
    margin-bottom: 1em;
}
.hero button {
    font-size: 1em;
}
section {
    padding: 4em 0;
    text-align: center;
}
.features {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 2em;
}
.feature-card {
    background: #fff;
    border-radius: 10px;
    padding: 2em;
    width: 300px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}
.testimonials {
    display: flex;
    flex-direction: column;
    gap: 1.5em;
    max-width: 800px;
    margin: 0 auto;
}
.testimonial {
    background: #fff;
    padding: 1.5em;
    border-radius: 10px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.05);
    font-style: italic;
}
form {
    max-width: 500px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 1em;
}
input, select {
    padding: 0.8em;
    border-radius: 5px;
    border: 1px solid #ccc;
    font-size: 1em;
}
input:focus, select:focus {
    outline: none;
    border-color: #6CA0DC;
}
footer {
    background: #1F3B57;
    color: #fff;
    padding: 2em;
    text-align: center;
}
@media(max-width:768px){
    .features {
        flex-direction: column;
        align-items: center;
    }
    .hero h1 {
        font-size: 2em;
    }
}
</style>
</head>
<body><!-- Hero --><section class="hero">
    <h1>NAVVY Travels</h1>
    <p>Navigate the world with ease — solo travel made simple</p>
    <button onclick="document.getElementById('signup').scrollIntoView({behavior:'smooth'})">Get Free Recommendations</button>
</section><!-- How It Works --><section>
    <h2>How It Works</h2>
    <div class="features">
        <div class="feature-card">
            <h3>Sign Up</h3>
            <p>Create your profile and tell us about your trip.</p>
        </div>
        <div class="feature-card">
            <h3>Get Recommendations</h3>
            <p>Receive 3 hidden spots, hotels, and flight options for free.</p>
        </div>
        <div class="feature-card">
            <h3>Upgrade</h3>
            <p>Move to Planner or Concierge tier for full support and curated trips.</p>
        </div>
    </div>
</section><!-- Free Signup --><section id="signup">
    <h2>Start Your Journey</h2>
    <form id="freeForm">
        <input type="text" placeholder="Your Name" required>
        <input type="email" placeholder="Email Address" required>
        <input type="text" placeholder="Destination" required>
        <input type="text" placeholder="Travel Dates" required>
        <input type="number" placeholder="Budget (USD)" required>
        <button type="submit">Get Free Recommendations</button>
    </form>
</section><!-- Planner Tier --><section>
    <h2>Planner Tier</h2>
    <p>Upgrade for a detailed itinerary, packing checklist, and limited chat support.</p>
    <button>Upgrade to Planner</button>
</section><!-- Concierge Tier --><section>
    <h2>Concierge Tier</h2>
    <p>24/7 dedicated agent, visa processing, emergency support, and local insider tips.</p>
    <button>Book Concierge Trip</button>
</section><!-- Trip Dashboard --><section>
    <h2>Your Trip Dashboard (Sample)</h2>
    <div class="feature-card">
        <h3>Paris Getaway</h3>
        <p>Flight: JFK → CDG</p>
        <p>Hotel: Le Marais Boutique</p>
        <p>Itinerary: Louvre → Montmartre → Seine Cruise</p>
        <button>Chat with Your NAVVY Agent</button>
    </div>
</section><!-- Testimonials --><section>
    <h2>What Our Travellers Say</h2>
    <div class="testimonials">
        <div class="testimonial">"NAVVY made my first solo trip effortless — I felt safe every step of the way!" — Ada</div>
        <div class="testimonial">"I loved the hidden spots NAVVY recommended — never would have found them myself!" — Chike</div>
    </div>
</section><!-- Footer --><footer>
    <p>&copy; 2026 NAVVY Travels</p>
    <p>Follow us: Instagram | WhatsApp | Email</p>
</footer><script>
document.getElementById('freeForm').addEventListener('submit', function(e){
    e.preventDefault();
    alert('Thanks! Your free recommendations are on the way.');
});
</script></body>
</html>
