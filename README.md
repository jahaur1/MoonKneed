# jahaur1/kneed

A proposed MoonBit port of Python’s [kneed](https://github.com/arvkevi/kneed).
Locate the knee or elbow of a sampled curve and recover the original sample
index, x coordinate and y value.

[中文申报书](PROPOSAL.md) · [接口设计](docs/DESIGN.md) · [验收计划](docs/VALIDATION.md) · [Example data](examples/cases.json)

> **API preview** · This proposal describes the intended package and calls.
> MoonKneed has no installable release or runnable example yet.

The compatibility target is the offline mode of
[`kneed v0.8.6`](https://github.com/arvkevi/kneed/tree/v0.8.6).
The port will use the [Kneedle method](https://doi.org/10.1109/ICDCSW.2011.20)
on the supplied samples without a Python runtime.

## Imports

After release, add the module dependency and import the package in `moon.pkg`.

```moonbit
import {
  "jahaur1/kneed" @kneed,
}
```

## Minimal example

How much does accuracy improve as the training set grows? In this example,
accuracy rises by 7 percentage points from 300 to 400 samples. The next
200 samples add only 1.5 points in total.

```moonbit
let x : Array[Double] = [100.0, 200.0, 300.0, 400.0, 500.0, 600.0]
let y : Array[Double] = [60.0, 75.0, 85.0, 92.0, 93.0, 93.5]
let result = @kneed.detect(
  x, y,
  curve=Concave,
  direction=Increasing,
  sensitivity=1.0,
)
```

The expected knee is at **400 samples**. The fields below use the original
units and a zero-based index.

```json
{ "index": 3, "x": 400.0, "y": 92.0 }
```

The candidates at 300 and 400 are close. Changing the fourth observation from
92.0 to 91.6 shifts the expected knee to 300. See the paired
[reference cases](examples/cases.json) and [derivation](docs/VALIDATION.md).

## Find the elbow of a K-means cost curve

Use a convex, decreasing curve for the within-cluster sum of squares.

```moonbit
let clusters : Array[Double] = [1.0, 2.0, 3.0, 4.0, 5.0, 6.0]
let cost : Array[Double] = [100.0, 45.0, 20.0, 10.0, 5.0, 2.0]
let elbow = @kneed.detect(
  clusters, cost,
  curve=Convex,
  direction=Decreasing,
  sensitivity=1.0,
)
```

![The cost drops sharply through k = 3. The difference curve peaks at 3 and first falls below its threshold at 5.](docs/elbow.svg)

The candidate at `k = 3` is confirmed at `k = 5`. The expected result points
back to the candidate, with `index = 2`, `x = 3` and `y = 20`. At
`sensitivity=3.0`, the same data yields no confirmed elbow.

## Detection scope

| Parameter | Planned behavior |
| --- | --- |
| `x`, `y` | Equal-length arrays of at least three finite samples. The x values must increase strictly and may be unevenly spaced. |
| `curve` | `Concave` or `Convex`, selected by the caller. |
| `direction` | `Increasing` or `Decreasing`, selected by the caller. |
| `sensitivity` | A positive finite value, default 1.0. A larger value requires a larger drop to confirm a given peak. |

The first release targets a single offline result. Online updates, polynomial
fitting, automatic curve classification, plotting and multiple knees are outside
the initial scope.

## Result semantics

- `Ok(Some(knee))` identifies a sample in the original arrays, even when the
  detector reverses the curve internally.
- `Ok(None)` means no knee was confirmed. A constant series is one such case.
- `Err(...)` identifies an input or numerical error, such as repeated x values.

The [15 reference cases](examples/cases.json) cover all four shape and
direction combinations, threshold equality, missing knees and invalid input.

## License

[BSD-3-Clause](LICENSE). The [upstream license](https://github.com/arvkevi/kneed/blob/v0.8.6/LICENSE)
is also BSD-3-Clause. The fixtures are illustrative data from the proposal
and its test plan. AI assisted with documentation and example design.
No upstream source code or data files are bundled.
