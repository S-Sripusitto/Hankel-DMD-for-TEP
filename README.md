## Background
This project is inspired by problems in PID control loop e.g. process & measurement noise, 
bad response to inverse response and dead time included process, and slowness of feedback loop which I learned in the process control class.

Therefore, I searched what I could use it to predict the dynamics in a small calculation resources which is "Koopman Operator Theory".

This led me to learn Dynamic Mode Decomposition (DMD) in various variants (DMDc, Hankel DMD, piDMD, eDMD). Also, I've learn about "ideal" Koopman operator
and how to approximate it with lifted space dictionary.

## Conclusion
I've tested the Hankel DMD model with data from TEP (around reactor section). Its graph indicate that this model is well dealing with non-linearity. 
However, the real world sensor transmitter always have noised signal which cause some problems with the model and its predictions. 
Hence, I suggested to use this model with Linear Kalman Filter (LKF) in the future to identify real states at that time by predicing and correcting with measurement.
