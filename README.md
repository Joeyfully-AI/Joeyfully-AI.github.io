---
layout: page
title: About
---

I am an undergraduate student in Artificial Intelligence at [Xiamen University](https://www.xmu.edu.cn/), advised by [Fei Chao](https://cogsci.xmu.edu.cn/info/1034/1249.htm). I expect to graduate in June 2027.

My research interests lie in robot learning, particularly imitation learning and robotic manipulation. I am interested in how robots learn from experience, what makes certain experiences valuable for learning, and how learned policies can behave reliably in the physical world.

Recently, I have been particularly interested in learning from imperfect demonstrations, failure recovery, and long-horizon manipulation. I am also exploring how robots can learn to coordinate with others when multiple solutions are possible. 

I am currently **open to research opportunities** in robot learning and manipulation.


## News

* **[Sep, 2026]** Joined the **Embodied Robotics** course at Xiamen University as a Teaching Assistant, contributing to hands-on laboratory design and technical instruction.

* **[Jun, 2026]** **PhysReflect-VLA** was accepted to **IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS 2026)**.

* **[Jun, 2026]** **PAMAE** was accepted to **IEEE International Conference on Systems, Man, and Cybernetics (SMC 2026)**.

## Selected Research

<style>
.research-item {
  display: flex;
  align-items: flex-start;
  gap: 24px;
  margin-bottom: 34px;
}

/* Fixed research thumbnail */
.research-image {
  flex: 0 0 280px;
  width: 280px;
  aspect-ratio: 16 / 9;
  overflow: hidden;
  border-radius: 6px;
}

.research-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  display: block;
}

.research-content {
  flex: 1;
  min-width: 0;
  font-size: 15.5px;
  line-height: 1.45;
}

.research-title {
  font-size: 18px;
  font-weight: 700;
  line-height: 1.28;
  margin: 0 0 5px 0;
}

.research-authors {
  font-size: 15.5px;
  line-height: 1.4;
  margin: 0 0 3px 0;
}

.research-venue {
  font-size: 15.5px;
  font-style: italic;
  line-height: 1.4;
  margin: 0 0 6px 0;
}

.research-links {
  font-size: 15.5px;
  line-height: 1.4;
  margin: 0 0 10px 0;
}

.research-links a {
  margin-right: 12px;
  text-decoration: none;
  border-bottom: 1px solid currentColor;
}

.research-links a::after {
  content: none !important;
  display: none !important;
}

.research-desc {
  font-size: 15.5px;
  line-height: 1.45;
  margin: 0;
}

@media (max-width: 800px) {
  .research-item {
    flex-direction: column;
    gap: 14px;
    margin-bottom: 30px;
  }

  .research-image {
    flex: none;
    width: 100%;
    max-width: 520px;
    aspect-ratio: 16 / 9;
  }

  .research-title {
    font-size: 17px;
  }
}
</style>

<div class="research-item">
  <div class="research-image">
    <img src="assets/img/research/physreflect-vla.png" alt="PhysReflect-VLA project thumbnail">
  </div>
  <div class="research-content">
    <p class="research-title">PhysReflect-VLA: Physical Feasibility and Self-Reflective Regulation for Reliable Vision-Language-Action Policies</p>
    <p class="research-authors"><strong>Jiayu Yang</strong>, Tao Yang, Weijun Li, Xiang Chang, Fei Chao, Changjing Shang, Qiang Shen</p>
    <p class="research-venue">IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2026</p>
    <p class="research-links">
      <a href="https://arxiv.org/abs/2606.27146">paper</a>
    </p>
    <p class="research-desc">PhysReflect-VLA improves long-horizon VLA control through physical feasibility evaluation and self-reflective failure recovery.</p>
  </div>
</div>


<div class="research-item">
  <div class="research-image">
    <img src="assets/img/research/pamae.png" alt="PAMAE project thumbnail">
  </div>
  <div class="research-content">
    <p class="research-title">PAMAE: Phase-Aware-MoE Action Experts Towards Reliable Flow-Matching Vision-Language-Action Policies</p>
    <p class="research-authors"><strong>Jiayu Yang</strong>, Tao Yang, Xiang Chang, Fei Chao, Changjing Shang, Qiang Shen</p>
    <p class="research-venue">IEEE International Conference on Systems, Man, and Cybernetics (SMC), 2026</p>
    <p class="research-links">
      <a href="https://arxiv.org/abs/2606.27144">paper</a>
    </p>
    <p class="research-desc">PAMAE introduces phase-aware mixture-of-experts action generation for more reliable flow-matching VLA policies in multi-stage manipulation.</p>
  </div>
</div>

