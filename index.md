---
layout: null
---

<style>
  html {
    scroll-behavior: smooth;
    scroll-snap-type: y mandatory;
  }

  body {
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

  .hero {
    position: relative;
    z-index: 1;
    display: flex;
    min-height: 100vh;
    min-height: 100svh;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    box-sizing: border-box;
    padding: 2rem 1rem 5rem;
    scroll-snap-align: start;
    scroll-snap-stop: always;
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
    margin: 0.75rem 0 0;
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

  .scroll-cue {
    position: absolute;
    bottom: 1.5rem;
    left: 50%;
    color: #c4b5fd;
    font-size: 2rem;
    line-height: 1;
    text-decoration: none;
    transform: translateX(-50%);
  }

  .scroll-cue span {
    display: inline-block;
    animation: scroll-cue-bounce 2s ease-in-out infinite;
  }

  .scroll-cue:focus-visible {
    outline: 2px solid #c4b5fd;
    outline-offset: 0.35rem;
  }

  @keyframes scroll-cue-bounce {
    50% {
      transform: translateY(0.4rem);
    }
  }

  .life-timeline {
    --timeline-accent: #a78bfa;
    --timeline-ink: #e2e8f0;
    position: relative;
    z-index: 1;
    box-sizing: border-box;
    width: 100%;
    min-height: 100vh;
    min-height: 100svh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 1rem 0 2rem;
    color: var(--timeline-ink);
    scroll-snap-align: start;
    scroll-snap-stop: always;
  }

  .timeline-controls {
    display: flex;
    justify-content: flex-end;
    gap: 0.5rem;
    padding: 0 clamp(1rem, 3vw, 3rem);
    margin-bottom: 0.75rem;
  }

  .timeline-controls button {
    border: 1px solid #475569;
    border-radius: 0.4rem;
    padding: 0.45rem 0.8rem;
    background: #111827;
    color: #e2e8f0;
    cursor: pointer;
  }

  .timeline-controls button:hover:not(:disabled) {
    border-color: var(--timeline-accent);
    color: var(--timeline-accent);
  }

  .timeline-controls button:disabled {
    cursor: default;
    opacity: 0.45;
  }

  .timeline-scroller {
    width: 100%;
    overflow-x: auto;
    overflow-y: hidden;
    cursor: grab;
    scrollbar-color: #8b7df0 #1e293b;
    scrollbar-width: thin;
    touch-action: pan-x;
    -webkit-overflow-scrolling: touch;
  }

  .timeline-scroller:focus-visible {
    outline: 3px solid #8b7df0;
    outline-offset: 3px;
  }

  .timeline-scroller.is-dragging {
    cursor: grabbing;
    user-select: none;
  }

  .timeline-track {
    position: relative;
    display: flex;
    width: max-content;
    min-width: 100%;
    height: clamp(34rem, calc(100svh - 14rem), 55rem);
    padding: 0 4rem;
  }

  .timeline-track::before {
    position: absolute;
    top: 50%;
    right: 0;
    left: 0;
    height: 3px;
    background: linear-gradient(90deg, #a5b4fc, var(--timeline-accent), #67e8f9);
    content: "";
    transform: translateY(-50%);
  }

  .timeline-event {
    position: relative;
    flex: 0 0 17rem;
    height: 100%;
  }

  .timeline-event::after {
    position: absolute;
    left: 50%;
    width: 2px;
    background: #818cf8;
    content: "";
    transform: translateX(-50%);
  }

  .timeline-event:nth-child(odd)::after {
    bottom: 50%;
    height: 2.25rem;
  }

  .timeline-event:nth-child(even)::after {
    top: 50%;
    height: 2.25rem;
  }

  .timeline-marker {
    position: absolute;
    z-index: 1;
    top: 50%;
    left: 50%;
    width: 1.15rem;
    height: 1.15rem;
    padding: 0;
    border: 3px solid #03040a;
    border-radius: 50%;
    background: var(--timeline-accent);
    box-shadow: 0 0 0 2px var(--timeline-accent), 0 0 0.75rem #a78bfa99;
    cursor: pointer;
    transform: translate(-50%, -50%);
  }

  .timeline-marker:focus-visible {
    outline: 3px solid #f8fafc;
    outline-offset: 4px;
  }

  .timeline-event.is-selected .timeline-marker {
    background: #e879f9;
    box-shadow: 0 0 0 2px #c026d3, 0 0 1rem #e879f9;
  }

  .timeline-card {
    position: absolute;
    left: 50%;
    box-sizing: border-box;
    width: 14rem;
    min-height: 10rem;
    padding: 0.9rem 1rem;
    border: 1px solid #334155;
    border-radius: 0.65rem;
    background: #0b1220;
    color: #e2e8f0;
    box-shadow: 0 0.35rem 1rem #0008;
    transform: translateX(-50%);
    transition: border-color 0.2s ease, box-shadow 0.2s ease;
  }

  .timeline-event:nth-child(odd) .timeline-card {
    bottom: calc(50% + 2.75rem);
  }

  .timeline-event:nth-child(even) .timeline-card {
    top: calc(50% + 2.75rem);
  }

  .timeline-event.is-selected .timeline-card {
    border-color: var(--timeline-accent);
    box-shadow: 0 0.35rem 1rem #a78bfa33;
  }

  .timeline-date {
    display: block;
    margin-bottom: 0.35rem;
    color: var(--timeline-accent);
    font-size: 0.85rem;
    font-weight: 700;
    letter-spacing: 0.04em;
    text-transform: uppercase;
  }

  .timeline-card h3 {
    margin: 0 0 0.45rem;
    color: #f8fafc;
    font-size: 1rem;
    line-height: 1.3;
  }

  .timeline-card p {
    margin: 0;
    font-size: 0.9rem;
    line-height: 1.45;
  }

  .timeline-status {
    min-height: 1.5em;
    padding: 0 clamp(1rem, 3vw, 3rem);
    margin: 0.65rem 0 0;
    color: #cbd5e1;
    font-size: 0.9rem;
  }

  @media (prefers-reduced-motion: reduce) {
    html {
      scroll-behavior: auto;
      scroll-snap-type: y proximity;
    }

    .star,
    .timeline-card,
    .scroll-cue span {
      animation: none;
      transition: none;
    }
  }
</style>

<div class="starfield" aria-hidden="true"></div>
<section class="hero" aria-label="Introduction">
  <h1 class="intro">Hey, I'm Zach. I am a<br><span id="role">software developer.</span></h1>
  <nav class="page-links" aria-label="More about me">
    <a href="/resume.html">Resume</a>
    <a href="/contact.html">Contact me</a>
  </nav>
  <a class="scroll-cue" href="#timeline" aria-label="Scroll to timeline"><span aria-hidden="true">↓</span></a>
</section>

<section class="life-timeline" id="timeline" aria-label="Interactive life timeline">

  <div class="timeline-controls" aria-label="Timeline navigation">
    <button class="timeline-back" type="button" aria-label="Move timeline left">← Earlier</button>
    <button class="timeline-forward" type="button" aria-label="Move timeline right">Later →</button>
  </div>

  <div class="timeline-scroller" tabindex="0" aria-label="Scrollable timeline. Use the left and right arrow keys to move.">
    <div class="timeline-track">
      <article class="timeline-event is-selected" data-title="Education at Thiel College">
        <button class="timeline-marker" type="button" aria-label="Select 2014: Education at Thiel College" aria-pressed="true"></button>
        <div class="timeline-card">
          <span class="timeline-date">2014</span>
          <h3>Education at Thiel College</h3>
          <p>Earned a B.A. in Mathematics and Computer Science, an A.A. in Management of Information Systems, and a minor in Mathematics.</p>
        </div>
      </article>

      <article class="timeline-event" data-title="Data Engineer at Parker Hannifin">
        <button class="timeline-marker" type="button" aria-label="Select January 2015: Data Engineer at Parker Hannifin" aria-pressed="false"></button>
        <div class="timeline-card">
          <span class="timeline-date">January 2015</span>
          <h3>Data Engineer</h3>
          <p>Joined Parker Hannifin, building ETL solutions for sales and marketing data and modeling database schemas.</p>
        </div>
      </article>

      <article class="timeline-event" data-title="Treasurer service begins">
        <button class="timeline-marker" type="button" aria-label="Select May 2017: Treasurer service begins" aria-pressed="false"></button>
        <div class="timeline-card">
          <span class="timeline-date">May 2017</span>
          <h3>Community service</h3>
          <p>Began serving as Treasurer for the Sigma Phi Epsilon Alumni Volunteer Corporation of Pennsylvania Nu.</p>
        </div>
      </article>

      <article class="timeline-event" data-title="Database Developer II at Weyerhaeuser">
        <button class="timeline-marker" type="button" aria-label="Select November 2019: Database Developer II at Weyerhaeuser" aria-pressed="false"></button>
        <div class="timeline-card">
          <span class="timeline-date">November 2019</span>
          <h3>Database Developer II</h3>
          <p>Joined Weyerhaeuser to develop database and ETL solutions, including Azure, SSIS, and Apache Spark.</p>
        </div>
      </article>

      <article class="timeline-event" data-title="Microsoft Azure Data Fundamentals certification">
        <button class="timeline-marker" type="button" aria-label="Select August 2023: Microsoft Azure Data Fundamentals certification" aria-pressed="false"></button>
        <div class="timeline-card">
          <span class="timeline-date">August 2023</span>
          <h3>Azure certification</h3>
          <p>Earned the Microsoft Azure Data Fundamentals certification.</p>
        </div>
      </article>

      <article class="timeline-event" data-title="Treasurer service concludes">
        <button class="timeline-marker" type="button" aria-label="Select May 2024: Treasurer service concludes" aria-pressed="false"></button>
        <div class="timeline-card">
          <span class="timeline-date">May 2024</span>
          <h3>Community service</h3>
          <p>Concluded seven years of service as Treasurer for the alumni volunteer corporation.</p>
        </div>
      </article>

      <article class="timeline-event" data-title="Database Developer III at Weyerhaeuser">
        <button class="timeline-marker" type="button" aria-label="Select November 2024: Database Developer III at Weyerhaeuser" aria-pressed="false"></button>
        <div class="timeline-card">
          <span class="timeline-date">November 2024</span>
          <h3>Database Developer III</h3>
          <p>Moved into a senior role focused on technical leadership, database performance, delivery, and data governance.</p>
        </div>
      </article>

      <article class="timeline-event" data-title="Cisco Network Basics certification">
        <button class="timeline-marker" type="button" aria-label="Select November 2026: Cisco Network Basics certification" aria-pressed="false"></button>
        <div class="timeline-card">
          <span class="timeline-date">November 2026</span>
          <h3>Cisco certification</h3>
          <p>Earned the Cisco Network Basics certification.</p>
        </div>
      </article>
    </div>
  </div>

  <p class="timeline-status" aria-live="polite">Selected: Education at Thiel College</p>
</section>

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

  const scroller = document.querySelector(".timeline-scroller");
  const backButton = document.querySelector(".timeline-back");
  const forwardButton = document.querySelector(".timeline-forward");
  const status = document.querySelector(".timeline-status");
  const events = Array.from(document.querySelectorAll(".timeline-event"));
  const reducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;

  function updateTimelineControls() {
    backButton.disabled = scroller.scrollLeft <= 1;
    forwardButton.disabled = scroller.scrollLeft + scroller.clientWidth >= scroller.scrollWidth - 1;
  }

  backButton.addEventListener("click", () => {
    scroller.scrollBy({ left: -scroller.clientWidth * 0.8, behavior: reducedMotion ? "auto" : "smooth" });
  });

  forwardButton.addEventListener("click", () => {
    scroller.scrollBy({ left: scroller.clientWidth * 0.8, behavior: reducedMotion ? "auto" : "smooth" });
  });

  scroller.addEventListener("scroll", updateTimelineControls);
  window.addEventListener("resize", updateTimelineControls);
  updateTimelineControls();

  for (const event of events) {
    const marker = event.querySelector(".timeline-marker");

    marker.addEventListener("click", () => {
      for (const otherEvent of events) {
        const selected = otherEvent === event;
        otherEvent.classList.toggle("is-selected", selected);
        otherEvent.querySelector(".timeline-marker").setAttribute("aria-pressed", String(selected));
      }

      status.textContent = `Selected: ${event.dataset.title}`;
      const eventCenter = event.offsetLeft + event.offsetWidth / 2;
      scroller.scrollTo({
        left: eventCenter - scroller.clientWidth / 2,
        behavior: reducedMotion ? "auto" : "smooth"
      });
    });
  }

  let dragStartX;
  let dragStartScroll;

  scroller.addEventListener("pointerdown", (event) => {
    if (event.pointerType !== "mouse" || event.button !== 0 || event.target.closest("button")) {
      return;
    }

    dragStartX = event.clientX;
    dragStartScroll = scroller.scrollLeft;
    scroller.setPointerCapture(event.pointerId);
    scroller.classList.add("is-dragging");
    event.preventDefault();
  });

  scroller.addEventListener("pointermove", (event) => {
    if (dragStartX !== undefined) {
      scroller.scrollLeft = dragStartScroll - (event.clientX - dragStartX);
    }
  });

  function endTimelineDrag() {
    dragStartX = undefined;
    scroller.classList.remove("is-dragging");
  }

  scroller.addEventListener("pointerup", endTimelineDrag);
  scroller.addEventListener("pointercancel", endTimelineDrag);
  scroller.addEventListener("lostpointercapture", endTimelineDrag);
</script>
