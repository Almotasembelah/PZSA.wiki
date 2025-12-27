# Violation Record Data Specification

This document describes the structure and semantics of a violation record.
The following visualization displays the data table representation of recorded violations.

![Violation Data Table](/assets/data.svg)

---

## Data Attributes

Each violation entry contains the following attributes:

### `ID : Integer`

Unique numeric identifier for the violation record.

* Ensures each entry can be referenced and indexed distinctly.

---

### `frame_path : String`

Filesystem path to the saved image frame where the violation was detected.

* Points to a frame containing the violation event.
* Used for visual review or export.

---

### `first_frame_index : Integer`

Index of the first frame in the sequence where the hand appears inside the ROI **without a scooper**.

* Marks the beginning of the violation window.
* Used when generating a video clip instead of storing only a single frame.

---

### `last_frame_index : Integer`

Index of the frame when the hand returns to the pizza (typically the same frame as `frame_path`).

* Marks the end of the violation window.
* Together with `first_frame_index`, defines the temporal span of the event.

**Use case:**
`first_frame_index` and `last_frame_index` enable reconstruction of a short violation video rather than saving only one frame.

---

### `timestamp : Datetime`

Datetime value representing when the violation was detected and recorded.

* Useful for logging.

---

### `boxes : JSON`

Serialized bounding box data for detected objects or ROIs involved in the violation.

Typical structure:

```
[
  [x1, y1, x2, y2],
  ...
]
```

* Enables visualization and reprocessing.

---

### `labels : JSON`

Associated class labels for each bounding box.

Example:

```
["hand", "pizza", "person"]
```

* Provides semantic meaning to the `boxes` field.
* Supports analytics and model evaluation.
