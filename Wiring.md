<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
</head>
<body>

<h1>FTC Wiring Guide — Elite Competitive Standards</h1>
<hr>

<p>Beyond the basics, this guide is built to teach <strong>robust, modular, competition-ready wiring</strong> that minimizes failure points and maximizes efficiency under pressure. Supplement this with the <a href="https://www.firstinspires.org/resource-library/ftc">FIRST® FTC Wiring Guide</a> and <a href="https://www.firstinspires.org/resource-library/ftc/esd">ESD Mitigation Whitepaper</a> for comprehensive knowledge.</p>

<h2>🔑 Foundational Principles</h2>
<ul>
    <li><strong>Redundancy + Visibility = Victory:</strong> Any wiring failure can cost a match—design with quick replacement, redundancy, and visibility in mind.</li>
    <li><strong>Every Wire = a Potential Failure Point:</strong> Wiring is a strategic asset. Flawless wiring <em>increases cycle time consistency</em>, <em>reduces pit downtime</em>, and <em>boosts judge appeal</em>.</li>
    <li><strong>Document Your Wiring:</strong> Create diagrams (Canva, Lucidchart) to document your electronics. This teaches rookies and ensures fast diagnostics during competitions.</li>
</ul>

<h2>📌 Advanced Wiring Best Practices</h2>
<ul>
    <li><strong>Label EVERYTHING:</strong> Use printed cable labels or heat shrink labels for ports and wire destinations. Update labels after each rebuild.</li>
    <li><strong>Structural Routing:</strong> Route and secure all wire bundles directly to structural elements (rails, gussets, channels) using industrial Velcro or reusable zip ties.</li>
    <li><strong>Strategic Strain Relief:</strong> All data and power cables must have strain relief near connection points. Use <strong>REV USB Retention Mounts</strong> and <strong>3D printed strain relief brackets</strong> wherever possible.</li>
    <li><strong>Power vs Data Segregation:</strong> Route data cables (sensors, encoders, I2C) separately from motor and battery cables. EMI-induced auto disconnects destroy auton reliability.</li>
    <li><strong>Use Ferrite Beads on Sensor Lines:</strong> For high-sensitivity sensors (IMUs, distance sensors), attach ferrite cores to minimize EMI.</li>
    <li><strong>Optimized Length:</strong> Keep runs as short as possible while leaving <em>operational slack</em> for arms/lifts without tight binding.</li>
    <li><strong>Dedicated Electronics Panel:</strong> Build a removable electronics board from polycarbonate, wood, or FR4 to keep wiring modular and inspection-friendly.</li>
    <li><strong>Anti-Snag Routing:</strong> No wires should cross drive paths, intakes, or scoring mechanisms. Use clear acrylic shields if necessary to prevent snags.</li>
    <li><strong>Heavy Duty Extension Cables:</strong> Replace weak stock cables with heavy-duty servo and encoder extensions, especially for mechanisms with movement.</li>
</ul>

<h2>🏆 Championship-Level Specific Recommendations</h2>

<h3>🔋 Power Wiring</h3>
<ul>
    <li><strong>XT30 vs PowerPoles:</strong> <u>PowerPoles win for durability and rapid swaps</u>. Use 45A PowerPoles for batteries, 30A for hub outputs.</li>
    <li><strong>Wire Gauge:</strong> Battery leads = 12AWG, Hub-to-motor = 14AWG (12AWG for high-draw), NEVER use solid core wire.</li>
    <li><strong>Secure Battery:</strong> Use dual velcro straps AND a mechanical stop for batteries to prevent disconnections during defense impacts.</li>
</ul>

<h3>🛞 Motor Power</h3>
<ul>
    <li>Always use crimped bullet connectors with heat shrink—not solder joints—for modular repairs.</li>
    <li>Design wire exits from motors to <em>face inward</em> and be strain-relieved to prevent catch-and-break incidents.</li>
</ul>

<h3>🎮 Servo Systems</h3>
<ul>
    <li>Use <strong>locking servo extension cables</strong> and electrical tape every connection.</li>
    <li>Keep servos on dedicated channels and avoid routing them near power hubs without shielding.</li>
</ul>

<h3>📱 USB & Data Systems</h3>
<ul>
    <li><strong>Phones:</strong> <u>Never</u> leave slack between the phone and Control Hub. Loop cables with retention to prevent vibration disconnects.</li>
    <li>Minimize USB plug cycles; replace cables every 2 events if budget allows.</li>
</ul>

<h3>🎯 Sensors</h3>
<ul>
    <li>Route sensor cables through <strong>protected channels</strong>, and use <strong>non-rigid mounts</strong> to avoid accidental tearing during impacts.</li>
    <li>Plan I2C networks on a dedicated diagram; minimize daisy-chaining unless required.</li>
</ul>

<h3>⚡ ESD Protection</h3>
<ul>
    <li>Mount electronics on <strong>non-conductive panels (wood, polycarbonate)</strong>.</li>
    <li>Use <strong>anti-static spray</strong> and <strong>static-safe mats</strong> in pits during high-dust regionals.</li>
</ul>

<h2>🧰 Example Wiring Gallery</h2>
<ul>
    <li><strong>Bad Wiring:</strong> Tangled wires, unsecured, crossing mechanisms — <em>expect frequent disconnects</em>.</li>
    <li><strong>Elite Wiring (e.g., 731 Wannabee Strange, 8417 Lectric Legends, 7244 Out of the Box):</strong> Labeled, strain-relieved, route-clean wiring on modular panels with zero exposed connections.</li>
</ul>

<h2>🚨 Critical Tips to Prevent Competition Failures</h2>
<ul>
    <li><strong>✅ Practice Field Stress-Test:</strong> Each week, subject the robot to physical shock testing (dropping, rough driving) and verify zero disconnects.</li>
    <li><strong>✅ Thermal Load Test:</strong> Run full auto > teleop cycles to monitor hub and motor temps and verify no overheating cables.</li>
    <li><strong>✅ Fast Field Repair:</strong> Pre-cut backup cables, pre-crimp connectors, and have spares ready in your competition pit.</li>
</ul>

<h2>🔥 Final Pro Team Checklist</h2>
<ul>
    <li>✅ Wiring documentation complete and up-to-date</li>
    <li>✅ Modular electronics board with labeled quick-disconnects</li>
    <li>✅ All wires secured with Velcro or reusable ties — zero loose ends</li>
    <li>✅ No exposed power ports, no vulnerable dangling connections</li>
    <li>✅ Weekly inspection of all cables before events</li>
</ul>

</body>
</html>
