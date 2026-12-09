# RoadScan-Capstone
Automated Road Quality Detection and Reporting System — a university capstone project.
Road Scan is an AI system that helps find potholes and cracks on Saudi roads. Per the project presentation, dash cams on authority vehicles feed a YOLOv5-based detection model, the system stores the detections, and it shares clear reports with the authorities so they can fix problems faster without waiting for public complaints.
This repository is shared for educational purposes. It contains the project presentation, dataset research notes, AI model training outputs, and the frontend prototype pages.
Repository structure
```
.
├── docs/
│   ├── Final\_Road\_Scan\_\_Spring\_\_redacted.pptx   Final project presentation
│   └── AI Datasets\_redacted.docx                Dataset research notes
├── frontend/
│   └── Fronted\_V1/                              Dashboard prototype (3 HTML pages + images)
└── ai-model/
    ├── AI Model/                                Training run 1 (YOLOv5s)
    └── runs/detect/                             Training run 2 (Ultralytics) and prediction output
```
Folder	What it contains
`docs/`	The final presentation (problem, research, requirements, design, testing, limitations, references) and the notes on candidate datasets and research papers.
`frontend/Fronted\_V1/`	`dashboard.html`, `reports.html`, `settings.html` (HTML and CSS, no scripts; they show sample report entries) and screenshots/images of the interface.
`ai-model/AI Model/`	Output of a YOLOv5s training run (50 epochs, batch size 32, image size 640, per `opt.yaml`): `weights/` (`best.pt`, `last.pt`), `results.csv`, performance curves, confusion matrix, label and sample-batch images, hyperparameters and a TensorBoard event log.
`ai-model/runs/detect/train3/`	Output of an Ultralytics training run (starting from `yolov5nu.pt`, 100 epochs, batch size 16, image size 640, per `args.yaml`): `weights/`, `results.csv`, curves, confusion matrices, label and sample-batch images.
`ai-model/runs/detect/train/` and `train2/`	Earlier runs with the same settings. `train/` has its config, label images, sample batches and event log; `train2/` has only its config. No weights were saved for either.
`ai-model/runs/detect/predict/`	Images produced by a prediction run (164 files).
Where to start
Read the presentation in `docs/` for the project's purpose, research, design and results.
See `docs/AI Datasets\_redacted.docx` for the dataset research behind the AI model.
Browse `ai-model/` for the training outputs, then `frontend/Fronted\_V1/` for the interface prototype (open `dashboard.html` in a browser).

What is not included
The presentation also describes parts of the system that are not part of this repository: the Django/SQLite backend and REST API, the dash cam / IoT code, training notebooks, the image datasets used for training, and the GPS coordinates file.
Notes on the published materials
Redacted documents. To protect privacy, the presentation and the dataset notes in `docs/` are copies with identifying details removed: surnames, the university logo, a link to a private Google Drive video, and, in the dataset notes, an image of another team's research poster. Nothing else was changed.
All other files are published exactly as provided. `CHECKSUMS.sha256` lists a SHA-256 hash of every file in this repository.
Known quirks, left as-is: `frontend/Fronted\_V1/reports.html` references an image (`roadhazard.jfif`) that was not part of the files provided, so those thumbnails will not display.
Use of this material
This work remains the work of the project team. It is shared for educational purposes, and you are welcome to use it for learning purposes. Third-party materials referenced or used by the project (public datasets, Ultralytics YOLO software and the model weights derived from it, research papers) belong to their respective owners and remain subject to their own licenses.

AI assistance
AI assistance was used solely to organize the existing project files, prepare the GitHub repository structure, and create navigational documentation. The original project code, analysis, findings, and supporting materials have been preserved without modification as part of this process.
