---
date: 2025-09-02 07:18:43
layout: post
title: "Tendon-Driven Continuum Snake Robot"
subtitle: Design Overview
description: Design of a tendon-driven robot to understand continuum mechanics.
image: /assets/img/uploads/snake.jpg
optimized_image: /assets/img/uploads/snake.jpg
category: Personal Projects
tags:
    - continuum_mechanics
    - motor_control
    - surgical_robots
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
        <img src="/assets/img/uploads/snake_cropped.jpg" alt="Featured image" class="post-cover" style="max-width:340px;width:100%;height:auto;flex:0 0 300px;display:block;margin:0 auto;border-radius:6px;">
        <div style="flex:1;min-width:260px;border:1px solid #e6e6e6;padding:20px;background:#fbfbfb;border-radius:6px;box-sizing:border-box;">
            <h3 style="margin:0 0 0.5rem;padding-top: 0;">Introduction</h3>
            <p style="margin:0;">Over the summer, two friends and I collaboratively designed and built a functional tendon-driven continuum snake robot from scratch using primarily makerspace resources. Our goal was to create a low-cost, highly flexible robotic platform capable of omnidirectional bending and potential applications in inspection, search-and-rescue, or minimally invasive exploration.</p>
        </div>
    </div>
    <div>
        <!-- Current Progress -->
        <h2 style="margin:32px 0 0.75rem;text-align:center;padding-top:0;">Current Progress</h2>
        <h3 style="margin:0 0 0.5rem;padding-top:0;">Key Design Features</h3>
        <ul style="margin:0 0 1.5rem 1.25rem;line-height:1.4;">
            <li style="margin-bottom:6px;"><strong>Spring Steel Backbone</strong>: Provides passive compliance and restores the robot to a straight posture when tendons are relaxed.</li>
            <li style="margin-bottom:6px;"><strong>3D-printed PLA Segment Cartridges</strong>: A universal joint-inspired design that allows smooth, continuous bending in any direction while maintaining high stiffness along the length.</li>
            <li style="margin-bottom:6px;"><strong>Metal Wire Tendons</strong>: Runs through the segments and are anchored at the tip. Antagonistic pulling creates precise 2-DOF bending at every point along the body.</li>
            <li style="margin-bottom:6px;"><strong>Lasercut Acrylic Base Plate</strong>: Serves as a rigid mounting platform for snake robot.</li>
            <li style="margin-bottom:6px;"><strong>3D-printed Motor Hubs and Press-fit Bushings</strong>: Securely couple four bipolar stepper motors to tendon pulleys.</li>
            <li style="margin-bottom:6px;"><strong>Mercury Motor SM-42BYG011-25 Steppers</strong>: Selected after empirically testing with a force sensor by measuring the force required to coil the robot around obstacles. These motors were readily available and exceeded the measured torque requirements with good margin.</li>
            <li><strong>Linear Optical Sensor (Digikey PN: 1855-1015-ND)</strong>: Analog sensor attached to the robot's head for basic proximity feedback.</li>
        </ul>
        <!-- CAD + Photo Carousel -->
        <section style="display:flex;justify-content:center;align-items:flex-start;gap:1.5rem;flex-wrap:wrap;margin:0 auto 2rem;width:100%;">
            <figure style="flex:1 1 300px;max-width:340px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/snake_cad.png" alt="Mounting Base CAD Assembly"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    Mounting Base CAD Assembly
                </figcaption>
            </figure>
            <figure style="flex:1 1 380px;max-width:440px;width:100%;text-align:center;margin:0;">
                <div class="image-carousel" style="width:100%;height:320px;display:flex;
                            justify-content:center;align-items:center;overflow:hidden;
                            border-radius:8px;position:relative;margin:0 auto;">
                    <img src="/assets/img/uploads/snake_cropped.jpg" class="carousel-image first active" alt="Tendon-driven robot view 1"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:1;">
                    <img src="/assets/img/uploads/snake2.jpg" class="carousel-image first" alt="Tendon-driven robot view 2"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                    <img src="/assets/img/uploads/snake_side.jpg" class="carousel-image first" alt="Tendon-driven robot side view"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                    <img src="/assets/img/uploads/snake_top.jpg" class="carousel-image first" alt="Tendon-driven robot top view"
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
                    Different Views of Tendon-Driven Robot and Mounting Base
                </figcaption>
            </figure>
        </section>
        <!-- Future Developments -->
        <h2 style="margin:32px 0 0.75rem;text-align:center;padding-top:0;">Exciting Developments to Come!</h2>
        <ul style="margin:0 0 1rem 1.25rem;line-height:1.4;">
            <li style="margin-bottom:6px;"><strong>Implement precise piecewise-constant-curvature kinematics and closed-loop control algorithms</strong> for accurate tip positioning and repeatable turning angles.</li>
            <li style="margin-bottom:6px;"><strong>Upgrade sensing suite</strong>: integrate IMU, improve object detection and reactive obstacle avoidance using the optical sensor (and potentially additional sensors).</li>
            <li><strong>Redesign segments and tendons with higher-performance materials</strong> for reduced friction, lower hysteresis, and smaller bend radius.</li>
        </ul>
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
