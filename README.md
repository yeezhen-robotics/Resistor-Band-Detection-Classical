# Resistor-Band-Detection-Classical
A resistor band detection model to be used to extract and decode the resistor band information from a sample image. The model is capable of processing data in bulk and obtain the respective resistance, tolerance and temperature coefficient of the resistor. Results of the masking may vary and have to be tuned individually to ensure a suitable mask is chosen for the cropping of the resistor.

![Resistor Band Results](https://github.com/user-attachments/assets/db176cc4-be39-4e17-8517-f9b85cf03f74)

## Potential Limitations
The band detection model is only to process one image at once, while morphological operations have been proven to be inconsistent for different resistor models. Although the algorithm shows some ability to differentiate large chunks in the background with the resistor, it has to be tuned to ensure that the final masking is precise. 

## Further Work
Instead of a single image, a newer model may opt for a live-feed system whereby multiple resistors can be read from the background at once in real-time. A neural network can be used to classify the resistor and its body seperately to obtain useful information.
