# Overview  
This page provides an overview of Jack Center's contribution to the AESD Final Project.

# Video Outline  
See: https://youtu.be/e9LFNIp1k20
There was a problem with the video export, making it difficult to see things happen live due to lag. I talk through what is happening and the video does eventually catch up.
 
The video demonstrates the following:  
- Hardware setup for two Pulse Width Modulation (PWM) devices  
- Device Tree Overlay (DTO) used to attach the custom driver to the PWM pins  
- System state at startup, which includes two disabled servo driver devices  
- Application for controlling the PWM duty cycle  

# Challenges  
The most difficult challenges in implementing this project were:  
- Creating and linking the DTO to the PWM pins. The DTO has a specific format that was difficult to learn and produced errors that were initially hard to track down. Online help for modifying the DTO was scarce, mostly because I didn't know where to start.  
- Setting up a second device in a modular way. This was partially related to the DTO challenges—once those were resolved, setting up the second device was much easier, as many of the difficult-to-trace errors disappeared. The current setup works well for two devices but is not scalable. However, for this type of hardware, there isn't a need to support an arbitrary number of devices.  

# Lessons Learned  
- Gaining familiarity with the Device Tree was beneficial for creating custom devices on Linux platforms. The Raspberry Pi offers a two-channel PWM overlay that allows users to interact with the pins through the filesystem, but being able to directly adapt the Device Tree means this driver can be ported to different hardware.  
- The workflow for hardware development can be tedious when using the naive approach of flashing the image and rebooting the device constantly. Spending some time ensuring the module under test could be easily loaded and unloaded, and only copying relevant files to the device, greatly sped up the development cycle. I'm sure my process could have been improved, as I was still using GitHub to send files to Buildroot and did not spend much time investigating how to load the DTO on a live system. Ultimately, this highlights the importance of setting up an efficient development cycle when working with hardware, to reduce frustration and accelerate progress.
