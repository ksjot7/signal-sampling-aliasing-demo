import numpy as np
import matplotlib.pyplot as plt

# Signal frequency
f = 0.2
t = np.arange(0, 50, 0.01)
y = np.sin(2*np.pi*f*t)

# Sampling intervals
t1 = np.arange(0, 50, 5)
t2 = np.arange(0, 50, 2.5)
t3 = np.arange(0, 50, 1)

# Plot
plt.figure(figsize=(7, 7))

plt.subplot(4, 1, 1)
plt.plot(t, y)
plt.title("Original Signal")

plt.subplot(4, 1, 2)
plt.stem(t1, np.sin(2*np.pi*f*t1))
plt.title("Interval = 5 (Aliasing)")

plt.subplot(4, 1, 3)
plt.stem(t2, np.sin(2*np.pi*f*t2))
plt.title("Interval = 2.5")

plt.subplot(4, 1, 4)
plt.stem(t3, np.sin(2*np.pi*f*t3))
plt.title("Interval = 1")
plt.xlabel("Time")

plt.tight_layout()
plt.show()

# Output
print("Signal Frequency =", f, "Hz")
print("Aliasing occurs at Sampling Interval = 5 Units")
print("No aliasing at Sampling Intervals = 2.5 and 1 Unit")
