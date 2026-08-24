<h1 align="center" style="color:#FF5A5F;">
  <b>Near-Earth Object Hazard Classification</b>
</h1>

The project aims to design a scientifically valid, early-warning classification system to identify **Potentially Hazardous Asteroids** (PHAs) based on early photometric and kinematic orbital telemetry.

## Input Files
- nasa_asteroids_dataset.csv

## 📝 Introduction
Every year, wide-field astronomical sky surveys record thousands of Near-Earth Objects (NEOs) passing through the inner solar system. Determining which of these bodies qualify as **Potentially Hazardous Asteroids (PHAs)** is a foundational challenge in planetary defense, where rapid initial screening dictates where ground and space-based tracking telescopes focus their observational resources.

This project implements an end-to-end, production-ready machine learning framework designed to evaluate single-epoch orbital mechanics and photometric survey data, separating harmless flyby debris from true kinetic impact threats.

## 📋 Dataset Features (Attributes)
| Attribute Field | Description |
| :--- | :--- |
| Neo Reference ID | Unique NASA JPL identification number assigned to each tracked Near-Earth Object |
| Name | Catalog designation or common astronomical name of the asteroid |
| Absolute Magnitude | Visual brightness of the asteroid at a distance of 1 AU from both the Sun and observer ($H$) |
| Est Dia in KM(min) | Estimated minimum physical diameter of the body in kilometers (assuming high albedo) |
| Est Dia in KM(max) | Estimated maximum physical diameter of the body in kilometers (assuming low albedo) |
| Est Dia in M(min) | Estimated minimum diameter expressed in meters |
| Est Dia in M(max) | Estimated maximum diameter expressed in meters |
| Est Dia in Miles(min) | Estimated minimum diameter expressed in statute miles |
| Est Dia in Miles(max) | Estimated maximum diameter expressed in statute miles |
| Est Dia in Feet(min) | Estimated minimum diameter expressed in feet |
| Est Dia in Feet(max) | Estimated maximum diameter expressed in feet |
| Close Approach Date | Epoch timestamp of the recorded close-approach observation encounter |
| Epoch Date Close Approach | Unix epoch time in milliseconds corresponding to the close encounter date |
| Relative Velocity km per sec | Relative velocity of the asteroid with respect to Earth in kilometers per second |
| Relative Velocity km per hr | Relative velocity of the asteroid with respect to Earth in kilometers per hour |
| Miles per hour | Relative velocity of the asteroid expressed in miles per hour |
| Miss Dist.(Astronomical) | Spatial distance separating the asteroid and Earth at closest approach in Astronomical Units (AU) |
| Miss Dist.(lunar) | Closest approach distance measured in Lunar Distances (LD) |
| Miss Dist.(kilometers) | Closest approach distance measured in kilometers |
| Miss Dist.(miles) | Closest approach distance measured in miles |
| Orbiting Body | Celestial body around which the close encounter occurs (Earth) |
| Orbit ID | Identifier of the specific orbital solution computation used for ephemeris evaluation |
| Orbit Determination Date | Date when the orbital parameters and trajectory were last numerically solved |
| Orbit Uncertainity | U-parameter quantifying the observational precision and uncertainty of the orbit ($0 = \text{best}, 9 = \text{worst}$) |
| Minimum Orbit Intersection | Minimum distance between the osculating orbits of the asteroid and Earth (Earth MOID) in AU |
| Jupiter Tisserand Invariant | Dynamical invariant parameter ($T_J$) used to classify comet vs. asteroid orbital families |
| Epoch Osculation | Julian Date at which the Keplerian orbital elements are mathematically defined |
| Eccentricity | Orbital elongation measure determining deviations from a circular orbit ($e \in [0, 1)$) |
| Semi Major Axis | Half of the major axis of the elliptical orbit, defining orbital scale in AU ($a$) |
| Inclination | Tilt angle of the orbital plane relative to Earth's ecliptic plane in degrees ($i$) |
| Asc Node Longitude | Angle in the ecliptic plane from the vernal equinox to the ascending node ($\Omega$) |
| Orbital Period | Sidereal duration required for the asteroid to complete one full revolution around the Sun in Earth days |
| Perihelion Distance | Distance from the Sun at the closest point along the elliptical trajectory in AU ($q$) |
| Perihelion Arg | Angular orientation of the perihelion point relative to the ascending node in degrees ($\omega$) |
| Aphelion Dist | Distance from the Sun at the furthest point along the elliptical trajectory in AU ($Q$) |
| Perihelion Time | Julian Date at which the body reaches perihelion passage |
| Mean Anomaly | Angular distance of the body from perihelion if moving at a constant mean speed ($M$) |
| Mean Motion | Average angular speed of the body along its orbit in degrees per day ($n$) |
| Equinox | Standard astronomical reference coordinate epoch (J2000) |
| Hazardous | Target classification label ($1 = \text{Potentially Hazardous Asteroid [PHA]}, 0 = \text{Safe}$) |

