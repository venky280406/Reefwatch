# Reefwatch

Reefwatch is a full-stack React + Express + MongoDB Atlas application for exploring global marine microplastics observations, coral reef habitats, community-uploaded geotagged coral photos, AI-assisted coral species/bleaching/plastic scanning, a searchable stony coral catalog, verified benthic density surveys, and regional research PDF reports.

> **Data integrity:** The NOAA NCEI microplastics feed consists of archived field observations fetched live from NOAA's ArcGIS FeatureServer (Accession `0306475`, 22,530 records), not real-time sensors. Different marine settings, collection methods, and measurement units are not directly comparable. All active modules use real public scientific APIs or verified MongoDB datasets—no illustrative or demo fallback data is used.

---

## 1. Features & Routes

| Browser route | Feature | Data Source |
|---|---|---|
| `/` | Home page with dataset overview and feature cards | Navigation & summary |
| `/dashboard` | Multi-layer interactive Leaflet map: NOAA NCEI microplastics hotspots/clusters, toggleable UNEP-WCMC coral reef polygons (with <=50 km near-reef high-pollution highlight), clustered community coral photos, OBIS species occurrence overlay, and geolocated AI scan markers with result popups | Live-paged NOAA NCEI ArcGIS + UNEP-WCMC ArcGIS + MongoDB (`CommunityCoral`, `SpeciesDetection`) + OBIS v3 |
| `/species` | Search-only coral species catalog (Order *Scleractinia*) with family/genus filters, keyboard navigation, and pagination | MongoDB `species` (8,788 GBIF species) + WoRMS / OBIS / GBIF |
| `/species/:aphiaId` | Species detail view: WoRMS taxonomy, up to 6 open-licensed photos with credits/licenses, Wikipedia description, OBIS occurrence map, and "View on global map" link | WoRMS, OBIS v3, GBIF v1, iNaturalist v1, Wikipedia REST (cached 30 days in `species_media`) |
| `/scanner` | Protected AI Coral Scanner with species classification, optional local-CPU bleaching & plastic analysis, geolocation, depth, and water temperature | Hugging Face Inference Endpoint (`efficientnet_b0`) / Gradio Space + optional `server/local-inference/` + Cloudinary + MongoDB `SpeciesDetection` |
| `/report-coral` | Protected geotagged coral photo upload (EXIF GPS/date extraction via `exifr`, client-side EXIF stripping, browser geolocation, draggable mini-map, species autocomplete) | Stored in MongoDB `CommunityCoral` (or optional Cloudinary) |
| `/reports/density` | Reef benthic density report: 4 summary stat cards, density thresholds, searchable/sortable/paginated table, CSV export, and admin-only CSV upload | Verified NOAA NCCOS NCRMP ERDDAP surveys in MongoDB `reef_surveys` |
| `/reports/research` | Protected regional research report generator (region/site/bbox selection, multi-source metrics, bar charts, `pdfkit` PDF export, saved report management) | Live synthesis from NOAA NCEI, `reef_surveys`, `CommunityCoral`, OBIS, and NOAA Coral Reef Watch |
| `/login`, `/register`, `/forgot-password`, `/reset-password` | JWT authentication + secure HTTPS password reset (`Referrer-Policy: no-referrer`, SHA-256 TTL tokens, `tokenVersion` session revocation) | MongoDB `users` & `password_reset_tokens` + Brevo/Resend HTTPS API |

---

## 2. Architecture & Project Structure

```text
Reefwatch/
├── .github/workflows/ci.yml   # CI: demo-data check, client build, server syntax check
├── render.yaml                # Render Blueprint for Express API (rootDir: server)
├── scripts/check-no-demo-data.js
├── docs/Project_Report.pdf    # Academic project report
├── client/                    # React 18 + Vite 5 + Tailwind CSS + Leaflet frontend (Vercel)
│   ├── vercel.json            # Rewrites /api/* -> Render backend & /* -> /index.html
│   └── src/
│       ├── api/               # Axios client & endpoint wrappers
│       ├── components/        # Navbar, ProtectedRoute, MarineMapView, CoralReefLayer, etc.
│       ├── context/           # AuthContext
│       ├── pages/             # Route pages (Dashboard, Species, Scanner, Reports, Auth)
│       └── routes/            # AppRoutes.jsx
└── server/                    # Node.js (>=20) + Express 4 CommonJS API (Render)
    ├── server.js              # Entry point (0.0.0.0:$PORT, CORS, /health, 10 route mounts)
    ├── config/                # db.js (MongoDB Atlas), cloudinary.js, hfconfig.js
    ├── controllers/           # Route handlers (pollution, reefs, communityCoral, species, density, report, detection, auth)
    ├── huggingface-endpoint/  # PyTorch EfficientNet-B0 inference handler (handler.py)
    ├── huggingface-spaces/    # Plastic detector Space app (plastic-detector/app.py)
    ├── local-inference/       # Optional local-CPU bleaching & plastic inference worker (localAiService.js, worker.py)
    ├── lib/                   # mailer.js (Brevo & Resend HTTPS email adapter)
    ├── middleware/            # authmiddleware.js, uploadmiddleware.js, errormiddleware.js, validationmiddleware.js
    ├── models/                # Mongoose schemas (User, PasswordResetToken, ReefSurvey, CommunityCoral, Species, SpeciesMedia, SpeciesDetection, Report)
    ├── routes/                # Express routers (/api/auth, /pollution, /reefs, /community-corals, /species, /detections, /density, /reports, /users, /coral)
    ├── scripts/               # sync-species.js, ingest-reef-surveys.js, report-missing-photos.js
    ├── services/              # speciesDetectionService.js, huggingFaceService.js
    └── tests/                 # Node test runner suite (npm test)
```

