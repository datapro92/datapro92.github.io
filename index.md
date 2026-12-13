---
layout: null
---

<style>
  body {
    display: grid;
    min-height: 100vh;
    min-height: 100svh;
    place-items: center;
    margin: 0;
  }

  .intro {
    font-size: clamp(2rem, 6vw, 4.5rem);
    line-height: 1.15;
    margin: 0;
    text-align: center;
  }

#role {
  color: #4f46e5;
}
</style>

<h1 class="intro">Hey, I'm Zach. I am a<br><span id="role">software developer.</span></h1>

<script>
  const roles = [
    "software developer.",
    "data engineer.",
    "backend developer.",
    "husband.",
    "cat dad.",
    "dog dad."
  ];
  let roleIndex = 0;
  const roleElement = document.getElementById("role");

  window.setInterval(() => {
    roleIndex = (roleIndex + 1) % roles.length;
    roleElement.textContent = roles[roleIndex];
  }, 2500);
</script>
