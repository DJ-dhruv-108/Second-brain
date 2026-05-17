# SIMA (Scalable, Instructable, Multiworld Agent)

SIMA is a DeepMind research project focused on creating a general embodied AI agent capable of following arbitrary language instructions in any 3D environment using standard keyboard-and-mouse interfaces.

## Core Philosophy
- **Language Grounding**: Connecting the abstractions of language to grounded perception (pixels) and action (keyboard/mouse).
- **Environment Generality**: Instead of training on a single specialized environment, SIMA is trained on a vast portfolio of commercial video games (e.g., No Man's Sky, Teardown, Valheim) and custom research labs (e.g., Construction Lab, Playhouse).
- **Unified Interface**: By strictly using human-like inputs (screen pixels) and outputs (keyboard/mouse), the agent avoids requiring custom APIs for every game.

## Technical Implementation
- **Behavioral Cloning**: SIMA relies heavily on learning from massive datasets of human gameplay annotated with language instructions.
- **Pretrained Encoders**: It uses models like SPARC (image-text alignment) and Phenaki (video prediction) alongside from-scratch transformers.
- **Classifier-Free Guidance (CFG)**: During inference, CFG is used to heavily steer the policy towards language-conditioned behavior rather than generic environmental affordances.

## Evaluation Challenges
Evaluating a general agent across disparate commercial video games is incredibly difficult. SIMA uses a combination of:
1. Ground-truth evaluation (in controlled research environments).
2. Optical Character Recognition (OCR) to detect success messages in commercial games.
3. Extensive Human Evaluation of recorded agent trajectories.

## Sources
- [Scaling Instructable Agents Across Many Simulated Worlds](../raw/Scaling%20Instructable%20Agents%20Across%20Many%20Simulated%20Worlds.md)
