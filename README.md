# Projectphase-01
# TITLE OF THE PROJECT :

# Computer Vision-Based Potential Theft Detection In CCTV Surveillance 

# Description :

The Computer Vision-Based Potential Theft Detection System is an intelligent CCTV surveillance prototype developed using Python and deep learning-based computer vision techniques. It analyses CCTV images and video sequences to identify possible suspicious incidents, including theft-related activity, physical assault, fighting, threatening behaviour, and vehicle snatching.

The system uses pretrained YOLO11 models for person detection, object detection, and human pose estimation. ByteTrack is used to track detected people across video frames. A rule-based incident analysis module examines the distance between people, body movements, object interactions, and other visual signals to identify potential incidents.

When a suspected incident is detected, the system generates an annotated image containing bounding boxes, person IDs, incident labels, and risk information. It then sends an alert with the incident snapshot and details through a Telegram bot.

The prototype is developed and tested using CCTV incident image sequences in a Kaggle Notebook environment. It is designed to assist security personnel by highlighting potentially important events for human verification. It does not independently confirm criminal activity.

# 2. Objectives

Develop an automated CCTV surveillance system using computer vision.

Detect people and relevant objects in CCTV footage.

Track individuals across multiple video frames.

Analyse human interactions, movement, and pose information.

Identify possible theft-related and other suspicious incidents.

Generate annotated incident images with detection information.

Send automatic incident notifications through Telegram.

Evaluate the system using incident-level detection results.

# 3. Technologies Used

Technology and Purpose

Python

Main programming language

YOLO11

Person and object detection

YOLO11 Pose

Human pose estimation

ByteTrack

Multi-object tracking

OpenCV

Image and video processing

NumPy

Numerical and geometric calculations

Pandas

Dataset analysis and result reporting

Scikit-learn

Random Forest classifier and evaluation

Joblib

Saving the trained classifier

Telegram Bot API

Sending incident notifications

Kaggle Notebook

Model execution and dataset processing

Visual Studio Code

Code editing and project management

# 4. System Architecture

The system follows a multi-stage computer vision architecture.

4.1 Dataset Input Module

The system receives CCTV incident image sequences from the CCTV-Crime-BD dataset. Each incident is organised into a separate folder containing multiple image frames.

4.2 Image Preprocessing Module

The input images are loaded, checked for readability, sorted in their correct sequence, and prepared for model processing. Duplicate incident folders are identified using image-based perceptual hashing to avoid processing repeated data.

4.3 Person and Object Detection Module

The pretrained YOLO11 object detection model identifies people and relevant objects such as bags, backpacks, phones, and vehicles.

The YOLO11 pose model estimates human body keypoints to provide information about body posture and movement.

4.4 Person Tracking Module

ByteTrack assigns tracking IDs to detected people and attempts to maintain their identities across consecutive frames. This helps the system analyse interactions and movement between individuals.

4.5 Incident Analysis Module

The incident analysis module examines:

Distance between detected people.

Bounding-box overlap and interaction.

Human pose and body keypoints.

Person movement and displacement.

Object movement and possible ownership transfer.

Vehicle and person interactions.

Based on these signals, the system applies rule-based conditions to identify possible incident categories.

4.6 Incident Classification and Risk Assessment

The system uses two detection levels:

Strict Detection: Identifies specific incidents using stronger behaviour and interaction conditions.

High-Recall Detection: Identifies suspected incidents using additional proximity, movement, pose, and object-related signals.

A configurable confirmation condition and risk threshold determine whether an alert should be generated.

4.7 Telegram Notification Module

When a confirmed incident satisfies the alert conditions, the system saves an annotated snapshot and sends a notification through the Telegram Bot API.

The notification contains the incident category, camera or incident name, timestamp, risk information, and an image for verification.

4.8 Result and Logging Module

The system stores incident-level results, alert information, and annotated snapshots. CSV reports are generated for evaluating the detection performance.

# 5. Incident Detection Categories

The prototype uses the following incident categories:

Incident category

Description

THEFT

Possible stealing or snatching of an item

SUSPECTED_THEFT

Possible theft-related activity based on movement and interaction patterns

BEATEN

Possible physical assault based on person interaction and pose signals

THREATENING

Possible aggressive or threatening behaviour

VEHICLE_SNATCHING

Possible suspicious interaction involving a person and vehicle

SUSPECTED_INCIDENT

A broader warning generated when suspicious interaction signals are identified

NORMAL

No incident rule has been triggered

The system may assign more than one incident label to a sequence. These are automated rule-based predictions and require human verification.

# 6. Working Methodology

The project works through the following steps:

Load CCTV incident image sequences from the dataset.

Identify duplicate incident folders and remove repeated sequences from processing.

Load the pretrained YOLO11 object detection and pose estimation models.

Process each image frame using the detection models.

Detect people, relevant objects, and human body keypoints.

Track detected people using ByteTrack.

Calculate person distances, bounding-box overlap, movement, and object interaction information.

Apply strict incident detection rules.

Apply the high-recall detection conditions to identify additional suspected incidents.

Check the configured confirmation and risk conditions.

Generate annotated snapshots for detected incidents.

Send incident notifications through Telegram.

Save incident results and alert information in CSV files.

Evaluate detection performance using labelled incident data.

# 7. Dataset Information

The prototype uses CCTV incident image sequences organised into folders such as Incident 1, Incident 2, and so on.

During the Claude development workflow:

38 incident folders were initially available.

7 folders were identified as duplicates.

31 unique incident sequences remained after duplicate removal.

Each incident contained a small number of image frames, approximately six frames on average.

The dataset was processed using pretrained YOLO11 models.

The dataset was attached to a Kaggle Notebook through its Input section.

Dataset preparation:

Organise the CCTV images into individual incident folders.

Upload the dataset to Kaggle as a dataset.

Attach it to the notebook using Add Input.

Check that the incident folders and image files are accessible under /kaggle/input.

Use the dataset directory as the input for the incident detection program.

# 8. Project Implementation

The main implementation is developed in Python and executed through a Kaggle Notebook.

Main Python File

incident_alert_prototype.py

This is the main prototype file used for incident detection, tracking, risk analysis, Telegram notifications, and evaluation.

Important Implementation Components

1. YOLO11 Model Loading

Loads the pretrained object detection and pose estimation models.

2. Frame Analysis

Processes each frame and extracts detected people, objects, and pose information.

3. ByteTrack Tracking

Maintains tracking IDs for detected people across video frames.

4. Incident Rule Analysis

Checks person proximity, movement, pose, object interaction, and other conditions to identify possible incidents.

5. High-Recall Detection

Adds a broader SUSPECTED_INCIDENT alert when person proximity is supported by pose, movement, or object-related evidence.

6. Theft-Related Detection

Checks possible snatch-and-run patterns and item movement near person interactions. These patterns generate SUSPECTED_THEFT alerts.

7. Alert Generation

Creates annotated snapshots and prepares incident information for notification.

8. Telegram Integration

Sends the incident image and alert details through the Telegram bot.

9. Evaluation and Reporting

Generates incident-level CSV reports and evaluates detection performance using manually labelled incident data.

9. Telegram Notification System

The project integrates the Telegram Bot API to deliver automatic incident notifications.

Telegram Setup

Open Telegram and search for @BotFather.

Send the /newbot command.

Enter a bot name and username.

Copy the generated bot token.

Open the newly created bot and send a message such as Hi.

Obtain the chat ID using the monitoring script's chat-ID utility.

Save the bot token and chat ID securely in Kaggle Secrets.

Use these secret names:

TELEGRAM_BOT_TOKEN

TELEGRAM_CHAT_ID

The application reads the credentials from environment variables instead of storing them directly in the source code.

Notification Process

When an incident satisfies the configured alert conditions:

The incident is detected.

The annotated image is saved.

The alert message is prepared.

The Telegram Bot API sends the image and caption.

The notification appears in the configured Telegram chat.

The alert information is recorded in the CSV log.

The alert caption can include:

Incident category.

Incident or camera name.

Detection timestamp.

Risk score.

Number of people detected.

Automatic verification message.

# 10. Requirements

Software Requirements

Python 3.8 or later

Kaggle Notebook

Internet access for Telegram notifications and model downloads

GPU acceleration recommended for model processing

Python Libraries

ultralytics

torch

opencv-python

numpy

pandas

Pillow

pillow-heif

requests

scikit-learn

joblib

lap

The Kaggle environment may already contain some of these packages. Install only the missing dependencies and avoid unnecessarily replacing the existing PyTorch installation.

# 11. How to Run the Project

Step 1: Open Kaggle

Sign in to Kaggle.

Open the Code section.

Create a new Python Notebook.

Select a GPU accelerator if available.

Enable Internet access in the notebook settings.

Step 2: Attach the Dataset

Click Add Input in the Kaggle Notebook.

Select the CCTV incident dataset.

Attach the dataset to the notebook.

Check that the incident folders are visible under /kaggle/input.

Step 3: Upload the Main Python File

Upload incident_alert_prototype.py to the notebook's working directory or attach the dataset containing the script.

If the file is attached as a Kaggle dataset, locate and copy it into /kaggle/working.

Step 4: Install Missing Dependencies

Run the following only if the required packages are unavailable:

!pip install -q ultralytics requests

Step 5: Configure Telegram Secrets

Open the Kaggle Secrets section and add:

TELEGRAM_BOT_TOKEN

TELEGRAM_CHAT_ID

Load the secrets into the notebook:

import os
from kaggle_secrets import UserSecretsClient

s = UserSecretsClient()

for name in ("TELEGRAM_BOT_TOKEN", "TELEGRAM_CHAT_ID"):
    os.environ[name] = s.get_secret(name)

Step 6: Check the Python File

Compile the script to identify syntax errors:

!python -m py_compile /kaggle/working/incident_alert_prototype.py

