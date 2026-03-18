---
date: 2026-03-09 07:17:45
layout: post
title: "Mechanical Metamaterials: Schwarz P Unit Cell Design"
subtitle: Mechanics and Materials Nanolab Project Overview
description: Design of a Schwarz P mechanical metamaterial structure to attain higher stiffness to weight ratios than traditional materials
image: /assets/img/uploads/sp.png
optimized_image: /assets/img/uploads/sp.png
category: 2.002 Project
tags:
    - architected Materials
    - FEA
    - nanofabrication
    - materials

author: josephmei
paginate: false
---

<div style="padding-left:170px;padding-right:170px;">
    <div style="display:flex;align-items:flex-start;gap:1rem;flex-wrap:wrap;box-sizing:border-box;justify-content:center;align-items:center;">
        <img src="/assets/img/uploads/sp.png" alt="Featured image" class="post-cover" style="max-width:400px;width:100%;height:auto;flex:0 0 320px;display:block;margin:0 8px 0 0;">
        <div style="flex:1;min-width:220px;border:1px solid #e6e6e6;padding:16px;background:#fbfbfb;border-radius:6px;box-sizing:border-box;">
            <h3 style="margin:0 0 0.5rem;padding-top: 0;">Introduction</h3>
            <p style="margin:0;">Most traditional materials in existence follow a general trend of being dense and stiff (e.g. diamond and metals) or light and not stiff (e.g. foam). <strong>Thus, there exists a missing niche for low density, stiff materials which can be filled by mechanical meta-materials.</strong> These materials have specifically engineered 3D micro/nanostructures to attain properties that all existing materials fail to achieve. By utilizing the geometry and lattice structures of individual unit cells, stiff materials composed almost entirely of air can be created. <strong>My project focuses on a Schwarz P unit cell design to achieve the geometric properties required to attain this high stiffness-to-weight ratios.</strong></p>
        </div>
    </div>
    <div style="flex:0;">
        <h2 style="margin:0 0 0.5rem; text-align: center; padding-top:20px;">Design Overview</h2>
        <p style="margin:0"><strong>For this Nanolab Challenge, the goal is to design the stiffest and toughest architected material possible when placed under quasi-static compression to 5% strain. The structure will be created using nanoscale 3D printing tools to validate the design. The design constraints are as follows: </strong></p>
        <ul style="margin:10px;">
            <li style="padding:0;">Cubic "unit cell" of side length 10mm</li>
            <li style="padding:0;">Faces must be periodic</li>
            <li style="padding:0;">No closed volumes within the unit cell</li>
            <li style="padding:0;">Relative density between 20% and 25%</li>
            <li style="padding:0;">Surpass the performance (stiffness and toughness) of the reference structure, a Tetrakaidecahedron unit cell.</li>
        </ul>
        <div style="display:flex;align-items:flex-start;gap:1rem;flex-wrap:wrap;box-sizing:border-box;justify-content:center;align-items:center;">
            <figure style="flex:1 1 45%;max-width:300px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/sp_cell.png" alt="Left image"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:5px;font-size:1rem;color:#555;">
                Isometric View of Schwarz P Unit Cell
                </figcaption>
            </figure>
            <figure style="flex:1 1 45%;max-width:290px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/sp_normal.png" alt="Left image"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:5px;font-size:1rem;color:#555;">
                Orthogonal View of Scwarz P Unit Cell Face
                </figcaption>
            </figure>
            <figure style="flex:1 1 45%;max-width:280px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/sp2x2x2.png" alt="Left image"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:5px;font-size:1rem;color:#555;">
                Trimetric View of Schwarz P 2x2x2 Array
                </figcaption>
            </figure>
        </div>
        <p><strong>The Schwarz P surface is a triply periodic minimal surface widely used in engineering and biomedicine. I chose to model my unit cube after this structure for several reasons:</strong></p>
        <ul style="margin:10px;">
            <li style="padding:0;"><strong>High Area Moment of Inertia</strong>: The hollow cylindrical faces generates a high area moment of inertia that increases the stiffness of the material.</li>
            <li style="padding:0;"><strong>Continuous Surface Curvatures</strong>: The continuous contours of the Schwarz P design helps dissipate energy efficiently and minimizes stress concentrations.</li>
            <li style="padding:0;"><strong>Axial Loading Pathway</strong>: The Schwarz P design causes the forces being transmitted through the structure to follow an axial loading behavior (compared to transverse loading), which generates higher stiffness to density ratios.</li>
        </ul>
        <p style="margin:0">To create the CAD, I used <strong>surface modeling extrusions</strong> to draw the curvature profiles, which I then mirrored and thickened to create the final structure. All the dimensions are <strong>parameterized</strong>, so I can manipulate the diameters and thicknesses to find the optimal geometric configuration. A linear pattern was then used to create the 2x2x2 array of cells.
        </p>
        <h2 style="margin:0 0 0.5rem; text-align: center; padding-top:20px;">Simulation Results</h2>
        <p style="margin:0"><strong>To determine the stiffness of the Schwarz P design, I ran an FEA simulation on the structure. The simulation uses the following parameters:</strong></p>
        <ul style="margin:10px;">
            <li style="padding:0;"><strong>Material Properties:</strong> Young's Modulus E = 2750 MPa, Poisson’s ratio ν = 0.4, and Density ρ = 1100 kg/m^3</li>
            <li style="padding:0;"><strong>Loading Conditions:</strong> Fix one face and apply a 5% compressive strain on the other face.</li>
        </ul>
        <div style="display:flex;align-items:flex-start;gap:1rem;flex-wrap:wrap;box-sizing:border-box;justify-content:center;align-items:center;">
            <figure style="flex:1 1 45%;max-width:250px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/sp_vm.png" alt="Left image"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:5px;font-size:1rem;color:#555;">
                Von Mises Plot of Schwarz P Unit Cell
                </figcaption>
            </figure>
            <figure style="flex:1 1 45%;max-width:250px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/sp_rforce.png" alt="Left image"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:5px;font-size:1rem;color:#555;">
                Reaction force experienced by Schwarz P Unit Cell
                </figcaption>
            </figure>
            <figure style="flex:1 1 45%;max-width:250px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/sp2x2x2_vm.png" alt="Left image"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:5px;font-size:1rem;color:#555;">
                Von Mises Plot of Schwarz P 2x2x2 Array
                </figcaption>
            </figure>
            <figure style="flex:1 1 45%;max-width:250px;text-align:center;margin:0;">
                <img src="/assets/img/uploads/sp2x2x2_rf.png" alt="Left image"
                    style="width:100%;height:auto;border-radius:12px;display:block;">
                <figcaption style="margin-top:5px;font-size:1rem;color:#555;">
                Reaction force experienced by Schwarz P 2x2x2 Array
                </figcaption>
            </figure>
        </div>
        <p>Using the reaction force experienced by the face at the fixed interface, I calculated the effective Young's Modulus to determine the effective stiffness of the Schwarz P design. <br><strong>For the unit cell, the effective Young's Modulus E* = 87.6 MPa</strong>, which is over double the reference structure's (E* = 40 MPa). <br><strong>The 2x2x2 array generated a higher stiffness, having an effective Young's Modulus E* = 126.6 MPa</strong>, showing a trend between increasing array size and stiffness.</p>
        <h2 style="margin:0 0 0.5rem; text-align: center; padding-top:20px;">Fabrication (TO BE CONTINUED)</h2>
    </div>
