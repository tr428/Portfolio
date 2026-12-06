---
layout: project
title: Viscoelastic Torsional Damper
description: Mechanical CAD, prototyping, and experimental validation for Cornell Seismic Design.
technologies:
  - Fusion 360
  - 3D Printing
  - Structural Testing
  - MATLAB
featured: true
image: /assets/images/zone2_damper.png
imagealt: Dimensioned CAD drawing of a viscoelastic damper assembly for the competition tower
---

**Cornell Seismic Design | Dynamics Subteam | 2026**

**Competition result:** 8th place, 2026 EERI Seismic Design Competition.

## Project overview

The Cornell Seismic Design Dynamics subteam developed a perimeter-mounted viscoelastic damping system for the 2026 competition tower.

The system used a Sorbothane core constrained within a rigid, 3D-printed PLA housing. Relative motion between connected structural nodes produced cyclic shear deformation in the viscoelastic material, dissipating mechanical energy through hysteretic behavior.

Eight dampers were distributed around the tower perimeter to primarily target torsional response while also providing broadband structural damping.

## My contributions

My work focused on mechanical CAD development and experimental testing, in collaboration with the Dynamics subteam.

- Developed damper geometry and mounting interfaces.
- Contributed to prototype iteration and integration with the balsa structure.
- Installed dampers and helped prepare the experimental setup.
- Conducted repeated free-decay and shake-table testing trials.
- Helped evaluate measured structural response.

## Mechanical design

The geometry constrained the viscoelastic element primarily in shear while fitting within the small-scale balsa structure. Compact mounting interfaces transferred tower motion into the damping element without interfering with surrounding structural members.

Two configurations accommodated different tower zones. Placing the dampers around the perimeter increased their effective torsional moment arm.

### Zone 2 configuration

![Dimensioned drawing of the Zone 2 damper]({{ "/assets/images/zone2_damper.png" | relative_url }})

### Zone 4 configuration

![Dimensioned drawing of the Zone 4 damper]({{ "/assets/images/zone4_damper.png" | relative_url }})

### Damping interface

![Connection detail identifying the Sorbothane element, column sleeve, and column gap]({{ "/assets/images/connection_detail.png" | relative_url }})

The connection integrated the Sorbothane element, column sleeve, and structural interface to transfer relative motion into the damping material.

### Placement on the tower

![Tower diagram identifying the Zone 2 and Zone 4 damper locations]({{ "/assets/images/tower_locations.png" | relative_url }}){: style="max-width: 320px; width: 100%; height: auto;"}

## Experimental validation

Testing compared competition-scale towers with and without the damping devices.

Asymmetric mass loading was used to excite torsional response. Accelerometers mounted on opposite sides of the roof captured free-decay and ground-motion behavior, allowing rotational response to be distinguished from translational motion.

I contributed to damper installation, experimental setup, repeated excitation trials, and evaluation of measured structural response.

![Competition-scale balsa tower used for response testing]({{ "/assets/images/test_tower.png" | relative_url }}){: style="max-width: 320px; width: 100%; height: auto;"}

### Frequency analysis

FFT analysis helped identify dominant response frequencies.

![FFT of measured acceleration signals used to identify dominant response frequencies]({{ "/assets/images/fft_test.png" | relative_url }})

### Free-decay testing

Free-decay measurements supported the evaluation of damping behavior.

![Measured acceleration signals during a free-decay test]({{ "/assets/images/free_decay.png" | relative_url }})

## System identification

The team developed an OKID-ERA system-identification workflow using measured base acceleration as the input and roof acceleration as the output.

GM1 ground-motion data were used for model development and tuning, while a separate GM2 record was reserved for independent validation.

The reduced-order state-space model was used to identify modal frequencies and damping ratios and to compare predicted and measured acceleration and displacement response.

## Team testing results

The team's testing reported the following improvements:

| Performance measure | Reported result |
|---|---|
| Equivalent torsional damping ratio | Increased from 4.37% to 11.3% |
| RMS torsional acceleration | Reduced by 10% |
| Relative roof displacement | Reduced by 12% |
| Roof-to-base RMS acceleration | Reduced by 9% |

These are results for the team's tested configuration, developed through the combined work of the Dynamics subteam.

## What I learned

This project connected mechanical design decisions directly to measured dynamic performance. Designing the damping element was only part of the challenge: mounting geometry, assembly, and integration with the surrounding structure also shaped the system's behavior.

My work strengthened my experience in CAD, prototyping, experimental setup, and interpreting structural response.