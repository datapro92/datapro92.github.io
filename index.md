---
title: Hey, I'm Zach
layout: default
---

<style>
  .site-header,
  .site-footer {
    display: none;
  }

  .page-content {
    display: grid;
    min-height: 100vh;
    min-height: 100svh;
    place-items: center;
    padding: 0;
  }

  .page-content > .wrapper {
    box-sizing: border-box;
    max-width: none;
    width: 100%;
  }

  .home {
    text-align: center;
  }

  .intro {
    font-size: clamp(2rem, 6vw, 4.5rem);
    line-height: 1.15;
    margin: 0;
  }
</style>

<h1 class="intro">Hey, I'm Zach. A <span id="role">software developer</span></h1>

<script>
  const roles = [
    "software developer",
    "data engineer",
    "backend developer",
    "leader",
    "husband"
  ];
  let roleIndex = 0;
  const roleElement = document.getElementById("role");

  window.setInterval(() => {
    roleIndex = (roleIndex + 1) % roles.length;
    roleElement.textContent = roles[roleIndex];
  }, 2500);
</script>
title: Hey, I'm Zach
layout: default
---

<style>
  .site-header,
  .site-footer {
    display: none;
  }

  .page-content {
    display: grid;
    min-height: 100vh;
    min-height: 100svh;
    place-items: center;
    padding: 0;
  }

  .page-content > .wrapper {
    box-sizing: border-box;
    max-width: none;
    width: 100%;
  }

  .home {
    text-align: center;
  }

  .intro {
    font-size: clamp(2rem, 6vw, 4.5rem);
    line-height: 1.15;
    margin: 0;
  }
</style>

<h1 class="intro">Hey, I'm Zach. A <span id="role">software developer</span></h1>

<script>
  const roles = [
    "software developer",
    "data engineer",
    "backend developer",
    "leader",
    "husband",
    "cat dad",
    "dog dad"
  ];
  let roleIndex = 0;
  const roleElement = document.getElementById("role");

  window.setInterval(() => {
    roleIndex = (roleIndex + 1) % roles.length;
    roleElement.textContent = roles[roleIndex];
  }, 2500);
</script>
