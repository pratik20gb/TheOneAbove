# TheOneAbove

**Discover what's moving above you.**

TheOneAbove is a satellite tracker in development. Its first goal is to predict where the International Space Station is at a given time and show that position on a 3D Earth.

[Explore the orbit](#one-lap-around-earth) · [Read the data](#reading-an-iss-record) · [Check your understanding](#quick-recall) · [Backend design](#backend-design)

![The gold ISS moves around Earth. Its white ground point travels between the green northern limit and blue southern limit.](docs/images/ISS-Orbit.gif)

**Watch the white dot.** It marks the point on Earth directly below the ISS. The gold dot above it represents the station. The dashed arc goes behind Earth.

The illustrations use a spherical Earth, exaggerated height and accelerated time. They explain the geometry and use illustrative positions.

### Try the interactive diagrams

After downloading or cloning this repository, open either file directly in a browser. Both run offline without Java or Node.js. GitHub shows the HTML source.

- [ISS orbit](docs/demos/ISS-Orbit.html) — Pause at **51.6° N** and rotate the view. The ring can look like a straight line when you see it edge-on.
- [Coordinates](docs/demos/Coordinates.html) — Switch between **Delhi · 400 km** and **Delhi · 800 km**. Watch which numbers change.

## One lap around Earth

Gravity pulls the ISS toward Earth while its sideways speed carries it forward. As it falls, Earth's surface curves away beneath it. That continuous free fall is an **orbit**.

The **ground track** is the path traced by the white dot. Earth rotates under the orbit, so the station can finish a lap over a different city.

![The ISS crosses the equator, reaches its northern limit, crosses again and reaches its southern limit before completing a lap.](docs/images/ISS-Latitude.png)

The left view looks along the orbit's edge. The right graph plots latitude against progress through a lap. Follow the graph from left to right.

| Approximate time | Latitude | What happens |
| --- | --- | --- |
| 0 min | 0° | Crosses the equator heading north |
| 23 min | +51.6° | Reaches the northern limit |
| 46 min | 0° | Crosses the equator heading south |
| 70 min | −51.6° | Reaches the southern limit |
| 93 min | 0° | Crosses north again |

**Inclination** measures how far the orbital plane tilts relative to the equatorial plane. Imagine a flat sheet containing the orbit and another passing through the equator. The angle between them explains the ISS's approximate latitude limits.

> Delhi and London lie within this band. Oslo lies outside it. A satellite can still appear in your sky even when its ground track misses your city. Seeing it also depends on lighting and viewing conditions.

## Three coordinates, one position

![Latitude is measured north or south of the equator, longitude east or west of Greenwich, and altitude above the reference surface.](docs/images/Coordinates.png)

| Coordinate | What it tells you | Example |
| --- | --- | --- |
| Latitude | How far north or south of the equator | 28.61° N |
| Longitude | How far east or west of the prime meridian through Greenwich | 77.20° E |
| Altitude | Height above the chosen Earth reference surface | 400 km |

Imagine two satellites directly above Delhi at the same instant. One is 400 km high and the other is 800 km high. Their latitude and longitude match. Their vertical separation is 400 km.

**Memory cue** — Latitude aur longitude se ground point milta hai. Altitude se pata chalta hai satellite uske kitna upar hai.

## Reading an ISS record

This excerpt from a [CelesTrak ISS record](https://celestrak.org/NORAD/elements/gp.php?CATNR=25544&FORMAT=JSON) is a historical example. The live link can return newer values.

```json
{
  "OBJECT_NAME": "ISS (ZARYA)",
  "NORAD_CAT_ID": 25544,
  "EPOCH": "2026-12-22T09:56:42.432864",
  "MEAN_MOTION": 15.49955939,
  "ECCENTRICITY": 0.0006733,
  "INCLINATION": 51.6325,
  "RA_OF_ASC_NODE": 88.4731,
  "ARG_OF_PERICENTER": 155.109,
  "MEAN_ANOMALY": 205.0224
}
```

The **NORAD catalog ID** identifies the object. The **epoch** gives the reference time for the orbital values. CelesTrak uses UTC, the common time standard. For Indian Standard Time, add 5 hours 30 minutes.

### Six orbital parameters

| Field | Question it answers | Reading this example |
| --- | --- | --- |
| `MEAN_MOTION` | How frequently does it orbit? | About 15.5 laps per day |
| `ECCENTRICITY` | How stretched is the ellipse? | Almost circular, since the value is close to zero |
| `INCLINATION` | How tilted is the orbit? | About 51.6° relative to the equator |
| `RA_OF_ASC_NODE` | Which direction marks the northbound crossing? | 88.47° from the reference direction in space |
| `ARG_OF_PERICENTER` | Where is the closest approach within the orbital plane? | 155.11° along the orbit from the northbound crossing |
| `MEAN_ANOMALY` | How far through the cycle is the satellite at the epoch? | About 57% of a cycle in the uniform-motion model |

### Orbital period and mean anomaly

An **orbital period** is the time for one lap. A day has 1,440 minutes, so the sample gives approximately `1440 ÷ 15.49955939 ≈ 92.91 minutes`.

**Mean anomaly** is a clock expressed as an angle. One cycle spans 360°. In an ideal elliptical orbit, the satellite moves faster near **perigee** (closest to Earth) and slower near **apogee** (farthest away). **True anomaly** measures the actual angle from perigee as seen from Earth's centre.

| Mean anomaly | Time into a 100-minute orbit | Meaning |
| --- | --- | --- |
| 0° | 0 min | Perigee |
| 90° | 25 min | A quarter of the period has elapsed |
| 180° | 50 min | Apogee |
| 270° | 75 min | Three quarters of the period have elapsed |

<details>
<summary><strong>RAAN — rotate the whole orbital plane</strong></summary>

The **ascending node** is where the satellite crosses the equatorial plane from south to north. **Right ascension of the ascending node (RAAN)** measures the angle in the equatorial plane from a reference direction in space to that crossing. Longitude uses a reference that rotates with Earth.

![Looking down from the North Pole, the orange ascending node rotates away from the grey reference direction while the inclination stays fixed.](docs/images/RAAN.gif)

Watch the orange marker. Two orbits can have identical tilt and reach the same latitude limits while their northbound crossings point in different directions.

</details>

<details>
<summary><strong>Argument of perigee — turn the ellipse within its plane</strong></summary>

Now look straight at the orbital plane. Keep the direction of the orange line fixed. Measure from that line to the green closest point in the direction of travel.

![The ellipse turns within a fixed plane. Gold marks the ascending node and green marks perigee.](docs/images/Perigee.gif)

At 0°, the ascending node and perigee coincide. In a perfectly circular orbit all points are equally close, so there is no unique perigee. The animation exaggerates the eccentricity to make this angle clear.

</details>

## Quick recall

<details>
<summary>Why does a 90-minute orbit finish above a different place?</summary>

Earth turns approximately 22.5° in 90 minutes. Ek lap complete hua, lekin neeche Earth bhi rotate ho gayi.

</details>

<details>
<summary>Which values change between Delhi at 400 km and Delhi at 800 km?</summary>

Only altitude changes. The vertical separation is 400 km. Moving from above Delhi to above Mumbai at a constant height changes both latitude and longitude.

</details>

<details>
<summary>What is the difference between inclination, RAAN and argument of perigee?</summary>

Inclination = ring kitni tilted hai. RAAN = northbound crossing kis direction mein hai. Argument of perigee = us crossing se orbit ke closest point tak kitna angle hai.

</details>

<details>
<summary>Why store the epoch if we already know the orbital period?</summary>

The period tells us how long one lap takes. The epoch anchors the orbital data to a particular instant. If 45 minutes have passed since the epoch in a 90-minute orbit, mean anomaly has advanced by approximately 180° from its value at the epoch.

</details>

## Backend design

The planned backend will refresh orbital data periodically and calculate positions locally. **Orbital propagation** means using a model to estimate a satellite's position at a requested time from a known orbit.

```mermaid
flowchart TD
    A[CelesTrak orbital data] --> B[Validate and save locally]
    B --> C[Orekit orbit calculation]
    D[Requested UTC time] --> C
    C --> E[Convert to Earth coordinates]
    E --> F[Spring Boot REST API]
    F --> G[React and Three.js globe]
```

A saved record lets calculations continue during a short data outage. Predictions become less reliable as the record ages, particularly after manoeuvres. The design calls for showing the orbital epoch alongside the prediction time so viewers can judge freshness.

**Planned stack** — Java 25, Maven, Spring Boot, Orekit, React, TypeScript and Three.js.

## Further reading

- [CelesTrak orbital data formats](https://celestrak.org/NORAD/documentation/gp-data-formats.php)
- [Orekit](https://www.orekit.org/)
- [Spring guide to building a REST service](https://spring.io/guides/gs/rest-service/)

*Map outlines in the interactive orbit demo are simplified from Natural Earth via QGIS.*
