```
Feedback:
  type: object
  columns:
    visual:
      type: object
        id:
          type: string (html element id)
        msg:
          type: string
    audio:
      type: string (path to audio file)

Action:
  columns:
    type:
      type: enum
      values: ['mouse', 'keyboard', 'profile', 'exec', 'compound']
    action:
      type: string
    actions:
      type: array (values are Action names)
    target:
      type: string
    feedback:
      type: Feedback
    button:
      type: string
    delay: 
      type: integer (milliseconds)
    direction:
      type: enum
      values: ['up', 'down', 'left', 'right']
    magnitude:
      type: float

Sign:
  columns:
    pinch:
      type: object
      columns:
        pincher:
          type: enum
          values: ['indexFinger', 'middleFinger', 'ringFinger', 'pinky', 'thumb']
        min:
          type: float
        max:
          type: float
    grab:
      type: object
      columns:
        min:
          type: float
        max:
          type: float
    extendedFingers:
      type: object
      columns:
        indexFinger:
          type: boolean
        middleFinger:
          type: boolean
        ringFinger:
          type: boolean
        pinky:
          type: boolean
        thumb:
          type: boolean
    minTime:
      type: integer
    feedback:
      type: Feedback

Recipe:
  columns:
    action:
      type: Action
    signs:
      type: array (values are Sign names)
    continuous:
      type: boolean
    chargeDelay:
      type: integer (milliseconds)
    tearDown:
      type: Action
    tearDownDelay
      type: integer (milliseconds)

```