---

## 🔍 Initial Data Discovery & Quality Assessment

### 1. Dataset Dimensions & Completeness
* **Observation Count:** 4,687 unique Near-Earth Object (NEO) records.
* **Feature Count:** 40 raw attribute columns encompassing orbital mechanics, physical proxies, trajectory solutions, and target labels.
* **Missing Value Profile:** 0 missing or null values detected across all 40 features, indicating complete registry records without the need for imputation.
* **Duplicate Rows:** 0 exact duplicate records present in the raw catalog.

### 2. Primary Feature Subsystems
* **Orbital Mechanics & Osculation:** `Semi Major Axis`, `Eccentricity`, `Inclination`, `Asc Node Longitude`, `Perihelion Distance`, `Aphelion Dist`, `Orbital Period`, `Mean Anomaly`, and `Mean Motion`.
* **Photometric & Physical Scale:** `Absolute Magnitude` ($H$) along with multi-unit diameter bounds (`Est Dia in KM`, `M`, `Miles`, `Feet` [min/max]).
* **Close-Approach Flyby Dynamics:** `Relative Velocity` (km/s, km/h, mph), `Miss Distance` (AU, LD, km, miles), and `Minimum Orbit Intersection` (Earth MOID).
* **Tracking & Determination:** `Orbit Uncertainity` (U-parameter $0$–$9$), `Orbit ID`, `Orbit Determination Date`, and `Epoch Osculation`.

### 3. Key Data Quality Findings & Cleaning Directives
* **Multi-Unit Redundancies:** Several physical attributes are duplicated across different measurement units (e.g., diameter provided in kilometers, meters, miles, and feet; velocity in km/s, km/h, and mph; miss distance in AU, lunar distance, km, and miles). These introduce perfect collinearity ($r = 1.0$) and must be pruned down to a single canonical metric unit (AU, km, km/s).
* **Constant Columns:** Features such as `Orbiting Body` (`Earth`) and `Equinox` (`J2000`) contain single unique scalar values across all rows, offering zero predictive variance and requiring immediate dropped status.
* **Identifiers:** Metadata features (`Neo Reference ID`, `Name`, `Orbit ID`, and specific calendar timestamps) serve as identity information and must be excluded from feature representations to avoid arbitrary memorization.
* **Class Imbalance Baseline:** The target variable `Hazardous` reflects an imbalanced distribution (~84% Safe / Class 0 vs. ~16% Hazardous / Class 1), setting the technical requirement for PR-AUC optimization over standard accuracy.

---

## 🎯 Project Conclusion

### 1. Mission Impact
* **Context:** NASA and international planetary defense initiatives track thousands of Near-Earth Objects (NEOs) from single-epoch sky surveys, requiring rapid automated triage to identify true Potentially Hazardous Asteroids (PHAs).
* **Objective Achieved:** Developed an end-to-end, domain-engineered machine learning pipeline that accurately separates harmless flyby debris from genuine kinetic impact threats.

### 2. Core Methodology & Modeling Highlights
* **Domain Feature Engineering:** Extracted kinematic interaction features including Earth orbital corridor cross-sections, perihelion radial bounds, and energy invariants while eliminating direct proxy leakage from single-variable shortcuts.
* **Leakage-Free Validation:** Evaluated linear baselines, Random Forests, XGBoost, and LightGBM across Stratified 5-Fold Cross-Validation, benchmarking strictly against **PR-AUC (Precision-Recall Area Under Curve)**.
* **Top Architecture:** **LightGBM Classifier**, which achieved a **Holdout PR-AUC of 0.9229**, effectively mapping the non-linear multi-variable orbital boundaries governing close-approach risks.

### 3. Safety-Critical Operational Deployment
Standard $0.50$ decision thresholds fail in planetary defense due to the asymmetric cost of false negatives (missed impactors). The deployed pipeline provides calibrated operational modes:

| Operational Mode | Decision Cutoff (T) | Hazard Recall | Operational Focus |
| :--- | :---: | :---: | :--- |
| **Early Warning Frontline** | $T = 0.0151$ | **96.03%** (145/151) | Eliminates planetary blind spots as an automated safety filter. |
| **Screening & Follow-Up** | $T = 0.0552$ | **90.07%** (136/151) | Maximizes precision (74.73%) to preserve secondary telescope tracking resources. |

### 4. Future Directions & Scalability
* **Multi-Epoch Perturbation Modeling:** Integrate N-body gravitational perturbations from Jupiter and the Sun to evolve static Keplerian elements over decadal time horizons.
* **Infrared Survey Ingestion:** Incorporate thermal infrared data (e.g., NEOWISE/NEO Surveyor) for direct albedo measurement, refining physical diameter estimates around the critical $H \approx 22.0$ boundary.
* **Standalone Inference Packaging:** The pipeline is encapsulated in a self-contained `.joblib` artifact containing the trained booster, schema validator, and active operational cutoff for zero-downtime integration into sky survey data feeds.
