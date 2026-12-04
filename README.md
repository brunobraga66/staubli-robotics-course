<div align="center">

# 🤖 Stäubli Robotics Course

**Industrial Robotics Learning Series · Volume 04**

![Exercises](https://img.shields.io/badge/Exercises-100-475569?style=for-the-badge)
![Modules](https://img.shields.io/badge/Modules-13-475569?style=for-the-badge)
![Projects](https://img.shields.io/badge/Full_Projects-10-475569?style=for-the-badge)
![Mode](https://img.shields.io/badge/Offline-Study-2468A0?style=for-the-badge)

[📘 Workbook](./Staubli_Robot_Programming_Workbook.pdf) · [🗺️ Roadmap](#-course-roadmap) · [📦 Resources](./resources/) · [📂 Exercise index](#-exercise-index)

</div>

## 👋 About this course

A personal, independent learning course focused on VAL3, industrial robot programming, point and offset data, coordinate systems, fictional PLC interfaces, diagnostics, software architecture and full offline engineering projects. The parallel curricula are designed to compare platform-specific implementations of similar engineering problems.

## 📘 Practice workbook

[Download the 100-exercise PDF](./Staubli_Robot_Programming_Workbook.pdf) — 103 A4 pages in English, with a clickable module index, individual exercises, acceptance criteria, test checklists and resource references. The last chapter contains ten full projects. Download the [repository ZIP](https://github.com/brunobraga66/staubli-robotics-course/archive/refs/heads/main.zip) to practise offline.

## 💻 Tools and study mode

Use VS Code for VAL3 program-body worksheets. Stäubli Robotics Suite is optional where available. Native .pjx/.pgx/.dtx project packaging and controller execution are not provided.

Native .pjx/.pgx/.dtx packaging and licensed execution are not included. Write your own language sketches in the corresponding solution worksheets or VAL3 program-body text and data worksheets. Review the correct manufacturer's language reference for your controller version. [Official software information](https://www.staubli.com/global/en/robotics/products/robot-software/staubli-robotics-suite.html).

**Important:** this is a source-review and offline learning course, not a certified training course or a deployable robot application. No exercise requires a physical robot or paid simulator. Native execution, reachability, collisions, controller options, payload and safety are not validated. Never transfer these training examples to real machinery. Safety functions and live controller configuration are outside scope.

## 🗺️ Course roadmap

| Module | Exercises | Count |
|---|---:|---:|
| [01 · Fundamentals](./exercises/01_Fundamentals/) | 01–8 | 8 |
| [02 · Variables and Data Types](./exercises/02_Variables_and_Data_Types/) | 09–16 | 8 |
| [03 · Conditions and Loops](./exercises/03_Conditions_and_Loops/) | 17–24 | 8 |
| [04 · Routines and Functions](./exercises/04_Routines_and_Functions/) | 25–32 | 8 |
| [05 · Motion Programming](./exercises/05_Motion_Programming/) | 33–40 | 8 |
| [06 · Tools and Coordinate Systems](./exercises/06_Tools_and_Coordinate_Systems/) | 41–48 | 8 |
| [07 · Positions Arrays and Offsets](./exercises/07_Positions_Arrays_and_Offsets/) | 49–56 | 8 |
| [08 · IO and PLC Handshakes](./exercises/08_IO_and_PLC_Handshakes/) | 57–64 | 8 |
| [09 · Recipes and Data Management](./exercises/09_Recipes_and_Data_Management/) | 65–71 | 7 |
| [10 · Error Handling and Diagnostics](./exercises/10_Error_Handling_and_Diagnostics/) | 72–78 | 7 |
| [11 · Program Architecture](./exercises/11_Program_Architecture/) | 79–84 | 6 |
| [12 · Offline Testing](./exercises/12_Offline_Testing/) | 85–90 | 6 |
| [13 · Full Projects](./exercises/13_Full_Projects/) | 91–100 | 10 |

## 📁 Repository structure

```text
exercises/     # English task sheets and acceptance criteria
solutions/     # Independent working copies (no completed solutions)
resources/     # Fictional CSV fixtures, source samples and review checklists
Staubli_Robot_Programming_Workbook.pdf
README.md
```

Use the worksheets to document code, paper traces, boundary tests and assumptions. Keep original resources unchanged. A passing paper test is not a native-runtime test; record controller-dependent checks as NOT RUN.

## 📂 Exercise index

<details>
<summary>01 · Fundamentals (8 exercises)</summary>

- [01 — Controller and language](./exercises/01_Fundamentals/ex01.md)
- [02 — Source anatomy](./exercises/01_Fundamentals/ex02.md)
- [03 — First routine](./exercises/01_Fundamentals/ex03.md)
- [04 — Comments and naming](./exercises/01_Fundamentals/ex04.md)
- [05 — Numeric units](./exercises/01_Fundamentals/ex05.md)
- [06 — Program inventory](./exercises/01_Fundamentals/ex06.md)
- [07 — Offline review](./exercises/01_Fundamentals/ex07.md)
- [08 — Version and compatibility](./exercises/01_Fundamentals/ex08.md)

</details>

<details>
<summary>02 · Variables and Data Types (8 exercises)</summary>

- [09 — Part counter](./exercises/02_Variables_and_Data_Types/ex09.md)
- [10 — Boolean states](./exercises/02_Variables_and_Data_Types/ex10.md)
- [11 — Constants](./exercises/02_Variables_and_Data_Types/ex11.md)
- [12 — Real arithmetic](./exercises/02_Variables_and_Data_Types/ex12.md)
- [13 — Strings and messages](./exercises/02_Variables_and_Data_Types/ex13.md)
- [14 — Structured position](./exercises/02_Variables_and_Data_Types/ex14.md)
- [15 — Array or indexed storage](./exercises/02_Variables_and_Data_Types/ex15.md)
- [16 — Scope and lifetime](./exercises/02_Variables_and_Data_Types/ex16.md)

</details>

<details>
<summary>03 · Conditions and Loops (8 exercises)</summary>

- [17 — Positive cycle time](./exercises/03_Conditions_and_Loops/ex17.md)
- [18 — Tolerance check](./exercises/03_Conditions_and_Loops/ex18.md)
- [19 — Recipe selection](./exercises/03_Conditions_and_Loops/ex19.md)
- [20 — Combined conditions](./exercises/03_Conditions_and_Loops/ex20.md)
- [21 — Counted loop](./exercises/03_Conditions_and_Loops/ex21.md)
- [22 — Bounded search](./exercises/03_Conditions_and_Loops/ex22.md)
- [23 — Nested iteration](./exercises/03_Conditions_and_Loops/ex23.md)
- [24 — Retry budget](./exercises/03_Conditions_and_Loops/ex24.md)

</details>

<details>
<summary>04 · Routines and Functions (8 exercises)</summary>

- [25 — Reusable calculation](./exercises/04_Routines_and_Functions/ex25.md)
- [26 — Parameter passing](./exercises/04_Routines_and_Functions/ex26.md)
- [27 — Return status](./exercises/04_Routines_and_Functions/ex27.md)
- [28 — Local data](./exercises/04_Routines_and_Functions/ex28.md)
- [29 — Routine composition](./exercises/04_Routines_and_Functions/ex29.md)
- [30 — Read-only data](./exercises/04_Routines_and_Functions/ex30.md)
- [31 — Dispatch table](./exercises/04_Routines_and_Functions/ex31.md)
- [32 — Call graph](./exercises/04_Routines_and_Functions/ex32.md)

</details>

<details>
<summary>05 · Motion Programming (8 exercises)</summary>

- [33 — Joint motion concept](./exercises/05_Motion_Programming/ex33.md)
- [34 — Linear motion concept](./exercises/05_Motion_Programming/ex34.md)
- [35 — Circular motion concept](./exercises/05_Motion_Programming/ex35.md)
- [36 — Speed data](./exercises/05_Motion_Programming/ex36.md)
- [37 — Path continuity](./exercises/05_Motion_Programming/ex37.md)
- [38 — Position configuration](./exercises/05_Motion_Programming/ex38.md)
- [39 — Motion sequence audit](./exercises/05_Motion_Programming/ex39.md)
- [40 — Path length calculation](./exercises/05_Motion_Programming/ex40.md)

</details>

<details>
<summary>06 · Tools and Coordinate Systems (8 exercises)</summary>

- [41 — Tool concept](./exercises/06_Tools_and_Coordinate_Systems/ex41.md)
- [42 — Frame concept](./exercises/06_Tools_and_Coordinate_Systems/ex42.md)
- [43 — Translation](./exercises/06_Tools_and_Coordinate_Systems/ex43.md)
- [44 — Rotation](./exercises/06_Tools_and_Coordinate_Systems/ex44.md)
- [45 — Frame composition](./exercises/06_Tools_and_Coordinate_Systems/ex45.md)
- [46 — Tool/frame review](./exercises/06_Tools_and_Coordinate_Systems/ex46.md)
- [47 — Tool data integrity](./exercises/06_Tools_and_Coordinate_Systems/ex47.md)
- [48 — Frame verification plan](./exercises/06_Tools_and_Coordinate_Systems/ex48.md)

</details>

<details>
<summary>07 · Positions Arrays and Offsets (8 exercises)</summary>

- [49 — Position table](./exercises/07_Positions_Arrays_and_Offsets/ex49.md)
- [50 — Recipe-dependent points](./exercises/07_Positions_Arrays_and_Offsets/ex50.md)
- [51 — Fixed versus indexed points](./exercises/07_Positions_Arrays_and_Offsets/ex51.md)
- [52 — Translation offset](./exercises/07_Positions_Arrays_and_Offsets/ex52.md)
- [53 — Offset frame awareness](./exercises/07_Positions_Arrays_and_Offsets/ex53.md)
- [54 — Offset limits](./exercises/07_Positions_Arrays_and_Offsets/ex54.md)
- [55 — Array boundary](./exercises/07_Positions_Arrays_and_Offsets/ex55.md)
- [56 — Teaching data audit](./exercises/07_Positions_Arrays_and_Offsets/ex56.md)

</details>

<details>
<summary>08 · IO and PLC Handshakes (8 exercises)</summary>

- [57 — Signal catalogue](./exercises/08_IO_and_PLC_Handshakes/ex57.md)
- [58 — Boolean input snapshot](./exercises/08_IO_and_PLC_Handshakes/ex58.md)
- [59 — Status word](./exercises/08_IO_and_PLC_Handshakes/ex59.md)
- [60 — Handshake states](./exercises/08_IO_and_PLC_Handshakes/ex60.md)
- [61 — Rising edge](./exercises/08_IO_and_PLC_Handshakes/ex61.md)
- [62 — Timeout model](./exercises/08_IO_and_PLC_Handshakes/ex62.md)
- [63 — Invalid combinations](./exercises/08_IO_and_PLC_Handshakes/ex63.md)
- [64 — I/O interface review](./exercises/08_IO_and_PLC_Handshakes/ex64.md)

</details>

<details>
<summary>09 · Recipes and Data Management (7 exercises)</summary>

- [65 — Recipe data model](./exercises/09_Recipes_and_Data_Management/ex65.md)
- [66 — Recipe validation](./exercises/09_Recipes_and_Data_Management/ex66.md)
- [67 — Recipe revision](./exercises/09_Recipes_and_Data_Management/ex67.md)
- [68 — Recipe selection trace](./exercises/09_Recipes_and_Data_Management/ex68.md)
- [69 — CSV import plan](./exercises/09_Recipes_and_Data_Management/ex69.md)
- [70 — Default policy](./exercises/09_Recipes_and_Data_Management/ex70.md)
- [71 — Data consistency](./exercises/09_Recipes_and_Data_Management/ex71.md)

</details>

<details>
<summary>10 · Error Handling and Diagnostics (7 exercises)</summary>

- [72 — Diagnostic catalogue](./exercises/10_Error_Handling_and_Diagnostics/ex72.md)
- [73 — Error reporting](./exercises/10_Error_Handling_and_Diagnostics/ex73.md)
- [74 — Timeout reporting](./exercises/10_Error_Handling_and_Diagnostics/ex74.md)
- [75 — Fault history](./exercises/10_Error_Handling_and_Diagnostics/ex75.md)
- [76 — Diagnostic acknowledgement](./exercises/10_Error_Handling_and_Diagnostics/ex76.md)
- [77 — Platform diagnostics](./exercises/10_Error_Handling_and_Diagnostics/ex77.md)
- [78 — Recovery design review](./exercises/10_Error_Handling_and_Diagnostics/ex78.md)

</details>

<details>
<summary>11 · Program Architecture (6 exercises)</summary>

- [79 — Module layout](./exercises/11_Program_Architecture/ex79.md)
- [80 — Naming and interfaces](./exercises/11_Program_Architecture/ex80.md)
- [81 — Shared data ownership](./exercises/11_Program_Architecture/ex81.md)
- [82 — State machine design](./exercises/11_Program_Architecture/ex82.md)
- [83 — Concurrent tasks review](./exercises/11_Program_Architecture/ex83.md)
- [84 — Maintainability review](./exercises/11_Program_Architecture/ex84.md)

</details>

<details>
<summary>12 · Offline Testing (6 exercises)</summary>

- [85 — Table-driven tests](./exercises/12_Offline_Testing/ex85.md)
- [86 — Offset regression](./exercises/12_Offline_Testing/ex86.md)
- [87 — Handshake replay](./exercises/12_Offline_Testing/ex87.md)
- [88 — Static review](./exercises/12_Offline_Testing/ex88.md)
- [89 — Motion verification checklist](./exercises/12_Offline_Testing/ex89.md)
- [90 — Acceptance report](./exercises/12_Offline_Testing/ex90.md)

</details>

<details>
<summary>13 · Full Projects (10 exercises)</summary>

- [91 — Recipe management application](./exercises/13_Full_Projects/ex91.md)
- [92 — Point and offset audit tool](./exercises/13_Full_Projects/ex92.md)
- [93 — Virtual inspection station](./exercises/13_Full_Projects/ex93.md)
- [94 — Production reporting module](./exercises/13_Full_Projects/ex94.md)
- [95 — Alarm and diagnostic manager](./exercises/13_Full_Projects/ex95.md)
- [96 — Tool and frame review package](./exercises/13_Full_Projects/ex96.md)
- [97 — Offline handshake model](./exercises/13_Full_Projects/ex97.md)
- [98 — Tray and station data planner](./exercises/13_Full_Projects/ex98.md)
- [99 — Engineering workspace](./exercises/13_Full_Projects/ex99.md)
- [100 — Industrial robotics capstone](./exercises/13_Full_Projects/ex100.md)

</details>

## 🌐 Industrial Robotics Learning Series

- [KUKA Robotics Course](https://github.com/brunobraga66/kuka-robotics-course)
- [ABB Robotics Course](https://github.com/brunobraga66/abb-robotics-course)
- [FANUC Robotics Course](https://github.com/brunobraga66/fanuc-robotics-course)
- **Stäubli — You are here**

---

<div align="center">

**Learn. Design. Review. Validate.**

A personal learning project by [@brunobraga66](https://github.com/brunobraga66). Independent educational material; not affiliated with the manufacturers.

</div>
