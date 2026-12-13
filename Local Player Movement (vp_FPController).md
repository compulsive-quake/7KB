# Local Player Movement (vp_FPController)

How the local player's walking/jumping is simulated, and how to replace it
(verified against the 2026-12 build while writing the QuakeMove mod).

- Only the **local** player runs `vp_FPController` (UFPS); `EntityPlayerLocal.m_vp_FPController`,
  `vp_FPController.localPlayer` points back. Movement is client-authoritative.
- `FixedUpdate` order: `UpdateMotor → UpdateJump → UpdateForces → UpdateSliding →
  UpdateOutOfControl → FixedMove → UpdateCollisions → UpdatePlatformMove`. It returns early
  while `Player.Driving.Active`.
- `FixedMove`: `m_MoveDirection = m_ExternalForce + m_MotorThrottle`, x/z × `SpeedModifier`,
  `y += m_FallSpeed`, then `CharacterController.Move(m_MoveDirection * Delta)` where
  `vp_Component.Delta = Time.deltaTime * 60`. **So velocity in m/s = throttle × 60.**
  When grounded and `m_MotorThrottle.y <= 0.001` it adds a downward "anti-bump" (ground snap).
- `m_Grounded` is a SphereCast (mask `1084850184`) after the move; `LastMoveCollisionFlags`
  holds the CC's flags — read it in a `FixedMove` postfix, because `SmoothMove` (render frames)
  also calls `Move` and overwrites it.
- `MotorFreeFly == true` means swimming (`SwimModeTick`). Ladders: `EntityPlayerLocal.isLadderAttached`.
- Jump input: `EntityPlayerLocal.movementInput.jump` = jump key held (set by `PlayerMoveController`).
  Vanilla only fires `Player.Jump.TryStart()` on a fresh press (`wasJumping`), and charges
  stamina/plays `GetSoundJump()` there.
- `SpeedModifier` is rewritten every frame from run/crouch/encumbrance/Mobility; divide it out of
  x/z throttle if you want your own speeds.

Full replacement recipe (QuakeMove mod): prefix `UpdateMotor` (write your velocity/60 into
`m_MotorThrottle`, return false), skip `UpdateJump`, postfix `UpdateForces` to zero `m_FallSpeed`,
and clip your velocity in a `FixedMove` postfix from `LastMoveCollisionFlags` (Sides → use the
actual displacement, Above → kill upward speed). Collision, steps, fall damage stay vanilla.

Related: [[Moving Platforms & Riding Entities]], [[Harmony Patching]].
