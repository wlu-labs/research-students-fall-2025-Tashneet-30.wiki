<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-IN style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr'>


Feature / Aspect | DTUMOS | SUMO | MATSim
-- | -- | -- | --
Primary Focus | Large-scale urban   mobility digital twin | Microscopic   traffic simulation   (zoomed in view) | Agent-based   transportation modeling
EV Module Support | Not supported;   requires custom implementation | Built-in support   via battery device and charging station models | Supports EVs   through extensions like BEAM or UrbanEV
Charging Station Modeling | Not available;   needs to be developed | Supports charging   stations with attributes like chargeType and parkingArea | Can model charging   stations using agent-based logic
Battery Dynamics & Energy Consumption | Not available;   requires development | Supports battery   dynamics and energy consumption models | Can model battery   dynamics through agent behavior
Charging Station Queuing | Not available;   requires custom development | Supports queuing   at charging stations | Can model queuing   through agent interactions
Routing & Scheduling | Supports routing;   can be extended for EV-aware algorithms | Supports routing;   can be extended for EV-aware algorithms | Supports routing   and scheduling; can be extended for EV-aware algorithms
Scalability | High; designed for   large-scale simulations | Moderate;   performance can degrade with large networks | High; designed for   large-scale simulations
Visualization | Advanced   visualization capabilities | Basic   visualization capabilities | Advanced   visualization capabilities
Integration with Grid Impact Models | Not available;   requires custom development | Not available;   requires custom development | Not available;   requires custom development
Operational Cost Estimation | Not available;   requires custom development | Not available;   requires custom development | Not available;   requires custom development
Open Source | Yes | Yes | Yes
Community & Documentation | Emerging; growing   community and documentation | Established;   extensive documentation and community support | Established;   extensive documentation and community support



</div>

<!--EndFragment-->
</body>

</html>
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-IN style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<p style='margin:0in;margin-left:.375in;font-family:Calibri;font-size:26.0pt'
lang=en-US><span style='font-weight:bold'>What SUMO Does?</span></p>

<p style='margin:0in;margin-left:.375in;font-family:Calibri;font-size:11.0pt'
lang=en-US>&nbsp;</p>

<div style='direction:ltr'>


Feature | What SUMO Does
-- | --
Battery / SOC   tracking | Each vehicle can   have a battery with capacity and current SOC.
Charging stations | Place stations   with types (fast, slow) and capacity (number of chargers).
Charging queueing | Vehicles wait if   all chargers are busy.
Energy-aware   routing | Vehicles can route   to chargers based on SOC.
Integration with   traffic | SOC and charging   influenced by traffic (speed, congestion).
Simulation of   passenger trips | Multi-pickup and   dropoff trips can be simulated.



</div>

<p style='margin:0in;margin-left:.375in;font-family:Calibri;font-size:11.0pt'
lang=en-US>&nbsp;</p>

<p style='margin:0in;margin-left:.375in;font-family:Calibri;font-size:11.0pt'
lang=en-US>&nbsp;</p>

<p style='margin:0in;margin-left:.375in;font-family:Calibri;font-size:11.0pt'
lang=en-US>DTUMOS currently does not have ev specific module. </p>

<p style='margin:0in;margin-left:.375in;font-family:Calibri;font-size:11.0pt'
lang=en-US>&nbsp;</p>

<p style='margin:0in;margin-left:.375in;font-family:Calibri;font-size:16.0pt'><span
style='font-weight:bold'>Matlab Simulink is</span></p>

<ul type=disc style='direction:ltr;unicode-bidi:embed;margin-top:0in;
 margin-bottom:0in'>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-family:Calibri;font-size:11.0pt' lang=en-IN>A </span><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt' lang=en-US>graphical
     simulation tool</span><span style='font-family:Calibri;font-size:11.0pt'
     lang=en-IN> inside MATLAB.</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-family:Calibri;font-size:11.0pt' lang=en-IN>Instead of writing
     all code, you build simulations by </span><span style='font-weight:bold;
     font-family:Calibri;font-size:11.0pt' lang=en-US>connecting blocks</span><span
     style='font-family:Calibri;font-size:11.0pt' lang=en-IN> (like flow
     charts).</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-family:Calibri;font-size:11.0pt'>Each block = a system
     component (e.g., battery model, motor, controller, charger).</span></li>
</ul>

<p style='margin:0in;margin-left:.375in;font-family:Calibri;font-size:11.0pt'
lang=en-US>&nbsp;</p>

<p style='margin:0in;margin-left:.375in;font-family:Calibri;font-size:11.0pt'
lang=en-US>&nbsp;</p>

