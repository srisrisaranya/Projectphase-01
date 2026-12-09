# Computer Vision-Based Potential Theft Detection in CCTV Surveillance

## Project Overview

This project presents a computer vision-based system that analyses CCTV footage to identify potentially suspicious activities and generate alerts for human verification.

The system uses object detection, human pose estimation, object tracking, and rule-based incident analysis to monitor activities in video sequences. When suspicious activity is identified, the system can generate an alert with an annotated image and send a notification through Telegram.

This project is designed as an early-warning support system. It does not independently confirm that a theft or crime has occurred.

## Objectives

- Analyse CCTV video sequences using computer vision.
- Detect people and relevant objects in video frames.
- Track detected objects across frames.
- Analyse human movement, proximity, and interactions.
- Identify potentially suspicious incidents using rule-based analysis.
- Generate incident alerts with annotated snapshots.
- Send alert notifications through Telegram.

## Technologies Used

- Python
- YOLO11m – Object Detection
- YOLO11m-Pose – Human Pose Estimation
- ByteTrack – Object Tracking
- OpenCV – Video and Image Processing
- Telegram Bot API – Alert Notifications
- Pandas – Data Processing and Evaluation
- Joblib – Model Storage

## System Workflow

1. Input CCTV video sequences.
2. Process video frames.
3. Detect people and objects using YOLO11m.
4. Estimate human body keypoints using YOLO11m-Pose.
5. Track detected objects using ByteTrack.
6. Analyse object interactions, movement, and proximity.
7. Apply rule-based incident analysis and risk scoring.
8. Generate alerts and annotated snapshots.
9. Send notifications through Telegram when configured.

## Project Structure

```text
final_bundle/
│
├── alerts/
│   ├── alerts_log.csv
│   └── Incident alert images
│
├── incident_alert_prototype.py
├── type_model.joblib
├── type_features.csv
├── ground_truth.csv
├── incident_results.csv
├── incident_results_sweep.csv
├── evaluation_by_incident.csv
├── eval_proposed.csv
├── eval_strict.csv
├── log_eval_proposed.txt
├── log_eval_strict.txt
├── log_final_run.txt
├── log_sweep_cv.txt
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation

Install Python and the required dependencies.

```bash
pip install -r requirements.txt
```

## Execution

The prototype was developed and evaluated using a Kaggle Notebook environment.

Open the Python source file or notebook environment, configure the required video dataset paths and settings, and execute the project.

For Telegram notifications, configure your own Telegram bot credentials securely. Do not upload bot tokens or private credentials to GitHub.

## Dataset and Evaluation

The system was evaluated using incident video sequences from the CCTV-Crime-BD dataset.

The evaluation included strict and high-recall configurations. The high-recall configuration detected 21 out of 31 unique sequences in one prototype evaluation run.

This result represents sequence-level detection, not verified theft-detection accuracy. The system requires further testing with normal CCTV footage and additional theft-specific samples.

## Limitations

- The system may generate false alerts.
- Some suspicious activities may not be detected.
- Performance depends on video quality, camera angle, lighting, and object visibility.
- The current prototype does not independently confirm criminal activity.
- All generated alerts require human verification.

## Future Enhancements

- Improve theft-specific detection performance.
- Reduce false alerts using additional normal CCTV footage.
- Improve real-time processing.
- Develop a user-friendly monitoring dashboard.
- Expand testing across different CCTV environments.

## Conclusion

The project demonstrates how computer vision and object tracking can support early identification of potentially suspicious activities in CCTV surveillance. By combining object detection, pose estimation, tracking, and alert notifications, the system provides an additional monitoring aid for human operators.

**Note:** This system is an alert-support prototype and should not be treated as a standalone crime-detection or decision-making system.