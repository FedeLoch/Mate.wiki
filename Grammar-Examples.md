# Mate Grammar Examples

### Person

```mate
  Person -> { age: Age }.
  Age -> { value: SmallInteger }
```

### Player

```mate
  Player -> {
    name: String,
    characterClass: Warrior | Rogue | Mage,
    level: { type: SmallInteger, between: 0 and: 99 },
    missingExperienceForNextLevel: { type: SmallInteger, greaterThan: 0 }
  }.
```

### Bloc Element

```mate
  BlElement -> {
	children: BlChildrenArray,
	visuals: BlCustomVisuals,
	constraints: BlLayoutCommonConstraints
  }.

  BlChildrenArray -> { 
	array: { type: [ BlElement ], sizeBetween: 0 and: 10 }
  }.

  BlCustomVisuals -> { 
	background: (BlPaintBackground | BlTransparentBackground),
	geometry: (BlRectangleGeometry | BlEllipseGeometry | BlTriangleGeometry),
	clipChildren: Boolean,
  }.

  BlLayoutCommonConstraints -> {
	position: Point,
	vertical: BlLayoutCommonConstraintsAxis,
	horizontal: BlLayoutCommonConstraintsAxis
  }.

  BlLayoutCommonConstraintsAxis -> {
	resizer: BlLayoutExactResizer
  }.

  BlLayoutExactResizer -> {
	size: SmallInteger
  }.

  BlPaintBackground -> {
	paint: Color
  }.

  BlTriangleGeometry -> {
	orientation: { oneOf: { #top . #right . #left . #bottom } }
  }
```