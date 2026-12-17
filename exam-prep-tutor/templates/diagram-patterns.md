# Reusable exam diagram patterns

Use these as starting points. Replace labels with the actual mechanism, and validate the resulting diagram. Mermaid rendering is host-dependent; if unavailable, use the underlying sequence as a hand-drawing guide.

## Algorithm pipeline

```mermaid
flowchart TD
    A[Input] --> B[Preprocessing]
    B --> C[Main algorithm]
    C --> D[Postprocessing]
    D --> E[Output]
```

## Decision cascade

```mermaid
flowchart TD
    A[Candidate] --> B{Stage 1 passes?}
    B -- No --> R[Reject]
    B -- Yes --> C{Stage 2 passes?}
    C -- No --> R
    C -- Yes --> D[Accept]
```

## Network protocol sequence

```mermaid
sequenceDiagram
    participant A as Sender
    participant B as Receiver
    A->>B: Request or data
    B-->>A: Response or ACK
```

Adapt arrows, message names, sequence numbers and timing to the actual protocol. Do not use ACK arrows for protocols that lack such a message.

## Layer stack

```text
Application  | data
Transport    | transport unit
Network      | packet
Data link    | frame
Physical     | bits/signals
```

Show encapsulation down the sender stack and decapsulation up the receiver stack. Use the course's actual data-unit terminology (e.g. TCP segment, UDP datagram).

## Geometry derivation

```text
                              P(X,Y,Z)
                             /|
                            / |
          p(x,y)           /  | X
                 •        /   |
                /|       /    |
               / | x    /     |
Optical O ----+---------------+----> Z
             plane           depth
        <---f--->
        <-------- Z ---------->
```

For a clean final drawing, put O, p and P on the same ray, draw perpendicular heights at the virtual plane and object depth, then mark the two similar triangles. The text sketch is schematic; actual diagram geometry should be consistent with the equations.
