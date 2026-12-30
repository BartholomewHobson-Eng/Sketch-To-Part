# Sketch-To-Part


A system combining electro-mechanical integration, that inputs rough part sketches, processes them using an LLM into DWG and STL files before outputting 3D prints. 

**Status:** Early development. Current focus: image processing within the Processing system.

## Overview

<!--
TODO: 1-2 short paragraphs, your words. Try answering:
- What problem does this solve, and who has that problem?
- Why did you choose to build it?
- What would "working" look like in one real example (e.g. a sketched bracket)?
-->

The problem: I currently engage in regular sketching both for my own skills and while attempting to solve common household problems. Converting these sketches into functioning 3D prints currently takes a significant amount of time, a resource that I do not have a lot of outside of work. The intention behind this system to cut down the time taken to produce the initial 3D model - which I can then refine. 

The reason: While functionally useful in my day-to-day life, this project will develop my skills in software development & management as well as using AI to develop LLM tools. I hope to finish the project with an improved full-stack fluency across backend, frontend and integrations. There will also be physical integration elements requiring soldering, part design, testing and refining. 

The result: A real result would be a 3D printed bracket to replace a broken part on a drying rack. I have currently implemented a "hot-fix" solution, but believe a full redesign would benefit the longevity of the product. By designing a part to solve a real problem, this system should prove its usefulness. 



## System architecture

The system is split into three subsystems: Input, Processing and Output.

```mermaid
flowchart LR
    subgraph IN["Input system"]
        A["Hand sketch"] --> B["Raspberry Pi camera"]
    end
    subgraph PR["Processing system (current focus)"]
        C["Image processing"] --> D["LLM interpretation"] --> E["Validation"] --> F["CAD generation"]
    end
    subgraph OUT["Output system"]
        G["Slicing"] --> H["3D printer"]
    end
    B -. "image (wireless, later)" .-> C
    F -. "3D model (wireless, later)" .-> G
```

| Subsystem | Role | Main hardware / software | Status |
|---|---|---|---|
| Input | Capture the sketch as an image | Raspberry Pi camera, wireless link | Later |
| Processing | Turn the image into a 3D model | Image processing, LLM, CAD generation | **In progress** |
| Output | Turn the 3D model into a part | 3D printer, wireless link | Later |


Both the Input and Output systems have currently functioning work around, which is why they are de-prioritised. Input can be captured on a phone camera, while the 3D printer can be programmed using a USB flash drive. The Processing will be the more complex and the more useful skills development, and thus remains the priority

### Input system

The "input" system will be a RPi camera installed onto a Rpi Zero and wirelessly communicate with the central PC. This will need to include a physical mount or container and may need further systems such as lighting control, lens focussing and camera angle control.


| Subsystem | Part Selected | Reasoning |
|---|---|---|
| Microprocessor | RPi Zero | Currently available board, known for its camera integration. |
| Camera | ZeroCam - Camera for Rasperry Pi Zero | Designed for integration with RPi Zero, relatively cheap but with good performance rating, small. |
| Lighting | LED Ring Light - 76mm Diameter | Minimum integration with RPi Zero, cool white with dimming options, ideal for lightning camera lens, fits around camera. |
| Housing | 3D printed part | Mechnical housing will need to be custom build and likely include a mechanical arm and a system to guarantee stability / correct angle. |


### Processing system

The "Processing" system will be the LLM and ideally turned into an application. As an LLM cannot drive a 3D printer directly, something must convert the image into a 3D printable part that can then be checked by an operator. 


| Stage | Input | Output | Candidate tool |
|---|---|---|---|
| 1. Image processing | Photo of sketch | Clean, flattened image | OpenCV |
| 2. LLM interpretation | Clean image | Shapes and dimensions as JSON | TODO: model |
| 3. Validation | JSON | Accepted JSON, or a list of errors | Python |
| 4. CAD generation | Accepted JSON | 3D model (STEP / STL) | CadQuery |

<!--
TODO: Explain your reasoning. For example:
- Why this LLM? Cloud API or local, and what does that mean for cost and privacy?
- What happens when a dimension is missing or unreadable: ask the user, or reject?
- What did you try that did not work?
-->

_TODO_

### Output system

<!-- BH verbatim: -->
The output system is the 3D printer and will eventually include a wireless connection, enabling the printer to be tasked without physical connection.

<!-- TODO: Printer model, slicer, and how a person approves a job before it prints. -->

| Subsystem | Part | Reasoning |
|---|---|---|---|
| 3D Printer | Elegoo Centauri 2 Combo | Provides 4 options for materials, high degree of accuracy, simple to maintain. |
| Splicer | Elegoo Splicer | Required to function with the Centauri 2 Combo. |
| Wireless Processor | TBC RPi microprocessor | Will need to provide commands to the Centauri including material choices. Files could be relatively complex and RPi board provide good capability. Need to determine precise requirements. |
| Wirelss Antenna | TBC | Could be build-in with the board or seperate subsystem. Need to understand communication requirements. |


Other features to be considered will be material choice and how the overall system knows what is available. The Centauri 2 Combo is aware of what materials are loaded via an RFID system and on-board memory bank, but this need to be explored further in terms of how it can be accessed via an external application.

### Interfaces

<!-- PROPOSED: fixing these early is what lets the Input and Output systems be built later. -->

| Interface | From | To | Format | Interim method |
|---|---|---|---|---|
| IF-01 | Input | Processing | JPEG / PNG image | Phone photo copied into a folder |
| IF-02 | Processing | Output | STL file | Manual slicing, file moved by flash drive |

## Scope of the first version

**In scope**

- One flat part of constant thickness per sketch
- Straight-sided or circular outlines, with circular through-holes
- Dimensions handwritten on the sketch, in millimetres

**Out of scope for now**

- Multiple views, curved surfaces, threads and assemblies
- Tolerances
- Wireless links

## Requirements

| ID | Requirement | Verification | Status |
|---|---|---|---|
| REQ-01 | The system shall read handwritten dimensions correctly in at least 95 % of test sketches | Test | Not started |
| REQ-02 | The system shall output an error free STL file able to be opening in Fusion 360 for examination by the operator | Test | Not started |
| REQ-03 | The system shall report  | _TODO_ | _TODO_ |

**These are early testing requirements forming the backbone of Version 1 - they will be expanded and improved upon as the project progresses.**

## Roadmap

Both the Input and Output systems can be built and tested later, the main focus initially shall be the image processing within the Processing system.

- [ ] **Phase 1: Image processing.** Collect test sketches; produce clean, flattened images
- [ ] **Phase 2: Interpretation.** Extract shapes and dimensions with the LLM; measure accuracy
- [ ] **Phase 3: CAD generation.** Produce a 3D model and print the first part by hand transfer
- [ ] **Phase 4: Input system.** Raspberry Pi camera and wireless image transfer
- [ ] **Phase 5: Output system.** Wireless printing

## Getting started

_Not yet available._

## Results

| Sketch | Generated model | Printed part | Intended / measured (mm) |
|---|---|---|---|
| _TODO_ | _TODO_ | _TODO_ | _TODO_ |

## Design decisions and lessons learned

| Date | Decision | Alternatives | Why |
|---|---|---|---|
| _TODO_ | _TODO_ | _TODO_ | _TODO_ |

## Author

<!-- TODO: One or two lines about you, in your words. -->

[BartholomewHobson-Eng](https://github.com/BartholomewHobson-Eng)

## Licence

© 2024 Bartholomew Hobson. All rights reserved.

This repository is shared for viewing only. No permission is granted to copy, modify or redistribute its contents without written consent.