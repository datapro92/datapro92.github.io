---
layout: null
---

<style>
  body {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 100vh;
    min-height: 100svh;
    margin: 0;
    background: #03040a;
    color: #f8fafc;
  }

  .starfield {
    position: fixed;
    z-index: 0;
    inset: 0;
    overflow: hidden;
    pointer-events: none;
  }

  .star {
    position: absolute;
    width: var(--size);
    height: var(--size);
    border-radius: 50%;
    background: #fff;
    box-shadow: 0 0 calc(var(--size) * 4) rgba(164, 196, 255, 0.9);
    opacity: var(--brightness);
    animation: star-drift var(--duration) ease-in-out var(--delay) infinite alternate;
  }

  @keyframes star-drift {
    to {
      transform: translate3d(var(--drift-x), var(--drift-y), 0);
    }
  }

  .intro {
    position: relative;
    z-index: 1;
    font-size: clamp(2rem, 6vw, 4.5rem);
    line-height: 1.15;
    margin: 0;
    text-align: center;
  }

  #role {
    color: #a5b4fc;
  }

  .page-links {
    position: relative;
    z-index: 1;
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 1.5rem;
    margin-top: 0.75rem;
    font-size: 1.125rem;
  }

  .page-links a {
    color: #c4b5fd;
    opacity: 0.7;
    text-decoration: none;
    transition: opacity 0.2s ease;
  }

  .page-links a:hover,
  .page-links a:focus-visible {
    opacity: 1;
  }

  @media (prefers-reduced-motion: reduce) {
    .star {
      animation: none;
    }
  }
</style>

<div class="starfield" aria-hidden="true"></div>
<h1 class="intro">Hey, I'm Zach. I am a<br><span id="role">software developer.</span></h1>

<nav class="page-links" aria-label="More about me">
  <a href="/resume.html">Resume</a>
  <a href="/contact.html">Contact me</a>
  <a href="/timeline.html">Timeline</a>
</nav>

<script>
  const starfield = document.querySelector(".starfield");
  for (let i = 0; i < 110; i++) {
    const star = document.createElement("span");
    const size = 1 + Math.random() ** 2 * 4;

    star.className = "star";
    star.style.left = `${Math.random() * 100}%`;
    star.style.top = `${Math.random() * 100}%`;
    star.style.setProperty("--size", `${size}px`);
    star.style.setProperty("--brightness", `${0.45 + Math.random() * 0.55}`);
    star.style.setProperty("--drift-x", `${Math.random() * 60 - 30}px`);
    star.style.setProperty("--drift-y", `${Math.random() * 60 - 30}px`);
    star.style.setProperty("--duration", `${80 + Math.random() * 100}s`);
    star.style.setProperty("--delay", `${Math.random() * -150}s`);
    starfield.appendChild(star);
  }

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
