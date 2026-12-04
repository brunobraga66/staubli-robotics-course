<div align="center">

<img src="./assets/readme-header.svg" alt="Stäubli Robotics Course — Industrial Robotics Learning Series, Volume 04; VAL3; 100 exercises, 13 modules, 10 full projects, 103 PDF pages" width="1080">

[**Practice workbook (PDF)**](./Staubli_Robot_Programming_Workbook.pdf) &nbsp;·&nbsp; [Course roadmap](#02--course-roadmap) &nbsp;·&nbsp; [Tools and study mode](#03--tools-and-study-mode) &nbsp;·&nbsp; [Exercise index](#06--exercise-index) &nbsp;·&nbsp; [Resources](./resources/)

</div>

---

## 01 / Overview

A personal, independent learning course focused on VAL3, industrial robot programming, point and offset data, coordinate systems, fictional PLC interfaces, diagnostics, software architecture and full offline engineering projects. The parallel curricula are designed to compare platform-specific implementations of similar engineering problems.

| Study format | Language | Environment | Workbook |
| :--- | :--- | :--- | :--- |
| Self-paced · English · Offline | VAL3 | VS Code / optional Robotics Suite | [103-page PDF](./Staubli_Robot_Programming_Workbook.pdf) |

### Practice workbook

The offline edition contains all 100 exercises, a clickable module index, individual tasks, acceptance criteria, test checklists and resource references. The last chapter contains ten full projects.

**[Open the workbook](./Staubli_Robot_Programming_Workbook.pdf)** · [Download PDF](https://github.com/brunobraga66/staubli-robotics-course/raw/main/Staubli_Robot_Programming_Workbook.pdf) · [Download course ZIP](https://github.com/brunobraga66/staubli-robotics-course/archive/refs/heads/main.zip)

## 02 / Course roadmap

| No. | Module | Exercises | Stage |
| :---: | :--- | :---: | :--- |
| 01 | [Fundamentals](./exercises/01_Fundamentals/) | 01–08 | Foundation |
| 02 | [Variables and Data Types](./exercises/02_Variables_and_Data_Types/) | 09–16 | Foundation |
| 03 | [Conditions and Loops](./exercises/03_Conditions_and_Loops/) | 17–24 | Foundation |
| 04 | [Routines and Functions](./exercises/04_Routines_and_Functions/) | 25–32 | Foundation |
| 05 | [Motion Programming](./exercises/05_Motion_Programming/) | 33–40 | Robot programming |
| 06 | [Tools and Coordinate Systems](./exercises/06_Tools_and_Coordinate_Systems/) | 41–48 | Robot programming |
| 07 | [Positions, Arrays and Offsets](./exercises/07_Positions_Arrays_and_Offsets/) | 49–56 | Robot programming |
| 08 | [I/O and PLC Handshakes](./exercises/08_IO_and_PLC_Handshakes/) | 57–64 | Robot programming |
| 09 | [Recipes and Data Management](./exercises/09_Recipes_and_Data_Management/) | 65–71 | Engineering practice |
| 10 | [Error Handling and Diagnostics](./exercises/10_Error_Handling_and_Diagnostics/) | 72–78 | Engineering practice |
| 11 | [Program Architecture](./exercises/11_Program_Architecture/) | 79–84 | Engineering practice |
| 12 | [Offline Testing](./exercises/12_Offline_Testing/) | 85–90 | Verification |
| 13 | [Full Projects](./exercises/13_Full_Projects/) | 91–100 | Capstone |

## 03 / Tools and study mode

```bash
git clone https://github.com/brunobraga66/staubli-robotics-course.git
cd staubli-robotics-course
```

Use VS Code for VAL3 program-body worksheets. Stäubli Robotics Suite is optional where available. Native .pjx/.pgx/.dtx project packaging and controller execution are not provided.

Native .pjx/.pgx/.dtx packaging and licensed execution are not included. Write your own language sketches in the corresponding solution worksheets or VAL3 program-body text and data worksheets. Review the correct manufacturer's language reference for your controller version. [Official software information](https://www.staubli.com/global/en/robotics/products/robot-software/staubli-robotics-suite.html).

> [!IMPORTANT]
> this is a source-review and offline learning course, not a certified training course or a deployable robot application. No exercise requires a physical robot or paid simulator. Native execution, reachability, collisions, controller options, payload and safety are not validated. Never transfer these training examples to real machinery. Safety functions and live controller configuration are outside scope.

[VAL3 source example](./resources/native_examples/)

## 04 / Study workflow

| Step | Practice |
| :---: | :--- |
| 01 | Read the task in `exercises/` and identify the expected result. |
| 02 | Write an independent source sketch or review in the matching `solutions/` worksheet. |
| 03 | Use the fictional datasets and examples in `resources/`. |
| 04 | Record paper traces, boundary tests, invalid cases and assumptions. |
| 05 | Review the source and document all outstanding controller-dependent checks as NOT RUN. |

```text
staubli-robotics-course/
├── assets/       # README visual identity
├── exercises/    # English tasks and acceptance criteria
├── solutions/    # Independent working copies
├── resources/    # Fictional CSV fixtures, source samples and checklists
├── Staubli_Robot_Programming_Workbook.pdf
└── README.md
```

[Browse solutions](./solutions/) · [Resource guide](./resources/README.md)

Keep the original resources unchanged. A passing paper test is not a native-runtime test.

## 05 / Full projects

Exercises 91–100 combine multiple engineering skills into larger offline deliverables with acceptance criteria. Selected projects:

| No. | Project |
| :---: | :--- |
| 91 | [Recipe management application](./exercises/13_Full_Projects/ex91.md) |
| 93 | [Virtual inspection station](./exercises/13_Full_Projects/ex93.md) |
| 100 | [Industrial robotics capstone](./exercises/13_Full_Projects/ex100.md) |

[Browse all ten full projects](./exercises/13_Full_Projects/)

## 06 / Exercise index

Expand a module to browse every exercise. The original task files remain the reference.

<details>
<summary><strong>01 / Fundamentals</strong> · 8 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 01 | [Controller and language](./exercises/01_Fundamentals/ex01.md) |
| 02 | [Source anatomy](./exercises/01_Fundamentals/ex02.md) |
| 03 | [First routine](./exercises/01_Fundamentals/ex03.md) |
| 04 | [Comments and naming](./exercises/01_Fundamentals/ex04.md) |
| 05 | [Numeric units](./exercises/01_Fundamentals/ex05.md) |
| 06 | [Program inventory](./exercises/01_Fundamentals/ex06.md) |
| 07 | [Offline review](./exercises/01_Fundamentals/ex07.md) |
| 08 | [Version and compatibility](./exercises/01_Fundamentals/ex08.md) |

</details>

<details>
<summary><strong>02 / Variables and Data Types</strong> · 8 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 09 | [Part counter](./exercises/02_Variables_and_Data_Types/ex09.md) |
| 10 | [Boolean states](./exercises/02_Variables_and_Data_Types/ex10.md) |
| 11 | [Constants](./exercises/02_Variables_and_Data_Types/ex11.md) |
| 12 | [Real arithmetic](./exercises/02_Variables_and_Data_Types/ex12.md) |
| 13 | [Strings and messages](./exercises/02_Variables_and_Data_Types/ex13.md) |
| 14 | [Structured position](./exercises/02_Variables_and_Data_Types/ex14.md) |
| 15 | [Array or indexed storage](./exercises/02_Variables_and_Data_Types/ex15.md) |
| 16 | [Scope and lifetime](./exercises/02_Variables_and_Data_Types/ex16.md) |

</details>

<details>
<summary><strong>03 / Conditions and Loops</strong> · 8 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 17 | [Positive cycle time](./exercises/03_Conditions_and_Loops/ex17.md) |
| 18 | [Tolerance check](./exercises/03_Conditions_and_Loops/ex18.md) |
| 19 | [Recipe selection](./exercises/03_Conditions_and_Loops/ex19.md) |
| 20 | [Combined conditions](./exercises/03_Conditions_and_Loops/ex20.md) |
| 21 | [Counted loop](./exercises/03_Conditions_and_Loops/ex21.md) |
| 22 | [Bounded search](./exercises/03_Conditions_and_Loops/ex22.md) |
| 23 | [Nested iteration](./exercises/03_Conditions_and_Loops/ex23.md) |
| 24 | [Retry budget](./exercises/03_Conditions_and_Loops/ex24.md) |

</details>

<details>
<summary><strong>04 / Routines and Functions</strong> · 8 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 25 | [Reusable calculation](./exercises/04_Routines_and_Functions/ex25.md) |
| 26 | [Parameter passing](./exercises/04_Routines_and_Functions/ex26.md) |
| 27 | [Return status](./exercises/04_Routines_and_Functions/ex27.md) |
| 28 | [Local data](./exercises/04_Routines_and_Functions/ex28.md) |
| 29 | [Routine composition](./exercises/04_Routines_and_Functions/ex29.md) |
| 30 | [Read-only data](./exercises/04_Routines_and_Functions/ex30.md) |
| 31 | [Dispatch table](./exercises/04_Routines_and_Functions/ex31.md) |
| 32 | [Call graph](./exercises/04_Routines_and_Functions/ex32.md) |

</details>

<details>
<summary><strong>05 / Motion Programming</strong> · 8 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 33 | [Joint motion concept](./exercises/05_Motion_Programming/ex33.md) |
| 34 | [Linear motion concept](./exercises/05_Motion_Programming/ex34.md) |
| 35 | [Circular motion concept](./exercises/05_Motion_Programming/ex35.md) |
| 36 | [Speed data](./exercises/05_Motion_Programming/ex36.md) |
| 37 | [Path continuity](./exercises/05_Motion_Programming/ex37.md) |
| 38 | [Position configuration](./exercises/05_Motion_Programming/ex38.md) |
| 39 | [Motion sequence audit](./exercises/05_Motion_Programming/ex39.md) |
| 40 | [Path length calculation](./exercises/05_Motion_Programming/ex40.md) |

</details>

<details>
<summary><strong>06 / Tools and Coordinate Systems</strong> · 8 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 41 | [Tool concept](./exercises/06_Tools_and_Coordinate_Systems/ex41.md) |
| 42 | [Frame concept](./exercises/06_Tools_and_Coordinate_Systems/ex42.md) |
| 43 | [Translation](./exercises/06_Tools_and_Coordinate_Systems/ex43.md) |
| 44 | [Rotation](./exercises/06_Tools_and_Coordinate_Systems/ex44.md) |
| 45 | [Frame composition](./exercises/06_Tools_and_Coordinate_Systems/ex45.md) |
| 46 | [Tool/frame review](./exercises/06_Tools_and_Coordinate_Systems/ex46.md) |
| 47 | [Tool data integrity](./exercises/06_Tools_and_Coordinate_Systems/ex47.md) |
| 48 | [Frame verification plan](./exercises/06_Tools_and_Coordinate_Systems/ex48.md) |

</details>

<details>
<summary><strong>07 / Positions, Arrays and Offsets</strong> · 8 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 49 | [Position table](./exercises/07_Positions_Arrays_and_Offsets/ex49.md) |
| 50 | [Recipe-dependent points](./exercises/07_Positions_Arrays_and_Offsets/ex50.md) |
| 51 | [Fixed versus indexed points](./exercises/07_Positions_Arrays_and_Offsets/ex51.md) |
| 52 | [Translation offset](./exercises/07_Positions_Arrays_and_Offsets/ex52.md) |
| 53 | [Offset frame awareness](./exercises/07_Positions_Arrays_and_Offsets/ex53.md) |
| 54 | [Offset limits](./exercises/07_Positions_Arrays_and_Offsets/ex54.md) |
| 55 | [Array boundary](./exercises/07_Positions_Arrays_and_Offsets/ex55.md) |
| 56 | [Teaching data audit](./exercises/07_Positions_Arrays_and_Offsets/ex56.md) |

</details>

<details>
<summary><strong>08 / I/O and PLC Handshakes</strong> · 8 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 57 | [Signal catalogue](./exercises/08_IO_and_PLC_Handshakes/ex57.md) |
| 58 | [Boolean input snapshot](./exercises/08_IO_and_PLC_Handshakes/ex58.md) |
| 59 | [Status word](./exercises/08_IO_and_PLC_Handshakes/ex59.md) |
| 60 | [Handshake states](./exercises/08_IO_and_PLC_Handshakes/ex60.md) |
| 61 | [Rising edge](./exercises/08_IO_and_PLC_Handshakes/ex61.md) |
| 62 | [Timeout model](./exercises/08_IO_and_PLC_Handshakes/ex62.md) |
| 63 | [Invalid combinations](./exercises/08_IO_and_PLC_Handshakes/ex63.md) |
| 64 | [I/O interface review](./exercises/08_IO_and_PLC_Handshakes/ex64.md) |

</details>

<details>
<summary><strong>09 / Recipes and Data Management</strong> · 7 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 65 | [Recipe data model](./exercises/09_Recipes_and_Data_Management/ex65.md) |
| 66 | [Recipe validation](./exercises/09_Recipes_and_Data_Management/ex66.md) |
| 67 | [Recipe revision](./exercises/09_Recipes_and_Data_Management/ex67.md) |
| 68 | [Recipe selection trace](./exercises/09_Recipes_and_Data_Management/ex68.md) |
| 69 | [CSV import plan](./exercises/09_Recipes_and_Data_Management/ex69.md) |
| 70 | [Default policy](./exercises/09_Recipes_and_Data_Management/ex70.md) |
| 71 | [Data consistency](./exercises/09_Recipes_and_Data_Management/ex71.md) |

</details>

<details>
<summary><strong>10 / Error Handling and Diagnostics</strong> · 7 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 72 | [Diagnostic catalogue](./exercises/10_Error_Handling_and_Diagnostics/ex72.md) |
| 73 | [Error reporting](./exercises/10_Error_Handling_and_Diagnostics/ex73.md) |
| 74 | [Timeout reporting](./exercises/10_Error_Handling_and_Diagnostics/ex74.md) |
| 75 | [Fault history](./exercises/10_Error_Handling_and_Diagnostics/ex75.md) |
| 76 | [Diagnostic acknowledgement](./exercises/10_Error_Handling_and_Diagnostics/ex76.md) |
| 77 | [Platform diagnostics](./exercises/10_Error_Handling_and_Diagnostics/ex77.md) |
| 78 | [Recovery design review](./exercises/10_Error_Handling_and_Diagnostics/ex78.md) |

</details>

<details>
<summary><strong>11 / Program Architecture</strong> · 6 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 79 | [Module layout](./exercises/11_Program_Architecture/ex79.md) |
| 80 | [Naming and interfaces](./exercises/11_Program_Architecture/ex80.md) |
| 81 | [Shared data ownership](./exercises/11_Program_Architecture/ex81.md) |
| 82 | [State machine design](./exercises/11_Program_Architecture/ex82.md) |
| 83 | [Concurrent tasks review](./exercises/11_Program_Architecture/ex83.md) |
| 84 | [Maintainability review](./exercises/11_Program_Architecture/ex84.md) |

</details>

<details>
<summary><strong>12 / Offline Testing</strong> · 6 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 85 | [Table-driven tests](./exercises/12_Offline_Testing/ex85.md) |
| 86 | [Offset regression](./exercises/12_Offline_Testing/ex86.md) |
| 87 | [Handshake replay](./exercises/12_Offline_Testing/ex87.md) |
| 88 | [Static review](./exercises/12_Offline_Testing/ex88.md) |
| 89 | [Motion verification checklist](./exercises/12_Offline_Testing/ex89.md) |
| 90 | [Acceptance report](./exercises/12_Offline_Testing/ex90.md) |

</details>

<details>
<summary><strong>13 / Full Projects</strong> · 10 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 91 | [Recipe management application](./exercises/13_Full_Projects/ex91.md) |
| 92 | [Point and offset audit tool](./exercises/13_Full_Projects/ex92.md) |
| 93 | [Virtual inspection station](./exercises/13_Full_Projects/ex93.md) |
| 94 | [Production reporting module](./exercises/13_Full_Projects/ex94.md) |
| 95 | [Alarm and diagnostic manager](./exercises/13_Full_Projects/ex95.md) |
| 96 | [Tool and frame review package](./exercises/13_Full_Projects/ex96.md) |
| 97 | [Offline handshake model](./exercises/13_Full_Projects/ex97.md) |
| 98 | [Tray and station data planner](./exercises/13_Full_Projects/ex98.md) |
| 99 | [Engineering workspace](./exercises/13_Full_Projects/ex99.md) |
| 100 | [Industrial robotics capstone](./exercises/13_Full_Projects/ex100.md) |

</details>

## 07 / Industrial Robotics Learning Series

Independent industrial robot programming courses in my robotics learning portfolio.

| Vol. | Course | Language |
| :---: | :--- | :--- |
| 01 | [KUKA](https://github.com/brunobraga66/kuka-robotics-course) | KRL |
| 02 | [ABB](https://github.com/brunobraga66/abb-robotics-course) | RAPID |
| 03 | [FANUC](https://github.com/brunobraga66/fanuc-robotics-course) | TP / KAREL |
| 04 | **Stäubli** · Current course | VAL3 |

---

<div align="center">

**Learn. Design. Review. Validate.**

Personal learning portfolio · [@brunobraga66](https://github.com/brunobraga66)

Independent educational material; not affiliated with the manufacturers.

</div>