<div class="research-item">
  <div class="research-image">
    <img src="assets/img/research/resrl.png" alt="Residual RL project thumbnail">
  </div>
  <div class="research-content">
    <p class="research-title">Residual Reinforcement Learning for Vision-Language-Action Policies</p>
    <p class="research-authors"><strong>Jiayu Yang</strong></p>
    <p class="research-venue">Independent Course Project</p>
    <p class="research-links">
      <a href="https://huggingface.co/Joeyfully/smolvla_rlt_libero_10">model</a>
    </p>
    <p class="research-desc">I investigated whether a lightweight residual policy could improve a frozen vision-language-action model under limited computational resources.</p>
  </div>
</div>



## Research Interests

Within robot learning and embodied AI, I am particularly interested in:

**Learning from Demonstrations:** Human demonstrations often contain hesitation, mistakes, corrections, and alternative solutions. I am interested in understanding how the usefulness of these experiences depends on the learner, and how imitation learning algorithms can make better use of them.

**Reliable Robotic Manipulation:** I study how robot policies can recognize execution failures, recover from unexpected situations, and maintain reliable behavior over long horizons. I am particularly interested in how recovery capabilities can emerge through learning.

**Collaborative Robot Learning:** Many collaborative tasks admit multiple valid solutions. I am interested in how agents can develop compatible behaviors, adapt to unfamiliar partners, and coordinate their decisions under decentralized execution.

More broadly, I am drawn to fundamental questions about learning itself, particularly how the value of experience changes with the learner and how intelligent systems can become better at learning from it.

## Teaching and Mentoring

**Embodied Robotics**, Xiamen University — *Course Developer & Teaching Assistant, Fall 2026*  
Developed lecture slides on vision-language-action models and designed hands-on laboratories covering robot kinematics, imitation learning, and VLA fine-tuning. Delivered technical instruction and established evaluation protocols for robotic manipulation tasks.

**Course Materials** · [Lab 1: Inverse Kinematics](https://github.com/Joeyfully-AI/Embodied_Robotics_Experiment1_IK) · [Lab 2: Behavior Cloning](https://github.com/Joeyfully-AI/Embodied_Robotics_Experiment2_BC)

## Misc

Outside research, I enjoy reading, wandering through cities, playing chess, and thinking about food that I may or may not ever cook. During my first year of college, I often spent weekends exploring cities without a fixed destination — streets, stations, bookstores, neighborhoods, and whatever happened to be along the way.

I also have a soft spot for old books, from Chinese classical literature to medieval writings, and for being a bit of a “cloud foodie” whenever real cooking is temporarily unavailable.

<style>
.misc-chess {
  display: grid;
  grid-template-columns: minmax(0, 1.35fr) minmax(240px, 0.8fr);
  gap: 30px;
  align-items: center;
  margin-top: 30px;
}

.misc-chess-text {
  font-size: 15.5px;
  line-height: 1.55;
}

.misc-chess-text p {
  margin-top: 0;
  margin-bottom: 14px;
}

.misc-chess-image img {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  border-radius: 10px;
  display: block;
}

.misc-note {
  margin-top: 28px;
  font-size: 15.5px;
  line-height: 1.55;
  opacity: 0.85;
}

@media (max-width: 800px) {
  .misc-chess {
    grid-template-columns: 1fr;
    gap: 18px;
  }

  .misc-chess-image {
    order: -1;
  }

  .misc-chess-image img {
    aspect-ratio: 16 / 10;
  }
}
</style>

<div class="misc-chess">
  <div class="misc-chess-text">
    <p>
      Chess is one of those interests I keep returning to. I occasionally
      spend time with a small group of fellow enthusiasts who enjoy building
      and experimenting with their own chess engines.
    </p>
    <p>
      Much of it is delightfully informal: strange moves, long games,
      broken ideas, unexpected successes, and plenty of complete nonsense.
      Every now and then, ideas from machine learning sneak in, but I mostly
      enjoy it as a chance to play with models and exchange half-formed ideas
      with friends.
    </p>
  </div>

  <div class="misc-chess-image">
    <img
      src="assets/img/misc/chess-engine.jpg"
      alt="A sunlit chessboard"
    >
  </div>
</div>

<p class="misc-note">
  Not every curiosity needs a problem statement, a benchmark, or a conclusion.
  Some are worth following simply because they are interesting.
</p>

## A Final Note

I still do not know exactly where research will take me, and I hope that remains true for a while. Some of the questions I care about today will probably disappear; others have not occurred to me yet.

What I hope to keep is the curiosity that made all of this interesting in the first place — the pleasure of finding something I do not understand, playing with it for a while, and occasionally watching an idea turn into something real.

