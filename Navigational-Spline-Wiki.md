This simple plugin enables you to setup more visual hints for players, providing players more visual guidance.

# Template with detailed explanation

```
{
  "MainLevelLayout": "TEST_LAYOUT", 
  "Definitions": [
    { // a spline group
      "WorldEventObjectFilter": "TEST_SPLINE", // group name
      "RevealSpeedMulti": 1.0, // change reveal speed
      "Splines": [
        { // all splines in this group

          "From": { // starting position of spline, should be a point on navmesh
            "x": -18.2689,
            "y": -2.7,
            "z": 46.6
          },
          "To": { // end position of spline, should be a point on navmesh
            "x": 16.7906,
            "y": 4,
            "z": 90
          }
        },

        {
          "From": {
            "x": -18.2689,
            "y": -2.7,
            "z": 46.6
          },
          "To": {
            "x": -18,
            "y": -0.9,
            "z": 83.8
          }
        }
      ]
    },

    { // second spline group

    } 
  ]
}

```

# Warden Event for activating / deactivating splines
```
{
  "Type": 610,
  "WorldEventObjectFilter": "TEST_SPLINE",  // name of spline group
  "Count": 0 // 0 - activate; 1 - not used; 2 - deactivate
}
```