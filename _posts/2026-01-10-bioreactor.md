---
date: 2026-01-10 07:18:43
layout: post
title: "Bacterial Cellulose Bioreactor"
subtitle: Final Project Overview
description: Bioreactor build to model nutrient consumption of bacterial cellulose production.
image: /assets/img/uploads/bioreactor.jpg
optimized_image: /assets/img/uploads/bioreactor.jpg
category: Course Project
tags:
    - electronics
    - sensors
    - data_collection
author: josephmei
paginate: false
---

<style>
  /* Widens Jekyll's default post container so your layout centers naturally at any zoom */
  .post-content, .page-content, article .container, .wrapper {
    max-width: 1100px !important;
    width: 92% !important;
    margin-left: auto !important;
    margin-right: auto !important;
    padding-left: 0 !important;
    padding-right: 0 !important;
  }
</style>

<div style="width: 100%; max-width: 1100px; margin: 0 auto; box-sizing: border-box;">
    <!-- Top Intro Section -->
    <div style="display:flex;align-items:center;justify-content:center;gap:1.5rem;flex-wrap:wrap;box-sizing:border-box;">
        <img src="/assets/img/uploads/bioreactor.jpg" alt="Featured image" class="post-cover" style="max-width:340px;width:100%;height:auto;flex:0 0 300px;display:block;margin:0 auto;border-radius:6px;">
        <div style="flex:1;min-width:260px;border:1px solid #e6e6e6;padding:20px;background:#fbfbfb;border-radius:6px;box-sizing:border-box;">
            <h3 style="margin:0 0 0.5rem;padding-top: 0;">Introduction</h3>
            <p style="margin:0;">Bacterial cellulose (BC) is the most abundant biopolymer on the planet and has significant potential as a sustainable alternative to plastics and leather. Despite these advantages, large-scale BC production remains inefficient and poorly understood, particularly with respect to the media conditions that govern cellulose synthesis.<br><br>
            <strong>For my <i>Design of Living Systems (2.788)</i> final project, my group and I aimed to model the media conditions involved in BC production to better understand the factors influencing cellulose formation and to identify opportunities for improving production efficiency.</strong></p>
        </div>
    </div>
    <div>
        <!-- Bioreactor Build -->
        <h2 style="margin:32px 0 1rem;text-align:center;padding-top:0;">Bioreactor Build</h2>
        <img src="/assets/img/uploads/labeled_bioreactor.png" alt="Labeled Bioreactor Diagram" style="max-width:900px;width:100%;height:auto;display:block;margin:0 auto 1.5rem;border-radius:8px;">
        <h3 style="margin:0 0 0.5rem;padding-top:0;">Sensors + Components</h3>
        <p style="margin:0 0 1.25rem;">Sensors were carefully selected based on their <strong>feasibility for rapid integration</strong> and <strong>relevance to modeling BC production,</strong> avoiding unnecessary measurements that could introduce noise and reduce model accuracy. To maximize data collection, we prioritized sensors that enabled continuous, unattended monitoring over extended periods.</p>
        <div style="display:flex;align-items:center;justify-content:center;gap:1.5rem;flex-wrap:wrap;box-sizing:border-box;margin-bottom:2rem;">
            <div style="flex:1;min-width:260px;border:1px solid #e6e6e6;padding:18px;background:#fbfbfb;border-radius:6px;box-sizing:border-box;">
                <ul style="line-height:1.4;margin:0;padding-left:20px;">
                    <li style="margin-bottom:6px;"><strong>Temperature Probe:</strong> Temperature relays the kinetics of the reaction for BC production.</li>
                    <li style="margin-bottom:6px;"><strong>pH Probe:</strong> Gluconic acid is a byproduct of the reaction, making pH an indicator of production. Acidic conditions are also unfavorable to the bacteria, slowing production.</li>
                    <li style="margin-bottom:6px;"><strong>Optical Sensor:</strong> Gives color readings (Red, Green, Infrared) that can inform pellicle thickness and density.</li>
                    <li style="margin-bottom:6px;"><strong>Temperature Mat:</strong> Allows for temperature control in determining efficient media conditions.</li>
                    <li style="margin-bottom:6px;"><strong>Spectrophotometer:</strong> Measures cell culture density at OD600.</li>
                    <li><strong>Glucometer:</strong> Measures glucose concentration in the media after a series of dilutions.</li>
                </ul>
            </div>
            <img src="/assets/img/uploads/sensors_bioreactor.png" alt="Bioreactor sensors layout" class="post-cover" style="max-width:420px;width:100%;height:auto;flex:0 1 360px;display:block;margin:0 auto;border-radius:8px;">
        </div>
        <!-- CAD + Assembly -->
        <h3 style="margin:0 0 1rem;padding-top:0;">CAD + Assembly</h3>
        <section style="display:flex;justify-content:center;align-items:flex-start;gap:1.5rem;flex-wrap:wrap;margin:0 auto 2rem;width:100%;">
            <figure style="flex:1 1 280px;max-width:320px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/backpack.jpg" alt="Backpack setup carrying circuit boards"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    Backpack setup carrying the circuit boards and electronics
                </figcaption>
            </figure>
            <figure style="flex:1 1 280px;max-width:320px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/wide_view_bioreactor.jpg" alt="Wide view of bioreactor setup"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    Bioreactor setup with camera and ruler to be implemented for further measurements
                </figcaption>
            </figure>
            <figure style="flex:1 1 280px;max-width:320px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/mounts.jpg" alt="Early prototypes of backpack and sensor platforms"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    Early prototypes of backpack and sensor platforms with press-fit mounts
                </figcaption>
            </figure>
        </section>
        <section style="display:flex;justify-content:center;align-items:flex-start;gap:1.5rem;flex-wrap:wrap;margin:0 auto 2rem;width:100%;">
            <figure style="flex:1 1 300px;max-width:340px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/cad_bioreactor.png" alt="Bioreactor CAD Assembly"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    Bioreactor CAD Assembly
                </figcaption>
            </figure>
            <figure style="flex:1 1 380px;max-width:440px;width:100%;text-align:center;margin:0;">
                <div class="image-carousel" style="width:100%;height:320px;display:flex;
                            justify-content:center;align-items:center;overflow:hidden;
                            border-radius:8px;position:relative;margin:0 auto;">
                    <img src="/assets/img/uploads/cad_linear.png" class="carousel-image first active" alt="Optical sensor mount CAD"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:1;">
                    <img src="/assets/img/uploads/cad_backpack.png" class="carousel-image first" alt="Backpack for boards CAD"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                    <img src="/assets/img/uploads/cad_rulermount.png" class="carousel-image first" alt="Ruler mount CAD"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                    <button class="carousel-btn first-prev"
                            style="position:absolute;top:50%;left:12px;transform:translateY(-50%);
                                    background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                                    width:34px;height:34px;cursor:pointer;font-size:1.1rem;">‹</button>
                    <button class="carousel-btn first-next"
                            style="position:absolute;top:50%;right:12px;transform:translateY(-50%);
                                    background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                                    width:34px;height:34px;cursor:pointer;font-size:1.1rem;">›</button>
                </div>
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    (1) Optical sensor mount<br>(2) Backpack for boards<br>(3) Ruler mount
                </figcaption>
            </figure>
        </section>
        <!-- Results -->
        <h2 style="margin:32px 0 1rem;text-align:center;padding-top:0;">Results</h2>
        <section style="display:flex;justify-content:center;align-items:flex-start;gap:1.5rem;flex-wrap:wrap;margin:0 auto 2rem;width:100%;">
            <figure style="flex:1 1 300px;max-width:340px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/temp_data.png" alt="Temperature data plot"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    Temperature of the bioreactor stabilized around 30 degrees, which is optimal for BC production according to literature.
                </figcaption>
            </figure>
            <figure style="flex:1 1 300px;max-width:340px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/pH_data.png" alt="pH data plot"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    pH readings were largely stable, with a slight trend towards acidity consistent with gluconic acid buildup.
                </figcaption>
            </figure>
            <figure style="flex:1 1 300px;max-width:340px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/color_data.png" alt="Color data plot"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    Color readings increased as the cellulose grew, showing increasing pellicle density.
                </figcaption>
            </figure>
        </section>
        <!-- Takeaways -->
        <h2 style="margin:32px 0 0.75rem;text-align:center;padding-top:0;">Takeaways</h2>
        <p style="margin:0 0 1.5rem;"><i>Design of Living Systems</i> was the first graduate-level course I've taken, and I couldn't have asked for a better experience. I was fortunate to work with groupmates who were kind, supportive, and deeply knowledgeable, which made our ambitious project both challenging and rewarding. While unforeseen setbacks limited the scope of what we initially hoped to achieve, the experience allowed me to dive deeply into <strong>sensor operation, PCB design, data processing, and cell culturing</strong>. Most importantly, it was very rewarding carrying a project from start to end, resulting in a functional system capable of generating meaningful results.</p>
        <img src="/assets/img/uploads/goofy_bioreactor.png" alt="Team bioreactor photo"
                style="max-width:750px;width:100%;height:auto;border-radius:12px;display:block;margin:0 auto;">
    </div>
</div>

<script>
    // Helper: Create a reusable carousel controller
    function setupCarousel(side) {
        const images = document.querySelectorAll(`.carousel-image.${side}`);
        let current = 0;
        function showImage(index) {
            images.forEach((img, i) => {
                img.style.opacity = (i === index) ? 1 : 0;
            });
        }
        document.querySelector(`.${side}-next`).addEventListener('click', () => {
            current = (current + 1) % images.length;
            showImage(current);
        });
        document.querySelector(`.${side}-prev`).addEventListener('click', () => {
            current = (current - 1 + images.length) % images.length;
            showImage(current);
        });
    }

    setupCarousel('first');
</script>
