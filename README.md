# A/B Landmark Test Results

## Run Summary

| Item | Value |
| --- | --- |
| Evaluation run | `runs/ab_crosshair_test_20260407_resnet18unet_none_beta10` |
| Dataset used | Corrected crosshair-end labels |
| Test split size | 2 images / 2 patients |
| Model | `resnet18_unet` |
| Input size | `256 x 192` |
| Heatmap size | `64 x 48` |
| Inference setting | `softargmax_beta=10`, no flip TTA |
| Test mean error | `38.69 px` |
| Test A-point error | `35.03 px` |
| Test B-point error | `42.34 px` |
| `% within 20 px` | `25.0%` |
| Deployment verdict | Keep previous deployed model |

## Model Comparison

| Model / Run | Label Set | Test Images | Mean Error (px) | A Error (px) | B Error (px) | Verdict |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `runs/ab_landmarks_test_20260407_resnet18unet_fliptta` | Previous labels | 3 | 25.66 | 24.91 | 26.42 | Current deployed baseline |
| `runs/ab_crosshair_test_20260407_resnet18unet_none_beta10` | Corrected crosshair-end labels | 2 | 38.69 | 35.03 | 42.34 | Worse on held-out test |

## Per-Image Test Table

| Patient | Clip | Ground Truth A `(x, y)` | Predicted A `(x, y)` | A Error (px) | Ground Truth B `(x, y)` | Predicted B `(x, y)` | B Error (px) | Mean Error (px) | Overlay | Marked Source |
| --- | --- | --- | --- | ---: | --- | --- | ---: | ---: | --- | --- |
| `pt_0013` | `0000951` | `(315, 267)` | `(314.63, 243.14)` | 23.87 | `(300, 227)` | `(317.25, 236.54)` | 19.71 | 21.79 | `audit/pt_0013/study_0001_0000951.png` | `original_marked/pt_0013_study_0001_0000951.jpg` |
| `pt_0014` | `0000981` | `(314, 199)` | `(313.62, 245.20)` | 46.20 | `(295, 179)` | `(321.61, 238.26)` | 64.96 | 55.58 | `audit/pt_0014/study_0001_0000981.png` | `original_marked/pt_0014_study_0001_0000981.jpg` |

## Notes

- Overlay legend: `GT A = red`, `GT B = green`, `Pred A = yellow`, `Pred B = blue`.
- Combined visual summary: `test_overlay_contact_sheet.png`.
- Full metric JSON: `eval_summary.json`.
- Prediction CSV: `predictions.csv`.
