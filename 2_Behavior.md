# Video Analysis System Behavior

This document outlines the behavior of a video analysis system designed to detect and log violations using a Kafka-based microservice architecture.

## System Flowchart

![Video Analysis Flowchart](assets/behavior.svg)

## Flow Overview

The system follows a structured pipeline from video upload to violation detection and result streaming. The key stages are:

1. **Start**  
   The process begins when the user initiates the system.

2. **Upload Video**  
   The user selects and uploads a video file for analysis.

3. **Define ROIs**  
   Regions of interest are defined.

4. **Start Processing**  
   The system begins processing the uploaded video.

5. **Read Frame**  
   Frames are read sequentially from the video stream.

6. **Kafka-Based Frame Dispatch**  
   - Once a frame is read, it is sent to Kafka.
   - The **Detector Service** consumes the frame, performs object detection, and sends the results back to Kafka.

7. **Violation Check**  
   - The **Violation Checker Service** consumes the detection results from Kafka.
   - It evaluates whether any violations occurred based on the defined ROIs and rules.

8. **Stream to UI**  
   - The results (including violation status) are sent via Kafka to the **Streaming Service**.
   - The Streaming Service uses a Flask API to deliver the processed frame and metadata to the user interface.

9. **Choose New Video**  
   After processing, the user may choose to upload a new video, looping back to step 2.

10. **End**  
    The process concludes when the user exits or stops the system.


> Stages 5 to 8 are running asynchronously