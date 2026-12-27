<p align="center"><img src="https://raw.githubusercontent.com/mamun01eee/mamun01eee/main/assets/banner.svg" width="100%" alt="Abdullah Al Mamun: Power Sector and Industrial Electrical"/></p>

![Solar Street Light cover](cover.png)

# Solar Street Light

By [Abdullah Al Mamun](https://github.com/mamun01eee), Meherpur, Bangladesh. Live interactive diagrams: [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Solar Street Light diagram](diagrams/solar-street-light.svg)

## Overview

A complete off-grid light: PV panel charges a battery through a controller by day, the LED lamp runs dusk-to-dawn at night, pole earthed and protected.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- |
| PV Panel | GENERATION | Panel sized for nightly load plus cloudy-day autonomy, tilted and facing the sun path. |
| Charge Controller | CONTROL | MPPT controller charges efficiently and switches the lamp on at dusk, off at dawn. |
| Battery | STORAGE | Battery stores daytime energy; depth of discharge limited to protect life. |
| LED Lamp | LOAD | LED luminaire chosen by lux requirement, not just watts. |
| Pole & Earthing | STRUCTURE | Pole foundation, cable protection and earthing against lightning and faults. |

## Sequence and checks

- **Sizing:** nightly watt-hours first, then panel and battery with autonomy days.
- **Protection:** fuse at battery, surge protection on panel and lamp lines.
- **Maintenance:** panel cleaning and battery health check keep output up.

**Tags:** Solar, Street lighting, Off-grid

## Safety checks

- Isolate and prove dead before working on any live equipment.
- Verify ratings, protection settings and earthing before energising.
- Label every feeder and control wire so faults can be traced safely.

## Related

- All electrical projects: https://github.com/mamun01eee/electrical-projects
- Live portfolio: https://mamun01eee.github.io/abdullah-al-mamun-portfolio/
- GitHub profile: https://github.com/mamun01eee
- LinkedIn: https://www.linkedin.com/in/mamun01eee/
- Email: mamun01eee@gmail.com
