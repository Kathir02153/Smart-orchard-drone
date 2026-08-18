# Helo Orchard — Drone System for Apple Orchard Management

Built for Smart India Hackathon 2024 (Problem Statement SIH1611) — selected in Round 2.

I led a team that designed an autonomous drone system to help apple growers in Himachal Pradesh monitor their orchards. A lot of these orchards sit on steep, hilly terrain that's genuinely hard to walk through regularly, so problems like water stress, nutrient deficiency, or early pest infestations often go unnoticed until they've already hurt the crop.

## The idea

Instead of manual inspection, the drone carries three types of cameras and flies over the orchard on its own:

- A **thermal camera** picks up temperature changes in the trees, which is a good early signal of water stress — this feeds into smarter irrigation decisions.
- A **multispectral camera** reads chlorophyll levels in the leaves, which tells you how healthy the tree is nutritionally and whether it needs fertilizer.
- A **hyperspectral camera** can pick up pesticide residue on the trees, so pest problems can be caught and treated early instead of spreading.

GPS keeps track of exactly which tree is which, so the same tree can be monitored over time instead of just getting a one-off snapshot. Everything the drone captures gets sent to a mobile app in real time, so a grower can actually see maps and reports and act on them quickly.

## How it works, roughly

1. Drone takes off and locks its GPS position
2. Cameras capture thermal, multispectral, and hyperspectral data as it flies
3. That data gets analyzed for temperature, chlorophyll, and pesticide levels
4. Results get pushed to the mobile app
5. The grower acts on whatever the data shows — water more, treat for pests, adjust fertilizer, etc.

AI/ML sits in the middle of this, turning raw sensor readings into something a farmer can actually use without needing to interpret spectral data themselves.

## Why it's useful

- Growers get a much closer, more frequent view of tree health than manual checks allow
- Pesticide use goes down because treatment becomes targeted instead of blanket spraying
- Labor costs drop since you're not sending people to check every tree by hand
- It can reach the steep, hard-to-access parts of hillside orchards that are a pain to inspect manually
- Faster detection means faster response, which usually means better yield at the end of the season

## Where it gets hard

Realistically, the biggest hurdles are cost (drones and sensors aren't cheap upfront), teaching farmers to actually operate and interpret the system, and navigating drone regulations in India. Our plan to deal with this was to lean on farmer training programs, look into government subsidies for agri-tech, and partner with existing drone/tech providers rather than building everything from scratch.

## Some of what we read while researching this

- Orchard management with small unmanned aerial vehicles: a survey of sensing and analysis approaches
- Drone-based apple detection using YOLOv7 with multi-head attention
- Coverage on how drones are already being used in orchards and vineyards elsewhere

## Team

Team name: Helo Orchard
My role: Team Lead

---
Submitted for SIH 2024, Problem Statement SIH1611. Selected in Round 2.
