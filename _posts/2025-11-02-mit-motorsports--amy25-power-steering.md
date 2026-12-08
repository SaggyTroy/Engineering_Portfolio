---
date: 2025-11-02 07:09:18
layout: post
title: "MIT Motorsports | AMY25 Power Steering"
subtitle: Design Binder
description: Design of novel steering system to autonomously actuate a driverless car.
image: /assets/img/uploads/ps_real.jpg
optimized_image: /assets/img/uploads/ps_real.jpg
category: motorsports
tags:
    - autonomous
    - motor_sizing
    - belts_pulleys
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
        <img src="{{ page.image }}" alt="Featured image" class="post-cover" style="max-width:340px;width:100%;height:auto;flex:0 0 300px;display:block;margin:0 auto;border-radius:6px;">
        <div style="flex:1;min-width:260px;border:1px solid #e6e6e6;padding:20px;background:#fbfbfb;border-radius:6px;box-sizing:border-box;">
            <h3 style="margin:0 0 0.5rem;padding-top: 0;">Introduction</h3>
            <p style="margin:0;">For the Model Year 2026 season, MIT Motorsports is pioneering its <strong>first-ever driverless racecar</strong>. To enable real-world validation of our autonomous algorithms, I led the <strong>design, manufacturing, and integration of a high-torque power steering system</strong> for the MY25 race car. This retrofit replaces manual steering with an electromechanical actuator, enabling precise, rapid control and positioning us for success in driverless racing.</p>
        </div>
    </div>
    <div>
        <!-- Sponsorship Outreach -->
        <h2 style="margin:32px 0 0.75rem; text-align: center; padding-top:0;">Sponsorship Outreach</h2>
        <p style="margin:0 0 1.25rem;">Starting off this power steering project required emailing motor companies for possible sponsorships. As I was working with a very limited budget off the remaining funds from the MY25 season, securing a motor sponsorship was key to creating a reliable, robust system. After researching and emailing dozens of different companies, I was very fortunate to have secured a sponsorship with <strong>Maxon Motor</strong>, a leading manufacturer of high-precision, high-quality electric drive systems. With this sponsorship, I secured a <strong>motor set valued at over $2500</strong> consisting of a BLDC Flat motor, a planetary gearbox, a MILE encoder, and a high-end motor controller and also guaranteed a <strong>continuing partnership and motor supply for the MY26 season.</strong></p>
        <section style="display:flex;justify-content:center;align-items:flex-start;gap:1.5rem;flex-wrap:wrap;margin:0 auto 2rem;width:100%;">
            <figure style="flex:1 1 280px;max-width:310px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/motor.jpeg" alt="EC 90 Flat Brushless DC Motor"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    EC 90 Flat Brushless DC Motor (PN: 892599)
                </figcaption>
            </figure>
            <figure style="flex:1 1 280px;max-width:310px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/maxon.jpg" alt="Maxon Motor Logo"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
            </figure>
            <figure style="flex:1 1 280px;max-width:310px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/motor2.jpeg" alt="Sponsorship Package"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    Sponsorship Package with Connectors and Motor Configuration
                </figcaption>
            </figure>
        </section>
        <!-- Design Overview -->
        <h2 style="margin:32px 0 0.75rem; padding-top: 0; text-align: center;">Design Overview</h2>
        <h3 style="margin:0 0 0.5rem;padding-top:0;">Laying Out Design Requirements</h3>
        <p style="margin:0 0 1.25rem;">I first started the project by identifying <strong>key design requirements</strong> that govern the overarching system. To determine the <strong>steering torque</strong> required to actuate the car, I used a force sensor to measure the force required to turn the tires when the car is stationary, providing an upper bound for the torque requirement. To determine the <strong>steering speed</strong>, I used telemetry data from past competitions as well as GoPro footage of drivers on testing trips to get a rough estimate of the max steering speed. <strong>These measurements allowed me to pick and size a capable motor for the system.</strong></p>
        <div style="display:flex;align-items:center;justify-content:center;gap:1.5rem;flex-wrap:wrap;box-sizing:border-box;margin-bottom:2rem;">
            <div style="flex:1;min-width:260px;border:1px solid #e6e6e6;padding:20px;background:#fbfbfb;border-radius:6px;box-sizing:border-box;">
                <h4 style="margin:0 0 0.5rem;padding-top:0;padding-bottom:0;">Some Key Design Requirements:</h4>
                <ul style="line-height:1.4;margin:0;padding-left:20px;">
                    <li style="margin-bottom:6px;"><strong>Steering Torque Requirement:</strong> The motor must be able to provide 8.4 Nm of steering torque at peak power.</li>
                    <li style="margin-bottom:6px;"><strong>Steering Rate:</strong> The motor must be able to spin in the steering column at a speed of 53.92 RPM.</li>
                    <li style="margin-bottom:6px;"><strong>Range of Motion:</strong> The range of motion of the system must be able to cover the max steering rack travel of 1.5 inches on each side.</li>
                    <li><strong>Resolution and Backlash:</strong> Minimize steering backlash in the system by correctly tensioning the belt and limiting the system stack up.</li>
                </ul>
            </div>
            <figure style="flex:0 1 400px;max-width:400px;width:100%;margin:0 auto;text-align:center;position:relative;">
                <div style="width:100%;height:250px;display:flex;
                            justify-content:center;align-items:center;overflow:hidden;
                            border-radius:8px;position:relative;margin:0 auto;">
                    <img src="/assets/img/uploads/telemetry.png" alt="MATLAB Telemetry Script"
                        style="max-width:100%;max-height:100%;height:auto;border-radius:8px;">
                </div>
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    MATLAB Script to Parse Through Telemetry Data on Steering Speed
                </figcaption>
            </figure>
        </div>
        <p style="margin:0 0 1rem;">Below is also a MATLAB Script I created to <strong>model the temperature of the motor over time</strong> given a constant power input. The script uses basic thermodynamic principles, modeling the system as a thermal circuit with a differential equation.</p>
        <section style="display:flex;justify-content:center;align-items:center;gap:1.5rem;flex-wrap:wrap;margin:0 auto 2rem;width:100%;padding:0;">
            <!-- CODE BLOCK (LEFT) -->
            <div style="flex:1 1 550px;max-width:650px;color:#222;background:#f8f9fa;border:1px solid #e6e6e6;border-radius:8px;
                        padding:16px;font-family:'Courier New', monospace;
                        font-size:0.75rem;line-height:1.3;overflow-x:auto;box-sizing:border-box;">
            <pre style="margin:0;"><code>clc; close all; clear