Step 7: Test Telegram Connection

Run:

!python /kaggle/working/incident_alert_prototype.py --test

Check the Telegram chat to confirm that the test notification has arrived.

Step 8: Run Incident Detection

Run the prototype on the attached dataset:

!python /kaggle/working/incident_alert_prototype.py --dataset /kaggle/input --confirm 1 --rel-prox 3.2

The program processes the unique incident sequences, detects possible incidents, generates annotated snapshots, and sends notifications through Telegram.

Step 9: Run Evaluation

Run the proposed configuration:

!python /kaggle/working/incident_alert_prototype.py --dataset /kaggle/input --evaluate --confirm 1 --rel-prox 3.2

Run the strict baseline:

!python /kaggle/working/incident_alert_prototype.py --dataset /kaggle/input --evaluate --confirm 1 --profile balanced

The evaluation generates incident-level results and compares the detection performance of the two configurations.

# 12. Evaluation and Results

The prototype was evaluated using 31 unique CCTV incident sequences.

Detection Performance

The following results were obtained during the development and evaluation process:

Configuration

Detected incidents

Strict rules, 2-frame confirmation

3/31 (9.7%)

Strict rules, 1-frame confirmation

13/31 (41.9%)

High-recall profile, 1-frame confirmation, proximity 3.2, signal required

21/31 (67.7%)

Repeated 1,000-split evaluation of the high-recall setting

63.3% mean held-out detection

The repeated-split evaluation reported a 5th–95th percentile range of 45%–82%.

# Label-Based Evaluation

The 31 sequences were manually labelled as:

THEFT – 10 incidents

ASSAULT – 6 incidents

FIGHT – 6 incidents

THREATEN – 6 incidents

OTHER – 3 incidents

The proposed configuration produced the following evaluation results:

19 of 28 labelled crime sequences received an alert (67.9%).

2 of the 3 sequences labelled OTHER also received alerts.

Theft-related typed recall was 2/10.

Theft-alert precision was 2/4.

These results show that the system can identify possible incidents, but its ability to identify the exact incident category remains limited.

---

# Applications

CCTV surveillance in public places.

Retail and shopping-centre security.

Roadside and street surveillance.

Parking-area monitoring.

Public transport surveillance.

Security monitoring in offices and commercial buildings.

Assistance for security personnel in reviewing suspicious incidents.

