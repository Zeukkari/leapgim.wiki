```
Setup:
- Load config
  - Validate Actions
  - Validate Signs
  - Validate Recipes
- Set Actions
  - Action controller also takes care of triggering the action
  - Action controller omits unnecessary mouse/keyboard gestures
- Set Signs
  - Sign controller handles book keeping related to timed signs.
- Set Recipes
  - Recipe controller handles book keeping related to multistep gestures
  - Recipe controller handles book keeping related to triggering tear down actions
    - Calls action controller


Loop:
- Parse frame data
  - Set global timestamp
  Loop through signs and create a list of signs passing validation:

  For each sign
    - Validate sign
    - If sign validated
   	  - If no time constraint is present
   	    - Add sign to validated list
      - Else if start time is set
        - Check time constraint and if it passes add sign to validated list
      - Else
        - Set start time
    - Else (sign not validated)
      - If time constraint exists reset it

Loop through recipes and trigger actions and tear down actions as necessary:

  For each recipe
    - If recipe state is active and the triggering sign is not then call tear down and set state to inactive
    - If recipe state is inactive or pending and wanted sign is in validated sign list
      - Trigger action and set state to inactive
```