% Motor Thermal Model Simulation
% CHANGE PARAMS HERE
T_a = 25;                        % Ambient temperature (C)
Torque = 8.4;                    % Operating Torque (N/m)
RPM = 53.86;                     % Operating Speed (RPM)
Efficiency = 0.87;               % Max Efficiency
Max_Temp = 125;                  % Max Temp of Windings (C)
R_wh = 1.02;    % Thermal resistance winding-housing (K/W)
R_ha = 1.37;    % Thermal resistance housing-ambient (K/W)
tau_w = 31.9;   % Thermal time constant winding (s)
tau_m = 204;    % Thermal time constant motor (s)
I_nom = 8.72;                 % Nominal Current (A)
R_term = 0.28;                % Terminal Resistance (Ohms)
Key = false;                     % If true --> Calculate with Total Power Loss
                                 % If false --> Calculate with Power Loss in Windings
% -------------------------------------------------------------------
RPM2RadPerSec = 2*pi/60;
RadPerSec = RPM * RPM2RadPerSec; % Operating Speed (rad/s)
P_out = Torque * RadPerSec;      % Output Power (W)
P_in = P_out/Efficiency;         % Input Power (W)
P_lossTot = P_in - P_out;            % Power loss (W)
P_lossWind = I_nom^2 * R_term;          % Power loss in windings (W) I^2 * R_terminal;

if(Key)
    P = P_lossTot;
    fprintf("Calculating w/ Total Power Loss: %.2f W\n" , P_lossTot)
else
    P = P_lossWind;
    fprintf("Calculating w/ Windings Power Loss: %.2f W\n" , P_lossWind)
