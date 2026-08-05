# Order Intake Bot Proof

## Workflow

Attached:
workflow.json

---

## Source Payload

EditFields_Input.json

## Tranform Destination Record

EditFields_Output.json

## Mapping
- first_name -> Name 
    *hidden so I needed to duplicate*
- first_name -> Username
- text -> Message
- id -> Chat ID
- date -> Timestamp 
    *careful to use string instead of number to fix type error*
