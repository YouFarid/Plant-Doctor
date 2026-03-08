Plant Doctor:

An AI-powered system that detects plant diseases and automatically controls irrigation.


What It Does?

Plant Doctor uses computer vision + machine learning to detect plant diseases from leaf images and combines that with an automatic irrigation system to improve crop health.

It helps farmers:

Detect plant diseases early
Monitor soil moisture & temperature
Automatically control water pumps
Reduce water waste
Increase crop efficiency

How it uses AI in Disease Detection?

Built using Python + TensorFlow + Keras
Used MobileNet (CNN, transfer learning)
Trained on 4,800 images
Validated on 3,200 images
Supports 38 plant disease classes
Final accuracy: ~94%
Average prediction time: ~1.8 seconds
The model analyzes leaf images and predicts whether the plant is healthy or infected.

Automatic Irrigation System Component:

Built using Arduino UNO (ATmega328P).
Sensors used:
Soil moisture sensor
LM35 temperature sensor

How it works:

The arduino reads soil moisture & temperature
If soil is too dry ->> relay activates water pump
If soil is optimal ->> pump stays off
LCD screen displays live data
The system reduces unnecessary watering and saves resources.

Tech Used:

Python
TensorFlow
Keras
NumPy
Pandas
Jupyter Notebook
Arduino UNO
Soil Moisture Sensor
LM35 Temperature Sensor
Relay Module
Water Pump
LCD Display
Python
C++ (Arduino)

Plant Doctor was built to be:

Affordable
Accurate
Easy to deploy
Practical for real farms

Results:

~94% disease classification accuracy
Fast processing time
Reliable automatic irrigation in tests
Lower hardware cost compared to commercial systems

Built as a machine learning + embedded systems project focused on smart agriculture and real-world impact.

Due to a loss of my hardrive in early 2023 and lack of hindsight to use github for archiving at the time the source code is lost but the portfolio, and poster for the project presentation and evaluation by local university professors in Egypt are included.