# CODE IMPLEMENTATION:
```
"""
Incident detection prototype with Telegram alerts (single file).

Pipeline: YOLO11 pose + object detectors -> ByteTrack person IDs -> behaviour rules (BEATEN, THREATENING,
VEHICLE_SNATCHING, MOB_GATHERING, THEFT by item ownership transfer, plus a high-recall SUSPECTED_INCIDENT tier)
-> temporal confirmation -> Telegram alert with an annotated snapshot.

Usage (Kaggle: Internet ON, secrets TELEGRAM_BOT_TOKEN / TELEGRAM_CHAT_ID, pip install ultralytics requests):
  python incident_alert_prototype.py --find-chat-id
  python incident_alert_prototype.py --test
  python incident_alert_prototype.py --dataset /kaggle/input                       # all incidents + Telegram alerts
  python incident_alert_prototype.py --dataset /kaggle/input --profile balanced    # strict rules only (for comparison)
  python incident_alert_prototype.py --dataset /kaggle/input --negatives /kaggle/input/normal-clips
  python incident_alert_prototype.py --source clip.mp4 --camera Gate-1             # video / rtsp / webcam
No token = dry run (alerts printed, snapshots saved).
"""

import os
import re
import math
import time
import argparse
import csv
import queue
import sys
import threading
from datetime import datetime
import cv2
import numpy as np
import pandas as pd
from PIL import Image
from ultralytics import YOLO

try:
    import pillow_heif
    pillow_heif.register_heif_opener()
except ImportError:
    pass

# ==============================================================================
# CONFIG
# ==============================================================================
INPUT_ROOT = "/kaggle/input"
YOLO_LABELS_ROOT = "/kaggle/input/incident-labels"   # your YOLO-format export (stage 3); never scanned as incidents
EXCLUDE_ROOTS = [YOLO_LABELS_ROOT]
OUTPUT_DIR = "/kaggle/working/processed_videos_v2"
GT_CSV = "/kaggle/working/ground_truth.csv"   # optional: columns = incident,label
VALID_EXTS = (".png", ".jpg", ".jpeg", ".heif")

# Your Ultralytics build accepted quantize=16. On older builds use {"half": True}.
INFER_KW = {"quantize": 16}
IMGSZ = 960              # CCTV people are small; 640 misses them (use 640 if GPU memory/time is tight)
POSE_CONF = 0.25          # matches ByteTrack's default high threshold, so no silent drops
OBJ_CONF = 0.18

# COCO: 2 car, 3 motorcycle, 24 backpack, 26 handbag, 28 suitcase, 34 bat, 39 bottle, 43 knife, 67 phone
OBJECT_CLASSES = [2, 3, 24, 26, 28, 34, 39, 43, 67]
VEHICLE_CLASSES = {2, 3}
WEAPON_CLASSES = {34, 43}

NORM_PROXIMITY = 0.13       # fraction of frame diagonal
NORM_DISPLACEMENT = 0.025
OBJ_MATCH_NORM = 0.20       # max jump (fraction of diagonal) when matching an item between frames
CONFIRM_FRAMES = 2
FALLEN_ASPECT = 0.90
DUP_MAX_BITS = 12           # Hamming tolerance (of 256 bits) per frame for duplicate detection
DUP_MIN_FRAC = 0.8          # share of the shorter sequence that must find a one-to-one match

LABELS = ["BEATEN", "THREATENING", "VEHICLE_SNATCHING", "MOB_GATHERING", "THEFT", "SUSPECTED_THEFT", "SUSPECTED_INCIDENT"]

# "high" adds the SUSPECTED_INCIDENT tier (two people close together + pose/motion/object evidence);
# "balanced" keeps only the strict rules. Switch with --profile.
SENSITIVITY = "high"
REL_PROX = 1.6              # SUSPECTED_INCIDENT proximity = REL_PROX x NORM_PROXIMITY
REQUIRE_SIGNAL = True       # False = proximity alone is enough for SUSPECTED_INCIDENT (max recall, more false alerts)
THEFT_LABELS = {"THEFT", "SUSPECTED_THEFT", "VEHICLE_SNATCHING"}   # alerts counted as theft/snatching-type


# ==============================================================================
# I/O + DUPLICATE DETECTION (content based, not byte based)
# ==============================================================================
def natural_sort_key(text):
    return [int(c) if c.isdigit() else c.lower() for c in re.split(r"(\d+)", os.path.basename(text))]


def safe_read_image(path):
    if os.path.basename(path).startswith(".") or os.path.getsize(path) == 0:
        return None
    if not path.lower().endswith(".heif"):
        img = cv2.imread(path)
        if img is not None:
            return img
    try:
        pil_img = Image.open(path).convert("RGB")
        return cv2.cvtColor(np.array(pil_img), cv2.COLOR_RGB2BGR)
    except Exception:
        return None


def discover_folders(root):
    found, used = [], set()
    for r, _, files in os.walk(root):
        if any(r.startswith(x) for x in EXCLUDE_ROOTS):
            continue
        imgs = sorted(
            [os.path.join(r, f) for f in files if not f.startswith(".") and f.lower().endswith(VALID_EXTS)],
            key=natural_sort_key,
        )
        if len(imgs) >= 2:
            name = os.path.basename(r)
            if name in used:
                name = f"{name}__{os.path.basename(os.path.dirname(r))}"
            used.add(name)
            found.append((name, imgs))
    found.sort(key=lambda x: natural_sort_key(x[0]))
    return found


def dhash(img):
    """256-bit difference hash of decoded pixels: survives re-encoding / metadata changes."""
    small = cv2.resize(cv2.cvtColor(img, cv2.COLOR_BGR2GRAY), (17, 16), interpolation=cv2.INTER_AREA)
    return (small[:, 1:] > small[:, :-1]).flatten()


def sequence_hashes(paths):
    hs = []
    for p in paths:
        img = safe_read_image(p)
        if img is not None:
            hs.append(dhash(img))
    return hs


def sequences_match(h1, h2):
    """Duplicate if most frames of the shorter folder match a distinct frame of the longer one
    (tolerates an extra/missing file or a different frame count)."""
    short, long_ = (h1, h2) if len(h1) <= len(h2) else (h2, h1)
    used, hits = set(), 0
    for a in short:
        for k, b in enumerate(long_):
            if k not in used and int(np.count_nonzero(a != b)) <= DUP_MAX_BITS:
                used.add(k)
                hits += 1
                break
    return hits / len(short) >= DUP_MIN_FRAC


# ==============================================================================
# GEOMETRY + POSE SIGNALS
# ==============================================================================
def compute_angle(a, b, c):
    ba, bc = a - b, c - b
    cosine = np.dot(ba, bc) / (np.linalg.norm(ba) * np.linalg.norm(bc) + 1e-6)
    return float(np.degrees(np.arccos(np.clip(cosine, -1.0, 1.0))))


def box_iou(a, b):
    x1, y1 = max(a[0], b[0]), max(a[1], b[1])
    x2, y2 = min(a[2], b[2]), min(a[3], b[3])
    inter = max(0.0, x2 - x1) * max(0.0, y2 - y1)
    ua = (a[2] - a[0]) * (a[3] - a[1]) + (b[2] - b[0]) * (b[3] - b[1]) - inter
    return inter / (ua + 1e-6)


def pairwise_dist_iou(boxes, centers):
    n = len(boxes)
    if n == 0:
        return np.zeros((0, 0)), np.zeros((0, 0))
    dist = np.linalg.norm(centers[:, None, :] - centers[None, :, :], axis=-1)
    np.fill_diagonal(dist, np.inf)
    x1 = np.maximum(boxes[:, None, 0], boxes[None, :, 0])
    y1 = np.maximum(boxes[:, None, 1], boxes[None, :, 1])
    x2 = np.minimum(boxes[:, None, 2], boxes[None, :, 2])
    y2 = np.minimum(boxes[:, None, 3], boxes[None, :, 3])
    inter = np.maximum(0, x2 - x1) * np.maximum(0, y2 - y1)
    areas = (boxes[:, 2] - boxes[:, 0]) * (boxes[:, 3] - boxes[:, 1])
    iou = inter / (areas[:, None] + areas[None, :] - inter + 1e-6)
    np.fill_diagonal(iou, 0.0)
    return dist, iou


def extract_pose_signals(kpts, kconf, box, riding, kmin=0.35):
    """Only uses keypoints the model is confident about; seated riders are not 'fallen'."""
    w = max(1.0, box[2] - box[0])
    h = max(1.0, box[3] - box[1])
    fallen = (w / h) >= FALLEN_ASPECT and not riding
    raised = strike = False
    wrists = []

    if kpts is None or kconf is None or len(kpts) < 11:
        return raised, strike, fallen, wrists

    def ok(i):
        return kconf[i] > kmin and kpts[i][0] > 0

    both_sh = ok(5) and ok(6)
    sh_width = abs(kpts[6][0] - kpts[5][0]) + 1e-5 if both_sh else 0.25 * w

    for sh, el, wr in ((5, 7, 9), (6, 8, 10)):
        if ok(wr):
            wrists.append(kpts[wr])
        if ok(sh) and ok(wr) and kpts[wr][1] < kpts[sh][1] - 0.02 * h:      # wrist clearly above shoulder
            raised = True
        if ok(sh) and ok(el) and ok(wr):
            if compute_angle(kpts[sh], kpts[el], kpts[wr]) > 140 and abs(kpts[wr][0] - kpts[sh][0]) > 1.45 * sh_width:
                strike = True
    return raised, strike, fallen, wrists


def eff_dist(p, o):
    body = math.hypot(p["cx"] - o["cx"], p["cy"] - o["cy"])
    return min([body] + [math.hypot(wx - o["cx"], wy - o["cy"]) for wx, wy in p["wrists"]])


# ==============================================================================
# OBJECT MEMORY (restores the baseline / displacement idea from the abstract)
# ==============================================================================
class ObjectMemory:
    def __init__(self, match_px):
        self.match_px = match_px
        self.items = []   # {"cls", "base", "last"}

    def update(self, objects):
        used = set()
        for o in objects:
            best, best_d = None, self.match_px
            for k, it in enumerate(self.items):
                if k in used or it["cls"] != o["cls"]:
                    continue
                d = math.hypot(o["cx"] - it["last"][0], o["cy"] - it["last"][1])
                if d < best_d:
                    best, best_d = k, d
            if best is None:
                self.items.append({"cls": o["cls"], "base": (o["cx"], o["cy"]), "last": (o["cx"], o["cy"])})
                best = len(self.items) - 1
            used.add(best)
            it = self.items[best]
            it["last"] = (o["cx"], o["cy"])
            o["oid"] = best
            o["disp"] = math.hypot(o["cx"] - it["base"][0], o["cy"] - it["base"][1])


# ==============================================================================
# PER-INCIDENT PROCESSING
# ==============================================================================
class FrameAnalyzer:
    """Stateful per-frame behaviour analysis, shared by the offline pipeline and the live/Telegram monitor."""

    def __init__(self, w, h, min_confirm=CONFIRM_FRAMES, name="stream"):
        self.name, self.w, self.h = name, w, h
        self.diag = math.hypot(w, h)
        self.prox_px = NORM_PROXIMITY * self.diag
        self.disp_px = NORM_DISPLACEMENT * self.diag
        self.mem = ObjectMemory(OBJ_MATCH_NORM * self.diag)
        self.baseline, self.prev_pos, self.prev_obj_dist = {}, {}, {}
        self.owner = {}   # item id -> person id that first held it
        self.pair_hist = {}   # (id, id) -> closest distance seen so far
        self.streak = {k: 0 for k in LABELS}
        self.min_confirm = min_confirm
        self.obj_counts, self.persons_per_frame = {}, []

    def step(self, fi, frame_name, obj_res, pose_res):
        """Returns (rows, draw, active): per-person rows, boxes to draw, and the confirmed labels."""
        name, prox_px, disp_px, mem = self.name, self.prox_px, self.disp_px, self.mem
        baseline, prev_pos, prev_obj_dist = self.baseline, self.prev_pos, self.prev_obj_dist
        owner, streak, min_confirm = self.owner, self.streak, self.min_confirm

        # ---- objects
        objects = []
        if obj_res.boxes is not None and len(obj_res.boxes):
            for bx, cl, cf in zip(obj_res.boxes.xyxy.cpu().numpy(),
                                  obj_res.boxes.cls.cpu().numpy().astype(int),
                                  obj_res.boxes.conf.cpu().numpy()):
                objects.append({"cls": cl, "cx": (bx[0] + bx[2]) / 2, "cy": (bx[1] + bx[3]) / 2,
                                "box": bx, "conf": float(cf)})
        mem.update(objects)
        vehicles = [o for o in objects if o["cls"] in VEHICLE_CLASSES]

        # ---- persons
        persons = []
        if pose_res.boxes is not None and pose_res.boxes.id is not None:
            boxes = pose_res.boxes.xyxy.cpu().numpy()
            ids = pose_res.boxes.id.cpu().numpy().astype(int)
            confs = pose_res.boxes.conf.cpu().numpy()
            has_kp = pose_res.keypoints is not None
            kxy = pose_res.keypoints.xy.cpu().numpy() if has_kp else [None] * len(boxes)
            kcf = (pose_res.keypoints.conf.cpu().numpy()
                   if has_kp and pose_res.keypoints.conf is not None else [None] * len(boxes))
            for bx, pid, cf, kp, kc in zip(boxes, ids, confs, kxy, kcf):
                cx, cy = (bx[0] + bx[2]) / 2, (bx[1] + bx[3]) / 2
                riding = any(v["box"][0] <= cx <= v["box"][2] and v["box"][1] <= cy <= v["box"][3] for v in vehicles)
                raised, strike, fallen, wrists = extract_pose_signals(kp, kc, bx, riding)
                persons.append({"id": int(pid), "cx": cx, "cy": cy, "box": bx, "conf": float(cf),
                                "raised": raised, "strike": strike, "fallen": fallen, "wrists": wrists})

        self.persons_per_frame.append(len(persons))
        for o in objects:
            self.obj_counts[o["cls"]] = self.obj_counts.get(o["cls"], 0) + 1
        p_boxes = np.array([p["box"] for p in persons]) if persons else np.zeros((0, 4))
        p_centers = np.array([[p["cx"], p["cy"]] for p in persons]) if persons else np.zeros((0, 2))
        dist_mat, iou_mat = pairwise_dist_iou(p_boxes, p_centers)

        # Snatch-and-run: a pair was close earlier, now one person moved far while the other stayed put.
        steps = {p["id"]: (math.hypot(p["cx"] - prev_pos[p["id"]][0], p["cy"] - prev_pos[p["id"]][1])
                           if p["id"] in prev_pos else 0.0) for p in persons}
        flee_by = {}
        for a in range(len(persons)):
            for b in range(a + 1, len(persons)):
                pa, pb = persons[a], persons[b]
                d = float(dist_mat[a, b])
                hist = self.pair_hist.setdefault(tuple(sorted((pa["id"], pb["id"]))), {"min": float("inf")})
                if hist["min"] < prox_px * REL_PROX and d > max(2.0 * hist["min"], hist["min"] + prox_px):
                    sa, sb = steps[pa["id"]], steps[pb["id"]]
                    runner = pa if sa >= sb else pb
                    s_run, s_stay = max(sa, sb), min(sa, sb)
                    if s_run > 2.0 * disp_px and s_stay < 0.5 * s_run:
                        flee_by[runner["id"]] = True
                hist["min"] = min(hist["min"], d)

        # Ownership transfer: item moved, a different person now holds it, and the original owner
        # is still visible but no longer near it (so a tracker ID switch alone cannot trigger it).
        theft_by = {}
        by_id = {p["id"]: p for p in persons}
        for o in objects:
            if o["cls"] in VEHICLE_CLASSES or o["cls"] in WEAPON_CLASSES or not persons:
                continue
            d_min, holder = min((eff_dist(p, o), p["id"]) for p in persons)
            if o["oid"] not in owner:
                if d_min < prox_px:
                    owner[o["oid"]] = holder
                continue
            ow = owner[o["oid"]]
            if (holder != ow and d_min < prox_px * 0.9 and o["disp"] > disp_px
                    and ow in by_id and eff_dist(by_id[ow], o) > prox_px):
                theft_by[holder] = True

        frame_flags = {k: False for k in LABELS}
        frame_rows, draw = [], []

        for i, p in enumerate(persons):
            pid, px, py = p["id"], p["cx"], p["cy"]
            baseline.setdefault(pid, (px, py))
            p_disp = math.hypot(px - baseline[pid][0], py - baseline[pid][1])
            step = math.hypot(px - prev_pos[pid][0], py - prev_pos[pid][1]) if pid in prev_pos else 0.0
            prev_pos[pid] = (px, py)

            partner, min_d, max_iou, crowd = None, float("inf"), 0.0, 0
            if len(persons) > 1:
                j = int(np.argmin(dist_mat[i]))
                min_d, partner = float(dist_mat[i, j]), persons[j]
                max_iou = float(iou_mat[i, j])                      # IoU with the *same* nearest partner
                crowd = int(np.sum(dist_mat[i] < prox_px * 1.3))
            interaction = partner is not None and min_d < prox_px

            has_weapon = near_vehicle = near_item = item_moved = approaching = False
            for o in objects:
                body_d = math.hypot(px - o["cx"], py - o["cy"])
                wr_d = min((math.hypot(wx - o["cx"], wy - o["cy"]) for wx, wy in p["wrists"]), default=body_d)
                eff = min(body_d, wr_d)
                key = (pid, o["oid"])
                prev = prev_obj_dist.get(key)
                prev_obj_dist[key] = eff

                if o["cls"] in WEAPON_CLASSES:
                    has_weapon |= eff < prox_px
                elif o["cls"] in VEHICLE_CLASSES:
                    near_vehicle |= eff < prox_px or box_iou(p["box"], o["box"]) > 0.03   # person-vs-vehicle IoU
                elif eff < prox_px * 0.9:
                    near_item = True
                    item_moved |= o["disp"] > disp_px
                    approaching |= prev is not None and eff < 0.85 * prev

            label, color, risk, reason = "NORMAL", (0, 220, 0), 10.0, ""
            if interaction:
                pf = max(0.0, 1.0 - min_d / prox_px)
                risk = min(99.0, 45.0 + pf * 35.0 + max_iou * 50.0)

            if interaction and (max_iou > 0.035 or (min_d < prox_px * 0.65 and max_iou > 0.01)) and (
                    p["raised"] or p["strike"] or p["fallen"] or partner["fallen"]):
                label, color, risk = "BEATEN", (0, 0, 255), min(99.5, risk + 18)
            elif interaction and (p["raised"] or p["strike"] or has_weapon):
                label, color, risk = "THREATENING", (0, 140, 255), min(98.0, risk + 14)
            elif interaction and near_vehicle and (p_disp > disp_px or step > 0.7 * disp_px):
                label, color, risk = "VEHICLE_SNATCHING", (255, 255, 0), min(98.0, risk + 15)
            elif interaction and crowd >= 3 and max_iou > 0.02:
                label, color, risk = "MOB_GATHERING", (255, 0, 128), min(97.0, risk + 12)
            elif theft_by.get(pid):
                # Theft = the item changed hands (see ownership-transfer block above)
                label, color, risk = "THEFT", (255, 0, 255), min(98.5, max(risk, 50.0) + 15)
            elif SENSITIVITY == "high" and (flee_by.get(pid) or (
                    near_item and item_moved and partner is not None and min_d < prox_px * REL_PROX)):
                reason = "snatch-and-run" if flee_by.get(pid) else "item-moved-near-contact"
                label, color = "SUSPECTED_THEFT", (180, 0, 255)
                risk = min(88.0, 60.0 + (10.0 if near_item else 0.0) + min(15.0, step / max(disp_px, 1.0)))
            elif SENSITIVITY == "high" and partner is not None and (min_d < prox_px * REL_PROX or max_iou > 0.0):
                signals = [n for n, v in (
                    ("pose", p["raised"] or p["strike"] or p["fallen"] or bool(partner["fallen"])),
                    ("motion", step > 0.5 * disp_px or p_disp > 2 * disp_px),
                    ("object", near_item or near_vehicle or has_weapon)) if v]
                if signals or not REQUIRE_SIGNAL:
                    reason = "+".join(signals) or "proximity"
                    closeness = max(0.0, 1.0 - min_d / (prox_px * REL_PROX))
                    label, color, risk = "SUSPECTED_INCIDENT", (0, 200, 255), min(85.0, 50.0 + closeness * 25.0 + max_iou * 50.0)

            if label != "NORMAL":
                frame_flags[label] = True

            frame_rows.append({
                "incident": name, "frame": fi, "file": frame_name, "person_id": pid,
                "nearest_person_id": partner["id"] if partner else None, "model_conf": round(p["conf"], 3),
                "distance_px": round(min_d, 2) if partner else None, "displacement_px": round(p_disp, 2),
                "step_speed_px": round(step, 2), "overlap_iou": round(max_iou, 3),
                "near_item": near_item, "item_moved": item_moved, "approaching_item": approaching,
                "ownership_transfer": bool(theft_by.get(pid)),
                "risk_score": round(risk, 1), "event_type": label, "reason": reason,
                "raised": bool(p["raised"]), "strike": bool(p["strike"]), "fallen": bool(p["fallen"]),
            })
            draw.append((p["box"], pid, label, risk, color))

        # ---- temporal confirmation (frame level, so it survives tracker ID switches)
        active = []
        for k in LABELS:
            streak[k] = streak[k] + 1 if frame_flags[k] else 0
            if streak[k] >= (1 if k == "THEFT" else min_confirm):   # ownership transfer is already a multi-condition event
                active.append(k)
        for r in frame_rows:
            r["confirmed_event"] = r["event_type"] if r["event_type"] in active else "NORMAL"
        return frame_rows, draw, active


def render_overlay(frame, draw, active):
    """Draws person boxes (confirmed labels only) and the red ALERT banner in place."""
    w = frame.shape[1]
    for bx, pid, label, risk, color in draw:
        shown = label if label in active else "NORMAL"
        c = color if shown != "NORMAL" else (0, 220, 0)
        cv2.rectangle(frame, (int(bx[0]), int(bx[1])), (int(bx[2]), int(bx[3])), c, 2)
        cv2.putText(frame, f"P#{pid} {shown} ({int(risk)})", (int(bx[0]), max(18, int(bx[1]) - 6)),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.5, c, 2)
    if active:
        cv2.rectangle(frame, (0, 0), (w, 42), (0, 0, 220), -1)
        cv2.putText(frame, "ALERT: " + " | ".join(active), (15, 29),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.75, (255, 255, 255), 2)
    return frame


def norm_name(s):
    return re.sub(r"[\s_]+", " ", str(s).strip().lower())


def incident_id(name):
    """'Incident 5', 'incident_5', 'Incident-5_(7).PNG' -> 'incident 5'."""
    m = re.search(r"incident[\s_\-]*(\d+)", str(name), re.I)
    return f"incident {int(m.group(1))}" if m else norm_name(name)


# ==============================================================================
# ALERT CONFIG
# ==============================================================================
ALERT_DIR = "/kaggle/working/alerts"
ALERT_LOG = os.path.join(ALERT_DIR, "alerts_log.csv")
RESULTS_CSV = "/kaggle/working/incident_results.csv"
TARGET_FPS = 5                  # live/video: frames analysed per second
ALERT_LABELS = {"BEATEN", "THREATENING", "VEHICLE_SNATCHING", "THEFT", "SUSPECTED_THEFT", "SUSPECTED_INCIDENT"}  # MOB_GATHERING is log-only
MIN_RISK = {"default": 60.0, "SUSPECTED_INCIDENT": 50.0, "SUSPECTED_THEFT": 50.0}
LABEL_TEXT = {"SUSPECTED_THEFT": "POSSIBLE THEFT / SNATCHING", "THEFT": "THEFT (item changed hands)",
              "VEHICLE_SNATCHING": "POSSIBLE VEHICLE SNATCHING", "SUSPECTED_INCIDENT": "SUSPECTED INCIDENT"}   # confirmed events below this heuristic risk are not sent
COOLDOWN_S = 60                 # min seconds between two alerts of the same label per camera
SEND_STARTUP_MESSAGE = True
MAX_RECONNECTS = 20             # network streams


# ==============================================================================
# TELEGRAM
# ==============================================================================
def get_secret(name):
    v = os.environ.get(name)
    if v:
        return v.strip()
    try:
        from kaggle_secrets import UserSecretsClient
        return UserSecretsClient().get_secret(name).strip()
    except Exception:
        return None


class TelegramNotifier:
    """Non-blocking sender: alerts go through a queue so a slow network never stalls inference."""

    def __init__(self, token, chat_id):
        self.token, self.chat_id = token, chat_id
        self.base = f"https://api.telegram.org/bot{token}"
        self.q = queue.Queue(maxsize=200)
        self.worker = threading.Thread(target=self._run, daemon=True)
        self.worker.start()

    def send_text(self, text):
        self._put(("sendMessage", {"text": text[:4000]}, None))

    def send_photo(self, path, caption):
        self._put(("sendPhoto", {"caption": caption[:1000]}, path))

    def _put(self, item):
        try:
            self.q.put_nowait(item)
        except queue.Full:
            print("[telegram] queue full, dropping message")

    def _run(self):
        import requests
        while True:
            method, data, path = self.q.get()
            data = {**data, "chat_id": self.chat_id}
            for attempt in range(4):
                try:
                    if path:
                        with open(path, "rb") as f:
                            r = requests.post(f"{self.base}/{method}", data=data, files={"photo": f}, timeout=30)
                    else:
                        r = requests.post(f"{self.base}/{method}", data=data, timeout=30)
                    if r.status_code == 429:                       # rate limited: wait as told
                        time.sleep(r.json().get("parameters", {}).get("retry_after", 5) + 1)
                        continue
                    if not r.ok:
                        print(f"[telegram] {method} failed: {r.status_code} {r.text[:200]}")
                    break
                except Exception as e:                              # network hiccup: back off and retry
                    print(f"[telegram] attempt {attempt + 1} error: {e}")
                    time.sleep(2 ** attempt)
            self.q.task_done()

    def flush(self, timeout=60):
        t0 = time.time()
        while self.q.unfinished_tasks and time.time() - t0 < timeout:
            time.sleep(0.2)


def find_chat_id(token):
    import requests
    r = requests.get(f"https://api.telegram.org/bot{token}/getUpdates", timeout=20).json()
    seen = {}
    for u in r.get("result", []):
        msg = u.get("message") or u.get("channel_post") or {}
        chat = msg.get("chat") or {}
        if "id" in chat:
            seen[chat["id"]] = chat.get("title") or chat.get("username") or chat.get("first_name")
    if not seen:
        print("No chats yet: send a message to your bot in Telegram first, then run this again.")
    for cid, label in seen.items():
        print(f"chat_id = {cid}   ({label})")


# ==============================================================================
# ALERTING
# ==============================================================================
class AlertManager:
    """Turns confirmed events into (rate-limited) alerts. silent=True only counts them (used for evaluation)."""

    def __init__(self, notifier, camera, silent=False):
        self.notifier, self.camera, self.silent = notifier, camera, silent
        self.last_sent = {}
        if not silent:
            os.makedirs(ALERT_DIR, exist_ok=True)
            if not os.path.exists(ALERT_LOG):
                with open(ALERT_LOG, "w", newline="") as f:
                    csv.writer(f).writerow(["time", "camera", "frame", "label", "risk", "reason", "persons",
                                            "snapshot", "sent"])

    def handle(self, frame_no, rows, active, annotated):
        """Returns the labels alerted for this frame."""
        fired, now = [], time.time()
        for label in active:
            if label not in ALERT_LABELS:
                continue
            risks = [r["risk_score"] for r in rows if r["confirmed_event"] == label]
            if not risks or max(risks) < MIN_RISK.get(label, MIN_RISK["default"]):
                continue
            if now - self.last_sent.get(label, 0) < COOLDOWN_S:
                continue
            self.last_sent[label] = now
            fired.append(label)
            if self.silent:
                continue
            risk = max(risks)
            reasons = sorted({r["reason"] for r in rows if r["confirmed_event"] == label and r.get("reason")})
            n_p = len({r["person_id"] for r in rows})
            stamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
            snap = os.path.join(ALERT_DIR, f"{self.camera}_{datetime.now():%Y%m%d_%H%M%S}_{label}.jpg")
            cv2.imwrite(snap, annotated)
            caption = (f"ALERT: {LABEL_TEXT.get(label, label.replace('_', ' '))}\nCamera: {self.camera}\nTime: {stamp}\n"
                       f"Heuristic risk: {risk:.0f}/100 | persons in frame: {n_p}\n"
                       + (f"Signals: {', '.join(reasons)}\n" if reasons else "")
                       + "Automatic detection, please verify.")
            if self.notifier:
                self.notifier.send_photo(snap, caption)
            else:
                print(f"[dry-run] {caption.replace(chr(10), ' | ')} -> {snap}")
            with open(ALERT_LOG, "a", newline="") as f:
                csv.writer(f).writerow([stamp, self.camera, frame_no, label, round(risk, 1), ";".join(reasons),
                                        n_p, snap, bool(self.notifier)])
        return fired


# ==============================================================================
# RUNNERS
# ==============================================================================
def load_models():
    return YOLO("yolo11m-pose.pt"), YOLO("yolo11m.pt")


def analyze_frame(models, analyzer, alerts, frame, frame_no, frame_name, camera):
    """Detect, analyse, draw and (if confirmed and risky) alert for one frame."""
    pose_model, obj_model = models
    h = frame.shape[0]
    obj_res = obj_model.predict(frame, classes=OBJECT_CLASSES, conf=OBJ_CONF, imgsz=IMGSZ,
                                verbose=False, **INFER_KW)[0]
    pose_res = pose_model.track(frame, tracker="bytetrack.yaml", persist=True, conf=POSE_CONF,
                                imgsz=IMGSZ, verbose=False, **INFER_KW)[0]
    rows, draw, active = analyzer.step(frame_no, frame_name, obj_res, pose_res)
    annotated = render_overlay(frame, draw, active)
    cv2.putText(annotated, f"{camera} {datetime.now():%H:%M:%S}", (10, h - 12),
                cv2.FONT_HERSHEY_SIMPLEX, 0.55, (255, 255, 255), 2)
    return annotated, alerts.handle(frame_no, rows, active, annotated), rows, active


def open_capture(source):
    return cv2.VideoCapture(int(source) if str(source).isdigit() else source)


def run_monitor(source, camera, notifier, max_seconds=None, save_video=None, models=None):
    """Video file / RTSP / webcam."""
    models = models or load_models()
    is_stream = str(source).isdigit() or str(source).lower().startswith(("rtsp://", "http://", "https://"))
    cap = open_capture(source)
    if not cap.isOpened():
        raise SystemExit(f"Cannot open source: {source}")
    src_fps = cap.get(cv2.CAP_PROP_FPS) or 25.0
    stride = max(1, round(src_fps / TARGET_FPS))
    w, h = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH)), int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT))
    print(f"Monitoring '{camera}' from {source}: {w}x{h} @ {src_fps:.1f} fps, analysing every {stride}th frame")

    analyzer = FrameAnalyzer(w, h, CONFIRM_FRAMES, camera)
    alerts = AlertManager(notifier, camera)
    writer = cv2.VideoWriter(save_video, cv2.VideoWriter_fourcc(*"mp4v"), max(1, TARGET_FPS), (w, h)) if save_video else None
    if notifier and SEND_STARTUP_MESSAGE:
        notifier.send_text(f"Monitoring started on {camera} ({datetime.now():%Y-%m-%d %H:%M:%S})")

    t_start, idx, analysed, n_alerts, reconnects = time.time(), 0, 0, 0, 0
    try:
        while True:
            ok, frame = cap.read()
            if not ok:
                if is_stream and reconnects < MAX_RECONNECTS:
                    reconnects += 1
                    print(f"Stream lost, reconnecting ({reconnects}/{MAX_RECONNECTS})...")
                    cap.release()
                    time.sleep(min(30, 2 * reconnects))
                    cap = open_capture(source)
                    continue
                break
            idx += 1
            if idx % stride:
                continue
            if max_seconds and time.time() - t_start > max_seconds:
                break
            if frame.shape[1] != w or frame.shape[0] != h:
                frame = cv2.resize(frame, (w, h))
            analysed += 1
            annotated, fired, _, _ = analyze_frame(models, analyzer, alerts, frame, analysed, f"frame_{idx}", camera)
            n_alerts += len(fired)
            if writer:
                writer.write(annotated)
    except KeyboardInterrupt:
        print("Stopped by user.")
    finally:
        cap.release()
        if writer:
            writer.release()
        if notifier:
            notifier.send_text(f"Monitoring stopped on {camera}: {analysed} frames analysed, {n_alerts} alerts.")
            notifier.flush()
    print(f"Done: {analysed} frames analysed, {n_alerts} alerts. Log: {ALERT_LOG}")


def run_image_folder(paths, camera, notifier, models, save_video=None, silent=False):
    """One folder of ordered image frames = one sequence. Returns a result dict (or None if unreadable)."""
    frames = [(p, safe_read_image(p)) for p in paths]
    frames = [(p, im) for p, im in frames if im is not None]
    if len(frames) < 2:
        print(f"[{camera}] fewer than 2 readable images, skipped")
        return None
    h, w = frames[0][1].shape[:2]
    trackers = getattr(getattr(models[0], "predictor", None), "trackers", None)
    if trackers:
        trackers[0].reset()                      # fresh track IDs for every sequence
    analyzer = FrameAnalyzer(w, h, 1 if len(frames) <= 2 else CONFIRM_FRAMES, camera)
    alerts = AlertManager(notifier, camera, silent=silent)
    writer = cv2.VideoWriter(save_video, cv2.VideoWriter_fourcc(*"mp4v"), 2, (w, h)) if save_video else None
    res = {"incident": camera, "n_frames": len(frames), "labels": set(), "first_alert_frame": None,
           "alert_frames": 0, "peak_risk": 0.0, "max_persons": 0, "min_dist_norm": 1.0}
    all_rows = []
    for i, (path, im) in enumerate(frames, start=1):
        if im.shape[:2] != (h, w):
            im = cv2.resize(im, (w, h))
        annotated, fired, rows, _ = analyze_frame(models, analyzer, alerts, im, i, os.path.basename(path), camera)
        all_rows.extend(rows)
        res["max_persons"] = max(res["max_persons"], len({r["person_id"] for r in rows}))
        for r in rows:
            if r["distance_px"] is not None:
                res["min_dist_norm"] = min(res["min_dist_norm"], r["distance_px"] / analyzer.diag)
            if r["confirmed_event"] != "NORMAL":
                res["peak_risk"] = max(res["peak_risk"], r["risk_score"])
        if fired:
            res["labels"] |= set(fired)
            res["alert_frames"] += 1
            res["first_alert_frame"] = res["first_alert_frame"] or i
        if writer:
            writer.write(annotated)
    if writer:
        writer.release()
    if TYPE_MODEL is not None:
        feats = incident_features(all_rows, analyzer, len(frames), res["labels"])
        proba = TYPE_MODEL["model"].predict_proba(np.nan_to_num(np.array([[feats[k] for k in TYPE_MODEL["features"]]], dtype=float)))[0]
        j = int(np.argmax(proba))
        res["predicted_type"], res["type_confidence"] = str(TYPE_MODEL["model"].classes_[j]), float(proba[j])
    return res


def miss_reason(res):
    if res["labels"]:
        return ""
    if res["max_persons"] < 2:
        return "fewer than 2 persons detected"
    if res["min_dist_norm"] > NORM_PROXIMITY * REL_PROX:
        return "people never close enough"
    return "interaction found, but no rule or risk threshold met"


def run_dataset(root, notifier, models=None, only=None, silent=False, tag="incidents"):
    """Runs every unique sequence folder under root (duplicates skipped). Returns a results DataFrame."""
    models = models or load_models()
    unique = unique_sequences(root, only)
    if not unique:
        print(f"No sequence folders found under {root} (check the path or --only names).")
        return pd.DataFrame()

    print(f"Running {len(unique)} {tag} [profile={SENSITIVITY}]")
    if notifier and not silent and SEND_STARTUP_MESSAGE:
        notifier.send_text(f"Run started: {len(unique)} {tag}, profile {SENSITIVITY} "
                           f"({datetime.now():%Y-%m-%d %H:%M:%S})")
    out = []
    for name, paths in unique:
        res = run_image_folder(paths, name, notifier, models, silent=silent)
        if res is None:
            continue
        if notifier and not silent and res.get("predicted_type") and res["labels"]:
            notifier.send_text(f"{name}: type guess {res['predicted_type']} ({res['type_confidence']:.0%}), experimental")
        res["alerted"] = bool(res["labels"])
        res["labels"] = ",".join(sorted(res["labels"]))
        res["miss_reason"] = miss_reason({**res, "labels": res["labels"]})
        out.append(res)
        print(f"{name}: {res['labels'] or 'no alert'}")
    return pd.DataFrame(out)


def unique_sequences(root, only=None):
    """Sequence folders under root, duplicates removed (by pixel content), optionally filtered by name."""
    unique, kept = [], {}
    for name, paths in discover_folders(root):
        hs = sequence_hashes(paths)
        if len(hs) < 2:
            continue
        if any(sequences_match(hs, kh) for kh in kept.values()):
            print(f"duplicate skipped: {name}")
            continue
        kept[name] = hs
        unique.append((name, paths))
    if only:
        wanted = {incident_id(x) for x in only}
        unique = [(n, ps) for n, ps in unique if incident_id(n) in wanted]
    return unique


# ------------------------------------------------------------------------------
# Evaluation against your own incident labels (ground_truth.csv: incident,label,crime_frame)
# ------------------------------------------------------------------------------
LABELS_CSV = "/kaggle/working/ground_truth.csv"
TYPE_OF = {"THEFT": "THEFT", "SUSPECTED_THEFT": "THEFT", "VEHICLE_SNATCHING": "THEFT", "BEATEN": "VIOLENCE",
           "THREATENING": "THREAT", "SUSPECTED_INCIDENT": "GENERIC", "MOB_GATHERING": "GENERIC"}
GT_TYPE = {"THEFT": "THEFT", "ASSAULT": "VIOLENCE", "FIGHT": "VIOLENCE", "THREATEN": "THREAT"}   # your label -> alert type


def evaluate_labels(root, gt_path, models):
    """Runs the current settings on every unique incident and scores the alerts against your labels."""
    gt = pd.read_csv(gt_path)
    gt["label"] = gt["label"].astype(str).str.upper().str.strip()
    gt["key"] = gt["incident"].map(incident_id)
    df = run_dataset(root, None, models, silent=True)
    if df.empty:
        return
    df["key"] = df["incident"].map(incident_id)
    m = df.merge(gt[["key", "label", "crime_frame"]], on="key", how="inner")
    m["types"] = m["labels"].astype(str).apply(lambda t: {TYPE_OF[x] for x in t.split(",") if x in TYPE_OF})
    print(f"\n=== Evaluation vs your labels [profile={SENSITIVITY}, confirm={CONFIRM_FRAMES}, rel_prox={REL_PROX}] ===")
    missing = sorted(set(df["key"]) - set(gt["key"]))
    if missing:
        print("incidents without a label (ignored):", missing)

    crime, other = m[m["label"] != "OTHER"], m[m["label"] == "OTHER"]
    print(f"\nCrime incidents (your label is not OTHER): {len(crime)}")
    print(f"  any alert: {int(crime['alerted'].sum())}/{len(crime)} = {crime['alerted'].mean():.1%}")
    if len(other):
        print(f"OTHER sequences (unclear or normal): {int(other['alerted'].sum())}/{len(other)} alerted "
              f"(only {len(other)} sequences, so a rough indicator, not a false-alert rate)")

    print("\nPer label: typed alert = an alert of the matching type fired at least once in the incident")
    rows = []
    for lab in ("THEFT", "ASSAULT", "FIGHT", "THREATEN"):
        g = m[m["label"] == lab]
        if g.empty:
            continue
        typed = g["types"].apply(lambda t: GT_TYPE[lab] in t)
        rows.append({"label": lab, "n": len(g), "any_alert": f"{int(g['alerted'].sum())}/{len(g)}",
                     "typed_alert": f"{int(typed.sum())}/{len(g)}", "typed_recall": round(float(typed.mean()), 3)})
    print(pd.DataFrame(rows).to_string(index=False))

    print("\nAlert-type precision: of incidents that got an alert of this type, how many carry the matching label")
    prec = []
    for typ, ok_labels in (("THEFT", {"THEFT"}), ("VIOLENCE", {"ASSAULT", "FIGHT"}), ("THREAT", {"THREATEN"})):
        got = m[m["types"].apply(lambda t: typ in t)]
        good = int(got["label"].isin(ok_labels).sum())
        prec.append({"alert_type": typ, "incidents_alerted": len(got), "matching_label": good,
                     "precision": round(good / len(got), 3) if len(got) else None})
    print(pd.DataFrame(prec).to_string(index=False))

    print("\nWhich alert types fired, by your label (an incident can count in several columns):")
    cols = ["none", "GENERIC", "THEFT", "VIOLENCE", "THREAT"]
    tab = pd.DataFrame(0, index=sorted(m["label"].unique()), columns=cols)
    for _, r in m.iterrows():
        if not r["types"]:
            tab.loc[r["label"], "none"] += 1
        for t in r["types"]:
            tab.loc[r["label"], t] += 1
    print(tab.to_string())

    t = crime.dropna(subset=["crime_frame", "first_alert_frame"]).copy()
    if len(t):
        t["lag"] = t["first_alert_frame"] - t["crime_frame"]
        beyond = t[t["crime_frame"] > t["n_frames"]]["incident"].tolist()
        print(f"\nAlert timing vs your crime frame ({len(t)} incidents with both): "
              f"before crime {int((t['lag'] < 0).sum())}, at crime frame {int((t['lag'] == 0).sum())}, "
              f"after {int((t['lag'] > 0).sum())}; median lag {t['lag'].median():.1f} frames")
        print("(an alert before the crime frame means two people were close earlier, not that the crime was predicted)")
        if beyond:
            print("crime_frame is larger than the sequence length for:", beyond, "(check these labels)")

    out = "/kaggle/working/evaluation_by_incident.csv"
    m.drop(columns=["types"]).to_csv(out, index=False)
    print(f"\nPer-incident table saved to {out}")
    return m


# ------------------------------------------------------------------------------
# Learned incident-type classifier (trained on YOUR labels, evaluated leave-one-out)
# ------------------------------------------------------------------------------
TYPE_MODEL_PATH = "/kaggle/working/type_model.joblib"
TYPE_MODEL = None       # set by --type-model: {"model", "features"}
TYPE_FEATURES = ["n_frames", "max_persons", "mean_persons", "n_ids", "frac_two_plus", "min_dist_norm",
                 "mean_min_dist_norm", "max_iou", "mean_step_norm", "max_step_norm", "max_disp_norm",
                 "n_item_objs", "n_vehicle_objs", "n_weapon_objs", "frac_near_item", "frac_item_moved",
                 "n_transfer", "n_raised", "n_strike", "n_fallen", "max_risk"] \
    + [f"raw_{k}" for k in LABELS] + [f"alert_{t}" for t in ("GENERIC", "THEFT", "VIOLENCE", "THREAT")]


def incident_features(rows, an, n_frames, alert_labels):
    """One fixed-length feature vector per incident, computed without looking at any label."""
    diag, pp = an.diag, (an.persons_per_frame or [0])
    n_rows = max(1, len(rows))
    closest = {}
    for r in rows:
        if r["distance_px"] is not None:
            closest[r["frame"]] = min(closest.get(r["frame"], 1e18), r["distance_px"])
    types = {TYPE_OF[l] for l in alert_labels if l in TYPE_OF}
    item_cls = lambda k: k not in VEHICLE_CLASSES | WEAPON_CLASSES
    f = {
        "n_frames": n_frames, "max_persons": max(pp), "mean_persons": float(np.mean(pp)),
        "n_ids": len({r["person_id"] for r in rows}), "frac_two_plus": float(np.mean([x >= 2 for x in pp])),
        "min_dist_norm": (min(closest.values()) / diag) if closest else 1.0,
        "mean_min_dist_norm": (float(np.mean(list(closest.values()))) / diag) if closest else 1.0,
        "max_iou": max((r["overlap_iou"] for r in rows), default=0.0),
        "mean_step_norm": (float(np.mean([r["step_speed_px"] for r in rows])) / diag) if rows else 0.0,
        "max_step_norm": max((r["step_speed_px"] for r in rows), default=0.0) / diag,
        "max_disp_norm": max((r["displacement_px"] for r in rows), default=0.0) / diag,
        "n_item_objs": sum(v for k, v in an.obj_counts.items() if item_cls(k)),
        "n_vehicle_objs": sum(v for k, v in an.obj_counts.items() if k in VEHICLE_CLASSES),
        "n_weapon_objs": sum(v for k, v in an.obj_counts.items() if k in WEAPON_CLASSES),
        "frac_near_item": sum(bool(r["near_item"]) for r in rows) / n_rows,
        "frac_item_moved": sum(bool(r["item_moved"]) for r in rows) / n_rows,
        "n_transfer": sum(bool(r["ownership_transfer"]) for r in rows),
        "n_raised": sum(r["raised"] for r in rows), "n_strike": sum(r["strike"] for r in rows),
        "n_fallen": sum(r["fallen"] for r in rows),
        "max_risk": max((r["risk_score"] for r in rows), default=0.0),
    }
    for k in LABELS:
        f[f"raw_{k}"] = sum(r["event_type"] == k for r in rows)
    for t in ("GENERIC", "THEFT", "VIOLENCE", "THREAT"):
        f[f"alert_{t}"] = int(t in types)
    return f


def features_cached(entry):
    """Features + alert labels for one cached sequence under the current settings."""
    an = FrameAnalyzer(entry["w"], entry["h"], 1 if len(entry["seq"]) <= 2 else CONFIRM_FRAMES, entry["name"])
    alerts = AlertManager(None, entry["name"], silent=True)
    rows_all, labels = [], set()
    for i, (fname, obj_res, pose_res) in enumerate(entry["seq"], start=1):
        rows, _, active = an.step(i, fname, obj_res, pose_res)
        rows_all.extend(rows)
        labels |= set(alerts.handle(i, rows, active, None))
    return incident_features(rows_all, an, len(entry["seq"]), labels), labels


def train_type_classifier(root, gt_path, models, out=TYPE_MODEL_PATH):
    """Random forest on incident features; honest score = leave-one-out cross-validation."""
    import joblib
    from sklearn.ensemble import RandomForestClassifier
    from sklearn.metrics import classification_report, f1_score
    from sklearn.model_selection import LeaveOneOut, cross_val_predict

    gt = pd.read_csv(gt_path)
    gt["label"] = gt["label"].astype(str).str.upper().str.strip()
    lab = dict(zip(gt["incident"].map(incident_id), gt["label"]))
    print("Caching detections...")
    entries = [e for e in (collect_detections(ps, n, models) for n, ps in unique_sequences(root)) if e]
    X, y, names = [], [], []
    for e in entries:
        key = incident_id(e["name"])
        if key not in lab:
            continue
        feats, _ = features_cached(e)
        X.append([feats[k] for k in TYPE_FEATURES])
        y.append(lab[key])
        names.append(e["name"])
    if len(set(y)) < 2 or len(y) < 8:
        return print(f"Need at least 8 labelled incidents and 2 classes (have {len(y)}).")
    X, y = np.nan_to_num(np.array(X, dtype=float)), np.array(y)
    pd.DataFrame(X, columns=TYPE_FEATURES).assign(incident=names, label=y).to_csv(
        "/kaggle/working/type_features.csv", index=False)

    clf = RandomForestClassifier(n_estimators=400, class_weight="balanced", max_features="sqrt",
                                 min_samples_leaf=2, random_state=SEED_TYPE)
    pred = cross_val_predict(clf, X, y, cv=LeaveOneOut())
    maj = pd.Series(y).value_counts()
    print(f"\n=== Learned incident-type classifier: leave-one-out on {len(y)} incidents "
          f"[profile={SENSITIVITY}, confirm={CONFIRM_FRAMES}, rel_prox={REL_PROX}] ===")
    print(f"accuracy {(pred == y).mean():.3f} | macro-F1 {f1_score(y, pred, average='macro'):.3f} | "
          f"majority-class baseline {maj.iloc[0] / len(y):.3f} ({maj.index[0]})")
    print(classification_report(y, pred, zero_division=0))
    print(pd.crosstab(pd.Series(y, name="true"), pd.Series(pred, name="pred")).to_string())
    clf.fit(X, y)
    top = sorted(zip(TYPE_FEATURES, clf.feature_importances_), key=lambda t: -t[1])[:8]
    print("top features:", [(k, round(float(v), 3)) for k, v in top])
    joblib.dump({"model": clf, "features": TYPE_FEATURES}, out)
    print(f"model saved to {out}; features saved to /kaggle/working/type_features.csv")
    print("NOTE: predictions the saved model makes on these same incidents are in-sample (optimistic); "
          "report only the leave-one-out numbers above.")


SEED_TYPE = 42


# ------------------------------------------------------------------------------
# Detection cache + parameter sweep: run YOLO once, then re-evaluate many settings in seconds
# ------------------------------------------------------------------------------
class _A:                                    # mimics tensor.cpu().numpy()
    def __init__(self, a):
        self.a = np.asarray(a)

    def cpu(self):
        return self

    def numpy(self):
        return self.a


class _Boxes:
    def __init__(self, xyxy, cls, conf, ids):
        self.xyxy, self.cls, self.conf = _A(xyxy), _A(cls), _A(conf)
        self.id = _A(ids) if ids is not None else None

    def __len__(self):
        return len(self.xyxy.a)


class _KP:
    def __init__(self, xy, conf):
        self.xy = _A(xy)
        self.conf = _A(conf) if conf is not None else None


class _Res:
    def __init__(self, boxes, keypoints=None):
        self.boxes, self.keypoints = boxes, keypoints


def snapshot(res):
    """Light copy of a YOLO result (numpy only), so many frames can be cached in memory."""
    b = res.boxes
    if b is None or len(b) == 0:
        return _Res(_Boxes(np.zeros((0, 4)), np.zeros(0), np.zeros(0), None))
    boxes = _Boxes(b.xyxy.cpu().numpy(), b.cls.cpu().numpy(), b.conf.cpu().numpy(),
                   b.id.cpu().numpy() if b.id is not None else None)
    kp, kps = getattr(res, "keypoints", None), None
    if kp is not None and kp.xy is not None:
        kps = _KP(kp.xy.cpu().numpy(), kp.conf.cpu().numpy() if kp.conf is not None else None)
    return _Res(boxes, kps)


def collect_detections(paths, name, models):
    frames = [(p, safe_read_image(p)) for p in paths]
    frames = [(p, im) for p, im in frames if im is not None]
    if len(frames) < 2:
        return None
    h, w = frames[0][1].shape[:2]
    pose_model, obj_model = models
    trackers = getattr(getattr(pose_model, "predictor", None), "trackers", None)
    if trackers:
        trackers[0].reset()
    seq = []
    for path, im in frames:
        if im.shape[:2] != (h, w):
            im = cv2.resize(im, (w, h))
        obj_res = obj_model.predict(im, classes=OBJECT_CLASSES, conf=OBJ_CONF, imgsz=IMGSZ,
                                    verbose=False, **INFER_KW)[0]
        pose_res = pose_model.track(im, tracker="bytetrack.yaml", persist=True, conf=POSE_CONF,
                                    imgsz=IMGSZ, verbose=False, **INFER_KW)[0]
        seq.append((os.path.basename(path), snapshot(obj_res), snapshot(pose_res)))
    return {"name": name, "w": w, "h": h, "seq": seq}


def evaluate_cached(entry):
    """Re-runs only the behaviour analysis on cached detections. Returns the set of labels that would alert."""
    an = FrameAnalyzer(entry["w"], entry["h"], 1 if len(entry["seq"]) <= 2 else CONFIRM_FRAMES, entry["name"])
    alerts = AlertManager(None, entry["name"], silent=True)
    labels = set()
    for i, (fname, obj_res, pose_res) in enumerate(entry["seq"], start=1):
        rows, _, active = an.step(i, fname, obj_res, pose_res)
        labels |= set(alerts.handle(i, rows, active, None))
    return labels


def repeated_splits(matrix, n_inc, n_test=11, n_rep=1000, seed=42):
    """Honest estimate: many random tune/test splits. On each, pick the best signal-required setting
    on the tune part (ties -> smaller proximity, then fewer frames) and score it on the held-out part."""
    import random
    rnd = random.Random(seed)
    cand = sorted((k for k in matrix if k[0] == "high" and k[3]), key=lambda k: (k[2], k[1]))
    base = {c: next(k for k in matrix if k[0] == "balanced" and k[1] == c) for c in (2, 1)}
    idx = list(range(n_inc))
    sel, b2, b1, picked = [], [], [], {}
    for _ in range(n_rep):
        rnd.shuffle(idx)
        test, tune = idx[:n_test], idx[n_test:]
        best = max(cand, key=lambda k: (sum(matrix[k][i] for i in tune), -k[2], -k[1]))
        picked[best] = picked.get(best, 0) + 1
        sel.append(sum(matrix[best][i] for i in test) / n_test)
        b2.append(sum(matrix[base[2]][i] for i in test) / n_test)
        b1.append(sum(matrix[base[1]][i] for i in test) / n_test)

    def stat(v):
        v = sorted(v)
        mean = sum(v) / len(v)
        sd = (sum((x - mean) ** 2 for x in v) / len(v)) ** 0.5
        return f"mean {mean:.3f} (sd {sd:.3f}, 5-95%: {v[int(.05 * len(v))]:.2f}-{v[int(.95 * len(v)) - 1]:.2f})"

    print(f"\n=== Repeated random splits: {n_inc - n_test} tune / {n_test} test, {n_rep} repetitions ===")
    print(f"selected setting, held-out detection : {stat(sel)}")
    print(f"strict baseline, 2-frame confirm     : {stat(b2)}")
    print(f"strict baseline, 1-frame confirm     : {stat(b1)}")
    top = sorted(picked.items(), key=lambda t: -t[1])[:3]
    print("most often selected (confirm, rel_prox):", [((k[1], k[2]), f"{c / n_rep:.0%}") for k, c in top])
    print("(splits overlap, so the sd understates the uncertainty of a new dataset)")


def sweep(pos_root, neg_root, models, only=None, cv=False):
    """Detection rate (and false-alert rate if normal sequences are given) for a grid of settings."""
    global SENSITIVITY, REL_PROX, CONFIRM_FRAMES, REQUIRE_SIGNAL
    print("Caching detections (YOLO runs once per frame)...")
    pos = [e for e in (collect_detections(ps, n, models) for n, ps in unique_sequences(pos_root, only)) if e]
    neg = [e for e in (collect_detections(ps, n, models) for n, ps in unique_sequences(neg_root)) if e] if neg_root else []
    if not pos:
        return print("No incident sequences found.")

    grid = [("balanced", 2, REL_PROX, True), ("balanced", 1, REL_PROX, True)]
    for confirm in (2, 1):
        for rel in (1.6, 2.4, 3.2):
            for req in (True, False):
                grid.append(("high", confirm, rel, req))

    saved = (SENSITIVITY, REL_PROX, CONFIRM_FRAMES, REQUIRE_SIGNAL)
    rows, matrix = [], {}
    try:
        for profile, confirm, rel, req in grid:
            SENSITIVITY, CONFIRM_FRAMES, REL_PROX, REQUIRE_SIGNAL = profile, confirm, rel, req
            labs = [evaluate_cached(e) for e in pos]
            hits = [bool(l) for l in labs]
            theft = sum(bool(l & THEFT_LABELS) for l in labs)
            matrix[(profile, confirm, rel, req)] = hits
            hit = sum(hits)
            row = {"profile": profile, "confirm_frames": confirm,
                   "rel_prox": rel if profile == "high" else None,
                   "require_signal": req if profile == "high" else None,
                   "detected": f"{hit}/{len(pos)}", "detection_rate": round(hit / len(pos), 3),
                   "theft_type": f"{theft}/{len(pos)}"}
            if neg:
                fa = sum(bool(evaluate_cached(e)) for e in neg)
                row.update({"false_alerts": f"{fa}/{len(neg)}", "false_alert_rate": round(fa / len(neg), 3)})
            rows.append(row)
    finally:
        SENSITIVITY, REL_PROX, CONFIRM_FRAMES, REQUIRE_SIGNAL = saved
    df = pd.DataFrame(rows)
    out = RESULTS_CSV.replace(".csv", "_sweep.csv")
    df.to_csv(out, index=False)
    print("\n=== Sweep: detection vs settings ===")
    print(df.to_string(index=False))
    if not neg:
        print("\n(no --negatives given: false-alert rates unknown, so higher detection is not yet meaningful)")
    print(f"\nSaved to {out}. Pick a row, then run with e.g. --rel-prox 2.4 --confirm 1 --no-require-signal")
    if cv:
        repeated_splits(matrix, len(pos))
    return df


def summarize(df, title, positive=True):
    n, k = len(df), int(df["alerted"].sum())
    print(f"\n=== {title} ===")
    if positive:
        print(f"Incident detection rate: {k}/{n} = {k / n:.1%}")
        th = int(df["labels"].astype(str).str.contains("THEFT|VEHICLE_SNATCHING").sum())
        print(f"Theft/snatching-type alerts: {th}/{n} = {th / n:.1%}")
        fa = df[df["alerted"] & df["first_alert_frame"].notna()]["first_alert_frame"]
        if len(fa):
            print(f"Median frame of first alert: {fa.median():.0f} (of ~{df['n_frames'].median():.0f} frames)")
        if k < n:
            print("Missed incidents by reason:")
            print(df[~df["alerted"]]["miss_reason"].value_counts().to_string())
    else:
        print(f"False-alert rate on normal sequences: {k}/{n} = {k / n:.1%}")
    return k, n


# ==============================================================================
# CLI
# ==============================================================================
def main():
    global SENSITIVITY, REL_PROX, CONFIRM_FRAMES, REQUIRE_SIGNAL, IMGSZ, TYPE_MODEL
    ap = argparse.ArgumentParser(description="Incident detection prototype with Telegram alerts")
    ap.add_argument("--dataset", help="root folder with incident image folders; runs every unique incident")
    ap.add_argument("--only", help='comma-separated incident names, e.g. "Incident 32,Incident 1"')
    ap.add_argument("--negatives", help="root folder with NORMAL (no-incident) sequences to measure false alerts")
    ap.add_argument("--profile", choices=["high", "balanced"], default="high",
                    help="high = adds the SUSPECTED_INCIDENT tier (more recall); balanced = strict rules only")
    ap.add_argument("--sweep", action="store_true",
                    help="with --dataset: cache detections once and print detection (and false-alert) rate for a grid of settings")
    ap.add_argument("--cv", action="store_true",
                    help="with --sweep: also report held-out detection over many random tune/test splits")
    ap.add_argument("--evaluate", action="store_true",
                    help="with --dataset: score alerts against your ground_truth.csv (incident,label,crime_frame)")
    ap.add_argument("--labels", default=LABELS_CSV, help="path to your labels CSV for --evaluate")
    ap.add_argument("--train-type", action="store_true",
                    help="with --dataset: train + leave-one-out evaluate the incident-type classifier on your labels")
    ap.add_argument("--type-model", default=None, help="saved classifier (type_model.joblib) to add a type guess to alerts")
    ap.add_argument("--rel-prox", type=float, default=None, help="SUSPECTED_INCIDENT proximity multiplier (default 1.6)")
    ap.add_argument("--confirm", type=int, default=None, help="consecutive frames needed to confirm an event (default 2)")
    ap.add_argument("--no-require-signal", action="store_true", help="proximity alone triggers SUSPECTED_INCIDENT")
    ap.add_argument("--imgsz", type=int, default=None, help="inference size, e.g. 1280 to find small people")
    ap.add_argument("--source", help="video file, folder of image frames, rtsp/http URL, or webcam index")
    ap.add_argument("--camera", default="Camera-1")
    ap.add_argument("--max-seconds", type=float, default=None)
    ap.add_argument("--save-video", default=None, help="write the annotated video here")
    ap.add_argument("--dry-run", action="store_true", help="never contact Telegram")
    ap.add_argument("--find-chat-id", action="store_true")
    ap.add_argument("--test", action="store_true", help="send one test message and exit")
    a = ap.parse_args()
    SENSITIVITY = a.profile
    if a.rel_prox is not None:
        REL_PROX = a.rel_prox
    if a.confirm is not None:
        CONFIRM_FRAMES = a.confirm
    if a.no_require_signal:
        REQUIRE_SIGNAL = False
    if a.imgsz:
        IMGSZ = a.imgsz
    if a.type_model:
        import joblib
        TYPE_MODEL = joblib.load(a.type_model)

    token, chat = get_secret("TELEGRAM_BOT_TOKEN"), get_secret("TELEGRAM_CHAT_ID")
    if a.find_chat_id:
        return find_chat_id(token) if token else print("Set TELEGRAM_BOT_TOKEN first.")

    notifier = None
    if not a.dry_run and token and chat:
        notifier = TelegramNotifier(token, chat)
    elif not a.dry_run:
        print("TELEGRAM_BOT_TOKEN / TELEGRAM_CHAT_ID not found: running in dry-run mode.")

    if a.test:
        if not notifier:
            return print("Cannot test: token/chat id missing.")
        notifier.send_text("Test message from the incident monitor: Telegram is connected.")
        notifier.flush()
        return print("Test message sent (check Telegram).")

    if a.dataset:
        models = load_models()
        only = [x.strip() for x in a.only.split(",")] if a.only else None
        if a.train_type:
            return train_type_classifier(a.dataset, a.labels, models)
        if a.evaluate:
            return evaluate_labels(a.dataset, a.labels, models)
        if a.sweep or a.cv:
            return sweep(a.dataset, a.negatives, models, only, cv=a.cv)
        try:
            pos = run_dataset(a.dataset, notifier, models, only)
            if pos.empty:
                return
            pos.to_csv(RESULTS_CSV, index=False)
            k, n = summarize(pos, f"Incident detection ({SENSITIVITY} profile)")
            th = int(pos["labels"].astype(str).str.contains("THEFT|VEHICLE_SNATCHING").sum())
            lines = [f"Run finished ({SENSITIVITY} profile): {k}/{n} incidents alerted, "
                     f"{th} with theft/snatching-type alerts."]
            if a.negatives:
                neg = run_dataset(a.negatives, None, models, silent=True, tag="normal sequences")
                if not neg.empty:
                    neg.to_csv(RESULTS_CSV.replace(".csv", "_negatives.csv"), index=False)
                    kf, nf = summarize(neg, "False alerts", positive=False)
                    lines.append(f"False-alert rate on {nf} normal sequences: {kf}/{nf}.")
            print(f"\nPer-incident results saved to {RESULTS_CSV}")
            if notifier:
                notifier.send_text("\n".join(lines))
        finally:
            if notifier:
                notifier.flush()
        return

    if a.source is None:
        return ap.error("--source or --dataset is required")
    if os.path.isdir(a.source):
        paths = sorted((os.path.join(r, f) for r, _, fs in os.walk(a.source) for f in fs
                        if f.lower().endswith(VALID_EXTS) and not f.startswith(".")), key=natural_sort_key)
        try:
            res = run_image_folder(paths, a.camera, notifier, load_models(), a.save_video)
            print(f"Done: alerts {res['labels'] if res and res['labels'] else 'none'}")
        finally:
            if notifier:
                notifier.flush()
        return
    run_monitor(a.source, a.camera, notifier, a.max_seconds, a.save_video)


if __name__ == "__main__":
    main()

```

