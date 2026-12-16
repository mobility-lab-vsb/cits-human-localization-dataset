# cits-human-localization-dataset
Dataset support article Advanced Methods for Determining the Human Location and Sharing over C-ITS Infrastructure for Emergency Braking

## License

The dataset in this repository is licensed under the
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
See [LICENSE](LICENSE) for the full license text.

When reusing the dataset, credit its creators, link to the license,
and indicate whether you made any changes.

# Pedestrian Trajectories at a Crosswalk: Real and Simulated Dataset

Dataset accompanying the paper **Advanced Methods for Determining the Human
Location and Sharing over C-ITS Infrastructure for Emergency Braking**
([TODO: authors, journal, DOI]).

It contains annotated pedestrian trajectories at one crosswalk, from a real
camera recording and from a simulation of the same scene. Every detection has
a track ID, an image bounding box and a WGS84 position on the ground plane.

```
data/
  real/real_detections.jsonl                 real recording, one camera frame per line
  simulated/simulated_detections.jsonl       simulation, one frame per line
```

## Overview

|  | Real | Simulated |
|---|---|---|
| Records | 64,381 frames (13,438 without a detection) | 16,174 frames |
| Detections | 167,317 | 16,174 |
| Track IDs | 2,935 | 57 (one simulation run each) |
| Time span | 107.3 min | 57 runs of 15.7–41.7 s (median 28.5 s) |
| Sampling | 10 Hz | ~10.6 Hz, irregular (median step 0.094 s) |

Both files are in [JSON Lines](https://jsonlines.org/) format: one JSON object per line.

## Real data

`data/real/real_detections.jsonl`: one line per camera frame, in time order.

```json
{"frame_id": 11, "timestamp": 0.4, "detections": [
  {"id": 2.0, "bbox": [468.80, 309.64, 495.17, 376.05], "gps_wgs84": [49.834413105, 18.162992882]}
]}
```

| Field | Type | Description |
|---|---|---|
| `frame_id` | int | index of the video frame |
| `timestamp` | float | time since the start of the recording [s] |
| `detections` | list | pedestrians in the frame; may be empty |
| `detections[].id` | number | track ID, stored as a float (`2.0`); a pedestrian keeps the same ID over time |
| `detections[].bbox` | [x1, y1, x2, y2] | bounding box in image pixels (top-left and bottom-right corner) |
| `detections[].gps_wgs84` | [lat, lon] | position of the pedestrian [degrees, WGS84] |

## Simulated data

`data/simulated/simulated_detections.jsonl`: one line per frame. Each simulation run contains a
single pedestrian, so every frame has exactly one detection and the track ID identifies the run.
Lines are ordered by run and time; the time starts again from zero in every run.

```json
{"id": 1, "timestamp": 0.685, "bbox": [1790.56, 555.56, 1888.02, 743.92],
 "gps_wgs84": [49.834375586, 18.162451325], "speed": 1.572, "heading": 20.09}
```

| Field | Type | Description |
|---|---|---|
| `id` | int | track ID; one per simulation run |
| `timestamp` | float | time since the start of the run [s] |
| `bbox` | [x1, y1, x2, y2] | bounding box in image pixels |
| `gps_wgs84` | [lat, lon] | position of the pedestrian [degrees, WGS84] |
| `speed` | float | speed of the pedestrian reported by the simulator [m/s] |
| `heading` | float | heading reported by the simulator [degrees] |

## Scene

| Point | Latitude | Longitude |
|---|---|---|
| Camera | 49.834518320 | 18.162309156 |
| Crosswalk corner LT | 49.834457393 | 18.162523560 |
| Crosswalk corner RT | 49.834415492 | 18.162496792 |
| Crosswalk corner RB | 49.834428726 | 18.162446402 |
| Crosswalk corner LB | 49.834470336 | 18.162471619 |

## Reading the data

```python
import json
from collections import defaultdict

tracks = defaultdict(list)  # track id -> [(t, lat, lon), ...]

with open("data/real/real_detections.jsonl") as f:
    for line in f:
        frame = json.loads(line)
        for det in frame["detections"]:
            tracks[int(det["id"])].append((frame["timestamp"], *det["gps_wgs84"]))

with open("data/simulated/simulated_detections.jsonl") as f:
    sim_tracks = defaultdict(list)
    for line in f:
        det = json.loads(line)
        sim_tracks[det["id"]].append((det["timestamp"], *det["gps_wgs84"]))
```

## Citation

[TODO: BibTeX of the paper]

## License

[TODO: license of the data]
