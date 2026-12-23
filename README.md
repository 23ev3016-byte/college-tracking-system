# Campus Tracker 🗺️📍

> **Older version.** This is the first prototype, kept for history. It has no login, so do not run it on a public address. The current project, with login, visitor pass, Android app and 3D tour, is in **[campus-digital-twin](https://github.com/23ev3016-byte/campus-digital-twin)**.

**A live campus map that tracks objects by GPS in real time, lets you upload photos from your phone, and identifies what's in them with AI.**

<!-- DEMO GIF: record 10–15s of the map with moving markers and a photo being identified, save as docs/demo.gif, then uncomment the line below -->
<!-- <p align="center"><img src="docs/demo.gif" alt="Campus Tracker demo" width="720"></p> -->

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000?style=flat-square&logo=flask&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)
![YOLO11](https://img.shields.io/badge/YOLO11-111F68?style=flat-square&logo=ultralytics&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

---

## ✨ Features
- **Live GPS tracking** — each phone becomes an anonymous moving marker with a trail; the map refreshes every second
- **Accuracy filter** — readings worse than 20 m are ignored, so markers don't jump around
- **Satellite campus map** with key buildings (Academic Block, Cafeteria, Dining Hall, Hostels) marked
- **Photo upload from the phone camera**, tagged with GPS coordinates (JPG, PNG, WEBP, GIF, HEIC, up to 12 MB)
- **AI identification** — every photo goes through **YOLO11** object detection and a **Gemini** description; if one fails, the other still answers
- **Photo feed** showing each upload with its location, time and AI result

---

## 🧠 How it works
```
Phone browser ──(GPS every second)──► POST /update-location ──► Flask (in-memory store)
Map page      ◄──(poll every 1 s)──── GET  /locations
Phone camera  ──(photo + GPS)───────► POST /upload-photo ──► saved + JSON index
                                      POST /identify ──► YOLO11 + Gemini ──► result saved
Map page      ◄───────────────────── GET  /photos-feed
```

## 🛠️ Tech stack
| Layer | Tools |
|---|---|
| Backend | Python, Flask |
| Map | Leaflet + Esri World Imagery |
| AI | Ultralytics YOLO11 (`yolo11n`), Google Gemini |
| Images | Pillow |

---

## ⚡ Setup
```bash
git clone https://github.com/23ev3016-byte/college-tracking-system.git
cd college-tracking-system
pip install -r requirements.txt
# Windows: set GEMINI_API_KEY=your_key   |   Mac/Linux: export GEMINI_API_KEY=your_key
python app.py
```
Open the printed address on your laptop, and on a phone connected to the same Wi-Fi. Browsers only share GPS over HTTPS or `localhost`, so for phones use a tunnel such as ngrok.

## 📡 API
| Method | Endpoint | What it does |
|---|---|---|
| `POST` | `/update-location` | Send a GPS reading for an object |
| `GET` | `/locations` | Latest position of every object |
| `POST` | `/upload-photo` | Upload a photo with coordinates |
| `POST` | `/identify` | Run YOLO11 + Gemini on a photo |
| `GET` | `/photos-feed` | All uploaded photos with results |

---

## 🔗 Part of a bigger system
This map is one piece of my campus digital twin, together with an Android object-measuring app (YOLO-seg + ARCore) and **[CampusTwin](https://github.com/23ev3016-byte/campus-tour)**, the 3D campus in Unity.

## 🗺️ Roadmap
- [x] Live GPS tracking + photo upload + AI identification
- [ ] Save locations in a database instead of memory
- [ ] Admin view of visitor paths
- [ ] Send identified objects to the 3D CampusTwin

## 👨‍💻 Author
**Manas Mishra** · B.Tech Electrical Engineering (EV), RGIPT · [GitHub](https://github.com/23ev3016-byte)
