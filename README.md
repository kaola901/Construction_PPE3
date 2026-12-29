# Construction_PPE3

Construction_PPE3 is a public three-class personal protective equipment (PPE) detection dataset for construction-site scenes. It is released as the public dataset used with Site_PPE3.

## Classes

| ID | Name |
|----|------|
| 0 | person |
| 1 | hard_hat |
| 2 | safety_vest |

## Splits

| Split | Images | Person boxes | Hard-hat boxes | Safety-vest boxes | Total boxes |
|-------|--------|--------------|----------------|-------------------|-------------|
| Train | 3256 | 1770 | 7153 | 1269 | 10192 |
| Val | 781 | 239 | 1972 | 171 | 2382 |
| Test | 466 | 236 | 1082 | 178 | 1496 |
| Total | 4503 | 2245 | 10207 | 1618 | 14070 |

## Directory layout

```text
Construction_PPE3/
  data.yaml
  images/train
  images/val
  images/test
  labels/train
  labels/val
  labels/test
```

Each label file is a YOLO txt file with the same stem as the corresponding image. Each line is:

```text
class_id x_center y_center width height
```

All coordinates are normalised to `[0, 1]`.

## data.yaml

```yaml
path: .
train: images/train
val: images/val
test: images/test
nc: 3
names:
  0: person
  1: hard_hat
  2: safety_vest
```

## Download

Download `Construction_PPE3.zip` from the Releases page:

https://github.com/kaola901/Construction_PPE3/releases
