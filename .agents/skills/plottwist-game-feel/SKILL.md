---
name: plottwist-game-feel
description: Create or tune tactile interaction animations, sound effects, particles, ambient audio and action feedback.
---

# plottwist-game-feel

1. Identify action intent, contact marker, authoritative outcome and feedback meaning (success, invalid, progress, ready). Keep timing short and consistent with approved repeat controls; avoid animation locks.
2. Synchronize hoe, planting, watering, harvesting and later tool impacts with actual contact/outcome events. Track action instance so a skipped frame or interruption cannot duplicate feedback or gameplay effects.
3. Use small material-specific cue families, bounded simultaneous audio voices and distinct ambience/effects/music controls. Respect mute, pause and accessible visual equivalents; do not replay stale sounds after resume.
4. Use restrained particles and animations to communicate state; cap and pool short-lived effects when justified, clean up on cancellation/load and avoid hiding targets. Respect reduced motion.
5. Test slow and rapid actions, cancellation, overlap, muted state, pause/load and performance in the real scene; evaluate whether feedback feels responsive without overstimulation.
