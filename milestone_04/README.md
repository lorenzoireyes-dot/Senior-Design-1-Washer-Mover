# Milestone 04: Prototype Integration and System Testing

**Clemson University | ECE 4950 | Group 18 | Fall 2026**

[Back to project overview](../README.md)

## Objective

Integrate the washer positioning project's MATLAB interface, camera based object detection, motor control, encoder feedback, electronics, and mechanical fixtures into a working prototype. This folder documents the completed milestone, including the final engineering report, integrated prototype design files, and recorded demonstrations. Completion of the milestone does not imply that every performance requirement was fully satisfied.

## What is included

| Area | Files and purpose |
| --- | --- |
| [Final engineering report](milestone4_g18.pdf) | Final design documentation, requirements evaluation, results, limitations, and recommendations |
| [MATLAB and Simulink](Matlab%20Code/) | [Current App Designer GUI](Matlab%20Code/test_milestone4.mlapp), [game board model](Matlab%20Code/GameBoard_Fall26.slx), and [motor model](Matlab%20Code/MotorModel_Sp23_V22b.slx) |
| [Encoder interface](Matlab%20Code/) | [MATLAB System object](Matlab%20Code/Encoder_arduino.m), [C++ support](Matlab%20Code/encoder_arduino.cpp), and [header](Matlab%20Code/encoder_arduino.h) for Arduino quadrature encoder readings |
| [Electrical schematic](Electrical%20Schematic/ECE4950_Group18_Electrical_Schematic_Rev1.1.pdf) | Revision 1.1 PDF of the group electrical design |
| [3D print files](3d_print_files/) | SolidWorks parts and STL exports for the first and second design iterations, a motor holder, servo attachment, and board holder |
| [Prototype photos and GUI images](pictures/Prototype%201/) | Prototype photographs, camera and washer detection examples, a selection test, GUI test, and a bug image |
| [MK2 drawings and vision evidence](pictures/Prototype%202/) | Mechanical drawings, image masks, difference images, and labeled washer detections |
| [Main MK2 washer sorting demonstration](Video/mk2_washer_sort_successful_main.mp4) · [MK2 sorting run 1](Video/mk2_washer_sort_successful_1.mp4) · [MK2 sorting run 2](Video/mk2_washer_sort_successful_2.mp4) | Three recorded MK2 washer sorting demonstrations |
| [Earlier recorded test](Video/Test%20Run.mp4) and [assembly video](Video/assembly%20with%20video%283%29.mp4) | Prototype operation and assembly demonstrations |

## System architecture

The intended workflow is: capture or process a camera image, identify and select a washer in the MATLAB GUI, convert the target to a commanded position, and use Simulink with Arduino motor control and encoder feedback to position the mechanism. The mechanical fixtures support the motor, camera, and board. Consult the schematic and native model files for specific connections and control details.

The [encoder MATLAB class](Matlab%20Code/Encoder_arduino.m) declares an external code dependency. Its companion C++ file implements Arduino interrupts and count tracking for quadrature encoder inputs. These files are **source dependencies**, not disposable generated firmware.

## Prototype and design evidence

**Mechanical iterations**

- [MK1 motor and camera holder](3d_print_files/MK1/SeniorDesign_motor%26camholder_pic_MK1.png), with a native SolidWorks part and STL.
- [MK2 base](3d_print_files/MK2/Senior%20Design%20Base.SLDPRT) and [STL](3d_print_files/MK2/Senior%20Design%20Base.STL).
- [MK2 base lid](3d_print_files/MK2/Base%20Lid.SLDPRT), [cam attachment](3d_print_files/MK2/Cam%20attachment.SLDPRT), and [cam extension](3d_print_files/MK2/Cam%20Extension.SLDPRT).
- [MK2 engineering drawings](pictures/Prototype%202/), including the base, lid, cam attachment, motor holder, and game board holder.
- [MK2 motor holder](3d_print_files/MK2/motor_holder.SLDPRT), plus [STL](3d_print_files/MK2/motor_holder.STL).
- [Servo attachment](3d_print_files/Servo_motor_attachment.SLDPRT) and [game board holder](3d_print_files/gameboard_holder.SLDPRT).

**Computer vision and interface**

- [Empty board](pictures/Prototype%201/Empty%20Game%20Board.png) and [board with washers](pictures/Prototype%201/Game%20Board%20with%20Washers.png).
- [Extracted image](pictures/Prototype%201/Extracted%20Image.png), [detected objects](pictures/Prototype%201/Detected%20Objects.png), and [washer selection test](pictures/Prototype%201/Washer%20Selection%20Test.png).
- [GUI test](pictures/Prototype%201/GUI%20Test.png) and [documented bug](pictures/Prototype%201/Bug.png).

- [MK2 background and current image](pictures/Prototype%202/mk2_gameboard_bg_and_current_img.png), [board and well masks](pictures/Prototype%202/mk2_gameboard_boardMask_and_wellMask.png), [difference image](pictures/Prototype%202/mk2_gameboard_difference_img.png), and [labeled washer detections](pictures/Prototype%202/mk2_gui_washers_labled.png).

**Hardware and demonstration**

- [Electrical schematic revision 1.1](Electrical%20Schematic/ECE4950_Group18_Electrical_Schematic_Rev1.1.pdf)
- [Main MK2 washer sorting demonstration](Video/mk2_washer_sort_successful_main.mp4)
- [MK2 sorting run 1](Video/mk2_washer_sort_successful_1.mp4)
- [MK2 sorting run 2](Video/mk2_washer_sort_successful_2.mp4)
- [Earlier test run](Video/Test%20Run.mp4)
- [Assembly video](Video/assembly%20with%20video%283%29.mp4)

## Opening the project

1. Use MATLAB with Simulink, App Designer, and the support packages needed for the project's Arduino hardware.
2. Download the contents of `Matlab Code` together. Open `test_milestone4.mlapp` in App Designer and inspect `GameBoard_Fall26.slx` and `MotorModel_Sp23_V22b.slx` in Simulink.
3. Review model hardware settings, assigned pins, camera availability, serial connectivity, and hardware wiring before attempting deployment.
4. Keep the encoder `.m`, `.cpp`, and `.h` sources available when building a model that uses the custom encoder block. Its `updateBuildInfo` method currently expects support sources in a sibling `src` directory, whereas the uploaded C++ and header are stored beside the MATLAB class. The source path or local directory layout may need correction before a clean rebuild.
5. Consult the schematic rather than assuming a particular pinout from the README.

**Reproducibility note:** The repository contains the native project sources, but the uploaded files have not been independently executed or validated in a clean environment. The three MK2 videos document reported successful sorting runs, not a complete quantitative acceptance test.

## Project status

**Milestone 04 complete.** The [final engineering report](milestone4_g18.pdf), GUI, controller models, encoder support code, mechanical design iterations, electrical schematic, test imagery, and assembly and test videos are available. The prototype demonstrates the intended integrated design concept, with three uploaded videos identified as successful MK2 sorting runs. Consistent positioning and repeatable autonomous washer transfer remain limitations. Refer to the final report for the team's evaluation. The models have not been independently rebuilt or validated, and no unverified numerical performance or reliability claims are made here.

## Team

Group 18: Aden Casselman, Elijah Jarrett, Lorenzo Reyes, Skyler Beck, and Tyler Burton. This repository documents collaborative work and does not assign individual credit without corroborating evidence.