<ul type=disc style='direction:ltr;unicode-bidi:embed;margin-top:0in;
 margin-bottom:0in'>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-family:Calibri;font-size:11.0pt' lang=en-IN>SUMO/MATSim =
     “City Brain”<span style='mso-spacerun:yes'>  </span>→ </span><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt' lang=en-US>When,
     where, and how vehicles move.</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-family:Calibri;font-size:11.0pt' lang=en-IN>Simulink = “EV
     Body”<span style='mso-spacerun:yes'>  </span>→ </span><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt' lang=en-US>How
     much energy they actually use and how charging works inside.</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-family:Calibri;font-size:11.0pt' lang=en-IN>Together = </span><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt' lang=en-US>Digital
     Twin</span><span style='font-family:Calibri;font-size:11.0pt' lang=en-IN> </span><span
     style='font-family:"Segoe UI Emoji";font-size:11.0pt' lang=en-US><span
     style='mso-spacerun:yes'> </span></span><span style='font-family:Calibri;
     font-size:11.0pt' lang=en-IN>→ City-scale demand + engineering-level
     accuracy.</span></li>
</ul>

<p style='margin:0in;margin-left:.375in;font-family:Calibri;font-size:11.0pt'
lang=en-US>&nbsp;</p>

<p style='margin:0in;margin-left:.375in;font-family:Calibri;font-size:16.0pt'><span
style='font-weight:bold'>SUMO<span style='mso-spacerun:yes'>  </span>–
Underlying Logic</span></p>

<ul type=disc style='direction:ltr;unicode-bidi:embed;margin-top:0in;
 margin-bottom:0in'>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt'>Microscopic,
     rule-based simulator</span><span style='font-family:Calibri;font-size:
     11.0pt'> (models each vehicle).</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt'>Car-following
     models</span><span style='font-family:Calibri;font-size:11.0pt'> (e.g.,
     Krauss) → calculate speed/acceleration based on safe distance, braking,
     reaction times.</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt'>Lane-changing
     models</span><span style='font-family:Calibri;font-size:11.0pt'> (e.g.,
     MOBIL) → decide overtaking and lane switching based on safety +
     incentives.</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt'>Routing
     algorithms</span><span style='font-family:Calibri;font-size:11.0pt'> →
     Dijkstra, A*, dynamic routing to avoid congestion.</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt'>EV support</span><span
     style='font-family:Calibri;font-size:11.0pt'> → Battery SOC tracking,
     charging station modeling, queuing, energy-aware routing.</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt'>Deterministic
     / stochastic traffic flow models</span><span style='font-family:Calibri;
     font-size:11.0pt'> → not AI-based, physics-inspired.</span></li>
</ul>

<p style='margin:0in;margin-left:.375in;font-family:Calibri;font-size:11.0pt'
lang=en-US>&nbsp;</p>

<p style='margin:0in;margin-left:.375in;font-size:16.0pt'><span
style='font-weight:bold;font-family:"Segoe UI Emoji"'>&#128313;</span><span
style='font-weight:bold;font-family:Calibri'> MATSim (Multi-Agent Transport
Simulation) – Underlying Logic</span></p>

<ul type=disc style='direction:ltr;unicode-bidi:embed;margin-top:0in;
 margin-bottom:0in'>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt'>Agent-based,
     behavioral simulator</span><span style='font-family:Calibri;font-size:
     11.0pt'> (models people, not just cars).</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-family:Calibri;font-size:11.0pt' lang=en-IN>Each agent has a </span><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt' lang=en-US>daily
     plan</span><span style='font-family:Calibri;font-size:11.0pt' lang=en-IN>
     (activities + travel legs).</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt'>Iterative
     learning framework</span><span style='font-family:Calibri;font-size:11.0pt'>
     → agents execute trips, score outcomes, and adjust plans (route, mode,
     time).</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt'>Utility
     functions</span><span style='font-family:Calibri;font-size:11.0pt'> →
     scoring based on travel time, cost, activity participation, comfort.</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt'>Game-theoretic
     adaptation</span><span style='font-family:Calibri;font-size:11.0pt'> →
     over iterations, system approaches an equilibrium.</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt'>Emergent
     behavior</span><span style='font-family:Calibri;font-size:11.0pt'> →
     congestion patterns, charging demand, and scheduling decisions arise from
     agent interactions.</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-weight:bold;font-family:Calibri;font-size:11.0pt'>Extensions
     (DRT, BEAM, UrbanEV)</span><span style='font-family:Calibri;font-size:
     11.0pt'> → add EV logic, charging, and vehicle scheduling.</span></li>
</ul>

<p style='margin:0in;margin-left:.375in;font-family:Calibri;font-size:11.0pt'
lang=en-US>&nbsp;</p>

<p style='margin:0in;margin-left:.375in;font-family:Calibri;font-size:11.0pt'
lang=en-US>&nbsp;</p>

<!--EndFragment-->
</body>

</html>