---

## 3. Setup & Configuration

### Email Setup (for Forgot / Reset Password on Render)

> **Important:** Render free web services block outbound SMTP ports (`25`, `465`, `587`). Reefwatch sends transactional email over **HTTPS (port 443)** via **Brevo** or **Resend** (`server/lib/mailer.js`).

1. Create a free account at [brevo.com](https://www.brevo.com) (`EMAIL_PROVIDER=brevo`) or [resend.com](https://resend.com) (`EMAIL_PROVIDER=resend`).
2. Verify your sender email or domain (SPF/DKIM) in the provider dashboard to prevent spam-folder deliverability issues.
3. Generate an API key and set these Render environment variables:
   - `EMAIL_PROVIDER` (`brevo` or `resend`)
   - `EMAIL_API_KEY`
   - `EMAIL_FROM` (verified sender address)
   - `EMAIL_FROM_NAME` (`Reefwatch`)
   - `FRONTEND_URL` (`https://reefwatch-self.vercel.app` — production Vercel URL)
4. In local development (`NODE_ENV !== 'production'`) with no `EMAIL_API_KEY` set, the reset link is logged to the server console.

### Data Ingestion & Maintenance Scripts

Run from `server/` (requires `MONGO_URI` in `server/.env`):

- **Sync Stony Coral Species (8,788 GBIF Scleractinia species):**
  ```bash
  node scripts/sync-species.js
  ```
- **Ingest NOAA NCCOS NCRMP Benthic Surveys (`reef_surveys`):**
  ```bash
  node scripts/ingest-reef-surveys.js
  ```
  - Maps `HARD CORALS` + `HYDROCORALS` -> `coralCoverPct`, `ALGAE` -> `algaePct`, `GORGONIANS` + `SPONGES` + `SEAGRASSES` + `OTHER INVERTEBRATES` -> `otherPct`, and `sandRubblePct` -> `null` (displayed as `-`).
  - `densityClass` thresholds (configurable via `DENSITY_DENSE_MIN_PCT=30`, `DENSITY_MODERATE_MIN_PCT=10`): `Dense` (>=30%), `Moderate` (10–29.9%), `Sparse` (<10%).
- **Report Species Missing Photos:**
  ```bash
  node scripts/report-missing-photos.js
  ```

---

## 4. Run Locally

Use Node.js >= 20 and npm. Start the backend and frontend in separate terminals:

**Backend (`server/`):**
```bash
cd server
npm install
cp .env.example .env
# Fill in MONGO_URI, JWT_SECRET, HF_API_TOKEN, and optional Cloudinary/Email keys
# See server/local-inference/README.md to enable optional local-CPU bleaching/plastic analysis
npm run dev
```
Run backend tests with `npm test` from `server/`.

**Frontend (`client/`):**
```bash
cd client
npm install
cp .env.example .env
# Set VITE_API_BASE_URL=http://localhost:5000/api
npm run dev
```

---

## 5. Deployment

### Backend (Render)
Deploy using `render.yaml` (`rootDir: server`, `buildCommand: npm install`, `startCommand: npm start`, `healthCheckPath: /health`). Configure all variables from `server/.env.example` in the Render dashboard and allow `0.0.0.0/0` in MongoDB Atlas Network Access.

### Frontend (Vercel)
Set the Vercel Root Directory to `client/`. `client/vercel.json` proxies `/api/:path*` to `https://reefwatch-1.onrender.com/api/:path*` and routes SPA paths to `/index.html`. Set `VITE_API_BASE_URL` in Vercel (Production & Preview) if pointing to a custom backend URL.

---

## 6. Data Sources & Attributions

- **NOAA NCEI Marine Microplastics** — Global Marine Microplastics Harmonized Database (Accession [0306475](https://www.ncei.noaa.gov/archive/accession/NCEI-Marine-Microplastics), [portal](https://www.ncei.noaa.gov/products/microplastics))
- **NOAA NCCOS NCRMP** — Benthic Cover Surveys ([ERDDAP Dataset](https://www.ncei.noaa.gov/erddap/tabledap/NCCOS_Benthic_Surveys_BioticQuadMeans_Caribbean_Gulf_of_Mexico.html))
- **NOAA Coral Reef Watch** — Satellite Thermal Stress ([ERDDAP NOAA_DHW](https://coastwatch.pfeg.noaa.gov/erddap/info/NOAA_DHW/index.html))
- **UNEP-WCMC, WorldFish Centre, WRI, TNC** — Global Distribution of Coral Reefs ([data.unep-wcmc.org/datasets/1](https://data.unep-wcmc.org/datasets/1))
- **WoRMS**, **OBIS v3**, **GBIF v1**, **iNaturalist v1**, **Wikipedia REST v1** — Coral taxonomy, occurrences, descriptions, and open-licensed media
- **Basemap** — Esri World Ocean Base, CARTO, Garmin, GEBCO, NOAA NGDC & OpenStreetMap contributors
