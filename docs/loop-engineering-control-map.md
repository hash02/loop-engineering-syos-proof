# Loop Engineering Control Map

## General loop

```text
observe -> reason -> act -> record -> evaluate -> correct -> human boundary -> repeat
```

## Finance/risk loop

```text
source -> claim -> reasoning -> risk signal -> drift check -> human review -> record
```

## Why the loop matters

A model can answer. A system must decide:

- what evidence supports the answer;
- what state is remembered;
- what drift is detected;
- what correction is allowed;
- where a human can inspect or stop the process;
- what record remains.

This is the difference between a demo and a reviewable workflow.
