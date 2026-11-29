# LotSpotter

Real-time parking vacancy detection and reservation. This was our Kennesaw State University senior capstone (UC-492), shown with live hardware at the KSU Computing Showcase in Fall 2023.

## What it does
Raspberry Pi camera units watch a parking lot. OpenCV on each device detects which spaces are occupied and pushes the state to AWS. A mobile app shows live availability so a driver can pick and reserve an open space before arriving.

```
Raspberry Pi + camera ──(OpenCV occupancy)──▶ AWS Lambda (Boto3) ──▶ DynamoDB
                                                    ▲
React Native app / web client ──HTTPS──▶ API Gateway ┘   (read live occupancy)
```

## Team and contributions
Five-person team, advised by Prof. Yan Huang (KSU Software Engineering).

| Member | Main contribution |
|---|---|
| Julian Yankah | Team lead. AWS backend: Lambda functions (Python/Boto3), API Gateway, DynamoDB data model for lot and space occupancy |
| Henrry Pham | Web client in this repository (HTML/CSS/JS), including the lot view that reads occupancy from the API |
| Tripp Greene, Ghislain Dongbou Temgoua, Jonathan Perry | OpenCV detection, React Native app, and hardware |

## What is in this repository
This repo holds the **web client** from the capstone (Oct–Nov 2023). `lot.js` calls the project's API Gateway endpoint to fetch live space status.

The Raspberry Pi detection code, the Lambda source, and the React Native app lived outside this repository and are **not included**. The original backend has been decommissioned: the API endpoint now returns HTTP 500, so the lot view shows no live data.

### Run the web client
Open `index.html` in a browser, or serve the folder:
```bash
python -m http.server 8000   # then visit http://localhost:8000
```

## Limitations
- Built as a capstone prototype for a single test lot. It was not hardened for production (auth, multi-lot scale, model evaluation).
- We did not collect formal accuracy, precision, or latency measurements, so none are claimed here.

## Next steps we identified
- Accessibility: voice assistance and screen-reader support
- Entrance/exit car counting as a cheaper alternative to per-space vision when a lot is full
