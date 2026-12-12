# Pace Planner - A GPX Pace Strategist

A highly granular, goal-oriented pace planning tool that breaks down any running route (GPX file) into intelligently defined segments, providing a precise pacing strategy tailored to your physiological preferences. Built entirely in **Vanilla JavaScript**, this app allows you to visualize and adjust every nuance of your planned race effort, from gentle rolling terrain to extreme climbs.

---

### Key Features

*   **Grade-Driven Segmentation:** Segments are no longer fixed chunks. The app dynamically creates segments where the grade *changes*, ensuring each segment is defined by a coherent terrain feature (e.g., one steady climb, one descent, one flat section).
*   **Minetti Energy Model:** Pacing is calculated based on the energy cost of running at various grades, which is then precisely normalized to meet your **Goal Time**.
*   **Fine-Grain vs. Segment Plan Toggle:** Instantly switch between the plan dictated by the *dynamic segment boundaries* or a hyper-detailed "Fine-Grain" pace profile (analogous to Riemann summation).
*   **Intuitive Calibration:** A complete suite of sliders allows you to tune the model's response to terrain, providing granular control over how much you slow on climbs and gain on descents.
*   **Intelligent Defaults & Presets:** The app automatically suggests a **Goal Time** based on the loaded course distance, and the **Race Distance** can be set to Auto-detect.
*   **Per-Section Resets:** Reset the Pacing Controls, Segmentation parameters, or Course/Goal settings independently, preserving your customizations.

---

### How It Works (The Algorithm)

The core of the app operates on a sound, first-order physiological model:

1.  **Terrain Profiling:** The GPX file is processed, with elevation data smoothed (default 150 ft) to filter out GPS noise and highlight true terrain features.
2.  **Grade Calculation:** The smoothed elevation profile is converted into a continuous percentage grade for each fine block (approx. 40–70m).
3.  **Segmentation (Dynamic Programming):** The app uses dynamic programming to find the optimal breakpoints that minimize the squared grade error across the entire course, penalized by the **Grade Tolerance**. This results in the most logical and cohesive set of segments.
4.  **Pace Calculation:** Each segment's pace is determined by averaging the pace factors of its constituent blocks, adjusted by the Minetti curve:
    $$\text{Pace Factor} = 1 + (\text{Minetti Excess}) \times \text{Sensitivity} \times \text{Effort Factor}$$
5.  **Normalization:** All calculated segment paces are then rescaled proportionally so that the sum of the segment times perfectly equals your input Goal Time.

---

### Control Panel: Tuning Your Strategy

You can adjust these sliders to match your personal running style and the known characteristics of the course.

#### Segmentation Controls
| Control | Range | Default | Explanation & Capping |
| :--- | :--- | :--- | :--- |
| **Grade Tolerance** | $0.25\% \text{ to } 6\%$ | **$2\%$** | **(The primary slicer)** Sets the penalty for creating a new segment. The app calculates breakpoints where the average grade between adjacent blocks differs by more than $\text{Tolerance} \times \sqrt{0.25 / L}$ (where $L$ is segment length). *Default of 2% is a good balance for synthetic courses.* |
| **Minimum Segment Length** | $0.05 \text{ mi to } 1 \text{ mi}$ | **$0.2 \text{ mi}$** | The hard minimum length for any segment. Prevents micro-blips from creating too many trivial segments. |
| **Elevation Smoothing** | $50 \text{ ft to } 600 \text{ ft}$ | **$150 \text{ ft}$** | Filters the elevation profile. Lower values retain noisy GPS data (best for *recorded tracks*); higher values smooth out rolling terrain (best for *clean/DEM-corrected GPX*). |

