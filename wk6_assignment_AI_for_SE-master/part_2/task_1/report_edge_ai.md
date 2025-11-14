# Edge AI Report

### Objective
To create a lightweight image classification model and deploy it on an edge device (simulated in Colab).

### Tools
- TensorFlow
- TensorFlow Lite

### Key Steps
1. Train model on sample data (CIFAR-10 subset).  
2. Convert to `.tflite` format.  
3. Simulate inference on device.

### Metrics
- Accuracy: ~80%
- Model Size: Reduced to ~1.2MB after conversion.

### Benefits of Edge AI
- Real-time inference without network delay.
- Data stays local (privacy).
- Lower bandwidth cost.

### Real-World Application
A smart recycling bin that classifies waste into recyclable and non-recyclable materials instantly using onboard AI.
