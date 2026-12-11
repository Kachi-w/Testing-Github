<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="style.css">
  <title>Simple Profile Card</title>
</head>
<body>
  <main class="card">
    <div class="avatar">JD</div>
    <h1>Favour Chinoye</h1>
    <p class="role">Frontend Developer</p>
    <p class="bio">Building clean, accessible interfaces for the web. Always learning something new.</p>
    <button class="btn" onclick="alert('Thanks for connecting!')">Connect</button>
  </main>

</body>
<style>
 * {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: system-ui, -apple-system, sans-serif;
  background-color: #f0f4f8;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  color: #1e293b;
}

.card {
  background: #ffffff;
  width: 320px;
  padding: 2rem;
  border-radius: 16px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08);
  text-align: center;
}

.avatar {
  width: 72px;
  height: 72px;
  margin: 0 auto 1rem;
  background: linear-gradient(135deg, #3b82f6, #6366f1);
  color: white;
  font-size: 1.5rem;
  font-weight: bold;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

h1 {
  font-size: 1.35rem;
  margin-bottom: 0.25rem;
}

.role {
  color: #6366f1;
  font-weight: 600;
  font-size: 0.9rem;
  margin-bottom: 1rem;
}

.bio {
  font-size: 0.95rem;
  line-height: 1.5;
  color: #64748b;
  margin-bottom: 1.5rem;
}

.btn {
  background-color: #3b82f6;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
  width: 100%;
  transition: background-color 0.2s ease, transform 0.1s ease;
}

.btn:hover {
  background-color: #2563eb;
}

.btn:active {
  transform: scale(0.98);
} 
</style>
</html>