#### 🏃 Pacing Controls
| Control | Range | Default | Explanation & Capping |
| :--- | :--- | :--- | :--- |
| **Uphill Sensitivity** | $0\% \text{ to } 200\%$ | **$60\%$** | **(Climb Penalty)** Multiplier on the Minetti climb cost. $100\%$ is the raw model prediction. $0\%$ means climbs cost no extra time. $200\%$ exaggerates the climb penalty (suitable for technical/trail running). |
| **Downhill Sensitivity** | $0\% \text{ to } 100\%$ | **$30\%$** | **(Descent Benefit)** Multiplier on the Minetti descent benefit. $0\%$ ignores descents entirely. $100\%$ is the raw model prediction. This setting now includes a steep-descent taper. |
| **Split Strategy** | $-200 \text{ to } +200$ | **$0$ (Even)** | Controls the pace differential between the start and end. Positive values ($\text{e.g., }+100$) mean the second half is slower (fade). Negative values ($\text{e.g., }-100$) mean the second half is faster (negative split). |
| **Conservative Start** | $0 \text{ to } 100\%$ | **$0$** | Controls the initial effort. At full scale, the first **$20\%$ of the race** is paced slower, fading linearly to zero at the 20% mark. |

#### 🏁 Course & Goal Controls
| Control | Type | Default | Explanation |
| :--- | :--- | :--- | :--- |
| **Goal Time** | Input Field | *Preset based on distance* | Manually set your target finish time. The plan is always normalized to this. |
| **Race Distance** | Dropdown | *Auto* | Scales the visualization to standard race distances. Options include: `Auto` (detects GPX distance), `5K`, `10K`, `Half Marathon`, `Marathon`, `4 mi`, etc. |

---

### Data Outputs & Visualization

The results are displayed across three synchronized views:

#### Elevation & Pacing Profile (Chart)
A line graph visualizing the elevation profile over distance.
*   **Pace Line:** Higher is **Faster** (pace displayed in $\text{min/mile}$).
*   **Hover Tooltip:** When hovering over the chart, a compact, semi-transparent tooltip appears showing: **Segment Number / Total Segments $\cdot$ Distance (mi) $\cdot$ Suggested Pace $\cdot$ Grade ($\pm$%)**. This highlights the corresponding row in both tables below.

#### Segment Strategy Table (Collapsible)
A dynamic list detailing each segment:
*   **Segment Count:** Automatically determined by the tolerance logic.
*   **Net Grade:** The average grade ($\pm \%$) for that segment.
*   **Gain / Loss:** Vertical elevation change in feet ($\text{ft}$).
*   **Pace / Split:** The suggested pace ($\text{min/mi}$) and the split percentage from the segment's average pace relative to the segment's flat-pace baseline.
*   **Time:** Segment duration.
*   **Hover Interaction:** Highlights the matching row in the *Mile-by-Mile Table* and the corresponding point on the *Profile Chart*.
*   **Collapsibility:** The table header can be clicked to expand/collapse the list, keeping the segment count visible at all times.

#### Mile-by-Mile Table (Toggleable)
This table breaks down the plan down to the 1-mile increment:
*   **Toggle Modes:** Switch between **Segment Plan** (default) and **Fine-Grain** (high-resolution blocks).
*   **Plan vs. Fine:** Shows the pace difference between the segment-averaged pace and the true underlying block pace.
*   **Metrics:** Includes Net Grade, Gain/Loss, Segments covered by this mile, Suggested Pace, Split, and Elapsed Time.
*   **Hover Interaction:** Hovering a row shades the corresponding mile span on the Profile Chart and highlights the overlapping segment(s) in the Segment Strategy Table.

---

### Usage & Experience

1.  **Upload GPX:** Upload your `.gpx` file. The application immediately reads the distance and sets the default Goal Time preset.
2.  **Tune:** Adjust the sliders to reflect your personal running style.
3.  **Analyze:** Observe how the Segments, Miles, and Chart interact and update in real-time.
4.  **Reset:** Use the specialized "Reset All" buttons to quickly return any section to its default state.

***

**Built in Vanilla JavaScript**
