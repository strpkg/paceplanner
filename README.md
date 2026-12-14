# Pace Planner, a GPX Pace Strategist

A fully client-side web app that takes a GPX file and generates a running pace plan. It breaks the route into segments based on grade changes and adjusts pace for elevation gain and loss. The plan is normalized to your goal time.

## Usage

1. Upload a GPX file
2. Adjust sliders to match your pacing and running style
3. Review the segment plan and mile breakdown
4. Use reset buttons to restore defaults per section

## Features

- Automatic segment creation based on terrain grade
- View plan segment-by-segment or mile-by-mile
- Auto-adjust uploaded course to common race distances (5K, 4M, 10K, Half, Full)
- Retains your uploaded elevation data, does not overwrite it like Garmin PacePro (bridges now count!)
- Adjustable sliders for sensitivity, splits, and conservative start
- Race distance dropdown with Auto-detect

## Controls

### Segmentation
| Control | Range | Default | What it does |
|---------|-------|---------|--------------|
| Grade Tolerance | 0.25% to 6% | 2% | How much grade change before creating a new segment |
| Minimum Segment Length | 0.05 to 1 mi | 0.2 mi | Shortest possible segment |
| Elevation Smoothing | 50 to 600 ft | 150 ft | Filters GPS noise in elevation data |

### Pacing
| Control | Range | Default | What it does |
|---------|-------|---------|--------------|
| Uphill Sensitivity | 0% to 200% | 60% | How much slower you go on climbs |
| Downhill Sensitivity | 0% to 100% | 30% | How much faster you go on descents |
| Split Strategy | -200 to +200 | 0 | Pace difference between first and second half |
| Conservative Start | 0 to 100% | 0 | Slower start, faster finish |

### Course
| Control | Type | Default | What it does |
|---------|------|---------|--------------|
| Goal Time | Input | Auto-preset | Your target finish time |
| Race Distance | Dropdown | Auto | Scales the chart to standard race lengths |

## Output

The app shows three synchronized views:

1. **Chart** - Elevation profile with pace line (higher = faster)
2. **Segment Table** - List of segments with grade, gain/loss, pace, and split
3. **Mile-by-Mile Table** - Breakdown by mile with a toggle for Fine-Grain mode

Hovering the chart highlights the matching row in the tables. Hovering a table row highlights the corresponding section on the chart.

## Defaults

- Uphill Sensitivity: 60%
- Downhill Sensitivity: 30%
- Grade Tolerance: 2%
- Smoothing: 150 ft
- Split Strategy: 0 (even)
- Conservative Start: 0 (none)
- Minimum Segment Length: 0.2 mi
- Goal Time: Auto-preset based on distance

## Notes

- Segments are created dynamically, not fixed
- The plan always sums to your goal time exactly
- Elevation data is smoothed to reduce GPS noise
- Goal time presets: 5K (30 min), 10K (55 min), Half (2:00), Marathon (3:30), etc.
- Settings save to your browser automatically
- Reset buttons restore section-specific defaults

---

Built with Vanilla JavaScript.
