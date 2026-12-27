# SE-script-GimbalCockpit

Space Engineers programmable block script (MDK2). A cockpit on a gimbal (rotor/hinge) subgrid steers the main ship: the main grid's gyros chase the cockpit's orientation, and the cockpit's WASD/Space/C input drives the main grid's thrusters, with optional script dampeners.

## Setup
- PB on the main grid. Main-grid controller (Remote Control best) named with `[Gimbal Ref]`.
- Seat on the gimbal subgrid named with `[Gimbal Cockpit]` (or put both in group `Gimbal Cockpit`).
- Optional LCD named with `[Gimbal LCD]`.
- Settings live in the PB Custom Data section `[GimbalCockpit]`.

## Commands
`toggle`, `on`, `off`, `gyro`, `thrust`, `frame`, `refresh`, `reload`, `reset`.

## Build
`dotnet build GimbalCockpit\GimbalCockpit.csproj -c Release` (MDK2).
