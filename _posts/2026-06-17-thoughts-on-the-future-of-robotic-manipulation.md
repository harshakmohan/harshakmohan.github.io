---
title: thoughts on the future of robot manipulation
---

i am going to make a prediction about where i see the landscape heading for robotic manipulation. if we want robots to do useful work and co-exist with humans in the real world, we need fundamental innovation at both the model architecture layer and sensor data input layer.

learned models will need to be predictive, instead of reactive. current systems learn a direct mapping from observations to actions, which makes prediction implicit to the model rather than explicit. i believe the next generation of models will be explicit predictive planners, where they can consider many future outcomes conditioned on candidate trajectories.

currently, monolithic end-to-end architectures are at the center of attention. the industry will move towards modular systems with structured inputs and structured outputs. monolithic models are hard to debug and hard to observe. this makes them an engineering nightmare for production use-cases. the future robot manipulation stack will look like a modular system with learnable components for processing sensor inputs, predicting and planning next steps, and generating actions.

models will also need efficient and high-density inputs. i believe we will soon enter the post-rgb-only era. rgb cameras are excellent at providing semantic information about the scene, but they are weak at providing physical state observations about the world. robot manipulation systems need sensory inputs that efficiently measure physical characteristics, such as depth, object velocity, and contact forces.

in line with this theme, vision seems insufficient for the last-centimeter of contact-rich manipulation. humans can complete precise manipulation tasks with tactile feedback after visually identifying the object and scene of interest. for many fine-grained contact tasks, haptic feedback becomes dramatically more important after contact begins. intelligent robots will need some type of tactile or haptic feedback to reliably complete fine-grained contact interactions.

i envision the winning systems to be predictive and modular with multimodal contact-aware inputs. what do you think?