end

% Thermal capacitances (approximated)
C_w = tau_w / R_wh;  % Winding capacitance (J/K)
C_h = tau_m / R_ha;  % Housing capacitance (J/K)

% Time span for simulation (seconds) - enough to reach steady-state
start_time = 0;
end_time = tau_m * 6;        % Reaches 99.9% of Steady State
tspan = [start_time end_time];

% Initial conditions: start at ambient
T0 = [T_a; T_a];  % [T_winding; T_housing]

% Define the ODE system
odefun = @(t, T) [
    (P - (T(1) - T(2)) / R_wh) / C_w;                  % dT_w/dt
    ((T(1) - T(2)) / R_wh - (T(2) - T_a) / R_ha) / C_h      % dT_h/dt
];

% Solve the ODEs
[t, T] = ode45(odefun, tspan, T0);</code></pre>
            </div>
            <!-- IMAGE (RIGHT) -->
            <figure style="flex:1 1 320px;max-width:400px;text-align:center;margin:0 auto;">
                <img src="/assets/img/uploads/thermal.png" alt="Motor Thermal Simulation Plot"
                    style="width:100%;height:auto;display:block;border-radius:8px;">
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    Motor Components Thermal Simulation Visualization
                </figcaption>
            </figure>
        </section>
        <!-- Structural Calculations -->
        <h3 style="margin:0 0 0.5rem;">Structural Calculations</h3>
        <p style="margin:0 0 1.25rem;">Next, I performed <strong>structural hand calculations</strong> and <strong>belt/pulley selections</strong>. The structural calculations were a simple beam bending problem to determine the internal moment and shear forces as well as the maximum deflection. Resolution and backlash were big concerns for the performance of the autonomous system, so minimizing deflection and ensuring a properly sized and tensioned belt were vital to the design process.</p>
        <figure style="max-width:900px;width:100%;margin:0 auto 2rem;text-align:center;position:relative;">
            <div class="image-carousel"
                style="width:100%;height:560px;display:flex;
                        justify-content:center;align-items:center;overflow:hidden;
                        border-radius:8px;position:relative;margin:0 auto;">
                <img src="/assets/img/uploads/ps_handcalcs.png" class="carousel-image first active" alt="Beam Bending Calculations"
                    style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:1;">
                <img src="/assets/img/uploads/ps_belt.png" class="carousel-image first" alt="HTD Belt and Pulley Selection"
                    style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                <button class="carousel-btn first-prev"
                        style="position:absolute;top:50%;left:10px;transform:translateY(-50%);
                            background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                            width:30px;height:30px;cursor:pointer;">‹</button>
                <button class="carousel-btn first-next"
                        style="position:absolute;top:50%;right:10px;transform:translateY(-50%);
                            background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                            width:30px;height:30px;cursor:pointer;">›</button>
            </div>
            <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                (1) Beam Bending Calculations to Determine the Deflection and Stress of the Mounting Plate. <br>
                (2) Selection Considerations for an HTD Neoprene Belt and Pulley.
            </figcaption>
        </figure>
        <!-- CAD and Manufacturing -->
        <h3 style="margin:0 0 1rem;">CAD and Manufacturing</h3>
        <div style="display:flex;justify-content:center;align-items:flex-start;gap:1.5rem;flex-wrap:wrap;box-sizing:border-box;margin-bottom:1.5rem;">
            <figure style="flex:1 1 360px;max-width:440px;width:100%;margin:0;text-align:center;position:relative;">
                <div style="width:100%;height:320px;display:flex;justify-content:center;align-items:center;overflow:hidden;border-radius:8px;">
                    <img src="/assets/img/uploads/powersteering.png" alt="Power Steering System CAD" style="max-width:100%;max-height:100%;height:auto;border-radius:8px;">
                </div>
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    Power Steering System Modeled in CAD
                </figcaption>
            </figure>
            <figure style="flex:1 1 360px;max-width:440px;width:100%;margin:0;text-align:center;position:relative;">
                <div class="image-carousel"
                    style="width:100%;height:320px;display:flex;
                            justify-content:center;align-items:center;overflow:hidden;
                            border-radius:8px;position:relative;margin:0 auto;">
                    <img src="/assets/img/uploads/ps_real.jpg" class="carousel-image seventh active" alt="Assembled Power Steering 1"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:1;">
                    <img src="/assets/img/uploads/ps_real_top.jpg" class="carousel-image seventh" alt="Assembled Power Steering Top"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                    <img src="/assets/img/uploads/ps_real_side.jpg" class="carousel-image seventh" alt="Assembled Power Steering Side"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                    <button class="carousel-btn seventh-prev"
                            style="position:absolute;top:50%;left:10px;transform:translateY(-50%);
                                background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                                width:30px;height:30px;cursor:pointer;">‹</button>
                    <button class="carousel-btn seventh-next"
                            style="position:absolute;top:50%;right:10px;transform:translateY(-50%);
                                background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                                width:30px;height:30px;cursor:pointer;">›</button>
                </div>
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    Assembled Power Steering System!
                </figcaption>
            </figure>
        </div>
        <p style="margin:0 0 1.25rem;">Lastly, I used <strong>Onshape</strong> to model the power steering assembly in CAD, going through several design review presentations with the team to arrive to the final product. With the CAD ready, a manufacturing plan was set to fabricate the components in-house, requiring <strong>waterjetting plates</strong>, <strong>turning spacers</strong>, and <strong>milling pulleys.</strong></p>
        <figure style="max-width:850px;width:100%;margin:0 auto 2rem;text-align:center;">
            <div class="image-carousel"
                style="width:100%;height:480px;display:flex;justify-content:center;align-items:center;overflow:hidden;
                        border-radius:8px;position:relative;margin:0 auto;">
                <img src="/assets/img/uploads/ps_exploded1.jpg" class="carousel-image eighth active" alt="Exploded View 1"
                    style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:1;">
                <img src="/assets/img/uploads/ps_exploded2.jpg" class="carousel-image eighth" alt="Exploded View 2"
                    style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                <img src="/assets/img/uploads/ps_exploded3.jpg" class="carousel-image eighth" alt="Exploded View 3"
                    style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                <button class="carousel-btn eighth-prev"
                        style="position:absolute;top:50%;left:10px;transform:translateY(-50%);
                            background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                            width:30px;height:30px;cursor:pointer;">‹</button>
                <button class="carousel-btn eighth-next"
                        style="position:absolute;top:50%;right:10px;transform:translateY(-50%);
                            background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                            width:30px;height:30px;cursor:pointer;">›</button>
            </div>
            <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                Exploded Views!!
            </figcaption>
        </figure>
        <!-- Mounting Plates -->
        <div style="border:1px solid #e6e6e6;padding:20px;background:#fbfbfb;border-radius:6px;box-sizing:border-box;margin-bottom:1.25rem;">
            <h4 style="margin:0 0 0.5rem;padding-top:0;">Mounting Plates</h4>
            <p style="margin:0;">The motor and belt system are mounted to the steering rack using two custom waterjetted plates. The bottom plate features a slotted interface that simplifies alignment and integration with the steering rack. The top plate incorporates a set of precisely positioned slots in an arc, designed to enable accurate belt pretensioning. Pretension is achieved by pivoting the assembly about one bolted joint, allowing controlled adjustment of belt tension and decoupling.</p>
        </div>
        <div style="display:flex;justify-content:center;align-items:flex-start;gap:1.5rem;flex-wrap:wrap;box-sizing:border-box;margin-bottom:2rem;">
            <figure style="flex:1 1 360px;max-width:440px;width:100%;margin:0;text-align:center;position:relative;">
                <div class="image-carousel"
                    style="width:100%;height:320px;display:flex;
                            justify-content:center;align-items:center;overflow:hidden;
                            border-radius:8px;position:relative;margin:0 auto;">
                    <img src="/assets/img/uploads/top_plate_real.jpg" class="carousel-image ninth active" alt="Top Mounting Plate"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:1;">
                    <img src="/assets/img/uploads/Top_Plate_Drawing.png" class="carousel-image ninth" alt="Top Plate Technical Drawing"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                    <button class="carousel-btn ninth-prev"
                            style="position:absolute;top:50%;left:10px;transform:translateY(-50%);
                                background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                                width:30px;height:30px;cursor:pointer;">‹</button>
                    <button class="carousel-btn ninth-next"
                            style="position:absolute;top:50%;right:10px;transform:translateY(-50%);
                                background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                                width:30px;height:30px;cursor:pointer;">›</button>
                </div>
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    (1) Top Mounting Plate <br> (2) Top Plate Technical Drawing
                </figcaption>
            </figure>
            <figure style="flex:1 1 360px;max-width:440px;width:100%;margin:0;text-align:center;position:relative;">
                <div class="image-carousel"
                    style="width:100%;height:320px;display:flex;
                            justify-content:center;align-items:center;overflow:hidden;
                            border-radius:8px;position:relative;margin:0 auto;">
                    <img src="/assets/img/uploads/bottom_plate_real.jpg" class="carousel-image second active" alt="Bottom Mounting Plate"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:1;">
                    <img src="/assets/img/uploads/Bottom_Plate_Drawing.png" class="carousel-image second" alt="Bottom Plate Technical Drawing"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                    <button class="carousel-btn second-prev"
                            style="position:absolute;top:50%;left:10px;transform:translateY(-50%);
                                background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                                width:30px;height:30px;cursor:pointer;">‹</button>
                    <button class="carousel-btn second-next"
                            style="position:absolute;top:50%;right:10px;transform:translateY(-50%);
                                background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                                width:30px;height:30px;cursor:pointer;">›</button>
                </div>
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    (1) Bottom Mounting Plate <br> (2) Bottom Plate Technical Drawing
                </figcaption>
            </figure>
        </div>
        <!-- Pulleys -->
        <div style="border:1px solid #e6e6e6;padding:20px;background:#fbfbfb;border-radius:6px;box-sizing:border-box;margin-bottom:1.25rem;">
            <h4 style="margin:0 0 0.5rem;padding-top:0;">Pulleys</h4>
            <p style="margin:0;">To enable belt-driven actuation, system components were modified to mount pulleys onto both the steering column and motor shaft. For the steering column, I used a manual mill to match-drill and ream a through-hole in the pulley and column. This created a very smooth, tight, and snug fit for a shoulder bolt to secure the assembly. For the motor shaft, broaching was initially considered to create the keyseat (which would've been awesome) but no machine shops on campus had the correct size. Instead, due to budget constraints, I ordered and used an extended-length endmill to machine the keyseat directly into the pulley.</p>
        </div>
        <div style="display:flex;justify-content:center;align-items:flex-start;gap:1.5rem;flex-wrap:wrap;box-sizing:border-box;margin-bottom:2rem;">
            <figure style="flex:1 1 360px;max-width:440px;width:100%;margin:0;text-align:center;position:relative;">
                <div class="image-carousel"
                    style="width:100%;height:320px;display:flex;
                            justify-content:center;align-items:center;overflow:hidden;
                            border-radius:8px;position:relative;margin:0 auto;">
                    <img src="/assets/img/uploads/steering_column.jpg" class="carousel-image third active" alt="Steering Column and Pulley"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:1;">
                    <img src="/assets/img/uploads/match_drill_2.png" class="carousel-image third" alt="Shoulder Bolt with Pulley"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                    <img src="/assets/img/uploads/match_drill.jpg" class="carousel-image third" alt="Manual Mill Setup"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                    <button class="carousel-btn third-prev"
                            style="position:absolute;top:50%;left:10px;transform:translateY(-50%);
                                background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                                width:30px;height:30px;cursor:pointer;">‹</button>
                    <button class="carousel-btn third-next"
                            style="position:absolute;top:50%;right:10px;transform:translateY(-50%);
                                background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                                width:30px;height:30px;cursor:pointer;">›</button>
                </div>
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    (1) Steering Column and Pulley Mounted Together <br> (2) Shoulder Bolt with Pulley <br> (3) Manual Mill Setup for Match-drill
                </figcaption>
            </figure>
            <figure style="flex:1 1 360px;max-width:440px;width:100%;margin:0;text-align:center;position:relative;">
                <div class="image-carousel"
                    style="width:100%;height:320px;display:flex;
                            justify-content:center;align-items:center;overflow:hidden;
                            border-radius:8px;position:relative;margin:0 auto;">
                    <img src="/assets/img/uploads/keyslot1.jpg" class="carousel-image fifth active" alt="Motor Pulley on Manual Mill"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:1;">
                    <img src="/assets/img/uploads/keyslot2.jpg" class="carousel-image fifth" alt="Keyseat In Pulley"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                    <img src="/assets/img/uploads/motorpulley.jpg" class="carousel-image fifth" alt="Motor Pulley with Flanges"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                    <button class="carousel-btn fifth-prev"
                            style="position:absolute;top:50%;left:10px;transform:translateY(-50%);
                                background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                                width:30px;height:30px;cursor:pointer;">‹</button>
                    <button class="carousel-btn fifth-next"
                            style="position:absolute;top:50%;right:10px;transform:translateY(-50%);
                                background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                                width:30px;height:30px;cursor:pointer;">›</button>
                </div>
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    (1) Motor Pulley and Toe Clamp Setup on Manual Mill <br> (2) Keyseat In Pulley After Milling <br> (3) Motor Pulley + 3D Printed Flanges
                </figcaption>
            </figure>
        </div>
        <!-- 3D Printed Components -->
        <div style="display:flex;align-items:center;justify-content:center;gap:1.5rem;flex-wrap:wrap;box-sizing:border-box;">
            <div style="flex:1;min-width:260px;border:1px solid #e6e6e6;padding:20px;background:#fbfbfb;border-radius:6px;box-sizing:border-box;">
                <h4 style="margin:0 0 0.5rem;padding-top:0;">3D Printed Components</h4>
                <p style="margin:0;">Several 3D-printed components were fabricated to support various aspects of the system. A column sleeve was printed to act as a spacer, ensuring proper pulley height alignment on the steering column. A custom motor hub and cover were designed to provide light water protection—particularly important given the motor’s outrunner configuration. Additionally, pulley flanges were printed as a precautionary measure to mitigate belt slippage. All parts were produced using a Bambu X1-Carbon printer.</p>
            </div>
            <figure style="flex:0 1 420px;max-width:440px;width:100%;margin:0 auto;text-align:center;position:relative;">
                <div class="image-carousel"
                    style="width:100%;height:320px;display:flex;
                            justify-content:center;align-items:center;overflow:hidden;
                            border-radius:8px;position:relative;margin:0 auto;">
                    <img src="/assets/img/uploads/3dp.jpg" class="carousel-image fourth active" alt="All 3D-printed Components"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:1;">
                    <img src="/assets/img/uploads/ps_hub.png" class="carousel-image fourth" alt="Motor Hub CAD"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                    <img src="/assets/img/uploads/ps_pulley.png" class="carousel-image fourth" alt="Pulley Flanges CAD"
                        style="max-width:100%;max-height:100%;height:auto;position:absolute;transition:opacity 0.6s ease;opacity:0;">
                    <button class="carousel-btn fourth-prev"
                            style="position:absolute;top:50%;left:10px;transform:translateY(-50%);
                                background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                                width:30px;height:30px;cursor:pointer;">‹</button>
                    <button class="carousel-btn fourth-next"
                            style="position:absolute;top:50%;right:10px;transform:translateY(-50%);
                                background:rgba(0,0,0,0.4);color:white;border:none;border-radius:50%;
                                width:30px;height:30px;cursor:pointer;">›</button>
                </div>
                <figcaption style="margin-top:8px;font-size:0.95rem;color:#555;">
                    (1) All 3D-printed Components <br> (2) Motor Hub CAD <br> (3) Pulley Flanges CAD
                </figcaption>
            </figure>
        </div>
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
  setupCarousel('seventh');
  setupCarousel('eighth');
  setupCarousel('ninth');
  setupCarousel('second');
  setupCarousel('third');
  setupCarousel('fourth');
  setupCarousel('fifth');
  setupCarousel('sixth');
</script>