# OUTPUT:

<img width="1170" height="523" alt="Incident 23_20261122_072633_BEATEN" src="https://github.com/user-attachments/assets/e725618c-0fc2-4de7-99bb-dff05a06cdc1" />

<img width="1127" height="677" alt="image" src="https://github.com/user-attachments/assets/76aba566-5f2c-45c6-b5c3-8912eeb2e8dc" />


## References
```

[1] R. Pisati, R. Astya and P. Chauhan, “A Profound Review of AI-Driven Crime Detection in CCTV Videos,” CCICT, 2024.
[2] N. Dianasari, M. Somantri and A. Triwiyatno, “Deep Learning-Based Shoplifting Detection Using YOLOv8 on CCTV Footage,” EECSI, 2025.
[3] N. Rashvand et al., “Shopformer: Transformer-Based Framework for Detecting Shoplifting via Human Pose,” CVPR Workshops, 2025.
[4] Ultralytics, YOLO11 Documentation. https://docs.ultralytics.com/
[5] OpenCV, Open Source Computer Vision Library Documentation. https://docs.opencv.org/
[6] Y. Zhang et al., “ByteTrack: Multi-Object Tracking by Associating Every Detection Box,” ECCV, 2022.
[7] Telegram, Telegram Bot API Documentation. https://core.telegram.org/bots/api
[8] “AI-Enabled Roadside Crime Detection Using Real-World CCTV Surveillance Data,” dataset README.

```

