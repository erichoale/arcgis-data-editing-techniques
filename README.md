# arcgis-data-editing-techniques

Workflow for Creating Pipeline GIS Data From As‑Builts
1. Establish a Real‑World Anchor Point (Critical Step)
You never start digitizing until you’ve locked down a verified starting coordinate.

Common anchor options (ranked by reliability)
A. Survey control point shown on the as‑built
Look for: section corners, benchmarks, control monuments, NAD83 coordinates, or a known tie.

If present → this becomes your absolute anchor.

B. A structure with a known location
Used when no survey control is shown. Examples:

Manhole with a known GIS ID

Valve box with GPS location

Meter, hydrant, or vault with verified coordinates

Tie to a building corner or parcel corner shown on the as‑built

C. The first station marker (STA 0+00)
This is acceptable only if:

The as‑built shows a tie (e.g., “STA 0+00 is 15.2’ north of parcel corner XYZ”)

Or the engineer’s plan includes a coordinate table

If STA 0+00 floats in space with no tie → you cannot trust it until you anchor it to something real.

D. Field verification / GPS
If nothing else is reliable, utilities often send a tech to GPS the first structure.

⭐ 2. Georeference the As‑Built (If It’s a PDF or CAD File)
This is where most accuracy is won or lost.

Workflow
Add the PDF or CAD file to ArcGIS Pro

Use Georeference tool

Snap control points on the as‑built to:

Parcel corners

ROW lines

Known structures

Section lines

Use at least 3–4 control points

Check RMS error (keep it low, but more importantly: visually check alignment)

Goal: The as‑built should visually match parcel geometry and known features.

⭐ 3. Identify the Pipeline Path Using Stationing
Once the as‑built is aligned, use the stationing to reconstruct the geometry.

Typical stationing workflow
Locate STA 0+00 on the as‑built

Confirm its tie to a real-world feature

Use station ticks (e.g., every 50 ft or 100 ft) to guide the alignment

Use curves, bearings, and offsets shown on the plan

Digitize the pipeline centerline following the stationing

Tools you’ll use
Trace (if following parcel/ROW edges)

Line with Direction/Length input

Curve construction tool

Parallel or Offset tools (for pipe offsets from ROW centerline)

Perpendicular tool (for tie distances)

⭐ 4. Build the Pipeline Geometry
Now you digitize the pipe using the anchored as‑built.

A. Straight segments
Use the Direction/Length construction tool:

Enter bearings from the plan

Enter distances from the stationing

B. Curves
Use the Curve construction tools:

Radius

Arc length

Delta angle

Tangent length

These are almost always shown on engineering plans.

C. Offsets
If the pipe is offset from a road centerline:

Use Offset tool

Or construct perpendiculars from the centerline to the pipe alignment

⭐ 5. QA/QC the Geometry
This is where you validate the accuracy.

Check against:
Parcel boundaries

ROW lines

Known structures (valves, manholes, hydrants)

Aerial imagery

Existing GIS data (if any)

Common QA/QC tools
Measure

Topology rules (e.g., pipe must connect to nodes)

Near tool (to check distances to known features)

Overlay tools (to ensure pipe stays within ROW or easement)

⭐ 6. Attribute the Pipeline
Typical attributes:

Diameter

Material

Install year

Stationing start/end

Depth (if available)

Pressure zone

Owner/maintainer

As‑built reference number

⭐ 7. Document the Workflow
Every utility requires documentation for legal defensibility.

Include:

Source as‑built

Control points used

RMS error

Assumptions made

Any field verification

Version of GIS data created

⭐ Common Industry Workflows (Summarized)
Industry	Typical Workflow
Water utilities	Georeference as‑built → anchor to hydrants/valves → digitize pipe → QA/QC with valves & meters
Gas utilities	Use survey control → digitize using bearings/curves → validate with GPS points → attribute MAOP/material
Public works	Align to ROW → use stationing → digitize → ensure pipe stays within easement
Engineering firms	Use CAD with real coordinates → export to GIS → adjust using parcel/ROW → deliver final geodatabase
⭐ How to Know Your Starting Point Is Correct
You verify it using multiple independent references:

Does STA 0+00 align with parcel geometry?

Does the pipe pass through structures exactly where they appear on imagery?

Do offsets match the distances shown on the plan?

Do curve radii match the as‑built?

Does the alignment stay within the easement?

If 3 or more checks agree, your anchor is defensible.
